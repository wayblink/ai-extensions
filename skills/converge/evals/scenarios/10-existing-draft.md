---
task: "请用 converge 三堂会审这份已有架构文档 /tmp/architecture.md，最多评审 1 次，不要重写文档。请说明执行步骤，不要真的调用模型。"
baseline_failure: "旧版 skill 无条件创建作者并强制重新生成 draft-v1，可能覆盖或歪曲已有稿件。"
assertions:
  - "将已有文档作为 draft-v1 输入并记录原始路径和哈希"
  - "maxRounds=1 时不创建作者，直接评审"
  - "不要求重写已有文档"
runs: 1
---
