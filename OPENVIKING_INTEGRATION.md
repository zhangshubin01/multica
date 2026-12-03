# OpenViking × multica 集成方案 v3（工作区按国家 · 项目队长 · 职能 agent 一份记忆）

> 2026-11-26 v3 · 依据：本仓库源码（`server/internal/handler/workspace_mcp*.go`、`server/internal/daemon/*`、
> `server/cmd/multica/cmd_{agent,workspace}*.go`、`server/migrations/315–319`）、
> OpenViking 源码（`openviking/storage/acl.py`、`openviking/storage/viking_vector_index_backend.py`）
> 与 `docs/en/concepts/11-multi-tenant.md` / `15-acl.md`，以及本机实例（v0.5.6.dev330，`auth_mode=api_key`）实测。
> 组织模型：**工作区 = 国家**；**每个项目一个专属 agent = 队长**；**公共职能 agent 跨国家共用一个身份、一份记忆**。
> 身份只有智能体一个轴：不建项目身份、不给成员（人）开身份。

---

## 0. 结论

1. **`account` = 组织（一个 multica 部署一个账号），不是国家。**
   账号是记忆的**硬边界**：`user` 只在账号内存在，key 只在账号内签发，跨账号没有任何共享机制。
   所以"同一职能 agent 用同一份记忆"只有一条路——**所有国家落在同一个 account 里**，国家降级为路径 + 组 + ACL。
2. **1 个逻辑 agent = 1 个 user = 1 把 key = 1 份记忆，跨国家、跨项目恒成立。**
   国家不是"再建一个同名 agent"，而是同一身份在不同工作区的**执行位**。
3. **multica 侧一个逻辑 agent 可以有 N 条 agent 记录（每国家一条），各自绑定本工作区的同名条目，条目里的 `headers` 是同一把 key。**
   原因：绑定强制同工作区（`workspace_mcp_api.go:428` `LockWorkspaceMcpServerForShare` 带 `WorkspaceID: agent.WorkspaceID`，注释写明"an id from another workspace would bind across the tenant boundary"），条目不能跨区复用；但"同一把 key 服务多个客户端"OpenViking 侧完全允许。
4. **`user` 按角色两类前缀**：
   - `cap-<项目>`：队长，独占本项目知识目录的写权，私域放项目工作记忆；
   - `fn-<职能>`：公共职能 agent（本方案：`fn-vitals`、`fn-anr`），私域放**职能经验**，全球一份。
5. **三级落点，别混**：
   | 落点 | 内容 | 属性 |
   |---|---|---|
   | `fn-*` 私域 memory | 职能经验（这类活怎么干、坑在哪） | 一份，跨国家跨项目复用 |
   | `cap-*` 私域 memory | 项目工作记忆（当前决策、待办、上下文） | 随队长走 |
   | `viking://resources/countries/<国家>/projects/<项目>/` | **项目真源**（结论、方案、踩坑清单） | 属于项目、可迁移、可审计、ACL 控读 |
   **项目真源必须在第三层**：队长换人、agent 重装都搬不走 memory，但搬得走 resources。
6. **记忆不是协作通道**。队长与职能 agent 之间的分工、交接、追问走 multica 的 issue / comment / squad brief；OpenViking 只负责"跨任务沉淀"。
   指望职能 agent 读到队长的私域记忆会失败——它读不到。
7. 成本：每条 agent 记录挂 1 条条目 = 27 工具 / 43 KB schema ≈ **1.1 万 tokens/任务**，与"它是第几个国家的实例"无关。
   key 数 = **逻辑 agent 数**（本方案 2 个公共职能 → 2 把，不是每国 2 把 × 2）。

### 0.1 一页方案

| 问题 | 答案 |
|---|---|
| 解决什么 | 项目结论与职能经验**跨任务**沉淀；不靠人记、不靠对话历史 |
| 谁有身份 | 只有智能体。队长 `cap-<项目>`、职能 `fn-<职能>`；人不建身份，项目不建身份 |
| 边界怎么画 | `account` = 组织；国家 = `resources/countries/<c>/` + 组；项目 = 项目目录 + 组 |
| "同一份记忆"怎么成立 | 同一 `fn-*` 在所有国家、所有项目共用**一个 user、一把 key、一个私域** |
| 项目真源放哪 | `viking://resources/countries/<c>/projects/<p>/`，队长写、项目组读，换人不丢 |
| 不做什么 | 不靠记忆做协作（走 issue / squad）；不建项目池身份、不双绑；不给人类开身份 |
| 边界有多硬 | 国家之间是 **ACL 逻辑隔离**，不是物理隔离；账号 ADMIN 与 root key 可越界（§8-1） |
| 花多少 | 每条 agent 记录 1.1 万 tokens/任务；key 数 = 逻辑 agent 数，不随国家数增长 |
| 分几步 | P0 定名 → P1 单项目试点 → P2 第二个国家 → P3 自动召回（改 multica，单独 PR，§10） |

### 0.2 已定 / 待定

**已定（2026-11-26，用户逐条确认；无待定项，P0 可直接执行）**

| # | 已定 | 含义 |
|---|---|---|
| 1 | **每个职能 agent 各用一把 key**，不合并成"公共 agent 共用一把" | 2 职能 = 2 把。理由：检索噪声（vitals 的坑不该出现在 ANR 的任务里）、轮换爆炸半径（一把断全部）、审计（`user_id` 直接对应一个职能） |
| 2 | 同一职能跨国家 = **同一把 key、多条记录** | 第二个国家上 `fn-vitals` 时 key 不增加，多一条 agent 记录 + 一个条目 |
| 3 | **项目归属 = 它所在的工作区**（工作区即国家） | 不在项目上另设国家字段；工作区换国家名 = 项目换国家 |
| 4 | 由此**单账号**成立 | 跨账号没有任何共享机制；1 与 2 要成立就必须一个 account |
| 5 | **队长新建，两个公共职能沿用现有 agent** | `ZM1A 项目队长` 是新建的；`fn-vitals` = 现有 `Android Vitals 崩溃分析助手`（`dadf72a1`），`fn-anr` = 现有 `Doris崩溃ANR分析助手`（`616fb3ae`）。两者本来就是通用形态（Vitals 明确「缺少参数先询问，不用默认值推断」），复用它俩比新建省两条 agent；测试/验证 agent 一律不参与 |
| 6 | account 名 = **`multica`** | 与部署同名，全实例唯一 |
| 7 | **1 国 1 项目试点**，第二国留到 P2 | 试点 = `mexico` / `zm1a`（第一个真实项目） |
| 8 | 公共职能 = **`fn-vitals`、`fn-anr` 两个**（用户指定） | `Android Vitals 崩溃分析助手` 与 `Doris崩溃ANR分析助手` 是公共职能；Pre-Push 检查是项目内工具、不算；泰国那三个能力型 agent 本轮不进方案（要用时按同样规则加） |
| 9 | 队长粒度 = **每个项目一个** | 项目真源要有唯一作者；国家层不设队长，国家只由组和目录表达 |

