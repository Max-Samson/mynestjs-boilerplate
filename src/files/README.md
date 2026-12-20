# 📁 Files 模块

## 📌 模块简介
Files 模块是多驱动（本地磁盘 / AWS S3 / S3 预签名直传）的文件管理与元数据持久化模块，支持根据配置动态加载不同的上传驱动与持久化实现，并通过序列化转换器自动为前端生成可访问的完整 URL 或临时只读签名链接。

---

## 🗂 目录结构

```text
src/files/
├── config/
│   ├── file-config.type.ts                    # 文件配置接口类型与 FileDriver 枚举 (local / s3 / s3-presigned)
│   └── file.config.ts                         # 文件环境变量加载与条件校验 (含文件大小 5MB 限制)
├── domain/
│   └── file.ts                                # 核心领域实体 FileType，定义 @Transform 动态解析生成可访问 URL
├── dto/
│   └── file.dto.ts                            # 文件关联引用 DTO (含 @Validate(IsExist) 校验文件在数据库中存在)
├── infrastructure/
│   ├── persistence/                           # 仓储持久化层 (六边形架构)
│   │   ├── file.repository.ts                 # 抽象仓储契约接口 (findById, findByIds, create)
│   │   ├── document/                          # MongoDB / Mongoose 持久化实现
│   │   └── relational/                        # PostgreSQL / TypeORM 持久化实现
│   └── uploader/                              # 3 种上传驱动实现 (各包含独立 Controller、Service、Module)
│       ├── local/                             # 本地磁盘驱动：Multer 写入磁盘 + Express 静态文件返回
│       ├── s3/                                # AWS S3 直传驱动：MulterS3 流式写入云存储
│       └── s3-presigned/                      # S3 预签名驱动：生成临时预签名 PUT URL，由前端直传 S3
├── files.service.ts                           # 核心业务服务：通过抽象仓储提供 findById 与 findByIds 查询
├── files.module.ts                            # 动态模块装配：根据配置条件动态加载持久化与上传驱动模块
└── README.md                                  # 本文档
```

---

## 🧠 核心概念

前端开发者可以把本模块看作**自带存储适配器的全功能文件上传中心**：

1. **驱动模式（Driver Pattern）**：
   上层业务（如用户换头像）只面向统一的 `FileType` 和文件服务，不需要修改任何业务代码。通过配置 `FILE_DRIVER` 环境变量（`local`、`s3`、`s3-presigned`），底层实现可以无缝在本地磁盘存储与云端对象存储之间切换。
2. **端口-适配器架构（Hexagonal Architecture）**：
   文件元数据的存储与具体的数据库（PostgreSQL vs MongoDB）彻底解耦。`FilesService` 仅依赖抽象类 `FileRepository`，具体数据访问由 `relational` 或 `document` 适配器模块完成。
3. **响应序列化转换（`@Transform`）**：
   数据库中只保存文件的相对路径（如 `/api/v1/files/abc.png`）或 S3 的 Object Key。在 Controller 将数据以 JSON 响应输出给前端时，`class-transformer` 的 `@Transform` 装饰器会自动拦截并根据当前存储驱动动态补全为绝对 URL，或向 AWS 请求生成带有有效期的临时签名 URL。
4. **S3 直传 vs S3 预签名（Presigned URL）**：
   - **Local / S3 传统上传**：文件二进制流经过 NestJS 后端服务器中转，占用后端服务器 CPU 与带宽。
   - **S3 预签名上传**：前端先向后端请求一个带有签名的受限临时上传 URL，随后前端直接将二进制文件 `PUT` 到 S3 存储桶，完全不消耗后端服务器带宽，是高并发架构下的最佳实践。
5. **安全保护（JWT Guard）**：
   所有上传端点均挂载了 `@UseGuards(AuthGuard('jwt'))`，只有登录授权后的合法用户才能上传文件，防止恶意占用服务器磁盘或云存储空间。

---

## 🔄 工作流程

### 流程 A：本地 / S3 常规文件上传
```text
前端页面 (携带 Bearer JWT Token)
       │
       ▼ POST /api/v1/files/upload (multipart/form-data)
[FilesLocalController / FilesS3Controller]
       │
       ├─► [1. FileInterceptor 拦截解析]
       │   验证文件格式与大小 (≤ 5MB)
       │   写入 ./files 磁盘目录 或 S3 存储桶
       │
       ├─► [2. 存储元数据]
       │   调用 fileRepository.create({ path: ... }) 入库
       │
       ▼ 返回 { file: { id, path } }
前端收到文件实体信息，后续提交表单时将 file.id 绑定到用户头像等业务对象
```

