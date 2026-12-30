# ai-extensions

[English](README.md) · [中文](README.zh-CN.md)

> 一页看全：我日常在用的 DeepSeek Harness skill、插件与 CLI。

下面每个项目都是为我自己的一套工作流写的，而且现在仍然装在这台机器上。这个仓库主要解决一件事——记得住：想找「任务跑完会响一声的那个插件」或者「看板 CLI」，在一屏里就能找到，不必翻十几个 checkout。大多数扩展只在这里保留索引，代码各自在独立仓库；`converge` 是例外，它的完整 skill 源码直接放在 [`skills/converge/`](skills/converge/SKILL.md)，便于统一维护和分发。

## 索引

| 项目 | 类型 | 用途 | 包 | 状态 |
|---|---|---|---|---|
| [using-memory](#using-memory) | skill + DSH bundle | 跨会话记忆：规则进 `SPEC.md`、事实进 `MEMORY.md`、操作进 `log/`，文档按需检索 | `@wayblink/using-memory-dsh` 0.1.0 | 在用 |
| [KanbanPlus](#kanbanplus) | skill + DSH bundle + CLI | 共享看板，以及 `/kb-loop` 多模型持续并发交付循环；CLI、MCP、HTTP、Web UI 与各 Harness 适配共用一块事件溯源板 | `@wayblink/kanbanplus-dsh` 0.3.0 | 在用 |
| [converge](#converge) | skill（源码内嵌） | 三堂会审：主笔与独立评审多轮修改、复核，直到方案收敛或达到轮数上限 | 无 npm 包 · 1.0.0 | 在用 |
| [dsh-phrase](#dsh-phrase) | DSH 插件 | 把常打的长句存下来，一键插进输入框 | `dsh-phrase` 0.3.0 | 在用 |
| [dsh-notification-sound](#dsh-notification-sound) | DSH 插件 | 完成与失败的提示音，长任务不再悄无声息地结束 | `dsh-notification-sound` 0.1.0 | 在用 |
| [dsh-scripts](#dsh-scripts) | DSH 插件 | 右侧栏里管理一次性任务与常驻服务 | `dsh-scripts` 0.1.0 | 在用 |
| [dsh-markdown-review](#dsh-markdown-review) | DSH 插件 | 原生「第 N 轮改动」审阅面板里的 Markdown 预览 | `@wayblink/dsh-markdown-review` 0.1.0 | 在用 |
| [dsh-flashcards](#dsh-flashcards) | DSH 插件 | 把对话或文档变成右侧栏可翻的闪卡 | `dsh-flashcards` 0.1.0 | 在用 |
| [dsh-pdf-toc](#dsh-pdf-toc) | DSH 插件 | 内置 PDF 预览的书签目录跳转与页面链接点击 | `dsh-pdf-toc` 0.1.0 | 在用 |
| [dsh-feishu-sync](#dsh-feishu-sync) | DSH 插件 | 把飞书群聊同步到本机 SQLite，右侧栏按群浏览、搜索 | `dsh-feishu-sync` 1.2.1 | 在用 |
| [dsh-workbench](#dsh-workbench) | DSH 插件 | 把当前插件与配置存成工作台模板，一键切换整套形态（编程 / 视频创作），支持导出导入 | `dsh-workbench` 0.2.0 | 在用 |
| [dsh-cua-idle-foreground](#dsh-cua-idle-foreground) | DSH 插件 | 电脑操作只在用户空闲时用前台，用户活跃时只用后台 | `dsh-cua-idle-foreground` 1.0.0 | 在用 |
| [dsh-humanizer-arena](#dsh-humanizer-arena) | DSH 插件 | 文风擂台：同一文档交给多个已装 humanizer 技能改写，盲评并按文体记战绩 | `dsh-humanizer-arena` 0.2.0 | 在用 |
| [dsh-weird-name](#dsh-weird-name) | DSH 插件 | 右侧栏怪名字生成器：地名 + 形容词 + 名词 + 版本，抽过不重复，1% 概率出幸运无版本款 | `dsh-weird-name` 1.1.0 | 在用 |

版本是各仓库 `package.json` 今天声明的值，不等于 registry 上有什么：截至 2026-12-30，表里只有 KanbanPlus 的 `kanbanplus` 与 `@wayblink/kanbanplus-dsh`（均 0.3.0）发布在公共 npm 上，其余都要从 checkout 装——`dsh plugin --profile desktop add link:$PWD`，或在 **插件 → 添加插件** 里填绝对路径。表里写包名，是为了让你在某个 profile 的 `node_modules` 里能认出它，不是暗示 `npm install` 能装到。注意本机的 `dsh-workbench` 是 private 包（0.2.0）；npm 上同名的 `dsh-workbench` 0.16.1 是 [lee259/dsh-workbench](https://github.com/lee259/dsh-workbench) 的另一个项目（右侧文件工作区），不是这个。

## 产品说明

### using-memory

<img src="assets/screenshots/using-memory.png" width="720">

记忆按「什么时候必须生效」分层，而不是按主题分。规则放 `SPEC.md`（所有项目都适用）或 `spec/<repo>.md`（只在一个仓库里适用）；稳定事实和已确认的决策放 `MEMORY.md`；操作、构建、部署、排障过程放 `log/YYYY-MM-DD.jsonl`。规则是整份下发的，因为被截断或被索引掉的规则会静默失效——agent 表现得像这条规则不存在，而且没有任何报错；`MEMORY.md` 则按需检索，文档要等搜索命中才进上下文。

DSH 侧由 bundle 提供 `umem` 工具、`/umem` 命令和会话钩子，这几个界面背后都是 `scripts/memory_tool.py` 这一个 Python 程序，所以 shell 里跑的和模型用的是同一套。同一个仓库里还有 Pi 侧的 `@wayblink/using-memory-pi` 2.7.1，和 DSH bundle 一样没有发布。

**仓库** [wayblink/using-memory](https://github.com/wayblink/using-memory) · **本机** `~/yard/personal-skills/using-memory` · **包** `@wayblink/using-memory-dsh` 0.1.0 · **DSH** `>=0.2.2-rc.1`

### KanbanPlus

<img src="assets/screenshots/kanbanplus.png" width="720">

一块事件溯源看板，入口有：`kb` CLI（同时提供 `kanbanplus` 命令，旧名 `ukb` 保留为别名）、`/kb` 命令（别名 `/ukb`）、侧边栏面板、MCP、HTTP/SSE 与 Web UI，另有 Claude Code、Codex、Pi、opencode 的适配。卡片在 `someday → todo → doing → review → done` 之间流转；伞卡可以挂着子卡，但伞卡不阻塞子卡。配合 `/kb-loop` 技能，单个项目的看板就是一条槽位驱动的多模型交付流水线：orchestrator 统筹依赖与 worktree 隔离，dev/fix 子代理并行开发，独立只读 review 模型守住每一张卡的 `done` 门禁。

**仓库** [wayblink/kanbanplus](https://github.com/wayblink/kanbanplus) · **本机** `~/yard/personal-skills/using-kanban`（目录名沿用旧名） · **包** `@wayblink/kanbanplus-dsh` 0.3.0 · **CLI** `kanbanplus` 0.3.0（npm） · **DSH** `>=0.2.2-rc.1` · **共享看板** 账号在 `<看板目录>/.ukb/accounts.json`（存储目录仍叫 `.ukb`），用 scrypt 加每账号参数存哈希，机器令牌同样只存哈希。

### converge

三堂会审是一个多模型方案迭代 skill：主笔先写方案，一个或多个不同模型独立评审，主笔逐条回应并修订，原评审复核，直到所有评审连续通过或达到最大评审轮数。轮数触顶不会算通过；同模型默认拒绝；每轮方案、评审原文和主笔回应都会落盘。

源码在本仓库 [`skills/converge/`](skills/converge/SKILL.md)，包含默认配置、提示词模板与 12 个行为评测场景。安装时把整个 `converge` 目录复制到某个 profile 的 skill 根目录，例如 `~/.dsh/skills/`；它是普通文件系统 skill，不需要 npm 包或 DSH bundle。模型与轮数在 [`skill.config.json`](skills/converge/skill.config.json) 中配置，也可以用自然语言在单次任务里覆盖。

**本机** `~/.dsh/skills/converge` · **版本** 1.0.0 · **验证** SkillForge 静态检查通过，并已完成一次 Step 5 主笔、DeepSeek V4.1 Flash 评审的两轮真实会审。

### dsh-phrase

<img src="assets/screenshots/dsh-phrase.png" width="720">

那些反复手打的长提示词，存一次，之后从输入框的 chip 里一键插到光标处。增删改都在右侧面板里做，数据就是 `<DSH_HOME>/dsh-phrase.json` 一份 JSON。

`package.json` 里没有标 private，但公共 npm 上还没有它（2026-12-08 实测 404），所以仓库 README 里那句 `dsh plugin add dsh-phrase` 要等发布之后才成立；这台机器上装的是指向本地 checkout 的 link。

**仓库** [wayblink/dsh-phrase](https://github.com/wayblink/dsh-phrase) · **本机** `~/yard/personal-skills/dsh-phrase` · **包** `dsh-phrase` 0.3.0 · **DSH** `>=0.2.2-rc.1`

### dsh-notification-sound

<img src="assets/screenshots/dsh-notification-sound.png" width="720">

长任务默认是悄无声息地跑完的。这个插件在回合完成、失败或被取消时播不同的声音，连你切走之后还在后台跑的会话也会响；而 subagent、工具步骤、重放的历史记录一律安静。插件自带九种音效，在 **设置 → 通用 → 通知音** 里挑，每一项都能试听。

源码在 `~/Documents/deepseek-harness/default-workspace/dsh-notification-sound`，不在 `~/yard` 下面——那个 workspace 是要被清理的，所以这是全表唯一一个「源码放在原处不安全」的项目。

**仓库** [wayblink/dsh-notification-sound](https://github.com/wayblink/dsh-notification-sound) · **包** `dsh-notification-sound` 0.1.0 · **DSH** `>=0.2.2-rc.5` · **Node** `>=20`

### dsh-scripts

<img src="assets/screenshots/dsh-scripts.png" width="720">

右侧栏的脚本管理面板，分两类。`service` 是常驻服务：状态灯、启动/停止/重启、运行时长、实时日志，停止时按进程组杀干净。`task` 跑一次，保留退出码、耗时和完整日志。分组可以新建、拖动排序，也可以作为脚本的拖放目标；Host 还注册了 `script_manager` 工具，模型在对话里能做同样的事。

**仓库** [wayblink/dsh-scripts](https://github.com/wayblink/dsh-scripts) · **本机** `~/yard/dsh-scripts` · **包** `dsh-scripts` 0.1.0 · **DSH** `>=0.2.2-rc.2`

### dsh-markdown-review

<img src="assets/screenshots/dsh-markdown-review.png" width="720">

DSH 原生的「第 N 轮改动」审阅页里，Markdown 文件只会显示源码。这个插件加一个预览按钮，把改动渲染成文档，可以在「修改前 / 修改后」之间切换，按 `Esc` 回到 diff。它渲染的是本轮 diff 的快照而不是磁盘上的最新文件，所以局部编辑只显示变更片段，并且会明说这一点，不假装知道全文。

它通过 `client.inject` 依赖 DSH 的内部包（`dsh-client-ui-deliverables`、`dsh-client-locale`、`dsh-client-ui-slots`），每次升级 DSH 都得重新验一遍——这是全表最脆的一个。

**仓库** [wayblink/dsh-markdown-review](https://github.com/wayblink/dsh-markdown-review) · **本机** `~/yard/dsh-markdown-review` · **包** `@wayblink/dsh-markdown-review` 0.1.0 · **DSH** 钉在 `0.2.2-rc.5`

### dsh-flashcards

<img src="assets/screenshots/dsh-flashcards.png" width="720">

一段对话，或者磁盘上的一个文件，变成一组卡在右侧栏里翻：翻面、标「记住了 / 没记住」、打乱、最后只重做错卡。出卡在模型侧，通过 `flashcards` 工具完成；插件只做校验、存储和播放，不会背着你偷偷调模型。卡组属于整个 profile 而不是某个会话，数据在 `~/.dsh/dsh-flashcards.json`。

工具列表在会话开始时装配，装插件之前就已经开着的会话看不到 `flashcards`，得开新会话。

**仓库** [wayblink/dsh-flashcards](https://github.com/wayblink/dsh-flashcards) · **本机** `~/yard/dsh-flashcards` · **包** `dsh-flashcards` 0.1.0 · **DSH** `>=0.2.2-rc.5`

### dsh-pdf-toc

<img src="assets/screenshots/dsh-pdf-toc.png" width="720">

内置 PDF 预览把页面画出来了，但既没有目录，也不认页面上的链接标注。这个插件在预览工具栏加一个「目录」按钮：点开是 PDF 的书签大纲，选一条就跳到对应页（面板随即收起）；页内 Link 标注叠成透明热区——印刷体目录页、交叉引用都能点，外部链接在新窗口打开。

解析在插件的 Host 半边完成（`POST /api/dsh-pdf-toc/parse`，pdfjs-dist），不出本机。它依赖内置预览的内部 DOM 标记，DSH 升级要重新验；而且只增强内置 PDF 渲染器，Office 转出的 PDF 没有这个按钮。

**仓库** [wayblink/dsh-pdf-toc](https://github.com/wayblink/dsh-pdf-toc) · **本机** `~/Documents/deepseek-harness/default-workspace/dsh-pdf-toc` · **包** `dsh-pdf-toc` 0.1.0 · **DSH** `0.3.0-rc.3`

### dsh-feishu-sync

<img src="assets/screenshots/dsh-feishu-sync.png" width="720">

把飞书群消息同步到本机 SQLite，在 DSH 右侧栏里按群看聊天记录、搜索和回看历史。每 30 秒检查一次，只拉取到期的群；支持按群设置 1 分钟到 1 小时的同步频率、增量同步和全量回填、图片点开查看、撤回提示与多关键词搜索。数据全在本机 `~/.feishu-sync/`。添加群不需要找 `oc_` 群 ID：先把 lark-cli 的机器人拉进群，再在「添加群」的候选列表里选中它；插件里还有一页使用说明，中英文界面按 DSH 语言切换。

**仓库** [wayblink/dsh-feishu-sync](https://github.com/wayblink/dsh-feishu-sync) · **本机** `~/Documents/deepseek-harness/default-workspace/feishu-sync/dsh-plugin` · **包** `dsh-feishu-sync` 1.2.1 · **DSH** `>=0.2.2-rc.1`

### dsh-workbench

<img src="assets/screenshots/dsh-workbench.png" width="720">

给 DSH 的 profile 加一个「工作台」面板：把当前启用的组合包列表与 `cordis.patch.yml` 原文存成模板，一键切换整套形态，比如「编程」和「视频创作」。模板可导出 / 导入，分享版会自动清掉疑似密钥的字段并列出被移除的路径，完整备份则保留明文密钥；切换写回 profile 后由 HMR 热重组合，组合失败会恢复原文件与原运行配置。不保存 `node_modules` 与依赖版本、凭据、会话、附件，以及各插件自己存在 `~/.dsh/` 下的数据；工作台之间共用同一个 profile 的 `node_modules`。注意 npm 上的同名 `dsh-workbench`（lee259/dsh-workbench 0.16.1）是另一个项目，本机这个是 private 0.2.0。

**本机** `~/Documents/deepseek-harness/default-workspace/dsh-workbench` · **包** `dsh-workbench` 0.2.0（private，仅本地）

### dsh-cua-idle-foreground

给 Computer Use 装一个 `ctx.tools.guard()`：`activate`、`show` 和 `useSystemInput: true` 只在用户最近 `idleSeconds` 秒（默认 60，0 表示关闭）内没有键鼠输入时放行，否则在派发前拒绝并返回 `CUA_USER_ACTIVE`；无障碍读取、截图、后台启动应用，以及不带 `useSystemInput` 的定向点击 / 输入等后台操作始终允许。空闲时长由随包的原生小工具读取 macOS CoreGraphics（不需要额外权限），每次前台调用重新判断，不留持续授权；被拒时提示模型不要死循环重试或绕过守卫。源码只在本机 workspace，没有单独远端。

**本机** `~/Documents/deepseek-harness/default-workspace/dsh-cua-idle-foreground` · **包** `dsh-cua-idle-foreground` 1.0.0（private，仅本地） · **DSH** `>=0.4.0-rc.1 <0.5.0`

### dsh-humanizer-arena

「文风擂台」：把同一篇原文（直接粘贴、上传 `.txt/.md/.html/.docx/.pdf` 或贴文章链接抓正文，上限 2 万字）同时交给 2–6 个已安装的写作 / 去 AI 味技能，用同一个当前默认模型并发改写，默认盲评投票，再按目标文体累计每个技能的胜率。每张结果卡附数字保留提醒、长度比例与截断提示，不做自动打分；一次最多 6 个技能、最多等 4 分钟，不支持中途取消，模型固定为当前默认模型。记录落在 `~/.dsh/humanizer-arena/runs/`，只存本机。

**本机** `~/Documents/deepseek-harness/default-workspace/dsh-humanizer-arena` · **包** `dsh-humanizer-arena` 0.2.0（private，仅本地） · **DSH** `>=0.4.0-rc.1 <0.5.0` · **Node** `>=20`

### dsh-weird-name

右侧栏的「怪名字」小工具：把地名、形容词、名词和版本随机拼成一个名字，同一个浏览器里抽过的不再重复，每次抽卡有 1% 概率抽中不带版本号的「幸运无版本款」。可一次抽 10 个、复制当前或记录、按最新在前保留最近 60 条记录并清空；没有网络请求，也没有 Host 工具。入口只有右侧栏卡片。

**本机** `~/Documents/deepseek-harness/default-workspace/dsh-weird-name` · **包** `dsh-weird-name` 1.1.0（private，仅本地） · **DSH** `>=0.4.0-rc.1 <0.5.0` · **Node** `>=20`
