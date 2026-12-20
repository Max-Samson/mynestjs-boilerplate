# 🌐 NestJS Boilerplate — 架构总览与学习路线图

> 本文档专为熟悉 TypeScript 的前端开发者设计，帮助你快速理解 NestJS 核心设计思想、项目六边形架构以及渐进式学习路径。

---

## 📌 1. 项目总体介绍

这是一个面向生产环境的工业级 **NestJS 11+ REST API 脚手架**，核心亮点在于**同时支持两种数据库持久化体系**：
- **关系型数据库（Relational）**：PostgreSQL + TypeORM
- **文档型数据库（Document）**：MongoDB + Mongoose

通过环境变量 `DATABASE_CLIENT`，项目可以在 PostgreSQL 与 MongoDB 之间无缝切换，而无需修改任何上层业务逻辑代码。这种高内聚、低耦合的能力得益于严格的**六边形架构（Hexagonal Architecture / Ports & Adapters）**设计。

---

## 🏗️ 2. 整体架构与六边形分层

项目遵循**依赖倒置原则（Dependency Inversion Principle, DIP）**：高层业务逻辑（Service）绝不直接依赖底层数据库技术细节（TypeORM / Mongoose），而是依赖抽象的接口契约（Repository Port）。

```text
               ┌────────────────────────────────────────────────────────┐
               │                     HTTP Request                       │
               └──────────────────────────┬─────────────────────────────┘
                                          │
                                          ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│ [API 适配层 / Controller]                                                     │
│ - 接收路由请求、解析参数                                                         │
│ - 使用 DTO (class-validator) 执行参数校验与类型转换                              │
└─────────────────────────────────────────┬─────────────────────────────────────┘
                                          │ 调用
                                          ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│ [核心领域层 / Service & Domain Model]                                          │
│ - 纯业务逻辑编排，无任何 ORM 耦合                                               │
│ - 仅依赖 UserRepository (抽象端口 Port)                                       │
└─────────────────────────────────────────┬─────────────────────────────────────┘
                                          │ 依赖接口契约 (DIP)
                                          ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│ [仓储端口 / Repository Port] (TypeScript 抽象类)                              │
│ abstract class UserRepository { findById(...); create(...); }                 │
└───────────────────▲───────────────────────────────────────▲───────────────────┘
                    │ 实现 (implements)                      │ 实现 (implements)
    ┌───────────────┴───────────────┐       ┌───────────────┴───────────────┐
    │  Relational Adapter (TypeORM) │       │  Document Adapter (Mongoose)  │
    │  - UserRelationalRepository   │       │  - UserDocumentRepository     │
    │  - UserEntity (PostgreSQL)    │       │  - UserSchema (MongoDB)       │
    │  - Entity ⇄ Domain Mapper     │       │  - Schema ⇄ Domain Mapper     │
    └───────────────────────────────┘       └───────────────────────────────┘
```

### 核心分层说明
1. **Controller**：负责 HTTP 通信，类比前端页面路由处理，做入参校验和格式转换。
2. **Service**：业务核心大脑，类比前端的状态管理层（Pinia Actions），处理数据业务流。
3. **Repository Port**：抽象仓储契约，定义了“需要什么能力”，不关心“怎么存储”。
4. **Adapter**：具体数据库适配器，将数据库专用实体（Entity/Schema）与纯领域对象（Domain Object）相互转换。

---

## 🗂️ 3. src/ 目录概览

```text
src/
├── config/             # 全局配置模块（基于 class-validator 的强类型环境配置）
├── database/           # 数据库基础设施（连接配置、TypeORM 迁移与 Seed 数据）
├── auth/               # 认证核心（邮箱登录/注册、JWT Access/Refresh Token 生命周期）
├── auth-google/        # Google OAuth2 社交登录
├── auth-facebook/      # Facebook 社交登录
├── auth-apple/         # Apple 登录
├── users/              # 用户管理 CRUD（标准六边形架构典型参考实现）
├── session/            # 会话与 Refresh Token 管理（支持多设备单点登出）
├── mail/               # 邮件业务模块（邮件模板渲染与多语言邮件发送）
├── mailer/             # 邮件传输底层适配器（Nodemailer SMTP 发送实现）
├── files/              # 文件上传与管理（支持本地存储与 AWS S3 / S3 预签名直传）
├── home/               # 健康检查与根路由响应
├── i18n/               # 多语言国际化资源目录（支持多语种错误信息与提示）
├── social/             # 社交登录通用类型契约与 Token DTO
├── roles/              # 角色枚举、@Roles() 装饰器与 RolesGuard 守卫
├── statuses/           # 用户状态枚举（如 active, inactive）
├── utils/              # 全局通用工具（分页辅助、序列化拦截器、DTO 基类等）
├── app.module.ts       # 根模块（组装所有功能模块与依赖注入容器）
└── main.ts             # 应用程序总入口（启动服务器与配置全局中间件）
```