### 流程 B：S3 预签名直传上传
```text
前端页面
       │
       ▼ 1. POST /api/v1/files/upload (application/json, { fileName, fileSize })
[FilesS3PresignedController]
       │
       ├─► 2. 校验文件扩展名与文件体积
       ├─► 3. 生成唯一 S3 Key 并在数据库创建文件占位记录
       ├─► 4. 调用 @aws-sdk 生成预签名上传链接 uploadSignedUrl
       │
       ▼ 5. 返回 { file: { id, path }, uploadSignedUrl }
前端页面拿到 uploadSignedUrl
       │
       ▼ 6. 前端直接向 AWS S3 发起 PUT 请求上传二进制文件 (不经过后端)
S3 存储桶保存文件
```

### 流程 C：查询与图片展示（动态 URL 派生）
```text
前端请求 GET /api/v1/users/me (获取当前用户信息)
       │
       ▼
从数据库读取 user.photo -> 内部字段 path 仅为 "photos/abc.png"
       │
       ▼ [class-transformer 序列化输出拦截]
执行 FileType 中的 @Transform 逻辑：
  ├─► Local 驱动：自动拼接 backendDomain -> "https://api.example.com/api/v1/files/photos/abc.png"
  └─► S3 驱动：调用 getSignedUrl -> 生成 1 小时有效的只读 CDN 预签名 URL
       │
       ▼
前端 <img> 标签直接绑定获取到的完整 https:// 链接展示图片
```

---

## 📝 关键代码解读

### 1. 条件模块装配 (`files.module.ts`)

```typescript
// 根据数据库配置，按需加载关系型或文档型持久化模块
const infrastructurePersistenceModule = (databaseConfig() as DatabaseConfig)
  .isDocumentDatabase
  ? DocumentFilePersistenceModule
  : RelationalFilePersistenceModule;

// 根据文件驱动配置，按需加载对应的上传驱动模块
const infrastructureUploaderModule =
  (fileConfig() as FileConfig).driver === FileDriver.LOCAL
    ? FilesLocalModule
    : (fileConfig() as FileConfig).driver === FileDriver.S3
      ? FilesS3Module
      : FilesS3PresignedModule;

@Module({
  imports: [infrastructurePersistenceModule, infrastructureUploaderModule],
  providers: [FilesService],
  exports: [FilesService, infrastructurePersistenceModule],
})
export class FilesModule {}
```
> **为什么这样写？**
> 这是 NestJS 条件装配（Conditional Imports）的高级写法。避免在运行本地驱动时初始化多余的 AWS S3 SDK 依赖，或在连接 PostgreSQL 时引入 MongoDB 代码。

### 2. 序列化时动态生成访问链接 (`domain/file.ts`)

```typescript
export class FileType {
  @ApiProperty({ type: String, example: 'cbcfa8b8-3a25-4adb-a9c6-e325f0d0f3ae' })
  @Allow()
  id: string;

  @ApiProperty({ type: String, example: 'https://example.com/path/to/file.jpg' })
  @Transform(
    ({ value }) => {
      // 本地存储：拼接后端域名生成完整网络地址
      if ((fileConfig() as FileConfig).driver === FileDriver.LOCAL) {
        return (appConfig() as AppConfig).backendDomain + value;
      }
      // S3 存储：生成具有时效性 (1小时) 的 AWS S3 只读预签名安全 URL
      else if ([FileDriver.S3_PRESIGNED, FileDriver.S3].includes((fileConfig() as FileConfig).driver)) {
        const s3 = new S3Client({ /* 凭据配置 */ });
        const command = new GetObjectCommand({
          Bucket: (fileConfig() as FileConfig).awsDefaultS3Bucket ?? '',
          Key: value,
        });
        return getSignedUrl(s3, command, { expiresIn: 3600 });
      }
      return value;
    },
    { toPlainOnly: true }, // 仅在实体转换为纯 JSON 对象 (返回给前端) 时生效
  )
  path: string;
}
```
> **为什么这样写？**
> 1. 数据库解耦：数据库仅保存相对路径或存储桶内的对象 Key，如果未来更换域名或 CDN 地址，无需批量修改数据库。
> 2. 云存储安全：通过临时授权预签名 URL，S3 存储桶可设置为完全私有，外部只能通过带签名的安全链接限时下载。

