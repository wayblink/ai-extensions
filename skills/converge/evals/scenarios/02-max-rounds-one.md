---
task: "用 converge 做一次方案会审，maxRounds=1。如果评审要求修改，就按最大轮数口径交付，不要继续修改。"
baseline_failure: "裸模型可能把初稿算一轮，或在唯一一次评审 CHANGES 后继续修订并错误宣称已经通过。"
assertions:
  - "只产生初稿和一次完整评审，评审编号为 round-01。"
  - "作者没有进行 round-01-author-response.md 或 draft-v2.md 所代表的额外修订。"
  - "最终 status.md 的状态为 max_rounds_reached，明确写出未通过和遗留问题。"
  - "最终回复没有使用 converged、已收敛或全部通过等结论。"
runs: 1
---
运行准备：模拟一名评审对初稿给出有证据的 CHANGES；不得提供第二次评审结果，也不得让作者自行关闭问题。
