# 📘 Auth Facebook 脸书社交认证模块

## 📌 模块简介
`auth-facebook` 模块通过直接调用 Facebook Graph API（v23.0）实现第三方登录，完成用户传入的短效 `accessToken` 的合法性校验、权限归属核验，并获取用户的公开基本资料转换为系统统一模型。

---

## 🗂 目录结构

```text
src/auth-facebook/
├── config/
│   ├── facebook-config.type.ts     # Facebook 配置接口类型 (appId, appSecret)
│   └── facebook.config.ts          # 读取并校验 FACEBOOK_APP_ID/SECRET 的配置工厂
├── dto/
│   └── auth-facebook-login.dto.ts  # 入参 DTO，校验前端传来的 accessToken
├── interfaces/
│   └── facebook.interface.ts       # Facebook Graph API /me 返回的原始用户结构
├── auth-facebook.controller.ts     # REST 控制器，暴露 POST /api/v1/auth/facebook/login
├── auth-facebook.module.ts         # NestJS 模块声明，注册依赖注入关系
└── auth-facebook.service.ts        # 核心服务：调取 Graph API 校验 Token 与拉取个人资料
```

---

## 🧠 核心概念

对于习惯使用三方 SDK 的前端开发者，Facebook 登录在后端的实现通常采用轻量的 **原生 Fetch + RESTful API** 方案，而无需依赖笨重的外部专有 SDK：

- **Access Token vs ID Token**：与 Google/Apple 使用经过数字签名的 JWT（ID Token）不同，Facebook 客户端 SDK 返回的是一个不透明的 OAuth 2.0 `accessToken`（访问令牌），后端无法直接解密，必须通过网络请求向 Facebook 服务器核实。
- **两步验证机制**：
  1. **Token 调试接口（`/debug_token`）**：使用 `appId|appSecret`（即 App Access Token）向 Facebook 确认该令牌是否有效（`is_valid`），以及**是否属于当前应用**（`app_id` 比对），严防第三方钓鱼应用拿着其他 App 的 Token 来借壳登录。
  2. **资料获取接口（`/me`）**：调用 Graph API 的 `/me` 端点拉取用户的 `id`、`first_name`、`last_name`、`email` 等信息。
- **长效 Token 换取（Long-Lived Token）**：模块内提供了 `exchangeForLongLivedToken` 工具方法，用于将 1~2 小时的短期 Token 换成有效期长达 60 天的长期 Token（常用于需要后台定期同步用户数据的场景）。
- **原生 Fetch 与 AbortSignal**：直接使用 Node.js 现代内置的标准 `fetch`，并通过 `AbortSignal.timeout(毫秒)` 设置网络请求超时上限，避免外部 API 卡死拖垮 NestJS 线程。

---

## 🔄 工作流程

```text
[前端 SDK / App]               [AuthFacebookController]       [AuthFacebookService]             [Facebook Graph API]          [AuthService]
       │                                  │                            │                                 │                         │
       │ 1. FB.login() 得到 accessToken   │                            │                                 │                         │
       ├─────────────────────────────────►│                            │                                 │                         │
       │   POST /v1/auth/facebook/login   │ 2. 调用 getProfileByToken  │                                 │                         │
       │                                  ├───────────────────────────►│                                 │                         │
       │                                  │                            │ 3. GET /debug_token (验证有效性)  │                         │
       │                                  │                            ├────────────────────────────────►│                         │
       │                                  │                            │◄────────────────────────────────┤                         │
       │                                  │                            │ 4. GET /me (获取基本资料)        │                         │
       │                                  │                            ├────────────────────────────────►│                         │
       │                                  │                            │◄────────────────────────────────┤                         │
       │                                  │                            │ 5. 格式化为 SocialInterface     │                         │
       │                                  │◄───────────────────────────┤                                 │                         │
       │                                  │ 6. 统一用户认证与会话签发                                                               │
       │                                  ├────────────────────────────────────────────────────────────────────────────────────────►│
       │                                  │ 7. 返回系统登录响应 (JWT Tokens)                                                         │
       │◄─────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
```

1. **前端请求**：前端使用 Facebook JavaScript SDK 或 Native SDK 登录后获得 `accessToken`，提交至 `POST /api/v1/auth/facebook/login`。
2. **凭据核实**：`AuthFacebookService.verifyAccessToken` 拼接应用凭据向 `graph.facebook.com/debug_token` 确认令牌有效性与所属 App。
3. **拉取资料**：调用 `graph.facebook.com/v23.0/me?fields=id,last_name,email,first_name` 取得原始数据。
4. **适配映射**：根据 Facebook 规则处理邮箱（若返回 email 则视为已验证，因为未绑定有效邮箱的用户无法授权该字段）。
5. **颁发凭证**：调用 `AuthService.validateSocialLogin('facebook', socialData)` 完成系统内部登录并下发 JWT。

---

## 📝 关键代码解读

### 1. 严格的安全校验：调用 /debug_token 验签 (`auth-facebook.service.ts`)