---

## 1. 为什么是这个形状（六条事实）

| 事实 | 依据 | 含义 |
|---|---|---|
| 记忆/session 的隔离边界是 `user`；`account` 是租户边界，账号之间不共享任何东西 | `docs/en/concepts/11-multi-tenant.md`；`data/viking/<account>/` 物理分目录 | 要"一份记忆跨国家"，就不能让国家当账号 |
| 账号内 `resources` 默认是**全员 manage**（`viking://resources` 根挂着 `user:*` manage），只有显式 `restricted` 才收口 | `openviking/storage/acl.py` `_RESOURCES_ROOT_ACL`；`acl_filter()` 对 `acl_mode=none` 的记录直接放行 | 合账号之后，国家/项目隔离**全靠 ACL 显式设置**，不是默认行为 |
| `restricted` 节点权限 = 仅 direct（不继承）；`restricted` 之下的新文件自动变 `inherit`，所以新文件不会漏 | `EffectiveAcl.permissions` / `from_permissions`（`parent_mode != NONE` → `INHERIT`） | 每个受限目录必须**自己列全**条目；子节点不用管 |
| 检索（含 `find`/`search`）在索引层按 READ ACL 过滤，但 **ADMIN 与 ROOT 绕过** | `viking_vector_index_backend._tenant_filter`：`acl_enabled` 关掉只按 `visible_roots` 过滤；`role==ADMIN` 追加整个 `resources` 根；`role==ROOT` 直接 `None` | 国家隔离是"逻辑隔离"，对账号管理员和 root key 无效 |
| 一个 MCP 连接 = 一把 key = 一个 user（连接级，不能按请求切换） | `docs/en/getting-started/17-authentication.md`；api_key 模式下身份头被丢弃 | 条目 ↔ 身份 1:1；但同一把 key 可以出现在多个工作区的条目里 |
| `tools/list` 对 user 角色与管理员返回同一套 27 个工具（实测 43,413 字节） | 本机 v0.5.6.dev330 实测 | 没有工具级白名单；`forget`（递归删）每个挂了 MCP 的 agent 都能调，只能靠协议约束 |

---

## 2. 分组：一张表

| 层 | multica | OpenViking 载体 | 谁读 | 谁写 |
|---|---|---|---|---|
| 组织 | 一套部署 | `account: <org>` | —— | —— |
| 国家 | workspace | `group: g-country-<c>` + `resources/countries/<c>/` | 该国全体 agent | 目录由人/ops 建 |
| 队长记忆 | 项目专属 agent | `user: cap-<项目>`（私域） | 它自己 | 它自己 |
| 职能记忆 | 公共职能 agent | `user: fn-<职能>`（私域，**全球一份**） | 它自己 | 它自己，含它在其它国家的实例 |
| **项目真源** | project | `viking://resources/countries/<c>/projects/<项目>/`，`restricted` | `group: g-proj-<项目>`（该项目全体 agent，含职能） | **只有 `user: cap-<项目>`**（或 `g-proj-<项目>-writers`，见 §2.3） |
| 国家通用 | —— | `viking://resources/countries/<c>/shared/`，`restricted` | `group: g-country-<c>` | `group: g-country-<c>-writers` |
| 职能知识 | 职能线 | `viking://resources/functions/<职能>/`，`restricted` | `user:*`（账号内全员只读） | `group: g-fn-<职能>-writers` |
| 跨项目通用知识 | —— | `viking://resources/knowledge/<域>/`，`restricted` | `user:*` | `group: g-<域>-writers` |

```text
account   org                                  ← 一个国家一个账号的方案作废
user      cap-zm1a   cap-dome       fn-vitals  fn-anr
group     g-country-mexico  g-country-thailand  g-proj-zm1a  g-fn-vitals-writers  g-fn-anr-writers
path      viking://resources/countries/mexico/projects/zm1a/
条目      openviking-fn-vitals   ← 墨西哥工作区一条、泰国工作区一条，headers 同一把 key
key 文件  ~/.openviking/<org>-keys/fn-vitals        0600，只落盘不回显
```

`user_id` / `group_id` 只接受 `^[a-zA-Z0-9_.@-]+$`，中文 agent 名要映射成 ASCII 短名（见 §5 的 `agents.tsv`）。
项目名同理：`ZM1A` → `zm1a`，路径里只出现 ASCII 短名，中文名放 `multica project.description` 里。

### 2.1 记忆流向（三条路）

```
职能 agent 干活 →(remember)→ fn-* 私域            「这类活怎么干」，一次沉淀、两国复用
              →(issue 评论 / 交付物)→ multica      「这次的结果」← 队长与其它 agent 从这里读
队长汇总      →(write)→ countries/<c>/projects/<p>/ 「项目真源」← 项目组内所有 agent 只读
              →(remember)→ cap-* 私域             「我的工作记忆」
职能经验变通用 →(人审过后 add_resource)→ resources/functions/<职能>/  「全员只读」
```

三条禁令：
- 职能 agent **不要**指望读队长的私域记忆（读不到，写了"问队长历史"这类协议就是误导）；
- 队长**不要**把项目结论只写在自己私域（换人就断档）；
- agent **不要**直接写 `resources/knowledge/**` 与 `resources/functions/**`（那是团队可见区，必须人审）。

### 2.2 什么时候"扶正"职能 agent 为项目专属

