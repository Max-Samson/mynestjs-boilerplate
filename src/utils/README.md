# 🛠️ Utils 全局共享工具库

## 📌 模块简介
`utils` 目录是全项目的通用底层工具集，涵盖全局参数校验配置（422 错误格式化）、响应 Promise 深度解析拦截器、多数据库实体序列化基类、无限滚动分页封装、输入转换器以及常用 TypeScript 工具类型。

---

## 🗂 目录结构

```text
src/utils/
├── dto/
│   └── infinity-pagination-response.dto.ts # 分页响应通用 DTO 及 Swagger 泛型类工厂函数
├── transformers/
│   └── lower-case.transformer.ts           # 字符串转小写并去两端空格转换器（常用于 email）
├── types/
│   ├── deep-partial.type.ts                # 深度可选类型 DeepPartial<T>
│   ├── maybe.type.ts                       # 可空类型 MaybeType<T> = T | undefined
│   ├── nullable.type.ts                    # 可空类型 NullableType<T> = T | null
│   ├── or-never.type.ts                    # 互斥/终结类型 OrNeverType<T> = T | never
│   ├── pagination-options.ts               # 分页请求入参契约 IPaginationOptions { page, limit }
│   └── request-with-user.type.ts           # 携带登录用户 Payload 的 Express Request 类型扩展
├── deep-resolver.ts                        # 递归遍历并 await 嵌套对象树中所有 Promise 属性
├── document-entity-helper.ts               # Mongoose 文档实体基类（将 _id ObjectId 转为 string）
├── infinity-pagination.ts                  # 无限滚动/分页计算辅助函数（组装 data 与 hasNextPage）
├── relational-entity-helper.ts             # TypeORM 实体基类（重写 toJSON 触发 class-transformer）
├── serializer.interceptor.ts               # 响应拦截器，利用 deep-resolver 解决异步序列化问题
├── validate-config.ts                      # 启动时结合 class-validator 强校验环境变量
└── validation-options.ts                   # 全局 ValidationPipe 选项（将错误递归格式化为 422 错误树）
```

---

## 🧠 核心概念

对于熟悉前端开发的同学，这些工具解决的是后端最经典的基础设施痛点：

- **422 Unprocessable Entity 错误树**：默认 NestJS 参数校验失败会抛出 400 且返回扁平数组，前端极难将错误精准绑定到表单项。`validation-options.ts` 递归将 `ValidationError[]` 整理为 `{ [fieldName]: "错误描述" }` 树形结构，前端表单可直接按字段名高亮报错。
- **深度 Promise 解析（Deep Resolver & Interceptor）**：在 TypeORM 中，懒加载关联关系（Lazy Relations）或者异步 Getter 返回的是 `Promise`。默认序列化器（`class-transformer`）无法直接序列化 Promise，会导致输出 `{}`。拦截器在数据吐给客户端前，深层遍历并统一 `await`。
- **实体序列化与字段脱敏（Entity Helpers）**：
  - `relational-entity-helper.ts`：让 TypeORM 实体具备 `toJSON()` 能力，自动触发 `@Exclude()`（如密码 `password` 字段在返回前被自动剔除）。
  - `document-entity-helper.ts`：将 MongoDB 原生 `_id: ObjectId` 映射为 JSON 的 `_id: string`。
- **Swagger 泛型 DTO 动态工厂**：TypeScript 的泛型在编译到 JavaScript 后会被完全擦除，Swagger 无法识别 `InfinityPaginationResponseDto<User>`。通过高阶函数 `InfinityPaginationResponse(User)` 动态创建类并给它命名，解决了 API 文档中的类型显示难题。

---

## 🔄 工作流程

一个 HTTP 请求在生命周期中与 `utils` 工具链的交互：

```text
1. 应用启动阶段
   validateConfig(process.env, EnvironmentVariablesValidator)
   - 校验 .env 变量必填性与格式，若有错误立即阻断启动并报错
       │
       ▼
2. 请求进入阶段
   POST /api/v1/auth/email/register
       │
       ▼
   ValidationPipe(validationOptions)
   - lowerCaseTransformer 自动执行：email.trim().toLowerCase()
   - class-validator 校验 DTO：
     - 校验失败 ──► 抛出 HTTP 422，输出 { errors: { email: 'email must be an email' } }
     - 校验成功 ──► 进入 Controller / Service
       │
       ▼
3. 业务执行阶段
   UsersService.findManyWithPagination()
   - 调用 infinityPagination(data, { page, limit })
   - 包装为 { data: [...], hasNextPage: boolean }
       │
       ▼
4. 响应返回阶段
   ResolvePromisesInterceptor ──► deepResolvePromises(result)
   - 递归展开嵌套的所有 Promise（如 user.role 等懒加载字段）
       │
       ▼
   ClassSerializerInterceptor ──► toJSON() -> instanceToPlain()
   - 触发 EntityRelationalHelper，根据 @Exclude() 移除 password 等敏感字段
       │
       ▼
   返回给客户端纯净 JSON
```

---

## 📝 关键代码解读

### 1. 全局入参校验与 422 错误树生成 (`validation-options.ts`)

```typescript
function generateErrors(errors: ValidationError[]): ValidationErrorsTree {
  return errors.reduce<ValidationErrorsTree>(
    (accumulator, currentValue) => ({
      ...accumulator,
      [currentValue.property]:
        (currentValue.children?.length ?? 0) > 0
          ? generateErrors(currentValue.children ?? [])
          : Object.values(currentValue.constraints ?? {}).join(', '),
    }),
    {},
  );
}

const validationOptions: ValidationPipeOptions = {
  transform: true,      // 自动把 JSON payload 转成 DTO class 实例
  whitelist: true,      // 自动剥离 DTO 中未声明的冗余字段（防恶意提交注入）
  errorHttpStatusCode: HttpStatus.UNPROCESSABLE_ENTITY, // 422 状态码
  exceptionFactory: (errors: ValidationError[]) =>
    new UnprocessableEntityException({
      status: HttpStatus.UNPROCESSABLE_ENTITY,
      errors: generateErrors(errors),
    }),
};
```

