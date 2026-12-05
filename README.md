# Keel

Keel 是 DeepSeek Harness（DSH）的项目看板插件，按 5 到 15 人的团队设计。它看需求、任务、截止日期、风险和状态。议题只写在团队自建的 GitLab 上。企业微信文档按仓库长期追加周报和月报，不回写议题。Keel 不另建本地台账。

状态列使用约定标签 `status::todo`、`status::doing`、`status::blocked`、`status::done`。某个仓库的议题上还没有这些标签时，看板回退为「打开」和「已关闭」。截止日期写回 Issue 的 `due_date`，风险写回 `risk::low`、`risk::medium`、`risk::high`。

`package.json` 里的 `dsh.client.platform` 是 `web`。这是 Web 客户端包。`dsh web` 在浏览器里打开它，DSH Desktop 的窗口加载的也是这同一套界面。两边的 profile 各自独立：装进 `web` 不会出现在 Desktop 里。

每个 GitLab 仓库在企业微信微盘指定目录下对应一份文档。每周五 10:00（Asia/Shanghai）自动追加周报小节，月末最后一个周五自动追加月报。看板界面上也可以先预览再写入。定时器只在对应的 DSH 进程运行时有效。

完整设计见 [docs/superpowers/specs/2026-11-18-keel-design.md](docs/superpowers/specs/2026-11-18-keel-design.md) 和 [docs/superpowers/specs/2026-11-18-keel-weekly-report-design.md](docs/superpowers/specs/2026-11-18-keel-weekly-report-design.md)。实现计划见 [docs/superpowers/plans/2026-11-18-keel-board-core.md](docs/superpowers/plans/2026-11-18-keel-board-core.md)。

## 安装

在能访问这个包的目录执行：

```sh
dsh plugin --profile web add ./
```

Desktop 使用本机安装带的 `dsh`。先打开一次 Desktop 让它建好 profile，完全退出后再执行：

```sh
dsh plugin --profile desktop add ./
```

npm 全局安装的 `dsh` 改不了 Desktop 的 profile。装好后重新打开 Desktop。

安装某个已经固定的公开提交：

```sh
dsh plugin --profile web add github:qiq-mine/Keel#<40位commit>
```

包里已经带上构建好的 `lib/`，安装时不会跑 `prepare`，因此不需要在 profile 里为这个包打开 `allowBuilds`。包要求 `dsh >=0.2.0 <0.3.0`。

装好之后确认组合里有这一层：

```sh
dsh --profile web --dump-config
```

Desktop 把 `--profile web` 换成 `--profile desktop`。输出中应能看到名为 `keel` 的补丁层，以及 id 为 `keel` 的行。已经在跑的进程要重新启动，新的 bundle 才会进去。

卸下插件只去掉 DSH 里的注册，不修改 GitLab 上的议题、标签和截止日期，也不删除已经写过的企业微信文档：

```sh
dsh plugin --profile web remove keel
```

## 连接

左侧栏点「项目看板」。还没配好时，主区域是连接表单，不是空列。

- GitLab 源站只填源站，例如 `https://gitlab.example.com`。不要带路径、账号或查询参数。
- 组路径只填路径，例如 `acme/platform`，不要填整段网址。
- 「允许自签证书」默认关闭。打开后只放宽这个 GitLab 源站的信任库校验，主机名仍然要和证书匹配。企业微信不使用这个开关。
- 令牌用该组的组访问令牌，角色不低于 Reporter，范围包含 `api`。令牌写进 DSH 凭据库，配置里只保留引用名，默认是 `KEEL_GITLAB_TOKEN`。

`baseUrl`、`groupPath`、`tokenRef`、`allowSelfSigned` 和企业微信的非秘密字段也会出现在 DSH 对该插件行的设置表单里。令牌和应用 Secret 不是配置字段。

## 看板和工具

有状态标签的仓库显示待办、进行中、阻塞、完成和未分状态。还没有状态标签的仓库显示打开和已关闭。卡片可以改截止日期和风险。开关列可以拖到打开或已关闭。

顶部有逾期、本周到期、高风险、未评估四项计数。筛选还有搜索、风险、负责人、标签和仓库。搜索在停止输入 300 毫秒后查询。看板和列表共用这套筛选。面板打开时每 10 秒按当前筛选再拉一次。

