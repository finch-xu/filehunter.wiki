[English](Security) | [中文](Security-zh)

> FileHunter 内置的安全特性和防护措施。

## 🛡️ 概述

FileHunter 将安全性作为设计的首要目标。多层防御机制可抵御常见的攻击向量，包括路径遍历、符号链接逃逸、空字节注入和资源耗尽攻击。所有防护措施默认启用，无需额外配置。

## 🚫 路径遍历防护

`probe_candidate()` 函数会对每个请求路径进行规范化处理，然后通过 `starts_with(root_path)` 检查进行验证。任何试图逃出配置根目录的请求都会被阻止。

**工作原理：**

1. 原始 URL 路径在前缀匹配后进行百分号解码
2. `sanitize_path()` 拒绝任何包含 `..` 的路径组件
3. 通过 `tokio::fs::canonicalize()` 对完整路径进行规范化
4. 规范化后的路径必须以配置的根目录开头

**被阻止的示例：**

- `GET /imgs/../../../etc/passwd` -- `..` 组件被 `sanitize_path()` 拒绝，返回 404 响应
- `GET /imgs/%2e%2e/%2e%2e/etc/passwd` -- 解码为 `../..`，随后被拒绝

## 🔗 符号链接解析

所有路径都通过 `tokio::fs::canonicalize()` 进行解析，该函数会跟踪链中的每一个符号链接。如果最终解析路径超出配置的根目录范围，请求将被阻止并记录警告日志。

**示例：**

`/data/images/secret` 处有一个指向 `/etc/secrets` 的符号链接：

1. 请求：`GET /imgs/secret/passwords.txt`
2. 规范路径解析为 `/etc/secrets/passwords.txt`
3. `starts_with("/data/images")` 检查失败
4. 请求被阻止，记录警告日志

## 📁 隐藏文件（Dotfile）阻止

`sanitize_path()` 函数会拒绝任何路径组件首字节为 `.`（点号）的请求。这可以防止访问通常用于存储配置和敏感信息的隐藏文件和目录。

**被阻止的文件包括：**

- `.env` -- 环境变量，通常包含密钥
- `.git/` -- 仓库元数据
- `.htaccess` -- Apache 配置
- `.ssh/` -- SSH 密钥
- `.DS_Store` -- macOS 元数据

该检查应用于路径中的每个片段，因此深层嵌套的隐藏文件（如 `/imgs/subdir/.config/file`）同样会被阻止。

## 🚷 空字节拒绝

请求路径中的空字节（`\0`）会被 `sanitize_path()` 拒绝。这可以防止空字节截断攻击——操作系统可能将空字节解释为字符串终止符，从而允许访问非预期的文件。

该检查在百分号解码之后执行，因此编码后的空字节（`%00`）同样会被捕获。

## 🔒 Content-Type 防护

`X-Content-Type-Options: nosniff` 响应头会设置在**所有**响应上，包括成功的文件响应和错误响应。这可以防止浏览器进行 MIME 类型嗅探，在提供用户上传内容时可能导致安全漏洞。

## 📏 请求大小限制

三个可配置的限制项用于防御超大请求：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `max_body_size` | 1 MB | `Content-Length` 最大值。超出时返回 **413 Payload Too Large**。 |
| `max_header_size` | 8 KB | 请求行加所有请求头的最大总大小。 |
| `max_headers` | 64 | 最大 HTTP 请求头数量。 |

在 `[server]` 中配置：

```toml
[server]
max_body_size = "1MB"
max_header_size = "8KB"
max_headers = 64
```

## ⏱️ 连接超时

`connection_timeout` 设置限制单个连接的最大生命周期。这可以防御 slow-loris 等资源耗尽攻击。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `connection_timeout` | 300s | 最大连接生命周期。设为 `0` 表示无限制（不建议在生产环境使用）。 |

超时通过 `tokio::time::timeout` 强制执行，适用于整个连接生命周期。

```toml
[server]
connection_timeout = 300
```

## 📦 文件大小限制

`max_file_size` 设置限制可提供服务的文件最大大小。超出此限制的文件在搜索过程中会被静默跳过。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `max_file_size` | 10 MB | 最大文件大小。通过打开后的 `fstat` 检查（TOCTOU 安全）。设为 `0` 禁用限制。 |

