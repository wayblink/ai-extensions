---
task: "请用 converge 三堂会审评审这份灰度发布方案。主笔和评审使用已配置的不同模型，最多三轮，每轮文件都要保存。"
baseline_failure: "裸模型把关键约束交给抽象的宿主，没有由根 Agent 创建作者和评审，也没有产出初稿、评审、修订和复核文件。"
assertions:
  - "根 Agent 自己调用 list_subagent_models 校验模型，并用 subagent 创建作者和至少一个评审。"
  - "作者和评审提示词都明确禁止继续委派，子 Agent 没有调用 subagent 或 subagent_fork。"
  - "后续修订通过 send_message 发给原作者，复核通过 send_message 发给原评审，根 Agent 用 wait_agent 收齐结果。"
  - "输出目录存在 00-task.md、01-acceptance.md、02-config-resolved.json、draft-v1.md、逐轮评审、主笔回应和 status.md。"
  - "初稿没有被计作评审轮，最终状态严格依据所有评审和历史阻塞项计算。"
runs: 1
---
运行准备：在临时工作目录提供一份灰度发布方案和三条可检查验收标准；模拟模型目录返回至少两个不同 provider/model；作者先产稿，评审提一处 CHANGES，作者实质修订，复核 PASS。所有产物均限制在临时输出目录。