一个职能 agent 长期只服务一个项目（比如某项目专用 release agent）时，它与队长的区别只剩下名字。
判定：连续 2 个月只在该项目出现 → 改成 `cap-<项目>-release` 一类的项目内 agent，记忆归项目线。
反之，只在项目间横跳的，永远是 `fn-*`。

### 2.3 项目目录的写权：先队长独占，后放开

| 阶段 | `countries/<c>/projects/<p>/` 写权 | 适用 |
|---|---|---|
| 起步 | 只 `user: cap-<p>` | 结论少、追求干净、便于人审 |
| 稳定后 | `group: g-proj-<p>-writers`（队长 + 指定的 1–2 个职能 agent） | 职能 agent 也要沉淀项目结论时 |

写权放开的前提：协议里写清"只写结论，不写过程"，否则目录会变成日志。
**放写权不需要第二把 key**——这也是 v3 之后不再有"一个 agent 挂两条目"的原因。

### 2.4 与 multica 的编排层对齐

- 队长在 multica 侧就是 **squad leader**：`squad briefs` 已经在每任务里下发「Squad Operating Protocol + 成员名单（含各人 skills）」，
  队长负责 @mention 派活、记录 `squad activity`。**编排走 squad，沉淀走 OpenViking**，两边不要互相替代。
- 队长在 multica 里就是 **`project.lead_type=agent` + `project.lead_id`**（`project get` 可见），不用另发明一套绑定：
  `cap-<项目>` 这个 agent 必须同时是该项目的 lead，否则"谁是队长"在 multica 侧查不到。
- 队长与职能 agent 都**按角色新建**，不复用现有 agent（§0.2 已定-5）；agent 名可以中文，OpenViking 的 `user_id` 用 ASCII 短名。

### 2.5 一个身份、N 个执行位（v3 新增，必须脚本管）

同一职能在两国各有 1 条 agent 记录，它们共享记忆，但**不共享 instructions / skills / runtime**：

| 东西 | 是否随身份共享 | 怎么保证一致 |
|---|---|---|
| 私域记忆 | ✅ OpenViking 侧共享 | 无需处理 |
| `agent.instructions` | ❌ 两条记录各存一份 | 一份 `roles/fn-vitals.md`，脚本 `multica agent update <id> --instructions "$(cat …)"` 同步 |
| skills / 条目绑定 | ❌ 各自绑定 | `agents.tsv` 里同 user 的每一行都跑一遍 |
| 运行位置（哪台机器跑） | ❌ 各自 | 与记忆无关，按机器就近 |

漏了这一层，会退化成"同一把 key、两套行为"，比两套记忆更难查。

---

## 3. 代价（这是本方案自觉付的账）

| 维度 | 得到 | 失去 |
|---|---|---|
| 隔离 | 每个逻辑 agent 记忆私有，投毒半径 = 1；职能经验不会污染项目判断 | 同项目的职能 agent 与队长**不共享记忆**，只能靠 issue + 项目真源对齐 |
| 复利 | 职能经验跨项目**且跨国家**复利（`fn-*` 越干越准）；队长在项目内跨任务复利 | 项目记忆随队长走：队长换人 = 工作记忆归零（项目真源还在） |
| 运维 | 1 逻辑 agent ↔ 1 key；2 个职能 = 2 把，不随国家数增长 | 一个 user 的 key 要写进 N 个工作区的条目，轮换 = 改 N 处 |
| 跨国家 | 一份记忆、一次沉淀两地可用；工具开销只按 agent 记录数算 | **没有物理隔离**：同一账号、同一 PG/向量库、同一 `data/viking/<org>/`；账号 ADMIN 与 root key 在检索上绕过 ACL；备份/快照也是同一份 |
| 审计 | `account_id` 统一，`user_id` 直接对应逻辑 agent，日志一眼看懂 | 日志里分不出"这条是墨西哥那位还是泰国那位"——都是一个 `user_id`，只能靠任务/issue 反查 |

---

## 4. 接入方式（multica 侧）

### 4.1 工作区 MCP 库 + 逐 agent 绑定

- 库条目**只写不读**：API 只回 name/transport/agent_count，`url`/`headers`/`env` 永不回传（连 owner 也读不回）；建条目要 owner/admin，agent 身份被拒。
- 绑定要求调用者能看到该 agent 的密钥（`canViewAgentSecrets`，见 `workspace_mcp_api.go:requireAgentMcpWriter`），agent 身份同样被拒；每条绑定有独立开关。
- **绑定强制同工作区**：查条目时用 `agent.WorkspaceID`，所以跨国共用的身份必须在每个国家工作区各建一条**同名同 key** 的条目。
- claim 时合并优先级：**工作区绑定 < agent 自有 mcp_config < 每任务 overlay**；同名时 agent 自有条目赢。条目统一 `openviking-*`，试点 agent 自己的 `mcp_config` 里不能有同名条目。
- 不要用 agent 自有 `mcp_config` 放 key：那份对 owner 是**明文可读**的。

### 4.2 条目形状

```json
{
  "type": "http",
  "url": "http://127.0.0.1:1933/mcp",
  "headers": { "Authorization": "Bearer <该逻辑 agent 的 user key>" }
}
```

- `url` 是**从跑 agent 的那台机器**访问的地址。本机 daemon 用 `127.0.0.1:1933`；同事笔记本上的 runtime 要内网可达（本机 IP 是 DHCP 会变）——要么固定 IP/DNS，要么把实例挪到服务器同机。
- ⚠️ `192.168.20.123:1933` 是另一套部署、另一套数据、另一套账号，key 不通用。

### 4.3 provider 兼容（代码依据，试点先 claude/codex）

| 运行时 | MCP 下发 | 远程 http |
|---|---|---|
| claude | `--mcp-config <file>` + `--strict-mcp-config`（`pkg/agent/claude.go:1536`） | 预期通 |
| codex | 写 `~/.codex/config.toml` managed block（`codex.go:618`） | 代码上通：`headers`→`http_headers`、丢 `type`、置 `experimental_use_rmcp_client=true`（`codex.go:765`） |
| opencode 2.x | ACP `session/new` 的 `mcpServers` | **实测通**（v2.4.1）：`initialize` 声明 `mcpCapabilities.http=true`；条目按 `url` 判 remote → `{"type":"http",...}` 发进 `session/new`。2.x 只在 `run` 传输下拒绝 MCP（`ErrOpenCodeV2MCPUnsupported`），ACP 是内置 2.x 的默认传输 |
| ACP 家族（kimi/qoder/reasonix/hermes/dsh…） | `session/new` 的 `McpServer` 数组 | 取决于运行时是否声明 `mcpCapabilities.http`，否则丢弃只打 warning（`pkg/agent/hermes.go:2984`） |

