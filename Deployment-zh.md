[English](Deployment) | [中文](Deployment-zh)

> 从源码编译、Docker 部署或通过反向代理部署 FileHunter。

## 🔨 从源码构建

**前置条件：** Rust 1.93+（edition 2024）

调试构建：

```bash
cargo build
```

发布构建（生成约 3 MB 二进制文件，启用 LTO + strip）：

```bash
cargo build --release
```

运行：

```bash
./target/release/filehunter --config config.toml
```

## 🐳 Docker 部署

### 直接使用 Docker

构建镜像：

```bash
docker build -t filehunter .
```

运行容器并挂载文件目录：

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

启动服务：

```bash
docker compose up -d
```

每个卷挂载将宿主机目录以只读模式（`:ro`）映射到容器路径。`config.toml` 同样以只读方式挂载。请根据配置文件中定义的 `root` 路径添加或移除相应的卷挂载条目。

Docker 镜像默认以非 root 的 `filehunter` 用户运行。上述安全标志提供了额外加固：`--read-only` 使容器根文件系统不可写，`--cap-drop ALL` 移除所有 Linux capabilities，`--security-opt no-new-privileges:true` 禁止通过 setuid/setgid 二进制文件提权。

## ⚙️ 命令行选项

| 选项 | 说明 |
|---|---|
| `--config PATH` | TOML 配置文件路径（默认：`config.toml`） |
| `-h, --help` | 打印帮助信息 |

## 📝 日志配置

FileHunter 使用 `RUST_LOG` 环境变量控制日志级别。

**默认级别**（info）：

```bash
RUST_LOG=filehunter=info ./target/release/filehunter --config config.toml
```

**调试级别**（包含每个请求的详细信息）：

```bash
RUST_LOG=filehunter=debug ./target/release/filehunter --config config.toml
```

info 级别日志输出示例：

```
INFO  filehunter > Listening on 0.0.0.0:8080
INFO  filehunter > Loaded 3 locations
```

debug 级别日志输出示例：

```
DEBUG filehunter > Request: GET /imgs/photo.jpg
DEBUG filehunter > Matched location prefix="/imgs" mode=sequential
DEBUG filehunter > Found: /data/images/photo.jpg (245678 bytes)
```

## 🔄 Nginx 反向代理

将 FileHunter 部署在 Nginx 后端，用于 TLS 终止、缓存或负载均衡：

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

设置 `proxy_buffering off` 和 `proxy_request_buffering off` 可确保大文件直接流式传输到客户端，Nginx 不会将整个响应缓存在内存中。

## 🖥️ systemd 服务

创建 `/etc/systemd/system/filehunter.service`：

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

启用并启动服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now filehunter
```

该单元文件使用了 systemd 安全加固选项：`NoNewPrivileges=true` 防止权限提升，`ProtectSystem=strict` 将文件系统设为只读（除显式声明的 `ReadWritePaths` 外），`ReadOnlyPaths=/data` 确保服务无法修改文件目录。
