[English](Configuration-Reference) | [中文](Configuration-Reference-zh)

> FileHunter 的完整配置字段参考。

## 📋 概述

FileHunter 使用单个 TOML 配置文件（通常为 `config.toml`）来定义服务器行为、URL 路由和文件搜索路径。配置分为三个部分：

- **`[server]`** — 全局服务器设置（绑定地址、限制、超时）
- **`[server.cors]`** — 跨域资源共享（CORS）设置
- **`[server.rate_limit]`** — 按 IP 速率限制设置
- **`[server.compression]`** — 响应压缩设置
- **`[server.basic_auth]`** — HTTP 基本认证设置
- **`[[locations]]`** — URL 前缀路由规则和搜索模式
- **`[[locations.paths]]`** — 每个位置的文件系统根目录和扩展名过滤器

## 🖥️ 服务器配置（`[server]`）

`[server]` 部分的所有字段均为可选，且具有合理的默认值。

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `bind` | 字符串 | `"0.0.0.0:8080"` | 服务器监听的地址和端口。 |
| `keepalive` | 布尔值 | `true` | 启用 HTTP 长连接。 |
| `connection_timeout` | 整数 | `300` | 连接超时时间（秒）。设为 `0` 表示无限制。 |
| `max_header_size` | ByteSize | `8192`（8KB） | 单个 HTTP 头的最大大小。必须 >= 8KB。 |
| `max_headers` | 整数 | `64` | 每个请求的最大 HTTP 头数量。 |
| `max_body_size` | ByteSize | `1048576`（1MB） | HTTP 请求体的最大大小。 |
| `http2_max_streams` | 整数 | `128` | 每个连接的最大并发 HTTP/2 流数量。 |
| `max_file_size` | ByteSize | `10485760`（10MB） | 全局响应文件大小上限。设为 `0` 表示无限制。可在每个位置单独覆盖。 |
| `stream_buffer_size` | ByteSize | `65536`（64KB） | 文件流式传输的缓冲区大小。必须 > 0。 |

## 🌐 CORS 配置（`[server.cors]`）

控制跨域资源共享响应头。所有字段均为可选，且具有合理的默认值。CORS **默认禁用**。

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `enabled` | 布尔值 | `false` | 启用 CORS 头注入。为 `false` 时不添加任何 CORS 头。 |
| `allow_origins` | 字符串数组 | `["*"]` | 允许的来源。使用 `["*"]` 允许任意来源，或列出具体来源如 `["https://example.com"]`。 |
| `allow_methods` | 字符串数组 | `["GET", "HEAD", "OPTIONS"]` | CORS 请求中允许的 HTTP 方法。使用 `["*"]` 允许所有方法。 |
| `allow_headers` | 字符串数组 | `["*"]` | CORS 请求中允许的请求头。使用 `["*"]` 允许所有请求头。 |
| `expose_headers` | 字符串数组 | `["Content-Length", "Content-Type"]` | 暴露给浏览器的响应头。使用 `["*"]` 暴露所有响应头。 |
| `max_age` | 整数 | `86400` | 浏览器缓存预检响应的时长（秒）。 |
| `allow_credentials` | 布尔值 | `false` | 是否包含 `Access-Control-Allow-Credentials: true`。**不能**与 `allow_origins = ["*"]` 同时使用。 |

**验证规则：**

- `allow_credentials = true` 与 `allow_origins = ["*"]` 同时使用会在启动时被拒绝（根据 CORS 规范，凭证需要显式指定来源）。

## ⚡ 速率限制配置（`[server.rate_limit]`）

使用 GCRA（通用信元速率算法）控制按 IP 的速率限制。所有字段均为可选，且具有合理的默认值。速率限制**默认禁用**。

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `enabled` | 布尔值 | `false` | 启用按 IP 速率限制。为 `false` 时所有请求均不受限制。 |
| `requests_per_second` | 整数 | `10` | 每个 IP 地址允许的持续请求速率。启用时必须 > 0。 |
| `burst_size` | 整数 | `30` | 允许超出持续速率的最大突发请求数。启用时必须 > 0。建议 >= `requests_per_second`。 |
| `cleanup_interval` | 整数 | `600` | 后台清理任务移除过期速率限制条目的间隔（秒）。 |

**验证规则：**

- 启用速率限制时，`requests_per_second` 必须 > 0。
- 启用速率限制时，`burst_size` 必须 > 0。

