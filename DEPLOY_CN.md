# CLIProxyAPI GitHub Actions + 服务器部署说明

本文档适用于当前仓库：`AZHazh/cliproxyuapi`。

目标流程：

1. GitHub Actions 自动构建 Docker 镜像。
2. 镜像推送到 GitHub Container Registry，地址为 `ghcr.io/azhazh/cliproxyuapi`。
3. 服务器保留自己的真实配置文件、OAuth 凭据和日志。
4. 如果配置了 SSH Secrets，GitHub Actions 会自动 SSH 到服务器执行更新。

## 一、GitHub 需要配置什么

### 1. 启用 Actions

把代码推到 GitHub 后，进入仓库：

`Settings` -> `Actions` -> `General`

确认 Actions 是启用状态。

### 2. 配置 Packages 权限

当前 workflow 已经声明：

```yaml
permissions:
  contents: read
  packages: write
```

正常情况下，`GITHUB_TOKEN` 可以直接推送 GHCR 镜像，不需要 DockerHub。

镜像地址：

```text
ghcr.io/azhazh/cliproxyuapi:latest
ghcr.io/azhazh/cliproxyuapi:main
ghcr.io/azhazh/cliproxyuapi:<git-sha>
ghcr.io/azhazh/cliproxyuapi:v1.0.0
```

其中 `latest` 只会在默认分支构建时生成。

### 3. 配置服务器部署 Secrets

如果你只想先自动打镜像，可以暂时不配置这些 Secrets。workflow 会跳过服务器部署。

如果要自动部署，进入：

`Settings` -> `Secrets and variables` -> `Actions` -> `New repository secret`

添加：

```text
SSH_HOST          服务器 IP 或域名
SSH_USER          SSH 用户名，例如 root
SSH_PRIVATE_KEY   用于登录服务器的私钥内容
DEPLOY_PATH       服务器部署目录，例如 /opt/cliproxyapi
```

这些只是连接服务器用的，不要把 `config.yaml`、`api-keys`、OAuth 凭据放进 GitHub。

### 4. 触发 workflow

当前 workflow 会在这些情况触发：

```text
push 到 main 分支
push v* tag
手动点击 workflow_dispatch
```

手动触发路径：

`Actions` -> `ghcr-deploy` -> `Run workflow`

## 二、服务器需要准备什么

服务器需要安装：

```text
Docker
Docker Compose v2
```

部署目录建议：

```text
/opt/cliproxyapi
```

目录结构：

```text
/opt/cliproxyapi/
  docker-compose.yml
  .env
  config.yaml
  auths/
  logs/
```

真实敏感数据只放服务器：

```text
config.yaml        你的 api-keys、管理密钥、上游配置
auths/             OAuth 登录凭据
.env               镜像名和本地路径
logs/              日志
```

不要把这些真实文件提交到 GitHub。

## 三、服务器第一次初始化

以下命令在服务器上执行。

### 1. 创建目录

```bash
mkdir -p /opt/cliproxyapi/auths /opt/cliproxyapi/logs
cd /opt/cliproxyapi
```

### 2. 创建 `.env`

```bash
cat > .env <<'EOF'
CLI_PROXY_IMAGE=ghcr.io/azhazh/cliproxyuapi:latest
CLI_PROXY_CONFIG_PATH=./config.yaml
CLI_PROXY_AUTH_PATH=./auths
CLI_PROXY_LOG_PATH=./logs
# 如果要使用 Gemini CLI / Antigravity OAuth 登录或刷新，在这里填自己的 OAuth Client。
# CLIPROXY_GEMINI_OAUTH_CLIENT_ID=
# CLIPROXY_GEMINI_OAUTH_CLIENT_SECRET=
# CLIPROXY_ANTIGRAVITY_OAUTH_CLIENT_ID=
# CLIPROXY_ANTIGRAVITY_OAUTH_CLIENT_SECRET=
EOF
```

### 3. 创建 `docker-compose.yml`