Host 还提供状态写入、新建议题、单条议题、评论、摘要筛选和送到会话。这些方法已经挂在 Remote 上。浏览器里状态列拖拽、状态下拉、摘要点击、抽屉、新建议题、快捷键和「送到会话」目前还没有接到这些方法，见下文「当前接线」。

Agent 可以使用 `keel_list_issues`、`keel_list_high_risk`、`keel_list_overdue`、`keel_list_due_this_week`、`keel_list_unassessed`、`keel_get_issue`、`keel_list_notes`。`keel_create_issue`、`keel_set_due_date`、`keel_set_risk`、`keel_set_status`、`keel_set_state` 在真正写入前会请求一次 DSH 批准，只有 `allowed-once` 才会发请求。后四个只读工具的查询是固定的，不接受额外筛选。没有写企业微信的工具。

## 企业微信周报

Keel 支持按仓库长期维护一份企业微信文档，记录各周的交付变化与状态分布。

- **配置**：在连接表单或 DSH 设置中配置企业 ID（`wecomCorpId`）、微盘空间（`wecomSpaceId`）、微盘目录（`wecomFatherId`）以及应用 Secret（保存在 DSH 凭据库，默认引用名 `KEEL_WECOM_SECRET`）。
- **权限**：企业微信自建应用必须具备微文档（`wedoc`）和微盘（`wedrive`）权限。
- **手动预览与写入**：点击看板标题栏的「立即生成本周周报」，会弹出预览对话框，展示各仓库本周的四项指标、当前快照（进行中/阻塞/高风险）和按负责人分布。确认无误后点击「写入企业微信」执行写入。写入沿用预览时刻，预览超过 30 分钟、落在未来或跨周时拒绝。正文相同则跳过。
- **定时与补跑**：进程运行期间，每周五 10:00（Asia/Shanghai）自动执行周报生成并写入；月末最后一个周五自动聚合月报。进程启动时若刚过周五（周一 10:00 前），会自动执行补跑。定时器每次最多睡 1 小时。

## 项目全景

以下是 2026-11-30 对照源码的结构说明。`src/` 当时有 32 个文件、5,759 行非空代码，测试 239 个、分在 22 个文件里。

### 三层

| 层 | 位置 | 做什么 |
| --- | --- | --- |
| 浏览器 | `src/client` | 注册侧栏「项目看板」（`sidebar.panellist`，id `keel`，order 20）和主面板。只传 JSON，不持有令牌或 Secret。 |
| Host | `src/index.ts` 的 `apply` | 依赖 `tools`、`credentials`、`agents`。同一处注册 12 个工具、写操作批准闸门和周五定时器。卸载时一起拆掉。 |
| 上游 | GitLab 与企业微信 | GitLab `/api/v4` 是议题的事实来源。`qyapi.weixin.qq.com` 只收周报。 |

`cordis.patch.yml` 只插入一行，id 和 name 都是 `keel`。`KeelService` 的命名空间是 `keel`，对浏览器开放 21 个 Remote 方法。秘密在 DSH 凭据库，配置里只有引用名。

一次看板读取走 `BoardApp.reload` → `loadBoard`：先判定列模式和四项摘要，再按列拉议题，每列最多 20 页、每页 100 条，然后用 GitLab 的逾期查询给打开中的卡片打标。写入前 Host 再 GET 一次该 Issue。

源码非空行大致是：Host 外壳 1,413，看板客户端 1,279，周报 1,034，GitLab 815，看板领域 623，企业微信 595。

### 约定

| 约定 | 写回 | 读取 |
| --- | --- | --- |
| 状态 | `status::todo` / `doing` / `blocked` / `done` | 恰好一个进对应列。多个时按完成、阻塞、进行中、待办取列，并标冲突。一个都没有则未分状态。拖到「完成」只写标签，不关闭议题。 |
| 列模式 | 不单独写字段 | 四个状态标签至少有一次查到议题才是状态模式，否则是打开 / 已关闭。组上有标签但没人贴过，仍是开关模式。 |
| 风险 | `risk::low` / `medium` / `high` | 未评估不是第四个标签。多个时显示最高的一个并标冲突。一次 PUT 用 `add_labels` 与 `remove_labels`，不发送会清空全部标签的 `labels`。 |
| 截止日期 | Issue `due_date` | `YYYY-MM-DD`。清除发送空字符串。逾期标记来自 GitLab `due_date=overdue`。 |
| 本周到期 | GitLab `due_date=week` | 服务器时区的周一到周日。这与周报的上海时区窗口不是同一段。 |
| 周报窗口 | 企业微信文档小节 | 时区 `Asia/Shanghai`。标题是该周周五，例如 `周报 2026-11-20`。窗口从周一 00:00 到周五 10:00。立即生成的终点封顶在预览时刻。该月最后一个周五再写 `月报 YYYY-MM`。 |

