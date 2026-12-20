# 🍏 Auth Apple 苹果社交登录模块

## 📌 模块简介
`auth-apple` 模块负责“Sign in with Apple（通过 Apple 登录）”的服务端验证与接入，利用 `apple-signin-auth` 库校验 JWT ID Token，并针对 Apple 特有的非标数据结构（如字符串类型的 `email_verified` 与仅首次返回的用户姓名）做边界处理与数据对齐。

---

## 🗂 目录结构

```text
src/auth-apple/
├── config/
│   ├── apple-config.type.ts        # Apple 配置类型声明 (appAudience: string[])
│   └── apple.config.ts             # 解析 APPLE_APP_AUDIENCE JSON 数组的环境变量配置
├── dto/
│   └── auth-apple-login.dto.ts     # 登录入参 DTO（包含 idToken 与可选的 firstName, lastName）
├── auth-apple.controller.ts        # REST 控制器，暴露 POST /api/v1/auth/apple/login 端点
├── auth-apple.module.ts            # NestJS 模块容器，装配依赖与服务
└── auth-apple.service.ts           # 核心服务：调用库验签、修复 Apple 特有字段并归一化
```

---

## 🧠 核心概念

对于前端开发者而言，Sign in with Apple 是所有主流第三方登录中最特殊、坑点最多的一个：

- **多客户端受众（Audience 数组）**：同一个项目通常有 iOS Native App Bundle ID（如 `com.mycompany.app`）和 Web 端 Service ID（如 `com.mycompany.web`）。因此后端的 `APPLE_APP_AUDIENCE` 必须配置为 JSON 数组字符串，以同时允许来自 iOS 原生或 Web 端发起的登录。
- **特异点 1：布尔值与字符串混淆的 `email_verified`**：Apple 的规范存在历史遗留特异性，其 JWT Claim 中的 `email_verified` 字段可能是真实的布尔值（`true` / `false`），也可能是**字符串字面量**（`"true"` / `"false"`）。代码必须同时兼容两者，任何其他值都必须判定为未验证。
- **特异点 2：姓名仅首次授权返回**：Apple 出于极其严格的隐私政策，**用户姓名（`firstName` / `lastName`）只在用户第一次点击授权时由 Apple 客户端 SDK 返回**，后续登录或生成的 ID Token 载荷中根本不包含姓名！因此姓名必须由客户端前端在首次拿到后通过 DTO 传递给后端，而不能指望从 Token 解出。
- **隐藏邮箱机制（Private Relay）**：用户登录时若勾选“隐藏我的邮箱”，Apple 会生成一个以 `@privaterelay.appleid.com` 结尾的匿名中继邮箱，后端系统对此应正常当作常规邮箱处理。
- **JSON 环境变量安全解析**：通过在 NestJS 的 Config 管道中使用 `@IsJSON()` 校验器，确保 `.env` 中的 `APPLE_APP_AUDIENCE` 符合 JSON 语法格式，启动即安全。

---

## 🔄 工作流程

```text
[前端 Web / iOS App]              [AuthAppleController]         [AuthAppleService]         [apple-signin-auth]        [AuthService]
        │                                   │                           │                          │                       │
        │ 1. Apple 授权得到 idToken          │                           │                          │                       │
        │    (首次额外带有 user 姓名)          │                           │                          │                       │
        ├──────────────────────────────────►│                           │                          │                       │
        │    POST /v1/auth/apple/login      │ 2. 传入 DTO                │                          │                       │
        │                                   ├──────────────────────────►│                          │                       │
        │                                   │                           │ 3. verifyIdToken(token)  │                       │
        │                                   │                           ├─────────────────────────►│                       │
        │                                   │                           │◄─────────────────────────┤                       │
        │                                   │                           │ 4. 严格比对 email_verified│                       │
        │                                   │                           │ 5. 组合 DTO 中的姓名      │                       │
        │                                   │                           │ 6. 构造 SocialInterface   │                       │
        │                                   │◄──────────────────────────┤                          │                       │
        │                                   │ 7. validateSocialLogin('apple', socialData)                                  │
        │                                   ├─────────────────────────────────────────────────────────────────────────────►│
        │                                   │ 8. 签发系统 JWT 令牌 (accessToken & refreshToken)                            │
        │◄──────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────┤
```

1. **客户端授权**：前端调用 Apple 授权 SDK，获取 `idToken`；如果是新用户首次授权，同时捕获其 `fullName`。
2. **入参验证**：前端发送请求至 `POST /api/v1/auth/apple/login`，包含 `idToken`、`firstName`、`lastName`。
3. **公钥验签**：`AuthAppleService` 调用 `apple-signin-auth`，自动拉取 Apple 官方公钥校验签名与 Client ID（Audience）。
4. **防御性检查**：判断 `email_verified` 是否为 `true` 或 `'true'`；如果用户提供了邮箱却未通过验证，立即中断流程，防止撞库和账号冒领。
5. **归一化拼装**：从 Token 中提取 `sub` 和 `email`，结合客户端传入的姓名拼装为 `SocialInterface`，交由 `AuthService` 完成注册/登录。

