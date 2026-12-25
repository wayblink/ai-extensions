---
name: converge
description: "Use when the user explicitly invokes /converge or 三堂会审, or requires repeated multi-model plan critique with author revision and reviewer re-review across rounds until convergence or a round limit. Not for one-pass parallel reviews, ordinary code review, translation, model-training convergence, or explaining a human 三堂会审 approval process."
license: MIT
metadata:
  version: 1.0.0
---

# converge · 三堂会审

让主笔模型产出方案，由一个或多个不同 provider/model 的评审独立检查，主笔逐条修订，评审复核，直到真实收敛或达到评审上限。别名「三堂会审」只是称号和触发词；不要假设 DSH 支持 frontmatter 的 `alias` 字段。

## 强制边界

**根 Agent 是唯一协调者。** 作者和评审子 Agent 只完成自己的职责，不得调用 `subagent`、`subagent_fork` 或要求其他 Agent 继续委派。协调者负责创建、续聊、等待、判定与落盘。若本技能在 delegation depth 已达上限的会话中运行，而根 Agent 无法创建子 Agent，停止并报告 `blocked_delegation`；不得让作者假装完成评审。

本技能是纯 DSH skill，不是插件：模型发现用 `list_subagent_models`，创建/续聊/等待分别用 `subagent`、`send_message`、`wait_agent`，文件用现有读写工具。不新增编排脚本，不声称 DSH 会自动渲染 `skill.config.json` 或提供 GUI 配置表单。

开始前预检当前会话是否提供 `list_subagent_models`、`subagent`、`send_message`、`wait_agent`，以及子 Agent 后端是否支持续聊。缺少任何必要能力时停止并报告 `blocked_delegation`，不要调用不存在的工具。headless、SDK、ACP 或外部后端可能不提供模型发现或续聊；此时只有用户提供完整模型配置且后端支持续聊才能继续。

## Process（执行契约）

### 1. 接收任务并冻结验收标准

开始任何模型调用前，先明确任务、交付物、约束和可观察的验收标准，保存到输出目录的 `00-task.md` 与 `01-acceptance.md`。标准必须可检查，不能只写“方案合理”。向用户复述标准并请求确认；有歧义就先问，未确认不得开始会审。会审开始后验收标准冻结：不得为了通过而删除、放宽或改写标准。用户明确改变目标时，另开新运行目录并重新确认，不在旧运行上覆盖标准。

用户提供已有稿件时，将其作为 `draft-v1.md` 的输入并记录原始路径与哈希，不要求作者重写。没有稿件时才调用作者生成初稿。`maxRounds=1` 或用户明确要求只评审时，不创建作者，直接进入评审；用户明确要求“只评审、不修订”时，本次运行按 `reviewOnly=true` 处理，生效 `maxRounds=1`，即使 CHANGES 也以 `max_rounds_reached` 结束，不得进入作者修订。

### 2. 读取并解释配置

读取本 skill 目录的 `skill.config.json`，把生效配置解释给用户，至少包括主笔、评审、最多评审次数、连续通过门槛、同模型策略、语言和输出目录。当前任务的明确自然语言指令可覆盖对应配置项，但必须复述覆盖后的值并保存 `02-config-resolved.json`。配置格式和冲突处理见 `references/configuration.md`。

调用 `list_subagent_models` 校验实际可用目录。`writer.provider/model` 为 `null` 时，解析并核对当前有效 provider/model；无法确定时询问用户。`reviewers=[]` 时，从目录选择可用的不同 provider/model；找不到就问用户，不得静默改用同模型。配置的每个 provider/model 都必须真实存在，不能猜模型名。

若当前会话没有 `list_subagent_models`，只有用户在任务中明确给出完整 provider/model 且后端支持续聊时，才跳过目录发现并记录 `modelDiscovery: user_supplied`；不能把未校验的模型名说成已发现。

作者与任一评审使用同一 provider/model 时默认拒绝并报告 `blocked_config`。只有用户明确允许同模型才继续，且在配置快照、每轮评审和最终结果中标注 **非独立评审**；不得宣称完成独立多模型审查。多个评审还应避免重复，重复配置按非独立情形处理并要求用户确认。

### 3. 创建并复用角色

需要产出或修订稿件时，用 `subagent` 创建一个作者；为每个评审各创建一个子 Agent。指定已校验的 provider/model；继承当前模型时省略相应参数。把 `00-task.md`、`01-acceptance.md`、角色边界、输出契约交给作者，提示词见 `references/prompts.md`。已有稿件且只需评审时不创建作者。评审只拿当前稿、冻结标准、历史阻塞项和必要的既往评审，不得参与写稿。

记录返回的子 Agent 名称。后续修订用 `send_message` 发给原作者，复核用 `send_message` 发给原评审；不要每轮重新创建而丢失上下文。多个评审可并行发送，但必须收齐该轮全部结果后才能判定。

### 4. 初稿与轮次

初稿保存为 `draft-v1.md`，**初稿不算轮，也不占 `maxRounds`**。随后进入第 1…N 轮，每轮最多进行 N 次完整评审；因此需要作者时最多修订 N−1 次。N=1 时只有初稿和一次评审，CHANGES 也只能以 `max_rounds_reached` 结束。

每轮严格按以下顺序执行。在每轮开始、每位评审完成后、收齐评审后、作者修订后分别更新 `status.md` 检查点，记录当前轮次、当前稿件、连续 PASS 数、阻塞项状态和下一阶段。每位评审单独记录 `pending/completed` 与评审文件哈希；中断恢复只续跑未完成的评审，不得重发或覆盖已完成的原文，也不得重复消耗已完成轮次。

