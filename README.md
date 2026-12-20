# NestJS Enterprise REST API Boilerplate 🚀

企业级 NestJS 11 RESTful API 后端启动模版，面向现代全栈开发设计。原生支持 **关系型数据库（PostgreSQL / TypeORM）** 与 **文档型数据库（MongoDB / Mongoose）** 无缝热插拔切换，遵循**六边形架构（Hexagonal Architecture / 端口-适配器模式）**，开箱即用集成企业级身份认证、会话轮转、RBAC 权限守卫、多渠道社交登录、多驱动文件上传以及本地邮件调试环境。

---

## 目录 <!-- omit in toc -->

- [🛠 技术栈一览](#-技术栈一览)
- [🏛 项目架构设计](#-项目架构设计)
- [🧩 核心功能模块与业务逻辑](#-核心功能模块与业务逻辑)
- [🌐 本地调试地址与服务端口速查](#-本地调试地址与服务端口速查)
- [🚀 快速上手与环境配置](#-快速上手与环境配置)
- [💻 常用调试与运行命令速查](#-常用调试与运行命令速查)
- [🗄 数据库迁移与种子数据](#-数据库迁移与种子数据)
- [⚡️ CLI 代码生成器](#️-cli-代码生成器)
- [📖 模块学习指南（针对前端开发者）](#-模块学习指南针对前端开发者)
- [📄 开源协议](#-开源协议)

---

## 🛠 技术栈一览

| 维度 | 技术选型 | 说明 |
|---|---|---|
| **核心框架** | NestJS 11 + Express + TypeScript 5.9 | 模块化 IoC 容器、依赖注入、支持 SWC 极速编译 |
| **持久层（关系型）** | TypeORM 0.3 + PostgreSQL 17 | 遵循 Code-First 迁移规范、连接池调优、软删除支持 |
| **持久层（文档型）** | Mongoose 9 + MongoDB 8 | 模式验证、子文档嵌套、索引优化 |
| **身份认证与鉴权** | Passport + JWT + Bcrypt | Access + Refresh Token 双令牌、会话 Hash 轮转重放拦截 |
| **RBAC 权限控制** | 自定义 `@Roles()` 装饰器 + `RolesGuard` | 细粒度接口级基于角色的访问控制 |
| **社交登录** | Google Auth Library / Facebook Graph / Apple Sign-In | 统一第三方 OAuth 2.0 资料归一化 |
| **文件管理** | Multer + AWS SDK v3 (`@aws-sdk/client-s3`) | 支持 Local 本地存储、S3 直传、S3 客户端预签名直传（Presigned URL） |
| **邮件系统** | Nodemailer + Handlebars + Maildev | 异步 HTML 模板渲染、多语言支持、本地免发真信调试 Web 客户端 |
| **国际化 (i18n)** | `nestjs-i18n` 10 | 7 国语言支持（ar/en/es/fr/hi/uk/zh），基于请求头动态解析 |
| **API 接口规范** | Swagger / OpenAPI 3 (`@nestjs/swagger`) | 接口文档实时生成、请求响应 DTO 模式声明、Bearer 鉴权调试 |
| **安全加固** | Helmet + CORS + Class-Validator + Class-Transformer | HTTP 安全头响应、422 嵌套入参递归校验、出参敏感字段自动脱敏 |
| **代码生成 CLI** | Hygen | 一键同步生成双数据库 Entity/Schema、DTO、Service、Controller |

---

## 🏛 项目架构设计

本项目采用 **六边形架构（Hexagonal Architecture，即 Ports & Adapters）**。核心理念是**将核心业务领域逻辑与底层数据库/外部服务完全解耦**。

### 1. 分层模型图

```
客户端请求 (HTTP / REST)
       │
       ▼
┌────────────────────────────────────────────────────────┐
│ 控制器层 (Controller)                                  │  ← 负责入参校验 (DTO)、路由定义、Swagger 声明
└──────────────────────────┬─────────────────────────────┘
                           │ 调用业务方法
                           ▼
┌────────────────────────────────────────────────────────┐
│ 领域服务层 (Service)                                   │  ← 纯业务逻辑，不依赖具体 ORM 库
└──────────────┬───────────────────────────┬─────────────┘
               │                           │
               ▼                           ▼
┌──────────────────────────────┐  ┌──────────────────────┐
│ 领域模型 (Domain Model)      │  │ 抽象仓储契约 (Port)   │  ← Abstract Class 定义规范
│ src/users/domain/user.ts     │  │ UserRepository       │
└──────────────────────────────┘  └──────────┬───────────┘
                                             │
                      ┌──────────────────────┴──────────────────────┐
                      ▼                                             ▼
       ┌──────────────────────────────┐              ┌──────────────────────────────┐
       │ 关系型适配器 (Relational)     │              │ 文档型适配器 (Document)       │
       │ (TypeORM + PostgreSQL)       │              │ (Mongoose + MongoDB)         │
       ├──────────────────────────────┤              ├──────────────────────────────┤
       │ • UserEntity (表结构注解)    │              │ • UserSchema (文档结构注解)  │
       │ • UserMapper (Domain ↔ DB)   │              │ • UserMapper (Domain ↔ DB)   │
       │ • UsersRelationalRepository  │              │ • UsersDocumentRepository    │
       └──────────────────────────────┘              └──────────────────────────────┘
```

### 2. 核心架构收益
- **数据库无感切换**：启动时根据环境变量 `DATABASE_TYPE=postgres|mongodb` 自动装配对应持久化模块，Service 业务代码无需任何改动。
- **高可测试性**：单元测试时只需提供 Mock 的 Repository 实例，无需启动真实数据库。
- **清晰的代码分工**：输入输出遵循 DTO，内部流转遵循 Domain，持久化遵循 Entity/Schema，职责边界极为分明。

---

## 🧩 核心功能模块与业务逻辑

每个功能目录均配备专属中文详细文档：

| 模块目录 | 业务定位与核心逻辑 | 详细文档 |
|---|---|:---:|
| [`src/auth/`](src/auth/) | **安全与认证中枢**：邮箱账号密码注册、邮件激活、登录、双令牌签发、动态密码哈希密钥（无需存库的自失效找回密码链接）、个人资料修改与注销。 | [📖 查阅](src/auth/README.md) |
| [`src/session/`](src/session/) | **会话状态追踪**：维护设备登录会话。支持基于随机 Hash 的刷新令牌原子轮转（防重放检测）、多设备同时登录、单设备登出与踢除其他设备。 | [📖 查阅](src/session/README.md) |
| [`src/users/`](src/users/) | **用户管理中心（标准六边形范本）**：管理员级用户增删改查、无限滚动分页查询、角色状态关联过滤，展示了完整的 Port/Adapter 落地结构。 | [📖 查阅](src/users/README.md) |
| [`src/roles/`](src/roles/) | **RBAC 授权控制**：定义 `admin(1)` / `user(2)` 枚举，通过自定义 `@Roles()` 装饰器与 `RolesGuard` 守卫实现声明式接口访问权限拦截。 | [📖 查阅](src/roles/README.md) |
| [`src/statuses/`](src/statuses/) | **生命周期状态**：定义 `active(1)` / `inactive(2)` 枚举，结合邮箱激活流程控制账号的准入状态。 | [📖 查阅](src/statuses/README.md) |
| [`src/auth-google/`](src/auth-google/)<br>[`src/auth-facebook/`](src/auth-facebook/)<br>[`src/auth-apple/`](src/auth-apple/) | **三方社交登录**：验证前端传入的第三方凭据（IdToken / AccessToken），清洗提取为统一的 `SocialInterface`，交由 AuthService 统一接驳建档。 | [📖 Google](src/auth-google/README.md)<br>[📖 Facebook](src/auth-facebook/README.md)<br>[📖 Apple](src/auth-apple/README.md) |
| [`src/files/`](src/files/) | **多驱动文件系统**：支持 Local 本地文件、AWS S3 传统上传，以及客户端 S3 预签名直传（Presigned URL），在模型层自动计算可访问 URL。 | [📖 查阅](src/files/README.md) |
| [`src/mail/`](src/mail/) & [`src/mailer/`](src/mailer/) | **分层邮件服务**：Mailer 负责底层 SMTP 传输与 Handlebars 渲染；Mail 负责业务级链接拼装与多语言文案集成。 | [📖 Mail](src/mail/README.md)<br>[📖 Mailer](src/mailer/README.md) |
| [`src/config/`](src/config/) & [`src/database/`](src/database/) | **配置与数据库驱动**：8 大命名空间配置校验、Fail-Fast 启动检查、TypeORM/Mongoose 动态工厂与数据迁移。 | [📖 Config](src/config/README.md)<br>[📖 Database](src/database/README.md) |
| [`src/utils/`](src/utils/) | **底层公共工具包**：422 嵌套表单验证错误递归格式化、深层 Promise 解析拦截器、双数据库实体基类、无限滚动分页包装器等。 | [📖 查阅](src/utils/README.md) |

---

## 🌐 本地调试地址与服务端口速查

启动项目及 Docker 辅助容器后，可直接在浏览器中打开以下调试控制台：

| 调试服务 | 访问地址 | 默认账号 / 凭证 | 用途说明 |
|---|---|---|---|
| **Swagger 接口文档** | [http://localhost:3001/docs](http://localhost:3001/docs) | 点击右上方 `Authorize` 输入 Bearer Token | 交互式 API 调试、Schema 结构查看、直接发送请求 |
| **API 服务根地址** | [http://localhost:3001/api/v1](http://localhost:3001/api/v1) | — | 业务接口全局统一前缀（带有 v1 URI 语义版本） |
| **服务存活健康检查** | [http://localhost:3001](http://localhost:3001) | — | 根路由探针，返回当前应用名称与状态 |
| **Maildev 邮件捕获客户端** | [http://localhost:1080](http://localhost:1080) | 无需密码 | **本地邮件调试 Web 界面**，捕获系统发出的所有激活/重置邮件，无需真实邮箱 |
| **Adminer (PostgreSQL 管理)** | [http://localhost:8080](http://localhost:8080) | 系统: PostgreSQL<br>服务器: `postgres`<br>用户: `root`<br>密码: `secret`<br>数据库: `api` | 轻量级关系型数据库 Web 客户端，直接查看/修改数据表 |
| **Mongo-Express (MongoDB 管理)** | [http://localhost:8081](http://localhost:8081) | 账号: `root`<br>密码: `secret` | 官方 Web 端 MongoDB 管理控制台，在线检索/编辑文档集合 |
| **本地文件静态预览** | `http://localhost:3001/api/v1/files/:path` | — | 当 `FILE_DRIVER=local` 时访问上传到本地磁盘的文件 |
| **Node.js 调试协议端口** | `localhost:9229` | Chrome DevTools / VS Code Debugger | 当使用 `npm run start:debug` 启动时监听的断点调试端口 |

---

## 🚀 快速上手与环境配置

### 1. 环境准备
- **Node.js**: `>= 20.0.0`
- **npm**: `>= 10.0.0`
- **Docker & Docker Compose**: 用于快速启动数据库与调试容器

### 2. 初始化与配置

根据你想使用的数据库类型，复制对应环境配置文件为 `.env`：

```bash
# 方案 A：使用 PostgreSQL 关系型数据库
cp env-example-relational .env

# 方案 B：使用 MongoDB 文档型数据库
cp env-example-document .env
```

### 3. 一键启动基础设施 (Docker)

```bash
# 启动 PostgreSQL + Adminer + Maildev
docker compose up -d

# 或者启动 MongoDB + Mongo-Express + Maildev
docker compose -f docker-compose.document.yaml up -d
```

### 4. 运行种子数据并启动应用

```bash
# 安装依赖
npm install

# 写入初始种子数据（管理员账号、初始角色与状态）
# PostgreSQL 环境执行：
npm run seed:run:relational
# MongoDB 环境执行：
npm run seed:run:document

# 启动开发服务器（热更新模式）
npm run start:dev
```

启动完成后，打开 [http://localhost:3001/docs](http://localhost:3001/docs) 即可开始使用 Swagger 调试接口！

> **默认管理员账号**：
> - 邮箱：`admin@example.com`
> - 密码：`secret`

---

## 💻 常用调试与运行命令速查

### 开发与编译调试

```bash
# 标准开发热更新启动
npm run start:dev

# 使用 SWC 极速编译器开发热更新启动（大项目冷启动提速 5-10 倍）
npm run start:swc

# 监听模式断点调试启动（开启 9229 端口，可直接在 VS Code 或 Chrome 挂载调试）
npm run start:debug

# 生产环境编译构建
npm run build

# 生产环境制品启动
npm run start:prod
```

### 代码质量与格式化

```bash
# ESLint 代码静态规范检查并自动修复
npm run lint

# Prettier 全局格式化
npm run format
```

### 自动化测试

```bash
# 运行单元测试
npm run test

# 单元测试监视模式
npm run test:watch

# 收集单测覆盖率报告
npm run test:cov

# 运行 E2E 端到端集成测试
npm run test:e2e

# 在隔离 Docker 容器中跑完完整 E2E 测试全套流程（PostgreSQL）
npm run test:e2e:relational:docker

# 在隔离 Docker 容器中跑完完整 E2E 测试全套流程（MongoDB）
npm run test:e2e:document:docker
```

---

## 🗄 数据库迁移与种子数据

针对 **PostgreSQL / TypeORM**，项目支持严谨的迁移机制：

```bash
# 根据实体变更自动分析并生成新的 Migration 迁移文件
npm run migration:generate -- src/database/migrations/YourMigrationName

# 手工创建一个空的迁移文件模版
npm run migration:create -- src/database/migrations/YourMigrationName

# 执行未运行的数据库迁移
npm run migration:run

# 回滚最近一次执行的迁移
npm run migration:revert

# 清空数据库所有表结构（危险操作，仅限开发环境重置）
npm run schema:drop

# 运行种子数据写入
npm run seed:run:relational
# 创建新的种子数据模版
npm run seed:create:relational
```

针对 **MongoDB / Mongoose**：
```bash
# 运行文档数据库种子数据
npm run seed:run:document
# 创建文档数据库种子模版
npm run seed:create:document
```

---

## ⚡️ CLI 代码生成器

无需手工繁琐地复制粘贴代码，使用内置的 Hygen CLI 即可一键生成满足六边形架构规范的资源与属性：

```bash
# 交互式生成全套 CRUD 资源（自动同时创建 Relational 与 Document 双实现、DTO、Service、Controller）
npm run generate:resource:all-db

# 仅生成 TypeORM/Postgres 资源
npm run generate:resource:relational

# 仅生成 Mongoose/Mongo 资源
npm run generate:resource:document

# 向现有实体同时为两种数据库添加新字段/属性（同步修改 DTO、Entity、Schema、Mapper）
npm run add:property:to-all-db
```

---

## 📖 模块学习指南（针对前端开发者）

如果你是一名熟悉 TypeScript / 前端开发，刚刚上手 NestJS 的工程师，以下概念对照表将帮助你迅速建立后端直觉：

| 前端技术概念 | NestJS 对应技术 | 本项目中的具体体现 |
|---|---|---|
| **页面路由 / Loader** | `@Controller()` | `src/users/users.controller.ts` 定义 URL 与 HTTP Method |
| **API 请求层 / Service** | `@Injectable() Service` | `src/users/users.service.ts` 处理纯业务与数据流转 |
| **状态组织 / 模块划分** | `@Module()` | 各目录下的 `*.module.ts`，组装 Controller 与 Provider |
| **Zod / TS Interface 校验** | DTO + `class-validator` | `src/users/dto/create-user.dto.ts`，请求入参白名单与规则校验 |
| **路由守卫 (beforeEach)** | `CanActivate Guard` | `src/roles/roles.guard.ts`，检查 Token 合法性与角色权限 |
| **Axios 请求/响应拦截器** | `NestInterceptor` | `src/utils/serializer.interceptor.ts`，解析深层 Promise 与脱敏 |
| **环境变量 (import.meta.env)** | `ConfigService` | `src/config/app.config.ts`，强类型验证与全局配置注入 |
| **前端类型定义 (types/)** | Domain 领域模型 | `src/users/domain/user.ts`，与数据库实现无关的核心实体模型 |
| **接口数据转换 (Adapter)** | Mapper 映射器 | `src/users/infrastructure/persistence/.../user.mapper.ts` |

👉 **完整学习地图与入门指引，请阅读 [src/README.md](src/README.md)**。

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。
