[English](Search-Modes) | [中文](Search-Modes-zh)

> Understanding FileHunter's three search modes: sequential, concurrent, and latest_modified.

## 🔍 Overview

FileHunter supports three distinct search modes, each designed for different storage topologies and access patterns. When a location has multiple search roots, the mode determines **how** those roots are probed and **which** file is ultimately returned.

Choosing the right mode depends on your infrastructure: local disks behave differently from NFS mounts, and mirrored storage has different needs than priority-ordered directories.

## 📊 Comparison Table

| Feature | `sequential` | `concurrent` | `latest_modified` |
|---|---|---|---|
| Default | ✅ Yes | No | No |
| Which file returned | First match by config order | Fastest I/O response | Most recently modified |
| I/O per request (best) | 1 root | 1 root (parallel) | N roots (all checked) |
| I/O per request (worst) | N roots | N roots (parallel) | N roots (all checked) |
| Early exit | Yes, on first hit | Yes, on first hit | No, must check all |
| Local disk performance | Optimal | Slower (spawn overhead) | Slightly slower |
| NFS / network performance | Latency stacks up | Optimal (parallel I/O) | Latency stacks up |
| Result determinism | Deterministic (config order) | Non-deterministic | Deterministic (by mtime) |
| Best for | General use, priority control | High-latency network mounts | Mirrored / staged storage |

## 1️⃣ Sequential Mode

Sequential mode is the **default** search strategy. It checks each root directory one by one, in the order they appear in the configuration file. The first root that contains a matching file wins, and the search stops immediately.

### How It Works

1. Iterate through `paths` entries in config order.
2. For each root, join the sanitized request path and call `probe_candidate()`.
3. If the probe succeeds (file exists, passes size check, no traversal), return the file immediately.
4. If the probe fails, move to the next root.
5. If no root matches, return 404.

### When to Use

- **General-purpose file serving** where roots are on local disk.
- **Priority-based storage** where you want certain directories checked first (e.g., a hot cache directory before a cold archive).
- When you need **deterministic, predictable** results — the config order defines the priority.

### Example Config

```toml
[[locations]]
prefix = "/assets"
mode = "sequential"       # this is the default, can be omitted

[[locations.paths]]
root = "/fast-ssd/assets"        # checked first (priority)
extensions = ["jpg", "png"]

[[locations.paths]]
root = "/bulk-hdd/assets"        # checked second (fallback)
extensions = ["jpg", "png"]
```

## 2️⃣ Concurrent Mode

Concurrent mode probes **all** eligible roots at the same time using asynchronous tasks. The first root to respond with a valid file wins; all remaining tasks are aborted.

### How It Works

1. For each root, spawn a `tokio::spawn` task that calls `probe_candidate()`.
2. Use `futures_util::future::select_all` to race all spawned handles.
3. The first task to return `Ok` wins — remaining handles are aborted.
4. If all tasks fail, return 404.

### When to Use

- **Network-attached storage** (NFS, CIFS, S3-fuse) where each probe has significant latency.
- Environments where roots are on **different physical hosts** and response times vary.
- When you want to **minimize worst-case latency** by racing all sources in parallel.

### Non-Determinism

Because tasks race, the winner depends on I/O timing. If the same file exists on multiple roots, **different requests may return the file from different roots**. This is acceptable when all copies are identical, but be aware of it if roots may contain different versions.

### Example Config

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

## 3️⃣ Latest Modified Mode

Latest modified mode checks **all** roots sequentially and returns the file with the most recent filesystem modification time (`mtime`). Every root is always checked — there is no early exit.

### How It Works

1. Iterate through all `paths` entries in config order.
2. For each root, call `probe_candidate()` and record the file's `SystemTime` modification time.
3. After checking all roots, return the file with the newest `mtime`.
4. If no root has a matching file, return 404.

### When to Use

- **Mirrored storage** where the same file may exist on multiple roots at different sync stages — you always want the freshest copy.
- **Staged deployment** workflows where updated assets are pushed to one root before others sync.
- **Content versioning** scenarios where the most recently modified file is the correct one.

### Example Config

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

## 🧭 Decision Guide

Use this decision tree to choose the right mode:

```
Do you have multiple roots for this location?
│
├─ No ──→ Use `sequential` (the default). With a single root,
│          all modes behave identically.
│
└─ Yes
   │
   ├─ Are roots on network/NFS storage with variable latency?
   │  └─ Yes ──→ Use `concurrent` to minimize worst-case latency.
   │
   ├─ Do you need the newest version of files across roots?
   │  └─ Yes ──→ Use `latest_modified` to always get the freshest copy.
   │
   ├─ Do you need deterministic, reproducible results?
   │  └─ Yes ──→ Use `sequential` (config order) or
   │             `latest_modified` (mtime order).
   │             Avoid `concurrent` (non-deterministic).
   │
   └─ Is low latency the top priority?
      └─ Yes ──→ Use `concurrent` to race all roots in parallel.
```

**Summary:**

- **Default / simple setups** → `sequential`
- **High-latency network mounts** → `concurrent`
- **Mirrored / staged storage** → `latest_modified`
