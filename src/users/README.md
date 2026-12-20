# 👥 Users 模块

## 📌 模块简介
Users 模块是本项目中最核心、最完备的业务模块，也是学习**六边形架构（端口-适配器模式，Hexagonal Architecture）**的教科书级典范。它负责系统用户的全生命周期管理（管理员 CRUD、分页与过滤排序、关联实体校验、密码加密等），并将纯领域逻辑与底层持久化（TypeORM/PostgreSQL 与 Mongoose/MongoDB）彻底解耦。

---

## 🗂 目录结构

```text
src/users/
├── domain/                                  # 核心领域层（业务模型，零 ORM 依赖）
│   └── user.ts                              # User 领域实体：包含字段定义与序列化脱敏规则
├── dto/                                     # 数据传输对象（参数校验与 Swagger 文档）
│   ├── create-user.dto.ts                   # 创建用户请求 DTO（邮箱、密码、角色、状态等校验）
│   ├── update-user.dto.ts                   # 更新用户请求 DTO（基于 PartialType 派生）
│   ├── query-user.dto.ts                    # 用户列表查询 DTO（支持 page、limit、filter、sort）
│   └── user.dto.ts                          # 引用轻量 DTO（仅包含 id，用于其他模块外键关联）
├── infrastructure/                          # 基础设施层（数据持久化实现）
│   └── persistence/
│       ├── user.repository.ts               # 抽象仓储（契约端口，定义 8 个核心操作方法）
│       ├── relational/                      # 关系型数据库适配器（PostgreSQL + TypeORM）
│       │   ├── entities/user.entity.ts      # TypeORM 实体：自增主键、索引、eager 关联
│       │   ├── mappers/user.mapper.ts       # 映射器：UserEntity 与 User 领域模型的双向互转
│       │   ├── repositories/user.repository.ts # 仓储实现：实现抽象接口，使用软删除（softDelete）
│       │   └── relational-persistence.module.ts # 关系型持久化模块
│       └── document/                        # 文档型数据库适配器（MongoDB + Mongoose）
│           ├── entities/user.schema.ts      # Mongoose Schema：嵌入子文档（Role/Status/File）
│           ├── mappers/user.mapper.ts       # 映射器：UserSchemaClass 与 User 领域模型的双向互转
│           ├── repositories/user.repository.ts # 仓储实现：实现抽象接口，使用硬删除（deleteOne）
│           └── document-persistence.module.ts   # 文档型持久化模块
├── users.controller.ts                      # 控制器层：REST 端点，受 JWT 守卫与角色守卫保护
├── users.service.ts                         # 业务服务层：唯一邮箱排重、密码哈希、关联实体解析
├── users.module.ts                          # 模块装配：根据配置条件动态加载持久化模块
└── README.md                                # 本文档
```

---

## 🧠 核心概念

对于熟悉 TypeScript 的前端开发者，六边形架构的设计思想非常优雅直观：

1. **领域模型（Domain Model）与持久化隔离**：
   - `domain/user.ts` 是纯业务实体（POJO 类），**没有任何 TypeORM 或 Mongoose 的装饰器**。
   - 数据库表结构可能随时根据 SQL 或 NoSQL 调整，但业务领域的 User 模型保持稳定。
2. **抽象仓储模式（Repository Pattern as Port）**：
   - `UserRepository` 是一个 TypeScript 抽象类（接口契约），定义了 8 个数据库操作方法。
   - `UsersService` 只注入 `UserRepository` 抽象类，根本不关心底层是 PostgreSQL 还是 MongoDB。
3. **映射器（Mapper as Adapter）**：
   - `UserMapper.toDomain()` 将数据库原始记录转换为领域对象；`UserMapper.toPersistence()` 将领域对象转换为数据库实体。
4. **序列化脱敏分组（Class Transformer Groups）**：
   - 敏感字段如 `password` 被标注为 `@Exclude({ toPlainOnly: true })`，永远不会随 JSON 返回。
   - 隐私字段（如 `email`, `socialId`, `provider`）使用 `@Expose({ groups: ['me', 'admin'] })`，确保只有特定权限上下文（如本人或管理员）才能看到。
5. **PartialType 与分层 DTO**：
   - `UpdateUserDto extends PartialType(CreateUserDto)`，类似 TypeScript 的 `Partial<T>` 工具类型，同时继承 Swagger 文档和验证规则并将字段全部置为可选。
