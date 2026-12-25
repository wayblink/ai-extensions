# 配置说明

## 文件与职责

`skill.config.json` 是 converge 自有的数据文件，由根 Agent 在运行时读取。DSH 不会自动把它渲染成设置页面或 GUI 表单；修改配置就是修改这个 JSON 文件，或在任务中用自然语言明确覆盖。根 Agent 必须把读取和解释结果呈现在会话中，并将最终生效值保存为本次运行的 `02-config-resolved.json`，不能只看默认值就开跑。

默认配置：

```json
{
  "writer": {"provider": null, "model": null},
  "reviewers": [],
  "maxRounds": 3,
  "reviewOnly": false,
  "consecutivePassesRequired": 1,
  "allowSameModel": false,
  "language": "zh-CN",
  "outputDir": "files/converge"
}
```

## 字段格式

| 字段 | 类型与取值 | 含义 |
|---|---|---|
| `writer.provider` / `writer.model` | 字符串或 `null` | 主笔的实际 provider/model。两者同时为 `null` 表示继承当前有效模型；只填一个不完整值属于配置错误 |
| `reviewers` | 对象数组 | 每项含 `provider` 与 `model` 字符串；空数组表示运行时选择 |
| `maxRounds` | 正整数 | 最多进行多少次完整评审，不是修订次数；默认 3 |
| `reviewOnly` | 布尔值 | 只评审、不创建作者修订；默认 `false`。用户明确要求只评审时视为 `true`，生效 `maxRounds=1` |
| `consecutivePassesRequired` | 正整数 | 全部评审必须连续多少次同时 PASS 才收敛；默认 1，且不应大于 `maxRounds` |
| `allowSameModel` | 布尔值 | 是否允许作者与评审同 provider/model；默认 `false` |
| `language` | BCP 47 语言标签 | 交付与评审正文语言；默认 `zh-CN`，证据引用可保留原文 |
| `outputDir` | 相对或绝对路径 | 本次运行的落盘目录；相对路径以任务工作目录为基准，默认 `files/converge` |

### 运行时模型目录与概念示例

下面只是格式示例，`<provider-id>`、`<model-id>`、`<reviewer-provider-id>` 和 `<reviewer-model-id>` 都是占位符，**不是可用模型名，必须用 `list_subagent_models` 返回的实际目录替换**。不要把示例原样传给 `subagent`。

```json
{
  "writer": {
    "provider": "<provider-id>",
    "model": "<model-id>"
  },
  "reviewers": [
    {
      "provider": "<reviewer-provider-id>",
      "model": "<reviewer-model-id>"
    }
  ],
  "maxRounds": 3,
  "consecutivePassesRequired": 1,
  "allowSameModel": false,
  "language": "zh-CN",
  "outputDir": "files/converge"
}
```

`writer` 保留 `null` 时，根 Agent 先确定当前会话实际有效的 provider/model，再核对该组合出现在模型目录中。`reviewers` 为空时，从目录中选择至少一个与作者不同的 provider/model；有多个评审时逐个校验并尽量避免重复。目录中找不到合适评审，或无法确定继承模型时，暂停并询问用户，不猜、不静默降级为同模型。

若会话没有 `list_subagent_models`，不要假设可以自动发现模型。只有用户明确提供完整 provider/model，且当前子 Agent 后端支持 `send_message` 续聊时，才能以 `modelDiscovery: user_supplied` 继续。缺少 `subagent`、`send_message`、`wait_agent` 或可续聊后端时，状态为 `blocked_delegation`。

## 自然语言覆盖

用户可以用自然语言修改任意配置项，例如“最多只评审两次”“用三个评审”“改成英文输出”“这轮允许作者和评审同模型”。覆盖优先级为：当前任务中用户明确、具体的指令高于配置文件；配置文件高于代码默认值。自然语言有歧义、只给模型名但无法判断 provider、或让两个字段互相矛盾时，先问清楚，不能自行猜测。

