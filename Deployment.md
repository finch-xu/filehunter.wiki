[English](Deployment) | [中文](Deployment-zh)

> Deploy FileHunter from source, Docker, or behind a reverse proxy.

## 🔨 Build from Source

**Prerequisites:** Rust 1.93+ (edition 2024)

Debug build:

```bash
cargo build
```

Release build (produces ~3 MB binary with LTO + strip):

```bash
cargo build --release
```

Run:

```bash
./target/release/filehunter --config config.toml
```

## 🐳 Docker

### Using Docker directly

Build the image:

```bash
docker build -t filehunter .
```

Run a container with volume mounts for your file directories:

```bash
docker run -d \
  --name filehunter \
  -p 8080:8080 \
  --read-only \
  --security-opt no-new-privileges:true \
  --cap-drop ALL \
  -v ./config.toml:/etc/filehunter/config.toml:ro \
  -v /data/images:/data/images:ro \
  -v /data/documents:/data/documents:ro \
  filehunter:latest
```

### Docker Compose

```yaml
services:
  filehunter:
    build:
      context: .
      dockerfile: Dockerfile
    image: filehunter:latest
    ports:
      - "8080:8080"
    volumes:
      - ./config.toml:/etc/filehunter/config.toml:ro
      - /data/images:/data/images:ro
      - /data/documents:/data/documents:ro
      - /data/videos:/data/videos:ro
      - /data/general:/data/general:ro
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    restart: unless-stopped
```

Start the service:

```bash
docker compose up -d
```

Each volume mount maps a host directory to a container path in read-only mode (`:ro`). The `config.toml` is also mounted read-only. Add or remove volume entries to match the `root` paths defined in your configuration file.

The Docker image runs as a non-root `filehunter` user by default. The security flags above provide additional hardening: `--read-only` makes the container root filesystem immutable, `--cap-drop ALL` removes all Linux capabilities, and `--security-opt no-new-privileges:true` prevents privilege escalation via setuid/setgid binaries.

## ⚙️ CLI Options

| Option | Description |
|---|---|
| `--config PATH` | Path to the TOML configuration file (default: `config.toml`) |
| `-h, --help` | Print help information |

## 📝 Logging

FileHunter uses the `RUST_LOG` environment variable to control log verbosity.

**Default level** (info):

```bash
RUST_LOG=filehunter=info ./target/release/filehunter --config config.toml
```

**Debug level** (includes per-request details):

```bash
RUST_LOG=filehunter=debug ./target/release/filehunter --config config.toml
```

Example log output at info level:

```
INFO  filehunter > Listening on 0.0.0.0:8080
INFO  filehunter > Loaded 3 locations
```

Example log output at debug level:

```
DEBUG filehunter > Request: GET /imgs/photo.jpg
DEBUG filehunter > Matched location prefix="/imgs" mode=sequential
DEBUG filehunter > Found: /data/images/photo.jpg (245678 bytes)
```

## 🔄 Nginx Reverse Proxy

Place FileHunter behind Nginx for TLS termination, caching, or load balancing:

```nginx
upstream filehunter {
    server 127.0.0.1:8080;
}

server {
    listen 80;
    server_name files.example.com;

    location / {
        proxy_pass http://filehunter;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_request_buffering off;
    }
}
```

Setting `proxy_buffering off` and `proxy_request_buffering off` ensures large files are streamed directly to the client without Nginx buffering the entire response in memory.

## 🖥️ systemd Service

Create `/etc/systemd/system/filehunter.service`:

```ini
[Unit]
Description=FileHunter File Search Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/filehunter --config /etc/filehunter/config.toml
Environment=RUST_LOG=filehunter=info
Restart=on-failure
RestartSec=5
User=filehunter
Group=filehunter
NoNewPrivileges=true
ProtectSystem=strict
ReadOnlyPaths=/data
ReadWritePaths=

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now filehunter
```

The unit file uses systemd hardening options: `NoNewPrivileges=true` prevents privilege escalation, `ProtectSystem=strict` makes the filesystem read-only except for explicit `ReadWritePaths`, and `ReadOnlyPaths=/data` ensures file directories cannot be modified by the service.
