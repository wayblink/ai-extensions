# ai-extensions

[English](README.md) · [中文](README.zh-CN.md)

> 一页看全：我日常在用的 DeepSeek Harness skill、插件与 CLI。

下面每个项目都是为我自己的一套工作流写的，而且现在仍然装在这台机器上。这个仓库只解决一件事——记得住：想找「任务跑完会响一声的那个插件」或者「看板 CLI」，在一屏里就能找到，不必翻十几个 checkout。这里不放代码，每个扩展都有自己的仓库；这一页记的是它做什么、当前声明的包名和版本、本机放在哪，以及安装时最容易卡住的那个点。

## Preview / 效果预览

| 项目 | 截图 |
|---|---|
| **using-memory**<br>记忆面板：规则、记忆索引与最近操作都在 DSH 右侧栏 | <img src="assets/screenshots/using-memory.png" width="360"> |
| **using-kanban**<br>共享看板：五列泳道、卡片与伞卡关系 | <img src="assets/screenshots/using-kanban.png" width="360"> |
| **dsh-phrase**<br>常用语句只存一次，点一下插进输入框 | <img src="assets/screenshots/dsh-phrase.png" width="360"> |
| **dsh-notification-sound**<br>设置 → 通用 → 通知音里的那一行，按结果选择并试听 | <img src="assets/screenshots/dsh-notification-sound.png" width="360"> |
| **dsh-scripts**<br>右侧栏脚本管理：服务有状态灯，任务留退出码 | <img src="assets/screenshots/dsh-scripts.png" width="360"> |
| **dsh-markdown-review**<br>在原生「第 N 轮改动」审阅页里直接把 Markdown 渲染成预览 | <img src="assets/screenshots/dsh-markdown-review.png" width="360"> |
| **dsh-flashcards**<br>对话变成右侧栏可翻的闪卡 | <img src="assets/screenshots/dsh-flashcards.png" width="360"> |
| **dsh-synapse**<br>会话树画成卡片与分支 | <img src="assets/screenshots/dsh-synapse.png" width="360"> |

## 索引

