# 📌 Database 模块

## 📌 模块简介
负责管理应用的底层持久化基础设施。提供关系型数据库（PostgreSQL/TypeORM）与文档型数据库（MongoDB/Mongoose）的双引擎抽象与动态切换、连接池配置、Schema 迁移（Migration）以及初始种子数据（Seed）的管理支持。

---

## 🗂 目录结构

```text
src/database/
├── config/
│   ├── database-config.type.ts     # 数据库配置类型定义（主机、端口、连接池、SSL 等）
│   └── database.config.ts          # 注册 'database' 命名空间，计算 isDocumentDatabase 标志
├── migrations/                     # TypeORM 表结构迁移脚本（版本化管理 DDL 变更）
│   └── 1715028537217-CreateUser.ts # 初始用户表迁移脚本
├── seeds/                          # 数据库种子数据脚本（用于本地开发或测试环境初始化）
│   ├── relational/                 # 关系型数据库初始数据（角色、状态、管理员用户）
│   └── document/                   # 文档型数据库初始数据
├── data-source.ts                  # TypeORM CLI 独立数据源，用于终端执行 migration 脚本
├── mongoose-config.service.ts      # Mongoose 异步配置工厂，装配 MongoDB 连接与插件
└── typeorm-config.service.ts       # TypeOrm 异步配置工厂，装配实体扫描、连接池与 SSL
```

---

## 🧠 核心概念

### 1. 双数据库引擎动态切换机制
本项目支持关系型与文档型两种数据库。核心通过 `database.config.ts` 计算：
* 当环境变量 `DATABASE_TYPE === 'mongodb'` 时，`isDocumentDatabase` 为 `true`；
* 否则为 `false`（默认使用 PostgreSQL 等关系型数据库）。

在 `AppModule` 中，系统根据这个布尔值动态决定加载 `MongooseModule` 还是 `TypeOrmModule`。上层业务模块配合六边形架构的仓储模式（Repository Pattern），在切换底层数据库时无需重构业务核心逻辑。

### 2. 工厂模式与异步配置注入（OptionsFactory）
在 NestJS 中，数据库连接往往需要读取环境变量。通过实现官方接口 `TypeOrmOptionsFactory` 和 `MongooseOptionsFactory`，将连接参数装配逻辑封装在独立的 Service 类中（`TypeOrmConfigService` / `MongooseConfigService`）。在类构造函数中注入 `ConfigService<AllConfigType>`，安全读取各命名空间下的配置。

### 3. 为什么有两个 TypeORM 数据源入口？
* **运行时入口（`TypeOrmConfigService`）**：供 NestJS 服务运行生命周期使用，依赖 NestJS 依赖注入容器和 `ConfigService`。
* **CLI 入口（`data-source.ts`）**：供开发者在命令行执行 `npm run migration:run` 或 `npm run migration:generate` 使用。此时 NestJS 容器尚未启动，TypeORM CLI 必须通过独立的 `DataSource` 实例直接读取 `process.env` 进行数据库连接。

### 4. 迁移（Migration）与种子数据（Seed）
* **Migration（迁移）**：相当于数据库表结构的“版本控制（Git Commit）”。避免在生产环境中开启危险的 `synchronize: true` 自动建表，而是通过审查明确的 SQL 变更脚本保证数据安全。
* **Seed（种子数据）**：系统初始运行必备的数据。如：系统内置的角色列表（Admin/User）、状态列表（Active/Inactive）以及默认管理员账号。

---

## 🔄 工作流程

### 1. 启动时的数据库模块加载流程

```text
读取 DATABASE_TYPE 环境变量
       │
       ▼
database.config.ts 计算 isDocumentDatabase
       │
       ▼
app.module.ts 条件判断
       │
       ├─ [true]  ──> MongooseModule.forRootAsync
       │                 └──> 调用 MongooseConfigService 建立 MongoDB 连接
       │
       └─ [false] ──> TypeOrmModule.forRootAsync
                         └──> 调用 TypeOrmConfigService 建立 PostgreSQL 连接
```

### 2. 数据库迁移执行流程（针对关系型数据库）
1. 开发者在终端执行 `npm run migration:generate -- src/database/migrations/NewFeature` 对比实体变更。
2. TypeORM 扫描 `src/**/*.entity.ts` 与数据库当前 Schema，自动生成迁移脚本。
3. 执行 `npm run migration:run`，TypeORM CLI 通过 `data-source.ts` 直连数据库，按次序在事务中执行未执行的变更记录。

---

## 📝 关键代码解读

### 1. 双数据库标识判定与环境变量条件校验
在 `src/database/config/database.config.ts` 中，使用 `@ValidateIf` 装饰器根据连接类型做条件判断：

