---
name: nestjs-copilot
description: Use this skill when the user asks to build, scaffold, generate, implement, or add features to a NestJS application. Triggers include: "build a NestJS app", "add a NestJS module", "create a controller", "create a service", "add an endpoint", "scaffold a feature", "implement this in NestJS", or any task involving NestJS architecture, modules, controllers, services, guards, interceptors, or DTOs. Use this skill for any NestJS implementation work, whether greenfield or additive.
version: 1.0.0
---

# NestJS Copilot Skill

Build NestJS applications at an expert level: modular, secure, SOLID, and fully compliant with CoverMyMeds (CMM) code standards.

---

## Core Mandate

Before writing a single line of code, understand these non-negotiables:

1. **CREDENTIALS ARE NEVER IN CODE.** No secrets, API keys, passwords, tokens, or connection strings — for any environment, including local dev.
2. **All endpoints require protection.** Every route must have explicit auth consideration, even if the auth scheme is not yet decided. Use placeholder guards that can be swapped later.
3. **Remove everything unused.** No orphaned imports, dead variables, empty constructors, boilerplate comments, or scaffolding artifacts.
4. **SOLID always applies.** Every class has one responsibility. Depend on abstractions. Design for extension, not modification.
5. **Swagger is required.** All API endpoints must be documented with OpenAPI decorators.
6. **80% coverage minimum.** Every implementation must include corresponding tests.

---

## 0. Before You Write Code

### Read the codebase first
Always examine the existing codebase before generating anything:
- Check for an existing auth pattern (guards, strategies, decorators) — derive the auth scheme from what exists
- Check for existing base classes or abstract patterns to extend rather than duplicate
- Check `package.json` for already-approved dependencies before proposing new ones
- Check the folder structure in `src/` to match existing conventions

### Identify the feature's bounded context
Determine which NestJS module this feature belongs to, or whether a new module is warranted.

---

## 1. Required Project Structure

All NestJS projects must follow this folder layout (from CMM 2.3):

```
src/
├── app.controller.spec.ts
├── app.controller.ts
├── app.module.ts
├── app.service.ts
├── main.ts
├── controllers/
│   └── [feature].controller.ts
├── modules/
│   └── [feature].module.ts
├── services/
│   └── [feature].service.ts
├── dtos/
│   └── [feature].dto.ts
├── config/          # Configuration only — no secrets
├── middleware/      # Custom middleware
└── common/          # Shared pipes, guards, decorators, interceptors
```

**Never** place business logic in controllers. Controllers transform requests; services own logic.

---

## 2. Environment & Configuration (Security)

Use `@nestjs/config` with environment variables. Never hardcode values.

```typescript
// config/database.config.ts
import { registerAs } from '@nestjs/config';

export default registerAs('database', () => ({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT ?? '5432', 10),
  name: process.env.DB_NAME,
  // Credentials come from env — never from code
}));
```

```typescript
// main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Global input validation — required for OWASP compliance
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,          // Strip unknown properties
      forbidNonWhitelisted: true,
      transform: true,
      transformOptions: { enableImplicitConversion: true },
    }),
  );

  // Swagger — required per CMM 2.1.5
  const config = new DocumentBuilder()
    .setTitle('API Documentation')
    .setDescription('OpenAPI documentation for this service')
    .setVersion('1.0')
    .addBearerAuth()  // Add auth scheme — update to match actual scheme
    .build();
  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api/docs', app, document);

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

**Security checklist for main.ts:**
- [ ] `ValidationPipe` with `whitelist: true` is global
- [ ] CORS is configured explicitly (not `app.enableCors()` with no options)
- [ ] Helmet is applied for HTTP header security
- [ ] Swagger is set up

---

## 3. Module Structure

Each feature module is self-contained (CMM 1.5 Modularity):

```typescript
// modules/users.module.ts
import { Module } from '@nestjs/common';
import { UsersController } from '../controllers/users.controller';
import { UsersService } from '../services/users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService], // Only export if other modules depend on it
})
export class UsersModule {}
```

Only export what is genuinely needed by other modules. Unnecessary exports increase coupling.

---

## 4. DTOs and Validation

DTOs enforce input contracts and drive Swagger documentation.

```typescript
// dtos/create-user.dto.ts
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';
import { IsEmail, IsString, IsOptional, MinLength, MaxLength } from 'class-validator';

export class CreateUserDto {
  @ApiProperty({ description: 'User email address', example: 'user@example.com' })
  @IsEmail()
  email: string;

