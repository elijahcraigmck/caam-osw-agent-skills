# Guard, Pipe, and Interceptor Test Patterns

## ExecutionContext Helper

Guards and interceptors receive an `ExecutionContext`. Build a typed mock helper:

```typescript
import { ExecutionContext } from '@nestjs/common';

const createMockExecutionContext = (
  requestOverrides: Record<string, unknown> = {}
): ExecutionContext =>
  ({
    switchToHttp: () => ({
      getRequest: () => ({
        user: null,
        headers: {},
        ...requestOverrides,
      }),
      getResponse: () => ({ status: jest.fn().mockReturnThis(), json: jest.fn() }),
    }),
    getHandler: jest.fn(),
    getClass: jest.fn(),
  } as unknown as ExecutionContext);
```

Place this helper in a `test/helpers/execution-context.helper.ts` file if it is reused across test files.

---

## Guards

### JWT Auth Guard

```typescript
describe('JwtAuthGuard', () => {
  let guard: JwtAuthGuard;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [JwtAuthGuard],
    }).compile();

    guard = module.get<JwtAuthGuard>(JwtAuthGuard);
  });

  it('should allow access when a valid user is attached to the request', () => {
    const context = createMockExecutionContext({
      user: { id: 1, email: 'alice@example.com' },
    });

    expect(guard.canActivate(context)).toBe(true);
  });

  it('should deny access when no user is on the request', () => {
    const context = createMockExecutionContext({ user: null });

    expect(guard.canActivate(context)).toBe(false);
  });
});
```

### Roles Guard

```typescript
describe('RolesGuard', () => {
  let guard: RolesGuard;
  let reflector: jest.Mocked<Reflector>;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        RolesGuard,
        { provide: Reflector, useValue: { getAllAndOverride: jest.fn() } },
      ],
    }).compile();

    guard = module.get<RolesGuard>(RolesGuard);
    reflector = module.get(Reflector);
  });

  it('should allow access when the route requires no roles', () => {
    reflector.getAllAndOverride.mockReturnValue(undefined);
    const context = createMockExecutionContext({ user: { roles: [] } });

    expect(guard.canActivate(context)).toBe(true);
  });

  it('should allow access when user has one of the required roles', () => {
    reflector.getAllAndOverride.mockReturnValue(['admin', 'moderator']);
    const context = createMockExecutionContext({ user: { roles: ['moderator'] } });

    expect(guard.canActivate(context)).toBe(true);
  });

  it('should deny access when user has none of the required roles', () => {
    reflector.getAllAndOverride.mockReturnValue(['admin']);
    const context = createMockExecutionContext({ user: { roles: ['user'] } });

    expect(guard.canActivate(context)).toBe(false);
  });

  it('should deny access when no user is present on the request', () => {
    reflector.getAllAndOverride.mockReturnValue(['admin']);
    const context = createMockExecutionContext({ user: null });

    expect(guard.canActivate(context)).toBe(false);
  });
});
```

---

## Pipes

Pipes validate or transform a single value. Test the `transform` method directly.

### Validation Pipe (custom)

```typescript
describe('ParsePositiveIntPipe', () => {
  let pipe: ParsePositiveIntPipe;

  beforeEach(() => {
    pipe = new ParsePositiveIntPipe();
  });

  it('should return the parsed integer for a valid positive number string', () => {
    expect(pipe.transform('42', { type: 'param', data: 'id' })).toBe(42);
  });

  it('should throw BadRequestException for zero', () => {
    expect(() => pipe.transform('0', { type: 'param', data: 'id' }))
      .toThrow(BadRequestException);
  });

  it('should throw BadRequestException for a negative number', () => {
    expect(() => pipe.transform('-5', { type: 'param', data: 'id' }))
      .toThrow(BadRequestException);
  });

  it('should throw BadRequestException for non-numeric strings', () => {
    expect(() => pipe.transform('abc', { type: 'param', data: 'id' }))
      .toThrow(BadRequestException);
  });
});
```

### Transformation Pipe

```typescript
describe('TrimStringsPipe', () => {
  let pipe: TrimStringsPipe;

  beforeEach(() => {
    pipe = new TrimStringsPipe();
  });

  it('should trim whitespace from string values', () => {
    const result = pipe.transform({ name: '  Alice  ', email: ' alice@example.com ' });
    expect(result).toEqual({ name: 'Alice', email: 'alice@example.com' });
  });

  it('should not modify non-string values', () => {
    const result = pipe.transform({ count: 5, active: true });
    expect(result).toEqual({ count: 5, active: true });
  });
});
```

---

## Interceptors

Interceptors use RxJS observables. Use `of()` to simulate the handler's response.

```typescript
import { of } from 'rxjs';
import { firstValueFrom } from 'rxjs';

const createMockCallHandler = (returnValue: unknown) => ({
  handle: jest.fn().mockReturnValue(of(returnValue)),
});

describe('TransformResponseInterceptor', () => {
  let interceptor: TransformResponseInterceptor;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [TransformResponseInterceptor],
    }).compile();

    interceptor = module.get<TransformResponseInterceptor>(TransformResponseInterceptor);
  });

  it('should wrap the response in a data envelope', async () => {
    const context = createMockExecutionContext();
    const handler = createMockCallHandler({ id: 1, name: 'Alice' });

    const result = await firstValueFrom(interceptor.intercept(context, handler));

    expect(result).toEqual({
      data: { id: 1, name: 'Alice' },
      timestamp: expect.any(String),
    });
  });
});
```

### Logging Interceptor

```typescript
describe('LoggingInterceptor', () => {
  it('should log the request method and url', async () => {
    const logSpy = jest.spyOn(logger, 'log').mockImplementation(() => {});
    const context = createMockExecutionContext();
    const handler = createMockCallHandler({ success: true });

    await firstValueFrom(interceptor.intercept(context, handler));

    expect(logSpy).toHaveBeenCalledWith(expect.stringContaining('GET'));
  });
});
```

---

## Exception Filters

```typescript
describe('HttpExceptionFilter', () => {
  let filter: HttpExceptionFilter;

  beforeEach(() => {
    filter = new HttpExceptionFilter();
  });

  it('should format the response with status and message', () => {
    const exception = new NotFoundException('Resource not found');
    const mockJson = jest.fn();
    const mockStatus = jest.fn().mockReturnValue({ json: mockJson });

    const mockResponse = { status: mockStatus };
    const mockRequest = { url: '/users/999', method: 'GET' };
    const mockHost = {
      switchToHttp: () => ({
        getResponse: () => mockResponse,
        getRequest: () => mockRequest,
      }),
    } as unknown as ArgumentsHost;

    filter.catch(exception, mockHost);

    expect(mockStatus).toHaveBeenCalledWith(404);
    expect(mockJson).toHaveBeenCalledWith(
      expect.objectContaining({
        statusCode: 404,
        message: 'Resource not found',
        path: '/users/999',
      })
    );
  });
});
```
