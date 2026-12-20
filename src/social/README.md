# 🌐 Social 社交认证共享契约

## 📌 模块简介
`social` 模块不是一个传统的 NestJS 业务模块（没有 `@Module()`、Service 或 Controller），而是一个**跨社交认证的通用接口与数据契约库**。它为 Google、Facebook、Apple 等第三方登录提供标准化的用户资料结构模型和通用 Token 传输载体。

---

## 🗂 目录结构

```text
src/social/
├── interfaces/
│   └── social.interface.ts   # 核心契约：跨所有三方平台的标准用户资料结构定义
└── tokens.ts                 # 传输对象：双 Token 通用输入类（带 class-validator 与 Swagger 装饰器）
```

---

## 🧠 核心概念

对于习惯了在前端处理 API 数据（如 TypeScript + Axios）的开发者来说，后端在对接多方鉴权系统时最核心的设计思想是**适配器模式（Adapter Pattern）与数据归一化（Data Normalization）**：

### 1. 为什么不需要 Module？
NestJS 应用通常由一个个 `@Module()` 组织，但纯类型定义、抽象接口或轻量 DTO 不需要注册进 NestJS 的依赖注入（IoC）容器。将契约保持为“无外部依赖”的纯声明文件，使得任何子模块导入它时都不会产生模块间的循环依赖（Circular Dependency）。

### 2. 数据归一化（Data Normalization）
不同社交平台返回的用户结构完全不同：
- **Google**：唯一 ID 叫 `sub`，名字在 `given_name`，姓氏在 `family_name`；
- **Facebook**：唯一 ID 叫 `id`，名字在 `first_name`，姓氏在 `last_name`；
- **Apple**：唯一 ID 叫 `sub`，且名字只在客户端首次授权时返回，JWT 里只有 `sub` 和 `email`。

如果系统到处充斥着平台各异的字段，业务代码将难以维护。系统在边界处设置了统一契约——`SocialInterface`，所有具体的 `auth-*` 模块都充当适配器，将异构响应“归一化”为标准数据。

### 3. 为什么有 interface 又有 class？
- `social.interface.ts` 是编译期**类型约束（Interface）**，在打包后会被完全擦除，不增加运行时负担，用于模块内部数据流转。
- `tokens.ts` 是运行时**数据载体（Class）**，保留在编译后的 JavaScript 中，以便 NestJS 的验证管道（ValidationPipe）和 Swagger 能够读取反射元数据（Decorators）完成入参校验与文档生成。

### 4. 账号关联信任边界（Trust Boundary）
在第三方登录体系中，最容易出安全事故的是**邮箱账号关联（Account Linking）**。`SocialInterface` 特意设计了 `emailVerified: boolean` 字段：只有被第三方平台强认证过的邮箱，系统才允许与已有账号合并，否则必须拒绝或走独立创建流程。

---

## 🔄 工作流程

虽然本模块本身不运行控制器逻辑，但它在整个社交登录流中充当至关重要的中间枢纽：

```text
各第三方平台原始数据 ──► 各自 auth-* 模块 ──► 归一化为 SocialInterface ──► AuthService 统一入库/签发 JWT
```

1. **入口解析**：各大平台专用模块（如 `auth-google`）接收前端传来的特定参数（如 `idToken` 或 `accessToken`）。
2. **三方验证**：各模块调用第三方 SDK 或官方 REST API 校验 Token 的真实性与有效性。
3. **格式归一**：各模块将平台异构字段清洗提取，封装成符合 `SocialInterface` 契约的标准对象。
4. **统一入库**：各模块将包装好的 `SocialInterface` 移交给 `AuthService.validateSocialLogin`，完成本地用户的查重、建号与 JWT 签发。

---

## 📝 关键代码解读

### 1. 统一社交资料契约 (`interfaces/social.interface.ts`)

```typescript
export interface SocialInterface {
  id: string;              // 第三方平台上的唯一用户标识（如 Google 的 sub、FB 的 id）
  firstName?: string;      // 名字
  lastName?: string;       // 姓氏
  email?: string;          // 邮箱（注意：部分平台或用户未勾选授权时可能为空）
  emailVerified: boolean;  // 邮箱是否经过该平台严格验证（关键安全字段）
}
```