```typescript
const debugUrl = new URL(`${this.baseUrl}/debug_token`);
const appAccessToken = `${appId}|${appSecret}`; // 组合 App 凭据

debugUrl.searchParams.set('input_token', accessToken);
debugUrl.searchParams.set('access_token', appAccessToken);

const response = await fetch(debugUrl.toString(), {
  headers: { Accept: 'application/json' },
  signal: AbortSignal.timeout(5000), // 超时防护
});

const result = await response.json();
const tokenData = result.data;

// 1. 检查有效性
if (!tokenData.is_valid) throw new HttpException('Invalid Facebook access token', HttpStatus.UNAUTHORIZED);
// 2. 检查 App ID 归属（关键安全拦截）
if (tokenData.app_id !== appId) throw new HttpException('Access token does not belong to this app', HttpStatus.UNAUTHORIZED);
```

> **为什么这样写？**
> - **防范冒牌 Token（跨 App 混淆攻击）**：如果直接拿前端传来的 `accessToken` 去调 `/me`，只要 Token 是真实合法的，Facebook 就会返回用户信息。但这个 Token 可能来自恶意攻击者自己注册的另一个 Facebook App！因此必须通过 `app_id !== appId` 确保令牌由且仅由**本产品应用**申请签发。
> - **原生 fetch 与 AbortSignal**：使用 Node.js 现代内置的 `fetch` 和 `AbortSignal.timeout`，无需第三方网络库（如 Axios），减少依赖体积，同时避免三方 API 响应挂起阻塞后端服务。

### 2. 换取长期令牌工具方法 (`exchangeForLongLivedToken`)

```typescript
async exchangeForLongLivedToken(shortLivedToken: string): Promise<string> {
  const tokenUrl = new URL(`${this.baseUrl}/oauth/access_token`);
  tokenUrl.searchParams.set('grant_type', 'fb_exchange_token');
  tokenUrl.searchParams.set('client_id', appId);
  tokenUrl.searchParams.set('client_secret', appSecret);
  tokenUrl.searchParams.set('fb_exchange_token', shortLivedToken);

  const response = await fetch(tokenUrl.toString());
  const data = await response.json();
  return data.access_token;
}
```

> **为什么这样写？**
> - Facebook 前端 SDK 默认下发的 token 只有 1~2 小时生命期。若后续业务需要离线读取社交资料或同步帖子，可通过该方法置换为 60 天长效令牌备用。

---

## 🔗 与其他模块的关系

- **依赖的内部模块**：
  - `ConfigModule`：读取 `FACEBOOK_APP_ID` 和 `FACEBOOK_APP_SECRET`。
  - `AuthModule`：委托 `AuthService` 执行系统内用户匹配与 JWT 发放。
  - `social`：输出目标为 `SocialInterface` 标准对象。
- **被依赖**：
  - `AppModule` 聚合导入 `AuthFacebookModule`。

---

## 💡 前端类比

| 后端概念 | 前端对应物 | 说明 |
| :--- | :--- | :--- |
| `fetch` + `AbortSignal.timeout` | `axios.get(url, { timeout: 5000 })` | 发起带超时保护的 HTTP 请求 |
| `appId\|appSecret` | 类似在 Next.js 服务端 API 路由中使用服务端环境变量 | 只有服务端掌握的受保护安全密钥（客户端绝不能暴露） |
| `FacebookInterface` | API 响应的原始 TypeScript 接口 | 第三方接口返回的数据结构定义 |
| `getProfileByToken` | 响应数据适配器函数（Adapter/Mapper） | 将第三方接口字段（如 `first_name`）格式化为内部标准格式 |

---

## 🛠 前端对接常见问题（FAQ）

| 常见错误 / 现象 | 产生原因 | 前端排查与解决方案 |
| :--- | :--- | :--- |
| `401 Access token does not belong to this app` | 前端 Facebook SDK 初始化的 App ID 与后端配置的 `FACEBOOK_APP_ID` 不一致 | 检查前端 `FB.init({ appId })` 与后端 `.env` 中的 App ID 是否一致 |
| 登录成功但没有 email 字段 | 用户在 Facebook 弹窗中取消勾选了“邮箱”权限，或者使用手机号注册的 Facebook 账号 | 前端 `FB.login(..., { scope: 'email,public_profile' })` 确保请求了 email 权限 |
| `408 Facebook API request timeout` | Facebook 服务器响应延迟或网络不可达 | 检查网络连接（国内环境常需配置代理）或重试请求 |

---

## 🚀 学习建议

1. **先读** `interfaces/facebook.interface.ts`，了解 Facebook 原始返回字段。
2. **对比学习**：对比 `auth-google`（基于公钥本地校验 JWT）与 `auth-facebook`（基于 HTTP API 向远端校验 Token）两种截然不同的三方认证实现方案。
3. **重点思考**：为什么不能省去 `/debug_token` 步骤而直接调 `/me`？加深对 OAuth 2.0 跨客户端安全边界的理解。