```bash
cat > docker-compose.yml <<'EOF'
services:
  cli-proxy-api:
    image: ${CLI_PROXY_IMAGE}
    container_name: cli-proxy-api
    ports:
      - "8317:8317"
      - "8085:8085"
      - "1455:1455"
      - "54545:54545"
      - "51121:51121"
      - "11451:11451"
    environment:
      CLIPROXY_GEMINI_OAUTH_CLIENT_ID: ${CLIPROXY_GEMINI_OAUTH_CLIENT_ID:-}
      CLIPROXY_GEMINI_OAUTH_CLIENT_SECRET: ${CLIPROXY_GEMINI_OAUTH_CLIENT_SECRET:-}
      CLIPROXY_ANTIGRAVITY_OAUTH_CLIENT_ID: ${CLIPROXY_ANTIGRAVITY_OAUTH_CLIENT_ID:-}
      CLIPROXY_ANTIGRAVITY_OAUTH_CLIENT_SECRET: ${CLIPROXY_ANTIGRAVITY_OAUTH_CLIENT_SECRET:-}
    volumes:
      - ${CLI_PROXY_CONFIG_PATH}:/CLIProxyAPI/config.yaml
      - ${CLI_PROXY_AUTH_PATH}:/root/.cli-proxy-api
      - ${CLI_PROXY_LOG_PATH}:/CLIProxyAPI/logs
    restart: unless-stopped
EOF
```

### 4. 生成初始 `config.yaml`

如果 GHCR package 是公开的，可以直接拉镜像：

```bash
docker pull ghcr.io/azhazh/cliproxyuapi:latest
docker run --rm ghcr.io/azhazh/cliproxyuapi:latest cat /CLIProxyAPI/config.example.yaml > config.yaml
```

如果 GHCR package 是私有的，需要先登录：

```bash
echo '<你的 GitHub PAT>' | docker login ghcr.io -u AZHazh --password-stdin
```

然后再执行上面的 `docker pull` 和 `docker run`。

### 5. 编辑 `config.yaml`

必须至少改掉 `api-keys`：

```yaml
api-keys:
  - "换成你自己生成的长随机key"
```

建议生成随机 key：

```bash
openssl rand -base64 32
```

如果要远程访问管理后台，再配置：

```yaml
remote-management:
  allow-remote: true
  secret-key: "换成一个很强的管理密码"
```

如果不需要远程管理，保持 `allow-remote: false` 更安全。

### 6. 启动服务

```bash
docker compose up -d
docker compose ps
docker logs -f cli-proxy-api
```

测试主 API：

```bash
curl http://127.0.0.1:8317/v1/models \
  -H "Authorization: Bearer 你的api-key"
```

## 四、服务器防火墙和端口

主服务端口：

```text
8317
```

OAuth 回调相关端口：

```text
8085   Gemini
1455   Codex
54545  Claude
51121  Antigravity
11451  其他回调/兼容场景
```

公网使用时建议：

1. 只长期开放 `8317`。
2. OAuth 回调端口只在登录时临时开放，或者使用 SSH 隧道/远程回调粘贴方式。
3. 使用 Nginx/Caddy 给 `8317` 配 HTTPS。
4. `auths/`、`config.yaml`、`.env` 必须只保存在服务器本地。

## 五、自动部署如何工作

当 GitHub Secrets 配齐后，workflow 会执行：

```bash
cd "$DEPLOY_PATH"
mkdir -p auths logs
test -f config.yaml
docker compose pull cli-proxy-api
docker compose up -d cli-proxy-api
docker image prune -f
```

也就是说：

1. GitHub 只更新镜像。
2. 不会覆盖服务器上的 `config.yaml`。
3. 不会覆盖服务器上的 `auths/`。
4. 如果服务器没有 `config.yaml`，部署会停止，避免启动空配置。

## 六、常用维护命令

进入部署目录：

```bash
cd /opt/cliproxyapi
```

查看容器状态：

```bash
docker compose ps
```

查看日志：

```bash
docker logs -f cli-proxy-api
```

手动更新：

```bash
docker compose pull
docker compose up -d
```

重启：

```bash
docker compose restart
```

停止：

```bash
docker compose down
```

备份关键文件：

```bash
tar -czf cliproxyapi-backup.tar.gz config.yaml .env auths
```

## 七、不要上传到 GitHub 的内容

这些只能放服务器：

```text
config.yaml
.env
auths/
logs/
真实 api-keys
上游 API Key
OAuth token
管理后台 secret-key
SSH 私钥
```

仓库里只保留代码、模板和 workflow。
