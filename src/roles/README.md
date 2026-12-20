# 🛡️ Roles 角色与权限控制

## 📌 模块简介
`roles` 模块提供了基于角色（RBAC，Role-Based Access Control）的访问控制基础设施，包含角色枚举、自定义装饰器 `@Roles()`、权限守卫 `RolesGuard` 以及双数据库适配的 Role 实体与领域模型。

---

## 🗂 目录结构

```text
src/roles/
├── domain/
│   └── role.ts                     # 纯领域模型，定义角色实体结构（自动适配不同数据库主键类型）
├── dto/
│   └── role.dto.ts                 # 角色数据传输对象（用于接口入参校验与 Swagger）
├── infrastructure/
│   └── persistence/
│       ├── document/entities/
│       │   └── role.schema.ts      # MongoDB/Mongoose 角色 Schema
│       └── relational/entities/
│           └── role.entity.ts      # PostgreSQL/TypeORM 角色 Entity
├── roles.decorator.ts              # @Roles() 自定义装饰器，用于向路由或控制器挂载角色元数据
├── roles.enum.ts                   # 角色枚举定义（admin = 1, user = 2）
└── roles.guard.ts                  # 角色权限守卫，对比用户当前角色与路由所需角色
```

---

## 🧠 核心概念

对于熟悉前端开发的同学，后端权限系统的底层机制其实和前端路由拦截惊人一致：

- **RBAC（基于角色的访问控制）**：不直接针对具体用户配置权限，而是将权限赋予“角色”（如 Admin、User），再将角色分配给用户。系统中角色预设为 `admin: 1` 和 `user: 2`。
- **元数据（Metadata & Reflector）**：装饰器本身不执行拦截逻辑，它只是用 `SetMetadata` 把“该路由需要哪些角色”这条元信息打在 Controller 类或具体方法上；运行时通过 NestJS 的 `Reflector` 反射读取。
- **守卫（Guards & CanActivate）**：类似于前端路由的导航守卫（Navigation Guard）。守卫实现 `CanActivate` 接口，决定当前请求是否有权继续向下执行。返回 `true` 放行，返回 `false` 则由框架自动抛出 `403 Forbidden` 异常。
- **无独立 Module 设计**：`roles` 没有 `roles.module.ts` 和 `Service`，因为它不提供独立的 CRUD 业务端点，而是作为全工程共享的“切面基础设施（Cross-cutting Concern）”。

---

## 🔄 工作流程

在控制器上使用 `@Roles()` 和 `RolesGuard` 后的执行流如下：

```text
客户端发起 HTTP 请求
       │
       ▼
1. AuthGuard('jwt')
   - 验证 JWT 签名与过期时间
   - 解析 Payload，将当前用户信息注入到 request.user
       │ (验证通过)
       ▼
2. RolesGuard
   - Reflector.getAllAndOverride 获取当前 Handler/Class 上的 'roles' 元数据
   - 若未配置 @Roles()，无需权限校验，直接放行 (return true)
   - 若配置了角色，检查 request.user?.role?.id 是否在允许的角色列表中
       │
   ┌───┴───────────────────────┐
   │ 匹配成功                  │ 匹配失败 / 未登录
   ▼                           ▼
放行，进入 Controller 业务逻辑   抛出 403 Forbidden，终止请求
```

---

## 📝 关键代码解读

### 1. 路由权限元数据装饰器 (`roles.decorator.ts`)

```typescript
import { SetMetadata } from '@nestjs/common';

export const Roles = (...roles: number[]) => SetMetadata('roles', roles);
```

> **为什么这样写？**
> - 通过闭包将传入的角色列表作为元数据绑定到 `'roles'` 键上。
> - 在 Controller 方法上写 `@Roles(RoleEnum.admin)` 时，就如同在前端 Vue 路由配置里写 `meta: { roles: [1] }`，声明式且极易阅读。

### 2. 角色校验守卫 (`roles.guard.ts`)

