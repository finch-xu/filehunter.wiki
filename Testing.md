[English](Testing) | [中文](Testing-zh)

## Testing

FileHunter ships with **56 tests** covering configuration parsing, path security, HTTP behavior, search logic, and routing. The test suite uses Rust's built-in `#[test]` / `#[tokio::test]` framework with zero external test runners.

### Running Tests

```bash
cargo test                    # all 56 tests
cargo test --lib              # unit tests only (43)
cargo test --test integration # integration tests only (13)
cargo test -- <name>          # filter by test name substring
```

### Test Architecture

```
┌───────────────────────────────────────────────┐
│              Unit Tests (43)                   │
│         inline #[cfg(test)] modules           │
├───────────────────┬───────────────────────────┤
│  config::tests    │     server::tests         │
│  24 tests         │     19 tests              │
├───────────────────┴───────────────────────────┤
│           Integration Tests (13)              │
│         tests/integration.rs                  │
│    tempdir + Request<Empty<Bytes>>            │
└───────────────────────────────────────────────┘
```

The project uses a **lib+bin crate pattern** (`src/lib.rs` re-exports modules) so that integration tests in `tests/` can import internal types via `use filehunter::config::*`.

### Unit Tests — `config::tests` (24)

Embedded in `src/config.rs` inside a `#[cfg(test)]` module. These test private parsing and validation logic:

| Category | Tests | What's covered |
|----------|-------|----------------|
| **ByteSize parsing** | 6 | KB/MB/GB strings, integer passthrough, case insensitivity, error on negative/unknown unit |
| **ByteSize display** | 4 | Human-readable formatting (KB, MB, zero, non-aligned) |
| **Extension filtering** | 3 | Deduplication, dot-stripping + lowercasing, empty → `None` |
| **Prefix normalization** | 4 | Leading slash insertion, trailing slash removal, root `/`, multi-segment |
| **Config validation** | 7 | Rejects: no locations, duplicate prefix, CORS credential+wildcard, zero RPS rate limit, small header size, zero stream buffer |

### Unit Tests — `server::tests` (19)

Embedded in `src/server.rs` inside a `#[cfg(test)]` module. These test private routing and security functions:

| Category | Tests | What's covered |
|----------|-------|----------------|
| **Path sanitization** | 9 | Normal paths, nested directories, single file, `..` traversal rejection, dotfile blocking, hidden directories, null bytes, URL-encoded `%2e%2e`, URL-encoded spaces |
| **Extension matching** | 3 | `None` accepts all, case-insensitive match, reject non-matching |
| **Prefix matching** | 7 | Exact match, prefix with remainder, root catch-all, longest prefix wins, no false partial match, no match returns `None` |

### Integration Tests (13)

Located in `tests/integration.rs`. Each test creates a temporary directory with real files and invokes `handle_request()` directly — no TCP socket needed.

| Category | Tests | What's covered |
|----------|-------|----------------|
| **HTTP methods & status** | 5 | GET 200 with body, GET 404, HEAD 200 with empty body, POST 405, oversized Content-Length 413 |
| **MIME types** | 2 | `.jpg` → `image/jpeg`, `.html` → `text/html` |
| **Extension filtering** | 2 | Disallowed extension → 404, allowed extension → 200 |
| **Search modes** | 2 | `sequential` returns first root's file, `latest_modified` returns newer file |
| **Routing** | 1 | Longest-prefix routing picks `/img` over `/` |
| **Rate limiting** | 1 | Second request to burst=1 limiter returns 429 with `Retry-After` header |

### Test Helper Pattern

Integration tests share a `setup_single_root()` helper:

```rust
fn setup_single_root(
    files: &[(&str, &[u8])],
    extensions: Vec<String>,
) -> (TempDir, Arc<FileSearcher>)
```

This creates a temporary directory, writes files into it, constructs a `Config` + `FileSearcher`, and returns both (the `TempDir` must be kept alive to prevent cleanup).

### Dev Dependencies

| Crate | Purpose |
|-------|---------|
| `tempfile` | Creates OS-managed temporary directories that auto-delete on drop |