**行为：**

- 被限流的请求会收到 **429 Too Many Requests** 响应，附带 `Retry-After` 头。
- 速率限制在所有其他请求处理之前检查。

## 📦 压缩配置（`[server.compression]`）

控制可选的响应压缩。所有字段均为可选，且具有合理的默认值。压缩**默认禁用**。

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `enabled` | 布尔值 | `false` | 启用响应压缩。为 `false` 时响应永远不会被压缩。 |
| `algorithms` | 字符串数组 | `["gzip", "br"]` | 提供的压缩算法。有效值：`"gzip"`、`"deflate"`、`"br"`（Brotli）、`"zstd"`。 |
| `min_size` | ByteSize | `1024`（1KB） | 应用压缩的最小响应体大小。小于此阈值的文件将不压缩直接发送。 |

**验证规则：**

- `algorithms` 只能包含有效值：`gzip`、`deflate`、`br`、`zstd`。未知算法会在启动时被拒绝。
- 启用压缩时，`algorithms` 不能为空。

**行为：**

- 服务器读取客户端的 `Accept-Encoding` 头，从配置的算法列表中选择最佳匹配算法。
- 已压缩的格式（图片、视频、归档文件）会根据 MIME 类型自动跳过。
- 应用压缩时，`Content-Length` 头会被移除，响应改为使用分块传输编码。

## 🔐 基本认证配置（`[server.basic_auth]`）

控制可选的全局 HTTP 基本认证。所有字段均为可选，且具有合理的默认值。基本认证**默认禁用**。

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `enabled` | 布尔值 | `false` | 启用 HTTP 基本认证。为 `false` 时所有请求均无需凭证。 |
| `username` | 字符串 | `""` | 认证所需的用户名。启用时必须非空。 |
| `password` | 字符串 | `""` | 认证所需的密码。启用时必须非空。 |
| `realm` | 字符串 | `"filehunter"` | 在 `WWW-Authenticate` 头中发送的认证领域名称。 |

**验证规则：**

- 启用基本认证时，`username` 不能为空。
- 启用基本认证时，`password` 不能为空。

**行为：**

- 未认证的请求会收到 **401 Unauthorized** 响应，附带 `WWW-Authenticate: Basic realm="<realm>"` 头。
- 健康检查端点（`/health`、`/ready`）**免于认证**。
- 密码比较使用常量时间 XOR-fold 防止时序攻击。
- 认证在健康端点之后、速率限制之前检查。

## 📍 位置配置（`[[locations]]`）

每个 `[[locations]]` 块定义一个 URL 前缀以及该前缀下文件的搜索方式。服务器使用最长前缀匹配——更具体的前缀优先于较短的前缀。

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `prefix` | 字符串 | *（必填）* | 该位置的 URL 路径前缀（例如 `"/imgs"`）。`"/"` 作为兜底匹配。必须以 `/` 开头。不能包含空字节或 `..`。规范化时会去除尾部斜杠。重复的前缀会被拒绝。 |
| `mode` | 字符串 | `"sequential"` | 搜索模式：`"sequential"` 按顺序检查路径，`"concurrent"` 并行搜索所有路径，`"latest_modified"` 返回所有路径中最近修改的匹配文件。 |
| `max_file_size` | ByteSize | *（继承自 `[server]`）* | 每个位置的文件大小上限覆盖。如果省略，则回退到全局 `[server].max_file_size`。 |
| `paths` | 数组 | *（必填）* | 一个或多个 `[[locations.paths]]` 条目，定义文件搜索的位置。至少需要一个路径。 |

## 📂 搜索路径配置（`[[locations.paths]]`）

每个 `[[locations.paths]]` 块指定一个根目录和可选的扩展名过滤器。

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `root` | 字符串 | *（必填）* | 文件搜索的根目录绝对路径。 |
| `extensions` | 字符串数组 | *（所有文件）* | 允许的文件扩展名列表，不含前导点号（例如 `["jpg", "png"]`）。如果省略或为空，则允许所有文件类型。 |

## 📏 ByteSize 格式

`ByteSize` 类型的字段接受原始整数（以字节为单位）或带单位后缀的可读字符串。

| 格式 | 示例 | 字节数 |
|---|---|---|
| 原始整数 | `65536` | 65,536 |
| 字节 | `"8192B"` | 8,192 |
| 千字节 | `"64KB"` 或 `"64K"` | 65,536 |
| 兆字节 | `"10MB"` 或 `"10M"` | 10,485,760 |
| 吉字节 | `"2GB"` 或 `"2G"` | 2,147,483,648 |

