# 认证模块 (Auth Module)

## 📌 模块简介
认证模块是整个后端系统的安全中枢，提供邮箱密码注册与登录、基于 JWT 的双令牌鉴权（Access Token + Refresh Token）、多设备会话管理、邮箱激活验证、密码重置，并为 Apple、Google、Facebook 等第三方社交登录提供统一的身份入库与会话签发支持。

## 🗂 目录结构
```text
src/auth/
├── auth.module.ts                   # 模块装配：导入 Users、Session、Mail、Passport 及 Jwt 模块
├── auth.controller.ts               # 控制器：暴露登录、注册、刷新、个人信息、重置密码等 10+ 个 REST 端点
├── auth.service.ts                  # 核心业务服务：身份核验、密码比对、令牌签发、会话轮转与重置流程
├── auth-providers.enum.ts           # 认证提供方枚举（email、facebook、google、apple）
├── config/                          # 模块配置目录
│   ├── auth.config.ts               # 环境变量加载与校验（各类秘钥、过期时间及统一错误开关）
│   └── auth-config.type.ts          # AuthConfig 配置项强类型定义
├── strategies/                      # Passport 身份鉴权策略
│   ├── jwt.strategy.ts              # Access Token 策略：从 Bearer Header 提取并验签（无库查询高性能设计）
│   ├── jwt-refresh.strategy.ts      # Refresh Token 策略：校验刷新令牌载荷并提取会话凭据
│   ├── anonymous.strategy.ts        # 匿名策略：用于支持免登录访问的可选端点
│   └── types/                       # 策略 Payload 类型定义
│       ├── jwt-payload.type.ts      # Access Token 载荷（包含 id、role、sessionId、iat、exp）
│       └── jwt-refresh-payload.type.ts # Refresh Token 载荷（包含 sessionId、hash、iat、exp）
└── dto/                             # 数据传输对象（入参验证与响应类型）
    ├── auth-email-login.dto.ts      # 邮箱登录入参校验 DTO（email、password）
    ├── auth-register-login.dto.ts   # 用户注册入参校验 DTO
    ├── auth-confirm-email.dto.ts    # 邮箱激活与新邮箱确认入参 DTO（hash）
    ├── auth-forgot-password.dto.ts  # 忘记密码请求入参 DTO（email）
    ├── auth-reset-password.dto.ts   # 重置密码请求入参 DTO（hash、password）
    ├── auth-update.dto.ts           # 更新个人资料入参 DTO（支持旧密码核验与改密）
    ├── login-response.dto.ts        # 登录成功响应 DTO（token、refreshToken、tokenExpires、user）
    └── refresh-response.dto.ts      # 刷新令牌响应 DTO（token、refreshToken、tokenExpires）
```

## 🧠 核心概念
- **Passport Strategy 与 AuthGuard**：NestJS 依托 `@nestjs/passport` 实现策略模式。Strategy 负责定义「如何解析凭证」（如从请求头 `Authorization: Bearer <token>` 提取并解密 JWT），Guard 负责在路由层面执行拦截（如 `@UseGuards(AuthGuard('jwt'))`），校验成功后将解码的载荷自动注入到 `request.user`。
- **双令牌机制（Access Token + Refresh Token）**：短生命周期（如 15 分钟）的 Access Token 用于高频业务接口鉴权，校验过程纯内存解密不查数据库以实现极高吞吐；长生命周期（如 30 天）的 Refresh Token 配合数据库持久化的会话记录用于续期，兼顾了高性能与服务端的精确撤销能力。
- **JWT Strategy 纯验签不查库（性能 vs 安全）**：在 `jwt.strategy.ts` 的 `validate()` 中，系统仅校验 Token 签名的有效性与载荷中的用户 ID，不发起数据库查询。这样避免了每个 API 请求都对数据库造成连接压力；用户的完整信息只在真正需要的接口（如 `GET /api/v1/auth/me`）按需查询。
- **会话 Hash 轮转与重放防护**：数据库中的每条 `Session` 都绑定一个随机 Hash。每次调用 `/refresh` 接口时，必须携带当前 Hash；服务端核对一致后，在数据库中原子更新为全新的 Hash 并签发新令牌对。如果旧 Refresh Token 被恶意重放，因其 Hash 已不匹配会被立即拒绝。
- **无状态一次性 Token（动态秘钥）**：找回密码时签发的 JWT，其签名秘钥由 `configSecret + user.password` 拼接而成。一旦用户修改了密码，旧密码哈希立即改变，之前的重置链接无需查库做状态标记即可在数学层面上自动失效。
- **类型安全请求对象 (`RequestWithUser<T>`)**：Passport 验证通过后会将载荷附加到 Express 的 `req.user`。项目中封装了 `RequestWithUser<JwtPayloadType>` 类型，为控制器参数提供完整的 TypeScript 提示，防止读取未定义字段。
- **统一错误防枚举（AUTH_UNIFORM_ERRORS）**：开启该配置后，登录失败统一提示通用错误信息，找回密码即使邮箱不存在也静默返回 204，防止黑客通过接口报错细节刺探系统中已注册的邮箱列表。
- **防账号预劫持（Account Pre-hijacking 防御）**：若攻击者提前用受害者的邮箱注册了本地账号但无法收到邮件激活（账号处于 `inactive`），受害者随后通过 Google/Apple 等第三方社交登录时（第三方已完成邮箱真实性认证），后端会将该账号的 `provider` 迁移为社交提供方并抹去本地密码，防止攻击者保留密码后门，保障了账户所有权的绝对安全。

