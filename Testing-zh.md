[English](Testing) | [中文](Testing-zh)

## 测试

FileHunter 附带 **106 个测试**，覆盖配置解析、路径安全、HTTP 行为、搜索逻辑、路由匹配和认证。测试套件使用 Rust 内置的 `#[test]` / `#[tokio::test]` 框架，无需外部测试运行器。

### 运行测试

```bash
cargo test                    # 全部 106 个测试
cargo test --lib              # 仅单元测试（73 个）
cargo test --test integration # 仅集成测试（33 个）
cargo test -- <name>          # 按名称子串过滤测试
```

### 测试架构

```
┌───────────────────────────────────────────────┐
│             单元测试 (73)                       │
│        内联 #[cfg(test)] 模块                   │
├───────────────────┬───────────────────────────┤
│  config::tests    │     server::tests         │
│  27 个测试         │     46 个测试              │
├───────────────────┴───────────────────────────┤
│            集成测试 (33)                        │
│         tests/integration.rs                  │
│    tempdir + Request<Empty<Bytes>>            │
└───────────────────────────────────────────────┘
```

项目采用 **lib+bin 双 crate 模式**（`src/lib.rs` 重新导出模块），使 `tests/` 目录下的集成测试可以通过 `use filehunter::config::*` 导入内部类型。

### 单元测试 — `config::tests`（27 个）

内嵌在 `src/config.rs` 的 `#[cfg(test)]` 模块中，测试私有的解析和校验逻辑：

| 类别 | 数量 | 覆盖内容 |
|------|------|----------|
| **ByteSize 解析** | 6 | KB/MB/GB 字符串、整数透传、大小写不敏感、负数和未知单位报错 |
| **ByteSize 显示** | 4 | 人类可读格式化（KB、MB、零值、非对齐值） |
| **扩展名过滤** | 3 | 去重、去点号+转小写、空列表返回 `None` |
| **前缀规范化** | 4 | 自动补前导斜杠、去除尾部斜杠、根路径 `/`、多段路径 |
| **配置校验** | 10 | 拒绝：无 location、重复前缀、CORS 凭据+通配符、零 RPS 限速、过小 header 大小、零 stream buffer、basic auth 空用户名/密码；允许禁用状态下的空凭证 |

### 单元测试 — `server::tests`（46 个）

内嵌在 `src/server.rs` 的 `#[cfg(test)]` 模块中，测试私有的路由、安全和认证函数：

| 类别 | 数量 | 覆盖内容 |
|------|------|----------|
| **路径净化** | 10 | 正常路径、嵌套目录、单文件、`..` 穿越拒绝、dotfile 屏蔽、隐藏目录、空字节、URL 编码的 `%2e%2e`、URL 编码空格 |
| **扩展名匹配** | 3 | `None` 接受所有、大小写不敏感匹配、拒绝不匹配 |
| **前缀匹配** | 6 | 精确匹配、前缀+剩余路径、根路径兜底、最长前缀优先、无误报部分匹配、无匹配返回 `None` |
| **ETag / 条件请求** | 5 | ETag 格式、确定性生成、If-None-Match、If-Modified-Since、优先级规则 |
| **Range 请求** | 12 | From-To、开放区间、后缀、多区间不支持、无前缀、垃圾数据、空后缀；resolve 正常、截断、超 EOF、后缀零、空文件 |
| **If-Range** | 3 | 无 If-Range、ETag 匹配、ETag 不匹配 |
| **Basic Auth** | 7 | 缺少头部、有效凭证、错误密码、非 Basic 方案、畸形 base64、无冒号分隔符、密码含冒号（RFC 7617） |

### 集成测试（33 个）

位于 `tests/integration.rs`。每个测试创建一个临时目录并写入真实文件，直接调用 `handle_request()` — 无需 TCP 套接字。

| 类别 | 数量 | 覆盖内容 |
|------|------|----------|
| **HTTP 方法与状态码** | 5 | GET 200 含响应体、GET 404、HEAD 200 空响应体、POST 405、超大 Content-Length 413 |
| **MIME 类型** | 2 | `.jpg` → `image/jpeg`、`.html` → `text/html` |
| **扩展名过滤** | 2 | 不允许的扩展名 → 404、允许的扩展名 → 200 |
| **搜索模式** | 2 | `sequential` 返回第一个根目录的文件、`latest_modified` 返回更新的文件 |
| **路由** | 1 | 最长前缀路由选择 `/img` 而非 `/` |
| **速率限制** | 1 | 对 burst=1 限制器的第二次请求返回 429 及 `Retry-After` 头 |
| **健康检查** | 4 | GET /health 200、HEAD /health 200、GET /ready 200、POST /health 405 |
| **ETag / 304** | 4 | 响应包含 ETag + Last-Modified、If-None-Match 304、错误 ETag 200、If-Modified-Since 304 |
| **Range 请求** | 5 | From-To 206、开放区间 206、后缀 206、超 EOF 416、HEAD + Range 206 |
| **Basic Auth** | 7 | 缺少凭证 401、有效凭证 200、错误密码 401、错误用户名 401、禁用时允许无认证、/health 免认证、/ready 免认证 |

### 测试辅助模式

集成测试共享一个 `setup_single_root()` 辅助函数：

```rust
fn setup_single_root(
    files: &[(&str, &[u8])],
    extensions: Vec<String>,
) -> (TempDir, Arc<FileSearcher>)
```

它创建临时目录、写入文件、构建 `Config` + `FileSearcher` 并返回二者（必须保持 `TempDir` 存活以防止被清理）。

### 开发依赖

| Crate | 用途 |
|-------|------|
| `tempfile` | 创建由操作系统管理的临时目录，drop 时自动删除 |