单位后缀**不区分大小写** — `"10mb"`、`"10MB"` 和 `"10Mb"` 均等效。

## ✅ 验证规则

加载配置时会强制执行以下规则：

- `max_header_size` 必须 **>= 8KB**（8192 字节）— 这是 hyper 接受的最小值。
- `stream_buffer_size` 必须 **> 0**。
- `[server.cors]` 中 `allow_credentials = true` 与 `allow_origins = ["*"]` 不兼容。
- 启用 `[server.rate_limit]` 时，`requests_per_second` 和 `burst_size` 必须 **> 0**。
- `[server.compression]` 中 `algorithms` 只能包含有效值（`gzip`、`deflate`、`br`、`zstd`）。
- 启用 `[server.compression]` 时，`algorithms` 不能为**空**。
- 启用 `[server.basic_auth]` 时，`username` 和 `password` 不能为**空**。
- 至少需要一个 `[[locations]]` 块。
- 每个位置必须至少有一个 `[[locations.paths]]` 条目。
- `prefix` 不能包含**空字节**或 **`..`** 路径遍历序列。
- 规范化后的重复前缀会被**拒绝**。
- 前缀规范化：确保前缀以 `"/"` 开头，并移除尾部的 `"/"`。

## 📄 完整示例

一个包含所有字段的完整注释 `config.toml`：

```toml
[server]
bind = "0.0.0.0:8080"            # 监听地址和端口
keepalive = true                  # 启用 HTTP 长连接
connection_timeout = 300          # 连接超时时间（秒），0 = 无限制
max_header_size = "8KB"           # hyper 要求最小 8KB
max_headers = 64                  # 最大 HTTP 头数量
max_body_size = "1MB"             # 最大请求体大小
http2_max_streams = 128           # 最大并发 HTTP/2 流数量
max_file_size = "10MB"            # 全局最大文件大小（0 = 无限制）
stream_buffer_size = "64KB"       # 流式传输缓冲区大小（必须 > 0）

# CORS — 允许特定来源并携带凭证
[server.cors]
enabled = true
allow_origins = ["https://example.com", "https://app.example.com"]
allow_methods = ["GET", "HEAD", "OPTIONS"]
allow_headers = ["*"]
expose_headers = ["Content-Length", "Content-Type"]
max_age = 86400
allow_credentials = true

# 按 IP 速率限制
[server.rate_limit]
enabled = true
requests_per_second = 10
burst_size = 30
cleanup_interval = 600

# 响应压缩 — 压缩文本类响应
[server.compression]
enabled = true
algorithms = ["gzip", "br"]      # gzip 兼容性好，Brotli 压缩率高
min_size = "1KB"                  # 跳过小文件压缩

# 基本认证 — 使用用户名/密码保护
[server.basic_auth]
enabled = true
username = "admin"
password = "s3cr3t"
realm = "filehunter"              # 浏览器登录对话框中显示

# 静态图片文件 — 在两个目录中顺序搜索
[[locations]]
prefix = "/imgs"                  # 最长前缀匹配优先
mode = "sequential"               # 按声明顺序检查路径
max_file_size = "50MB"            # 覆盖：允许更大的图片

[[locations.paths]]
root = "/data/images/primary"     # 首先搜索的目录
extensions = ["jpg", "jpeg", "png", "webp"]

[[locations.paths]]
root = "/data/images/archive"     # 上面未找到时搜索此目录
extensions = ["jpg", "jpeg", "png", "webp"]

# 视频文件 — 返回所有路径中最新版本
[[locations]]
prefix = "/videos"
mode = "latest_modified"          # 返回最近修改的匹配文件
max_file_size = "0"               # 视频文件无大小限制

[[locations.paths]]
root = "/data/videos/current"
extensions = ["mp4", "mkv"]

[[locations.paths]]
root = "/data/videos/staging"
extensions = ["mp4", "mkv"]

# 兜底匹配 — 并发搜索，无扩展名过滤
[[locations]]
prefix = "/"                      # 匹配上面未匹配到的任何路径
mode = "concurrent"               # 并行搜索所有路径

[[locations.paths]]
root = "/data/general"
# 省略 extensions — 允许所有文件类型
```