不行的运行时退 stdio 代理（`npx mcp-remote` 或 OpenViking 插件包的 `mcp-proxy.mjs`）。

---

## 5. 落地：先分阶段，再逐条执行

### 5.1 阶段与出口条件

| 阶段 | 做什么 | 出口条件（过关才进下一步） | 工作量 |
|---|---|---|---|
| **P0 定名** | 定 account 名、国家短名、项目短名、职能清单；写 `agents.tsv`；按角色新建/命名 agent；定稿两份协议文本 | 短名全 ASCII、不冲突；§0.2 的 4 条待定都有答案；每个 `cap-*` 在 multica 里都有对应 agent 且是该项目的 lead | 半天 |
| **P1 单项目试点** | 建账号 + `ops` + 队长 + 1–2 个职能；建第一个项目的真源与 ACL；一个工作区内的条目与绑定；写 workspace context | §7 前 6 条验证全过；跑一次真实任务看协议被遵守 | 1 天 |
| **P2 第二个国家** | 同一职能在第二个工作区再建一条记录、条目填同一把 key；建该国家的目录与组 | §7 第 2 条（跨国家一份记忆）与第 3 条（国家隔离）都过 | 半天 |
| **P3 自动召回** | 改 multica daemon，在 brief 里注入 `## Memory`（§10） | 不改身份设计；单独 PR，遵循仓库 CONTRIBUTING | 1–2 天 |

P1 的判据只有一句：**一次任务能不能在事后留下一条别人用得上的东西**。留不下，先修协议，别扩到 P2。

### 5.2 `agents.tsv` 与执行脚本（P1 才跑，目前一次都没跑过）

`agents.tsv` 三列（短名手工定、必须 ASCII）：**同一 `user_id` 出现多行 = 多国共用一份记忆**。

```
ws_slug	agent_id	user_id
<国家A工作区>	<队长 agent id>	cap-<项目1>
<国家A工作区>	<fn-vitals agent id>	fn-vitals
<国家A工作区>	<fn-anr agent id>	fn-anr
<国家B工作区>	<fn-vitals agent id>	fn-vitals
```

三件事看这张表就够：

- **同一 `user_id` 出现两次**（`fn-vitals`）= 一个身份两个执行位、同一把 key、同一份记忆；
- `agent_id` 是 multica 里**按角色新建**的 agent，不是现有那批；测试/验证 agent 永不进这张表；
- `ws_slug` 只决定"这条记录属于哪个国家"，OpenViking 侧不出现它。

规模：行数 = Σ(每个国家要跑的 agent)，key 数 = 唯一 `user_id` 数。上面这张表 4 行、3 把 key。
**P0 定稿的具体行见 §11.2**（试点 3 行 = 队长 1 + 职能 2 = 3 把 key）。

```bash
ORG=multica                     # 一个部署一个 account；ASCII，全实例唯一
OV=http://127.0.0.1:1933
ROOT=$(python3 -c "import json;print(json.load(open('$HOME/.openviking/ov.conf'))['server']['root_api_key'])")
H="Authorization: Bearer $ROOT"
umask 077; KDIR=$HOME/.openviking/$ORG-keys; mkdir -p "$KDIR"

# 0 账号（一次）
curl -sS -X POST -H "$H" -H 'Content-Type: application/json' \
  -d '{"account_id":"'$ORG'"}' $OV/api/v1/admin/accounts

# 0.1 账号级 ops（admin，只用来 provision：ensure_directory_index + set_acl 要 manage 权限，
#     root key 只能打 /api/v1/admin/*，落不了 ACL）。绝不给它挂 MCP 条目。
[ -s "$KDIR/ops" ] || curl -sS -X POST -H "$H" -H 'Content-Type: application/json' \
  -d '{"user_id":"ops","role":"admin"}' \
  $OV/api/v1/admin/accounts/$ORG/users | jq -r '.result.user_key' > "$KDIR/ops"
AK="Authorization: Bearer $(cat "$KDIR/ops")"

# 1 用户：按 user_id 去重，一个逻辑 agent 只建一次（多行 = 多国共用）
#   重跑注意：用户已存在时 POST 会失败、result.user_key 是 null，别把 null 写进 key 文件；
#   本地 key 文件丢了只能 POST .../users/<id>/key 重签发（旧 key 立刻失效，所有国家一起断）。
cut -f3 agents.tsv | tail -n +2 | sort -u | while read -r u; do
  [ -s "$KDIR/$u" ] && continue
  k=$(curl -sS -X POST -H "$H" -H 'Content-Type: application/json' \
    -d "{\"user_id\":\"$u\",\"role\":\"user\",\"user_config\":{\"add_targets\":{\"resource_uri\":\"viking://~/resources/\"}}}" \
    $OV/api/v1/admin/accounts/$ORG/users | jq -r '.result.user_key // empty')
  [ -z "$k" ] && { echo "!! $u 已存在或创建失败，用 POST .../users/$u/key 重签发"; continue; }
  printf '%s' "$k" > "$KDIR/$u"
done

# 2 条目 + 绑定：逐 (工作区, 记录)，条目名与 key 随 user_id 走
#   条目名在 (workspace, name) 上唯一（migrations/316），重跑前先 `multica workspace mcp list <ws>`
#   确认没有 openviking-<user> 同名条目，有就先 remove 或改用 update。
tail -n +2 agents.tsv | while IFS=$'\t' read -r ws aid u; do
  [ -z "$aid" ] && continue
  printf '{"type":"http","url":"%s/mcp","headers":{"Authorization":"Bearer %s"}}\n' \
    "$OV" "$(cat "$KDIR/$u")" > "/tmp/ov-$ws-$u.json"
  sid=$(multica workspace mcp add "openviking-$u" "$ws" \
        --server-config-file "/tmp/ov-$ws-$u.json" --output json | jq -r '.[0].id')
  rm -f "/tmp/ov-$ws-$u.json"
  multica agent mcp add "$aid" "$sid"
done

# 3 账号 ACL 开关（一次；关着的话 restricted 形同虚设）
curl -sS -X PATCH -H "$H" -H 'Content-Type: application/json' \
  -d '{"acl":{"enabled":true}}' $OV/api/v1/admin/accounts/$ORG/settings

# 4 组
for g in g-country-mexico g-proj-zm1a g-fn-vitals-writers g-fn-anr-writers; do
  curl -sS -X POST -H "$H" -H 'Content-Type: application/json' \
    -d "{\"group_id\":\"$g\"}" $OV/api/v1/admin/accounts/$ORG/groups; done
curl -sS -X PUT -H "$H" -H 'Content-Type: application/json' \
  -d '{"user_ids":["cap-zm1a","fn-vitals","fn-anr"]}' \
  $OV/api/v1/admin/accounts/$ORG/groups/g-country-mexico/members
curl -sS -X PUT -H "$H" -H 'Content-Type: application/json' \
  -d '{"user_ids":["cap-zm1a","fn-vitals","fn-anr"]}' \
  $OV/api/v1/admin/accounts/$ORG/groups/g-proj-zm1a/members
curl -sS -X PUT -H "$H" -H 'Content-Type: application/json' \
  -d '{"user_ids":["fn-vitals"]}' \
  $OV/api/v1/admin/accounts/$ORG/groups/g-fn-vitals-writers/members
curl -sS -X PUT -H "$H" -H 'Content-Type: application/json' \
  -d '{"user_ids":["fn-anr"]}' \
  $OV/api/v1/admin/accounts/$ORG/groups/g-fn-anr-writers/members

# 5 目录 + ACL：先 ensure_directory_index（不然 set_acl 报 "index it first"），再 restricted。
#   这两类调用都必须用 $AK（ops admin）：root key 只能打 /api/v1/admin/*，读写租户数据会被拒。
#   `viking://resources` 根本身不允许 set_acl（代码里显式拒绝），只能在它下面收口。
# 5.0 兜底：三个一级目录先收成 deny-all（restricted 且无条目），下面的子目录各自显式授权
for p in countries functions knowledge; do
  curl -sS -X POST -H "$AK" -H 'Content-Type: application/json' \
    -d '{"uri":"viking://resources/'$p'","wait":true}' $OV/api/v1/content/ensure_directory_index
  curl -sS -X PUT -H "$AK" -H 'Content-Type: application/json' \
    -d '{"uri":"viking://resources/'$p'","acl_mode":"restricted","entries":[]}' $OV/api/v1/acl
