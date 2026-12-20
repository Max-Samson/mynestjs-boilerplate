# 🔑 Auth Google 谷歌社交登录模块

## 📌 模块简介
`auth-google` 模块负责处理基于 Google OAuth 2.0 凭证的身份认证，接收前端传来的 Google `idToken`，通过官方库验证其签名和有效性，提取用户身份信息并最终换取系统的 JWT 令牌。

---

## 🗂 目录结构

```text
src/auth-google/
├── config/
│   ├── google-config.type.ts      # Google 环境变量配置的 TypeScript 类型定义
│   └── google.config.ts           # 校验并注册 Google Client ID / Secret 的配置工厂
├── dto/
│   └── auth-google-login.dto.ts   # 登录入参 DTO，校验必需的 idToken
├── auth-google.controller.ts      # REST 控制器，暴露 POST /api/v1/auth/google/login 路由
├── auth-google.module.ts          # Nest 模块声明，组装依赖、注册控制器和服务
└── auth-google.service.ts         # 核心业务逻辑，利用 google-auth-library 验签并提取用户信息
```

---

## 🧠 核心概念

对于熟悉前端登录的开发者，传统的 OAuth 2.0 流程常有“授权码模式”和“隐式/令牌模式”，而后端在现代单页应用（SPA / App）中主要承担**二次验签与身份确认**的职责：

- **ID Token (JWT)**：前端调用 Google SDK（如 `@react-oauth/google` 或 Google One Tap）完成授权后，会拿到一个由 Google 签名的 JWT（即 `idToken`）。
- **服务端验签（verifyIdToken）**：前端传来的 Token 不能直接信任，后端必须使用 Google 官方公钥验证签名，并检查该 Token 的 `audience`（受众）是否匹配后端的 `GOOGLE_CLIENT_ID`，防止钓鱼和令牌滥用。
- **邮箱验证状态（email_verified）**：即使 Token 校验成功，也必须确保用户的邮箱已在 Google 侧验证通过，否则无法作为系统账号的凭据。
- **归一化流转**：Google 的用户标识符字段为 `sub`（Subject），名字为 `given_name`，姓氏为 `family_name`，本模块将其提取并转换为统一的 `SocialInterface`。
- **环境配置分层校验**：通过 `@nestjs/config` 的 `registerAs` 以及 `class-validator` 对 `GOOGLE_CLIENT_ID` 和 `GOOGLE_CLIENT_SECRET` 进行运行时校验，启动阶段若环境变量缺失或不合规可快速暴露错误。

---

## 🔄 工作流程

```text
[前端 SPA / App]                 [AuthGoogleController]        [AuthGoogleService]         [Google API / 公钥]        [AuthService]
       │                                   │                            │                           │                       │
       │ 1. 点击 Google 登录获取 idToken     │                            │                           │                       │
       ├──────────────────────────────────►│                            │                           │                       │
       │    POST /v1/auth/google/login     │ 2. 传递 DTO                 │                           │                       │
       │                                   ├───────────────────────────►│                           │                       │
       │                                   │                            │ 3. verifyIdToken(idToken) │                       │
       │                                   │                            ├──────────────────────────►│                       │
       │                                   │                            │◄──────────────────────────┤                       │
       │                                   │                            │ 4. 校验 email_verified    │                       │
       │                                   │                            │ 5. 组装 SocialInterface   │                       │
       │                                   │◄───────────────────────────┤                           │                       │
       │                                   │ 6. 移交统一社交登录处理                                                        │
       │                                   ├───────────────────────────────────────────────────────────────────────────────►│
       │                                   │ 7. 返回系统 JWT (accessToken, refreshToken, user)                              │
       │◄──────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────┤
```

1. **客户端发起**：前端使用 Google 登录组件获取 `idToken`，发送请求到 `POST /api/v1/auth/google/login`。
2. **入参校验**：NestJS 全局验证管道使用 `AuthGoogleLoginDto` 确认 `idToken` 非空。
3. **服务端验签**：`AuthGoogleService` 借助 `OAuth2Client`，使用配置的 `clientId` 作为 `audience` 验证 Token。
4. **安全检查**：检查 Payload 中的 `email_verified` 状态；若未验证，抛出 `422 Unprocessable Entity`。
5. **身份转换与登入**：转换为 `SocialInterface`，调用主 `AuthService.validateSocialLogin('google', socialData)` 自动创建/关联用户，并签发本系统的 JWT。

---

## 📝 关键代码解读

### 1. 验证 Google ID Token 并检查邮箱验证状态 (`auth-google.service.ts`)

