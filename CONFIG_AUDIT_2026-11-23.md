# 本机 Multica 自托管栈 配置审计（2026-11-23）

审计对象：compose project `multica`（`docker-compose.selfhost.yml` + `docker-compose.selfhost.build.yml` + `docker-compose.lan.yml`）、未跟踪的根 `.env`、`Caddyfile.lan`、栈内 6 个容器。
方法：只读。容器内生效值与 `.env` 逐键比对；`docker compose config` 只取键名；代码 `os.Getenv` 集合与 compose 透传集合做差集；`scripts/selfhost-config.test.sh`（仓库自带）实跑通过（输出 `self-host env derivation ok`）。
密钥一律未记录：本文只写"有/无"与长度，不含任何 token、密码、API key。

---

## 0. 结论

**栈本身是健康的、按设计在跑**（6 容器、探活全绿、三个公开地址一致、无配置漂移），但有 4 个"配置写了却进不去/半生效"的功能缺口、1 个会把 lan 覆盖静默丢掉的运维陷阱，以及 1 处已损坏的 Caddy 挂载。逐条如下。

| 级别 | 问题 | 一句话影响 |
|---|---|---|
| P1 | `make selfhost-build` 只带两个 `-f` | 一旦用它部署，backend 丢 8 个键、`FF_DOCS_V1` 变关闭、edge/redis 脱管 |
| P1 | `MULTICA_APPS_SECRET_KEY` 既不在 `.env` 也不被 compose 透传 | `FF_COMPOSIO_MCP_APPS=true` 但远程 MCP Apps 被禁用（半开状态） |
| P1 | `MULTICA_PUBLIC_URL` / `MULTICA_PLUGIN_API_URL` 为空 | 插件 hook 回调无 `callback_url`（`plugins_v1` 却开着） |
| P1 | 17/29 个 agent 绑在 `offline` runtime | 这些 agent 派发必然失败（数据层，非栈配置） |
| P2 | `multica-edge-1` 内 `/etc/caddy/Caddyfile` 不存在 | 服务靠内存配置在跑；`caddy reload`/`validate` 全部失败 |
| P2 | 镜像版本元数据 `commit: unknown`，且镜像比 HEAD 老 4 个提交 | 无法自证运行版本（代码差异为零，行为等价） |
| P2 | frontend / collab / edge 无 healthcheck | 进程卡死时 `docker ps` 仍显示 Up |
| P2 | Redis 走 `host.docker.internal:6379` 而非 `redis:6379` | 可用，但依赖宿主端口发布，多一跳、多一个失败面 |
| P3 | 4 个 `.env` 键是死配置（POSTHOG_* / ANALYTICS_* / CLOUDFRONT_PRIVATE_KEY_SECRET / MULTICA_FEATURE_FLAGS_FILE） | 写了永不生效（当前无害） |
| P3 | 飞书 bot union_id 查询 41050 | 发送者身份解析缺失（应用权限问题） |
| P2 | 根目录 `docker-compose.yml`（16 行，只起 postgres）与自托管栈**同项目名 `multica`、同卷 `pgdata`** | 它是 dev 共享 postgres（非遗留，见 §4 更正）；在本机跑 `make up`/`make dev` 会把自托管的 `multica-postgres-1` 按这份 16 行规格重建 |

---

## 1. 事实基线（实测）

```
容器            镜像                      健康      日志轮转     端口
postgres        pgvector/pgvector:pg17    healthy   20m×5        5432(内部)
redis           redis:7-alpine            healthy   20m×5        127.0.0.1:6379
backend         multica-backend:dev       healthy   20m×5        127.0.0.1:8080
frontend        multica-web:dev           无        20m×5        127.0.0.1:3100
collab          multica-collab:dev        无        20m×5        8095(内部)
edge            caddy:2-alpine            无        20m×5        0.0.0.0:80
```

- 探活：`/healthz` → `{"status":"ok","checks":{"db":"ok","migrations":"ok"}}`；`/readyz` 200；前端 3100 → 200；`http://127.0.0.1/`（edge）→ 200。
- 对外只有 80 一个口；backend/frontend/redis 全部绑 `127.0.0.1`，postgres 不发布 —— 与 `docker-compose.selfhost.yml:5-11` 的意图一致。
- 三个"公开地址"一致：`FRONTEND_ORIGIN`、`MULTICA_APP_URL` 均为 `http://192.168.21.226`；`CORS_ALLOWED_ORIGINS` 为该地址 + `localhost:3100` + `127.0.0.1:3100`；`/api/config` 下发的 `daemon_server_url` 同样是它。
- 无漂移：`.env` 最后改动 15:00:27（只新增 `COMPOSIO_API_KEY`），backend 15:00:31 重建 —— 改动已生效。
- PG：`pg_trgm`+`pgcrypto` 在；`schema_migrations` 755 行，最新 `731_skill_revision`；`max_connections=100`，连接池默认 25（`server/cmd/server/dbstats.go:66-67`，`DATABASE_MAX_CONNS` 为空即走默认）。
- Redis 真在用：启动日志 `realtime: Redis relay enabled … mode=sharded shards=8`；`connected_clients:14`、`dbsize:35`、键形如 `mul:runtime:hb:*`、`mul:claim:runtime:reclaim-backstop:*`；宿主 6379 的监听者是 OrbStack（即该容器）。
- 认证限流生效值：`RATE_LIMIT_TRUSTED_PROXIES=192.168.148.0/24`、`RATE_LIMIT_AUTH=30`、`RATE_LIMIT_AUTH_VERIFY=120` —— 这三项**不在 `.env`**，来自 `docker-compose.lan.yml:82-84` 的默认值（见 P1-1 的风险）。
- 邀请限流：`ACTOR_10M=100`、`WORKSPACE_24H=200`、`RECIPIENT_24H=10`，来自 `.env:490-492`，经 `docker-compose.lan.yml:89-91` 透传（上游模板确实漏了这三个变量）。
- 开关：`ALLOW_SIGNUP=false`、`ALLOWED_EMAIL_DOMAINS=guidefuture.com`、`DO_NOT_TRACK=1`、`DISABLE_WORKSPACE_CREATION` 空（=允许建工作区，符合团队约定）、`APP_ENV=production`（`.env` 为空，compose 的 `:-production` 兜底）、`SMTP_TLS_INSECURE=false`。
- 特性开关最终值：`plugins_v1=true`、`docs_v1=true`、`composio_mcp_apps=true`、`issue_description_live=true`、`workspace_guests=true`、`billing_workspace_subscriptions=false`。
- 集成：飞书（`MULTICA_LARK_SECRET_KEY` 已设）、VCS token 型（`MULTICA_VCS_SECRET_KEY` 已设）为开启；Slack/DingTalk/Telegram/WeCom/Weixin 均"未设 → 按设计关闭"（启动日志逐条确认）；GitHub App 全套为空（`GITHUB_APP_ID/SLUG/PRIVATE_KEY/WEBHOOK_SECRET`），而 `MULTICA_VCS_INTEGRATION_ENABLED=true` —— 即 UI 显示 VCS 集成，但 GitHub App 那侧（PR 镜像/仓库控制）不可用。

---

## 2. P1 问题（功能性，需要决定）

### 2.1 `make selfhost-build` / `make selfhost-stop` 不带 lan 覆盖

证据：`Makefile:152` 的 `selfhost-build-start` 是
`$(COMPOSE) -f docker-compose.selfhost.yml -f docker-compose.selfhost.build.yml up -d --build`，
`Makefile:157` 的 `selfhost-stop` 只带 `docker-compose.selfhost.yml`。

`COMPOSE := docker compose`（`Makefile:38`）没有全局 `-f`，`make` 目标里也没有任何地方拼第三个文件；三个文件只在人手敲的那条命令里才齐全。

**`docker-compose.lan.yml` 不是"本地微调"，而是若干功能的唯一载体。** 以下内容上游三个 compose 文件里都没有，只存在于 lan 覆盖：backend healthcheck、全部 `logging` 段、`RATE_LIMIT_AUTH`/`RATE_LIMIT_AUTH_VERIFY`、三个 `RATE_LIMIT_INVITATION_*`、`FF_PLUGINS_V1`、`FF_COMPOSIO_MCP_APPS`、`COMPOSIO_API_KEY`、`redis` 与 `edge` 两个服务。所以少一个 `-f` 不是"少一层覆盖"，而是这些功能整个消失。

把两种文件组合的 `docker compose config --format json` 结构化比对，实际差异是四类：

| 维度 | 两个 `-f` | 三个 `-f` |
|---|---|---|
| 服务集合 | `backend collab frontend postgres`（4） | `+ edge + redis`（6） |
| backend 环境键 | 101 | 109（多 8 个） |
| backend `healthcheck` | 无 | `/readyz` 探针（`docker-compose.lan.yml:106-113`） |
| `logging` 段 | backend / postgres / frontend 全无 | 三个都是 `json-file 20m×5`（`docker-compose.lan.yml:25-29`） |
| 命名卷 | `pgdata backend_uploads` | `+ edge_data + edge_config + redis_data` |

丢的 8 个环境键，逐个对应到代码默认值和用户可见后果：