---

## 🚦 4. 入口文件说明 (main.ts)

`src/main.ts` 是整个后端应用的启动总入口，类比前端 SPA 应用的 `main.ts`（Vue）或 `index.tsx`（React），负责初始化核心插件与全局安全规则：

```typescript
// 核心启动流程简析 (src/main.ts)
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const configService = app.get(ConfigService<AllConfigType>);

  // 1. 安全加固：Helmet 保护常见 HTTP 头漏洞
  app.use(helmet({ contentSecurityPolicy: false }));

  // 2. 跨域配置：根据环境变量动态设置允许的 Origin
  app.enableCors({ origin: configService.getOrThrow('app.corsOrigins', { infer: true }) });

  // 3. API 统一前缀与版本控制：/api/v1/...
  app.setGlobalPrefix(configService.getOrThrow('app.apiPrefix', { infer: true }), { exclude: ['/'] });
  app.enableVersioning({ type: VersioningType.URI });

  // 4. 全局数据校验：自动执行 class-validator 规则
  app.useGlobalPipes(new ValidationPipe(validationOptions));

  // 5. 响应序列化与 Promise 解析：过滤 @Exclude() 敏感字段（如 password）
  app.useGlobalInterceptors(
    new ResolvePromisesInterceptor(),
    new ClassSerializerInterceptor(app.get(Reflector)),
  );

  // 6. Swagger API 文档生成器（访问 /docs）
  const document = SwaggerModule.createDocument(app, options);
  SwaggerModule.setup('docs', app, document);

  await app.listen(configService.getOrThrow('app.port', { infer: true }));
}
```

---

## 🧩 5. 根模块说明 (app.module.ts)

`app.module.ts` 是 NestJS 依赖注入（IoC）系统的总中枢，类比前端由 Vite/Webpack 组织的主应用配置：

- **配置加载**：`ConfigModule.forRoot` 全局加载各类配置工厂函数。
- **动态数据库选择**：读取 `databaseConfig().isDocumentDatabase`，动态决定加载 `TypeOrmModule` 还是 `MongooseModule`。
- **国际化配置**：`I18nModule.forRootAsync` 绑定 `HeaderResolver`，优先从请求头 `x-custom-lang` 解析客户端语言。
- **模块集成**：组装所有子业务模块（`UsersModule`, `AuthModule`, `FilesModule` 等）。

```typescript
// 动态数据库分支装配关键代码 (src/app.module.ts)
const infrastructureDatabaseModule = (databaseConfig() as DatabaseConfig).isDocumentDatabase
  ? MongooseModule.forRootAsync({ useClass: MongooseConfigService })
  : TypeOrmModule.forRootAsync({
      useClass: TypeOrmConfigService,
      dataSourceFactory: async (options: DataSourceOptions) => new DataSource(options).initialize(),
    });
```

---

## 💡 6. 前端开发者过渡指南

| 后端概念 (NestJS) | 前端等价物 / 类比 | 职责说明 |
| :--- | :--- | :--- |
| **Controller** | 路由页面 / API Route 处理函数 | 接收客户端请求，解析 URL/Body/Query 参数，返回响应 |
| **Service** | 业务逻辑层 / Pinia Actions / Redux Thunk | 处理具体业务逻辑，不关心展示与网络协议 |
| **Module** | 特性模块 / Feature 组织包 | 声明私有提供者与导出对外的公共依赖服务 |
| **DTO (Data Transfer Object)** | TypeScript 接口 + Zod / Yup 校验 Schema | 规定客户端传入数据的结构，并做运行时类型校验与转换 |
| **Guard (守卫)** | 路由守卫 (Vue Router `beforeEach`) | 拦截未登录或权限不足的非法请求（如 JWT 验证、角色检查） |
| **Interceptor (拦截器)** | Axios 拦截器 (Request/Response Interceptor) | 在请求前后注入切面逻辑，如响应结构转换、敏感字段过滤、耗时统计 |
| **Pipe (管道)** | 表单数据清洗器 / 类型强制转换函数 | 校验入参格式是否合法（如将字符串转换为整数，或抛出 422 错误） |
| **Decorator (装饰器)** | 高阶组件 (HOC) / 函数装饰器 | 以声明式元数据方式为类或方法注入能力（如 `@Get()`, `@UseGuards()`）|
| **Dependency Injection (DI)** | React Context / Vue `provide/inject` | 无需手动 `new Service()`，容器自动根据构造函数签名单例注入实例 |
| **Repository (仓储)** | 前端 API Client / SDK 数据持久层 | 封装数据读写细节，向业务层暴露纯粹的领域操作接口 |

