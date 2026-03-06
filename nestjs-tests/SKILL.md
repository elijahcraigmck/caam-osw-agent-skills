---
name: nestjs-tests
description: This skill should be used when the user asks to "write tests", "add tests", "create unit tests", "generate tests", "test this service", "test this controller", "test this guard", "test this pipe", "test this interceptor", or "improve test coverage" for a NestJS application. Use this skill whenever the codebase contains NestJS imports (from '@nestjs/') and the user wants to write or improve tests using Jest or Vitest.
version: 1.0.0
---

# NestJS Testing Skill

Generate tests that exercise real behavior, catch real bugs, and communicate intent clearly.

## Core Philosophy

**Test behavior, not implementation.** Tests should answer: "Does this code do what it's supposed to do?" — not "Is this code structured the way I wrote it?"

**What to test:**
- Business logic and data transformations
- Error handling and edge cases
- Conditional branches
- Integration between collaborators within your module

**What NOT to test:**
- That NestJS dependency injection resolves providers (that's the framework's job)
- That decorators (`@Get`, `@Injectable`, `@Body`, etc.) are applied
- That HTTP methods route to the correct handler (test with e2e instead)
- That `jest.fn()` returns what you told it to return

**Avoid "green" tests** — tests that pass regardless of whether the code is correct:
```typescript
// BAD: This test will always pass
it('should call save', async () => {
  await service.create(dto);
  expect(repository.save).toHaveBeenCalled();
});

// GOOD: Assert the outcome, not just that something was called
it('should return the saved entity', async () => {
  const saved = { id: 1, ...dto };
  repository.save.mockResolvedValue(saved);
  const result = await service.create(dto);
  expect(result).toEqual(saved);
});
```

---

## File Conventions

| Source file | Test file |
|---|---|
| `src/users/users.service.ts` | `src/users/users.service.spec.ts` |
| `src/users/users.controller.ts` | `src/users/users.controller.spec.ts` |
| `src/auth/jwt.guard.ts` | `src/auth/jwt.guard.spec.ts` |

Co-locate spec files with source files. Use `.spec.ts` suffix (Jest/Vitest convention).

---

## The Standard Module Setup

All NestJS unit tests use `Test.createTestingModule`. Always use this — never instantiate classes directly with `new`, as that bypasses the NestJS lifecycle.

```typescript
import { Test, TestingModule } from '@nestjs/testing';

describe('UsersService', () => {
  let service: UsersService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UsersService,
        {
          provide: UsersRepository,
          useValue: createMockRepository(),
        },
      ],
    }).compile();

    service = module.get<UsersService>(UsersService);
  });
});
```

---

## Mocking Dependencies

### Create typed mock factories

Define mock factories outside the `describe` block so they can be reused:

```typescript
const createMockRepository = () => ({
  findOne: jest.fn(),
  findMany: jest.fn(),
  save: jest.fn(),
  delete: jest.fn(),
  update: jest.fn(),
});

const createMockMailService = () => ({
  sendWelcomeEmail: jest.fn(),
  sendPasswordReset: jest.fn(),
});
```

### Reset mocks between tests

Use `jest.clearAllMocks()` in `beforeEach` to prevent state leaking between tests. Do not use `jest.resetAllMocks()` unless you also re-configure implementations in each test, as it wipes mock implementations.

```typescript
beforeEach(async () => {
  jest.clearAllMocks();
  // ... module setup
});
```

### Mock only what the unit under test depends on

Do not mock the class being tested. Only mock its injected dependencies.

---

## Service Tests

Services contain your most important business logic. Test every branch.

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { NotFoundException } from '@nestjs/common';
import { UsersService } from './users.service';
import { UsersRepository } from './users.repository';

const createMockRepository = () => ({
  findOne: jest.fn(),
  save: jest.fn(),
  delete: jest.fn(),
});