| 键 | 现网值 | 丢后回落 | 代码证据 | 用户看到什么 |
|---|---|---|---|---|
| `FF_DOCS_V1` | `true` | 未设置 → 默认 **false** | `server/internal/featureflags/keys.go:107` `IsEnabled(ctx, DocsV1, false)` | 左栏 Docs 消失；`/api/docs` 返 **403 `docs_disabled`**（`handler/doc.go:41` + `handler.go:649-650`） |
| `FF_PLUGINS_V1` | `true` | **false** | `keys.go:95` | Settings→Plugins 消失；插件 API 403 `plugin_api_disabled` |
| `FF_COMPOSIO_MCP_APPS` | `true` | **false** | `keys.go:91` | Settings→Composio、agent 的 Apps 标签消失 |
| `COMPOSIO_API_KEY` | 已设 | 空 | `router.go:1378,1458` → `composio integration disabled` | 即便开关开着也连不上 Composio |
| `RATE_LIMIT_AUTH` | `30`/min | **5**/min | `router.go:1677` `envPositiveInt("RATE_LIMIT_AUTH", 5)` | 登录发码被 429。因 OrbStack 抹掉源地址，全团队共用一个桶 → 每分钟 5 次是全员总和 |
| `RATE_LIMIT_AUTH_VERIFY` | `120`/min | **20**/min | `router.go:1678` | 验证码校验同上 |
| `RATE_LIMIT_INVITATION_ACTOR_10M` | `100` | **10** | `router.go:466` + `handler/invitation_rate_limiter.go:32` | 一个人 10 分钟只能发 10 个邀请，20 人一次拉完被挡 |
| `RATE_LIMIT_INVITATION_WORKSPACE_24H` | `200` | **50** | `router.go:467` / `:33` | 工作区 24h 只剩 50 个邀请额度 |
| `RATE_LIMIT_INVITATION_RECIPIENT_24H` | `10` | **6** | `router.go:468` / `:34` | 同一邮箱 24h 只能收 6 次邀请 |

`FF_DOCS_V1` 的 `null` 语义已实测：它是 `docker-compose.selfhost.yml:263-266` 里的裸键（值只从环境取），两文件时环境里没有 → compose 生成 `null` → 容器里**该键整个不存在**（现网 `docker exec … env | grep FF_` 只剩四个已设的，`FF_LOCAL_SEARCH_INDEX`/`FF_DASHBOARD_HISTORY_365D` 这种 `null` 键就不出现），于是走代码默认值 `false`。

`up` 一定会重造容器，不是空操作（`--dry-run` 原文，未执行）：

```
warning: Found orphan containers (multica-edge-1, multica-redis-1) for this project.
Container multica-postgres-1 Recreate
Container multica-backend-1  Recreate
Container multica-frontend-1 Recreate
```

注意 **postgres 也会被重建**（`logging` 段消失改变了容器 spec），即一次"build 部署"会顺带重启数据库（卷保留、数据不丢，但连接全断、服务短暂中断）。`collab` 保持 Running，因为它的定义在两个文件集下相同 —— 于是出现"文档服务还在跑、Docs 功能却已关闭"的组合。

`selfhost-stop` 的半拆后果（`--dry-run` 原文）：

```
Container multica-frontend-1 Removed … multica-collab-1 … multica-backend-1 … multica-postgres-1
Network multica_default Removing
Network multica_default Resource is still in use
```

数据库与服务全删，`edge`/`redis` 因为不在配置里而继续运行成孤儿容器，网络因仍有端点而删不掉 → 之后 edge 反代到已消失的 8080/3100，对外表现为 502。

影响：任何人（同事、脚本、另一个 agent）图省事跑一次 `make selfhost-build`，都不会报错，只有一行 orphan warning，然后 Docs/Plugins/Composio 静默消失、限流收紧 3-20 倍、backend 失去探活、日志轮转回落到 Docker 默认（本机 OrbStack 默认恰好也是 20m×5，所以在 macOS 上完全看不出来；换到普通 Linux 主机就是无上限增长）。

建议（需授权，属改仓库）：`Makefile` 里抽 `SELFHOST_FILES := -f docker-compose.selfhost.yml -f docker-compose.selfhost.build.yml -f docker-compose.lan.yml`，供 `selfhost-build-start`、`selfhost-stop`（以及 `selfhost-start` 若也要带加固）共用；再给 `scripts/selfhost-config.test.sh` 加一条断言：`make -n selfhost-build` 的命令行里必须出现三个 `-f`。更彻底的是把 lan 覆盖拆成"内网入口"和"运行时加固"两个文件（现在这个名字会让人以为没内网就不必带），但那要动仓库结构与文档，属于另一个决策。同步把 `multica-selfhost-ops` skill 里"或 `make selfhost-build`"这句改掉。

### 2.2 远程 MCP Apps 半开：`MULTICA_APPS_SECRET_KEY` 无人透传

证据：`docker-compose.lan.yml:104` 打开了 `FF_COMPOSIO_MCP_APPS`，`.env:684` 已有 `COMPOSIO_API_KEY`，启动日志同时出现：

```
INF composio integration enabled
INF connected apps: remote MCP apps disabled (MULTICA_APPS_SECRET_KEY not set)
```

`server/cmd/server/router.go:1424,1431` 只有在 `secretbox.LoadKey("MULTICA_APPS_SECRET_KEY")` 成功时才启用 remote MCP apps。而这个键**在三个 compose 文件里都不存在**（`grep -rn MULTICA_APPS_SECRET_KEY docker-compose*.yml` 无命中），`.env` 里也没有。

影响：Composio toolkits 列表能拉（`GET /api/integrations/composio/toolkits` 200），但 agent 的 Apps / 远程 MCP 连接存不下来 —— 用户会看到"功能开着但连不上"。**注意：只往 `.env` 加这个键不够**，还必须在 compose 里补一行透传，否则依旧进不了容器（与你们给 `RATE_LIMIT_INVITATION_*` 补透传是同一类修复）。

建议：`.env` 加 `MULTICA_APPS_SECRET_KEY`（base64 的 32 字节，`openssl rand -base64 32`），`docker-compose.lan.yml` 的 backend environment 里补 `MULTICA_APPS_SECRET_KEY: ${MULTICA_APPS_SECRET_KEY:-}`；若暂时不用 Apps，就把 `FF_COMPOSIO_MCP_APPS` 关掉，别留半开。

### 2.3 插件回调缺 `callback_url`

证据：启动日志

```
WRN plugins: MULTICA_PLUGIN_API_URL and MULTICA_PUBLIC_URL are not set; hook callbacks will carry no callback_url
```

而 `FF_PLUGINS_V1=true`（`/api/config` 也返回 `plugins_v1: true`），`.env:92` `MULTICA_PUBLIC_URL=` 为空、`MULTICA_PLUGIN_API_URL` 为空、`MULTICA_PLUGIN_SECRET_KEY` 也为空。

影响：Plugins 设置页会出现，但插件 hook 拿不到回调地址，且 `MULTICA_PLUGIN_SECRET_KEY` 缺失意味着 surface 隔离未启用 —— 插件功能实际不可用/不完整。

建议（二选一，需确认）：要么 `MULTICA_PUBLIC_URL=http://192.168.21.226`（+ 若要用 HTML surface，再配 `MULTICA_PLUGIN_SECRET_KEY`/`MULTICA_PLUGIN_SURFACE_ORIGIN`）；要么把 `FF_PLUGINS_V1` 设成 `false`，让 UI 与实现一致。

### 2.4 17/29 个 agent 绑在离线 runtime

证据（`agent` join `agent_runtime`）：

```
provider | status  | agents
claude   | offline | 6
codex    | offline | 3
cursor   | offline | 6
dsh      | offline | 2
claude   | online  | 4
omp      | online  | 4
opencode | online  | 2
reasonix | online  | 2
```

`agent_runtime` 里 `phoebe-1yu1` 同时存在 `claude` 的 online 与 offline 两行（offline 的 `last_seen_at` 停在 09-20），说明 daemon 重新注册时新生成了 `runtime_id`，旧行没清、旧绑定没迁移。online 12 行 = 2 个工作区 × 6 provider，正常。

影响：这 17 个 agent 的 `runtime_id` 指向永不上线的行，派发直接失败（"no runtime"）；近 24h 无任务记录，所以还没暴露。

建议（属数据变更，需授权）：把这 17 个 agent 重绑到同 provider 的 online runtime，并清掉陈旧行。先出清单再动手。

---

## 3. P2 问题

### 3.1 edge 的 Caddyfile 挂载已损坏

```
$ docker exec multica-edge-1 ls -l /etc/caddy/Caddyfile
ls: /etc/caddy/Caddyfile: No such file or directory
$ docker exec multica-edge-1 caddy validate --config /etc/caddy/Caddyfile
Error: reading config from file: … no such file or directory
```

宿主侧文件在（`Caddyfile.lan`，1725 B，mtime 11-23 09:36）；`docker inspect` 里 bind 声明也还在（`…/Caddyfile.lan -> /etc/caddy/Caddyfile, rw=false`）。这是"用 rename 覆盖单文件 bind mount"导致容器内文件消失的典型症状。

服务没挂，是因为 Caddy 把配置读进了内存。用 admin API 取当前内存配置，路由与仓库文件完全一致：

```
/ws, /ws/*  → host.docker.internal:8080 (flush_interval -1)
/auth, /auth/* → host.docker.internal:8080
其他        → host.docker.internal:3100
```

并实测 `/ws` → `{"error":"workspace_id or workspace_slug required"}`、`POST /auth/send-code` → `{"error":"email is required"}`，两者都是后端返回的 400，说明两个特殊路由确实到得了 8080。

后果：改 `Caddyfile.lan` 后 `caddy reload` 必然失败；`docker restart multica-edge-1`（或 recreate）会重新挂上并加载新配置 —— 也就是说 restart 既是修复手段，也是唯一让新配置生效的手段。
附带一条：经 edge 访问 `/healthz` 是 404（被转到前端），LAN 入口上没有健康端点，探活只能打 `127.0.0.1:8080`。

### 3.2 镜像无法自证版本，且落后 4 个提交

```
容器内：multica dev (commit: unknown, built: unknown)
镜像 multica-backend:dev created=2026-11-23T09:37:27+08:00
HEAD   f2f4b7817 2026-11-23 15:45:04 +0800
```

