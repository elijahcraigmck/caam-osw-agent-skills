# Service Test Patterns

## Pagination

Test both the query shape and the returned structure:

```typescript
describe('findAll', () => {
  it('should return paginated results with correct metadata', async () => {
    const items = [{ id: 1 }, { id: 2 }];
    repository.findAndCount.mockResolvedValue([items, 5]);

    const result = await service.findAll({ page: 1, limit: 2 });

    expect(result).toEqual({
      data: items,
      total: 5,
      page: 1,
      lastPage: 3,
    });
  });

  it('should return an empty page when no records exist', async () => {
    repository.findAndCount.mockResolvedValue([[], 0]);

    const result = await service.findAll({ page: 1, limit: 10 });

    expect(result.data).toHaveLength(0);
    expect(result.total).toBe(0);
  });
});
```

---

## External HTTP / Third-Party Services

Mock at the service boundary, not at the HTTP level:

```typescript
const createMockStripeService = () => ({
  createPaymentIntent: jest.fn(),
  confirmPayment: jest.fn(),
});

describe('PaymentsService', () => {
  describe('charge', () => {
    it('should return the payment record on successful charge', async () => {
      const intent = { id: 'pi_123', status: 'succeeded' };
      stripeService.createPaymentIntent.mockResolvedValue(intent);
      repository.save.mockResolvedValue({ id: 1, stripeId: 'pi_123', amount: 5000 });

      const result = await service.charge({ amount: 5000, currency: 'usd' });

      expect(result.stripeId).toBe('pi_123');
    });

    it('should throw PaymentFailedException when Stripe returns an error', async () => {
      stripeService.createPaymentIntent.mockRejectedValue(
        new Error('Your card was declined.')
      );

      await expect(service.charge({ amount: 5000, currency: 'usd' }))
        .rejects.toThrow(PaymentFailedException);
    });
  });
});
```

---

## Transactions

Test that rollback occurs when an intermediate step fails:

```typescript
describe('transferFunds', () => {
  it('should debit source and credit destination', async () => {
    dataSource.transaction.mockImplementation(async (cb) => cb(mockManager));
    mockManager.save.mockResolvedValue({});

    await service.transferFunds({ fromId: 1, toId: 2, amount: 100 });

    expect(mockManager.save).toHaveBeenCalledTimes(2);
  });

  it('should rollback when the credit step fails', async () => {
    dataSource.transaction.mockImplementation(async (cb) => {
      await cb(mockManager); // will throw internally
    });
    mockManager.save
      .mockResolvedValueOnce({})        // debit succeeds
      .mockRejectedValueOnce(new Error('DB error')); // credit fails

    await expect(service.transferFunds({ fromId: 1, toId: 2, amount: 100 }))
      .rejects.toThrow();

    // Transaction wrapping ensures both ops rolled back — we don't test DB internals,
    // but we verify the service threw and did not return a partial result
  });
});
```

---

## Event Emission

Assert events are emitted with the correct payload:

```typescript
describe('register', () => {
  it('should emit UserRegistered event after saving the user', async () => {
    const user = { id: 1, email: 'alice@example.com' };
    repository.save.mockResolvedValue(user);

    await service.register(createUserDto);

    expect(eventEmitter.emit).toHaveBeenCalledWith(
      'user.registered',
      expect.objectContaining({ userId: 1, email: 'alice@example.com' })
    );
  });

  it('should not emit an event when saving fails', async () => {
    repository.save.mockRejectedValue(new Error('DB constraint'));

    await expect(service.register(createUserDto)).rejects.toThrow();
    expect(eventEmitter.emit).not.toHaveBeenCalled();
  });
});
```

---

## Caching

Test cache hit vs. miss behavior:

```typescript
describe('getUser', () => {
  it('should return cached value without calling repository', async () => {
    const cached = { id: 1, email: 'cached@example.com' };
    cacheManager.get.mockResolvedValue(cached);

    const result = await service.getUser(1);

    expect(result).toEqual(cached);
    expect(repository.findOne).not.toHaveBeenCalled();
  });

  it('should fetch from repository on cache miss and populate the cache', async () => {
    const user = { id: 1, email: 'fresh@example.com' };
    cacheManager.get.mockResolvedValue(null);
    repository.findOne.mockResolvedValue(user);

    const result = await service.getUser(1);

    expect(result).toEqual(user);
    expect(cacheManager.set).toHaveBeenCalledWith('user:1', user, expect.any(Number));
  });
});
```

---

## ConfigService

Inject ConfigService as a mock with specific return values for the config keys your service uses:

```typescript
{
  provide: ConfigService,
  useValue: {
    get: jest.fn((key: string) => {
      const config: Record<string, unknown> = {
        'jwt.secret': 'test-secret',
        'jwt.expiresIn': '1h',
      };
      return config[key];
    }),
  },
}
```

Test behavior when required config is missing:

```typescript
it('should throw on startup when JWT_SECRET is not configured', async () => {
  const module = await Test.createTestingModule({
    providers: [
      AuthService,
      { provide: ConfigService, useValue: { get: jest.fn().mockReturnValue(undefined) } },
    ],
  }).compile();

  // If your service validates config in constructor or onModuleInit
  await expect(module.get<AuthService>(AuthService).onModuleInit())
    .rejects.toThrow(MissingConfigException);
});
```
