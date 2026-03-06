# Controller Test Patterns

## Request Object and Authenticated Routes

Use a helper to build a mock `ExecutionContext` or `Request` object. Define it once at the top of the file:

```typescript
const createMockRequest = (overrides: Partial<Request> = {}) => ({
  user: { id: 1, email: 'alice@example.com', roles: ['user'] },
  headers: {},
  ...overrides,
});
```

Testing a handler that reads from `@Req()` or `@CurrentUser()`:

```typescript
describe('getProfile', () => {
  it('should return the profile for the authenticated user', async () => {
    const profile = { id: 1, email: 'alice@example.com', bio: 'Developer' };
    service.getProfile.mockResolvedValue(profile);
    const req = createMockRequest();

    const result = await controller.getProfile(req.user);

    expect(service.getProfile).toHaveBeenCalledWith(1);
    expect(result).toEqual(profile);
  });
});
```

> Note: `@CurrentUser()` is typically a custom param decorator that extracts `req.user`. Test its extraction logic in a separate unit test for the decorator, not here.

---

## Response Transformation

If the controller applies `@SerializeOptions` or calls `plainToInstance` explicitly, assert the shape of the returned data:

```typescript
describe('findAll', () => {
  it('should return an array of user response objects', async () => {
    const users = [
      { id: 1, email: 'a@example.com', password: 'hashed' },
      { id: 2, email: 'b@example.com', password: 'hashed' },
    ];
    service.findAll.mockResolvedValue(users);

    const result = await controller.findAll();

    // Assert the shape doesn't include sensitive fields if transformation is done in controller
    expect(result).toHaveLength(2);
    result.forEach((u) => expect(u).not.toHaveProperty('password'));
  });
});
```

---

## Query Parameters and Filters

Test that query params are passed correctly to the service:

```typescript
describe('search', () => {
  it('should forward query parameters to the service', async () => {
    service.search.mockResolvedValue([]);
    const query: SearchUsersDto = { name: 'Alice', page: 2, limit: 20 };

    await controller.search(query);

    expect(service.search).toHaveBeenCalledWith(query);
  });

  it('should return an empty array when no results match', async () => {
    service.search.mockResolvedValue([]);

    const result = await controller.search({ name: 'nonexistent' });

    expect(result).toEqual([]);
  });
});
```

---

## File Uploads

```typescript
describe('uploadAvatar', () => {
  it('should pass the file buffer to the service', async () => {
    const file = {
      originalname: 'avatar.png',
      mimetype: 'image/png',
      buffer: Buffer.from('fake-image-data'),
      size: 1024,
    } as Express.Multer.File;

    service.uploadAvatar.mockResolvedValue({ url: 'https://cdn.example.com/avatar.png' });

    const result = await controller.uploadAvatar(file, { id: 1 } as User);

    expect(service.uploadAvatar).toHaveBeenCalledWith(1, file);
    expect(result).toEqual({ url: 'https://cdn.example.com/avatar.png' });
  });

  it('should throw when no file is provided', async () => {
    await expect(controller.uploadAvatar(undefined as any, { id: 1 } as User))
      .rejects.toThrow(BadRequestException);
  });
});
```

---

## Error Propagation

Controllers should let service exceptions propagate. Test that they do:

```typescript
describe('remove', () => {
  it('should propagate NotFoundException from the service', async () => {
    service.remove.mockRejectedValue(new NotFoundException('User not found'));

    await expect(controller.remove('999')).rejects.toThrow(NotFoundException);
  });

  it('should propagate ForbiddenException from the service', async () => {
    service.remove.mockRejectedValue(new ForbiddenException());

    await expect(controller.remove('1')).rejects.toThrow(ForbiddenException);
  });
});
```

---

## When NOT to Write Controller Tests

Skip controller tests when the handler is a trivial pass-through with no logic:

```typescript
// This handler has no logic worth testing in isolation.
// Test it via an e2e/integration test instead.
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return this.usersService.findOne(id);
}
```

Write a controller test when the handler:
- Transforms or validates the input before calling the service
- Merges multiple service calls
- Has conditional logic (e.g., different behavior for authenticated vs. anonymous users)
- Constructs a response object from the service result