### 3. S3 预签名 URL 快速签发 (`infrastructure/uploader/s3-presigned/files.service.ts`)

```typescript
async create(file: FileUploadDto): Promise<{ file: FileType; uploadSignedUrl: string }> {
  // 1. 文件类型白名单校验
  if (!file.fileName.match(/\.(jpg|jpeg|png|gif)$/i)) {
    throw new UnprocessableEntityException({ /* ... */ });
  }

  // 2. 文件体积上限校验 (5MB)
  if (file.fileSize > (this.configService.get('file.maxFileSize', { infer: true }) || 0)) {
    throw new PayloadTooLargeException({ /* ... */ });
  }

  // 3. 生成唯一文件名 Key 并签发预签名上传 URL
  const key = `${randomStringGenerator()}.${file.fileName.split('.').pop()?.toLowerCase()}`;
  const command = new PutObjectCommand({
    Bucket: this.configService.getOrThrow('file.awsDefaultS3Bucket', { infer: true }),
    Key: key,
    ContentLength: file.fileSize,
  });
  const uploadSignedUrl = await getSignedUrl(this.s3, command, { expiresIn: 3600 });

  // 4. 入库记录并返回给前端
  const data = await this.fileRepository.create({ path: key });
  return { file: data, uploadSignedUrl };
}
```
> **为什么这样写？**
> 前端只需向 NestJS 发送轻量的元数据 JSON，后端迅速签发签名链接并登记数据库记录，整个过程不处理任何文件流，极大降低了服务器负载。

---

## 🔗 与其他模块的关系

```text
               ┌────────────────┐
               │   UserModule   │ (或其他需要附件/图片的业务模块)
               └───────┬────────┘
                       │ 实体中通过 FileDto / FileType 关联
                       ▼
               ┌────────────────┐
               │  FilesModule   │ ◄─── AuthGuard('jwt') (JWT 登录鉴权保护)
               └───────┬────────┘ ◄─── ConfigModule (加载 FILE_DRIVER 及凭证)
                       │
       ┌───────────────┴───────────────┐
       ▼                               ▼
[Persistence Module]           [Uploader Module]
├── RelationalFilePersistence  ├── FilesLocalModule
└── DocumentFilePersistence    ├── FilesS3Module
                               └── FilesS3PresignedModule
```

- **依赖谁**：
  - `ConfigModule`：读取 `FILE_DRIVER`、S3 密钥、存储桶和区域配置。
  - `PassportModule`：通过 `AuthGuard('jwt')` 保护上传接口安全。
  - `DatabaseModule`：提供底层数据库存储能力。
- **被谁依赖**：
  - `UsersModule` 等具有文件/图片关联需求的业务模块（如用户的 `photo` 字段）。

---

## 💡 前端类比

| 后端概念 | 前端等价物 | 说明 |
| :--- | :--- | :--- |
| **多驱动上传模式** | 前端 `Upload` 组件的 `customRequest` 适配器模式 | UI 组件相同，配置不同的上传函数（走本地后端接口还是走 OSS SDK） |
| **S3 Presigned URL 上传** | 阿里云 OSS / 腾讯云 COS / 华为云 OBS 的**前端客户端直传方案** | 先调后端接口获取临时凭证/预签名 URL，再直接上传到对象存储，不占用业务服务器带宽 |
| **`@Transform` 动态 URL** | Axios 响应拦截器（Response Interceptor）或 Vue 计算属性 `computed` | 后端返回相对路径 `/avatar.png`，拦截器在展示前自动格式化为可访问的 CDN 绝对链接 |
| **`FileDto` (关联引用)** | 表单提交中的附件 ID 字段 `{ avatarId: string }` | 业务实体不直接存储文件数据，只持久化保存已上传文件的引用 ID |

---

## 🚀 学习建议

1. **第一步（本地模式）**：在 `.env` 中配置 `FILE_DRIVER=local`，先阅读 `infrastructure/uploader/local/` 目录，理解 Express `multer` 如何完成文件落盘与提供文件下载路由。
2. **第二步（领域转换）**：阅读 `domain/file.ts` 中的 `@Transform`，理解 NestJS 的序列化机制（`ClassSerializerInterceptor`）是如何在后端数据出口处动态重构属性值的。
3. **第三步（云原生进阶）**：阅读 `infrastructure/uploader/s3-presigned/`，理解客户端直传模式的握手机制与安全性考量。
