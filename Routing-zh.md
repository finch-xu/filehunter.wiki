[English](Routing) | [中文](Routing-zh)

> FileHunter 如何匹配 URL 到 location 并解析文件路径。

## 🗺️ 概述

FileHunter 使用**基于前缀的路由系统**将传入的 HTTP 请求路径映射到配置的 location。每个 location 定义一个 URL 前缀和一个或多个搜索根目录。当请求到达时，路由器找到最佳匹配的 location，去除前缀，清理剩余路径，然后在配置的根目录中搜索匹配的文件。

路由管道遵循以下步骤：

1. **最长前缀匹配** — 找到具有最长匹配前缀的 location。
2. **段边界检查** — 确保匹配发生在 URL 段边界处。
3. **路径剥离** — 从请求路径中移除匹配的前缀。
4. **路径清理** — 解码、验证并清理剩余路径。
5. **文件搜索** — 将清理后的路径与每个根目录拼接并探测文件。

## 📏 最长前缀匹配

FileHunter 将所有配置的 location 存储在一个 `Vec<Location>` 中，按前缀长度**降序排列**（最长的在前）。当请求到达时，`match_location()` 遍历这个排序后的列表，返回第一个前缀匹配请求路径的 location。

这意味着更具体的前缀始终优先于更通用的前缀。

### 示例

给定以下配置：

```toml
[[locations]]
prefix = "/api/v1"

[[locations]]
prefix = "/api"

[[locations]]
prefix = "/"
```

location 排序为：`/api/v1`（7 字符）→ `/api`（4 字符）→ `/`（1 字符）。

| 请求路径 | 匹配的前缀 | 原因 |
|---|---|---|
| `/api/v1/users.json` | `/api/v1` | 最长匹配（7 字符） |
| `/api/v2/data.json` | `/api` | `/api/v1` 不匹配，`/api` 匹配（4 字符） |
| `/images/photo.jpg` | `/` | 没有其他前缀匹配，兜底规则生效 |

## 🔗 段边界匹配

FileHunter 强制执行**段边界匹配**，以防止错误的前缀匹配。在找到请求路径以某个前缀开头后，路由器会检查匹配是否发生在干净的 URL 段边界处。

规则如下：

- 如果前缀为 `"/"`，则匹配**所有路径**。
- 如果请求路径与前缀**完全相等**，则匹配（剥离后的路径变为 `"/"`）。
- 如果请求路径以前缀开头**且**下一个字符是 `'/'`，则匹配。

这防止了像 `/imgs` 这样的前缀错误匹配 `/imgs-extra/photo.jpg`。

### 示例

以前缀 `/imgs` 为例：

| 请求路径 | 是否匹配 | 原因 |
|---|---|---|
| `/imgs/photo.jpg` | ✅ 是 | 前缀后的下一个字符是 `/` |
| `/imgs/sub/pic.png` | ✅ 是 | 前缀后的下一个字符是 `/` |
| `/imgs` | ✅ 是 | 精确匹配（剥离后路径 = `/`） |
| `/imgs-extra/photo.jpg` | ❌ 否 | 下一个字符是 `-`，不是 `/` |
| `/imgsphoto.jpg` | ❌ 否 | 下一个字符是 `p`，不是 `/` |

## ✂️ 路径剥离

一旦匹配到 location，前缀会从请求路径中被去除。剩余部分成为**搜索路径**，与每个根目录拼接使用。

| 请求路径 | 匹配的前缀 | 剥离后的路径 | 搜索路径 |
|---|---|---|---|
| `/imgs/photo.jpg` | `/imgs` | `/photo.jpg` | `photo.jpg` |
| `/imgs/sub/dir/pic.png` | `/imgs` | `/sub/dir/pic.png` | `sub/dir/pic.png` |
| `/api/v1/users.json` | `/api/v1` | `/users.json` | `users.json` |
| `/api/v2/data.json` | `/api` | `/v2/data.json` | `v2/data.json` |
| `/imgs` | `/imgs` | `/` | （空 → 404） |
| `/other/file.txt` | （无匹配） | — | 404 |

注意：当请求路径与前缀完全相等时（例如 `/imgs`），剥离后的路径为 `/`，清理后变为空路径，返回 404 响应。

## 📁 子目录支持

FileHunter 支持请求路径中的子目录。完整的相对路径（经过剥离和清理后）直接与每个搜索根目录拼接。这意味着**确切的目录结构必须存在**于根目录下 — FileHunter 不会执行递归目录搜索。