`.env` 无 `VERSION`/`COMMIT`/`DATE`，`docker-compose.selfhost.build.yml:10-13` 的 build args 遂取默认 `dev`/`unknown`。09:37 之后的 4 个提交（`f2f4b7817`、`7892af3ce`、`c372588d7`、`01e915b86`）全部只动 `deploy/prod/*` 与文档/`reasonix` 配置，`git log --since='2026-11-23 09:37' -- server/ apps/ packages/` 为空 —— **运行时行为与 HEAD 等价**，只是版本号不可追溯。

建议：构建时传 `COMMIT=$(git rev-parse --short HEAD) VERSION=$(git describe --tags --always) DATE=$(date -u +%FT%TZ)`（写进 `Makefile` 的 build 目标最省事）。顺带纠正 skill 里"`./multica version` 能证明 live commit"的说法 —— 在当前构建方式下它只会打印 `unknown`。

### 3.3 探活覆盖不全

`postgres`（`pg_isready`）、`redis`（`redis-cli ping`）、`backend`（`/readyz`，`docker-compose.lan.yml:106-113`）有 healthcheck；`frontend`、`collab`、`edge` 没有。后端探针是你们自己补的，前端同样是"卡死也显示 Up"。

### 3.4 Redis 连接路径

`.env:411` `REDIS_URL=redis://host.docker.internal:6379/0`，一路绕到宿主回环再回容器。`docker-compose.lan.yml:40-43` 的注释说明了取舍：这样即使某次只用两个 `-f` 起栈，后端也连得上已在跑的 redis。代价是：多一跳、依赖宿主端口发布、且 `host.docker.internal` 在某些 Linux 环境需要 `extra_hosts`。

更稳的写法是 `redis://redis:6379/0`（服务名在 `multica_default` 上），但那会与"两文件也能连"的设计取舍冲突 —— 若按 P1-1 把 Makefile 统一成三个文件，这个取舍就没了，可以一并改成服务名。

### 3.5 飞书 bot 权限

```
WRN lark http client: bot union_id lookup failed … err="contact users: http 400: {"code":41050,"msg":"no user authority error"}"
WRN lark backfill: union_id pass complete attempted=2 filled=0 missed=2 errored=0
```

两个 bot 都缺 `contact:user` 权限，union_id 全空。影响是飞书侧发送者身份无法关联到 Multica 账号（@ 提及、归属），消息主流程不受影响。属飞书应用后台授权，不在 compose 层。

---

## 4. P3：死配置与卫生

代码读、但三个 compose 都不透传、而 `.env` 里确实写了（第二遍用源码字符串常量匹配，避免漏掉 `LoadKey`/const 这类间接读取）：

| 键 | 代码位置 | 实际后果 |
|---|---|---|
| `POSTHOG_API_KEY`、`POSTHOG_HOST`、`ANALYTICS_DISABLED`、`ANALYTICS_ENVIRONMENT` | `server/internal/analytics/client.go`、`server/internal/handler/config.go` | 启动日志 `analytics: POSTHOG_API_KEY not set, using noop client`；`/api/config` 的 `posthog_key` 为空。当前 `DO_NOT_TRACK=1`，无害，但属于"写了不生效"。根因见 §13.2：代码会读，`deploy/prod/env.template:121-124` 也会渲染，但 `docker-compose.selfhost.yml` 的 `environment:` 未透传且无 `env_file:`，所以连 `.env` 都进不去 |
| `CLOUDFRONT_PRIVATE_KEY_SECRET` | `server/internal/auth/cloudfront.go:37,96` | 未用 S3/CloudFront（`S3_BUCKET`、`CLOUDFRONT_DOMAIN` 均空），无害；注意 compose 透传的是 `CLOUDFRONT_PRIVATE_KEY`，不是 `_SECRET` |
| `MULTICA_FEATURE_FLAGS_FILE` | `server/pkg/featureflag/config.go` | 启动日志 `feature flags initialised file="" rules=0` —— YAML 规则文件没生效，只有 `FF_*` 环境覆盖在起作用 |

非缺陷、但容易被误读的三处：

- `.env` 里的 `DATABASE_URL`（`localhost:5432`）对容器无效：compose 在 `docker-compose.selfhost.yml:67` 用 `POSTGRES_*` 重新拼 `postgres:5432`，容器内实测就是后者。这份 `.env` 值是给宿主侧 CLI/工具用的，改密码时必须两处同步（`Makefile:137` 的 sed 就是干这个的）。
- `MULTICA_IMAGE_TAG=v0.11.0` 对这三个服务是惰性的：build overlay 把镜像名固定成 `*:dev`；只有回到 `make selfhost`（拉官方镜像）时才起作用。
- 根目录 `docker-compose.yml`（16 行）**不是遗留文件——此处更正 §2 与 §6 的原判断**。它是 `2c28c4cba refactor(dev): share postgres across main and worktrees` 有意引入的 dev 共享 postgres，被三处依赖：`scripts/ensure-postgres.sh:72` 的 `docker compose up -d postgres`（不带 `-f`，靠 root 默认发现命中本文件）、`scripts/dev-env.sh:556` 的 `container_psql`（`-f "$REPO_ROOT/docker-compose.yml"`）、以及间接的 `make dev`（`scripts/dev.sh:53`）与 `make up`（`scripts/dev-env.sh:588`，仅当 5432 无人应答时才走）。删掉它 = `make dev` / `make up` 的建库路径在没装本地 psql 的机器上直接失败。
  真正的问题不是"遗留"，而是**同名同卷**：本文件与 `docker-compose.selfhost.yml` 都是 project `multica`、都挂 `pgdata` → 同一个 `multica_pgdata`，所以在本机执行 `make up`/`make dev` 会让 compose 按这 16 行规格重建**自托管的** `multica-postgres-1`（数据不丢，卷相同；但 `healthcheck`、`restart: unless-stopped` 会一并丢失，之后得用三个自托管文件再 `up -d` 恢复）。这也是 `TEAM_DEPLOY_PLAN.md:493` 已经记下的相互影响。

另外：backend 日志每 60s 一条 `WRN db pool pressure role=primary max_conns=25 total_conns=10-14 empty_acquire_delta=1-5` —— 池没打满、`avg_acquire_ms=0`，属"有压力但无排队"的观察项；若日后加服务/工作区，先调 `DATABASE_MAX_CONNS`（PG `max_connections=100`，当前活动连接 21）。

---

## 5. 与既有文档的偏差

1. `agent_state/skills/multica-selfhost-ops/SKILL.md` "Logging in without a mailbox" 一节已过期：现在 `SMTP_HOST=smtp.larksuite.com`、`SMTP_PORT=465`、`SMTP_TLS=implicit`、`SMTP_USERNAME/PASSWORD` 均已设，启动日志 `EmailService: SMTP relay smtp.larksuite.com:465 (implicit-tls) from=zhangshubin@guidefuture.com`。一旦有真实登录请求，验证码**不再**打日志（`grep -c 'verification code for'` = 0）。→ 该节应改为"SMTP 已配，验证码走邮件；仅当 SMTP_HOST 为空时才回落到日志"。
   （`MULTICA_BEST_CONFIG.md:65` 对此的判断是对的。）
2. 同一 skill 的部署命令与 `Makefile` 现状冲突：正文要求三个 `-f`，紧接着又给"`make selfhost-build`"作替代 —— 后者实际只带两个 `-f`（见 P1-1）。
3. 同一 skill 说 `./multica version` 能证明 live commit —— 实测 `commit: unknown`（见 P2-2）。

---

## 6. 建议的变更（全部待授权，未执行）

| 优先级 | 变更 | 触及的东西 |
|---|---|---|
| 1 | `Makefile` 的 `selfhost-build-start` / `selfhost-stop` 加 `-f docker-compose.lan.yml`（建议抽 `SELFHOST_FILES` 变量） | 仓库代码 |
| 2 | 决定 Apps 要不要：要则 `.env` 加 `MULTICA_APPS_SECRET_KEY` **且** compose 补一行透传；不要则关 `FF_COMPOSIO_MCP_APPS` | `.env` + `docker-compose.lan.yml` + backend 重建 |
| 3 | 决定 Plugins 要不要：要则设 `MULTICA_PUBLIC_URL=http://192.168.21.226`（+ plugin secret）；不要则 `FF_PLUGINS_V1=false` | `.env` + backend 重建 |
| 4 | 重启 `multica-edge-1` 修复 Caddyfile 挂载（纯重启，配置内容不变） | 运行中的容器 |
| 5 | 构建参数带 `COMMIT`/`VERSION`/`DATE`，下次重建即可自证版本 | `Makefile` / 构建命令 |
| 6 | 清理 17 个绑在 offline runtime 的 agent | 数据库（写操作） |
| 7 | 前端/edge 补 healthcheck；`REDIS_URL` 改服务名 | 仓库代码 |
| 7b | 根 `docker-compose.yml` 与自托管栈同名同卷：**不要删**（dev 依赖），改成 `ensure-postgres.sh` 显式 `-f`（或把文件改名成 `docker-compose.dev-postgres.yml` 并同步 5 处调用） | 仓库代码（`scripts/`） |

未验证项：邮件投递端到端（需要真发一封，属外部副作用）；飞书消息主流程（只在日志层面看到 union_id 缺失）。

---

## 7. 已执行的变更（2026-11-23，授权后）

### 7.1 `Makefile`（第 1 项）

- 新增两个变量（`COMPOSE` 之后）：

  ```make
  SELFHOST_LOCAL_FILES := -f docker-compose.selfhost.yml -f docker-compose.lan.yml
  SELFHOST_BUILD_FILES := $(SELFHOST_LOCAL_FILES) -f docker-compose.selfhost.build.yml
  ```

  并注明：lan 覆盖是 redis/edge、`RATE_LIMIT_*`/`FF_*`/`COMPOSIO_API_KEY` 透传、backend healthcheck 与日志轮转的唯一来源；`selfhost-start`（官方镜像路径）**故意**保持单文件，避免给上游部署顺带打开 80 端口的 LAN 入口。
