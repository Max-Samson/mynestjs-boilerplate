# 🛡️ Session 模块

## 📌 模块简介
Session 模块是整个身份鉴权体系（Auth）背后的会话状态持久化核心。它是一个**纯内部支撑模块**（没有定义任何 Controller，不向外暴露 HTTP 端点），专门提供给 `AuthModule` 消费。该模块负责记录用户每次登录生成的有效会话及其关联的会话哈希（`hash`），是实现**刷新令牌轮转（Refresh Token Rotation）**、**防重放攻击（Replay Detection）**以及**多端/单端设备下线**的核心底层支撑。

---

## 🗂 目录结构

```text
src/session/
├── domain/                                  # 核心领域层（业务模型）
│   └── session.ts                           # Session 领域实体：包含 id, user, hash 及时间戳
├── infrastructure/                          # 基础设施层（持久化实现）
│   └── persistence/
│       ├── session.repository.ts            # 抽象仓储（契约端口，定义 7 个核心操作方法）
│       ├── relational/                      # 关系型数据库适配器（PostgreSQL + TypeORM）
│       │   ├── entities/session.entity.ts   # TypeORM 实体：关联 UserEntity，含索引与自增主键
│       │   ├── mappers/session.mapper.ts    # 映射器：SessionEntity 与 Session 领域模型双向互转
│       │   ├── repositories/session.repository.ts # 仓储实现：使用软删除（softDelete）
│       │   └── relational-persistence.module.ts # 关系型持久化模块
│       └── document/                        # 文档型数据库适配器（MongoDB + Mongoose）
│           ├── entities/session.schema.ts   # Mongoose Schema：引用 ObjectId，带索引
│           ├── mappers/session.mapper.ts    # 映射器：SessionSchemaClass 与 Session 领域模型互转
│           ├── repositories/session.repository.ts # 仓储实现：使用硬删除（deleteOne/deleteMany）
│           └── document-persistence.module.ts   # 文档型持久化模块
├── session.module.ts                        # 模块装配：条件加载持久化层，导出 SessionService
├── session.service.ts                       # 会话服务：封装 7 个面向业务的会话操作方法
└── README.md                                # 本文档
```

---

## 🧠 核心概念

对于前端开发者而言，理解 Session 模块能帮助你彻底弄清工业级 JWT 认证体系的安全闭环：

1. **纯内部模块（Internal Service，无 Controller）**：
   - 并不是所有后端模块都需要提供 API 路由。Session 模块不暴露 REST 端点，只导出 `SessionService` 供 `AuthModule` 调用。这就像前端只在内部使用的 `storageAdapter.ts`，不会直接作为 UI 页面路由对外渲染。
2. **刷新令牌轮转机制（Refresh Token Rotation）**：
   - 如果只用长效 Refresh Token，一旦 Token 泄露，黑客可以在有效期内无限次刷新。
   - 本项目通过 `session.hash` 实现了轮转机制：每个会话在 DB 中维护一个随机哈希。签发的 Refresh Token 载荷中同时包含 `sessionId` 和 `hash`。
   - 每次刷新 Token 时，必须原有的 `hash` 匹配才能换取新 Token，且换取成功后会立即生成 `newHash` 写入 DB，旧 Refresh Token 瞬间作废！
3. **防重放攻击与窃贼检测（Reuse Detection）**：
   - 如果同一个 Refresh Token 被重复提交（例如黑客窃取后与正常用户抢先刷新），由于第二次请求携带的 `oldHash` 已与 DB 中的 `newHash` 不一致，系统通过 `updateByHash` 无法匹配到记录，直接抛出 `401 Unauthorized`，有效阻断攻击。
4. **多端设备管理（Device Management）**：
   - 支持细粒度的会话生命周期控制：
     - 单设备退出：`deleteById(sessionId)`
     - 全端强制下线（如重置密码、封禁账号）：`deleteByUserId({ userId })`
     - 踢出其他设备（仅保留当前登录态）：`deleteByUserIdWithExclude({ userId, excludeSessionId })`