允许同模型必须是用户对本次运行的明确许可；“随便找个模型看看”不算。许可后仍要在配置快照和每次评审顶部记录 `independence: non_independent`，最终说明这不是独立多模型审查。未许可时同 provider/model 组合直接拒绝，状态为 `blocked_config`。

自然语言覆盖不修改原 `skill.config.json`，只写入本次运行的 `02-config-resolved.json`。若用户要求以后都使用某配置，再明确修改 skill 的配置文件。

## 模型不可用与调用失败

运行时必须用 `list_subagent_models` 核对 provider/model，而不是相信配置文件或模型名称看起来合理。模型不在目录中、授权缺失、调用报错、超时、402 或额度不足时：

1. 保存实际错误、发生阶段和已经完成的文件，不补造评审原文。
2. 最终状态记为 `blocked_model`；配置无法形成合法组合时记为 `blocked_config`。
3. 向用户说明缺少什么，并给出可执行选择：换一个已存在的 provider/model、补充额度、减少评审数量，或明确允许非独立同模型评审。
4. 用户替换模型后，从未完成阶段继续；已经过时的评审必须对新版本重做，不能拼接成一次“完整评审”。

根 Agent 的自评不能替代评审；失败不能算 PASS，也不能算 CHANGES，因为没有真实评审意见。

`wait_agent` 返回 `timedOut:true` 只表示本次等待到期，子 Agent 可能仍在正常运行。它不是模型失败，不得因此写 `blocked_model`。根 Agent 应继续等待、结束回合等完成通知，或检查子 Agent 状态；只有明确失败通知、工具错误、用户取消或确认无法恢复的缺席才中止。

## 轮数口径

`maxRounds=N` 表示最多 N 次**完整评审**。初稿是第 1 版方案，不计轮。每轮包括向所有评审发出当前版本并收齐有效结果；任一评审失败则该轮未完成。初稿后作者最多修订 N−1 次，所以：

| 配置 | 初稿 | 评审 | 作者修订 |
|---|---|---|---|
| `maxRounds=1` | 1 次 | 最多 1 次 | 0 次 |
| `maxRounds=3` | 1 次 | 最多 3 次 | 最多 2 次 |
| `maxRounds=3`，`consecutivePassesRequired=2` | 1 次 | 至少 2 次、最多 3 次 | 视评审结果，最多 2 次 |

连续 PASS 只统计“全部评审同时 PASS、历史阻塞项闭环、标准未降低”的轮次。任一 CHANGES 都会把计数清零。若第 N 轮全部 PASS 但连续次数仍不够，状态仍是 `max_rounds_reached`，不是 `converged`。`consecutivePassesRequired > maxRounds` 无法达成，应在执行前指出并让用户调整。

## 文件布局与可恢复性

建议每次运行使用独立目录，避免覆盖前次证据：

```text
<outputDir>/
  00-task.md
  01-acceptance.md
  02-config-resolved.json
  draft-v1.md
  round-01-review-R.md
  round-01-author-response.md
  draft-v2.md
  round-02-review-R.md
  ...
  status.md
```

评审编号 `R` 与配置快照中的评审顺序一致。每份评审必须写明所评版本、实际 provider/model、独立性、PASS/CHANGES、逐项阻塞状态和证据。中断后先读取 `status.md`、配置快照和最新稿件，再从第一个未完成阶段继续；不得丢失已经保存的原文。

`status.md` 不是最终才创建：每轮开始、每位评审完成后、收齐评审后、作者修订后都要更新。至少记录 `currentRound`、`currentDraft`、`consecutivePasses`、`openBlockers`、`nextStage` 和文件哈希；每位评审单独记录 `pending/completed` 及其评审文件哈希。恢复时只续跑未完成的评审，不得重发或覆盖已完成原文，也不重复评审已经完成的轮次。已有稿件作为 `draft-v1.md` 时，额外记录原始路径和哈希；`maxRounds=1` 不创建作者。用户明确要求“只评审、不修订”时，快照记 `reviewOnly=true` 且生效 `maxRounds=1`，CHANGES 也直接以 `max_rounds_reached` 结束。
