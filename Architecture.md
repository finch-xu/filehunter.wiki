[English](Architecture) | [中文](Architecture-zh)

## Architecture Overview

FileHunter is a layered architecture where each layer has a single responsibility. The bottom layers handle file I/O and search logic, while the upper layers expose HTTP networking with optional middleware.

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

### Layer Descriptions

| Layer | Source | Responsibility |
|-------|--------|----------------|
| **TCP Listener** | `main.rs` | Binds address, spawns per-connection tokio tasks |
| **HTTP Protocol** | `main.rs` | hyper-util auto-negotiates HTTP/1.1 and HTTP/2 |
| **Rate Limiter** | `server.rs` | Optional per-IP GCRA rate limiting with automatic cleanup |
| **CORS** | `server.rs` | Optional cross-origin resource sharing (origin, method, headers) |
| **Compression** | `server.rs` | Optional response compression (gzip, deflate, Brotli, zstd) |
| **handle_request()** | `server.rs` | Validates HTTP method and request body size |
| **FileSearcher** | `server.rs` | Longest-prefix URL routing across `[[locations]]` |
| **Search Modes** | `server.rs` | `sequential` (first hit), `concurrent` (fastest wins), `latest_modified` (newest mtime) |
| **probe_candidate()** | `server.rs` | Shared core: canonicalize, traversal guard, open, fstat — TOCTOU-safe |
| **ReaderStream** | `server.rs` | 64 KB chunked async file streaming |
| **File System** | OS | Local disk, NFS, or any POSIX-compatible storage with multiple roots |

### Key Design Decisions

- **All three middleware layers are optional** — controlled by `config.toml` flags. When disabled, they add zero overhead.
- **Search modes share `probe_candidate()`** — the three strategies differ only in iteration logic; the safety-critical file validation is centralized.
- **Longest-prefix routing** — `FileSearcher` sorts locations by prefix length descending, so the most specific prefix always wins.
- **~880 lines total** — the entire server fits in three source files (`main.rs`, `config.rs`, `server.rs`).

### Source Files

| File | Lines | Purpose |
|------|-------|---------|
| `src/main.rs` | ~120 | CLI parsing, TCP bind, per-connection task spawning |
| `src/config.rs` | ~200 | TOML config parsing, `ByteSize`, `ServerConfig`, `LocationConfig` |
| `src/server.rs` | ~560 | HTTP handler, routing, search modes, file streaming |