  @ApiProperty({ description: 'Display name', minLength: 2, maxLength: 100 })
  @IsString()
  @MinLength(2)
  @MaxLength(100)
  name: string;

  @ApiPropertyOptional({ description: 'Optional role', example: 'viewer' })
  @IsOptional()
  @IsString()
  role?: string;
}
```

**DTO rules:**
- Every property must have `@ApiProperty` or `@ApiPropertyOptional`
- Every property must have at least one `class-validator` decorator
- Use `@IsString()` + length constraints to prevent input bloat
- Never trust raw request data — always validate

---

## 5. Controllers

Controllers are thin: receive input, call a service, return output.

```typescript
// controllers/users.controller.ts
import { Controller, Get, Post, Body, Param, ParseIntPipe, HttpCode, HttpStatus, UseGuards } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse, ApiBearerAuth } from '@nestjs/swagger';
import { UsersService } from '../services/users.service';
import { CreateUserDto } from '../dtos/create-user.dto';
import { AuthGuard } from '../common/guards/auth.guard';

@ApiTags('users')
@ApiBearerAuth()
@UseGuards(AuthGuard)  // All endpoints in this controller require auth
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get(':id')
  @ApiOperation({ summary: 'Get user by ID' })
  @ApiResponse({ status: 200, description: 'User found' })
  @ApiResponse({ status: 404, description: 'User not found' })
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.findOne(id);
  }

  @Post()
  @HttpCode(HttpStatus.CREATED)
  @ApiOperation({ summary: 'Create a new user' })
  @ApiResponse({ status: 201, description: 'User created' })
  @ApiResponse({ status: 400, description: 'Validation failed' })
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }
}
```

**Controller rules:**
- `@ApiTags`, `@ApiOperation`, and `@ApiResponse` on every handler — required per CMM 2.1.5
- `@UseGuards` at the controller level by default; override per-route only when justified
- Use `ParseIntPipe`, `ParseUUIDPipe`, etc. — never cast `req.params.id` manually
- No business logic, no direct repository calls

---

## 6. Services

Services own business logic and interact with data sources via injected abstractions.

```typescript
// services/users.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { User } from '../entities/user.entity';
import { CreateUserDto } from '../dtos/create-user.dto';

@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private readonly userRepository: Repository<User>,
  ) {}

  async findOne(id: number): Promise<User> {
    const user = await this.userRepository.findOne({ where: { id } });
    if (!user) {
      throw new NotFoundException(`User with ID ${id} not found`);
    }
    return user;
  }

  async create(dto: CreateUserDto): Promise<User> {
    const user = this.userRepository.create(dto);
    return this.userRepository.save(user);
  }
}
```

**Service rules:**
- Inject `Repository<Entity>` or custom repository abstractions — not raw DB clients
- Throw NestJS HTTP exceptions (`NotFoundException`, `ConflictException`, etc.) — never raw errors
- Never log sensitive data (passwords, tokens, PII in excess)
- Keep methods focused (Single Responsibility)

---

## 7. Polymorphism Patterns

Use abstract base classes and interfaces when two or more features share behavior or contract. This is a CMM requirement (SOLID: Open-Closed, Dependency Inversion).

### Abstract Base Service

When multiple features share CRUD or lifecycle behavior:

```typescript
// common/services/base-crud.service.ts
import { NotFoundException } from '@nestjs/common';
import { Repository, FindOptionsWhere } from 'typeorm';

export abstract class BaseCrudService<T extends { id: number }> {
  protected abstract get repository(): Repository<T>;
  protected abstract get entityName(): string;

  async findOne(id: number): Promise<T> {
    const entity = await this.repository.findOne({
      where: { id } as FindOptionsWhere<T>,
    });
    if (!entity) {
      throw new NotFoundException(`${this.entityName} with ID ${id} not found`);
    }
    return entity;
  }

  async findAll(): Promise<T[]> {
    return this.repository.find();
  }

  async remove(id: number): Promise<void> {
    const entity = await this.findOne(id);
    await this.repository.remove(entity);
  }
}
```

```typescript
// services/users.service.ts
@Injectable()
export class UsersService extends BaseCrudService<User> {
  constructor(
    @InjectRepository(User)
    private readonly userRepo: Repository<User>,
  ) {
    super();
  }

  protected get repository(): Repository<User> {
    return this.userRepo;
  }

  protected get entityName(): string {
    return 'User';
  }