6. **代码生成标记（Generator Markers）**：
   - 代码中保留的 `// <creating-property />` 和 `// <updating-property />` 等特殊注释，是项目 CLI 代码生成脚本（`npm run add:property:to-*`）自动追加新属性的锚点。

---

## 🔄 工作流程

以管理员调用 **创建用户（POST /v1/users）** 为例，完整数据流如下：

```text
HTTP Client (Postman / 前端页面)
       │  POST /v1/users 携带 Bearer JWT Token
       ▼
[AuthGuard('jwt')] ──► 验证 Token 有效性并解析登录者
       │
[RolesGuard] ────────► 检查角色是否包含 RoleEnum.admin
       │
[ValidationPipe] ────► 校验 CreateUserDto 数据结构与格式
       │
[UsersController.create()]
       │
       ▼ 调用 this.usersService.create(createUserDto)
[UsersService]
  ├── 1. bcrypt.hash 加密密码
  ├── 2. 查询 usersRepository.findByEmail 确保邮箱唯一（冲突则抛 422）
  ├── 3. 校验关联 photo / role / status 是否存在
  └── 4. 组装领域数据并调用 usersRepository.create(user)
       │
       ▼ 根据环境动态绑定的实现类
[UsersRelationalRepository / UsersDocumentRepository]
  ├── 1. UserMapper.toPersistence(domain) 转换格式
  ├── 2. ORM 保存记录至 PostgreSQL / MongoDB
  └── 3. UserMapper.toDomain(rawEntity) 返回纯领域 User
       │
       ▼
[ClassSerializerInterceptor] 根据 @SerializeOptions({ groups: ['admin'] }) 脱敏
       │
       ▼
HTTP 201 Created 返回安全的用户数据 JSON
```

---

## 📝 关键代码解读

### 1. 纯领域模型与属性脱敏 (`domain/user.ts`)

```typescript
export class User {
  @ApiProperty({ type: idType })
  id: number | string;

  @ApiProperty({ example: 'john.doe@example.com' })
  @Expose({ groups: ['me', 'admin'] }) // 仅在 me 和 admin 分组序列化时输出
  email: string | null;

  @Exclude({ toPlainOnly: true }) // 永远不输出到响应 JSON 中，防止密码泄露
  password?: string;

  photo?: FileType | null;
  role?: Role | null;
  status?: Status;
  // ...
}
```
> **为什么这样写？**
> 将领域模型独立于持久化库，确保业务实体纯粹。配合 class-transformer 装饰器，可以在框架层自动完成敏感字段隐藏，无需在 Service 层到处手动 `delete user.password`。

### 2. 抽象仓储契约 (`infrastructure/persistence/user.repository.ts`)

```typescript
export abstract class UserRepository {
  abstract create(data: Omit<User, 'id' | 'createdAt' | 'deletedAt' | 'updatedAt'>): Promise<User>;
  abstract findManyWithPagination(options: { filterOptions?: FilterUserDto | null; sortOptions?: SortUserDto[] | null; paginationOptions: IPaginationOptions }): Promise<User[]>;
  abstract findById(id: User['id']): Promise<NullableType<User>>;
  abstract findByIds(ids: User['id'][]): Promise<User[]>;
  abstract findByEmail(email: User['email']): Promise<NullableType<User>>;
  abstract findBySocialIdAndProvider(params: { socialId: User['socialId']; provider: User['provider'] }): Promise<NullableType<User>>;
  abstract update(id: User['id'], payload: DeepPartial<User>): Promise<User | null>;
  abstract remove(id: User['id']): Promise<void>;
}
```
> **为什么这样写？**
> 面向抽象编程。抽象类不仅在 TypeScript 编译期充当类型接口，在运行时还作为 NestJS 依赖注入的 Injection Token，实现业务层与持久化实现的完全解耦。

### 3. 条件模块装配与提供者绑定 (`users.module.ts`)

