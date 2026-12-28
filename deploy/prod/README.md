# 生产自托管部署（Mac mini）

目标：新主机上 **clone → 拷一个密钥文件 → 跑一条命令**，不再逐项配 `.env`。

## 仓库里已经带上的东西

| 文件 | 作用 |
|---|---|
| `docker-compose.lan.yml` | 本地覆盖层：redis 发布、限流（auth/invite）、功能开关（`FF_PLUGINS_V1` 默认开）、edge 与 backend 健康检查、端口绑定 |
| `docker-compose.selfhost.build.yml` | 从源码构建，镜像固定为 `multica-backend:dev` / `multica-web:dev` |
| `deploy/prod/env.template` | 栈会读取的**全部** 125 个键（与现役生产的非主机相关取值保持一致）。密钥位是 `@SECRET:NAME@`，主机相关值是 `@URL@` / `@WS@` / `@CIDR@`（可嵌在组合值里，如 `@URL@,http://localhost:3000`），`DATABASE_URL` 由 `POSTGRES_*` 现场拼 |
| `deploy/prod/bootstrap.sh` | 渲染 `.env` → 构建 → 起栈 → 自检；带 `--dry-run` / `--render-only` / `--extract-secrets` |

密钥值不在仓库里，也永远不应进去：这个 fork 是公开仓库。

## 三步上线

**1. 在现役主机上导出密钥（一次）**

```bash
./deploy/prod/bootstrap.sh --extract-secrets
# → ~/.multica-secrets/secrets.env   27 个键，mode 600，仓库外
```

只导出确实有值的键；源码主机上本来就空着的集成（Resend、Google、AWS/CloudFront、DingTalk、Slack、企微、Telegram、GitHub App 私钥等）会以 `NAME=` 空值写入并带一行注释说明。空值是有意义的取值——表示那套集成不启用。

**2. 拷到新主机**

```bash
scp ~/.multica-secrets/secrets.env mini:~/.multica-secrets/secrets.env
git clone -b Gif_android <repo> ~/multica && cd ~/multica
```

**3. 在 Mac mini 上部署**

```bash
./deploy/prod/bootstrap.sh
```

它会：探测本机 LAN 地址 → 按该地址填 `MULTICA_APP_URL` / `MULTICA_PUBLIC_URL` / `FRONTEND_ORIGIN` / `CORS_ALLOWED_ORIGINS` / `NEXT_PUBLIC_API_URL` / `NEXT_PUBLIC_WS_URL` / `MULTICA_DAEMON_SERVER_URL`、`MULTICA_TRUSTED_PROXIES`（新网段 `/24`）→ 用密钥文件填 27 个密钥位 → 写 `.env`（600，已有则先备份，需 `--force`）→ `docker compose -f docker-compose.selfhost.yml -f docker-compose.selfhost.build.yml -f docker-compose.lan.yml up -d --build` → 等 `/healthz` → 打印迁移版本、开关、前端与 edge 探针。

其它用法：

```bash
./deploy/prod/bootstrap.sh --dry-run                 # 只打印渲染结果，不写文件
./deploy/prod/bootstrap.sh --render-only             # 只写 .env，不碰 docker
./deploy/prod/bootstrap.sh --host 192.168.20.180 --app-url https://multica.example.com
./deploy/prod/bootstrap.sh --allow-missing-secrets   # 全新空装：缺的密钥留空，POSTGRES_PASSWORD/JWT_SECRET 现场生成
```

## 生产口径（本机就是生产版）

这台 Mac mini 上跑的就是生产实例。模板的非主机相关取值与生产 `.env` 同步：`FRONTEND_PORT=3000`、`FF_COMPOSIO_MCP_APPS=true`、`ALLOW_SIGNUP=true` + `ACCESS_ALLOWED_EMAILS=*@guidefuture.com`、`ALLOW_PRIVATE_CLI_CALLBACK=true`、`MULTICA_VCS_INTEGRATION_ENABLED=true`、`MULTICA_LLM_BASE_URL=https://api.deepseek.com/v1`、`MULTICA_AUTOPILOT_SCHEDULE_JITTER=4m`、`MULTICA_REMOTE_MCP_ALLOW_CIDRS`（Clash fake-IP 网段）等。模板只把必须按主机现场算的值留成 marker：`@URL@` / `@WS@` / `@CIDR@` 和密钥。

