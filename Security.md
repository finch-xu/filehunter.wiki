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

## 🔐 Basic Authentication

FileHunter includes an optional global HTTP Basic Authentication mechanism. When enabled, all requests (except health check endpoints) must include valid credentials.

**How it works:**

1. The server reads the `Authorization: Basic <base64>` header from incoming requests
2. The Base64-encoded value is decoded and split into `username:password` at the first colon (per RFC 7617, passwords may contain colons)
3. Credentials are verified using **constant-time comparison** (XOR-fold) to prevent timing attacks
4. If authentication fails, a **401 Unauthorized** response is returned with a `WWW-Authenticate: Basic realm="<realm>"` header

**Configuration:**

```toml
[server.basic_auth]
enabled = true
username = "admin"
password = "s3cr3t"
realm = "filehunter"             # optional, defaults to "filehunter"
```

**Key points:**

- Basic Auth is **disabled by default** and must be explicitly enabled with `enabled = true`.
- Health check endpoints (`/health`, `/ready`) are **exempt** from authentication, ensuring Kubernetes probes and load balancer health checks work without credentials.
- The authentication check runs **after** health endpoints but **before** rate limiting, so unauthenticated requests do not consume rate limit quota.
- Password comparison uses constant-time XOR-fold to prevent timing side-channel attacks — the comparison always processes all bytes regardless of where a mismatch occurs.
- Both `username` and `password` must be non-empty when Basic Auth is enabled (validated at startup).

## 🚦 Per-IP Rate Limiting

FileHunter includes an optional GCRA-based per-IP rate limiter powered by the `governor` crate. When enabled, each client IP address is independently tracked and throttled.

**How it works:**

1. Each incoming request is keyed by the client's IP address
2. The rate limiter uses the Generic Cell Rate Algorithm (GCRA) to decide whether to allow or reject the request
3. If the request exceeds the configured rate, a **429 Too Many Requests** response is returned with a `Retry-After` header indicating how many seconds the client should wait
4. A background cleanup task periodically removes expired entries from the rate limiter's internal state to prevent memory growth

**Configuration:**

```toml
[server.rate_limit]
enabled = true
requests_per_second = 10         # sustained request rate per IP
burst_size = 30                  # allow short bursts above the base rate
cleanup_interval = 600           # seconds between cleanup sweeps
```

**Key points:**

- Rate limiting is **disabled by default** and must be explicitly enabled with `enabled = true`.
- The `burst_size` determines how many requests can be sent in a short burst before throttling kicks in. It should be >= `requests_per_second`.
- The `Retry-After` header value is always at least 1 second.
- Rate limiting is checked **before** any other request processing (method checks, content-length, file search), minimizing resource consumption for throttled requests.

## ✅ Config Validation

The configuration file is validated at startup with the following checks:

- **Duplicate prefixes** -- rejected to prevent ambiguous routing
- **Null bytes in prefix** -- rejected to prevent injection
- **`..` in prefix** -- rejected to prevent traversal
- **Empty paths** -- rejected to ensure valid search roots
- **Invalid `ByteSize` values** -- rejected with a descriptive parse error

If any validation check fails, FileHunter exits immediately with an error message describing the problem.