## 🔄 核心工作流程
1. **邮箱登录流程 (`POST /api/v1/auth/email/login`)**：
   - 客户端提交邮箱与密码 → `UsersService` 查找用户并核实 `provider === 'email'`。
   - 通过 `bcrypt.compare` 校验密码明文与数据库哈希。
   - 生成随机 SHA-256 Hash，调用 `SessionService.create` 建立多端设备会话记录。
   - 并行签发 Access Token 与 Refresh Token，连同用户资料返回给前端。
2. **注册与邮箱激活 (`POST /api/v1/auth/email/register` & `confirm`)**：
   - 提交注册信息 → 创建角色为 `user`、状态为 `inactive` 的未激活用户。
   - 签发包含 `confirmEmailUserId` 的专属 JWT，由 `MailService` 发送激活邮件。
   - 用户点击链接回调 `POST /api/v1/auth/email/confirm` → 验证 JWT 后将用户状态置为 `active`。
3. **令牌刷新与滚动续期 (`POST /api/v1/auth/refresh`)**：
   - 前端在 Access Token 过期后，携带 Refresh Token 访问刷新端点，`jwt-refresh` 策略提取出 `sessionId` 和 `hash`。
   - `AuthService` 调用 `sessionService.updateByHash({ id: sessionId, hash }, { hash: newHash })` 原子更新 Hash。
   - 签发全新的令牌对，实现滚动的 30 天闲置窗口；原 Refresh Token 立即失效。
4. **密码找回与重置 (`POST /api/v1/auth/forgot/password` & `reset/password`)**：
   - 用户请求找回密码 → 后端用 `configSecret + user.password` 签署包含 `forgotUserId` 的重置 Token 并发送邮件。
   - 用户提交新密码与 Token → 后端解码出用户并重新构造动态秘钥进行验签。
   - 验签通过后更新密码，并调用 `sessionService.deleteByUserId` 强制踢出该用户所有设备的历史会话。
5. **社交登录统一接流 (Apple / Google / Facebook)**：
   - 社交模块（如 `auth-google`）验证第三方平台凭证后，获得受信任且已校验的邮箱（`emailVerified === true`）。
   - 调用 `AuthService.validateSocialLogin`，智能处理已有账号绑定并防范预劫持（Account Pre-hijacking），最后统一创建 Session 并返回标准 JWT 令牌对。

## 📝 关键代码解读

### 1. 登录验证与会话签发 (`auth.service.ts`)
```typescript
// 密码比对成功后，生成随机 Hash 并创建持久化会话记录
const hash = crypto.createHash('sha256').update(randomStringGenerator()).digest('hex');
const session = await this.sessionService.create({ user, hash });

// 同时签署 Access Token（短期）与 Refresh Token（含 sessionId + hash）
const { token, refreshToken, tokenExpires } = await this.getTokensData({
  id: user.id,
  role: user.role,
  sessionId: session.id,
  hash,
});
```
> **为什么这样写**：Access Token 只承载用户标识与角色，日常接口不查库；Refresh Token 携带会话指纹 `hash`，在续期阶段与数据库会话进行比对，达成了「无状态的高并发」与「有状态的精准注销」之间的平衡。

### 2. 刷新令牌的 Hash 轮转与重放拦截 (`auth.service.ts`)
```typescript
const hash = crypto.createHash('sha256').update(randomStringGenerator()).digest('hex');

// 原子匹配当前 sessionId 与 oldHash，并更新为 newHash
const session = await this.sessionService.updateByHash(
  { id: data.sessionId, hash: data.hash },
  { hash },
);

if (!session) {
  throw new UnauthorizedException(); // 匹配失败表示该 Refresh Token 已被使用过或存在重放攻击
}
```
> **为什么这样写**：每次刷新都会轮转（Rotate）哈希。一旦某个 Refresh Token 发生泄露且已被正常客户端消费过，攻击者再次使用该旧 Token 时，数据库中的 Hash 已不再匹配，请求立即被拒绝，杜绝了令牌重放漏洞。

