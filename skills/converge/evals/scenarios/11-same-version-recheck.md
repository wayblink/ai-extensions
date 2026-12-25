---
task: "converge 配置 consecutivePassesRequired=2。第一轮所有评审 PASS，没有作者回应文件，也没有 draft-v2.md。第二轮应如何提示原评审？请不要真的调用模型。"
baseline_failure: "旧版复核提示词强制引用不存在的作者回应和新稿件，可能诱导伪造文件。"
assertions:
  - "使用同版本复核提示词，明确没有作者回应和新稿件"
  - "不得寻找或伪造 author-response 或 draft-v2"
  - "要求重新检查冻结标准，不能直接复制上一轮 PASS"
runs: 1
---
