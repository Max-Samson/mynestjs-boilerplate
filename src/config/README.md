# 📌 Config 模块

## 📌 模块简介
负责管理全系统的环境变量与运行时配置。将分散在 `.env` 中的原始文本配置统一转换为具有强类型定义、运行时 schema 自动校验、以及多命名空间隔离的全局配置树。

---

## 🗂 目录结构

```text
src/config/
├── app-config.type.ts   # AppConfig 类型契约，定义应用核心层配置项结构
├── app.config.ts        # 注册 'app' 命名空间配置，基于 class-validator 校验与转换 env
└── config.type.ts       # AllConfigType 顶层聚合类型，整合全系统 8 大配置命名空间
```

---

## 🧠 核心概念

### 1. 命名空间配置（`registerAs`）
在复杂大型项目中，配置项繁多容易命名冲突。通过 `@nestjs/config` 的 `registerAs('namespace', factory)`，可以将配置以命名空间拆分。例如：应用基础配置注册在 `app` 下，数据库配置注册在 `database` 下，邮件配置注册在 `mail` 下。读取时通过 `configService.get('app.port')` 路径式访问。

### 2. 运行时配置校验（Fail Fast 机制）
TypeScript 的类型声明仅存在于编译期，无法校验 `.env` 配置文件里的拼写错误或非法值（例如把端口写成字母）。本项目利用 `class-validator` 和 `class-transformer` 在服务启动最初始阶段执行校验：如果必填环境变量缺失或类型不合规，程序会立即报错终止启动（Fail Fast），杜绝带病运行。

### 3. 全局类型聚合树（`AllConfigType`）
`config.type.ts` 将分布在各个功能模块（auth, database, file, mail 等）中的 Config 类型集中声明为单一的 `AllConfigType`。结合 NestJS 的 `ConfigService<AllConfigType>`，可以在全项目任何地方注入配置时，获得字段名称的 IDE 智能补全与返回值类型自动推断（`infer: true`）。

---

## 🔄 工作流程

```text
.env 文件
   │
   ▼
Node.js process.env
   │
   ▼
AppModule: ConfigModule.forRoot(load: [appConfig, databaseConfig, ...])
   │
   ▼
执行各配置工厂（如 app.config.ts）
   │
   ├──> validateConfig(process.env, EnvironmentVariablesValidator)
   │       ├──> 校验失败：立即抛出异常中断启动
   │       └──> 校验成功：返回格式化且含默认值的配置对象
   │
   ▼
注册至 NestJS 全局依赖注入容器 (ConfigService)
   │
   ▼
业务 Service / 工厂函数通过 configService.get('app.apiPrefix', { infer: true }) 读取
```

---

## 📝 关键代码解读

### 1. 环境变量的声明式校验
在 `src/config/app.config.ts` 中，使用装饰器定义 `.env` 字段的格式要求与范围限制：

```typescript
// src/config/app.config.ts
class EnvironmentVariablesValidator {
  @IsEnum(Environment)
  @IsOptional()
  NODE_ENV: Environment;

  @IsInt()
  @Min(0)
  @Max(65535)
  @IsOptional()
  APP_PORT: number;

  @IsUrl({ require_tld: false })
  @IsOptional()
  FRONTEND_DOMAIN: string;
}
```
* **为什么这样写**：通过 `class-validator` 装饰器，不仅限定了数据格式（如端口必须在 0~65535 之间的整数），还能搭配 `class-transformer` 自动将字符串 `'3000'` 转换成数值 `3000`。

### 2. 命名空间注册与默认值处理
在工厂函数中先进行校验，随后为可选变量赋予合理的系统默认值：

```typescript
// src/config/app.config.ts
export default registerAs<AppConfig>('app', () => {
  validateConfig(process.env, EnvironmentVariablesValidator);

  return {
    nodeEnv: process.env.NODE_ENV || 'development',
    name: process.env.APP_NAME || 'app',
    port: process.env.APP_PORT
      ? parseInt(process.env.APP_PORT, 10)
      : 3000,
    apiPrefix: process.env.API_PREFIX || 'api',
    corsOrigins: (process.env.APP_CORS_ORIGINS || '*').split(','),
    fallbackLanguage: process.env.APP_FALLBACK_LANGUAGE || 'en',
    // ...
  };
});
```
* **为什么这样写**：`registerAs<AppConfig>('app', ...)` 将返回的对象绑定在 `'app'` 根键下，并确保工厂返回值严格符合 `AppConfig` 类型。即使 `.env` 中缺少非必填项，也能保证配置对象具备可靠的默认回退值。

### 3. 全局配置类型树聚合
在 `src/config/config.type.ts` 中统一声明系统拥有的 8 个命名空间：

```typescript
// src/config/config.type.ts
export type AllConfigType = {
  app: AppConfig;
  apple: AppleConfig;
  auth: AuthConfig;
  database: DatabaseConfig;
  facebook: FacebookConfig;
  file: FileConfig;
  google: GoogleConfig;
  mail: MailConfig;
};
```
* **为什么这样写**：NestJS 原生 `ConfigService` 默认返回 `any`。配合泛型参数 `ConfigService<AllConfigType>` 与 `{ infer: true }` 参数后，TypeScript 可以递归推导 `'database.port'` 属性对应的准确类型，杜绝拼写错误。

---

## 🔗 与其他模块的关系

* **依赖关系**：
  * 依赖 `src/utils/validate-config.ts` 执行底层 class 实例化与验证。
  * 依赖各个子模块暴露出的 Config 类型（如 `auth-config.type.ts`、`database-config.type.ts` 等）组成类型树。
* **被谁依赖**：
  * **`src/app.module.ts`**：在根模块中使用 `ConfigModule.forRoot` 批量加载注册。
  * **所有业务模块和服务**：整个系统的 Service、Guard、Filter、数据库配置工厂（如 `TypeOrmConfigService`、`MongooseConfigService`）均需注入 `ConfigService<AllConfigType>` 读取所需配置。

---

## 💡 前端类比

| 后端概念 | 前端对应概念 | 说明 |
| :--- | :--- | :--- |
| `process.env` | Vite 的 `import.meta.env` | 同样用于读取底层的环境变量字符串 |
| `registerAs('app')` | Pinia 的 `useAppStore()` | 按功能领域切分配置状态，避免所有字段扁平堆积 |
| `EnvironmentVariablesValidator` | Zod / Yup 运行时表单校验 | TS 编译期类型会被抹除，必须在运行时用 schema 拦住错误数据 |
| `ConfigService<AllConfigType>` | 全局只读的 React Context / Vue Provide | 全局单例、安全注入、通过强类型 Key 路径安全获取数据 |

---

## 🚀 学习建议

1. **先看** `src/config/app-config.type.ts`：快速了解整个应用层面有哪些可调节的基础开关（端口、前缀、CORS、国际化默认语言等）。
2. **再看** `src/config/app.config.ts` 与 `src/utils/validate-config.ts`：学习后端如何结合 class 装饰器将无类型的环境变量清洗为强类型配置，并理解 Fail-Fast 思想。
3. **最后看** `src/config/config.type.ts` 与 `src/app.module.ts`：观察 8 个功能模块的配置是如何在根模块汇聚并注入到整个 NestJS 容器中的。
