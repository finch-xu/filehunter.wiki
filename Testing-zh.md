[English](Testing) | [中文](Testing-zh)

## 测试

FileHunter 附带 **56 个测试**，覆盖配置解析、路径安全、HTTP 行为、搜索逻辑和路由匹配。测试套件使用 Rust 内置的 `#[test]` / `#[tokio::test]` 框架，无需外部测试运行器。

### 运行测试

```bash
cargo test                    # 全部 56 个测试
cargo test --lib              # 仅单元测试（43 个）
cargo test --test integration # 仅集成测试（13 个）
cargo test -- <name>          # 按名称子串过滤测试
```

### 测试架构

```
┌───────────────────────────────────────────────┐
│             单元测试 (43)                       │
│        内联 #[cfg(test)] 模块                   │
├───────────────────┬───────────────────────────┤
│  config::tests    │     server::tests         │
│  24 个测试         │     19 个测试              │
├───────────────────┴───────────────────────────┤
│            集成测试 (13)                        │
│         tests/integration.rs                  │
│    tempdir + Request<Empty<Bytes>>            │
└───────────────────────────────────────────────┘
```

项目采用 **lib+bin 双 crate 模式**（`src/lib.rs` 重新导出模块），使 `tests/` 目录下的集成测试可以通过 `use filehunter::config::*` 导入内部类型。

### 单元测试 — `config::tests`（24 个）

内嵌在 `src/config.rs` 的 `#[cfg(test)]` 模块中，测试私有的解析和校验逻辑：

| 类别 | 数量 | 覆盖内容 |
|------|------|----------|
| **ByteSize 解析** | 6 | KB/MB/GB 字符串、整数透传、大小写不敏感、负数和未知单位报错 |
| **ByteSize 显示** | 4 | 人类可读格式化（KB、MB、零值、非对齐值） |
| **扩展名过滤** | 3 | 去重、去点号+转小写、空列表返回 `None` |
| **前缀规范化** | 4 | 自动补前导斜杠、去除尾部斜杠、根路径 `/`、多段路径 |
| **配置校验** | 7 | 拒绝：无 location、重复前缀、CORS 凭据+通配符、零 RPS 限速、过小 header 大小、零 stream buffer |

### 单元测试 — `server::tests`（19 个）

内嵌在 `src/server.rs` 的 `#[cfg(test)]` 模块中，测试私有的路由和安全函数：

| 类别 | 数量 | 覆盖内容 |
|------|------|----------|
| **路径净化** | 9 | 正常路径、嵌套目录、单文件、`..` 穿越拒绝、dotfile 屏蔽、隐藏目录、空字节、URL 编码的 `%2e%2e`、URL 编码空格 |
| **扩展名匹配** | 3 | `None` 接受所有、大小写不敏感匹配、拒绝不匹配 |
| **前缀匹配** | 7 | 精确匹配、前缀+剩余路径、根路径兜底、最长前缀优先、无误报部分匹配、无匹配返回 `None` |

### 集成测试（13 个）

位于 `tests/integration.rs`。每个测试创建一个临时目录并写入真实文件，直接调用 `handle_request()` — 无需 TCP 套接字。

| 类别 | 数量 | 覆盖内容 |
|------|------|----------|
| **HTTP 方法与状态码** | 5 | GET 200 含响应体、GET 404、HEAD 200 空响应体、POST 405、超大 Content-Length 413 |
| **MIME 类型** | 2 | `.jpg` → `image/jpeg`、`.html` → `text/html` |
| **扩展名过滤** | 2 | 不允许的扩展名 → 404、允许的扩展名 → 200 |
| **搜索模式** | 2 | `sequential` 返回第一个根目录的文件、`latest_modified` 返回更新的文件 |
| **路由** | 1 | 最长前缀路由选择 `/img` 而非 `/` |
| **速率限制** | 1 | 对 burst=1 限制器的第二次请求返回 429 及 `Retry-After` 头 |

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
