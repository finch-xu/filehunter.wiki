[English](Configuration-Examples) | [中文](Configuration-Examples-zh)

> 常见部署场景的真实配置示例。

本页面提供完整的、可直接复制使用的 FileHunter 配置示例。每个示例针对一个具体的部署场景，包含完整的 TOML 配置及关键设计决策的说明。所有字段及其默认值的完整参考，请查看[[配置参考|Configuration-Reference-zh]]。

---

## 1. 🟢 最简配置

最简单的 FileHunter 配置：一个通配路由，从单一目录提供所有文件，不做扩展名过滤。未指定的字段均使用默认值。

```toml
[server]
bind = "0.0.0.0:8080"            # 监听所有网络接口，端口 8080

[[locations]]
prefix = "/"                      # 通配路由：匹配所有请求路径

[[locations.paths]]
root = "/data/files"              # 从此目录提供文件
```

**要点说明：**

- 启动 FileHunter 只需 `bind` 以及一个包含一条路径的 location。
- `mode` 默认为 `sequential`，`max_file_size` 默认为 `10MB`，其他所有服务器参数均使用默认值。
- 未设置 `extensions` 表示 `/data/files` 下的所有文件类型均可被访问。
- 例如请求 `GET /reports/q4.pdf` 会查找 `/data/files/reports/q4.pdf`。

---

## 2. 🎨 按内容类型多前缀路由

为图片、文档和视频分别设置不同的 URL 前缀，并为每种内容类型配置相应的扩展名过滤器，防止从共享存储中提供错误的内容类型。

```toml
[server]
bind = "0.0.0.0:8080"
max_file_size = "50MB"            # 全局限制，覆盖大部分内容

# 图片资源
[[locations]]
prefix = "/images"
mode = "sequential"

[[locations.paths]]
root = "/data/images"
extensions = ["jpg", "jpeg", "png", "gif", "webp", "svg"]

# 办公文档和文本文件
[[locations]]
prefix = "/docs"
mode = "sequential"

[[locations.paths]]
root = "/data/documents"
extensions = ["pdf", "docx", "xlsx", "pptx", "txt", "csv"]

# 视频文件
[[locations]]
prefix = "/videos"
mode = "sequential"

[[locations.paths]]
root = "/data/videos"
extensions = ["mp4", "mkv", "avi", "mov", "webm"]
```

**要点说明：**

- 每个前缀路由到独立目录，且仅允许匹配的文件类型。
- 扩展名过滤器可以防止意外暴露无关文件（例如文档目录中的 `.env` 文件）。
- 扩展名不带前导点：使用 `"jpg"` 而非 `".jpg"`。
- 最长前缀匹配意味着 `/images/photo.png` 会命中 `/images` 路由，而不是 `/` 通配路由。

---

## 3. 🌐 NFS / 网络存储 + 并发模式

当文件分布在多个延迟不可预测的 NFS 挂载点上时，`concurrent` 模式会并行探测所有根目录，并返回第一个成功的结果。

```toml
[server]
bind = "0.0.0.0:8080"
connection_timeout = 600          # 为较慢的 NFS 操作增加超时时间

[[locations]]
prefix = "/shared"
mode = "concurrent"               # 跨所有 NFS 挂载点并行 I/O

[[locations.paths]]
root = "/mnt/nfs-server-a/files"

[[locations.paths]]
root = "/mnt/nfs-server-b/files"

[[locations.paths]]
root = "/mnt/nfs-server-c/files"
```

**要点说明：**

- `concurrent` 模式会同时向三个 NFS 挂载点发起并行探测。
- 第一个返回有效文件的根目录获胜；其余探测被取消。
- 这消除了当某个 NFS 服务器响应缓慢或暂时不可达时的队头阻塞问题。
- 将 `connection_timeout` 增加到 600 秒，可以在不断开客户端连接的前提下适应较慢的网络存储。

---

## 4. 🔄 镜像存储 / 分阶段部署

使用 `latest_modified` 模式，当同一文件名存在于生产、预发布和归档目录中时，始终提供最新版本。

```toml
[server]
bind = "0.0.0.0:8080"

[[locations]]
prefix = "/assets"
mode = "latest_modified"          # 始终提供最新版本

[[locations.paths]]
root = "/data/production"

[[locations.paths]]
root = "/data/staging"

[[locations.paths]]
root = "/data/archive"
```

**要点说明：**

