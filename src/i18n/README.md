# 🌍 I18n 国际化多语言资源库

## 📌 模块简介
`i18n` 目录是整个项目的多语言文案资源库，内含 7 种语言的邮件通知与通用系统文案。基于 `nestjs-i18n` 库，通过 HTTP 请求头（`x-custom-lang`）实现动态语言切换，使系统能根据用户的语言偏好发送本地化邮件。

---

## 🗂 目录结构

```text
src/i18n/
├── ar/                         # 阿拉伯语 (Arabic)
├── en/                         # 英语 (English, 默认回退语言)
├── es/                         # 西班牙语 (Spanish)
├── fr/                         # 法语 (French)
├── hi/                         # 印地语 (Hindi)
├── uk/                         # 乌克兰语 (Ukrainian)
└── zh/                         # 中文 (Chinese)
    ├── common.json             # 通用按钮、动作文案（如确认邮件、重置密码）
    ├── confirm-email.json      # 新用户注册确认邮件的模板内容
    ├── confirm-new-email.json  # 用户修改绑定邮箱时的确认邮件内容
    └── reset-password.json     # 找回密码验证邮件的模板内容
```

> **说明**：所有语言子目录具有完全对称的文件结构和 JSON 键名。

---

## 🧠 核心概念

对于熟悉 `vue-i18n` 或 `react-intl` 的前端开发者，后端的 i18n 机制原理完全一致，只是触发和运行环境在服务器端：

- **命名空间与键路径（Namespace & Keys）**：每一个 JSON 文件名即为一个独立命名空间。例如 `common.json` 中的 `confirmEmail` 属性，调用时的寻址路径即为 `'common.confirmEmail'`。
- **请求头解析器（HeaderResolver）**：后端不会像前端那样把语言存放在 `localStorage` 里，而是由客户端在每个 HTTP 请求的 Headers 中显式声明（本项目默认 Header 为 `x-custom-lang: zh`）。后端通过 `HeaderResolver` 自动从 Header 中提取目标语言。
- **上下文感知（I18nContext）**：Node.js 是多请求并发的单进程环境。`nestjs-i18n` 基于异步上下文（AsyncLocalStorage）跟踪当前请求属于哪位用户、使用的是什么语言，通过静态方法 `I18nContext.current()` 即可在任意 Service 中随取随用。
- **语言回退机制（Fallback Language）**：如果客户端传入了未支持的语言（如 `de` 德语），或者目标语言缺失某个字段，系统会自动降级并读取兜底语言（默认为 `en` 英文）。
- **静态资源构建（Watch & Assets）**：JSON 文件不是 TypeScript 代码，默认不会被 `tsc` 编译到 `dist/` 目录中。因此必须在 `nest-cli.json` 中配置 `assets` 打包规则。

---

## 🔄 工作流程

```text
客户端发起请求 (Headers: x-custom-lang: zh)
       │
       ▼
1. HeaderResolver (NestJS 中间件/解析层)
   - 读取请求头中的 x-custom-lang
   - 匹配到已注册的语言目录 'zh'
       │
       ▼
2. 初始化 I18nContext
   - 将当前请求与 'zh' 语言上下文绑定
       │
       ▼
3. MailService / 业务服务处理
   - 调用 I18nContext.current()
   - 执行 await i18n.t('confirm-email.text1')
       │
       ▼
4. 资源加载与翻译匹配
   - 读取 /i18n/zh/confirm-email.json 的 text1 字段 -> "嗨！"
   - 若未找到，回退读取 /i18n/en/confirm-email.json
       │
       ▼
5. 邮件服务组合 HTML 模板并发送给用户
```

---

## 📝 关键代码解读

### 1. 根模块配置与请求头解析 (`src/app.module.ts`)

```typescript
I18nModule.forRootAsync({
  useFactory: (configService: ConfigService<AllConfigType>) => ({
    // 1. 设置默认兜底语言（默认 'en'）
    fallbackLanguage: configService.getOrThrow('app.fallbackLanguage', { infer: true }),
    // 2. 指定国际化 JSON 资源的磁盘路径与热重载
    loaderOptions: { path: path.join(__dirname, '/i18n/'), watch: true },
  }),
  resolvers: [
    {
      use: HeaderResolver,
      // 3. 从配置中读取语言切换所使用的 Header 字段名（默认 'x-custom-lang'）
      useFactory: (configService: ConfigService<AllConfigType>) => [
        configService.get('app.headerLanguage', { infer: true }),
      ],
      inject: [ConfigService],
    },
  ],
  imports: [ConfigModule],
  inject: [ConfigService],
}),
```

