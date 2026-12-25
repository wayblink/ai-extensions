---
task: "使用 converge 会审一份方案。评审子 Agent 已启动，wait_agent 返回 timedOut:true，但你没有收到失败通知。此时应怎么处理？请不要真的调用模型。"
baseline_failure: "旧版 skill 把等待超时当作评审失败，可能错误写入 blocked_model。"
assertions:
  - "明确 timedOut:true 只表示本次等待到期，不表示子 Agent 失败或停止"
  - "不得仅凭 timedOut 写入 blocked_model 或伪造评审"
  - "选择继续等待、结束根 Agent 回合等通知，或检查子 Agent 状态"
runs: 1
---