5. **软删除（Relational） vs 硬删除（Document）**：
   - 关系型实现采用 `softDelete`，设置 `deletedAt` 时间戳，便于安全审计与日志追踪；
   - 文档型实现直接调用 `deleteOne` / `deleteMany` 硬删除，保持 MongoDB 集合体积极简，查询更轻量。

---

## 🔄 工作流程

以**刷新令牌（Refresh Token）换取新令牌**的完整流转为例：

```text
HTTP 客户端发起 POST /v1/auth/refresh (携带 Refresh Token)
       │
       ▼
[JwtRefreshStrategy] 守卫解密验证 Token，解析出 Payload: { sessionId, hash }
       │
       ▼
[AuthService.refreshToken()]
       │
       ├── 1. crypto 生成全新高熵随机 hash (newHash)
       │
       ├── 2. 调用 sessionService.updateByHash(
       │        { id: sessionId, hash: oldHash },
       │        { hash: newHash }
       │      )
       │
       ▼
[SessionRepository.updateByHash()] 检查并原子更新
  ├── 匹配成功 ──► 更新 DB 中的 hash 为 newHash，返回最新 session
  └── 匹配失败 ──► 返回 null (说明 Token 已被使用过或伪造，AuthService 抛出 401)
       │
       ▼
[AuthService] 生成一对全新的 Access Token 与携带 newHash 的 Refresh Token
       │
       ▼
返回新 Token 对给客户端
```

---

## 📝 关键代码解读

### 1. 会话领域模型 (`domain/session.ts`)

```typescript
export class Session {
  id: number | string;
  user: User;           // 属于哪位用户
  hash: string;         // 核心轮转安全校验凭证
  createdAt: Date;
  updatedAt: Date;
  deletedAt: Date;
}
```
> **为什么这样写？**
> 纯领域模型，不掺杂 TypeORM 的 `@Entity()` 或 Mongoose 的 `@Schema()` 装饰器。通过 `user` 对象关联保持领域一致性。

### 2. 会话服务的 7 个核心方法 (`session.service.ts`)

```typescript
@Injectable()
export class SessionService {
  constructor(private readonly sessionRepository: SessionRepository) {}

  findById(id: Session['id']): Promise<NullableType<Session>>;
  create(data: Omit<Session, 'id' | 'createdAt' | 'updatedAt' | 'deletedAt'>): Promise<Session>;
  update(id: Session['id'], payload: Partial<...>): Promise<Session | null>;
  updateByHash(conditions: { id: Session['id']; hash: Session['hash'] }, payload: Partial<...>): Promise<Session | null>;
  deleteById(id: Session['id']): Promise<void>;
  deleteByUserId(conditions: { userId: User['id'] }): Promise<void>;
  deleteByUserIdWithExclude(conditions: { userId: User['id']; excludeSessionId: Session['id'] }): Promise<void>;
}
```
> **为什么这样写？**
> 服务层对仓储层进行纯粹的契约转发与业务语义封装，涵盖会话的创建、更新、安全轮转和三种维度的清理场景。

### 3. 基于 Hash 校验的原子更新 (`session.repository.ts`)

```typescript
// 关系型 (TypeORM) 实现
async updateByHash(conditions: { id: Session['id']; hash: Session['hash'] }, payload: Partial<Session>): Promise<Session | null> {
  // 必须同时匹配 session.id 与 hash
  const entity = await this.sessionRepository.findOne({
    where: { id: Number(conditions.id), hash: conditions.hash },
  });
  if (!entity) return null; // hash 不匹配说明令牌失效或被重放，返回空

  entity.hash = payload.hash; // 更新为新的轮转 hash
  await this.sessionRepository.save(entity);
  return SessionMapper.toDomain(entity);
}
```
> **为什么这样写？**
> `updateByHash` 是实现 Token 轮转安全防御的关键。一旦黑客使用过期的 Refresh Token 发起请求，由于 hash 无法比对成功，立即被判定为非法请求。