```typescript
// src/database/config/database.config.ts
class EnvironmentVariablesValidator {
  // 如果提供了 DATABASE_URL，校验 URL
  @ValidateIf((envValues) => envValues.DATABASE_URL)
  @IsString()
  DATABASE_URL: string;

  // 如果没有 DATABASE_URL，则必须提供分项配置（HOST, PORT 等）
  @ValidateIf((envValues) => !envValues.DATABASE_URL)
  @IsString()
  DATABASE_HOST: string;
}

export default registerAs<DatabaseConfig>('database', () => {
  validateConfig(process.env, EnvironmentVariablesValidator);

  return {
    // 关键布尔开关：是否为文档型数据库
    isDocumentDatabase: ['mongodb'].includes(process.env.DATABASE_TYPE ?? ''),
    // ...
  };
});
```
* **为什么这样写**：`isDocumentDatabase` 集中抽象了数据库分类逻辑；`@ValidateIf` 灵活支持了开发者既可以使用一整条 `DATABASE_URL`，也可以分项配置 `DATABASE_HOST` / `DATABASE_PORT`。

### 2. 根模块中的条件加载
在 `src/app.module.ts` 中根据配置无缝切换驱动模块：

```typescript
// src/app.module.ts
const infrastructureDatabaseModule = (databaseConfig() as DatabaseConfig)
  .isDocumentDatabase
  ? MongooseModule.forRootAsync({
      useClass: MongooseConfigService,
    })
  : TypeOrmModule.forRootAsync({
      useClass: TypeOrmConfigService,
      dataSourceFactory: async (options: DataSourceOptions) => {
        return new DataSource(options).initialize();
      },
    });

@Module({
  imports: [
    infrastructureDatabaseModule,
    // ...
  ],
})
export class AppModule {}
```
* **为什么这样写**：通过动态变量 `infrastructureDatabaseModule`，同一个应用骨架可以一键切换关系型（PostgreSQL）与非关系型（MongoDB）方案，而不会同时启动多余的数据库连接。

### 3. TypeORM 异步配置工厂
在 `src/database/typeorm-config.service.ts` 中实现工厂接口：

```typescript
// src/database/typeorm-config.service.ts
@Injectable()
export class TypeOrmConfigService implements TypeOrmOptionsFactory {
  constructor(private readonly configService: ConfigService<AllConfigType>) {}

  createTypeOrmOptions(): TypeOrmModuleOptions {
    return {
      type: this.configService.get('database.type', { infer: true }),
      host: this.configService.get('database.host', { infer: true }),
      port: this.configService.get('database.port', { infer: true }),
      // 生产环境绝对禁止 synchronize，仅非生产环境打印 SQL 日志
      synchronize: this.configService.get('database.synchronize', { infer: true }),
      logging: this.configService.get('app.nodeEnv', { infer: true }) !== 'production',
      entities: [__dirname + '/../**/*.entity{.ts,.js}'],
      migrations: [__dirname + '/migrations/**/*{.ts,.js}'],
      extra: {
        max: this.configService.get('database.maxConnections', { infer: true }),
        // ...
      },
    } as TypeOrmModuleOptions;
  }
}
```
* **为什么这样写**：利用 NestJS 的 DI 体系，将数据库连接配置的读取与实例化延迟到配置模块准备就绪之后，并通过 `extra.max` 精细控制数据库连接池的大小以防止连接耗尽。

---

## 🔗 与其他模块的关系

* **依赖关系**：
  * 依赖 `src/config/config.type.ts` 的 `AllConfigType`，获取类型安全的数据库与应用运行环境配置。
  * 依赖 `src/utils/validate-config.ts` 进行环境变量的合法性校验。
* **被谁依赖**：
  * **`src/app.module.ts`**：引入其工厂服务来初始化主数据库连接。
  * **所有业务模块的 Persistence 适配器**：`users`、`files`、`session` 等模块的 `infrastructure/persistence/relational/`（基于 TypeORM Entity / Repository）或 `infrastructure/persistence/document/`（基于 Mongoose Schema）依赖本模块建立的全局连接。

---

## 💡 前端类比

| 后端概念 | 前端对应概念 | 说明 |
| :--- | :--- | :--- |
| 双数据库引擎动态切换 | Mock Adapter vs. Real Axios Adapter | 前端在开发环境用 MSW/本地 Mock，生产环境走真实 API；组件层毫无感知。这里是业务层只认仓储接口，底层动态换驱动。 |
| TypeORM Migration | IndexedDB `onupgradeneeded` 版本升级 | 数据库表结构演进有版本记录，类似于 IndexedDB 根据版本号按步做表结构变更，不丢历史数据。 |
| Database Seed | 前端预设测试状态 / Initial Mock Fixture | 应用启动初始化默认的管理员权限、初始标签字典等固化数据。 |
| `TypeOrmConfigService` | Axios 实例创建工厂（`axios.create({...})`） | 统一从配置中心拉取 baseUrl、headers、timeout，封装底层网络或连接实例。 |

---

## 🚀 学习建议

1. **先看** `src/database/config/database.config.ts`：理解 `isDocumentDatabase` 的判定规则，以及 `@ValidateIf` 是如何灵活校验必填项的。
2. **再看** `src/app.module.ts` 的动态导入：体会 NestJS 是如何在应用初始化时根据单一配置切换整套基础设施模块的。
3. **对照看** `typeorm-config.service.ts` 与 `data-source.ts`：搞清楚运行时 DI 配置工厂与 CLI 命令行数据源的区别，这是后端开发中极易混淆的点。
4. **最后看** `seeds/` 与 `migrations/`：了解团队协作中表结构与初始数据如何使用版本化方式安全交付。