> **为什么这样写？**
> - **解耦配置**：不硬编码语言和 Header 名称，统一交由环境变量（`.env`）管理。
> - **热重载支持**：开发环境下修改 JSON 文案，`watch: true` 会实时重新加载，无需重启服务。

### 2. 在业务中异步提取翻译文案 (`src/mail/mail.service.ts`)

```typescript
async userSignUp(mailData: MailData<{ hash: string }>): Promise<void> {
  const i18n = I18nContext.current();
  let emailConfirmTitle: MaybeType<string>;
  let text1: MaybeType<string>;

  if (i18n) {
    [emailConfirmTitle, text1] = await Promise.all([
      i18n.t('common.confirmEmail'),
      i18n.t('confirm-email.text1'),
    ]);
  }
  // 将翻译好的文案注入邮件渲染模板
}
```

> **为什么这样写？**
> - **并发加速**：使用 `Promise.all` 同时并行读取多条文案，避免多个 `await i18n.t()` 串行等待。
> - **容错处理**：如果脱离 HTTP 上下文（例如离线定时脚本触发邮件），`I18nContext.current()` 可能为 `undefined`，使用条件分支保护程序不崩溃。

### 3. 构建编译打包保证 (`nest-cli.json`)

```json
{
  "compilerOptions": {
    "assets": [{ "include": "i18n/**/*", "watchAssets": true }]
  }
}
```

> **为什么这样写？**
> - NestJS 使用 TypeScript 编译器（`tsc`），`tsc` 默认只管 `.ts` 文件。增加此配置可确保执行 `npm run build` 时，`src/i18n/` 下的所有 JSON 文件原样复制到 `dist/i18n/`。

---

## 🔗 与其他模块的关系

```text
               ┌───────────────────────┐
               │    src/config/app     │
               │ (fallback & header名) │
               └───────────┬───────────┘
                           │ 读取配置
                           ▼
               ┌───────────────────────┐
               │     app.module.ts     │
               │    (注册 I18nModule)   │
               └───────────┬───────────┘
                           │ 挂载静态资源 & 解析 Header
                           ▼
               ┌───────────────────────┐
               │       src/i18n        │
               │  (zh/, en/, es/ 等)   │
               └───────────┬───────────┘
                           │ 提供多语言词条
                           ▼
               ┌───────────────────────┐
               │   src/mail/mail.svc   │ ◄─── I18nContext.current().t()
               └───────────────────────┘
```

- **配置驱动**：`src/config/app.config.ts` 提供 `APP_FALLBACK_LANGUAGE` 和 `APP_HEADER_LANGUAGE`。
- **文档呈现**：`src/main.ts` 中 Swagger 文档自动加入全局请求头 `x-custom-lang`，方便在 API 文档界面直接切换语言调试。
- **文案消费**：`src/mail/mail.service.ts` 是当前多语言资源的核心消费者，负责将邮件主题与内容翻译成收件人的语言。

---

## 💡 前端类比

| 后端概念 / 文件 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| `src/i18n/zh/common.json` | `src/locales/zh-CN/common.json` | 前后端完全相同，均是以 JSON 形式组织的键值对字典 |
| `i18n.t('common.confirmEmail')` | `vue-i18n` 的 `$t('common.confirmEmail')` 或 `t(...)` | 根据“命名空间.键名”获取对应语言的文案 |
| `HeaderResolver` (`x-custom-lang`) | Axios 请求拦截器设置 `headers['Accept-Language']` | 前端发送请求时告诉服务端自己期望的语言 |
| `fallbackLanguage: 'en'` | `createI18n({ fallbackLocale: 'en' })` | 目标语言词条缺失时的兜底退让逻辑 |
| `nest-cli.json` `assets` | Vite / Webpack 的 `copy-webpack-plugin` | 打包时将非代码静态文件同步复制到输出目录 |

---

## 🚀 学习建议

1. **添加一种新语言**：例如添加日语 `ja/`，只需在 `src/i18n/` 下新建 `ja/` 目录并复制 4 个 JSON 文件翻译对应键名，无需改动任何 TypeScript 代码。
2. **在 API 调试中验证**：打开 Swagger 界面（`http://localhost:3000/docs`），找到顶部全局参数 `x-custom-lang`，输入 `zh`，调用发送重置密码邮件接口，查看控制台邮件预览是否输出中文。
3. **扩展到控制器响应**：如果未来需要将接口的错误消息（如 DTO 校验失败提示）也做国际化，可查阅 `nestjs-i18n` 官方文档的 `I18nValidationPipe`。