- **入口**：生产走宿主 Caddy 的 `http://<host>:8090`（→ `127.0.0.1:3000`），`docker-compose.lan.yml` 的 edge `:80` 是第二条等价入口。用模板重建或迁机时带 `--app-url http://<host>:8090` 才能得到生产同样的 URL（不传时 `@URL@` 渲染为 `http://<host>`，走 edge 的 `:80`）；宿主 Caddy 站点不在仓库里，要另行恢复。
- **插件表面要单独填**：`MULTICA_PLUGIN_SURFACE_ORIGIN` 留空 = 表面关闭（插件能装，页面打不开）。它必须是**与 app/API 不同的 host**，并另起一个反代站点把该 host 转给 `backend:8080`；生产用的是独立 mDNS 名（`http://gfi-android-multica-surface.local:8090`），换主机要换成自己的名字。
- **同机起第二套栈**：`edge` 写死 `80:80`，要参数化成 `${EDGE_PORT:-80}:80`，并用 `-p multica-test` 隔离 compose 项目与卷。

## 必须人工处理的三件事（无法随仓库走）

1. **密钥文件**——`secrets.env` 只能线下传递（scp / AirDrop / 1Password）。
2. **数据库数据**——全新主机是从空库开始并自动跑迁移；要沿用现有数据，先 `pg_dump -Fc` 再在目标机 `pg_restore`，口径与回滚见仓库根 `MIGRATION_TO_NEW_HOST.md`。
3. **宿主 daemon 身份**——`multica daemon` 的 PAT、以及每台机器上各 runtime 的登录（claude / codex / cursor …）属于机器身份，重新在新主机注册一次：`multica daemon start`。

## 校验清单

脚本跑完会打印这几项，也可以手跑：

```bash
curl -s --noproxy '*' 127.0.0.1:8080/healthz
docker exec multica-postgres-1 psql -U multica -d multica -tAc "select max(split_part(version,'_',1)::int) from schema_migrations"
curl -s --noproxy '*' 127.0.0.1:8080/api/config | grep -o '"docs_v1":[a-z]*'
curl -s --noproxy '*' -o /dev/null -w '%{http_code}\n' 127.0.0.1:3000/
curl -s --noproxy '*' -o /dev/null -w '%{http_code}\n' 127.0.0.1/
docker logs multica-backend-1 2>&1 | grep -iE "error|panic|fatal" | grep -v 41050
```

预期：`status: ok` + `db/migrations: ok`；迁移到最新版本；`docs_v1:true`；两个 200；日志只有飞书 41050 这类已知噪声。

## 细节与坑

- **换 IP 不用重建前端镜像**：`NEXT_PUBLIC_API_URL` 在运行期由 `apps/web/config/runtime-urls.ts` 读取，不是构建期烘进 bundle 的（`Dockerfile.web` 只烘了 `REMOTE_API_URL=http://backend:8080` 和 `NEXT_PUBLIC_APP_VERSION`）。但 `.env` 改过之后 **backend 容器必须重建**（容器只在创建时读环境变量），`docker compose … up -d` 会自己做。
- **可信代理必须覆盖**：`MULTICA_TRUSTED_PROXIES` 的 `@CIDR@` 先按主机 LAN 渲染成 `/24`，起栈后 bootstrap 会读 `multica_default` 的实际子网（生产是 `192.168.148.0/24`）回写 `.env` 并重建 backend，让限流/日志看到真实客户端 IP（上游 `docker-compose.selfhost.yml` 已转发）；旧键 `RATE_LIMIT_TRUSTED_PROXIES` 已弃用，不再透传。
- **镜像名**：源码构建固定为 `multica-*:dev`；`deploy/prod/env.template` 里的 `MULTICA_IMAGE_TAG` / `MULTICA_BACKEND_IMAGE` / `MULTICA_WEB_IMAGE` / `MULTICA_COLLAB_IMAGE` 只在改用官方 GHCR 镜像时生效。
- **Docs 默认开**：上游 #11882 起工作区知识库对所有部署开放，`docs_v1` 开关已删除，没有关闭入口。
- **`.env` 不入库**：`fork` 是公开仓库，真实密钥一旦进历史就撤不回来。要"配置跟着仓库走"，走 `env.template` + `bootstrap.sh` 这条路。