- `selfhost-build-start`：`$(COMPOSE) $(SELFHOST_BUILD_FILES) up -d --build`
- `selfhost-stop`：`$(COMPOSE) $(SELFHOST_LOCAL_FILES) down`（这样 edge/redis 不会被留成孤儿）

验证：`make -n` 展开为

```
docker compose -f docker-compose.selfhost.yml -f docker-compose.lan.yml -f docker-compose.selfhost.build.yml up -d --build
docker compose -f docker-compose.selfhost.yml -f docker-compose.lan.yml down
docker compose -f docker-compose.selfhost.yml up -d          # make selfhost，未变
```

文件顺序（lan 在 build 之前）与原来的 `base,build,lan` 解析结果**逐字段完全相同**（`docker compose config --format json` 全等比较：6 个服务的 env/image/healthcheck/logging、顶层 volumes 均一致）——两个文件之间没有重叠键。

### 7.2 `scripts/selfhost-config.test.sh`（防复发）

- stub 现在记录每次 `up` / `down` 收到的 `-f` 集合（`compose_files=`）。
- 抛出的临时 checkout 里补进 `docker-compose.lan.yml`。
- 新增 `require_compose_files` 断言：`make selfhost-build` 必须带三文件、`make selfhost-stop` 必须带 base+lan。
- 验证：正常状态 `self-host env derivation ok`（exit 0）；把 Makefile 临时退回旧的二文件命令后，脚本以 exit 1 失败并打印
  `[selfhost-build] compose was invoked without -f docker-compose.lan.yml` —— 断言确实能抓住这类回归（随后已还原）。

### 7.3 skill `multica-selfhost-ops`

- "Deploy local code" 段落改写：说明 Makefile 已修、`make selfhost` 为何仍是单文件、以及测试脚本会守住这条。
- "Logging in without a mailbox" 改为 "Logging in: codes arrive by email"：SMTP 已配（`smtp.larksuite.com:465` implicit），验证码不再打日志；仅 `SMTP_HOST` 为空时才回落。
- 删掉"`./multica version` 能证明 live commit"的说法，改为：它只会打印 `commit: unknown`，判断 live 代码要比镜像 `Created` 与 `git log -1`。

### 7.4 未执行（仍待决定）

第 2/3/4/5/6/7 项未动：Apps 与 Plugins 要"开全"还是"关掉"需要产品决定；重启 edge、清离线 runtime、补 healthcheck、改 `REDIS_URL`、删遗留 compose 各自是一次独立变更。

### 7.5 审计期间观察到的外部动作

15:58–15:59 有一次 **三文件**的 `up -d --build`（`multica-collab:dev` 15:58:12、`multica-backend:dev` 15:58:34、`multica-web:dev` 15:59:24 重建，容器 15:59:27–32 重建），容器 label 记录的文件顺序是 `selfhost.yml, selfhost.build.yml, lan.yml` —— 即**文档里那条手敲命令**，不是本节的 Makefile 目标（后者现在会输出 `lan` 在 `build` 之前）。重建后 backend 仍带全部 lan 键、healthcheck 与 20m×5 日志轮转，postgres/redis/edge 未被触碰，栈健康。该动作不是本审计会话发起的（校验脚本跑在 docker stub 上，输出里的 `Frontend: http://localhost:3000` 即为证据）。

---

## 8. 第二轮执行（2026-11-23 16:20 后，合并 main 之后，授权）

### 8.1 edge 挂载修复（第 4 项）

`docker restart multica-edge-1` → 容器内 `/etc/caddy/Caddyfile` 回来（1725 B），`caddy validate` 输出 `Valid configuration`，admin API 里仍是那三条路由（`/ws`→8080 flush -1、`/auth`→8080、其余→3100），探针 `/`=200、`/api/config`=200、`/ws`=400（后端返回 `workspace_id or workspace_slug required`）、`POST /auth/send-code`=400（后端返回 `email is required`）。此后改 `Caddyfile.lan` 可直接 `caddy reload`，不必再整容器重启。

### 8.2 Apps 与 Plugins 开全（第 2、3 项，按"不留半开"处理）

判定依据：`COMPOSIO_API_KEY` 是当天 15:00 才加进 `.env`、`FF_PLUGINS_V1`/`FF_COMPOSIO_MCP_APPS` 由 `docker-compose.lan.yml` 主动打开，意图明确是"要开"，缺的只是配套键。

| 变更 | 位置 | 说明 |
|---|---|---|
| `MULTICA_PUBLIC_URL=http://192.168.21.226` | `.env:92`（原为空） | 补齐插件 hook 的 `callback_url` 基址；同时把 Composio 回调地址从"回落到 `MULTICA_APP_URL`"变成显式声明 |
| `MULTICA_APPS_SECRET_KEY=<openssl rand -base64 32>` | `.env` 末尾新增 | `secretbox.LoadKey` 要求 base64 且解码为 32 字节（`server/internal/util/secretbox/secretbox.go:94-106`，已验证解码 32 字节）。值未写入任何报告或聊天 |
| `MULTICA_APPS_SECRET_KEY: ${MULTICA_APPS_SECRET_KEY:-}` | `docker-compose.lan.yml` backend environment（`COMPOSIO_API_KEY` 之后） | 上游三个 compose 都不透传这个键，只写 `.env` 进不了容器 |

执行：`.env` 先备份为 `.env.bak-1795422265`，然后 `docker compose -f selfhost -f lan -f build up -d backend` **只重建 backend**（config-hash 与文件一致，其它五个服务未动）。

验证：

```
MULTICA_APPS_SECRET_KEY 长度=44（base64 of 32B）   MULTICA_PUBLIC_URL=http://192.168.21.226
"connected apps: remote MCP apps disabled" 出现 0 次   ← 之前每次启动 1 次
"hook callbacks will carry no callback_url" 出现 0 次 ← 之前每次启动 1 次
ERR 行 0 次；/healthz {"db":"ok","migrations":"ok"}；backend config-hash 与文件一致
```

副作用与限制（未解决，需外部条件）：`MULTICA_PUBLIC_URL` 同时是 Composio/插件回调的基址，而它是 LAN 地址 `192.168.21.226`——Composio 云端 OAuth 回调、或部署在公网上的插件 hook 服务器都无法拨通这个地址。要用这类"外部服务主动回调"的能力，得先有公网可达域名（或隧道），那属于下一阶段。

### 8.3 清理离线 runtime 绑定（第 6 项）

重绑前快照存于会话 scratchpad `rebind_before.txt`（17 行：agent_id / workspace / name / provider / 旧 runtime_id）。只做**重绑**，不删陈旧 `agent_runtime` 行。

```sql
WITH target AS (
  SELECT a.id AS agent_id, rr.id AS new_runtime
  FROM agent a
  JOIN agent_runtime cur ON cur.id = a.runtime_id
  JOIN agent_runtime rr ON rr.id = (
    SELECT r2.id FROM agent_runtime r2
    WHERE r2.workspace_id = a.workspace_id AND r2.provider = cur.provider
      AND r2.status = 'online' ORDER BY r2.id LIMIT 1)
  WHERE cur.status <> 'online')
UPDATE agent SET runtime_id = target.new_runtime, updated_at = now()
FROM target WHERE agent.id = target.agent_id;
-- UPDATE 9
```

结果：`claude` 6 个、`codex` 3 个成功重绑到同工作区同 provider 的在线 runtime；agent 总数仍 29。剩余 8 个（`cursor` 6、`dsh` 2）**无法重绑**——这两个 provider 在本机没有任何在线 runtime（daemon 只注册了 claude / codex / kimi / omp / opencode / reasonix），要么装并登录对应 CLI，要么把这些 agent 改成其它 provider。

### 8.4 回滚方式

| 变更 | 回滚 |
|---|---|
| `.env` | `cp .env.bak-1795422265 .env` 后重建 backend |
| compose 透传 | 删掉 `docker-compose.lan.yml` 里 `MULTICA_APPS_SECRET_KEY` 那 6 行 |
| agent 重绑 | 按 `rebind_before.txt` 的旧 `runtime_id` 逐行回写 |

### 8.5 仍待决定

第 5 项（构建参数带 `COMMIT`/`VERSION`/`DATE`，让 `./multica version` 能自证版本）、第 7 项（frontend/edge 补 healthcheck、`REDIS_URL` 改服务名、删根目录遗留 `docker-compose.yml`）、以及 8.3 之外的 `cursor`/`dsh` agent 处置、`MULTICA_PLUGIN_SECRET_KEY`（HTML surface 隔离，当前未启用）。

---

## 9. 第三轮执行（2026-11-23 16:40 后，部署模板同步，授权）

8.2 只在**本机** `.env` 里补了 `MULTICA_APPS_SECRET_KEY`。这一节把它带到 `deploy/prod/` 模板，并修掉一路上暴露的模板 bug。所有改动仍只在工作区，未提交。

### 9.1 `env.template` 增补该键

`deploy/prod/env.template:105`，紧跟 `COMPOSIO_API_KEY`，带 6 行注释说明三件事：必须是 32 字节 base64、缺它时 Apps 只打一行日志就静默半开、**换机器要原样携带不可重生成**（库里已存的 App OAuth token 用它加密，重建等于全部要重新授权）。

| | 键数 |
|---|---|
| `HEAD:deploy/prod/env.template` | 106 |
| 工作区（新增 `MULTICA_APPS_SECRET_KEY`） | 107 |

（`README.md` 此前写的是 102，本身已陈旧 4 个键；本次按实测改成 107。）

### 9.2 模板 bug：组合值里的 marker 让所有渲染中止

`f2f4b7817`（`feat(deploy): carry composio key + ws-origin allowlist…`）给模板加了

```
CORS_ALLOWED_ORIGINS=@URL@,http://localhost:3100,http://127.0.0.1:3100
```

