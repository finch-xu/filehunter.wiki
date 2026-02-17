[English](Routing) | [中文](Routing-zh)

> How FileHunter matches URLs to locations and resolves file paths.

## 🗺️ Overview

FileHunter uses a **prefix-based routing system** to map incoming HTTP request paths to configured locations. Each location defines a URL prefix and one or more search root directories. When a request arrives, the router finds the best matching location, strips the prefix, sanitizes the remaining path, and searches the configured roots for a matching file.

The routing pipeline follows these steps:

1. **Longest prefix match** — find the location with the longest matching prefix.
2. **Segment boundary check** — ensure the match occurs at a URL segment boundary.
3. **Path stripping** — remove the matched prefix from the request path.
4. **Path sanitization** — decode, validate, and clean the remaining path.
5. **File search** — join the sanitized path with each root and probe for the file.

## 📏 Longest Prefix Match

FileHunter stores all configured locations in a `Vec<Location>` sorted by prefix length in **descending order** (longest first). When a request arrives, `match_location()` iterates through this sorted list and returns the first location whose prefix matches the request path.

This means more specific prefixes always take priority over less specific ones.

### Example

Given this configuration:

```toml
[[locations]]
prefix = "/api/v1"

[[locations]]
prefix = "/api"

[[locations]]
prefix = "/"
```

The locations are sorted as: `/api/v1` (7 chars) → `/api` (4 chars) → `/` (1 char).

| Request Path | Matched Prefix | Why |
|---|---|---|
| `/api/v1/users.json` | `/api/v1` | Longest match (7 chars) |
| `/api/v2/data.json` | `/api` | `/api/v1` doesn't match, `/api` does (4 chars) |
| `/images/photo.jpg` | `/` | No other prefix matches, catch-all wins |

## 🔗 Segment Boundary Matching

FileHunter enforces **segment boundary matching** to prevent false prefix matches. After finding a prefix that the request path starts with, the router checks that the match occurs at a clean URL segment boundary.

The rules are:

- If the prefix is `"/"`, it matches **everything**.
- If the request path **equals** the prefix exactly, it matches (stripped path becomes `"/"`).
- If the request path starts with the prefix **and** the next character is `'/'`, it matches.

This prevents a prefix like `/imgs` from incorrectly matching `/imgs-extra/photo.jpg`.

### Examples

With prefix `/imgs`:

| Request Path | Matches? | Reason |
|---|---|---|
| `/imgs/photo.jpg` | ✅ Yes | Next char after prefix is `/` |
| `/imgs/sub/pic.png` | ✅ Yes | Next char after prefix is `/` |
| `/imgs` | ✅ Yes | Exact match (stripped path = `/`) |
| `/imgs-extra/photo.jpg` | ❌ No | Next char is `-`, not `/` |
| `/imgsphoto.jpg` | ❌ No | Next char is `p`, not `/` |

## ✂️ Path Stripping

Once a location is matched, the prefix is stripped from the request path. The remaining portion becomes the **search path** that is joined with each root directory.

| Request Path | Matched Prefix | Stripped Path | Search Path |
|---|---|---|---|
| `/imgs/photo.jpg` | `/imgs` | `/photo.jpg` | `photo.jpg` |
| `/imgs/sub/dir/pic.png` | `/imgs` | `/sub/dir/pic.png` | `sub/dir/pic.png` |
| `/api/v1/users.json` | `/api/v1` | `/users.json` | `users.json` |
| `/api/v2/data.json` | `/api` | `/v2/data.json` | `v2/data.json` |
| `/imgs` | `/imgs` | `/` | (empty → 404) |
| `/other/file.txt` | (none) | — | 404 |

Note that when the request path equals the prefix exactly (e.g., `/imgs`), the stripped path is `/` which sanitizes to an empty path, resulting in a 404 response.

## 📁 Subdirectory Support

