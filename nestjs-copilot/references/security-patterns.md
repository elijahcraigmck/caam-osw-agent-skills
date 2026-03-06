# Security Patterns for NestJS (OWASP Top 10 Compliance)

All NestJS applications must comply with OWASP Top 10 per CMM 2.5. This file maps each requirement to concrete NestJS patterns.

---

## A01: Broken Access Control

**Requirement:** Proper authentication and authorization checks on every endpoint.

- Apply `AuthGuard` globally via `APP_GUARD` — never rely on per-route decoration alone
- Use `@Public()` to explicitly opt out; never skip auth by omitting the guard
- Apply `RolesGuard` for resource-level authorization after auth is confirmed
- Validate that the authenticated user owns or has access to the requested resource:

```typescript
async findOne(id: number, requestingUserId: number): Promise<Document> {
  const doc = await this.documentRepository.findOne({ where: { id } });
  if (!doc) throw new NotFoundException();
  if (doc.ownerId !== requestingUserId) throw new ForbiddenException();
  return doc;
}
```

---

## A02: Cryptographic Failures

**Requirement:** No sensitive data exposure; HTTPS/TLS only.

- Passwords: hash with bcrypt, minimum 12 rounds — never store or log plaintext
- Tokens: use cryptographically random values (`crypto.randomBytes`)
- Never return sensitive fields in API responses — use response DTOs that explicitly select safe fields
- Connection strings, API keys, and secrets come from environment variables only

```typescript
// services/auth.service.ts — password hashing example
import * as bcrypt from 'bcrypt';

const SALT_ROUNDS = 12;

async hashPassword(plaintext: string): Promise<string> {
  return bcrypt.hash(plaintext, SALT_ROUNDS);
}

async verifyPassword(plaintext: string, hash: string): Promise<boolean> {
  return bcrypt.compare(plaintext, hash);
}
```

---

## A03: Injection

**Requirement:** No SQL injection opportunities; sanitized inputs.

- Use TypeORM query builder with parameterized queries — never string-concatenated SQL
- `ValidationPipe` with `whitelist: true` strips unknown properties before they reach business logic

```typescript
// Safe: parameterized TypeORM query
async findByName(name: string): Promise<User[]> {
  return this.userRepository
    .createQueryBuilder('user')
    .where('user.name = :name', { name })  // Parameterized — safe
    .getMany();
}

// NEVER do this:
// .where(`user.name = '${name}'`)  // SQL injection vulnerability
```

---

## A04: Insecure Design

**Requirement:** Security built in, not bolted on.

- Auth guards are global by default — add `@Public()` intentionally
- DTOs define the exact contract — no raw `any` types for request bodies
- Rate limiting on auth endpoints to prevent brute force:

```typescript
// main.ts — add rate limiting
import { ThrottlerModule } from '@nestjs/throttler';

// In AppModule imports:
ThrottlerModule.forRoot([{ ttl: 60000, limit: 10 }])

// Apply ThrottlerGuard globally or to auth endpoints specifically
```

---

## A05: Security Misconfiguration

**Requirement:** No unnecessary features enabled; secure defaults.

```typescript
// main.ts — security configuration
import helmet from 'helmet';
import * as compression from 'compression';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // HTTP security headers
  app.use(helmet());

  // Explicit CORS — never app.enableCors() with no options in production
  app.enableCors({
    origin: process.env.ALLOWED_ORIGINS?.split(',') ?? [],
    methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
    credentials: true,
  });

  // Disable verbose error details in production
  // (handled by GlobalExceptionFilter)
}
```

---

## A06: Vulnerable and Outdated Components

**Requirement:** All dependencies must pass security scanning.

- Run `npm audit` before every PR
- No dependencies with critical or high CVEs (CMM 2.5.2)
- All new dependencies require CoverMyMeds Engineering approval (CMM 2.2)
- Prefer well-maintained packages: check npm download count, last publish date, GitHub issues

---

## A07: Identification and Authentication Failures

**Requirement:** Proper authentication; protection against credential attacks.

- JWT tokens must have expiration (`expiresIn` configured)
- Refresh tokens must be rotated on use
- Failed login attempts must not reveal whether the username or password was wrong:

```typescript
// services/auth.service.ts
async login(email: string, password: string): Promise<{ accessToken: string }> {
  const user = await this.usersService.findByEmail(email);

  // Generic error — never reveal which field was wrong
  if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
    throw new UnauthorizedException('Invalid credentials');
  }

  return this.generateTokens(user);
}
```

---

## A08: Software and Data Integrity Failures

**Requirement:** Validate all external data; secure CI/CD.

- Validate webhook payloads with HMAC signatures when receiving from external services
- Never deserialize untrusted data without validation
- Use `class-validator` on all incoming DTOs

---

## A09: Security Logging and Monitoring Failures

**Requirement:** Log security events; never log sensitive data.

**Log these events:**
- Failed authentication attempts (without the attempted credentials)
- Authorization failures (user ID, resource ID, action attempted)
- Input validation failures on security-sensitive fields
- Unexpected errors in production

**Never log:**
- Passwords or password hashes
- JWT tokens or API keys
- Full request bodies when they contain PII
- Database connection strings

```typescript
// common/interceptors/audit-log.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler, Logger } from '@nestjs/common';
import { tap } from 'rxjs/operators';

@Injectable()
export class AuditLogInterceptor implements NestInterceptor {
  private readonly logger = new Logger('AuditLog');

  intercept(context: ExecutionContext, next: CallHandler) {
    const request = context.switchToHttp().getRequest();
    const { method, url, user } = request;

    return next.handle().pipe(
      tap(() => {
        // Log: who, what, when — not the data itself
        this.logger.log(`${method} ${url} by user ${user?.id ?? 'anonymous'}`);
      }),
    );
  }
}
```

---

## A10: Server-Side Request Forgery (SSRF)

**Requirement:** Validate and restrict outbound HTTP requests.

- When making HTTP requests based on user input, validate the target URL against an allowlist
- Never proxy arbitrary user-provided URLs
- Use `@nestjs/axios` with explicit base URL configuration — never dynamic URL construction from user input

```typescript
// services/external-api.service.ts
import { Injectable, BadRequestException } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { ConfigService } from '@nestjs/config';
import { firstValueFrom } from 'rxjs';

@Injectable()
export class ExternalApiService {
  private readonly allowedBaseUrl: string;

  constructor(
    private readonly httpService: HttpService,
    private readonly configService: ConfigService,
  ) {
    // Base URL from config — never from request
    this.allowedBaseUrl = this.configService.getOrThrow('EXTERNAL_API_BASE_URL');
  }

  async fetchResource(resourceId: string): Promise<unknown> {
    // Validate resourceId is a safe path segment, not a URL
    if (!/^[a-zA-Z0-9_-]+$/.test(resourceId)) {
      throw new BadRequestException('Invalid resource ID');
    }
    const response = await firstValueFrom(
      this.httpService.get(`${this.allowedBaseUrl}/resources/${resourceId}`),
    );
    return response.data;
  }
}
```

---

## Input Sanitization Quick Reference

```typescript
// Always use these validators on string fields that interact with the DB or external systems
@IsString()
@MaxLength(255)      // Prevent oversized inputs
@Matches(/^[a-zA-Z0-9 _-]+$/)  // Allowlist characters where applicable

// For email fields
@IsEmail()

// For numeric IDs — use ParseIntPipe in the controller, not IsNumber in body DTOs
@Param('id', ParseIntPipe) id: number

// Reject unknown properties globally
app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true }));
```