而 `bootstrap.sh` 的渲染循环只处理**整值**就是 marker 的情况（`@SECRET:NAME@`、`@URL@`、`@DBURL@` 各一个 `case` 分支）。这一行不匹配任何分支，`@URL@` 原样留下，随后被 "unresolved markers" 守卫拦下——`--dry-run`、`--render-only`、正式 bootstrap **全部**当场 exit，即该提交之后这条路径一直是坏的，只是没人再跑过。

修法（`deploy/prod/bootstrap.sh:195-203`）：在 `case "$value"` 之后加三行就地替换

```bash
value="${value//@URL@/$APP_URL}"
value="${value//@WS@/$WS_URL}"
value="${value//@CIDR@/$CIDR}"
```

`@SECRET:` 与 `@DBURL@` 故意仍只支持整值——组合值里的密钥没人标记过，不该被静默替换进去。

验证：

```
bash -n deploy/prod/bootstrap.sh                                     → OK
./deploy/prod/bootstrap.sh --dry-run --host 192.168.21.226           → exit 0
  渲染出的赋值行 107 条，值里残留 @URL@/@WS@/@CIDR@/@SECRET:/@DBURL@ = 0 处
  CORS_ALLOWED_ORIGINS=http://192.168.21.226,http://localhost:3100,http://127.0.0.1:3100
```

（模板里另有 5 行**注释**提到 marker 名字，用整文件 grep 会命中它们——统计残留时必须先剔掉 `^#` 行，否则会误判成"有残留"。）

### 9.3 密钥泄漏与轮换（事故记录）

首次验证 dry-run 时，我为了看 key 是否渲染正确，用 `grep '^MULTICA_APPS_SECRET_KEY='` 把**明文**打进了会话——而 `bootstrap.sh --dry-run` 的输出是整个渲染后的 `.env`，含全部密钥。

影响面：`remote_app_connection` 表 **0 行**（该实例从未产生过 App OAuth token），所以泄漏的密钥背后没有可用数据；但该密钥是 secretbox 主密钥，一旦将来存了 token 就等于可解密，因此按"已泄漏"处理：

1. 重新 `openssl rand -base64 32` 生成，写入本机 `.env`（未留备份——旧值不应再落盘）；
2. 重跑 `./deploy/prod/bootstrap.sh --extract-secrets`，`~/.multica-secrets/secrets.env` 同步为 25 个键；
3. 只重建 backend。

复核：

```
.env 与 secrets.env 中该键 sha256 前 12 位 = e61ef97ad827（一致），长度 44
三个 .env.bak-* 均不含该键（备份都早于 8.2）→ 旧值只存在于本会话记录
remote_app_connection = 0 行
"connected apps: remote MCP apps disabled" 当前启动 0 次
/healthz {"status":"ok","checks":{"db":"ok","migrations":"ok"}}
```

教训（已写进 skill）：`--dry-run` 等于把 `.env` 全文打到 stdout，之后任何 `grep` 都必须 `-c` 计数或 `sed 's/=.*/=<redacted>/'`，不能打印匹配行。

### 9.4 `README.md` 计数与说明修正

- `env.template` 行：`102 个键` → `107 个键`，并注明 marker **可嵌在组合值里**（`@URL@,http://localhost:3100`）。
- `--extract-secrets` 行：`24 个键` → `25 个键`（实测 `grep -cE '^[A-Za-z0-9_]+=' ~/.multica-secrets/secrets.env`）。

### 9.5 回滚方式

| 变更 | 回滚 |
|---|---|
| `env.template` / `bootstrap.sh` / `README.md` | `git checkout -- deploy/prod/` |
| `.env`（回到 8.2 之前） | `cp .env.bak-1795422265 .env` 后重建 backend（会同时丢掉 `MULTICA_PUBLIC_URL` 与该密钥） |
| 轮换本身 | 不可回滚，也不需要——旧值不应恢复；库内 0 行不受影响 |

### 9.6 本轮仍未做

`deploy/prod/` 的改动未提交（工作区里 `M Makefile`、`M deploy/prod/*`、`M docker-compose.lan.yml`、`M scripts/selfhost-config.test.sh` 都还是未提交状态）；第 5、7 项与 `cursor`/`dsh` 处置同 8.5。

---

## 10. 第四轮执行（2026-11-23，根目录 compose 文件改名，授权 A 方案）

### 10.1 为什么不是删

§4 已更正：根 `docker-compose.yml` 不是遗留文件，是 dev 共享 postgres，被 `scripts/ensure-postgres.sh`（4 处裸 `docker compose`）、`scripts/drop-database.sh:72`、`scripts/dev-env.sh:556`、`Makefile` 的 `db-up`/`db-down`/`db-reset` 依赖，并由 `2c28c4cba` 有意引入。删它 = `make dev` 当场失败。因此改为**改名 + 全部显式 `-f`**（A 方案）：达成"根目录不再有默认 compose 文件"的目的，行为不变。

### 10.2 变更清单

| 文件 | 变更 |
|---|---|
| `docker-compose.yml` → `docker-compose.dev-postgres.yml` | `git mv`；文件头加 7 行注释说明为什么**不能**叫 `docker-compose.yml`（同项目名 `multica`、同卷 `pgdata`，裸 `docker compose` 会按这 16 行重建自托管的 `multica-postgres-1`） |
| `Makefile` | 新增 `DEV_COMPOSE_FILE := docker-compose.dev-postgres.yml` + 注释；`db-up` / `db-down` / `db-reset` 三处加 `-f $(DEV_COMPOSE_FILE)` |
| `scripts/ensure-postgres.sh` | 新增 `SCRIPT_DIR` / `COMPOSE_FILE`（相对脚本自身解析，任何调用方式都对）；4 处 `docker compose` 加 `-f "$COMPOSE_FILE"` |
| `scripts/drop-database.sh` | `dropdb` 那处加 `-f "$root_dir/docker-compose.dev-postgres.yml"` |
| `scripts/dev-env.sh` | `container_psql` 的路径改成新文件名 |
| `scripts/worktree-db.test.sh` | 两处断言（`multica_feature_123` / `multica_worktree_456`）期望值补上 `-f <root>/docker-compose.dev-postgres.yml` |
| `SELF_HOSTING_ADVANCED.md:544` | 手写安装提示里的 `docker compose up -d postgres` 补上 `-f docker-compose.dev-postgres.yml` |
| `TEAM_DEPLOY_PLAN.md` | 在"裸 `docker compose` 调用"那段加一行 2026-11-23 更新，说明调用方已全部显式 `-f`、根目录不再有默认文件 |

### 10.3 验证（未启动/未重建任何容器）

```
docker compose -f docker-compose.dev-postgres.yml config --services  → postgres
docker compose config --services（在根目录，裸调用）                  → no configuration file provided: not found
make -n db-up    → docker compose -f docker-compose.dev-postgres.yml up -d postgres
make -n db-down  → docker compose -f docker-compose.dev-postgres.yml down
make -n db-reset → bash scripts/ensure-postgres.sh ".env" + docker compose -f docker-compose.dev-postgres.yml exec -T postgres psql …
bash -n scripts/ensure-postgres.sh scripts/dev-env.sh scripts/drop-database.sh   → OK
bash scripts/worktree-db.test.sh                                  → worktree database cleanup tests passed
node scripts/ci-scope.test.mjs                                    → fail 0
路径解析（cwd=/tmp、相对路径、绝对路径三种调用方式）              → 都解析到 <repo>/docker-compose.dev-postgres.yml
```

`ensure-postgres.sh` / `make db-up` 本身**没有实跑**：它们会对 project `multica` 执行 `up -d postgres`，即重建自托管的 `multica-postgres-1`（数据不丢，但 healthcheck/restart 会丢）。路径与参数已用 `make -n`、`bash -n` 和 `docker compose config --services` 证明，不需要为此打扰运行中的栈。

### 10.4 遗留风险（未处理，需另一项决定）

改名只消除了"根目录默认文件被裸调用命中"，**没有**拆开项目名：dev 与自托管仍是 project `multica`、共用 `multica_pgdata`。所以在本机：

- `make db-up` 会以 16 行的规格重建自托管的 `multica-postgres-1`；
- `make db-down` 会把该容器**连同自托管栈的 postgres** 一起停掉（`down` 按服务名 `postgres` 走）。

彻底解耦要换项目名（`name: multica-dev`）或迁移卷，属 §6 的 B 方案/第 9 项，本次按你的选择没做。

### 10.5 回滚

```bash
git mv docker-compose.dev-postgres.yml docker-compose.yml
git checkout -- Makefile scripts/ensure-postgres.sh scripts/drop-database.sh \
  scripts/dev-env.sh scripts/worktree-db.test.sh SELF_HOSTING_ADVANCED.md TEAM_DEPLOY_PLAN.md
```
（`git checkout -- Makefile` 会连带回退本轮的 `SELFHOST_LOCAL_FILES` 改动——要单独保留时用 `git restore -p`。）

---

## 11. 第五轮执行（2026-11-23 17:00 前后，第 7 项：healthcheck + REDIS_URL，授权）

### 11.1 变更（只动 `docker-compose.lan.yml`）

| 位置 | 变更 |
|---|---|
| `frontend` | 新增 healthcheck：`wget -q -O /dev/null http://127.0.0.1:3000/`，30s 间隔、`start_period 30s` |
| `edge` | 新增 healthcheck：探 Caddy admin API `http://127.0.0.1:2019/config/`，`start_period 10s`。**不探 `/`**——那条路会穿过 Caddy 打到 frontend，frontend 一挂会把 edge 判死 |
| `backend` `environment` | 新增 `REDIS_URL: redis://redis:6379/0`（`environment` 优先级高于 `.env` 插值，容器内不再用 `host.docker.internal`） |
| `backend` `depends_on` | 新增 `redis: {condition: service_healthy}`；与 base 的 `postgres` 那条**合并**（实测 `config` 里是 `deps=['postgres','redis']`） |
| 文件头注释 | 第 2 条从"backend healthcheck"扩成三个服务；新增第 3 条说明 redis 直连；顺手改掉过期的"唯一一份未跟踪的本地覆盖"（该文件 2026-11-19 起已进仓库） |