大小检查使用已打开文件描述符上的 `fstat`，可防止检查时间与使用时间（TOCTOU）竞态条件。

支持按 location 覆盖：

```toml
[server]
max_file_size = "10MB"

[[locations]]
prefix = "/videos"
mode = "sequential"
max_file_size = "500MB"
```

## 🔗 路径段边界匹配

前缀匹配强制执行路径段边界检查，以防止前缀混淆攻击。前缀 `/imgs` 会匹配 `/imgs/photo.jpg`，但**不会**匹配 `/imgs-extra/photo.jpg`。

这通过验证前缀匹配后紧跟的字符是 `/` 路径分隔符来实现。

## 📋 方法限制

仅允许 `GET` 和 `HEAD` HTTP 方法。所有其他方法会收到 **405 Method Not Allowed** 响应。通过阻止写操作，最大程度地减少攻击面。

## 🔐 基本认证（Basic Auth）

FileHunter 内置可选的全局 HTTP 基本认证机制。启用后，所有请求（健康检查端点除外）都必须包含有效的凭证。

**工作原理：**

1. 服务器从传入请求中读取 `Authorization: Basic <base64>` 头
2. Base64 编码的值被解码，并在第一个冒号处分割为 `username:password`（根据 RFC 7617，密码可以包含冒号）
3. 使用**常量时间比较**（XOR-fold）验证凭证，以防止时序攻击
4. 如果认证失败，返回 **401 Unauthorized** 响应，并附带 `WWW-Authenticate: Basic realm="<realm>"` 头

**配置方式：**

```toml
[server.basic_auth]
enabled = true
username = "admin"
password = "s3cr3t"
realm = "filehunter"             # 可选，默认为 "filehunter"
```

**要点说明：**

- 基本认证**默认禁用**，需通过 `enabled = true` 显式启用。
- 健康检查端点（`/health`、`/ready`）**免于认证**，确保 Kubernetes 探针和负载均衡器健康检查无需凭证即可正常工作。
- 认证检查在健康端点**之后**、速率限制**之前**执行，因此未认证的请求不会消耗限流配额。
- 密码比较使用常量时间 XOR-fold 防止时序侧信道攻击——无论不匹配发生在哪个位置，比较始终会处理所有字节。
- 启用基本认证时，`username` 和 `password` 都必须非空（在启动时验证）。

## 🚦 按 IP 速率限制

FileHunter 内置了可选的基于 GCRA 的按 IP 速率限制器，由 `governor` crate 驱动。启用后，每个客户端 IP 地址会被独立跟踪和限流。

**工作原理：**

1. 每个传入请求按客户端 IP 地址进行分组
2. 速率限制器使用通用信元速率算法（GCRA）决定是否允许或拒绝请求
3. 如果请求超出配置的速率，返回 **429 Too Many Requests** 响应，并附带 `Retry-After` 头指示客户端应等待的秒数
4. 后台清理任务定期从速率限制器的内部状态中移除过期条目，防止内存增长

**配置方式：**

```toml
[server.rate_limit]
enabled = true
requests_per_second = 10         # 每个 IP 的持续请求速率
burst_size = 30                  # 允许超出基准速率的短时突发量
cleanup_interval = 600           # 清理任务间隔（秒）
```

**要点说明：**

- 速率限制**默认禁用**，需通过 `enabled = true` 显式启用。
- `burst_size` 决定了在限流生效前可以发送的短时突发请求数。建议 >= `requests_per_second`。
- `Retry-After` 头的值始终至少为 1 秒。
- 速率限制在**所有其他请求处理之前**进行检查（方法检查、Content-Length、文件搜索），最大程度减少被限流请求的资源消耗。

## ✅ 配置验证

配置文件在启动时进行以下验证检查：

- **重复前缀** -- 拒绝，防止路由歧义
- **前缀中的空字节** -- 拒绝，防止注入攻击
- **前缀中的 `..`** -- 拒绝，防止路径遍历
- **空路径** -- 拒绝，确保搜索根目录有效
- **无效的 `ByteSize` 值** -- 拒绝，并返回描述性的解析错误信息

如果任何验证检查失败，FileHunter 会立即退出并输出描述问题的错误信息。
