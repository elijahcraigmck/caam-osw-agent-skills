# Authentication & Authorization Patterns for NestJS

## First Step: Derive Auth from the Codebase

Before implementing anything, search the existing codebase:

```
Search for:
- *guard* files → identify guard implementations
- *strategy* files → identify Passport strategies (jwt.strategy.ts, local.strategy.ts)
- *auth* module/service → identify the auth module
- @UseGuards in controllers → identify the guard being used
- @CurrentUser, @Roles, @Public decorators → identify custom auth decorators
- PassportModule, JwtModule in app.module.ts → confirm JWT/Passport usage
```

Match the existing pattern exactly. Do not introduce a second auth system alongside an existing one.

---

## Pattern 1: JWT Authentication (Most Common in NestJS)

Only implement if JWT is confirmed in the codebase or if starting greenfield and it's the agreed approach.

```typescript
// common/strategies/jwt.strategy.ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';

export interface JwtPayload {
  sub: number;
  email: string;
  roles: string[];
}

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private readonly configService: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: configService.getOrThrow<string>('JWT_SECRET'),
      // Secret from env — never hardcoded
    });
  }

  async validate(payload: JwtPayload) {
    if (!payload.sub || !payload.email) {
      throw new UnauthorizedException('Invalid token payload');
    }
    return { id: payload.sub, email: payload.email, roles: payload.roles };
  }
}
```

```typescript
// common/guards/jwt-auth.guard.ts
import { Injectable, ExecutionContext } from '@nestjs/common';
import { AuthGuard as PassportAuthGuard } from '@nestjs/passport';
import { Reflector } from '@nestjs/core';
import { IS_PUBLIC_KEY } from '../decorators/public.decorator';

@Injectable()
export class JwtAuthGuard extends PassportAuthGuard('jwt') {
  constructor(private readonly reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) return true;
    return super.canActivate(context);
  }
}
```

Apply globally in AppModule:

```typescript
// app.module.ts
import { APP_GUARD } from '@nestjs/core';
import { JwtAuthGuard } from './common/guards/jwt-auth.guard';

@Module({
  providers: [
    {
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
  ],
})
export class AppModule {}
```

---

## Pattern 2: Current User Decorator

```typescript
// common/decorators/current-user.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const CurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  },
);
```

Usage in controllers:

```typescript
@Get('profile')
@ApiOperation({ summary: 'Get current user profile' })
getProfile(@CurrentUser() user: RequestUser) {
  return this.usersService.findOne(user.id);
}
```

---

## Pattern 3: Role-Based Access Control

```typescript
// common/decorators/roles.decorator.ts
import { SetMetadata } from '@nestjs/common';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

```typescript
// common/guards/roles.guard.ts
import { Injectable, CanActivate, ExecutionContext, ForbiddenException } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { ROLES_KEY } from '../decorators/roles.decorator';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (!requiredRoles || requiredRoles.length === 0) return true;

    const { user } = context.switchToHttp().getRequest();

    // Never trust client-provided roles — roles come from validated token only
    const hasRole = requiredRoles.some(role => user?.roles?.includes(role));
    if (!hasRole) {
      throw new ForbiddenException('Insufficient permissions');
    }
    return true;
  }
}
```

Usage:

```typescript
@Delete(':id')
@Roles('admin')
@ApiOperation({ summary: 'Delete user — admin only' })
remove(@Param('id', ParseIntPipe) id: number) {
  return this.usersService.remove(id);
}
```

---

## Pattern 4: API Key Guard (Service-to-Service)

```typescript
// common/guards/api-key.guard.ts
import { Injectable, CanActivate, ExecutionContext, UnauthorizedException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class ApiKeyGuard implements CanActivate {
  constructor(private readonly configService: ConfigService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const apiKey = request.headers['x-api-key'];

    if (!apiKey) {
      throw new UnauthorizedException('API key required');
    }

    const validKey = this.configService.getOrThrow<string>('API_KEY');
    // Use constant-time comparison to prevent timing attacks
    if (!this.safeCompare(apiKey, validKey)) {
      throw new UnauthorizedException('Invalid API key');
    }

    return true;
  }

  private safeCompare(a: string, b: string): boolean {
    if (a.length !== b.length) return false;
    let result = 0;
    for (let i = 0; i < a.length; i++) {
      result |= a.charCodeAt(i) ^ b.charCodeAt(i);
    }
    return result === 0;
  }
}
```

---

## Pattern 5: Flexible Placeholder Guard (Auth Scheme Not Yet Decided)

Use this when the auth scheme is explicitly undecided. It keeps routes protected without locking in an implementation.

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

    return this.validateRequest(context);
  }

  // Override this method when auth scheme is decided
  // Options: validate JWT, check session, verify API key, call auth service
  protected validateRequest(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    return !!request.user;
  }
}
```

Document the placeholder in the module:

```typescript
// In the module or controller JSDoc:
// NOTE: AuthGuard is a placeholder. Auth scheme to be determined.
// Replace AuthGuard.validateRequest() with the agreed auth implementation.
```

---

## Auth Security Rules

- **Never** bypass guards with `@UseGuards()` overrides that allow anonymous access unless explicitly `@Public()`
- **Never** store raw passwords — hash with bcrypt minimum 12 rounds
- **Never** include credentials, tokens, or sensitive user data in log output
- **Never** trust roles, permissions, or identity claims from the request body or query params — only from validated tokens or sessions
- JWT secrets must come from `ConfigService` / environment variables — never from source code
- Token expiry must be configured — never use non-expiring tokens in production