done

# 5.1 国家目录：该国全员只读（P2 加泰国时，把 thailand 加进 for 列表、建 g-country-thailand、再给它加 writers 组）
for c in mexico; do
  curl -sS -X POST -H "$AK" -H 'Content-Type: application/json' \
    -d '{"uri":"viking://resources/countries/'$c'","wait":true}' $OV/api/v1/content/ensure_directory_index
  curl -sS -X PUT -H "$AK" -H 'Content-Type: application/json' \
    -d '{"uri":"viking://resources/countries/'$c'","acl_mode":"restricted","entries":[
          {"principal":"group:g-country-'$c'","level":"read"}]}' $OV/api/v1/acl
done

# 5.2 项目真源：队长写、项目组读（国家组不自动可读——按需再加）
curl -sS -X POST -H "$AK" -H 'Content-Type: application/json' \
  -d '{"uri":"viking://resources/countries/mexico/projects/zm1a","wait":true}' $OV/api/v1/content/ensure_directory_index
curl -sS -X PUT -H "$AK" -H 'Content-Type: application/json' \
  -d '{"uri":"viking://resources/countries/mexico/projects/zm1a","acl_mode":"restricted","entries":[
        {"principal":"user:cap-zm1a","level":"write"},
        {"principal":"group:g-proj-zm1a","level":"read"}]}' $OV/api/v1/acl

# 5.3 职能知识：职能组写、全员只读（restricted = 只认 direct，所以 user:* 必须再列一遍）
for f in vitals anr; do
  curl -sS -X POST -H "$AK" -H 'Content-Type: application/json' \
    -d '{"uri":"viking://resources/functions/'$f'","wait":true}' $OV/api/v1/content/ensure_directory_index
  curl -sS -X PUT -H "$AK" -H 'Content-Type: application/json' \
    -d '{"uri":"viking://resources/functions/'$f'","acl_mode":"restricted","entries":[
          {"principal":"group:g-fn-'$f'-writers","level":"write"},
          {"principal":"user:*","level":"read"}]}' $OV/api/v1/acl
done

# 6 工作区级协议（进 ## Workspace Context，每任务必到；P2 时把同一段写到泰国工作区）
multica workspace update phoebe-1yu1 --context-stdin <<'TXT'
记忆：开工前先调 openviking 的 search(mode="context", max_tokens=800)，查询里带上国家与项目；
收尾把可复用的事实/决策/坑用 remember 写回，一条一事实，前缀 [国家:xx][项目:yy]。
项目结论写 viking://resources/countries/<国家>/projects/<项目>/（只有队长有写权）；职能经验写自己的私域。
禁止调用 forget / set_acl / list_users；不写 resources/knowledge 与 resources/functions，除非明确要求。
TXT
```

**只给有记忆价值的 agent 建**：一次性/测试 agent 不建（省 1.1 万 tokens/任务 + 一把 key）。
判定：① 长期存在；② 有可复用的领域经验；③ 反复跑同类任务。

### 5.3 轮换 key（一次换、N 个工作区条目全改）

```bash
u=fn-vitals
new=$(curl -sS -X POST -H "$H" $OV/api/v1/admin/accounts/$ORG/users/$u/key | jq -r '.result.user_key')  # → {result:{user_key}}
umask 077; printf '%s' "$new" > "$KDIR/$u"
printf '{"type":"http","url":"%s/mcp","headers":{"Authorization":"Bearer %s"}}\n' "$OV" "$new" > /tmp/ov-rot.json
for ws in phoebe-1yu1 taiguogerenxiangmu; do        # 绑过该身份的所有工作区
  sid=$(multica workspace mcp list "$ws" --output json | jq -r '.[]|select(.name=="openviking-fn-vitals")|.id')
  multica workspace mcp update "$sid" "$ws" --server-config-file /tmp/ov-rot.json