```typescript
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const roles = this.reflector.getAllAndOverride<(number | string)[] | undefined>(
      'roles',
      [context.getClass(), context.getHandler()],
    );
    if (!roles?.length) {
      return true; // 没有打 @Roles 标签的路由公开访问
    }
    const request = context
      .switchToHttp()
      .getRequest<RequestWithUser<JwtPayloadType | undefined>>();

    // 将用户角色 ID 与允许的角色列表统一转为 String 进行对比
    return roles.map(String).includes(String(request.user?.role?.id));
  }
}
```

> **为什么这样写？**
> - **方法优先覆盖类**：`getAllAndOverride` 会同时扫描控制器类和方法。如果控制器上标注了 `admin`，但某个方法覆写了新角色，方法上的配置优先。
> - **弱类型兼容**：`roles.map(String).includes(String(...))` 兼顾了关系型数据库（自增 `number` ID）和文档型数据库（MongoDB `string` ObjectId），防止类型不一致导致匹配失效。

### 3. 多数据库主键适配 (`domain/role.ts`)

```typescript
const idType = (databaseConfig() as DatabaseConfig).isDocumentDatabase
  ? String
  : Number;

export class Role {
  @Allow()
  @ApiProperty({ type: idType })
  id: number | string;

  @Allow()
  @ApiProperty({ type: String, example: 'admin' })
  name?: string;
}
```

> **为什么这样写？**
> - 项目支持 PostgreSQL（TypeORM）与 MongoDB（Mongoose）平滑切换。通过动态读取配置，在同一个领域模型中兼容 Swagger 文档与运行时的 ID 类型映射。

---

## 🔗 与其他模块的关系

```text
                  ┌─────────────────┐
                  │   roles.enum    │
                  └────────┬────────┘
                           │ 引用 RoleEnum
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   src/database       src/users        src/roles/roles.guard
(种子数据生成预置角色) (User 模型包含角色) (控制器鉴权使用)
         │                 │                 │
         └─────────────────┼─────────────────┘
                           ▼
                  Controller 保护层
         @Roles(RoleEnum.admin)
         @UseGuards(AuthGuard('jwt'), RolesGuard)
```

- **上游依赖**：
  - `src/auth/`：提供 `JwtPayloadType`，守卫需要读取解析后的 JWT 用户信息。
  - `src/utils/`：使用 `RequestWithUser` 扩展 Express 请求类型。
- **下游消费方**：
  - `src/users/users.controller.ts`：通过 `@Roles(RoleEnum.admin)` 限制只有管理员可查询用户列表或创建用户。
  - `src/database/seeds/`：数据库初始化脚本，向数据库插入 Admin 与 User 基础记录。

---

## 💡 前端类比

| 后端概念 / 文件 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| `roles.enum.ts` | `src/constants/role.ts` 中的 `RoleEnum` | 前后端共享的角色常量枚举（1=admin, 2=user） |
| `@Roles(RoleEnum.admin)` | Vue Router 路由配置中的 `meta: { roles: ['admin'] }` | 给路由打上“需要具备此角色才能访问”的元数据标签 |
| `RolesGuard` | `router.beforeEach((to, from, next) => ...)` | 前端路由前置守卫，检查当前登录用户的角色并决定是否放行 |
| `Reflector` | `to.matched.some(record => record.meta.roles)` | 从路由定义树中提取当前目标路由绑定的元数据 |
| `Role` (Domain) | `src/types/user.d.ts` 中的 `interface Role` | 前端用户对象上的角色子属性类型定义 |

---

## 🚀 学习建议

1. **先看** `roles.enum.ts` 与 `roles.decorator.ts`，理解装饰器如何利用 `SetMetadata` 记录角色数组。
2. **重点精读** `roles.guard.ts`，体会 NestJS 中守卫如何拿到请求对象（`context.switchToHttp().getRequest()`）并与反射元数据进行比对。
3. **查阅实战** `src/users/users.controller.ts`，观察 `@UseGuards(AuthGuard('jwt'), RolesGuard)` 与 `@Roles(RoleEnum.admin)` 如何搭配协作实现接口权限控制。
