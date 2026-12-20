# ✉️ Mailer 模块

## 📌 模块简介
Mailer 模块是底层的邮件基础设施（Infrastructure）模块，封装了 Node.js 生态的 `nodemailer` 客户端与 Handlebars HTML 模板引擎，负责建立 SMTP 连接、读取并渲染 `.hbs` 模板以及向目标邮箱实际分发邮件。

---

## 🗂 目录结构

```text
src/mailer/
├── mailer.service.ts     # 底层邮件服务：初始化 SMTP 传输器、读取编译 Handlebars 模板、发送邮件
├── mailer.module.ts      # 模块定义：声明并导出 MailerService，供其他业务模块使用
└── README.md             # 本文档
```

---

## 🧠 核心概念

熟悉前端的前端开发者可以通过以下要点快速掌握该模块的后端精髓：

1. **基础设施服务（Infrastructure Service）与业务服务解耦**：
   Mailer 模块完全不关心“谁在注册”或“为什么要发邮件”，它只聚焦于纯粹的技术细节——“如何连上 SMTP 服务器”、“如何把数据填进模板”并“把邮件发出去”。具体的业务邮件策略交由上层的 `MailModule` 调度。
2. **SMTP 传输器（Transporter）**：
   `nodemailer.createTransport()` 负责建立并维护与邮件服务器（如 SendGrid、Gmail、企业邮箱等）的 SMTP 连接池，在服务启动时完成单例初始化，避免每次发邮件都重复建立网络连接。
3. **服务端模板编译（Handlebars Template SSR）**：
   与前端构建时或客户端渲染组件类似，后端使用 Handlebars 将服务端读取到的 `.hbs` HTML 模板字符串与上下文变量（如跳转链接、用户名、文案）动态插值，生成最终呈现给用户的 HTML 邮件内容。
4. **模块导出共享（Exports）**：
   在 `mailer.module.ts` 中通过 `exports: [MailerService]` 将服务暴露出来，其他模块（如 `MailModule`）只需在 `imports` 中引入 `MailerModule` 即可直接注入使用。

---

## 🔄 工作流程

当业务层触发邮件发送指令时，Mailer 的执行时序如下：

```text
上层模块 (如 MailService)
       │
       ▼ 调用 mailerService.sendMail({ templatePath, context, to, subject, ... })
[MailerService.sendMail]
       │
       ├─► [1. 模板读取 & 编译]
       │   fs.readFile 异步读取磁盘上的 .hbs 文件
       │   Handlebars.compile(template)(context) 插值渲染出 HTML 字符串
       │
       ├─► [2. 发件人回退补全]
       │   若调用方未指定 from，从 configService 提取 defaultName & defaultEmail
       │
       └─► [3. 网络发送]
           transporter.sendMail() 通过 SMTP 协议送往外部邮件服务商
                 │
                 ▼
          邮件成功投递到收件箱
```

---

## 📝 关键代码解读

### 1. 构造函数初始化 SMTP 传输器 (`mailer.service.ts`)

```typescript
@Injectable()
export class MailerService {
  private readonly transporter: nodemailer.Transporter;

  constructor(private readonly configService: ConfigService<AllConfigType>) {
    // 在服务实例化时一次性构建 SMTP 传输器，复用底层连接池
    this.transporter = nodemailer.createTransport({
      host: configService.get('mail.host', { infer: true }),
      port: configService.get('mail.port', { infer: true }),
      ignoreTLS: configService.get('mail.ignoreTLS', { infer: true }),
      secure: configService.get('mail.secure', { infer: true }),
      requireTLS: configService.get('mail.requireTLS', { infer: true }),
      auth: {
        user: configService.get('mail.user', { infer: true }),
        pass: configService.get('mail.password', { infer: true }),
      },
    });
  }
  // ...
}
```
> **为什么这样写？**
> 将传输器的创建置于构造函数中，确保了应用运行期间 `transporter` 为单例。同时借助配置类型推断，防止因环境变量键名拼写错误而引发运行时静默失效。

### 2. 动态模板渲染与解构合并 (`mailer.service.ts`)