```typescript
// 1. 调用 Google 官方 client 验证签名与 audience
const ticket = await this.google.verifyIdToken({
  idToken: loginDto.idToken,
  audience: [
    this.configService.getOrThrow('google.clientId', { infer: true }),
  ],
});
const data = ticket.getPayload();

// 2. 检查邮箱验证标记
const emailVerified = data.email_verified === true;
if (data.email && !emailVerified) {
  throw new UnprocessableEntityException({
    status: HttpStatus.UNPROCESSABLE_ENTITY,
    errors: { email: 'emailNotVerified' },
  });
}
```

> **为什么这样写？**
> - **防范中间人/伪造攻击**：必须比对 `audience`，确保这个 token 是用户授权给当前客户端应用的，而不是攻击者授权给恶意应用后截获并拿来复用的。
> - **严格校验邮箱**：若允许未验证的邮箱直接关联本系统已有邮箱账户，恶意第三方只需在 Google 伪造未经验证的邮箱即可接管他人账号。

### 2. 控制器对接与端点暴露 (`auth-google.controller.ts`)

```typescript
@ApiTags('Auth')
@Controller({ path: 'auth/google', version: '1' })
export class AuthGoogleController {
  @SerializeOptions({ groups: ['me'] })
  @Post('login')
  @HttpCode(HttpStatus.OK)
  async login(@Body() loginDto: AuthGoogleLoginDto): Promise<LoginResponseDto> {
    const socialData = await this.authGoogleService.getProfileByToken(loginDto);
    return this.authService.validateSocialLogin('google', socialData);
  }
}
```

> **为什么这样写？**
> - `@SerializeOptions({ groups: ['me'] })`：配合 NestJS 的 `ClassSerializerInterceptor`，只序列化针对当前用户可见的敏感级别字段。
> - 职责分离：`AuthGoogleService` 仅负责 Google 特定的协议交互，具体的系统用户查表、密码比对或新建用户全权委托给 `AuthService`。

---

## 🔗 与其他模块的关系

- **依赖的外部模块**：
  - `ConfigModule`：读取环境变量 `GOOGLE_CLIENT_ID`、`GOOGLE_CLIENT_SECRET`。
  - `AuthModule`：依赖其中的 `AuthService` 执行系统内通用的社交账号登录/注册逻辑。
  - `social`：引入 `SocialInterface` 作为转换输出的数据契约。
- **调用此模块的终端**：
  - 前端 Web / Mobile 客户端通过 `POST /api/v1/auth/google/login` 消费此功能。

---

## 💡 前端类比

| 后端概念 | 前端对应物 | 解释说明 |
| :--- | :--- | :--- |
| `AuthGoogleLoginDto` | TypeScript `interface` + Zod Schema | 类似前端表单校验，定义并拦截非法入参 |
| `OAuth2Client.verifyIdToken` | `jwt-decode` + 后端公钥验签 | 前端通常只能解码 JWT，但后端必须拉取公钥校验真实签名 |
| `AuthGoogleController` | 前端路由与页面事件响应函数 | 接收用户交互动作，触发数据请求并组织返回结果 |
| `google.config.ts` | `import.meta.env.VITE_GOOGLE_CLIENT_ID` | 类似前端的 Vite/Next.js 环境变量包装读取 |

---

## 🛠 前端对接常见问题（FAQ）

| 常见错误 / 现象 | 产生原因 | 前端排查与解决方案 |
| :--- | :--- | :--- |
| `422 wrongToken` | 前端传过去的不是合法的 JWT，或者已被篡改 | 确保传入的是 `credential` 或 `id_token`，而非短效的 `access_token` 或 `code` |
| `Recipient not valid` | 前后端 Client ID 不一致 | 前端使用的 Google Client ID 必须与后端配置的 `GOOGLE_CLIENT_ID` 完全匹配 |
| `422 emailNotVerified` | 用户的 Google 账号绑定的邮箱未在 Google 侧验证 | 提示用户先在 Google 账号中心完成邮箱验证，或改用用户名密码注册 |

---

## 🚀 学习建议

1. **先看** `dto/auth-google-login.dto.ts`，了解前端只需传一个 `idToken` 字段。
2. **重点研读** `auth-google.service.ts`，理解 `verifyIdToken` 是如何工作的，以及为何必须校验 `audience` 与 `email_verified`。
3. **结合阅读** `src/auth/auth.service.ts` 的 `validateSocialLogin` 方法，弄清楚 `SocialInterface` 是如何变成系统中的 `User` 并换取 AccessToken 的。