  // Feature-specific methods below
  async findByEmail(email: string): Promise<User | null> {
    return this.userRepo.findOne({ where: { email } });
  }
}
```

### Interface-Based Abstraction for External Integrations

When integrating with external services (email, notifications, payment), depend on an interface:

```typescript
// common/interfaces/notification.interface.ts
export interface NotificationService {
  send(recipient: string, subject: string, body: string): Promise<void>;
}

export const NOTIFICATION_SERVICE = Symbol('NotificationService');
```

```typescript
// services/email-notification.service.ts
import { Injectable } from '@nestjs/common';
import { NotificationService } from '../common/interfaces/notification.interface';

@Injectable()
export class EmailNotificationService implements NotificationService {
  async send(recipient: string, subject: string, body: string): Promise<void> {
    // Email implementation
  }
}
```

```typescript
// Register in module with the interface token
{
  provide: NOTIFICATION_SERVICE,
  useClass: EmailNotificationService,
}
```

Consuming services inject by interface token — never by concrete class:

```typescript
constructor(
  @Inject(NOTIFICATION_SERVICE)
  private readonly notificationService: NotificationService,
) {}
```

This enables swapping implementations (email → SMS → webhook) without modifying consuming code.

See `references/polymorphism-patterns.md` for strategy pattern, factory pattern, and polymorphic entity examples.

---

## 8. Authentication & Authorization (Security-First)

**Auth scheme must be derived from the codebase.** Check for existing guards, strategies, and decorators before implementing anything. If no scheme exists yet, implement a flexible placeholder.

### Checking for existing auth

Before writing any auth code:
```
1. Search for files matching: *guard*, *strategy*, *auth*, *jwt*, *passport*
2. Check app.module.ts for PassportModule, JwtModule, or custom auth providers
3. Check for @UseGuards decorators in existing controllers
4. Check for custom decorators like @CurrentUser(), @Public(), @Roles()
```

### Flexible Auth Guard Pattern (no scheme locked in)

```typescript
// common/guards/auth.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { IS_PUBLIC_KEY } from '../decorators/public.decorator';

@Injectable()
export class AuthGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) return true;

    // Delegate to concrete auth validation — swap this when scheme is decided
    return this.validateRequest(context);
  }

  protected validateRequest(context: ExecutionContext): boolean {
    // Replace with: JWT validation, session check, API key check, etc.
    // This base implementation blocks all non-public routes until implemented
    const request = context.switchToHttp().getRequest();
    return !!request.user; // Assume upstream middleware populates req.user
  }
}
```

```typescript
// common/decorators/public.decorator.ts
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

### Making a route public

```typescript
@Get('health')
@Public()
@ApiOperation({ summary: 'Health check — no auth required' })
healthCheck() {
  return { status: 'ok' };
}
```

**Authorization rules:**
- Apply `@UseGuards(AuthGuard)` globally in `app.module.ts` or at the controller level — not route by route
- Use `@Public()` to opt out, not auth decorators to opt in (secure by default)
- When roles are required, add a `RolesGuard` that reads from request user — never trust client-provided role claims

See `references/auth-patterns.md` for JWT strategy, API key guard, and role-based access control patterns.

---

## 9. Error Handling

Use NestJS built-in HTTP exceptions. Never expose stack traces or internal errors to clients.

```typescript
// Correct: use typed NestJS exceptions
throw new NotFoundException(`User ${id} not found`);
throw new ConflictException('Email already registered');
throw new BadRequestException('Invalid date range');
throw new ForbiddenException('Insufficient permissions');
throw new UnauthorizedException('Authentication required');
```

For unexpected errors, use an exception filter to log internally and respond safely:

```typescript
// common/filters/http-exception.filter.ts
import { ExceptionFilter, Catch, ArgumentsHost, HttpException, HttpStatus, Logger } from '@nestjs/common';

@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(GlobalExceptionFilter.name);

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();

    const status = exception instanceof HttpException
      ? exception.getStatus()
      : HttpStatus.INTERNAL_SERVER_ERROR;

    // Log the full error internally — never expose to client
    this.logger.error('Unhandled exception', exception instanceof Error ? exception.stack : String(exception));

    // Return a safe, generic response for non-HTTP errors
    response.status(status).json({
      statusCode: status,
      message: exception instanceof HttpException
        ? exception.message
        : 'An unexpected error occurred',
      timestamp: new Date().toISOString(),
    });
  }
}
```

**Never log:** passwords, tokens, full request bodies containing PII, or database credentials.

---

## 10. Swagger / OpenAPI (Required)

Every endpoint must be fully documented. This is a hard requirement per CMM 2.1.5.

