# 🚦 Statuses 用户状态与生命周期

## 📌 模块简介
`statuses` 模块定义了系统中用户的账号生命周期状态（激活/未激活），提供状态枚举、纯领域模型、DTO 以及双数据库持久化实体。它与负责访问授权的 `roles` 模块不同，专注于**用户账号状态流转与合规校验**。

---

## 🗂 目录结构

```text
src/statuses/
├── domain/
│   └── status.ts                   # 纯领域模型，定义状态实体结构（根据数据库类型动态适配 ID）
├── dto/
│   └── status.dto.ts               # 状态传输对象（用于用户创建/更新时的入参校验与 Swagger）
├── infrastructure/
│   └── persistence/
│       ├── document/entities/
│       │   └── status.schema.ts    # MongoDB/Mongoose 状态 Schema
│       └── relational/entities/
│           └── status.entity.ts    # PostgreSQL/TypeORM 状态 Entity
└── statuses.enum.ts                # 状态枚举定义（active = 1, inactive = 2）
```

---

## 🧠 核心概念

对于前端开发者而言，理解 `statuses` 的关键在于明确它与 `roles` 的职责分工：

- **角色（Role）vs 状态（Status）**：
  - **Role（你能做什么）**：决定用户拥有的操作权限，例如 Admin 才能访问用户管理列表。
  - **Status（你能否登录）**：决定用户的账号健康度与生命周期，例如新注册未验证邮箱的用户处于 Inactive 状态，无法正常使用核心功能。
- **账号生命周期状态机**：
  - `inactive (2)`：初始未激活态。新用户通过邮箱注册后默认为此状态，必须通过验证邮件激活。
  - `active (1)`：正常激活态。完成邮箱验证或第三方社交登录（第三方已核实邮箱真实性）的用户进入该状态。
- **字典表模式**：系统没有将状态设计为散落的魔法字符串（如 `'active'` / `'inactive'`），而是建立实体字典（ID + Name），既能保证数据库外键约束，也便于在管理后台进行下拉选项扩展。

---

## 🔄 工作流程

用户从注册到激活的状态流转过程如下：

```text
1. 用户邮箱注册
   POST /api/v1/auth/email/register
       │
       ▼
   AuthService.register()
   - 将用户状态初始化为 StatusEnum.inactive (2)
   - 生成邮箱确认哈希码 (hash)
   - 触发 MailService 发送验证邮件
       │
       ▼ (用户收信并点击确认链接)
2. 激活账号
   POST /api/v1/auth/email/confirm
       │
       ▼
   AuthService.confirmEmail()
   - 根据 hash 查找到对应的未激活用户
   - 校验：用户状态必须处于 inactive
   - 将状态更新为 StatusEnum.active (1)
   - 保存入库，账号正式可用
```

> **补充：社交登录差异**
> 在 `auth-google` 等第三方登录场景中，如果第三方返回 `emailVerified: true`，`AuthService.validateSocialLogin()` 会跳过 inactive 阶段，直接以 `active` 状态创建用户。

---

## 📝 关键代码解读

### 1. 状态枚举定义 (`statuses.enum.ts`)

```typescript
export enum StatusEnum {
  'active' = 1,
  'inactive' = 2,
}
```

> **为什么这样写？**
> - 使用数字枚举与数据库整型主键一一映射，存储高效且避免拼写错误。
> - 在前后端交互时保持语义清晰（`active=1`, `inactive=2`）。

### 2. 注册与激活状态流转 (`src/auth/auth.service.ts`)

```typescript
// 1. 注册时赋予 inactive 状态
await this.usersService.create({
  ...dto,
  email: dto.email,
  status: {
    id: StatusEnum.inactive,
  },
});

// 2. 激活时校验并流转为 active 状态
if (
  !user ||
  user?.status?.id?.toString() !== StatusEnum.inactive.toString()
) {
  throw new NotFoundException({ status: HttpStatus.NOT_FOUND });
}

user.status = { id: StatusEnum.active };
await this.usersService.update(user.id, user);
```

> **为什么这样写？**
> - **状态守卫校验**：激活接口严格检查用户当前是否确实为 `inactive`，防止已激活或非法的用户重复触发激活流程。
> - **ToString 防御**：统一转为 `string` 进行比对，避免 MongoDB ObjectId 和数字类型对比时的隐式陷阱。

### 3. 用户服务中的状态合法性防御 (`src/users/users.service.ts`)

```typescript
if (createUserDto.status?.id) {
  const statusObject = Object.values(StatusEnum)
    .map(String)
    .includes(String(createUserDto.status.id));
  if (!statusObject) {
    throw new UnprocessableEntityException({
      status: HttpStatus.UNPROCESSABLE_ENTITY,
      errors: { status: 'statusNotExists' },
    });
  }
}
```

> **为什么这样写？**
> - 当管理员通过接口创建或修改用户状态时，服务端必须做运行时防呆，确保传入的状态 ID 确实属于 `StatusEnum`，避免数据库写入无效外键。

---

## 🔗 与其他模块的关系

```text
                  ┌───────────────────┐
                  │   statuses.enum   │
                  └─────────┬─────────┘
                            │
         ┌──────────────────┼──────────────────┐
         ▼                  ▼                  ▼
   src/database        src/users           src/auth
(种子数据插入状态字典) (User 实体包含状态)  (控制状态在注册/激活间流转)
```

- **核心关联模块**：
  - `src/users/`：用户领域模型与实体通过聚合关联包含 `Status` 对象。
  - `src/auth/`：状态生命周期的主控者，控制用户注册（`inactive`）、邮件确认（`active`）、社交登录验证。
  - `src/database/seeds/`：系统初始化时自动填充 `active` 与 `inactive` 的数据库基础数据。

---

## 💡 前端类比

| 后端概念 / 文件 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| `StatusEnum` | `src/constants/status.ts` 中的 `UserStatus` | 用户状态常量枚举（1=已激活，2=待激活） |
| `status: { id: StatusEnum.inactive }` | 前端状态机 `state: 'PENDING_VERIFY'` | 类似前端多步骤表单中的“待验证”状态 |
| 登录时的 Status 校验 | 路由前置检查或条件渲染 | 如果用户为未激活，前端跳转到 `<VerifyEmailNotice />` 页面引导用户查收邮件 |
| `StatusDto` | Zod 校验 `z.object({ id: z.number() })` | 接收并校验包含状态 ID 的请求参数 |

---

## 🚀 学习建议

1. **先看** `statuses.enum.ts`，了解系统目前支持的两种生命周期状态。
2. **结合阅读** `src/auth/auth.service.ts` 中的 `register()` 与 `confirmEmail()`，追踪一个账号从 `inactive` 变成 `active` 的完整链路。
3. **对比学习** `src/roles/` 与 `src/statuses/` 的目录结构，体会这个脚手架如何使用相同的六边形领域模型与多数据库适配模式来组织辅助数据。