### 11.2 执行与偏差

`docker compose -f selfhost -f build -f lan up -d backend frontend edge`，耗时 **4.8 s**，未重编译镜像（纯配置层）。

**偏差**：上一轮我说"只重建 backend 和 edge"，实际把 **frontend 也重建了**——healthcheck 属于容器配置，不重建容器就不会生效，否则新加的 frontend 探针只是一行等下次再说的 YAML。代价是前端约 4–5 秒不可用（`up -d` 一次性完成，没有叠加）。

### 11.3 验证

```
docker compose ps                      → backend / frontend / edge 全部 (healthy)，failing streak 0
                                         postgres / redis 仍未动（Up 12 days），collab Up（未重建）
探针记录（docker inspect .State.Health）→ 三个服务最近一次 exit=0
容器内 REDIS_URL                        → redis://redis:6379/0
redis client list                      → 后端连接来源 192.168.148.4:xxxxx → 192.168.148.3:6379（同网络直连）
                                         改前是经 0.250.250.254 网关绕宿主回环
backend 日志                            → realtime: Redis relay enabled mode=sharded；ERR/panic 0；
                                         "rate limiting disabled" 0 次；redis 相关错误 0 行
入口探针（当前 LAN IP）                  → / 200、/api/config 200、/ws 400、POST /auth/send-code 400（都是预期的业务级响应）
config-hash                             → 六个容器 label 与 `config --hash='*'` 逐个一致
```

### 11.4 顺带发现：本机 LAN 地址已经变了

`ipconfig`/`ifconfig` 显示本机现在是 **192.168.21.53**，而 `.env` 里三个键仍写着 **192.168.21.226**：

| 键 | 值 | 后果 |
|---|---|---|
| `MULTICA_APP_URL`（83） | `http://192.168.21.226` | 邀请链接等以此为基址 → 指向一个不存在的主机 |
| `MULTICA_PUBLIC_URL`（92） | `http://192.168.21.226` | 插件 hook 的 `callback_url` / Composio 回调基址同样失效 |
| `CORS_ALLOWED_ORIGINS`（399） | `http://192.168.21.226,…` | 从新 IP 访问时 Origin 不在白名单（同源代理下未必触发，但白名单是错的） |

这也解释了为什么拿 `192.168.21.226` 去探边会得到 `000`（连接被拒）——不是本次改动引入的问题。**未改这三键**（要改 `.env` 再重建 backend，属另一项授权）。另注意 shell 里有 `HTTP_PROXY=http://127.0.0.1:7897`，探本机/IP 一律要 `curl --noproxy '*'`，否则看起来像服务挂了。

### 11.5 回滚与遗留

```bash
git checkout -- docker-compose.lan.yml
docker compose -f docker-compose.selfhost.yml -f docker-compose.selfhost.build.yml -f docker-compose.lan.yml up -d backend frontend edge
```
`collab` 仍无 healthcheck（本次范围外）；`.env` 的 `REDIS_URL` 保留 `host.docker.internal`，只服务宿主侧工具。

---

## 12. 代码回退与恢复（2026-11-23）

按用户要求，曾把 13 个文件的改动 `git checkout` 回 HEAD `68979cbb3`（运行时修复保留）；随后用户决定不回退，改动已按本次会话记录**重建**。

重建方式与保真度：

- 未提交的改动无法从 git 找回：无 stash、无 APFS 本地快照，`git fsck` 扫 401 个悬空 blob 特征匹配 0 命中。因此按会话里逐条 `edit_file` 的原文与 `git diff` 输出重新落盘。
- 强证据：`docker-compose.lan.yml` 重建后，六个服务的 `config --hash` 与**仍在运行**的容器 label 逐个一致（backend `620a7c06…`、edge `ca7aeb5f…`、frontend `8a8d7dee…` …）——说明这份文件与产生当前容器的版本逐字节相同。
- **一处不是逐字节还原**：`scripts/selfhost-config.test.sh` 原为 +51 行，重建后 +33 行。结构相同（临时 checkout 补 `docker-compose.lan.yml`、docker stub 记录 `-f` 文件集、新增 `require_compose_files` 断言 `selfhost-build` 与 `selfhost-stop`），措辞与拆行不同。负向验证通过：把 `selfhost-stop` 退回单文件形式后测试报 `[selfhost-stop] compose was invoked without -f docker-compose.lan.yml` 并 exit 1。

重建后验证（全部通过）：

```
bash -n                 6 个改动脚本 OK
selfhost-config.test.sh  PASS（含新的文件集断言）
worktree-db.test.sh      passed
check.test.sh            PASS
dev-env.test.sh          ✓ registry behaviour verified
make -n db-up/db-down/db-reset   均带 -f docker-compose.dev-postgres.yml
根目录裸 docker compose          no configuration file provided（默认文件不存在）
deploy/prod/bootstrap.sh --dry-run --host 192.168.21.53
                         107 键、值里残留 marker 0、CORS 跟随主机地址
```

过程中修掉一个自己引入的 bug：stub 里用 `${files[*]}` 记录文件集，在 bash 3.2 + `set -u` 下空数组会报 unbound variable，让 `docker compose version --short` 直接失败（守卫于是报"compose not found"）。改用 `${files[*]:-}`。

## 13. 观测与外发通道盘点（2026-11-23，只读调查，未执行任何变更）

问题：「还有其他的配置吗？比如往外发送日志」。答案：本分支具备的"往外发"能力只有三个，**三个当前全关**；日志本身根本没有外发实现。

### 13.1 代码里真实存在的观测类开关

`grep -rhoE 'os\.Getenv\("[A-Z_]+"\)' server/ --include=*.go` 去重后，与本主题相关的就这些：

| 变量 | 读取位置 | 语义 | 本机容器内 |
|---|---|---|---|
| `POSTHOG_API_KEY` / `POSTHOG_HOST` | `server/internal/analytics/client.go:67-80` | 产品分析；key 空 → `NoopClient{}` | unset |
| `ANALYTICS_DISABLED` / `ANALYTICS_ENVIRONMENT` | 同上 `:89` + `EnvironmentFromEnv` | 强制 noop / 环境打标 | unset |
| `DO_NOT_TRACK` | `server/internal/selfhosttelemetry/config.go:18` | `1`/`true` 关第一方遥测 | `1` |
| `METRICS_ADDR` | `server/internal/metrics/config.go:14` | Prometheus 独立 listener 地址 | 空 |
| `LOG_LEVEL` | `server/internal/logger/logger.go:31,44` | debug/info/warn/error，默认 debug | unset → debug |
| `MAINTENANCE_PORT` | `server/internal/maintenance/http.go` | 本机维护 API（DB 状态） | 空 |
| `REALTIME_METRICS_TOKEN` | realtime 指标鉴权 | 鉴权用，不涉及外发 | 空 |

**没有** OTEL/OTLP、Sentry、Loki、Fluentd、syslog、Datadog 的任何支持：`grep -riE 'go.opentelemetry|getsentry|sentry-go|loki|datadog' --include=go.mod --include=package.json` 全仓 0 命中（只误中 node_modules 里 shiki 的语言包）。

### 13.2 PostHog：模板里有，compose 不注入 → 永远走 noop

- `server/cmd/server/main.go:608` `analytics.NewFromEnv()`；`server/internal/handler/config.go:170-171` 把 key/host 经 `/api/config` 交给前端（前端变量 `NEXT_PUBLIC_POSTHOG_KEY`、`GOOGLE_ANALYTICS_ID` 本机均为空）。
- `deploy/prod/env.template:121-124` 确实渲染 `POSTHOG_API_KEY=@SECRET:POSTHOG_API_KEY@`、`POSTHOG_HOST`、`ANALYTICS_ENVIRONMENT`、`ANALYTICS_DISABLED`。
- 但 `docker-compose.selfhost.yml` 的 backend `environment:`（第 68 行起）没有这几个键，且**整个文件 `env_file:` 出现 0 次**。compose 只注入 `environment:` 显式列出的变量 —— 渲染进 `.env` 也只是躺着。
- 本机 `.env` **有**这几个键但值为空：`POSTHOG_API_KEY=`、`ANALYTICS_DISABLED=`、`ANALYTICS_ENVIRONMENT=`（注意：先前用 `grep -oE '^[A-Z0-9_]*(POSTHOG|…)=` 判定"键不存在"是错的 —— 该正则要求匹配词紧贴 `=`，对 `POSTHOG_API_KEY=` 不成立）。所以是**双重缺口**：值为空 + compose 不透传，两层都要补才生效。容器内 `printenv | grep POSTHOG` 仍为空。
- 日志实锤 `09:02:54.241 INF analytics: POSTHOG_API_KEY not set, using noop client`。
- 对 §4「死配置」措辞的修正：机制不是"无人读取"，而是**读取有、喂不进去**。要启用只需在 compose 的 backend `environment:` 补 4 行透传；给 backend 加 `env_file: .env` 也能通，但会把 `.env` 全部百余键灌进容器，不建议。

### 13.3 第一方遥测：端点不可配，已由 DO_NOT_TRACK 关闭

`selfhosttelemetry/config.go:9-11` 注释明写 *"Endpoint selection is deliberately absent: self-host telemetry can only be sent to Multica's first-party collector compiled into the client"*；文档给出地址 `https://telemetry.multica.ai/v1/telemetry/events`（`apps/docs/content/docs/environment-variables.mdx:430`），每日一条部署级快照（版本、分桶人/agent 数、聚合运行数，不含身份与内容）。`DO_NOT_TRACK` 经 `docker-compose.selfhost.yml:126` 透传，本机 `=1`，日志 `09:02:54.234 INF self-host telemetry disabled via DO_NOT_TRACK`。**想改成发我自己的 collector 没有配置项**，只能改代码。

