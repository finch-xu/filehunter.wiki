[English](Architecture) | [中文](Architecture-zh)

## 架构概览

FileHunter 采用层叠式架构，每一层只负责一件事。底层处理文件 I/O 和搜索逻辑，上层暴露 HTTP 网络能力并提供可选的中间件。

```
┌─────────────────────────────────────────────┐
│              TCP Listener                    │
│        tokio async · per-conn spawn          │
├─────────────────────────────────────────────┤
│             HTTP Protocol                    │
│      hyper-util · HTTP/1.1 & HTTP/2 auto     │
├─────────────────────────────────────────────┤
│  ⚡ Rate Limiter  (opt.)  per-IP GCRA        │
├─────────────────────────────────────────────┤
│  🌐 CORS         (opt.)  origin/method      │
├─────────────────────────────────────────────┤
│  📦 Compression  (opt.)  gzip/br/zstd       │
├─────────────────────────────────────────────┤
│           handle_request()                   │
│      method · body size validation           │
├─────────────────────────────────────────────┤
│            FileSearcher                      │
│       longest-prefix URL routing             │
├──────────┬──────────────┬───────────────────┤
│sequential│  concurrent  │  latest_modified   │
│ 1st hit  │ fastest wins │  newest mtime      │
├──────────┴──────────────┴───────────────────┤
│          probe_candidate()                   │
│   canonicalize · traversal · open · fstat    │
├─────────────────────────────────────────────┤
│            ReaderStream                      │
│        64KB chunked file streaming           │
├─────────────────────────────────────────────┤
│          File System / Storage               │
│     local disk · NFS · multiple roots        │
└─────────────────────────────────────────────┘
```

### 各层说明

| 层 | 源文件 | 职责 |
|----|--------|------|
| **TCP Listener** | `main.rs` | 绑定地址，为每个连接 spawn tokio 异步任务 |
| **HTTP Protocol** | `main.rs` | hyper-util 自动协商 HTTP/1.1 和 HTTP/2 |
| **Rate Limiter** | `server.rs` | 可选的按 IP GCRA 速率限制，自动清理过期条目 |
| **CORS** | `server.rs` | 可选的跨域资源共享（来源、方法、请求头） |
| **Compression** | `server.rs` | 可选的响应压缩（gzip、deflate、Brotli、zstd） |
| **handle_request()** | `server.rs` | 校验 HTTP 方法和请求体大小 |
| **FileSearcher** | `server.rs` | 基于最长前缀的 URL 路由，匹配 `[[locations]]` |
| **搜索模式** | `server.rs` | `sequential`（首个命中）、`concurrent`（最快者胜）、`latest_modified`（最新 mtime） |
| **probe_candidate()** | `server.rs` | 共享核心：规范化路径、穿越防护、打开文件、fstat — 防 TOCTOU |
| **ReaderStream** | `server.rs` | 64 KB 分块异步文件流 |
| **文件系统** | OS | 本地磁盘、NFS 或任何 POSIX 兼容存储，支持多根目录 |

### 关键设计决策

- **三个中间件层全部可选** — 通过 `config.toml` 开关控制。未启用时零开销。
- **搜索模式共享 `probe_candidate()`** — 三种策略仅在迭代逻辑上有差异；安全关键的文件校验逻辑集中在一处。
- **最长前缀路由** — `FileSearcher` 按前缀长度降序排列 location，最具体的前缀总是优先匹配。
- **总计约 880 行** — 整个服务器仅由三个源文件组成（`main.rs`、`config.rs`、`server.rs`）。

### 源文件结构

| 文件 | 行数 | 用途 |
|------|------|------|
| `src/main.rs` | ~120 | CLI 解析、TCP 绑定、连接任务分发 |
| `src/config.rs` | ~200 | TOML 配置解析、`ByteSize`、`ServerConfig`、`LocationConfig` |
| `src/server.rs` | ~560 | HTTP 处理器、路由、搜索模式、文件流 |