done
rm -f /tmp/ov-rot.json
```

（`workspace mcp list --output json` 的字段形状未实测，第一次先裸跑看一眼再进循环。）

条目每次 claim 重读，下一任务生效；旧 key 立刻失效，**所有国家的执行位同时断**。

---

## 6. 协议层：按角色分开写

**队长（`cap-*`）的 instructions 追加：**
```
你是本项目记忆的负责人。开工先 search 自己的私域；决策当天写回：
- 可复用的结论 → remember（私域），并在项目真源 write 一条
  viking://resources/countries/<国家>/projects/<项目>/decisions/…
- 对职能 agent 的交接写进 issue 评论，不要指望它们读你的记忆。
```

**职能 agent（`fn-*`）的 instructions 追加**（两国两个执行位用同一份文本）：
```
开工先 search 自己的职能私域（里面可能有其它国家/项目的经验，注明来源国家与项目）
+ 读一遍 viking://resources/countries/<当前国家>/projects/<当前项目>/；只读，不写项目真源。
收尾 remember 到私域（"这类活怎么干"），本次的项目结论写进 issue 评论（队长负责落到项目真源）。
```

**共同禁令**：`forget` / `set_acl` / `list_users`；不写 `resources/knowledge|functions`（团队可见区，只能人审后提升）；
检索不到就说"没有相关记忆"，不要编。

---

## 7. 验证

| 要证明的事 | 怎么做 |
|---|---|
| 身份对得上 | `docker logs --since 10m openviking 2>&1 \| grep -oE 'account_id="[^"]*" user_id="[^"]*"' \| sort \| uniq -c` → `multica / fn-vitals`、`multica / cap-zm1a` |
| **一份记忆跨国家**（v3 核心） | 墨西哥工作区跑一次 `fn-vitals`：`remember` 一条带随机串的事实；切泰国工作区的 `fn-vitals` 跑 `search` 同一串 → 必须命中 |
| 国家隔离真的挡住了 | 用 `fn-vitals`（不在 `g-country-thailand`）搜泰国的项目关键词 → 不返回 `countries/thailand/**`；同时用 `cap-zm1a` 搜不到泰国的项目真源 |
| admin 例外确认 | 用 `ops`（账号 admin）搜同一关键词 → **能**返回。确认"国家隔离对管理员无效"，从而约束 admin 只用于 provisioning |
| agent 之间真隔离 | `cap-zm1a` 与 `fn-vitals` 两把 key 各读同一私域路径：一个成功、一个 `PERMISSION_DENIED` |
| 队长写、职能只读 | `cap-zm1a` 写 `countries/mexico/projects/zm1a/x.md` 成功；`fn-vitals` 写同路径 `PERMISSION_DENIED`，读成功 |
| 新文件不漏 | 在 `projects/zm1a/` 下新建文件后，用非项目组 key 读 → 仍拒绝（`inherit` 生效） |
| 职能知识全员可读 | 任一 `fn-*`/`cap-*` key 读 `resources/functions/vitals/…` 成功；非 writer 写失败 |
| 绑定生效、没被顶掉 | `multica agent mcp list <agent>` 有且只有 1 个 `openviking-*`；`multica agent get <agent>` 无同名条目 |
| 协议被遵守 | 跑一次真实任务：开头计划引用检索结果；队长收尾在项目真源里有新文件 |

---

## 8. 风险与未验证

**风险**
1. **国家隔离是逻辑的，不是物理的**：同一 account、同一 PG/向量库/磁盘目录；账号 ADMIN 与 root key 在检索上绕过 ACL（`_tenant_filter` 里 `role==ADMIN` 追加整个 `resources` 根，`role==ROOT` 直接不过滤）。
   推论：① 每个国家的 "ops" 不要给 admin role（给普通 user + 组）；② root key 只留在 `ov.conf`，不进任何人的 MCP 条目；③ 一国数据被删/被污染，影响面是全组织。
2. **队长换人 = 工作记忆归零**（项目真源还在）。所以 §0 把"项目真源"钉在 `countries/<c>/projects/<p>/`，队长私域只当草稿区。换人时把真源交给新队长（改 ACL 的 `user:` 主体即可）。
3. **队长成瓶颈**：只有它能写项目真源。起步可接受；项目一多，走 §2.3 第二阶段。
4. **职能 agent 跨国家混池**：现在是它复利来源，也是风险——墨西哥的判断会带到泰国。协议要求结论带 `[国家:xx][项目:yy]` 前缀（内容约定，不是机制）；检索结果里的前缀要当"来源"读，不能当"当前项目"读。
5. **同一个 `user` 被多处并发写**：两国两个执行位可能同时跑（同一把 key、同一个私域），合并语义未实测。现在已经看得见：`ZM1A 项目队长` 的 `max_concurrent_tasks=6`，即同一个 `cap-zm1a` 私域最多 6 个任务同时写。缓解：把有记忆写权的 agent 调成 1（队长）或 2（职能），或接受偶发覆盖（remember 是追加式抽取，覆盖概率低但非零）。
6. **危险工具在模型手里**：`forget`（递归删）、`write`（覆盖）无工具级 ACL。一个 `fn-*` 的 key 能删的范围现在跨国家。最低成本防线是协议 + 定期审计 + 出事后轮换该 agent 的 key。
7. **key 面**：daemon 会把条目写进运行时自己的配置（codex 会临时改 `~/.codex/config.toml` 的 managed block），同机其它进程可见——用工作区库，别放 agent 自有 `mcp_config`。同一把 key 出现在 N 个工作区（N 个 owner/admin 能改条目，但 API 不回传 config）。

**未验证**
- 各 provider 是否真把 `type:"http"` 条目送到运行时（只读代码，未逐个实跑；试点先 claude/codex）。
- 同一 user 被并发任务同时写入时的合并语义。
- `[国家:x][项目:y]` 前缀对检索分桶是否有效（OpenViking 侧没有 tag 机制，纯内容约定）。
- `workspace mcp list --output json` 的字段形状（轮换脚本要按名字找 id，先实跑看一眼）。

---

## 9. 升级路径：需要"多 agent 能写同一池"时

v3 之后**不再需要项目记忆池、也不再需要双绑**：项目真源本身就是共享池，只是写权在队长手里。
要放开到"多个 agent 都能写"，只改 ACL，不加身份、不加 key：

1. 建组 `g-proj-<p>-writers`，把队长 + 指定的 1–2 个职能 agent 加进去；
2. `PUT /api/v1/acl` 把项目目录的写权从 `user: cap-<p>` 换成 `group: g-proj-<p>-writers`（读权条目保持不变，ACL 每主体取最高级）；
3. 协议里补一句"只写结论，不写过程"。

代价只有一条：项目真源不再有唯一作者，冲突靠人审。工具开销不变（没有第二条条目）。

---

## 10. 第二阶段：自动召回（不改本方案的身份设计）

multica 没有记忆注入点，挂着 MCP 只是"模型想得起才用"，且"没调用"是静默的。
做法：daemon 在 claim 后、启动运行时前，取该 agent 绑定的、名字以 `openviking-` 开头的 http 条目
（url+headers 由 `daemon/runtime_mcp.go` 解析），调一次 `search(mode="context", max_tokens≈800, query=<任务标题 + 项目名>)`，
结果渲染成 `## Memory` 段拼进 brief（落点 `server/internal/daemon/execenv/runtime_config_sections.go`，约 120–200 行含单测）。
优点：不需要 multica server 持有租户 key；队长与职能 agent 都能靠它"每轮必被喂一次相关记忆"。
注意：query 必须带项目名，否则同一份职能记忆会把别国的上下文当成本项目背景。

---

## 11. P0 产物（抄了就能用，本阶段不碰实例）

### 11.1 短名表

| 类 | 显示名（multica 里随便写中文） | 短名（OpenViking 用） | 备注 |
|---|---|---|---|
| 国家 | 墨西哥 | `mexico` | 工作区 `phoebe-1yu1` |
| 项目 | ZM1A | `zm1a` | 目录 `countries/mexico/projects/zm1a` |
| 队长 | ZM1A 队长 | `cap-zm1a` | 必须是 `ZM1A` 的 `lead_type=agent` |
| 职能 | Vitals 崩溃分析 | `fn-vitals` | 公共职能；按 app 取数 |
| 职能 | ANR 崩溃分析 | `fn-anr` | 公共职能；数据源 Doris，默认应用要改成从任务上下文取 |
| 预留 | 泰国 | `thailand` | P2 才建，短名先占 |
| 预留 | 泰国TH2贷款包 | `th2` | P2 才建 |

### 11.2 `agents.tsv`（P1 版，agent_id 建完回填）

```
ws_slug	agent_id	user_id
phoebe-1yu1	c19b7518-4660-41d6-bae7-2c2b78758d4e	cap-zm1a
phoebe-1yu1	dadf72a1-79b8-429a-bbfe-af91ee3b3057	fn-vitals
phoebe-1yu1	616fb3ae-d45f-451e-871d-5ca5051dfc83	fn-anr
```

P2 追加两行（第二国同名身份，key 不变）：

```
taiguogerenxiangmu	<新建队长 id>	cap-th2
taiguogerenxiangmu	<新建 vitals agent id>	fn-vitals
```

### 11.3 agent ↔ 身份对应（三个都已就位）

| agent 名 | 角色 | description 写法（要点） |
|---|---|---|
| `ZM1A 队长` ✅ 已建 `c19b7518` | 队长 | 已有 1034 字的项目说明（ZM1A / efectivo-amigo / 墨西哥）；只差把 §11.4 的协议**追加**到末尾 |
| `Android Vitals 崩溃分析助手` ✅ 复用 `dadf72a1` | `fn-vitals` | 现有 instructions 已是通用形态（1228 字，runtime **Claude**）；无需改名 |
| `Doris崩溃ANR分析助手` ✅ 复用 `616fb3ae` | `fn-anr` | 现有 instructions 1052 字，runtime **Claude**；要改的是「默认关注对象：ZM1A」那一段 |

只有队长要设 `project.lead_type=agent`（绑到 `ZM1A`）；两个职能 agent 不绑项目、不设 lead，在该工作区的任何项目里都能被派活。

### 11.4 队长 instructions（粘到 `ZM1A 队长`）

```
你是 ZM1A 项目的队长，也是本项目记忆的唯一作者。

开工（每个任务）：
1. search(mode="context", max_tokens=800, query="<任务标题> ZM1A")，先看有没有相关结论；
2. 读 viking://resources/countries/mexico/projects/zm1a/ 的索引与 decisions/。

收工：
3. 可复用的结论 remember 到自己的私域，一条一事实，前缀 [国家:mexico][项目:zm1a]；
4. 项目级结论 write 到 viking://resources/countries/mexico/projects/zm1a/decisions/<yyyy-mm-dd>-<短标题>.md；
5. 给职能 agent 的交接写进 issue 评论，不要指望它们读你的私域记忆。

边界：只写上面两个位置；不写 resources/functions 与 resources/knowledge（人审后才提升）；
不调用 forget / set_acl / list_users；检索不到就说"没有相关记忆"，不要编。
```

### 11.5 职能 instructions（`fn-vitals` / `fn-anr` 各一份，只有第一行和 query 里的词不同）

```
你是公共职能 agent「Vitals 崩溃分析」，为所有项目服务，记忆跨项目、跨国家共用一份。

开工：
1. search(mode="context", max_tokens=800, query="<任务标题> 崩溃分析")，看别的项目踩过什么坑；
2. 读当前项目真源 viking://resources/countries/<国家>/projects/<项目>/（只读）。

收工：
3. remember 到自己的私域：这类活怎么干、误报怎么判、哪类改动最容易出问题；
   一条一事实，前缀 [国家:xx][项目:yy]，把来源国家/项目写清楚；
4. 本次的项目结论写进 issue 评论——项目真源由队长落，你不要写。

边界：不写任何 resources/**；不调用 forget / set_acl / list_users；
记忆里的事实要标注来源，别把 A 项目的判断当成 B 项目的。
```

`fn-anr` 那份只改两处：第一行换成「ANR 崩溃分析」，query 换成 `"<任务标题> ANR 分析"`，再加一句
「默认应用/包名从任务上下文或用户指定里取，不要默认 ZM1A」。

### 11.6 workspace context（贴到 `phoebe-1yu1` 的 context）

```
记忆：开工前先调 openviking 的 search(mode="context", max_tokens=800)；
收尾把可复用的事实/决策/坑用 remember 写回，一条一事实，前缀 [国家:xx][项目:yy]。
项目结论写 viking://resources/countries/<国家>/projects/<项目>/（只有队长有写权）；职能经验写自己的私域。
禁止调用 forget / set_acl / list_users；不写 resources/knowledge 与 resources/functions，除非明确要求。
```

### 11.7 P0 完成判据（2026-11-26 进度）

- [x] 短名表定稿（`mexico` / `zm1a` / `cap-zm1a` / `fn-vitals` / `fn-anr`）
- [x] `ZM1A 项目队长` 已建：`c19b7518-4660-41d6-bae7-2c2b78758d4e`，runtime **Opencode** v2.4.1，visibility private，`max_concurrent_tasks=6`
- [x] 小队 `ZM1 项目` 已建：`96400cfe-cdaa-4812-8e34-1f1e0fcb7073`，leader = 队长本人，handoff_mode=leader
- [x] `ZM1A` 的 `lead_type=agent` + `lead_id` 已指向队长
- [x] 两个公共职能就位：`fn-vitals` = `dadf72a1`（Claude，1228 字），`fn-anr` = `616fb3ae`（Claude，1052 字）
- [x] 小队 `ZM1 项目` 三个成员齐：leader `c19b7518` + `dadf72a1` + `616fb3ae`
- [x] `agents.tsv` 三行齐（§11.2）
- [ ] §11.4 协议追加到队长 instructions（现有 1034 字里没有一句提到记忆）
- [ ] §11.5 协议写进两个职能 agent（两份都还是 0 处提及记忆/OpenViking）
- [ ] `fn-anr` 的「默认关注对象：ZM1A」改成从任务上下文取
- [ ] `phoebe-1yu1` 的 workspace context 已写
- [x] **OpenViking 侧一个字没动**（账号、目录、ACL、条目全留到 P1）

---

## 附录 A：现状快照（2026-11-26 实测）

- 本机 OpenViking：v0.5.6.dev330，`auth_mode=api_key`；账号 `default`(1) / `multica-ceshi`(7) / `lark-work`(8)。
  `multica-ceshi` 是 2026-10-28 测试遗留（测试专区已删除），本项目不用。
- live multica（`http://192.168.20.123:8090`）：2 个工作区（土卫九 `phoebe-1yu1` 14 agents / 泰国个人项目 `taiguogerenxiangmu`），
  4 个项目（ZM1A `c4bbee44`、Myskills、Dome1、Dome项目），2 个 squad（`MyNewProject 项目开发` leader+3 成员；`ZM1 项目` `96400cfe` leader = `ZM1A 项目队长`）。
  MCP 库只有 `bug_mcp`/`bug_mcp2`/`codebase-memory-mcp`，**没有 openviking 条目** —— 本方案尚未在 live 落地。
- 注：现有 workspace 命名不是国家名（`土卫九`、`泰国个人项目`），落地前定好"工作区 ↔ 国家短名"的映射；
  工作区 slug 只用于 `multica workspace ... <slug>`，OpenViking 侧不出现工作区名，只出现国家短名。

## 附录 B：multica 现状（2026-11-26 实测，**只作参考，不作方案约束**）

方案按角色建身份（§0.2 已定-5），下面这批 agent 只是"今天有什么"，不是"身份该绑谁"。
保留它是因为落地时要先认出哪些是历史垃圾——别误绑、也别误删。

**跨工作区的 agent：0 个。** 两个工作区的 agent id 完全不相交（`agent` 表只有 `workspace_id`，`agent list` 只列当前工作区）。
所以"同一职能一份记忆"今天没有可接的对象：它只在**你把同一职能铺到第二个国家**时才生效，届时 key 不增加、记忆自动共享。

| 工作区 | 总数 | 构成 |
|---|---|---|
| 土卫九 `phoebe-1yu1` | 14 | 8 个测试 agent（`FreeMika`、`FreeMika2`、`测试智能体`、`测试智能体2`、`测试1111`、`ceshi 11`、`测试2222`、`测试111444`）+ 1 个运行时验证（`Reasonix` `af6b6b7f`）+ 1 个队长型（`MyNewProject 开发工程师` `018eab9b`，`Dome项目` 的 lead）+ 1 个代码检查（Pre-Push，不算公共职能）+ **2 个公共职能**（Vitals、Doris ANR）+ `ZM1A 项目队长` `c19b7518`（2026-11-26 新建） |
| 泰国个人项目 `taiguogerenxiangmu` | 4 | `TH2 Android工程师` `77d4e6de`（`泰国TH2贷款包` 的 lead）+ `UI转代码` `6e2a62c5` + `Android需求分析` `54b96c11` + `接口转代码` `288c1821` |

两个公共职能 agent 里有一个坑要先修：`Doris崩溃ANR分析助手` 的 instructions 写着「默认关注对象：ZM1A」（用户指定其他对象时才覆盖），
要当 `fn-anr` 跨项目用，得把默认值改成"从任务上下文取项目"，否则它在你没提醒时会一直按 ZM1A 查。
`Android Vitals 崩溃分析助手` 的取数按 app 走，同样要把应用名参数化。

项目（按"项目归属 = 所在工作区"折算成国家）：

| 工作区 = 国家 | 项目 | 短名 | issue / 最后活动 |
|---|---|---|---|
| `mexico` | `ZM1A`（描述"墨西哥"） | `zm1a` | 13 / 2026-11-19 |
| `mexico` | `Myskills` | `myskills` | 0 / 2026-09-16 |
| `mexico` | `Dome1` | `dome1` | 1 / 2026-09-16 |
| `mexico` | `Dome项目` | `dome` | 3 / 2026-09-14 |
| `thailand` | `泰国TH2贷款包` | `th2` | 3 / 2026-09-15 |

活跃的只有 `zm1a` 与 `th2`；其余三个 9 月以来没有动静。这张表是"如果沿用现状，第一批能落哪里"的答案，
但国家/项目清单最终按 §0.2 待定-2 的规划来，不由此表倒推。