GitLab 请求有路径和字段白名单，15 秒超时，不跟随 3xx。读请求遇到 429 重试一次，写请求不重试。企业微信不用「允许自签证书」。`access_token` 留在进程内存，到期前 120 秒重取。

### 模块

| 位置 | 职责 |
| --- | --- |
| `src/index.ts` | 插件入口。 |
| `src/service.ts`、`src/remote.ts` | Remote 服务和严格描述符。 |
| `src/operations.ts` | 连接健康、列表、写入、送到会话、周报任务入口。 |
| `src/tools.ts` | 12 个工具。五个写工具在 `tools/pre-execute` 里返回 `ask`。 |
| `src/config.ts` | 8 个 volatile 字段和校验。 |
| `src/gitlab/` | HTTP、API、JSON 投影。项目、成员或标签超过 2,000 时直接失败。 |
| `src/board/`、`src/risk.ts`、`src/status.ts` | 筛选、列加载、保存状态、快捷键纯函数、标签解析。读取时不改正重复标签。 |
| `src/report/` | 时钟、采集、正文、月报、串行队列、定时器。时钟函数只看传入的时刻。 |
| `src/wecom/` | 五个官方路径、文档名、`docid` 解析、按标题替换小节。 |
| `src/client/` | 插槽、10 秒轮询、周报对话框、卡片保存。 |
| `src/errors.ts` | 20 个 `keel/…` 错误码。文案来自固定表，不拼接上游 `errmsg`。 |

### 当前接线

浏览器里已经接通的是：连接表单、列和列表加载、搜索与筛选、日期、风险、开关列拖拽、手动刷新、10 秒轮询，以及周报预览后写入。

Host 已有、界面回调仍是空函数或未挂上的有：

| 能力 | 现状 |
| --- | --- |
| 状态下拉、状态列拖拽 | `onStatus` 为空，不会调用 `setStatus`。 |
| 摘要四项点击 | 数字会加载，`onSummary` 为空。 |
| 详情抽屉、新建议题 | `drawer` 保持关闭。`onOpen`、`onCreate` 为空。新建抽屉只有占位文案。 |
| 送到会话 | `analyzeIssue` 只在 Host。 |
| 快捷键 | `shortcutAction` 有测试。界面没有键盘监听，帮助面板打不开。 |
| 只看我的 | 复选框因缺少令牌用户而禁用，`loadBoard` 的 `mineId` 没有传入。 |
| 看板 / 列表切换 | 只改视图状态，不立刻重拉。 |
| 企业微信健康、清除 Secret | `connection()` 会返回健康，标题栏没有单独一行。`clearWecomSecret` 没有按钮。连接表单仍写着周报留到下一版。 |
| 聊天里的议题卡片 | 工具结果是 JSON。没有注册 `tool.call.toolview`。 |

状态列上修改日期或风险时，GitLab 请求会发出。保存中的标记记在「打开 / 已关闭」两列上，状态列要等下一次拉取才换卡片。

### 第一版不做

不双向同步表格或飞书。不把 Board、Milestone、Merge Request、Epic 当成对象。不配多个顶层组，不按人做 GitLab OAuth。不改已有标题、描述和负责人，不发评论，不写 `relative_position`。Agent 不写企业微信，system prompt 里也不放整块看板。

## 开发

```sh
npm install
npm run build
npm test
npm run lint
```

默认测试不访问真实 GitLab 或企业微信。要对一个一次性项目做实连，设置 `KEEL_GITLAB_TEST_BASE_URL`、`KEEL_GITLAB_TEST_GROUP` 和 `KEEL_GITLAB_TEST_TOKEN`。没提供这三个变量时，集成测试会跳过。企业微信用 `tests/helpers/fake-wecom.ts` 在内存里模拟。