> **为什么这样写？**
> - **安全性隔离（`emailVerified`）**：字段必须强制为 `boolean`。如果一个第三方平台没有验证该邮箱真实性，系统绝不能直接将其作为主邮箱关联，否则会导致账号劫持风险。
> - **最小通用字段集**：仅保留不同社交平台最大公约数的字段，避免把特定平台的脏字段（如 Facebook 的朋友列表、Apple 的授权流水号）渗透到核心领域模型中。

### 2. 双 Token 通用模型 (`tokens.ts`)

```typescript
export class Tokens {
  @ApiProperty()
  @IsNotEmpty()
  token1: string;

  @Allow()
  @ApiProperty()
  token2?: string;
}
```

> **为什么这样写？**
> - **适配多 Token 场景**：在某些特殊的授权流程中，前端可能需要同时提交两组凭据（例如 `accessToken` + `refreshToken`，或 `authorization_code` + `state`）。
> - **装饰器支持**：使用 `class` 而非 `type`，让 `@ApiProperty()` 可以为 Swagger UI 暴露 API 规范，同时 `@IsNotEmpty()` 允许 NestJS 全局管道在请求进入 Controller 之前拦截非法空参数。
> - **优雅的灵活性**：`token1` 必填而 `token2` 选填，使用 `@Allow()` 确保在全局开启了 `whitelist: true` 的白名单过滤模式下，未提供验证装饰器的可选属性不会被 NestJS 自动剥离（strip）。

---

## 🔗 与其他模块的关系

```text
       ┌───────────────┐
       │  src/social   │ ◄─── 提供 SocialInterface / Tokens 契约
       └───────┬───────┘
               │ 实现契约 / 转换为契约
   ┌───────────┼───────────┐
   ▼           ▼           ▼
auth-google  auth-fb   auth-apple
   │           │           │
   └───────────┼───────────┘
               │ 统一将 SocialInterface 传入
               ▼
          src/auth
   (validateSocialLogin)
```

- **上游消费方（适配器实现）**：
  - `auth-google.service.ts`：将 Google Payload 映射为 `SocialInterface`。
  - `auth-facebook.service.ts`：将 Facebook Graph API 结果映射为 `SocialInterface`。
  - `auth-apple.service.ts`：将 Apple ID Token 解析结果与前端补充数据映射为 `SocialInterface`。
- **下游处理方（业务消费者）**：
  - `src/auth/auth.service.ts`：接收任意平台的 `SocialInterface`，执行用户查重、邮箱关联、自动注册与系统 JWT 下发。

---

## 💡 前端类比

| 后端概念 / 文件 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| `social.interface.ts` | `src/types/auth.d.ts` 或 Monorepo 的 `@shared/types` | 前端多个页面或组件共享的基础 TypeScript 类型声明，纯编译期使用 |
| 数据归一化处理 | 前端 API 响应拦截器（Response Interceptor） | 请求不同后台接口后，将其抹平为前端统一的数据模型再放入 Pinia / Redux |
| `Tokens` class | Zod / Yup 校验 Schema | 类似前端表单校验 Schema，同时在运行时和编译期生效 |
| 无 Module 设计 | 前端单纯的 `utils/` 或 `types/` 目录 | 纯工具/类型库，随处导入而无需经过特定框架 Context/Provider 注册 |

---

## 🛠 新增社交登录开发指南

如果未来项目需要接入 GitHub、Twitter、微信等新的第三方登录渠道，遵循此契约的扩展步骤极为清晰：

1. **创建新模块目录**：例如 `src/auth-github/`。
2. **实现专用校验**：编写 `auth-github.service.ts` 调用 GitHub OAuth API 换取用户信息。
3. **适配数据契约**：将 GitHub 返回的 `id`、`login`（作为名字）、`email` 格式化为 `SocialInterface` 对象。
4. **委托统一认证**：调用 `this.authService.validateSocialLogin('github', socialData)` 即可，无需修改现有的用户数据库逻辑。

---

## 🚀 学习建议

1. **先看契约**：先阅读 `interfaces/social.interface.ts`，理解无论对接何种三方服务，后端最终需要的用户数据最小集是什么。
2. **横向对比**：打开 `src/auth-google`、`src/auth-facebook` 和 `src/auth-apple` 的 Service 文件，看它们各自如何通过不同的技术手段将原始数据拼装成 `SocialInterface`。
3. **闭环追踪**：阅读 `src/auth/auth.service.ts` 中的 `validateSocialLogin()`，了解拿到标准化的 `SocialInterface` 后，后端是如何安全地进行账号绑定与用户持久化的。