---

## 📝 关键代码解读

### 1. 应对 Apple 特性：兼容双类型验证与姓名合并 (`auth-apple.service.ts`)

```typescript
const data = await appleSigninAuth.verifyIdToken(loginDto.idToken, {
  audience: this.configService.get('apple.appAudience', { infer: true }),
});

// 1. 解决 Apple 的 'true' | 'false' | boolean 历史遗留问题
const emailVerified =
  data.email_verified === true || data.email_verified === 'true';

// 2. 邮箱未验证拦截，防止账号劫持
if (data.email && !emailVerified) {
  throw new UnprocessableEntityException({
    status: HttpStatus.UNPROCESSABLE_ENTITY,
    errors: { email: 'emailNotVerified' },
  });
}

// 3. 姓名必须从 DTO 中取，因为 Apple 的 idToken payload 内部不带姓名
return {
  id: data.sub,
  email: data.email,
  emailVerified,
  firstName: loginDto.firstName,
  lastName: loginDto.lastName,
};
```

> **为什么这样写？**
> - **严格防御**：后端依据邮箱进行跨渠道账号合并或绑定。如果接受了未经 Apple 验证的邮箱，恶意用户可能在未验证状态下劫持目标邮箱在本系统的账号。
> - **容错处理**：若直接写 `if (data.email_verified)`，当值为 `'false'` 字符串时也会被 JS 判定为真，导致严重安全漏洞！因此必须显式对比 `=== true || === 'true'`。

### 2. JSON 数组配置环境变量解析 (`config/apple.config.ts`)

```typescript
class EnvironmentVariablesValidator {
  @IsJSON()
  @IsOptional()
  APPLE_APP_AUDIENCE: string;
}

export default registerAs<AppleConfig>('apple', () => {
  validateConfig(process.env, EnvironmentVariablesValidator);
  return {
    appAudience: JSON.parse(process.env.APPLE_APP_AUDIENCE ?? '[]'),
  };
});
```

> **为什么这样写？**
> - iOS 应用和 Web 应用的 Client ID 通常不同（如 Native App 使用 `Bundle ID`，Web 端使用 `Service ID`）。支持多受众数组可让后端单一接口同时服务多端客户端。

---

## 🔗 与其他模块的关系

- **依赖的系统模块**：
  - `ConfigModule`：提供 `apple.appAudience` 配置。
  - `AuthModule`：负责用户存在性校验、自动建表和 JWT 签发（`AuthService.validateSocialLogin`）。
  - `social`：作为数据标准化中间桥梁，使用其 `SocialInterface` 接口。
- **直接服务**：
  - 外部 Web（Sign in with Apple JS）与移动端（iOS / iPadOS Native）应用。

---

## 💡 前端类比

| 后端概念 | 前端对应物 | 说明 |
| :--- | :--- | :--- |
| `loginDto.firstName` | 类似前端从 `AppleID.auth.init` 回调中暂存的 `user.name` | 客户端首次交互取得的瞬态用户信息 |
| `apple.appAudience` 校验 | 前端环境变量中的 App ID 白名单 | 确定当前授权来源合法，非未知客户端应用发起 |
| `appleSigninAuth.verifyIdToken` | 针对 JWT 签名的深度有效性校验 | 类似在前端验证 Webhook 消息签名，但在服务端用苹果官方 JWKS 完成 |

---

## 🛠 前端对接常见问题（FAQ）

| 常见错误 / 现象 | 产生原因 | 前端排查与解决方案 |
| :--- | :--- | :--- |
| 登录后用户名为 null | 用户非首次登录，Apple 没有返回 user 姓名信息 | 姓名仅首次返回。前端必须在首次授权拿到 `user` 对象时就一并提交至后端入参 |
| `Invalid audience` | 前端发起 Apple 登录的 Client ID 不在后端的受众名单中 | 检查 `.env` 中的 `APPLE_APP_AUDIENCE` JSON 数组是否包含了当前平台的 Service ID 或 Bundle ID |
| 无法在非 HTTPS 环境下测试 | Apple 的 Web 登录规范要求重定向 URL 与服务地址必须是 HTTPS | 本地测试推荐使用 mkcert 或 ngrok 建立 HTTPS 本地调试环境 |

---

## 🚀 学习建议

1. **牢记业务特性**：在开发前端 Sign in with Apple 时，切记前端一定要在**首次授权**时将用户姓名持久化并发送给后端，否则一旦错过，Apple 将不再返回姓名。
2. **安全第一**：留意 `email_verified` 的严格类型判断，这是处理第三方登录时防范账号漏洞的典型范例。
3. **横向串联**：对比 `auth-google`、`auth-facebook` 与 `auth-apple`，观察三个不同模块是如何将各自差异巨大的认证协议抹平成统一规范（`SocialInterface`）的。