describe('UsersService', () => {
  let service: UsersService;
  let repository: ReturnType<typeof createMockRepository>;

  beforeEach(async () => {
    jest.clearAllMocks();
    repository = createMockRepository();

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UsersService,
        { provide: UsersRepository, useValue: repository },
      ],
    }).compile();

    service = module.get<UsersService>(UsersService);
  });

  describe('findOne', () => {
    it('should return the user when found', async () => {
      const user = { id: 1, email: 'alice@example.com' };
      repository.findOne.mockResolvedValue(user);

      const result = await service.findOne(1);

      expect(result).toEqual(user);
    });

    it('should throw NotFoundException when user does not exist', async () => {
      repository.findOne.mockResolvedValue(null);

      await expect(service.findOne(999)).rejects.toThrow(NotFoundException);
    });
  });

  describe('create', () => {
    it('should persist and return the new user', async () => {
      const dto = { email: 'bob@example.com', name: 'Bob' };
      const saved = { id: 2, ...dto };
      repository.save.mockResolvedValue(saved);

      const result = await service.create(dto);

      expect(repository.save).toHaveBeenCalledWith(dto);
      expect(result).toEqual(saved);
    });

    it('should throw ConflictException when email already exists', async () => {
      const dto = { email: 'existing@example.com', name: 'Dupe' };
      repository.save.mockRejectedValue({ code: '23505' }); // unique constraint

      await expect(service.create(dto)).rejects.toThrow(ConflictException);
    });
  });
});
```

See `references/service-patterns.md` for advanced patterns: pagination, transactions, external HTTP calls.

---

## Controller Tests

Controllers transform HTTP requests into service calls and format responses. Do not test routing — test the handler method logic itself.

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

const createMockUsersService = () => ({
  findOne: jest.fn(),
  findAll: jest.fn(),
  create: jest.fn(),
  update: jest.fn(),
  remove: jest.fn(),
});

describe('UsersController', () => {
  let controller: UsersController;
  let service: ReturnType<typeof createMockUsersService>;

  beforeEach(async () => {
    jest.clearAllMocks();
    service = createMockUsersService();

    const module: TestingModule = await Test.createTestingModule({
      controllers: [UsersController],
      providers: [
        { provide: UsersService, useValue: service },
      ],
    }).compile();

    controller = module.get<UsersController>(UsersController);
  });

  describe('findOne', () => {
    it('should return the user returned by the service', async () => {
      const user = { id: 1, email: 'alice@example.com' };
      service.findOne.mockResolvedValue(user);

      const result = await controller.findOne('1');

      expect(service.findOne).toHaveBeenCalledWith(1);
      expect(result).toEqual(user);
    });

    it('should propagate exceptions from the service', async () => {
      service.findOne.mockRejectedValue(new NotFoundException());

      await expect(controller.findOne('999')).rejects.toThrow(NotFoundException);
    });
  });

  describe('create', () => {
    it('should pass the DTO to the service and return the result', async () => {
      const dto: CreateUserDto = { email: 'new@example.com', name: 'New User' };
      const created = { id: 3, ...dto };
      service.create.mockResolvedValue(created);

      const result = await controller.create(dto);

      expect(service.create).toHaveBeenCalledWith(dto);
      expect(result).toEqual(created);
    });
  });
});
```

**Controller tests should be thin.** If controller logic is complex, that's a signal to move logic into the service.

See `references/controller-patterns.md` for request context, authenticated routes, and file uploads.

---

## Guard, Pipe, and Interceptor Tests

These are pure classes with a single well-defined method. Test the logic of `canActivate`, `transform`, or `intercept`.

```typescript
// Guard example
describe('RolesGuard', () => {
  let guard: RolesGuard;
  let reflector: Reflector;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        RolesGuard,
        {
          provide: Reflector,
          useValue: { getAllAndOverride: jest.fn() },
        },
      ],
    }).compile();

    guard = module.get<RolesGuard>(RolesGuard);
    reflector = module.get<Reflector>(Reflector);
  });

  it('should allow access when no roles are required', () => {
    jest.spyOn(reflector, 'getAllAndOverride').mockReturnValue(undefined);
    const context = createMockExecutionContext({ user: { roles: [] } });

    expect(guard.canActivate(context)).toBe(true);
  });

  it('should deny access when user lacks required role', () => {
    jest.spyOn(reflector, 'getAllAndOverride').mockReturnValue(['admin']);
    const context = createMockExecutionContext({ user: { roles: ['user'] } });

    expect(guard.canActivate(context)).toBe(false);
  });

  it('should allow access when user has the required role', () => {
    jest.spyOn(reflector, 'getAllAndOverride').mockReturnValue(['admin']);
    const context = createMockExecutionContext({ user: { roles: ['admin'] } });

    expect(guard.canActivate(context)).toBe(true);
  });
});
```

See `references/guard-pipe-patterns.md` for execution context helpers and interceptor patterns.

---

## Test Naming Convention

Use the pattern: **`should [outcome] when [condition]`**

```typescript
// Good names
it('should return paginated results when limit and offset are provided')
it('should throw NotFoundException when user does not exist')
it('should send welcome email after successful registration')
it('should not call the mail service when registration fails')

// Bad names
it('works correctly')
it('test findOne')
it('handles the case')
```

Group related tests with nested `describe` blocks:

```typescript
describe('UsersService', () => {
  describe('findOne', () => { ... });
  describe('create', () => { ... });
  describe('update', () => { ... });
  describe('remove', () => { ... });
});
```

---

## Coverage Targets

When writing tests, aim to cover:

1. **Happy path** — the expected successful flow
2. **Not-found / empty cases** — null, undefined, empty array results
3. **Validation failures** — invalid input, constraint violations
4. **External failures** — dependency throws, network errors, DB errors
5. **Authorization boundaries** — access granted vs. denied

Do not write tests just to hit a coverage number. A test that doesn't verify real behavior is worse than no test — it creates false confidence.

---

## Vitest vs Jest

This skill applies equally to both. The API is identical for `describe`, `it`, `expect`, `beforeEach`, `jest.fn()` / `vi.fn()`. When using Vitest, replace `jest.fn()` with `vi.fn()` and import from `'vitest'`:

```typescript
// Vitest
import { describe, it, expect, beforeEach, vi } from 'vitest';
const mock = vi.fn();

// Jest (no explicit imports needed with @types/jest or jest globals)
const mock = jest.fn();
```

The `@nestjs/testing` module works identically with both test runners.
