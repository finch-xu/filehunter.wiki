[English](Home) | [中文](Home-zh)

> 基于 Rust 构建的高性能多路径文件搜索 HTTP 服务器。

## 🚀 什么是 FileHunter?

**FileHunter** 是一个轻量级 HTTP 服务器，它根据 URL 前缀将请求路由到可配置的搜索目录组，通过分块流式传输提供首个匹配的文件，未找到时返回 404。它专为文件分布在多个存储路径、需要通过单一 HTTP 端点高效提供服务的场景而设计。

### 核心特性

- **多前缀 URL 路由** — 最长前缀匹配将请求分发到不同的目录组
- **按路径过滤扩展名** — 为每个搜索路径限定特定文件类型（如 `jpg`、`png`）
- **三种搜索模式** — `sequential`、`concurrent` 和 `latest_modified`，适配不同访问模式
- **异步流式传输** — 基于 tokio + hyper 1.x，使用 `ReaderStream` 分块传输
- **HTTP/1.1 与 HTTP/2 自动协商** — 通过 hyper-util 无缝支持双协议
- **安全加固** — 路径穿越防护、dotfile 屏蔽、空字节拒绝、符号链接逃逸防护
- **CORS 支持** — 可配置的跨域资源共享，支持细粒度的来源、方法和请求头控制
- **按 IP 速率限制** — 基于 GCRA 的速率限制器，支持突发配额和自动清理
- **Basic 认证** — 可选的全局 HTTP 基本认证，常量时间密码比较；健康检查端点免认证
- **响应压缩** — 可选的 gzip、deflate、Brotli、zstd 压缩，支持算法选择和最小压缩阈值配置
- **人性化 TOML 配置** — 支持 `"10MB"` 等可读格式，直观的 `[[locations]]` 数组语法
- **极小体积** — 开启 LTO + strip 后仅约 3 MB

## ⚡ 快速开始

### 从源码构建

```bash
cargo build --release
./target/release/filehunter --config config.toml
```

### Docker

```bash
docker compose up -d
```

### 最小配置

```toml
[server]
bind = "0.0.0.0:8080"

[[locations]]
prefix = "/"

[[locations.paths]]
root = "/data/files"
```

## 📚 文档导航

| 页面 | 说明 |
|------|------|
| [[架构概览|Architecture-zh]] | 层叠式架构图与设计决策 |
| [[配置参考|Configuration-Reference-zh]] | 完整的配置字段参考，包含类型和默认值 |
| [[配置示例|Configuration-Examples-zh]] | 11 个真实场景的 TOML 配置示例 |
| [[搜索模式|Search-Modes-zh]] | 深入了解 `sequential`、`concurrent`、`latest_modified` |
| [[路由机制|Routing-zh]] | URL 前缀匹配、路径剥离、段边界匹配 |
| [[部署指南|Deployment-zh]] | Docker、Docker Compose、Nginx、systemd |
| [[安全特性|Security-zh]] | 路径穿越防护、dotfile 屏蔽、大小限制 |
| [[测试|Testing-zh]] | 测试套件概览：73 个单元测试 + 33 个集成测试 |