### 3. 动态秘钥实现无状态一次性重置链接 (`auth.service.ts`)
```typescript
private getForgotSecret(user: User): string {
  const forgotSecret = this.configService.getOrThrow('auth.forgotSecret', { infer: true });
  // 将系统静态秘钥与用户的当前密码哈希拼接作为签名秘钥
  return `${forgotSecret}${user.password ?? ''}`;
}
```
> **为什么这样写**：JWT 的签名依赖了 `user.password`。一旦密码重置成功，数据库里的密码哈希随之改变，旧重置链接在再次解密验证时因签名不匹配直接失败。无需在数据库中新建「已使用 Token 表」，就实现了无状态的一致性单次有效机制。

### 4. JWT 策略轻量验签 (`strategies/jwt.strategy.ts`)
```typescript
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy, 'jwt') {
  // ...省略 super 初始化与 secretOrKey 配置
  public validate(payload: JwtPayloadType): OrNeverType<JwtPayloadType> {
    if (!payload.id) {
      throw new UnauthorizedException();
    }
    return payload; // 验签通过直接放行，Passport 会将其赋值给 request.user
  }
}
```
> **为什么这样写**：不在 `validate()` 中调用 `usersService.findById()`。如果每个带鉴权的 API 都去查一次用户表，数据库很快会成为瓶颈。JWT 的本质是信任签发者的加密签名，真正需要完整用户信息的端点可按需自行查库。

## 🔗 与其他模块的关系
- **依赖模块**：
  - `UsersModule`：负责用户数据的检索、创建、密码更新与账号状态维护。
  - `SessionModule`：负责多端登录会话的增删查改与 Hash 轮转。
  - `MailModule`：负责异步向用户投递激活邮件、改绑确认邮件与密码重置链接。
  - `PassportModule` & `JwtModule`：提供底层的身份验证机制与 JWT 签名/验证支持。
- **被依赖模块**：
  - `auth-apple` / `auth-google` / `auth-facebook`：各社交登录模块在核验完第三方 Token 后，统一调用 `AuthService.validateSocialLogin` 完成用户入库与发票。
  - **业务模块**：全局任意控制器通过 `@UseGuards(AuthGuard('jwt'))` 拦截未授权访问，并通过 `RequestWithUser<JwtPayloadType>` 获得当前操作者身份。

## 💡 前端类比
| 后端概念 | 前端对应概念 | 说明 |
| :--- | :--- | :--- |
| **Controller** | 前端 API 接口层 / 路由 Handler | 负责声明路径、解析入参、调用服务并返回标准 HTTP 响应 |
| **Service** | Pinia / Redux Actions 复杂业务层 | 处理登录验证、密码哈希比对、创建 Session、协调多模块调用 |
| **AuthGuard / Strategy** | Vue Router `beforeEach` / Axios 请求拦截器 | 在请求进入业务代码前检查凭证有效性，拦截未登录请求并注入用户信息 |
| **DTO (`class-validator`)** | TypeScript Interface + Zod / Yup 运行时验证 | 既为控制器提供静态类型检查，又在运行时自动拦截格式不合规的请求字段 |
| **Session & Hash 轮转** | Axios 响应拦截器 401 自动无感刷新机制 | 前端在 Access Token 过期后拿 Refresh Token 静默换新，后端完成 Hash 滚动换新 |
| **Module** | 前端 Feature 模块目录结构 | 将相关的 Controller、Service、DTO 统一打包聚合，导出可复用服务 |

## 🚀 学习建议
1. **第一步（从控制器切入）**：阅读 `auth.controller.ts`，梳理对外提供的 10+ 个 REST 端点、HTTP 状态码以及 `@SerializeOptions` 序列化分组。
2. **第二步（理解守卫与上下文）**：阅读 `strategies/jwt.strategy.ts` 和 `strategies/jwt-refresh.strategy.ts`，理解 `validate()` 方法的返回值如何变成控制器中的 `request.user`。
3. **第三步（打通认证主干业务）**：重点阅读 `auth.service.ts` 中的 `validateLogin` → `getTokensData` → `refreshToken`，弄清楚会话建立与 Hash 滚动的完整生命周期。
4. **第四步（领会安全加固细节）**：研究 `getForgotSecret` 的动态秘钥思想，以及 `validateSocialLogin` 中的防账号预劫持（Account Pre-hijacking）防御逻辑。
5. **本地实操验证**：启动项目后访问 Swagger (`http://localhost:3000/docs`)，在 `/auth/email/login` 获取 Token，通过右上方 Authorize 按钮注入 Bearer Token 体验接口鉴权全流程。