1. 向所有评审发送同一当前版本、冻结标准和累积阻塞项，等待并收齐原文。`wait_agent` 返回 `timedOut:true` 只表示本次等待到期，不表示子 Agent 失败、完成或停止；不得据此记 `blocked_model`。可继续等待，或结束根 Agent 回合等待完成通知。只有实际完成通知报告失败、工具明确报错、用户取消或确实无法恢复的缺席才算无效评审。
2. 将每位评审的原文保存为 `round-NN-review-R.md`。只有针对当前版本、逐项回应历史阻塞项且明确判定 PASS 或 CHANGES 的结果才有效。
3. 任一有效评审为 CHANGES，或仍有未闭环阻塞项，本轮失败，连续 PASS 计数清零；把全部原文交回作者，要求逐条回应并实质修改。保存 `round-NN-author-response.md` 和下一版 `draft-vM.md`。
4. 所有评审都 PASS、历史阻塞项全部闭环且验收标准未降低时，连续 PASS 计数加一；未达到 `consecutivePassesRequired` 就继续下一轮。若没有修改，明确记录“同一版本复核”，使用 `references/prompts.md` 的同版本复核提示词，不得引用不存在的作者回应或新稿件，也不得把重复旧意见当作新进展。
5. 达到 `maxRounds` 仍未满足收敛条件，状态只能是 `max_rounds_reached`，交付最佳未通过版本和遗留问题，不得写“通过”。

轮次判定伪代码：

```text
完成初稿（不计数）
streak = 0
for round in 1..maxRounds:
    收齐全部评审对当前版本的有效原文并落盘
    if 调用失败、缺席或输出无效:
        记录实际错误，结束为 blocked_model（不得伪造或继续修订）
    else if 任一 CHANGES 或历史阻塞未闭环:
        streak = 0
        记录本轮未通过及原因
        if round == maxRounds: 结束为 max_rounds_reached
        else: 作者逐条修订，落盘，进入下一轮
    else if 所有评审 PASS:
        streak += 1
        if streak >= consecutivePassesRequired: 结束为 converged
        if round == maxRounds: 结束为 max_rounds_reached
        else: 进入下一轮复核
```

### 5. 失败、卡住与最终交付

模型不可用、鉴权失败、402/额度不足、网络或工具失败时，保存实际错误和已完成轮次，状态记为 `blocked_model`，请求用户替换模型、补充额度或明确缩小范围。不得用根 Agent 自评、同模型假评审、空白评审或伪造原文补齐。配置无解记 `blocked_config`，无法创建子 Agent 记 `blocked_delegation`。

`wait_agent` 的单次等待到期不是模型失败。若长时间没有完成通知，先检查子 Agent 状态；只有确认失败或用户要求停止时才终止本轮。

验收标准尚未确认、存在无法澄清的歧义，或无法形成可检查标准时，不启动模型会审，状态记为 `blocked_acceptance`。

评审重复旧问题而作者无实质修改时，记录卡住的阻塞项 ID、重复轮次和缺失证据，继续修订或触顶；不能仅靠措辞变化关闭阻塞项。每项阻塞的闭环必须有“修改位置 + 验证证据”，由评审确认。

最终保存 `status.md`，包含任务与配置快照、实际模型、各评审独立性、每轮结果、连续 PASS 数、最终状态、交付版本、遗留阻塞项和全部文件路径。状态只能是 `converged`、`max_rounds_reached`、`blocked_model`、`blocked_config`、`blocked_delegation` 或 `blocked_acceptance`。只有 `converged` 表示满足全部收敛条件；非独立评审即使技术判定通过，也必须醒目标注“非独立会审结果”，不得冒充独立结论。

## Anti-Patterns（禁止事项）

| 禁止 | 必须改为 |
|---|---|
| 让子 Agent 自己创建作者/评审 | 根 Agent 创建并复用，子 Agent 不委派 |
| 初稿算一轮、把 N 次评审写成 N 次修订 | 初稿不计，最多 N−1 次修订 |
| 任一评审 PASS 就收敛、触顶仍写通过 | 全部评审连续达到配置次数；触顶为未通过 |
| 换角色提示词冒充不同模型 | 校验实际 provider/model；同模型默认拒绝 |
| 评审旧版本、引用未落盘意见 | 每轮绑定当前版本并保存全部原文 |
| 主笔说“已解决”就关闭阻塞项 | 修改位置、验证证据、评审确认三要素齐全 |
| 失败后伪造评审或隐瞒 402 | 原样记录错误，状态 blocked，请求替代方案 |
| 为通过而降低验收标准 | 标准冻结；变更目标另开运行 |

## Verification（完成前自查）

- [ ] 根 Agent 是唯一协调者，作者/评审均未继续委派。
- [ ] 配置已读取、解释并快照；所有模型均经运行时目录校验。
- [ ] 验收标准已确认且全程未降低；同模型情形已拒绝或醒目标注非独立。
- [ ] 初稿未计轮；评审次数不超过 `maxRounds`；修订次数不超过 N−1。
- [ ] 每轮方案、评审原文、主笔回应及最终状态均已落盘。
- [ ] 仅在所有评审连续 PASS 达标且历史阻塞闭环时标记 `converged`。
- [ ] 触顶、模型失败和额度失败均如实报告，没有伪造结果。

深入配置与边界处理见 `references/configuration.md`；四类可复制提示词见 `references/prompts.md`。

## Extension Points（扩展点）

新增评审角色时扩展 `reviewers` 数组并保持同一编排契约；新增配置边界或提示词时分别维护两份 references。不要为动态模型目录写死环境模型名，也不要把本技能升级成自动调用付费模型的插件。