| 项目 | 类型 | 用途 | 代码 | 包 | 状态 |
|---|---|---|---|---|---|
| using-memory | skill + DSH bundle | 跨会话记忆：规则进 `SPEC.md`、事实进 `MEMORY.md`、操作进 `log/`，文档按需检索 | [wayblink/using-memory](https://github.com/wayblink/using-memory) | `@wayblink/using-memory-dsh` 0.1.0 | 在用 |
| using-kanban | skill + DSH bundle + CLI | agent 与人共用的共享看板，CLI、MCP、HTTP、Web UI 共用一块事件溯源板 | [wayblink/using-kanban](https://github.com/wayblink/using-kanban) | `@wayblink/using-kanban-dsh` 0.1.0 | 在用 |
| dsh-phrase | DSH 插件 | 把常打的长句存下来，一键插进输入框 | [wayblink/dsh-phrase](https://github.com/wayblink/dsh-phrase) | `dsh-phrase` 0.3.0 | 在用 |
| dsh-notification-sound | DSH 插件 | 完成与失败的提示音，长任务不再悄无声息地结束 | [wayblink/dsh-notification-sound](https://github.com/wayblink/dsh-notification-sound) | `dsh-notification-sound` 0.1.0 | 在用 |
| dsh-scripts | DSH 插件 | 右侧栏里管理一次性任务与常驻服务 | [wayblink/dsh-scripts](https://github.com/wayblink/dsh-scripts) | `dsh-scripts` 0.1.0 | 在用 |
| dsh-markdown-review | DSH 插件 | 原生「第 N 轮改动」审阅面板里的 Markdown 预览 | [wayblink/dsh-markdown-review](https://github.com/wayblink/dsh-markdown-review) | `@wayblink/dsh-markdown-review` 0.1.0 | 在用 |
| dsh-flashcards | DSH 插件 | 把对话或文档变成右侧栏可翻的闪卡 | [wayblink/dsh-flashcards](https://github.com/wayblink/dsh-flashcards) | `dsh-flashcards` 0.1.0 | 在用 |
| dsh-synapse | DSH 插件 | 会话地图：会话树按卡片与分支绘制 | [wayblink/dsh-synapse](https://github.com/wayblink/dsh-synapse) | `dsh-synapse` 0.6.0 | 在用 |

版本是各仓库 `package.json` 今天声明的值，不等于 registry 上有什么：截至 2026-12-08，只有 `dsh-synapse` 发布在公共 npm 上，其余都要从 checkout 装。表里写包名，是为了让你在某个 profile 的 `node_modules` 里能认出它，不是暗示 `npm install` 能装到。

## 项目说明

### using-memory

记忆按「什么时候必须生效」分层，而不是按主题分。规则放 `SPEC.md`（所有项目都适用）或 `spec/<repo>.md`（只在一个仓库里适用）；稳定事实和已确认的决策放 `MEMORY.md`；操作、构建、部署、排障过程放 `log/YYYY-MM-DD.jsonl`。规则是整份下发的，因为被截断或被索引掉的规则会静默失效——agent 表现得像这条规则不存在，而且没有任何报错；`MEMORY.md` 则按需检索，文档要等搜索命中才进上下文。

DSH 侧由 bundle 提供 `umem` 工具、`/umem` 命令和会话钩子，这几个界面背后都是 `scripts/memory_tool.py` 这一个 Python 程序，所以 shell 里跑的和模型用的是同一套。同一个仓库里还有 Pi 侧的 `@wayblink/using-memory-pi` 2.7.1，和 DSH bundle 一样没有发布；这个 bundle 要求 DSH `>=0.2.2-rc.1`。

仓库 [wayblink/using-memory](https://github.com/wayblink/using-memory)，本机 `~/yard/personal-skills/using-memory`。

### using-kanban

一块事件溯源看板，四个入口共用一份数据：`ukb` CLI、`/ukb` 命令、侧边栏面板、HTTP 服务。卡片在 `someday → todo → doing → review → done` 之间流转；伞卡可以挂着子卡，但伞卡不阻塞子卡。它存在的意义是把「别人也要看见的活」挂出来——不管是人在盯，还是另一个 agent 来认领。

仓库 [wayblink/using-kanban](https://github.com/wayblink/using-kanban)，本机 `~/yard/personal-skills/using-kanban`。远端共享看板的账号在 `<看板目录>/.ukb/accounts.json`，用 scrypt 加每账号参数存哈希，机器令牌同样只存哈希。

### dsh-phrase

那些反复手打的长提示词，存一次，之后从输入框的 chip 里一键插到光标处。增删改都在右侧面板里做，数据就是 `<DSH_HOME>/dsh-phrase.json` 一份 JSON。

仓库 [wayblink/dsh-phrase](https://github.com/wayblink/dsh-phrase)，本机 `~/yard/personal-skills/dsh-phrase`。`package.json` 里没有标 private，但公共 npm 上还没有它（2026-12-08 实测 404），所以仓库 README 里那句 `dsh plugin add dsh-phrase` 要等发布之后才成立；这台机器上装的是指向本地 checkout 的 link。

### dsh-notification-sound

长任务默认是悄无声息地跑完的。这个插件在回合完成、失败或被取消时播不同的声音，连你切走之后还在后台跑的会话也会响；而 subagent、工具步骤、重放的历史记录一律安静。插件自带九种音效，在 **设置 → 通用 → 通知音** 里挑，每一项都能试听。

仓库 [wayblink/dsh-notification-sound](https://github.com/wayblink/dsh-notification-sound)，包 `dsh-notification-sound` 0.1.0，要求 DSH `>=0.2.2-rc.5`、Node `>=20`。源码在 `~/Documents/deepseek-harness/default-workspace/dsh-notification-sound`，不在 `~/yard` 下面——那个 workspace 是要被清理的，所以这是全表唯一一个「源码放在原处不安全」的项目。

### dsh-scripts

右侧栏的脚本管理面板，分两类。`service` 是常驻服务：状态灯、启动/停止/重启、运行时长、实时日志，停止时按进程组杀干净。`task` 跑一次，保留退出码、耗时和完整日志。分组可以新建、拖动排序，也可以作为脚本的拖放目标；Host 还注册了 `script_manager` 工具，模型在对话里能做同样的事。

仓库 [wayblink/dsh-scripts](https://github.com/wayblink/dsh-scripts)，本机 `~/yard/dsh-scripts`。包 `dsh-scripts` 0.1.0，要求 DSH `>=0.2.2-rc.2`。

### dsh-markdown-review

DSH 原生的「第 N 轮改动」审阅页里，Markdown 文件只会显示源码。这个插件加一个预览按钮，把改动渲染成文档，可以在「修改前 / 修改后」之间切换，按 `Esc` 回到 diff。它渲染的是本轮 diff 的快照而不是磁盘上的最新文件，所以局部编辑只显示变更片段，并且会明说这一点，不假装知道全文。

仓库 [wayblink/dsh-markdown-review](https://github.com/wayblink/dsh-markdown-review)，本机 `~/yard/dsh-markdown-review`。包 `@wayblink/dsh-markdown-review` 0.1.0，`engines.dsh` 精确钉在 `0.2.2-rc.5`。它通过 `client.inject` 依赖 DSH 的内部包（`dsh-client-ui-deliverables`、`dsh-client-locale`、`dsh-client-ui-slots`），每次升级 DSH 都得重新验一遍——这是全表最脆的一个。

### dsh-flashcards

一段对话，或者磁盘上的一个文件，变成一组卡在右侧栏里翻：翻面、标「记住了 / 没记住」、打乱、最后只重做错卡。出卡在模型侧，通过 `flashcards` 工具完成；插件只做校验、存储和播放，不会背着你偷偷调模型。卡组属于整个 profile 而不是某个会话，数据在 `~/.dsh/dsh-flashcards.json`。

仓库 [wayblink/dsh-flashcards](https://github.com/wayblink/dsh-flashcards)，本机 `~/yard/dsh-flashcards`。包 `dsh-flashcards` 0.1.0，要求 DSH `>=0.2.2-rc.5`。工具列表在会话开始时装配，装插件之前就已经开着的会话看不到 `flashcards`，得开新会话。

### dsh-synapse

会话地图：根到叶的最长路径作为主干固定在中轴，侧枝左右交替排开，配 minimap 指示当前视口在哪。它把一场很长、分叉很多的对话的形状画出来，而不是让形状埋在滚动位置里。

上游是 [liangmianya/dsh-synapse](https://github.com/liangmianya/dsh-synapse)，我在这条线上加了主干布局、minimap、显式开关和若干修复，并 fork 到 [wayblink/dsh-synapse](https://github.com/wayblink/dsh-synapse)。本机 `~/yard/dsh-synapse` 的 `origin` 指向 fork、`upstream` 指向上游。包 `dsh-synapse` 0.6.0，要求 Node `>=22.19.0`。

## 安装

DSH 插件可以直接从目录安装，所以有一个 checkout 就够了：

```bash
dsh plugin --profile desktop add link:$PWD
```

也可以在 **插件 → 添加插件** 里填 checkout 的绝对路径。link 装法改完即生效：`git pull` 之后刷新页面就能看到。唯一的例外是 `dsh-synapse`，它在公共 npm 上，可以按名字装。

各项目对 `engines.dsh` 的下限不同：using-memory 与 dsh-phrase 是 `0.2.2-rc.1`，dsh-scripts 是 `rc.2`，dsh-notification-sound、dsh-flashcards、dsh-markdown-review 是 `rc.5`（最后一个精确钉死）。

## 未收录

下面这些在本机跑着，但不是我自己写的项目，记一笔免得以后混淆：`dsh-file-review-tab`（上游 `whybebabo`，我 fork 后加了 Markdown 预览）、`DSH-better-sidebar`（omdsh-dev）、`dsh-inline-diff`（Him666233）、`superpowers`（obra）、`ai-berkshire`（xbtlin，其中 `codex-skills` 被我本地改过若干，改动没有归宿）。要用就直接用上游，这些不往索引里搬。

## 维护约定

加新项目时，索引表加一行、项目说明补一节，写清仓库、包名、本机路径，外加一条容易被踩的注意点。项目状态变化（建了远端、fork 完成、归档）时两处一起改、同一个提交里改，避免表格说「在用」、正文说已经没了。仓库改名或迁移只改链接，不删历史。

## License

索引本身没有 license 文件。收录的每个项目都是 MIT：部分仓库带 `LICENSE`，using-memory、dsh-markdown-review、dsh-flashcards 目前根目录没有许可证文件，但三个都在 `package.json` 里声明了 MIT。
