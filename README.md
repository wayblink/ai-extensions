# ai-extensions

这是我自己开发、并在日常使用的 AI 工具扩展（skill 与插件）索引，目前以 DeepSeek Harness 为主，另有 pi 侧的包。这里不存代码，只存一份人工维护的清单：每个项目是什么、代码在哪、包叫什么、现在什么状态。

项目本体一律放在各自的仓库里。这里的价值只有一点：想找某个插件时能在一页内找到，并知道它现在是什么状态。

## 索引

| 项目 | 类型 | 用途 | 代码 | 包 | 状态 |
|---|---|---|---|---|---|
| using-memory | skill + 插件 | 跨会话持久记忆：偏好、事实、决策落 MEMORY.md，操作日志落 log/，文档按需检索 | [wayblink/using-memory](https://github.com/wayblink/using-memory) | `@wayblink/using-memory-dsh` 0.1.0 | 在用 |
| using-kanban | skill + 插件 + CLI | agent 与人共用的共享看板，CLI、MCP、HTTP 与 Web UI 共用一块事件溯源板 | [wayblink/using-kanban](https://github.com/wayblink/using-kanban) | `@wayblink/using-kanban-dsh` 0.1.0 | 在用 |
| dsh-phrase | 插件 | 常用语句一键插入 composer | [wayblink/dsh-phrase](https://github.com/wayblink/dsh-phrase) | `dsh-phrase` 0.3.0 | 在用 |
| dsh-notification-sound | 插件 | 任务完成提示音，按事件类型区分 | [wayblink/dsh-notification-sound](https://github.com/wayblink/dsh-notification-sound) | `dsh-notification-sound` 0.1.0 | 在用 |
| dsh-scripts | 插件 | 右侧栏的一次性任务与常驻服务管理 | [wayblink/dsh-scripts](https://github.com/wayblink/dsh-scripts) | `dsh-scripts` 0.1.0 | 在用 |
| dsh-markdown-review | 插件 | 原生「第 N 轮改动」审阅面板里的 Markdown 预览 | [wayblink/dsh-markdown-review](https://github.com/wayblink/dsh-markdown-review) | `@wayblink/dsh-markdown-review` 0.1.0 | 在用 |
| dsh-flashcards | 插件 | 把对话或文档变成右侧栏可翻的闪卡 | [wayblink/dsh-flashcards](https://github.com/wayblink/dsh-flashcards) | `dsh-flashcards` 0.1.0 | 在用 |
| dsh-synapse | 插件 | 会话地图：把会话树画成主干加分支的图，带 minimap 与视口指示 | [wayblink/dsh-synapse](https://github.com/wayblink/dsh-synapse) | `dsh-synapse` 0.6.0 | 在用 |

## 项目说明

### using-memory

跨会话记忆的协议层与 CLI。DSH 侧提供 `umem` 工具；仓库里另有 pi 侧包 `@wayblink/using-memory-pi`，版本声明为 2.7.1，但公共 npm 上查不到（2026-12-08 实测 404），属于未发布状态。记忆读取顺序是 `SPEC.md` → `spec/<repo>.md` → `MEMORY.md` → 按需加载 `docs/`；写入按种类分流：规则进 preference、稳定事实进 memory、操作与构建进 log，未验证的猜测不落盘。

仓库 `wayblink/using-memory`，本地 `~/yard/personal-skills/using-memory`。CLI 本体是 `scripts/memory_tool.py`，跑起来依赖 Python。

### using-kanban

共享看板，四个入口共用一份事件溯源数据：`ukb` CLI、`/ukb` 命令、侧边栏面板、HTTP 服务。适合把「另一个 agent 或人需要看见的待办」挂在上面，而不是只留在会话里。

仓库 `wayblink/using-kanban`，本地 `~/yard/personal-skills/using-kanban`。远端共享看板的账号在 `<看板目录>/.ukb/accounts.json`，鉴权是 scrypt 加每账号参数。

### dsh-phrase

把常用的长句、提示词存起来，在 composer 里一键插入。`package.json` 里 private 为 false，但公共 npm 上还没有这个包（2026-12-08 实测 404）；仓库 README 写的 `dsh plugin add dsh-phrase` 是发布后的装法，当前 profile 里实际是 link 指向本地目录。

仓库 `wayblink/dsh-phrase`，本地 `~/yard/personal-skills/dsh-phrase`。

### dsh-notification-sound

任务结束时按事件类型播放不同提示音，避免长时间挂着任务不知道什么时候跑完。

仓库 `wayblink/dsh-notification-sound`，包 `dsh-notification-sound` 0.1.0，要求 DSH ≥ 0.2.2-rc.5。注意源码在 `~/Documents/deepseek-harness/default-workspace/dsh-notification-sound`，不在 `~/yard`，这个目录被清空时会丢，建议迁到 `~/yard`。

### dsh-scripts

右侧栏的脚本面板，分两类：`service` 是长驻服务，有状态灯和 start/stop/restart；`task` 是一次性任务，跑完保留退出码和日志。

仓库 `wayblink/dsh-scripts`，本地 `~/yard/dsh-scripts`。包 `dsh-scripts` 0.1.0，要求 DSH ≥ 0.2.2-rc.2。

### dsh-markdown-review

DSH 原生审阅面板（「第 N 轮改动」）里把 Markdown 改动渲染成预览，而不是只显示源码。它通过 `client.inject` 依赖 `@deepseek-ai/dsh-client-ui-deliverables`、`dsh-client-locale`、`dsh-client-ui-slots` 这几个内部包，DSH 升级后要重新验证一遍，容易断。

仓库 `wayblink/dsh-markdown-review`，本地 `~/yard/dsh-markdown-review`。包名 `@wayblink/dsh-markdown-review`，engines 钉在 0.2.2-rc.5。

### dsh-flashcards

把当前对话或一份文档变成右侧栏可翻的闪卡，每条一张、不加选择题。数据落在 `~/.dsh/dsh-flashcards.json`。

仓库 `wayblink/dsh-flashcards`，本地 `~/yard/dsh-flashcards`。包 `dsh-flashcards` 0.1.0，要求 DSH ≥ 0.2.2-rc.5。

### dsh-synapse

会话地图：把会话树按「最长路径为主干、其余分支左右交替」画出来，主干固定在中轴，配 minimap 和视口指示。

上游是 `liangmianya/dsh-synapse`，我在这条线上提交了主干绘制、minimap、开关与若干修复，已 fork 到 `wayblink/dsh-synapse`，本地 `~/yard/dsh-synapse` 的 `origin` 指向 fork、`upstream` 指向上游。包 `dsh-synapse` 0.6.0，要求 node ≥ 22.19.0。

## 维护约定

新增项目时在索引表加一行，并在「项目说明」补一节，写清仓库、包名、本地路径和一条容易被踩的注意点。项目状态变化（建了远端、fork 完成、归档）时，索引表和说明两处一起改，避免表格说在用、正文说没建仓库。仓库改名或迁移时只改链接，不删历史。

## 未收录

以下是在本地跑着、但不是我自己开发的项目，只在这里记一笔，避免以后混淆：`dsh-file-review-tab`（上游 whybebabo，我 fork 后加了 Markdown 预览）、`DSH-better-sidebar`（omdsh-dev）、`dsh-inline-diff`（Him666233）、`superpowers`（obra）、`ai-berkshire`（xbtlin，其中 codex-skills 我被本地改过若干，改动没有归宿）。这些要用就直接用上游，不往这个索引里搬。