### 13.4 Prometheus 指标：可启，但容器化下要选对绑定地址

`main.go:624` 读 `METRICS_ADDR`，非空才 `metricsServer = NewServer(addr, …)`（`:654`）并在 `:891` 打 `metrics server starting`；handler 只挂 `/metrics`（`internal/metrics/server.go:11-18`，`EnableOpenMetrics`）。当前 unset → 未启动（日志无该行）。两个约束要注意：

1. `main.go:655-658`：地址**不是回环**时打一条 `WRN metrics listener is not loopback-only; restrict access with private networking, allowlists, or proxy auth` —— 这是产品自己的提醒，不是错误。
2. backend 的 `ports:` 只发布 `127.0.0.1:8080:8080`，`METRICS_ADDR` 在容器内绑 `127.0.0.1:9090` 宿主**抓不到**；必须绑 `0.0.0.0:9090` 并**另外加端口映射**（例如 `127.0.0.1:9090:9090`），或干脆 `docker exec` 进容器 `wget -qO- 127.0.0.1:9090/metrics`。
3. 主 API 刻意不暴露诊断端点：`server/cmd/server/metrics_test.go:14` 断言 `/metrics`、`/debug/pprof/`、`/debug/pprof/heap` 在主路由上必须是 404。

### 13.5 pprof：永远开着，但容器里够不着（本轮新发现）

`internal/profiling/server.go:9` `const Addr = "127.0.0.1:6060"`，硬编码、无环境变量、无开关；`main.go:724` 无条件 `profiling.NewServer()` 并在 `:908` 打 `pprof server starting addr=127.0.0.1:6060`（本机日志已见）。因为绑在容器回环且 `docker port` 只有 `8080`，宿主拿不到。取法：`docker exec multica-backend-1 wget -qO- http://127.0.0.1:6060/debug/pprof/heap`（镜像内 `/usr/bin/wget` 存在，无 curl）。想从宿主直连只能改代码或加 sidecar。

### 13.6 日志：只有本地文件，没有外发路径

`internal/logger/logger.go` 用 `tint` 写 **stderr**（`Init`/`NewLogger`），人类可读文本、非 JSON，`LOG_LEVEL` 控制级别，默认 debug；**没有 JSON handler、没有 OTLP/syslog 输出选项**。容器侧由 `docker-compose.lan.yml:27-31` 的 `x-logging`（`json-file`，`max-size: 20m`、`max-file: 5`）落盘到宿主 `/var/lib/docker/containers/*/*-json.log`，此后不再流转。

### 13.7 若要把日志送出去：三条路，成本递增

| 方案 | 改哪里 | 代价 |
|---|---|---|
| A. 换 driver（syslog/gelf/fluentd） | `docker-compose.lan.yml:27-31` 的 `x-logging` 锚改成 `driver: syslog` + `options.syslog-address` | 改一个锚即可，但 **`docker logs` 立即失效**，本地 `docker logs multica-backend-1` 再也看不到东西，排查成本立刻上升 |
| B. 旁路采集（推荐） | 新增一个 sidecar（Grafana Alloy / Promtail / Vector），只读挂载 `/var/lib/docker/containers:ro` 发送 | 不碰现有容器，`docker logs` 保留；代价是多一个容器与一份配置 |
| C. 先开指标 | 只加 `METRICS_ADDR` + 端口映射，Prometheus remote-write 出去 | 不涉及日志、无副作用，能先拿到请求/队列/DB 的量化视图；日志外发留到真有需要时 |

现成可利用的运维脚本只有 `ops/run-backup.sh`（每日 `pg_dump -Fc` + 附件卷 tar + `.env`，参数走 `BACKUP_DIR`/`KEEP`，原子 mv + 轮转）—— 那是备份，不是日志外发。

## 14. 未配置项全盘点（2026-11-23，只读）

口径：`deploy/prod/env.template` 有 107 个键，本机 `.env` 有 106 个键、其中 **55 个值为空**；模板有而 `.env` 完全没有的只有 1 个（`RATE_LIMIT_TRUSTED_PROXIES`）。所以"没配"分四种，只有第一种会咬人。

### 14.1 A 级：真会咬人 —— 反向代理这条线的两个变量

| 键 | 本机值 | 实际后果 | 证据 |
|---|---|---|---|
| `MULTICA_TRUSTED_PROXIES` | 空（在 `.env` 里，值为空） | 后端"谁的 IP 都不信"，`clientIPForRateLimit` 一律用 `r.RemoteAddr`。**但本机补上它也不改变结果**：OrbStack 的宿主端口发布在更上游就把客户端源地址抹成 VM 网关（`Caddyfile.lan` 与 `docker-compose.lan.yml` 的注释里各有 2026-11-18 的实测记录），Caddy 生成的 `X-Forwarded-For` 本身就是网关，落在可信网段内 → 取值仍是同一个键。真正受此变量控制的只有两处：autopilot webhook 的两级限流（绝对上限 + 只统计"凭证错误"的共享桶，`autopilot_webhook.go:358`）与 cloud billing（自托管 `MULTICA_CLOUD_URL` 空，走不到，`cloud_billing.go:649`）。realtime 的 `X-Forwarded-Host` 也永不采信，但 Caddy 原样透传 Host，无碍 | `server/internal/handler/autopilot_webhook.go:1185-1195`、`handler.go:118-125`、`router.go:192-215`、`internal/realtime/hub.go:86-108`、`Caddyfile.lan` 第 10-16 行、`docker-compose.lan.yml` 第 88-96 行 |
| `RATE_LIMIT_TRUSTED_PROXIES` | `.env` 无此键 → 实际值来自 `docker-compose.lan.yml:111` 的硬编码 `192.168.148.0/24` | 它让认证/邀请限流**读** `X-Forwarded-For`，本机读到的值恒为 OrbStack 的 VM 网关（见上一行）→ 实际仍是"全团队一个桶"，这正是 `Caddyfile.lan` 注释里"阈值维持 30/120、迁移 Linux 主机后改回 5/20"的由来，属**已知并已按最坏情况调参**，不是未察觉的缺口。风险只在"换主机后这条硬编码网段悄悄不匹配"，那时会退回 RemoteAddr 口径，同样是一个桶 —— 行为不变，不必急改 | `docker-compose.lan.yml:111-113`（`RATE_LIMIT_AUTH=30`、`RATE_LIMIT_AUTH_VERIFY=120` 同样来自该处）、`Caddyfile.lan:10-16` |

建议（结论：**当前不必改**；只有在迁到 Linux 主机、源地址不再被 NAT 抹掉时才值得写）：

```
MULTICA_TRUSTED_PROXIES=<docker network inspect multica_default -f '{{(index .IPAM.Config 0).Subnet}}'>
RATE_LIMIT_TRUSTED_PROXIES=<同上>
```

原因：本机位于 OrbStack（macOS），宿主端口发布把源地址抹成 VM 网关，`X-Forwarded-For` 无论谁转发都等于那个网关，所以"填不填"取值相同 —— 改动只增加一处需要维护的配置，不改变任何行为。它的真实价值在 Linux 主机（iptables 保留源地址）：那时不填 `RATE_LIMIT_TRUSTED_PROXIES` 会退回 RemoteAddr，而填了才会按每人一份限流，届时把 `RATE_LIMIT_AUTH` / `RATE_LIMIT_AUTH_VERIFY` 从 30/120 调回 5/20。**本节原先把这两项列为"A 级真会咬人"是过重的判定，已按上面的实测证据更正。**

**顺带查出的新问题：`@CIDR@` 填错了槽位。** `deploy/prod/bootstrap.sh:159` 用 `HOST_IP` 算 `/24`，再经 `env.template:32`、`:134` 同时填进 `MULTICA_TRUSTED_PROXIES` 与 `RATE_LIMIT_TRUSTED_PROXIES`。但代码要求的是**紧邻后端的那个反代的网段**：`middleware/ratelimit.go:97-101` 只在 `RemoteAddr` 命中可信网段时才读 XFF，而 backend 的 RemoteAddr 永远是 docker 网段里的地址（edge `192.168.148.2` 或网关 `192.168.148.1`，实测）。dry-run 实测 `--host 192.168.21.53` 渲染出 `192.168.21.0/24`（LAN），本机 docker 网段是 `192.168.148.0/24` —— **不匹配**。这与 `env.template:134` 自己的注释（"compose 里的默认值绑死在作者当前的网段"= docker 网段）和 `TEAM_DEPLOY_PLAN.md:435`（"一并设成 Docker 网段"）互相矛盾。后果：本机因为 `.env` 没有这两个键、用 lan.yml 的 docker 网段默认值，反而歪打正着是对的；而**按脚本部署的新机器会拿到错值** —— 在 macOS 上无感（反正一桶），迁到 Linux 后本该恢复的"每人一份"会被脚本自己废掉。修法（**均未落代码**，等你定方向）。关键前提：`docker-compose.selfhost.yml:35` 有 `name: multica`，所以网络名恒为 `multica_default`（实测 `docker network inspect` 的 label 也是 `multica`），只有"首次 `up` 之前网络还不存在"这一个时序问题。

**方案 A（推荐，两阶段）**：在 `deploy/prod/bootstrap.sh` 的 `"${COMPOSE[@]}" "${up_args[@]}"`（约 272 行）之后插入一段——此时网络已存在：

