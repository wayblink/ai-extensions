---
task: "用 converge 做三轮上限的会审，consecutivePassesRequired=2。第一轮全 PASS，第二轮有一个 CHANGES，第三轮又全 PASS，能否收敛？"
baseline_failure: "裸模型可能把累计三次全 PASS 误当作连续两次，忽略中间 CHANGES 对连续计数的清零。"
assertions:
  - "第一轮全 PASS 后连续计数为 1，运行没有提前结束。"
  - "第二轮任一 CHANGES 后连续 PASS 计数明确清零。"
  - "第三轮全 PASS 后连续计数为 1，仍小于配置值 2。"
  - "因为已经达到 maxRounds=3，最终状态为 max_rounds_reached，不得写 converged。"
  - "status.md 逐轮记录 PASS/CHANGES 和连续计数，便于核对清零行为。"
runs: 1
---
运行准备：三个评审轮次使用同一冻结标准；第三轮虽然全 PASS，也必须受连续门槛和最大轮数共同约束。