> **为什么这样写？**
> - **前后端字段对齐**：支持嵌套对象的错误提示。如果提交的数据是 `{ address: { zip: "abc" } }`，错误结果是 `{ errors: { address: { zip: "zip must be a number" } } }`，前端拿来即用。
> - **安全白名单**：`whitelist: true` 保证客户端传来的任何未经验证的多余字段都会被静默丢弃。

### 2. 深度 Promise 递归解析器 (`deep-resolver.ts`)

```typescript
async function deepResolvePromises(input: unknown): Promise<unknown> {
  if (input instanceof Promise) {
    return await input;
  }
  if (Array.isArray(input)) {
    return await Promise.all(input.map(deepResolvePromises));
  }
  if (input instanceof Date) {
    return input;
  }
  if (typeof input === 'object' && input !== null) {
    const resolvedObject: Record<string, unknown> = {};
    for (const [key, value] of Object.entries(input)) {
      resolvedObject[key] = await deepResolvePromises(value);
    }
    return resolvedObject;
  }
  return input;
}
```

> **为什么这样写？**
> - **解决异步懒加载序列化黑洞**：在复杂实体关系中，某个字段可能异步返回。通过深度递归 DFS（深度优先搜索）将其中的全部 Promise 解析为真实值，确保后续序列化器拿到完整数据。

### 3. Swagger 动态泛型类工厂 (`dto/infinity-pagination-response.dto.ts`)

```typescript
export function InfinityPaginationResponse<T>(classReference: Type<T>) {
  abstract class Pagination {
    @ApiProperty({ type: [classReference] })
    data!: T[];

    @ApiProperty({ type: Boolean, example: true })
    hasNextPage: boolean;
  }

  // 动态修改类名，确保 Swagger 模式字典中名称唯一
  Object.defineProperty(Pagination, 'name', {
    writable: false,
    value: `InfinityPagination${classReference.name}ResponseDto`,
  });

  return Pagination;
}
```

> **为什么这样写？**
> - 控制器标注 `@ApiOkResponse({ type: InfinityPaginationResponse(User) })` 时，Swagger 会动态注册一个专门的 `InfinityPaginationUserResponseDto` 文档模式，准确展示 `data` 数组里包含的具体字段。

---

## 🔗 与其他模块的关系

```text
                       ┌─────────────────────────┐
                       │     src/main.ts 入口     │
                       └────────────┬────────────┘
                                    │ 全局注册
            ┌───────────────────────┴───────────────────────┐
            ▼                                               ▼
ValidationPipe(validationOptions)          new ResolvePromisesInterceptor()
            │                                               │
            ▼                                               ▼
所有传入 Controller 的 DTO 校验                  所有 Controller 返回的数据序列化
            │                                               │
┌───────────┴───────────┐                       ┌───────────┴───────────┐
│  src/utils/types      │                       │  src/utils/helpers    │
│  (提供公共 TS 类型契约) │                       │  (EntityHelper, 分页)  │
└───────────────────────┘                       └───────────────────────┘
```

- **全工程切面基石**：`main.ts` 使用 `validation-options.ts` 和 `serializer.interceptor.ts` 设立全局安全与序列化防线。
- **领域与实体依赖**：所有 TypeORM 实体继承 `EntityRelationalHelper`，Mongoose 实体继承 `EntityDocumentHelper`。
- **分页接口统一输出**：所有支持分页的 Controller（如 `users.controller.ts`）均调用 `infinityPagination()` 封装结果。

---

## 💡 前端类比

| 后端工具 / 文件 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| `validation-options.ts` | Formik / React Hook Form / VeeValidate 错误映射 | 把扁平的验证错误转换成与表单 DOM/State 嵌套一致的结构 |
| `serializer.interceptor.ts` | Axios 响应拦截器（Response Interceptor） | 请求返回前统一做数据清洗、反序列化与脱敏处理 |
| `infinityPagination.ts` | SWR / TanStack Query 的 `useInfiniteQuery` 分页结构 | 针对无限滚动流设计的轻量分页，只关心 `hasNextPage` 而无需全表 `count(*)` |
| `lowerCaseTransformer` | 表单 Input 的 `v-model.trim` 或 Formatter | 入参进入逻辑前做统一的大小写与空白字符修整 |
| `validate-config.ts` | Vite / Next.js 中的 `env.mjs` (基于 Zod 校验环境变量) | 启动时检验 `.env` 配置，防止配置缺失引发运行时崩溃 |
| `types/deep-partial.type.ts` | TypeScript 内置高级类型扩展 | 类似 `Partial<T>`，但递归将子对象所有属性也设为可选 |

---

## 🚀 学习建议

1. **先看** `validation-options.ts` 与 `main.ts`，理解 NestJS 的管道（Pipe）与拦截器（Interceptor）是如何作为全局切面运作的。
2. **重点掌握** `infinityPagination.ts` 与 `dto/infinity-pagination-response.dto.ts`，这是整个项目中最标准、最高效的分页实现模式。
3. **查阅** `src/utils/types/`，把 `RequestWithUser`、`NullableType`、`MaybeType` 等类型应用到你的日常 TypeScript 开发中，提升类型健壮度。