### 示例

给定以下配置：

```toml
[[locations]]
prefix = "/imgs"

[[locations.paths]]
root = "/data/images"
```

| 请求路径 | 搜索的文件 |
|---|---|
| `/imgs/photo.jpg` | `/data/images/photo.jpg` |
| `/imgs/photos/2024/beach.jpg` | `/data/images/photos/2024/beach.jpg` |
| `/imgs/thumbs/small/icon.png` | `/data/images/thumbs/small/icon.png` |

子目录 `photos/2024/` 必须实际存在于 `/data/images/` 下，文件才能被找到。FileHunter 不会在其他目录中搜索 `beach.jpg`。

## 🛡️ 路径清理

在任何文件系统访问之前，FileHunter 通过 `sanitize_path()` 应用严格的路径清理，以防止目录穿越和隐藏文件访问。

### 清理步骤

1. **百分号解码** — URL 编码字符（如 `%2F`）被解码。
2. **空字节检查** — 任何包含空字节（`\0`）的路径立即被拒绝。
3. **组件遍历** — 检查每个路径组件：
   - **普通段**：如果段名以 `.` 开头（隐藏文件），路径被拒绝。
   - **根目录**（`/`）：跳过。
   - **父目录**（`..`）或任何其他特殊组件：路径被拒绝。
4. **结果** — 一个干净的相对 `PathBuf`，适合与根目录拼接。

### 被拒绝的路径

| 请求路径 | 原因 |
|---|---|
| `/imgs/../etc/passwd` | 包含 `..`（父目录穿越） |
| `/imgs/.hidden/secret.txt` | 包含 `.hidden`（隐藏文件段） |
| `/imgs/.env` | 包含 `.env`（隐藏文件） |
| `/imgs/path%00inject` | 包含空字节 |

### 清理后的安全检查

将清理后的路径与根目录拼接后，`probe_candidate()` 会执行额外检查：**规范化后**的路径必须仍然以根目录开头。这可以防止基于符号链接的穿越攻击，即使路径组件本身看起来是干净的。

## 🏠 兜底 Location

`prefix = "/"` 的 location 作为**兜底规则** — 它匹配任何未被更长前缀匹配的请求路径。这对于提供默认文件集非常有用。

```toml
# 具体前缀 — 首先检查（更长）
[[locations]]
prefix = "/imgs"
[[locations.paths]]
root = "/data/images"

# 兜底规则 — 最后检查（最短前缀）
[[locations]]
prefix = "/"
[[locations.paths]]
root = "/data/default"
```

如果没有兜底 location，任何不匹配已配置前缀的请求将收到 **404 Not Found** 响应。

## 📋 完整路由示例

给定以下配置：

```toml
[[locations]]
prefix = "/api/v1"
[[locations.paths]]
root = "/data/api-v1"

[[locations]]
prefix = "/api"
[[locations.paths]]
root = "/data/api-legacy"

[[locations]]
prefix = "/imgs"
[[locations.paths]]
root = "/data/images"

[[locations]]
prefix = "/"
[[locations.paths]]
root = "/data/default"
```

| 请求路径 | 匹配的前缀 | 搜索路径 | 探测的文件 |
|---|---|---|---|
| `/api/v1/users.json` | `/api/v1` | `users.json` | `/data/api-v1/users.json` |
| `/api/v1/admin/config.json` | `/api/v1` | `admin/config.json` | `/data/api-v1/admin/config.json` |
| `/api/v2/data.json` | `/api` | `v2/data.json` | `/data/api-legacy/v2/data.json` |
| `/api/health` | `/api` | `health` | `/data/api-legacy/health` |
| `/imgs/photo.jpg` | `/imgs` | `photo.jpg` | `/data/images/photo.jpg` |
| `/imgs/2024/summer/beach.jpg` | `/imgs` | `2024/summer/beach.jpg` | `/data/images/2024/summer/beach.jpg` |
| `/imgs-extra/photo.jpg` | `/` | `imgs-extra/photo.jpg` | `/data/default/imgs-extra/photo.jpg` |
| `/favicon.ico` | `/` | `favicon.ico` | `/data/default/favicon.ico` |
| `/imgs` | `/imgs` | （空） | 404 |
| `/imgs/../etc/passwd` | `/imgs` | （被拒绝） | 404 |
| `/imgs/.env` | `/imgs` | （被拒绝） | 404 |