```typescript
// 根据环境变量读取当前数据库类型（relational 还是 document）
const infrastructurePersistenceModule = (databaseConfig() as DatabaseConfig)
  .isDocumentDatabase
  ? DocumentUserPersistenceModule
  : RelationalUserPersistenceModule;

@Module({
  imports: [infrastructurePersistenceModule, FilesModule],
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService, infrastructurePersistenceModule],
})
export class UsersModule {}
```
> **为什么这样写？**
> 借助 NestJS 的动态模块组装能力，在模块编译阶段决定将哪个持久化模块（TypeORM 或 Mongoose）载入应用。持久化模块内部通过 `{ provide: UserRepository, useClass: UsersRelationalRepository }` 绑定具体的实现类。

### 4. 仓储实现的差异：软删除 vs 硬删除

- **关系型（TypeORM）**：
  ```typescript
  async remove(id: User['id']): Promise<void> {
    await this.usersRepository.softDelete(id); // 仅填充 deletedAt 时间戳，数据物理保留
  }
  ```
- **文档型（Mongoose）**：
  ```typescript
  async remove(id: User['id']): Promise<void> {
    await this.usersModel.deleteOne({ _id: id.toString() }); // 物理硬删除
  }
  ```

---

## 🔗 与其他模块的关系

```text
               ┌─────────────┐
               │  AppModule  │
               └──────┬──────┘
                      │ imports
         ┌────────────┴────────────┐
         ▼                         ▼
   ┌────────────┐            ┌────────────┐
   │ AuthModule │ ─────────► │UsersModule │
   └────────────┘  (依赖查找) └──────┬─────┘
                                   │ imports
         ┌─────────────────────────┼─────────────────────────┐
         ▼                         ▼                         ▼
   ┌────────────┐            ┌────────────┐            ┌────────────┐
   │FilesModule │            │RolesModule │            │StatusModule│
   └────────────┘            └────────────┘            └────────────┘
```

- **消费模块**：
  - `AuthModule`：登录、注册、社交账号绑定均深度调用 `UsersService`（如 `findByEmail`、`create` 等）。
- **被依赖项**：
  - `FilesModule`：用于校验与关联用户上传的头像文件（`photo`）。
  - `RolesModule` 与 `StatusesModule`：提供角色（admin/user）与状态（active/inactive）的校验与守卫支持。
  - 持久化模块：提供底层的数据库交互能力。

---

## 💡 前端类比

| 后端概念 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| **Domain Model (`User`)** | 前端核心类型接口 (`interface User`) | 不附带任何网络请求库或表单库逻辑的纯业务类型 |
| **DTO (`CreateUserDto`)** | Zod / Yup 表单校验 Schema | 接收前先校验格式（如 email 校验、密码最小长度） |
| **PartialType** | TypeScript 内置工具类型 `Partial<T>` | 将已有的创建字段全部变成更新时的可选字段 |
| **UserRepository (抽象)** | 前端 API 统一适配接口 (`interface UserApiAdapter`) | 规定数据请求契约，屏蔽底层实现 |
| **Relational / Document Repo** | Axios 实现 vs Mock 数据实现 | 相同接口契约下的两套数据源实现 |
| **UserMapper** | 前端数据适配器 (`normalizeUser(apiData)`) | 将后端原始返回结构映射为前端 UI 所需的标准格式 |
| **@Expose / @Exclude** | 前端权限条件渲染 / 数据脱敏管道 | 按角色或上下文展示敏感数据，隐藏内部状态 |
| **RolesGuard** | 前端路由守卫 (`router.beforeEach(requiresRole)`) | 拦截非特定角色的未授权路由访问 |

---

## 🚀 学习建议

1. **第 1 步：阅读 `domain/user.ts` 与 `dto/`**
   - 观察纯实体与 DTO 的区别，理解为什么不能直接把 HTTP 请求体当做数据库模型来用。
2. **第 2 步：跟踪 `users.controller.ts` 的 CRUD 接口**
   - 查看 `@Roles(RoleEnum.admin)` 和 `@SerializeOptions` 装饰器，掌握权限与响应序列化机制。
3. **第 3 步：深入 `users.service.ts` 的业务逻辑**
   - 重点看密码哈希、排重判断和关联实体的查询流程，理解 Service 层的核心职责。
4. **第 4 步：对照 `relational/` 与 `document/` 两个持久化实现**
   - 看看同一个 `UserRepository` 抽象类是如何分别在 SQL（TypeORM 表关联、软删除）和 NoSQL（Mongoose 嵌套子文档、硬删除）中实现的，彻底攻克六边形架构思想！