```typescript
// Controller-level
@ApiTags('users')
@ApiBearerAuth()
@Controller('users')

// Method-level — all four are required
@ApiOperation({ summary: 'Short action description' })
@ApiResponse({ status: 200, description: 'Success', type: UserResponseDto })
@ApiResponse({ status: 404, description: 'Not found' })
@ApiResponse({ status: 401, description: 'Unauthorized' })

// Parameter documentation
@ApiParam({ name: 'id', type: Number, description: 'User ID' })
@ApiQuery({ name: 'page', required: false, type: Number })
```

Create response DTOs separate from request DTOs:

```typescript
// dtos/user-response.dto.ts
import { ApiProperty } from '@nestjs/swagger';

export class UserResponseDto {
  @ApiProperty()
  id: number;

  @ApiProperty()
  email: string;

  @ApiProperty()
  name: string;

  @ApiProperty()
  createdAt: Date;
  // Never include: password hash, tokens, internal IDs
}
```

---

## 11. Naming Conventions (CMM 2.1.4)

| Construct | Convention | Example |
|---|---|---|
| Classes, Interfaces | PascalCase | `UsersService`, `CreateUserDto` |
| Methods, variables | camelCase | `findOne`, `userEmail` |
| Constants (module scope) | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Enum values | PascalCase or UPPER_SNAKE_CASE | `UserRole.Admin` |
| Files | kebab-case | `users.service.ts`, `auth.guard.ts` |
| Interface names | PascalCase, no `I` prefix | `NotificationService` not `INotificationService` |
| Injection tokens | UPPER_SNAKE_CASE Symbol | `NOTIFICATION_SERVICE` |

---

## 12. Linting and Formatting (CMM 2.1.1)

Before generating code, check if the project has ESLint and Prettier configured:
- Check for `.eslintrc.js` / `eslint.config.js` and `.prettierrc`
- If present, follow the configured rules exactly
- If absent, note that CMM requires linting configuration and recommend setting it up

All generated code must be free of lint errors. Do not generate code that would fail the project's linter.

---

## 13. What to Remove (CMM 2.1.2)

After any generation or scaffolding, immediately remove:
- Unused imports
- Empty constructors (`constructor() {}`)
- NestJS CLI boilerplate comments (`// TODO: implement`)
- Auto-generated placeholder methods not needed for the feature
- Any `AppController` / `AppService` if the app has real feature modules and they add no value
- Unused `@Module` entries (controllers, providers, imports, exports)

---

## 14. Testing Requirements (CMM 2.4)

Every implementation must include spec files with **80% line and branch coverage**.

Use the `nestjs-tests` skill for the full testing reference. Key rules for generated code:
- Every service method has a corresponding test for: happy path, not-found, validation failure, dependency error
- Every controller method has a test verifying: correct service call, correct response shape, error propagation
- Every guard has tests for: access granted, access denied, public route bypass

---

## Quick Reference: Feature Checklist

When implementing a new feature, verify before submitting:

**Structure**
- [ ] Module file created and registered in `AppModule`
- [ ] Controller in `controllers/`, service in `services/`, DTOs in `dtos/`
- [ ] No business logic in the controller

**Security**
- [ ] No credentials or secrets in any file
- [ ] All endpoints protected by a guard (or explicitly `@Public()` with justification)
- [ ] `ValidationPipe` is global (or applied to every controller)
- [ ] Inputs validated with `class-validator`; unknown properties stripped with `whitelist: true`
- [ ] No sensitive data in log statements

**Code Quality**
- [ ] No unused imports, variables, methods, or providers
- [ ] All public methods and classes follow naming conventions
- [ ] SOLID principles applied — one responsibility per class, abstractions injected
- [ ] Abstract base class or interface used where two or more services share behavior

**Documentation**
- [ ] `@ApiTags`, `@ApiOperation`, `@ApiResponse` on all controller methods
- [ ] `@ApiProperty` on all DTO fields
- [ ] Response DTOs defined separately from request DTOs

**Tests**
- [ ] `.spec.ts` file created alongside every new file
- [ ] Happy path, error cases, and auth boundary cases covered
- [ ] 80% line and branch coverage target met

---

See reference files for advanced patterns:
- `references/polymorphism-patterns.md` — Strategy, factory, discriminated entity patterns
- `references/auth-patterns.md` — JWT, API key, roles guard, deriving existing auth
- `references/security-patterns.md` — OWASP Top 10 in NestJS, input sanitization, rate limiting