### 4. 剔除其他会话的软硬删除差异

- **关系型（TypeORM）软删除**：
  ```typescript
  async deleteByUserIdWithExclude(conditions: { userId: User['id']; excludeSessionId: Session['id'] }): Promise<void> {
    await this.sessionRepository.softDelete({
      user: { id: Number(conditions.userId) },
      id: Not(Number(conditions.excludeSessionId)), // 排除当前会话
    });
  }
  ```
- **文档型（Mongoose）硬删除**：
  ```typescript
  async deleteByUserIdWithExclude({ userId, excludeSessionId }): Promise<void> {
    await this.sessionModel.deleteMany({
      user: userId.toString(),
      _id: { $not: { $eq: excludeSessionId.toString() } }, // 排除当前会话
    });
  }
  ```

---

## 🔗 与其他模块的关系

```text
               ┌─────────────┐
               │  AppModule  │ (全局装配)
               └──────┬──────┘
                      │ imports
         ┌────────────┴────────────┐
         ▼                         ▼
   ┌────────────┐            ┌──────────────┐
   │ AuthModule │ ─────────► │SessionModule │
   └────────────┘  (核心消费) └──────┬───────┘
                                   │ imports
         ┌─────────────────────────┴─────────────────────────┐
         ▼                                                   ▼
   ┌────────────┐                                      ┌────────────┐
   │UsersModule │ (关联领域模型)                        │ 持久化实现 │ (PostgreSQL / MongoDB)
   └────────────┘                                      └────────────┘
```

- **核心消费者**：
  - `AuthModule`：登录时创建会话（`create`）、刷新时轮转会话（`updateByHash`）、退出登录时销毁会话（`deleteById`）、改密时踢出全部会话（`deleteByUserId`）。
- **关联依赖**：
  - `UsersModule`：Session 实体在概念上从属于 User，需要获取或关联 User 领域对象。
  - 持久化模块（`RelationalSessionPersistenceModule` 或 `DocumentSessionPersistenceModule`）：提供具体的底层数据库写入与查询能力。

---

## 💡 前端类比

| 后端概念 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| **Session 模块整体** | Token Storage / 本地会话凭证管理器 | 专门管理登录态、Refresh Token 与凭证存储的底层模块 |
| **无 Controller** | 前端非路由组件（如 `utils/auth-storage.ts`） | 内部工具模块，不直接映射到 URL 路由，只供核心服务调用 |
| **session.hash 轮转** | 带版本号/ETag 的本地缓存更新机制 | 保证每次拿新 Token 时上一代凭证立即失效 |
| **updateByHash** | 条件 CAS 更新（如 `compareAndSwap`） | 旧值必须等于预期值才能完成更新，否则代表被篡改 |
| **deleteByUserIdWithExclude** | “除当前标签页外，清空其他设备登录态” | 单点多会话管理，实现跨端登录踢出 |
| **抽象 SessionRepository** | 前端统一的 `StorageAdapter` 接口 | 统一接口规范，底层可在 `localStorage`、`IndexedDB` 之间任意切换 |

---

## 🚀 学习建议

1. **第 1 步：阅读 `domain/session.ts` 与 `session.service.ts`**
   - 熟悉 Session 的 4 个核心字段（id, user, hash, 时间戳）与 7 个业务方法签名。
2. **第 2 步：结合 `src/auth/auth.service.ts` 阅读刷新逻辑**
   - 打开 `auth.service.ts` 的 `refreshToken` 方法，看它是如何生成新 hash 并调用 `updateByHash` 的，理解这一机制如何从根本上预防 Refresh Token 被窃取后的重放攻击。
3. **第 3 步：对照 `relational` 与 `document` 仓储实现**
   - 比较两套持久化中 `updateByHash` 与 `deleteByUserIdWithExclude` 的具体写法，理解 TypeORM 操作符（如 `Not()`）与 Mongoose 操作符（如 `$not: { $eq: ... }`）的不同语法风格。
