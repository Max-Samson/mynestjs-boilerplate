# 📬 Mail 模块

## 📌 模块简介
Mail 模块是业务级邮件编排模块，负责将用户注册确认、找回密码、更换新邮箱等具体业务逻辑，转化为具备多语言国际化文案、动态跳转链接并结合 Handlebars 模板的完整邮件，最终交由底层的 `MailerService` 完成网络发送。

---

## 🗂 目录结构

```text
src/mail/
├── config/
│   ├── mail-config.type.ts        # 邮件配置的 TypeScript 接口类型
│   └── mail.config.ts             # 邮件环境变量加载与 class-validator 校验
├── interfaces/
│   └── mail-data.interface.ts     # 通用邮件入参泛型接口 MailData<T>
├── mail-templates/
│   ├── activation.hbs             # 用户注册激活邮件 HTML 模板
│   ├── confirm-new-email.hbs      # 变更邮箱确认邮件 HTML 模板
│   └── reset-password.hbs         # 重置密码邮件 HTML 模板
├── mail.service.ts                # 业务邮件服务：多语言文本提取、前端链接生成、组装模板参数
├── mail.module.ts                 # 模块声明：导入 ConfigModule 与 MailerModule 并导出 MailService
└── README.md                      # 本文档
```

---

## 🧠 核心概念

前端开发者可以把本模块看作**业务通知发生器**，其核心概念包括：

1. **门面模式（Facade Pattern）**：
   业务模块（如 `AuthService`）不应关心邮件模板的物理文件路径、多语言文案的键名或者 SMTP 协议配置，它只需要告诉 `MailService`：“请给该邮箱发送一封带此 hash 的注册激活邮件”。`MailService` 封装了所有复杂的流程编排。
2. **泛型数据契约（Generic Mail Data Contract）**：
   使用 `MailData<T>` 约束邮件发送的目标地址与携带的上下文业务数据，利用 TypeScript 强类型确保每种业务场景传递的参数（如 `hash`、`tokenExpires`）类型正确。
3. **服务端国际化（i18n Context）**：
   使用 `nestjs-i18n` 的 `I18nContext.current()` 捕获当前请求的语言上下文（由客户端请求头 `Accept-Language` 或自定义 header 决定），动态拉取对应语言的邮件标题和正文段落。
4. **全链路前后端协同（Deep Linking）**：
   后端并非直接展示界面，而是使用 `new URL()` 读取配置中的前端域名 `app.frontendDomain`，拼接包含安全凭证（`hash` / `expires`）的激活或重置密码页面完整 URL，引导用户在浏览器中完成下一步交互。

---

## 🔄 工作流程

以用户注册后的激活邮件为例，端到端执行流转如下：

```text
[用户发起注册]
       │
       ▼
[AuthService] 生成激活凭据 hash
       │
       ▼ 调用 mailService.userSignUp({ to: user.email, data: { hash } })
[MailService.userSignUp]
       │
       ├─► [1. 国际化翻译]
       │   通过 I18nContext.current().t(...) 并发拉取对应语言的邮件文案
       │
       ├─► [2. 构建前端跳转链接]
       │   读取 app.frontendDomain + '/confirm-email'
       │   使用 url.searchParams.set('hash', hash) 构造安全跳转链接
       │
       ├─► [3. 组装模板参数]
       │   定位 activation.hbs 路径，拼接 title、url、app_name、正文段落
       │
       ▼ 调用 mailerService.sendMail({ to, subject, templatePath, context, ... })
[MailerService]
       │
       ▼ 编译 Handlebars 并通过 SMTP 发送
用户在邮箱收到图文并茂的激活邮件，点击链接跳转到前端页面
```

---

## 📝 关键代码解读

### 1. 通用泛型数据契约 (`interfaces/mail-data.interface.ts`)

```typescript
export interface MailData<T = never> {
  to: string; // 收件人邮箱地址
  data: T;    // 动态业务载荷类型
}
```
> **为什么这样写？**
> 类似于前端封装通用请求返回体 `ApiResponse<T>`，通过泛型参数 `T`，不同业务场景可以自由定义自身所需的参数结构（例如注册只需 `{ hash: string }`，而找回密码则需要 `{ hash: string; tokenExpires: number }`），提供了严谨的编译期校验。

### 2. 国际化解析与前端安全链接构建 (`mail.service.ts`)