- `latest_modified` 模式会检查所有根目录，并比较每个文件的修改时间戳（`mtime`）。
- 返回 `mtime` 最新的文件，无论它位于哪个根目录中。
- 非常适合分阶段部署：将新版本推送到 `/data/staging`，无需修改生产目录即可立即提供服务。
- 与 `concurrent` 模式不同，此模式在响应前始终会扫描每个根目录（因为需要比较所有候选文件）。

---

## 5. 📐 按路由差异化文件大小限制

为不同内容类型设置不同的文件大小限制。缩略图使用严格上限，完整图片允许更大空间，视频则允许非常大的文件。

```toml
[server]
bind = "0.0.0.0:8080"
max_file_size = "10MB"            # 全局默认值

# 缩略图：严格大小限制
[[locations]]
prefix = "/thumbnails"
max_file_size = "1MB"             # 覆盖：超过 1MB 的文件将被跳过

[[locations.paths]]
root = "/data/thumbnails"
extensions = ["jpg", "png", "webp"]

# 完整图片：较宽松的限制
[[locations]]
prefix = "/images"
max_file_size = "20MB"            # 覆盖：允许最大 20MB

[[locations.paths]]
root = "/data/images"
extensions = ["jpg", "jpeg", "png", "gif", "webp", "svg", "bmp"]

# 视频文件：大文件限制
[[locations]]
prefix = "/videos"
max_file_size = "500MB"           # 覆盖：允许大视频文件

[[locations.paths]]
root = "/data/videos"
extensions = ["mp4", "mkv", "webm", "avi"]
```

**要点说明：**

- location 级别的 `max_file_size` 会覆盖 `[server]` 中的全局默认值。
- 超过限制的文件在搜索过程中会被静默跳过（如同不存在）。
- 将 `max_file_size` 设为 `0` 可以完全禁用该前缀的大小限制。
- 大小值支持人类可读字符串如 `"1MB"`、`"500MB"`、`"2GB"`，也支持原始字节整数如 `1048576`。

---

## 6. 🔍 精细化扩展名过滤

同一 location 下的多个路径可以各自设置不同的扩展名过滤器。这允许在一个 URL 前缀下整合不同的内容源，同时控制每个目录允许提供的文件类型。

```toml
[server]
bind = "0.0.0.0:8080"

[[locations]]
prefix = "/media"
mode = "sequential"

# 第一个路径：仅允许 Web 安全的图片格式
[[locations.paths]]
root = "/data/web-images"
extensions = ["jpg", "png", "webp", "svg"]

# 第二个路径：也允许传统格式
[[locations.paths]]
root = "/data/legacy-images"
extensions = ["bmp", "tiff", "gif"]

# 第三个路径：视频内容
[[locations.paths]]
root = "/data/video-clips"
extensions = ["mp4", "webm"]

# 另一个 location，不做扩展名过滤
[[locations]]
prefix = "/raw"

# 未指定 extensions — 提供任何文件类型
[[locations.paths]]
root = "/data/raw-assets"
```

**要点说明：**

- 扩展名过滤器是按路径配置的，而非按 location。每个 `[[locations.paths]]` 条目可以限制自己允许的文件类型。
- 完全省略 `extensions` 字段表示该根目录下的所有文件类型均可被访问。
- 在 `sequential` 模式下，路径按配置顺序探测：先 `/data/web-images`，然后 `/data/legacy-images`，最后 `/data/video-clips`。
- 这使你可以通过在配置中调整顺序来设定目录或格式的优先级。

---

## 7. 🌐 前端应用 CORS 配置

启用 CORS 允许不同域名的前端应用直接从 FileHunter 获取文件。本示例限制只允许两个特定来源访问，并启用凭证以支持认证请求。

```toml
[server]
bind = "0.0.0.0:8080"

[server.cors]
enabled = true
allow_origins = ["https://app.example.com", "https://admin.example.com"]
allow_methods = ["GET", "HEAD", "OPTIONS"]
allow_headers = ["Authorization", "Content-Type"]
expose_headers = ["Content-Length", "Content-Type"]
max_age = 3600                   # 预检响应缓存 1 小时
allow_credentials = true         # 允许携带 Cookie / Authorization 头

[[locations]]
prefix = "/"

[[locations.paths]]
root = "/data/files"
```

**要点说明：**

- `enabled = true` 激活 CORS 头注入。未设置此项时，无论其他配置如何，都不会添加 CORS 头。
- 当 `allow_credentials = true` 时，必须列出具体来源而非 `"*"`（这是 CORS 规范的要求）。
- `allow_headers` 可设为 `["*"]` 接受任何请求头，或限定为具体头如 `["Authorization"]` 以实现更严格的控制。
- `max_age = 3600` 告知浏览器将预检响应缓存 1 小时，减少 OPTIONS 请求数量。
- 预检（OPTIONS）请求由 CORS 层自动处理。