---

## 🚀 7. 推荐学习路线

建议按照**“从无状态工具 → 核心业务架构 → 复杂安全与认证”**的渐进顺序阅读学习：

```text
  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
  │  1. home/    │ ───► │  2. config/  │ ───► │ 3. database/ │
  │ (最简三层结构)│      │(强类型环境变量)│     │(连接与数据迁移)│
  └──────────────┘      └──────────────┘      └──────────────┘
                                                      │
  ┌──────────────┐      ┌──────────────┐              ▼
  │  6. users/   │ ◄─── │  5. utils/   │ ◄─── ┌──────────────┐
  │(六边形标准范式)│      │(拦截器与分页器)│      │4. roles/status│
  └──────┬───────┘      └──────────────┘      │(守卫与枚举状态)│
         │                                    └──────────────┘
         ▼
  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
  │ 7. session/  │ ───► │   8. auth/   │ ───► │9. mail/mailer│
  │(双 Token 机制)│     │(Passport 策略)│     │(业务与传输解耦)│
  └──────────────┘      └──────────────┘      └──────┬───────┘
                                                     │
                        ┌──────────────┐             ▼
                        │11. social/auth* ◄── ┌──────────────┐
                        │(第三方 OAuth2)│      │ 10. files/   │
                        └──────────────┘      │(本地与 S3 驱动)│
                                              └──────────────┘
```

1. **`home/`**：只有 Controller、Service、Module，没有数据库交互，是建立 NestJS 心智模型的起点。
2. **`config/`**：学习如何用 `class-validator` 给 `.env` 添加强类型约束。
3. **`database/`**：理解 TypeORM 与 Mongoose 的配置差异，学习如何执行迁移与种子数据。
4. **`roles/` & `statuses/`**：掌握装饰器 `@Roles()` 和 `RolesGuard` 的配合方式。
5. **`utils/`**：了解响应序列化、分页数据结构和通用工具。
6. **`users/`**：**最重要的核心模块**。完整阅读 `domain/`、`dto/`、`infrastructure/`，彻底掌握六边形端口-适配器模式。
7. **`session/`**：学习会话持久化与刷新令牌的生命周期。
8. **`auth/`**：理解 Passport JWT 策略、用户鉴权与密码哈希加盐机制。
9. **`mail/` & `mailer/`**：掌握业务邮件生成与 Nodemailer 传输层的清晰拆分。
10. **`files/`**：学习支持本地磁盘与 AWS S3 / 预签名直传的多驱动文件架构。
11. **`social/` & `auth-google/`, `auth-facebook/`, `auth-apple/`**：学习第三方登录对接的标准化模式。

---

## 📝 8. 关键设计模式解读

### 1. 端口与适配器解耦 (DIP 依赖倒置)
在 `users.service.ts` 中，业务逻辑仅依赖抽象类：
```typescript
// 业务层只依赖抽象端口，绝不导入 TypeORM 或 Mongoose
export class UsersService {
  constructor(private readonly usersRepository: UserRepository) {}
}
```
运行时由 `users.module.ts` 动态注入对应的具体实现。这意味着如果要替换底层数据库，`UsersService` 零修改。

### 2. 领域模型（Domain）与持久化模型（Entity/Schema）分离
数据库表的字段可能随着 ORM 改动，而领域的业务实体应保持稳定：
```typescript
// infrastructure/persistence/relational/mappers/user.mapper.ts
// Mapper 负责在 TypeORM Entity 与 Domain Object 之间双向纯函数映射
export class UserMapper {
  static toDomain(raw: UserEntity): User { ... }
  static toPersistence(user: User): UserEntity { ... }
}
```
这样既保证了 ORM 装饰器不会污染纯领域代码，又避免了领域逻辑泄露到数据库层。
