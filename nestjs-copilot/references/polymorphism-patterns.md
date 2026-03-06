# Polymorphism Patterns for NestJS

## When to Use Polymorphism

Apply polymorphism when:
- Two or more services share identical CRUD or lifecycle operations
- A feature needs to swap implementations (email vs SMS, S3 vs local storage)
- You want to add new variants without modifying existing code (Open-Closed Principle)
- A domain entity has subtypes with different behavior

Do not apply polymorphism speculatively. Wait until a second concrete use case exists before abstracting.

---

## Pattern 1: Abstract Base Service (Shared CRUD)

Use when multiple features have the same find/create/update/remove lifecycle.

```typescript
// common/services/base-crud.service.ts
import { NotFoundException } from '@nestjs/common';
import { Repository, DeepPartial, FindOptionsWhere } from 'typeorm';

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

  async save(data: DeepPartial<T>): Promise<T> {
    const entity = this.repository.create(data);
    return this.repository.save(entity);
  }

  async remove(id: number): Promise<void> {
    const entity = await this.findOne(id);
    await this.repository.remove(entity);
  }
}
```

Subclasses extend and add feature-specific methods:

```typescript
@Injectable()
export class UsersService extends BaseCrudService<User> {
  constructor(
    @InjectRepository(User)
    private readonly userRepo: Repository<User>,
  ) {
    super();
  }

  protected get repository() { return this.userRepo; }
  protected get entityName() { return 'User'; }

  async findByEmail(email: string): Promise<User | null> {
    return this.userRepo.findOne({ where: { email } });
  }
}
```

---

## Pattern 2: Strategy Pattern for Swappable Implementations

Use when you have a behavior that needs to be chosen at runtime or configured at module registration.

```typescript
// common/interfaces/file-storage.interface.ts
export interface FileStorageService {
  upload(key: string, buffer: Buffer, mimeType: string): Promise<string>;
  download(key: string): Promise<Buffer>;
  delete(key: string): Promise<void>;
}

export const FILE_STORAGE_SERVICE = Symbol('FileStorageService');
```

```typescript
// services/s3-storage.service.ts
@Injectable()
export class S3StorageService implements FileStorageService {
  async upload(key: string, buffer: Buffer, mimeType: string): Promise<string> {
    // S3 implementation — credentials from config, never hardcoded
  }
  async download(key: string): Promise<Buffer> { ... }
  async delete(key: string): Promise<void> { ... }
}
```

```typescript
// services/local-storage.service.ts (dev/test only)
@Injectable()
export class LocalStorageService implements FileStorageService {
  async upload(key: string, buffer: Buffer, mimeType: string): Promise<string> {
    // Write to local filesystem
  }
  async download(key: string): Promise<Buffer> { ... }
  async delete(key: string): Promise<void> { ... }
}
```

Register via environment or module config:

```typescript
// modules/storage.module.ts
@Module({
  providers: [
    {
      provide: FILE_STORAGE_SERVICE,
      useClass: process.env.STORAGE_PROVIDER === 'local'
        ? LocalStorageService
        : S3StorageService,
    },
  ],
  exports: [FILE_STORAGE_SERVICE],
})
export class StorageModule {}
```

Consumers inject by token:

```typescript
constructor(
  @Inject(FILE_STORAGE_SERVICE)
  private readonly storage: FileStorageService,
) {}
```

---

## Pattern 3: Discriminated Entity Polymorphism (TypeORM)

Use when domain entities share a base type but have different properties (e.g., different notification types, different document types).

```typescript
// entities/notification.entity.ts
import { Entity, PrimaryGeneratedColumn, Column, TableInheritance, ChildEntity } from 'typeorm';

@Entity('notifications')
@TableInheritance({ column: { type: 'varchar', name: 'type' } })
export class Notification {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  recipient: string;

  @Column()
  createdAt: Date;

  abstract getDeliveryTarget(): string;
}

@ChildEntity()
export class EmailNotification extends Notification {
  @Column()
  emailAddress: string;

  getDeliveryTarget(): string {
    return this.emailAddress;
  }
}

@ChildEntity()
export class SmsNotification extends Notification {
  @Column()
  phoneNumber: string;

  getDeliveryTarget(): string {
    return this.phoneNumber;
  }
}
```

---

## Pattern 4: Factory Pattern for Entity Creation

Use when entity creation logic differs by type but needs to be centralized.

```typescript
// common/factories/notification.factory.ts
import { Injectable } from '@nestjs/common';
import { BadRequestException } from '@nestjs/common';
import { CreateNotificationDto } from '../../dtos/create-notification.dto';
import { Notification } from '../../entities/notification.entity';
import { EmailNotification } from '../../entities/email-notification.entity';
import { SmsNotification } from '../../entities/sms-notification.entity';

@Injectable()
export class NotificationFactory {
  create(dto: CreateNotificationDto): Notification {
    switch (dto.type) {
      case 'email':
        return Object.assign(new EmailNotification(), { emailAddress: dto.target });
      case 'sms':
        return Object.assign(new SmsNotification(), { phoneNumber: dto.target });
      default:
        throw new BadRequestException(`Unknown notification type: ${dto.type}`);
    }
  }
}
```

---

## Pattern 5: Abstract Controller (Shared CRUD Endpoints)

Use when multiple resources expose identical REST operations. Apply with care — only when the contract is truly identical.

```typescript
// common/controllers/base-crud.controller.ts
import { Get, Post, Delete, Body, Param, ParseIntPipe, HttpCode, HttpStatus } from '@nestjs/common';
import { ApiOperation, ApiResponse } from '@nestjs/swagger';
import { BaseCrudService } from '../services/base-crud.service';

export abstract class BaseCrudController<T extends { id: number }, CreateDto> {
  protected abstract get service(): BaseCrudService<T>;

  @Get(':id')
  @ApiOperation({ summary: 'Get by ID' })
  @ApiResponse({ status: 200 })
  @ApiResponse({ status: 404, description: 'Not found' })
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.service.findOne(id);
  }

  @Get()
  @ApiOperation({ summary: 'Get all' })
  findAll() {
    return this.service.findAll();
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  @ApiOperation({ summary: 'Delete by ID' })
  @ApiResponse({ status: 204 })
  @ApiResponse({ status: 404, description: 'Not found' })
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.service.remove(id);
  }
}
```

```typescript
// controllers/users.controller.ts
@ApiTags('users')
@UseGuards(AuthGuard)
@Controller('users')
export class UsersController extends BaseCrudController<User, CreateUserDto> {
  constructor(private readonly usersService: UsersService) {
    super();
  }

  protected get service() { return this.usersService; }

  @Post()
  @HttpCode(HttpStatus.CREATED)
  @ApiOperation({ summary: 'Create user' })
  create(@Body() dto: CreateUserDto) {
    return this.usersService.save(dto);
  }
}
```