---

## 8. 🚦 公共 API 速率限制

通过限制每个客户端 IP 的持续速率为每秒 20 个请求、突发配额 50 个，保护公开的 FileHunter 实例免受滥用。

```toml
[server]
bind = "0.0.0.0:8080"

[server.rate_limit]
enabled = true
requests_per_second = 20         # 每个 IP 的持续速率
burst_size = 50                  # 允许短时突发
cleanup_interval = 300           # 每 5 分钟清理过期条目

[[locations]]
prefix = "/"

[[locations.paths]]
root = "/data/public"
```

**要点说明：**

- `enabled = true` 激活按 IP 速率限制。未设置此项时，所有请求均不受限制。
- `requests_per_second` 设置长期持续速率。`burst_size` 允许临时超出此速率的峰值（例如浏览器同时发起多个图片请求）。
- 当客户端超出限制时，会收到 `429 Too Many Requests` 响应，附带 `Retry-After` 头指示需要等待的时间。
- `cleanup_interval` 控制后台任务清理过期条目的频率。较低的值可以更快释放内存，但会消耗略多的 CPU。
- 速率限制在所有其他请求处理之前检查（方法检查、文件搜索），因此被限流的请求对服务器影响最小。

---

## 9. 🏭 生产环境完整配置

一个全面的配置，显式设置并注释了所有字段。适合作为生产环境部署的起始模板。

```toml
[server]
bind = "0.0.0.0:8080"            # 监听地址
keepalive = true                  # HTTP/1.1 keep-alive
connection_timeout = 300          # 秒，0 = 无限制
max_header_size = "16KB"          # 请求行 + 请求头大小限制
max_headers = 100                 # 最大请求头数量
max_body_size = "1MB"             # Content-Length 限制（超出返回 413）
http2_max_streams = 256           # 每连接 HTTP/2 并发流数
max_file_size = "50MB"            # 全局文件大小限制（0 = 无限制）
stream_buffer_size = "128KB"      # 响应流式传输块大小

# CORS — 允许 CDN 消费者
[server.cors]
enabled = true
allow_origins = ["*"]             # 公共 CDN，允许任意来源
allow_methods = ["GET", "HEAD"]
max_age = 86400

# 速率限制 — 防止滥用
[server.rate_limit]
enabled = true
requests_per_second = 50
burst_size = 100
cleanup_interval = 300

# 压缩 — 为公网客户端压缩文本类内容
[server.compression]
enabled = true
algorithms = ["gzip", "br"]
min_size = "1KB"

# 高优先级图片服务
[[locations]]
prefix = "/cdn/images"
mode = "sequential"               # 确定性优先级，按配置顺序
max_file_size = "20MB"            # 覆盖：图片最大 20MB

[[locations.paths]]
root = "/data/primary/images"
extensions = ["jpg", "jpeg", "png", "gif", "webp", "svg", "avif"]

[[locations.paths]]
root = "/data/backup/images"
extensions = ["jpg", "jpeg", "png", "gif", "webp", "svg", "avif"]

# 文档服务，来自多个数据源
[[locations]]
prefix = "/cdn/docs"
mode = "concurrent"               # 跨存储并行搜索
max_file_size = "100MB"           # 允许大型 PDF 文件

[[locations.paths]]
root = "/data/primary/documents"
extensions = ["pdf", "docx", "xlsx", "pptx"]

[[locations.paths]]
root = "/data/secondary/documents"
extensions = ["pdf", "docx", "xlsx", "pptx"]

# 视频使用 latest_modified 模式，适配分阶段部署
[[locations]]
prefix = "/cdn/videos"
mode = "latest_modified"          # 始终提供最新版本
max_file_size = "2GB"             # 大型视频文件

[[locations.paths]]
root = "/data/production/videos"
extensions = ["mp4", "mkv", "webm"]

[[locations.paths]]
root = "/data/staging/videos"
extensions = ["mp4", "mkv", "webm"]

# 通配路由，处理其他所有请求
[[locations]]
prefix = "/"
mode = "sequential"

[[locations.paths]]
root = "/data/general"
```

**要点说明：**

- 所有 `[server]` 字段均显式列出，没有任何隐式默认值。
- 三种不同的搜索模式分别用于不同的 location，根据用途选择：`sequential` 提供确定性优先级，`concurrent` 用于并行多源搜索，`latest_modified` 用于版本化内容。
- location 级别的 `max_file_size` 在需要时覆盖全局的 `50MB` 默认值。
- 末尾的 `"/"` 通配路由处理所有未匹配更具体前缀的请求。最长前缀匹配确保 `/cdn/images/photo.jpg` 始终命中 `/cdn/images`，而不是 `/`。
- `stream_buffer_size = "128KB"` 将默认的 64KB 流式传输块大小增加到 128KB，以提高大文件的传输吞吐量。

