[English](Security) | [中文](Security-zh)

> Security features and hardening measures built into FileHunter.

## 🛡️ Overview

FileHunter is designed with security as a priority. Multiple layers of defense protect against common attack vectors including path traversal, symlink escape, null byte injection, and resource exhaustion. All protections are enabled by default and require no additional configuration.

## 🚫 Path Traversal Protection

The `probe_candidate()` function canonicalizes every requested path and then verifies it with a `starts_with(root_path)` check. Any attempt to escape the configured root directory is blocked.

**How it works:**

1. The raw URL path is percent-decoded after prefix matching
2. `sanitize_path()` rejects any component containing `..`
3. The full path is canonicalized via `tokio::fs::canonicalize()`
4. The canonical path must start with the configured root directory

**Blocked examples:**

- `GET /imgs/../../../etc/passwd` -- `..` component rejected by `sanitize_path()` with a 404 response
- `GET /imgs/%2e%2e/%2e%2e/etc/passwd` -- decoded to `../..`, then rejected

## 🔗 Symlink Resolution

All paths are resolved through `tokio::fs::canonicalize()`, which follows every symlink in the chain. If the final resolved path falls outside the configured root directory, the request is blocked and a warning is logged.

**Example:**

A symlink at `/data/images/secret` pointing to `/etc/secrets`:

1. Request: `GET /imgs/secret/passwords.txt`
2. Canonical path resolves to `/etc/secrets/passwords.txt`
3. `starts_with("/data/images")` check fails
4. Request blocked, warning logged

## 📁 Dotfile Blocking

The `sanitize_path()` function rejects any path where a component's first byte is `.` (dot). This prevents access to hidden files and directories commonly used for configuration and secrets.

**Blocked files include:**

- `.env` -- environment variables, often containing secrets
- `.git/` -- repository metadata
- `.htaccess` -- Apache configuration
- `.ssh/` -- SSH keys
- `.DS_Store` -- macOS metadata

The check is applied to every segment in the path, so deeply nested dotfiles like `/imgs/subdir/.config/file` are also blocked.

## 🚷 Null Byte Rejection

Null bytes (`\0`) in request paths are rejected by `sanitize_path()`. This prevents null byte truncation attacks where the operating system interprets the null byte as a string terminator, potentially allowing access to unintended files.

The check runs after percent-decoding, so encoded null bytes (`%00`) are also caught.

## 🔒 Content-Type Protection

The `X-Content-Type-Options: nosniff` header is set on **all** responses, including both successful file responses and error responses. This prevents browsers from MIME-type sniffing, which could lead to security vulnerabilities when serving user-uploaded content.

## 📏 Request Size Limits

Three configurable limits protect against oversized requests:

| Setting | Default | Description |
|---|---|---|
| `max_body_size` | 1 MB | Maximum `Content-Length` value. Returns **413 Payload Too Large** if exceeded. |
| `max_header_size` | 8 KB | Maximum size of the request line plus all headers combined. |
| `max_headers` | 64 | Maximum number of individual HTTP headers. |

Configure in `[server]`:

```toml
[server]
max_body_size = "1MB"
max_header_size = "8KB"
max_headers = 64
```

## ⏱️ Connection Timeout

The `connection_timeout` setting limits the maximum lifetime of a single connection. This protects against slow-loris and similar resource exhaustion attacks.

| Setting | Default | Description |
|---|---|---|
| `connection_timeout` | 300s | Maximum connection lifetime. Set to `0` for unlimited (not recommended in production). |

The timeout is enforced using `tokio::time::timeout` and applies to the entire connection lifecycle.

```toml
[server]
connection_timeout = 300
```

## 📦 File Size Limit

The `max_file_size` setting limits the maximum size of files that can be served. Files exceeding this limit are silently skipped during search.

| Setting | Default | Description |
|---|---|---|
| `max_file_size` | 10 MB | Maximum file size. Checked via `fstat` after open (TOCTOU-safe). Set to `0` to disable. |

The size check uses `fstat` on the already-opened file descriptor, preventing time-of-check-to-time-of-use (TOCTOU) race conditions.

A per-location override is available:

```toml
[server]
max_file_size = "10MB"

[[locations]]
prefix = "/videos"
mode = "sequential"
max_file_size = "500MB"
```

## 🔗 Segment Boundary Matching

Prefix matching enforces segment boundaries to prevent prefix confusion attacks. A prefix of `/imgs` will match `/imgs/photo.jpg` but will **not** match `/imgs-extra/photo.jpg`.

This is achieved by verifying that the character immediately following the prefix match is a `/` path separator.

## 📋 Method Restriction

Only `GET` and `HEAD` HTTP methods are allowed. All other methods receive a **405 Method Not Allowed** response. This minimizes the attack surface by preventing write operations.

## ✅ Config Validation

The configuration file is validated at startup with the following checks:

- **Duplicate prefixes** -- rejected to prevent ambiguous routing
- **Null bytes in prefix** -- rejected to prevent injection
- **`..` in prefix** -- rejected to prevent traversal
- **Empty paths** -- rejected to ensure valid search roots
- **Invalid `ByteSize` values** -- rejected with a descriptive parse error

If any validation check fails, FileHunter exits immediately with an error message describing the problem.