FileHunter supports subdirectories in request paths. The full relative path (after stripping and sanitization) is joined directly to each search root. This means the **exact directory structure must exist** under the root — FileHunter does not perform recursive directory searches.

### Example

Given this configuration:

```toml
[[locations]]
prefix = "/imgs"

[[locations.paths]]
root = "/data/images"
```

| Request Path | File Searched |
|---|---|
| `/imgs/photo.jpg` | `/data/images/photo.jpg` |
| `/imgs/photos/2024/beach.jpg` | `/data/images/photos/2024/beach.jpg` |
| `/imgs/thumbs/small/icon.png` | `/data/images/thumbs/small/icon.png` |

The subdirectory `photos/2024/` must actually exist under `/data/images/` for the file to be found. FileHunter will not search other directories for `beach.jpg`.

## 🛡️ Path Sanitization

Before any file system access, FileHunter applies strict path sanitization via `sanitize_path()` to prevent directory traversal and access to hidden files.

### Sanitization Steps

1. **Percent-decode** — URL-encoded characters like `%2F` are decoded.
2. **Null byte check** — Any path containing null bytes (`\0`) is immediately rejected.
3. **Component iteration** — Each path component is inspected:
   - **Normal segments**: If the segment starts with `.` (dotfile), the path is rejected.
   - **Root directory** (`/`): Skipped.
   - **Parent directory** (`..`) or any other special component: The path is rejected.
4. **Result** — A clean, relative `PathBuf` suitable for joining with a root directory.

### What Gets Rejected

| Request Path | Reason |
|---|---|
| `/imgs/../etc/passwd` | Contains `..` (parent directory traversal) |
| `/imgs/.hidden/secret.txt` | Contains `.hidden` (dotfile segment) |
| `/imgs/.env` | Contains `.env` (dotfile) |
| `/imgs/path%00inject` | Contains null byte |

### Post-Sanitization Safety

After joining the sanitized path with a root directory, `probe_candidate()` applies an additional check: the **canonicalized** path must still start with the root directory. This prevents symlink-based traversal attacks even if the path components themselves look clean.

## 🏠 Catch-All Location

A location with `prefix = "/"` acts as a **catch-all** — it matches any request path that is not matched by a longer prefix. This is useful for serving a default set of files.

```toml
# Specific prefix — checked first (longer)
[[locations]]
prefix = "/imgs"
[[locations.paths]]
root = "/data/images"

# Catch-all — checked last (shortest prefix)
[[locations]]
prefix = "/"
[[locations.paths]]
root = "/data/default"
```

Without a catch-all location, any request that does not match a configured prefix will receive a **404 Not Found** response.

## 📋 Complete Routing Examples

Given this configuration:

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

| Request Path | Matched Prefix | Search Path | File Probed |
|---|---|---|---|
| `/api/v1/users.json` | `/api/v1` | `users.json` | `/data/api-v1/users.json` |
| `/api/v1/admin/config.json` | `/api/v1` | `admin/config.json` | `/data/api-v1/admin/config.json` |
| `/api/v2/data.json` | `/api` | `v2/data.json` | `/data/api-legacy/v2/data.json` |
| `/api/health` | `/api` | `health` | `/data/api-legacy/health` |
| `/imgs/photo.jpg` | `/imgs` | `photo.jpg` | `/data/images/photo.jpg` |
| `/imgs/2024/summer/beach.jpg` | `/imgs` | `2024/summer/beach.jpg` | `/data/images/2024/summer/beach.jpg` |
| `/imgs-extra/photo.jpg` | `/` | `imgs-extra/photo.jpg` | `/data/default/imgs-extra/photo.jpg` |
| `/favicon.ico` | `/` | `favicon.ico` | `/data/default/favicon.ico` |
| `/imgs` | `/imgs` | (empty) | 404 |
| `/imgs/../etc/passwd` | `/imgs` | (rejected) | 404 |
| `/imgs/.env` | `/imgs` | (rejected) | 404 |