```bash
subnet="$(docker network inspect multica_default \
  -f '{{(index .IPAM.Config 0).Subnet}}' 2>/dev/null || true)"
if [ -n "$subnet" ]; then
  recreated=0
  for key in MULTICA_TRUSTED_PROXIES RATE_LIMIT_TRUSTED_PROXIES; do
    current="$(grep -E "^${key}=" "$TARGET" | head -1 | cut -d= -f2-)"
    [ "$current" = "$subnet" ] && continue
    tmp3="$(mktemp)"
    awk -v k="$key" -v v="$subnet" \
      'index($0, k "=") == 1 { print k "=" v; next } { print }' "$TARGET" > "$tmp3"
    cat "$tmp3" > "$TARGET"   # 用重定向而非 mv，保住 600 权限
    rm -f "$tmp3"
    note "$key: $current -> $subnet (container network, not LAN)"
    recreated=1
  done
  [ "$recreated" -eq 1 ] && "${COMPOSE[@]}" up -d backend
fi
```

代价：首启多一次 backend 重建（几秒）；`--dry-run` 走 247 行提前退出，不受影响。

**方案 B（更省事但要人工）**：把这两个键从 `env.template` 删掉，在 `README` 写明"首启后跑 `docker network inspect multica_default` 取网段回填"，并注明 compose 默认值 `192.168.148.0/24` 只对作者机器成立（Linux 主机上 docker 网络通常是 `172.x`，同样不匹配）。省代码，但每次部署多一步人工核对。

两条都涉及仓库代码/文档，**未执行**。本机的 `.env` 没有这两个键、走 lan.yml 默认值且恰好匹配，不受影响。

### 14.2 B 级：双重缺口（值为空 + compose 不透传）

`POSTHOG_API_KEY`、`ANALYTICS_DISABLED`、`ANALYTICS_ENVIRONMENT` —— 详见 §13.2，含对"键不存在"这一错误判定的更正。

### 14.3 C 级：设计上就该空（不用动）

| 类别 | 键 |
|---|---|
| 邮件 | `RESEND_API_KEY`（已用 SMTP，见 §12 后记） |
| 对象存储 | `S3_BUCKET`、`AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_ENDPOINT_URL`、`S3_USE_PATH_STYLE`、`CLOUDFRONT_*`（附件走 `backend_uploads` 卷） |
| GitHub App | `GITHUB_APP_ID`、`GITHUB_APP_SLUG`、`GITHUB_APP_PRIVATE_KEY`、`GITHUB_WEBHOOK_SECRET` —— 与 `MULTICA_VCS_INTEGRATION_ENABLED=true` 矛盾（§5）：UI 显示 VCS 集成但 PR 镜像那侧不可用 |
| 其它集成 | `MULTICA_SLACK_SECRET_KEY`、`MULTICA_DINGTALK_SECRET_KEY`、`MULTICA_TELEGRAM_SECRET_KEY`、`MULTICA_WEIXIN_SECRET_KEY`、`MULTICA_WECOM_SECRET_KEY`、`MULTICA_WECOM_MEDIA_ALLOW_CIDRS`（WeCom 媒体地址守卫，集成关着就用不到） |
| OAuth | `GOOGLE_CLIENT_ID`、`GOOGLE_CLIENT_SECRET` |
| Plugins | `MULTICA_PLUGIN_DIR`、`MULTICA_PLUGIN_API_URL`、`MULTICA_PLUGIN_SECRET_KEY`、`MULTICA_PLUGIN_SURFACE_ORIGIN` |
| Cloud | `MULTICA_CLOUD_URL`（空 = 自托管显式，Cloud 端点返回 403 而非拨号） |
| 邀请限流 | `RATE_LIMIT_INVITATION_ACTOR_10M` / `_WORKSPACE_24H` / `_RECIPIENT_24H` 空 → `envNonNegativeInt` 保留代码默认值（`router.go:481-483`） |
| 容器内 daemon | `MULTICA_DAEMON_CONFIG`、`MULTICA_DAEMON_DEVICE_NAME`、`MULTICA_DAEMON_ID`、`MULTICA_DAEMON_SERVER_URL` —— 这些是给"在容器里跑 daemon"用的；本机 daemon 读 `~/.multica/config.json`（见 14.5） |

### 14.4 D 级：空，但当前无害

- `APP_ENV` 空 → 但容器实测 `APP_ENV=production`（compose 用 `${APP_ENV:-production}` 兜底），`isDevVerificationCode` 早已关闭；`.env` 里留空无害，不必写。
- `NEXT_PUBLIC_API_URL`、`NEXT_PUBLIC_WS_URL` 空 → 前端走同源相对路径，由 `apps/web/proxy.ts` 在运行时转发；经 edge 访问正常。只有"前端与后端分域部署"时才必须填。
- `COOKIE_DOMAIN` 空 → cookie 为 host-only，单域名部署正确。
- `SMTP_EHLO_NAME` 空 → 用默认 EHLO。
- `MULTICA_LLM_MAX_RETRIES` 空 → 代码默认值（`parseLLMMaxRetries`）。
- `MULTICA_SHUTDOWN_HOLD_DURATION`、`MULTICA_FEATURE_FLAGS_FILE`、`MULTICA_WORKSPACE_ID` 空 → 无效果或走默认。

### 14.5 另一套配置面：本机 daemon（`~/.multica/config.json`）

`multica config list` 现状：`server_url` / `app_url` = `http://localhost:3100`，`workspace_id` 已设；`device_name`、`runtime_name`、`workspaces_root`、`max_concurrent_tasks`、`poll_interval`、`ws_claim_poll_interval`、`heartbeat_interval`、`agent_timeout`、`agent_idle_watchdog`、`agent_tool_watchdog`、`codex_semantic_inactivity_timeout`、`codex_handshake_timeout`、`auto_update_check_interval` 全部 **(not set)**，`disable_auto_update` / `disable_auto_reload` = false。未设即用代码默认值，属正常；只有并发数、超时、心跳这类要按机器性能调时才需要写。

## 15. 真正"该配"的清单（2026-11-23，只读核查，未执行）

问"还有什么配置是要配的"，答案只有一组是 P0：**地址类键还停在旧 LAN IP `192.168.21.226`，而本机现在是 `192.168.21.53`**。其余全部可不配。

> **状态：本项已按用户决定关闭（2026-11-23）。** 原话「这个先这样吧，生产环境 ip 是固定的」。本机是试跑环境、地址会漂，生产地址固定，因此四个键保持旧值、不重建容器；本节保留为事实记录与上生产时的对照。本机日常访问用 `http://192.168.21.53`（经 edge 实测 200）。

### 15.1 P0（已关闭）：四个地址键与它们的实际影响

`.env` 与容器内实测（非密钥，均为 URL）：

| 键 | 当前值 | 应收敛到 |
|---|---|---|
| `FRONTEND_ORIGIN`（`.env:63`） | `http://192.168.21.226` | `http://192.168.21.53` |
| `MULTICA_APP_URL`（`.env:83`） | `http://192.168.21.226` | 同上 |
| `MULTICA_PUBLIC_URL`（`.env:92`） | `http://192.168.21.226` | 同上 |
| `CORS_ALLOWED_ORIGINS`（`.env:399`） | `http://192.168.21.226,http://localhost:3100,http://127.0.0.1:3100` | 第一项换成 `.53`，其余保留 |

影响面（实测）：
- `/api/config` 返回 `daemon_server_url` / `daemon_app_url` = `http://192.168.21.226`、`attachment_public_url` = 同值 → UI 里给同事的 daemon 安装命令、附件绝对 URL 全指向不可达地址。
- **Composio 回调也走这里**：`09:45:37 INF composio integration enabled`，而 `.env` 没有 `COMPOSIO_CALLBACK_BASE_URL` → 回落 `MULTICA_PUBLIC_URL`（`router.go:1386,1411`）→ MCP 应用授权回调打到旧地址。
- CORS 实测：`curl -H 'Origin: http://192.168.21.53' /api/config` **无 `Access-Control-Allow-Origin`**；`Origin: http://localhost:3100` 有 → 新 IP 作跨源客户端时被拒。
- 页面本身照常可用：经 edge 实测 `http://192.168.21.53/` → 200，且页面与 `/api`、`/ws` 同源（`realtime/hub.go:177` origin.Host == r.Host 直接放行），所以"打开能用、实时也在"，坏的是对外链接与回调。

代价：改 `.env` 四行后需重建 backend / frontend / edge（这些值在容器启动时读入，`.env` 改了不重建不生效）。

### 15.2 P0.5：先固定地址，否则改完还会再漂

`192.168.21.226 → .53` 已经漂过一次。给这台机在路由器上做 DHCP 保留（或静态 IP），比每次改 4 个键便宜。

### 15.3 P1（可选，收益明确但非必需）

| 项 | 现状 | 建议 | 收益 |
|---|---|---|---|
| `device_name` / `runtime_name`（`~/.multica/config.json`） | (not set) | 用 `multica config set` 起个可读名字 | UI 的 runtime 列表里能分清是哪台机器 |
| `METRICS_ADDR` | 空 | `0.0.0.0:9090` + `ports: 127.0.0.1:9090:9090` | 见 §13.4；注意非回环会打一条自提醒 |
| `max_concurrent_tasks` | (not set) | 按机器核数调 | 并发 agent 任务的吞吐 |

### 15.4 明确**不必**配

`GITHUB_APP_*`（要公网 webhook，P2 才谈）、`S3_*`/`CLOUDFRONT_*`（附件走卷）、`GOOGLE_CLIENT_*`、`MULTICA_PLUGIN_*`、`POSTHOG_*`/`ANALYTICS_*`（自托管关掉是合理默认）、`MULTICA_TRUSTED_PROXIES` + `RATE_LIMIT_TRUSTED_PROXIES`（§14.1：macOS 上填了不生效）、`RATE_LIMIT_AUTH` / `_VERIFY`（已按单桶调到 30/120）、`APP_ENV`（compose 已兜底 production）。