```typescript
async sendMail({
  templatePath,
  context,
  ...mailOptions // 将 to, subject, text 等标准邮件选项通过解构语法剥离
}: nodemailer.SendMailOptions & {
  templatePath: string;
  context: Record<string, unknown>;
}): Promise<void> {
  let html: string | undefined;
  if (templatePath) {
    const template = await fs.readFile(templatePath, 'utf-8');
    // strict: true 开启严格模式，如果模板中访问了 context 中不存在的字段直接报错
    html = Handlebars.compile(template, {
      strict: true,
    })(context);
  }

  await this.transporter.sendMail({
    ...mailOptions,
    // 发件人兜底：优先使用外部传入的 from，否则回退到全局默认发件人和邮箱
    from: mailOptions.from
      ? mailOptions.from
      : `"${this.configService.get('mail.defaultName', { infer: true })}" <${this.configService.get('mail.defaultEmail', { infer: true })}>`,
    html: mailOptions.html ? mailOptions.html : html,
  });
}
```
> **为什么这样写？**
> 1. 支持直接传入 `html` 字符串或传入 `templatePath` + `context` 动态渲染，兼容多种使用场景。
> 2. `strict: true` 能在测试阶段提早拦截模板变量遗漏等拼写缺陷。
> 3. 发件人默认值机制保证了上层业务调用时无需重复书写应用的发件人全名与地址。

### 3. 模块导出 (`mailer.module.ts`)

```typescript
@Module({
  providers: [MailerService],
  exports: [MailerService], // 导出服务，供外部 Module 共享
})
export class MailerModule {}
```
> **为什么这样写？**
> NestJS 中未在 `exports` 声明的 Provider 默认只在当前模块内可见。将其导出是让 `MailModule` 能够注入 `MailerService` 的关键一步。

---

## 🔗 与其他模块的关系

```text
               ┌────────────────┐
               │   AuthModule   │
               └───────┬────────┘
                       │ 依赖 (调用业务发信)
                       ▼
               ┌────────────────┐
               │   MailModule   │ (业务层：组装多语言、链接、业务模板)
               └───────┬────────┘
                       │ 依赖 (底层传输)
                       ▼
               ┌────────────────┐
               │  MailerModule  │ (底层基础设施：nodemailer + Handlebars)
               └───────┬────────┘
                       │ 依赖 (读取 SMTP 配置)
                       ▼
               ┌────────────────┐
               │  ConfigModule  │
               └────────────────┘
```

- **依赖谁**：依赖 `ConfigModule`，通过它读取 SMTP 服务器连接参数。
- **被谁依赖**：被 `MailModule` 导入，`MailService` 将具体渲染好的邮件通过 `MailerService` 分发。

---

## 💡 前端类比

| 后端概念 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| **MailerService** | 封装了 `axios.create()` 或 `fetch` 的基础 HTTP Client | 提供底层网络通信能力，处理基础凭证与通信通道，供上层业务 API 调用 |
| **Handlebars 模板编译** | 前端客户端模板渲染（如 Mustache / Lodash `template` / JSX 字符串渲染） | 数据 + 视图模板 = 最终展示的 HTML 结构 |
| **transporter** | 前端复用的 HTTP 实例连接池 / WebSocket 连接实例 | 长期存活、可复用的网络传输通道 |
| **exports: [MailerService]** | 前端 ES 模块中的 `export const httpClient = ...` | 模块内部不对外暴露私有细节，仅导出可复用的客户端工具类 |

---

## 🚀 学习建议

1. **第一步**：理解 `nodemailer` 的工作原理与 SMTP 基本概念（Host、Port、Secure/TLS、Auth）。
2. **第二步**：对照查看 `mailer.service.ts` 的入参，体会 TypeScript 的交集类型（Intersection Type：`SendMailOptions & { templatePath, context }`）如何在复用第三方库类型的同时扩展自定义能力。
3. **第三步**：接下来跳转阅读 `src/mail/README.md`，观察上层的 `MailService` 是如何把前端跳转链接、多语言翻译结果与此处的 `sendMail()` 串联起来的。
