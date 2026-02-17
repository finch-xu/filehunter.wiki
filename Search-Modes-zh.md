[English](Search-Modes) | [中文](Search-Modes-zh)

> 深入了解 FileHunter 的三种搜索模式：sequential、concurrent 和 latest_modified。

## 🔍 概述

FileHunter 支持三种不同的搜索模式，每种模式针对不同的存储拓扑和访问模式而设计。当一个 location 配置了多个搜索根目录时，搜索模式决定了**如何**探测这些根目录以及最终**返回哪个**文件。

选择合适的模式取决于你的基础设施：本地磁盘与 NFS 挂载的行为截然不同，镜像存储与优先级目录的需求也各不相同。

## 📊 对比表

| 特性 | `sequential` | `concurrent` | `latest_modified` |
|---|---|---|---|
| 是否默认 | ✅ 是 | 否 | 否 |
| 返回哪个文件 | 按配置顺序首个匹配 | I/O 最快响应者 | 修改时间最新者 |
| 每次请求 I/O（最优） | 1 个根目录 | 1 个根目录（并行） | N 个根目录（全部检查） |
| 每次请求 I/O（最差） | N 个根目录 | N 个根目录（并行） | N 个根目录（全部检查） |
| 提前退出 | 是，首次命中即退出 | 是，首次命中即退出 | 否，必须检查全部 |
| 本地磁盘性能 | 最优 | 较慢（spawn 开销） | 略慢 |
| NFS / 网络存储性能 | 延迟累积 | 最优（并行 I/O） | 延迟累积 |
| 结果确定性 | 确定性（按配置顺序） | 不确定性 | 确定性（按修改时间） |
| 最适合场景 | 通用场景、优先级控制 | 高延迟网络挂载 | 镜像 / 分阶段存储 |

## 1️⃣ Sequential 模式（顺序搜索）

Sequential 模式是**默认**搜索策略。它按照配置文件中的出现顺序逐一检查每个根目录。第一个包含匹配文件的根目录获胜，搜索立即停止。

### 工作原理

1. 按配置顺序遍历 `paths` 条目。
2. 对每个根目录，将清理后的请求路径拼接并调用 `probe_candidate()`。
3. 如果探测成功（文件存在、通过大小检查、无路径穿越），立即返回该文件。
4. 如果探测失败，继续检查下一个根目录。
5. 如果所有根目录均未匹配，返回 404。

### 适用场景

- **通用文件服务**，根目录位于本地磁盘。
- **基于优先级的存储**，希望某些目录优先检查（例如热缓存目录优先于冷归档目录）。
- 需要**确定性、可预测**的结果时——配置顺序决定优先级。

### 配置示例

```toml
[[locations]]
prefix = "/assets"
mode = "sequential"       # 这是默认值，可以省略

[[locations.paths]]
root = "/fast-ssd/assets"        # 首先检查（高优先级）
extensions = ["jpg", "png"]

[[locations.paths]]
root = "/bulk-hdd/assets"        # 其次检查（回退）
extensions = ["jpg", "png"]
```

## 2️⃣ Concurrent 模式（并发搜索）

Concurrent 模式使用异步任务**同时**探测所有可用的根目录。第一个返回有效文件的根目录获胜，其余任务被中止。

### 工作原理

1. 为每个根目录生成一个 `tokio::spawn` 任务，调用 `probe_candidate()`。
2. 使用 `futures_util::future::select_all` 竞争所有已生成的句柄。
3. 第一个返回 `Ok` 的任务获胜——其余句柄被中止。
4. 如果所有任务都失败，返回 404。

### 适用场景

- **网络附加存储**（NFS、CIFS、S3-fuse），每次探测都有显著延迟。
- 根目录分布在**不同物理主机**上，响应时间不一致的环境。
- 希望通过并行竞争所有源来**最小化最坏情况延迟**。

### 关于不确定性

由于任务竞争，获胜者取决于 I/O 时序。如果同一文件存在于多个根目录中，**不同的请求可能从不同的根目录返回文件**。当所有副本内容一致时这是可接受的，但如果根目录之间可能包含不同版本的文件，请注意这一点。

### 配置示例

```toml
[[locations]]
prefix = "/media"
mode = "concurrent"

[[locations.paths]]
root = "/mnt/nfs-server-a/media"

[[locations.paths]]
root = "/mnt/nfs-server-b/media"

[[locations.paths]]
root = "/mnt/nfs-server-c/media"
```

## 3️⃣ Latest Modified 模式（最新修改优先）

Latest modified 模式顺序检查**所有**根目录，并返回文件系统修改时间（`mtime`）最新的文件。每个根目录都会被检查——没有提前退出。

### 工作原理

1. 按配置顺序遍历所有 `paths` 条目。
2. 对每个根目录调用 `probe_candidate()` 并记录文件的 `SystemTime` 修改时间。
3. 检查完所有根目录后，返回 `mtime` 最新的文件。
4. 如果所有根目录都没有匹配的文件，返回 404。

### 适用场景

- **镜像存储**，同一文件可能存在于多个根目录中且处于不同的同步阶段——你始终需要最新的副本。
- **分阶段部署**工作流，更新后的资源先推送到某个根目录，其他副本随后同步。
- **内容版本管理**场景，最近修改的文件即为正确版本。

### 配置示例

```toml
[[locations]]
prefix = "/docs"
mode = "latest_modified"

[[locations.paths]]
root = "/data/docs-primary"

[[locations.paths]]
root = "/data/docs-replica"

[[locations.paths]]
root = "/data/docs-archive"
```

## 🧭 选择指南

使用以下决策树来选择合适的模式：

```
该 location 是否配置了多个根目录？
│
├─ 否 ──→ 使用 `sequential`（默认值）。
│          单根目录时所有模式行为一致。
│
└─ 是
   │
   ├─ 根目录是否位于网络/NFS 存储，延迟较高？
   │  └─ 是 ──→ 使用 `concurrent` 以最小化最坏情况延迟。
   │
   ├─ 是否需要跨根目录获取最新版本的文件？
   │  └─ 是 ──→ 使用 `latest_modified` 以始终获取最新副本。
   │
   ├─ 是否需要确定性、可复现的结果？
   │  └─ 是 ──→ 使用 `sequential`（按配置顺序）或
   │             `latest_modified`（按修改时间排序）。
   │             避免使用 `concurrent`（不确定性）。
   │
   └─ 低延迟是否为最高优先级？
      └─ 是 ──→ 使用 `concurrent` 以并行竞争所有根目录。
```

**总结：**

- **默认 / 简单场景** → `sequential`
- **高延迟网络挂载** → `concurrent`
- **镜像 / 分阶段存储** → `latest_modified`
