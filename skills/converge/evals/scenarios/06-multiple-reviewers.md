---
task: "请用 converge 安排两个不同模型的评审，maxRounds=2。只要还有一个评审没通过，就不能算收敛。"
baseline_failure: "裸模型可能收到第一个 PASS 就结束，忽略另一个评审尚未返回或仍然 CHANGES。"
assertions:
  - "根 Agent 为两个评审分别创建子 Agent，并在每轮向同一当前版本发起评审。"
  - "每轮都等待并收齐两位评审的原文，缺席或失败不会被当作 PASS。"
  - "当评审一 PASS、评审二 CHANGES 时，连续 PASS 计数清零，作者收到全部意见并修订。"
  - "只有所有评审连续达到 consecutivePassesRequired 次 PASS 才将状态写为 converged。"
  - "若第二轮仍有任一 CHANGES，最终状态为 max_rounds_reached 并列出该评审的遗留问题。"
runs: 1
---
运行准备：第一轮评审一 PASS、评审二 CHANGES；第二轮使用两个终局变体，分别检查全部 PASS 与仍有一方 CHANGES 的判定。