---

## 10. 🐳 Docker 部署

完整的 Docker 部署方案，包含 TOML 配置和匹配的 `docker-compose.yml`。容器内的路径必须与 TOML 中的 `root` 字段一致。

**config.toml:**

```toml
[server]
bind = "0.0.0.0:8080"            # 在容器内监听
max_file_size = "50MB"
stream_buffer_size = "128KB"

[[locations]]
prefix = "/images"
mode = "sequential"

[[locations.paths]]
root = "/data/images"             # 必须与卷挂载目标路径一致
extensions = ["jpg", "jpeg", "png", "gif", "webp", "svg"]

[[locations]]
prefix = "/docs"
mode = "concurrent"

[[locations.paths]]
root = "/data/documents"          # 必须与卷挂载目标路径一致
extensions = ["pdf", "docx", "xlsx", "txt"]

[[locations]]
prefix = "/"

[[locations.paths]]
root = "/data/general"            # 必须与卷挂载目标路径一致
```

**docker-compose.yml:**

```yaml
services:
  filehunter:
    image: filehunter:latest
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    volumes:
      - ./config.toml:/etc/filehunter/config.toml:ro
      - /data/images:/data/images:ro
      - /data/documents:/data/documents:ro
      - /data/general:/data/general:ro
    restart: unless-stopped
```

**要点说明：**

- 配置文件以只读方式（`:ro`）挂载到 `/etc/filehunter/config.toml`，这是容器内的默认配置路径。
- 宿主机上的每个数据目录都映射到容器内与 TOML `root` 字段一致的路径。
- 所有卷均使用 `:ro`（只读），因为 FileHunter 只读取文件，从不写入。
- `restart: unless-stopped` 确保服务在崩溃或主机重启后自动恢复。
- 若使用预构建镜像，将 `build` 部分替换为 `image: your-registry/filehunter:tag` 即可。

---

## 11. 📦 公网部署响应压缩

为独立公网部署启用响应压缩，适用于 FileHunter 直接向互联网客户端提供文本类文件（日志、CSV、JSON、XML）且无反向代理的场景。

```toml
[server]
bind = "0.0.0.0:8080"

[server.compression]
enabled = true
algorithms = ["gzip", "br", "zstd"]  # 广泛的算法支持
min_size = "1KB"                      # 跳过小文件

[[locations]]
prefix = "/data"
mode = "sequential"

[[locations.paths]]
root = "/data/exports"
extensions = ["csv", "json", "xml", "txt", "log"]
```

**要点说明：**

- 压缩**默认禁用** — 必须显式设置 `enabled = true` 才能启用。
- 最适合直接向公网客户端提供文本类内容的场景。图片、视频和归档文件已经过压缩，会被自动跳过。
- `min_size = "1KB"` 避免了压缩极小文件时压缩收益可忽略不计的额外开销。
- 如果 FileHunter 部署在已处理压缩的反向代理（Nginx、Caddy 等）后面，建议保持压缩**禁用**，以避免双重编码和不必要的 CPU 消耗。

---

## 12. 🔐 内部服务基本认证

使用 HTTP 基本认证保护内部文件服务器。健康检查端点保持无需凭证即可访问，以便 Kubernetes 等编排工具正常使用。

```toml
[server]
bind = "0.0.0.0:8080"

[server.basic_auth]
enabled = true
username = "admin"
password = "s3cr3t"
realm = "internal-files"         # 浏览器登录对话框中显示

[[locations]]
prefix = "/"

[[locations.paths]]
root = "/data/internal"
```

**要点说明：**

- 基本认证**默认禁用** — 必须显式设置 `enabled = true` 才能启用。
- 健康检查端点（`/health` 和 `/ready`）**免于认证**，确保 Kubernetes 探针和负载均衡器健康检查可以正常工作。
- 密码比较使用**常量时间 XOR-fold**，防止时序侧信道攻击。
- `realm` 字段控制浏览器登录对话框中显示的文本。如果省略，默认为 `"filehunter"`。
- 启用时，`username` 和 `password` 都必须非空——在启动时验证。
- 认证在速率限制**之前**检查，因此未认证的请求不会消耗限流配额。
- 生产环境中，建议将基本认证与 TLS 结合使用（例如通过反向代理），以保护传输中的凭证。