```typescript
async userSignUp(mailData: MailData<{ hash: string }>): Promise<void> {
  const i18n = I18nContext.current();
  let emailConfirmTitle: MaybeType<string>;
  let text1: MaybeType<string>;
  let text2: MaybeType<string>;
  let text3: MaybeType<string>;

  // 并发拉取当前请求语言对应的文案，提高响应性能
  if (i18n) {
    [emailConfirmTitle, text1, text2, text3] = await Promise.all([
      i18n.t('common.confirmEmail'),
      i18n.t('confirm-email.text1'),
      i18n.t('confirm-email.text2'),
      i18n.t('confirm-email.text3'),
    ]);
  }

  // 利用标准 URL API 构造前端跳转链接，自动处理转义
  const url = new URL(
    this.configService.getOrThrow('app.frontendDomain', { infer: true }) +
      '/confirm-email',
  );
  url.searchParams.set('hash', mailData.data.hash);

  // 派发到底层邮件发送服务
  await this.mailerService.sendMail({
    to: mailData.to,
    subject: emailConfirmTitle,
    text: `${url.toString()} ${emailConfirmTitle}`, // 纯文本降级备份
    templatePath: path.join(
      this.configService.getOrThrow('app.workingDirectory', { infer: true }),
      'src', 'mail', 'mail-templates', 'activation.hbs',
    ),
    context: {
      title: emailConfirmTitle,
      url: url.toString(),
      actionTitle: emailConfirmTitle,
      app_name: this.configService.get('app.name', { infer: true }),
      text1, text2, text3,
    },
  });
}
```
> **为什么这样写？**
> 1. `Promise.all` 并发拉取多个文案词条，避免多次串行等待，这与前端并发获取多份元数据策略一致。
> 2. 使用 Node 原生 `new URL()` 操作 Query 参数，能够杜绝手动拼接字符串造成的 URL 编码与特殊字符注入风险。
> 3. 提供 `text` 字段，确保在部分不支持渲染富文本 HTML 的极简邮件客户端中，用户依然能够读取链接与纯文本提示。

### 3. 业务配置严格校验 (`config/mail.config.ts`)

```typescript
class EnvironmentVariablesValidator {
  @IsInt()
  @Min(0)
  @Max(65535)
  @IsOptional()
  MAIL_PORT: number;

  @IsString()
  MAIL_HOST: string;

  @IsEmail()
  MAIL_DEFAULT_EMAIL: string;

  @IsBoolean()
  MAIL_IGNORE_TLS: boolean;
  // ...
}
```
> **为什么这样写？**
> 利用 `class-validator` 配合 `validateConfig` 工具函数，在服务启动时就对环境变量进行类型与格式校验。如果开发者少填了 `MAIL_HOST` 或填了非法的端口号，服务会在启动阶段即刻抛错终止，防止在生产环境运行时才发生发信失败。

---

## 🔗 与其他模块的关系

```text
               ┌────────────────┐
               │   AuthModule   │ (认证授权业务)
               └───────┬────────┘
                       │ 注入 MailService 触发业务发信
                       ▼
               ┌────────────────┐
               │   MailModule   │ ◄─── ConfigModule (读取域名/工作目录)
               └───────┬────────┘ ◄─── I18nModule (提供多语言上下文)
                       │ 注入 MailerService 发送底层网络请求
                       ▼
               ┌────────────────┐
               │  MailerModule  │
               └────────────────┘
```

- **依赖谁**：
  - `MailerModule`：提供底层的 `sendMail` 与模板渲染能力。
  - `ConfigModule`：提供 `app.frontendDomain`、`app.workingDirectory` 等应用基础信息。
- **被谁依赖**：
  - `AuthModule`：用户注册验证、找回密码、绑定新邮箱等场景中注入并调用 `MailService`。

---

## 💡 前端类比

| 后端概念 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| **MailService** | 前端业务级通知中心 / Notification Manager | 业务代码只需声明“通知谁 + 做什么”，由管理器决定排版与渠道 |
| **I18nContext.current()** | 前端 `vue-i18n` 的 `useI18n()` 或 React `useTranslation()` | 根据当前语言上下文获取对应的翻译键值 |
| **activation.hbs** | 前端带插槽（Slot / Props）的邮件风格 UI 弹窗组件 | 定义结构和样式，接收外部传来的状态数据并渲染 |
| **frontendDomain + hash** | 前端 Vue Router / React Router 的路由跳转参数（Route Query） | 引导用户回到前端 SPA 应用的特定路由（如 `/confirm-email?hash=...`） |

---

## 🚀 学习建议

1. **第一步**：了解 `mail.service.ts` 暴露的 3 个主要业务方法：`userSignUp`、`forgotPassword`、`confirmNewEmail`，观察其在参数结构上的异同。
2. **第二步**：打开 `mail-templates/activation.hbs`，查看 Handlebars 变量占位符（如 `{{title}}`、`{{url}}`）与 Service 传递的 `context` 是如何对应的。
3. **第三步**：结合 `src/auth/auth.service.ts`，追踪注册流程中在生成验证 Token 后，是如何将数据传递给 `mailService.userSignUp()` 的。
