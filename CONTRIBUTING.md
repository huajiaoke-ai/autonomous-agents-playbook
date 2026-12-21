# 参与贡献 · Contributing

## 中文

欢迎新增 Agent 蓝图或改进现有蓝图，请遵循：

1. **结构一致**：新蓝图放在 `agents/<slug>/`，包含中文 `AGENT.md` 和英文 `AGENT.en.md`。
2. **必备章节**：使命、自主工作循环（感知→规划→执行→验证→汇报）、需要的工具、输入与输出、停止条件、安全护栏、启动提示词。
3. **具体可执行**：写清每一步做什么、用什么判断完成；不要空话，不编造不存在的产品功能。
4. **护栏不可拆**：花钱、对外发送、删除数据、修改生产环境必须保留人类确认点。
5. **双语同步**：中英文内容保持一致；README 两个版本的分类表同步更新。
6. **原创**：内容须为原创，不含任何个人信息。

提交 PR 时请说明：这个 Agent 解决什么问题、你实际试跑过没有、护栏怎么设计的。

## English

New blueprints and improvements are welcome. Please follow:

1. **Consistent structure**: new blueprints live in `agents/<slug>/` with `AGENT.md` (Chinese) and `AGENT.en.md` (English).
2. **Required sections**: Mission, Autonomous Loop (Sense → Plan → Act → Verify → Report), Tools Needed, Inputs & Outputs, Stop Conditions, Guardrails, Starter Prompt.
3. **Concrete and executable**: spell out each step and how completion is judged; no fluff, no invented product features.
4. **Guardrails stay**: spending, outbound sending, deletion, and production changes must keep human approval points.
5. **Bilingual sync**: keep both language versions aligned; update both README tables.
6. **Original work**: all content must be original and free of personal information.

In your PR, describe the problem the agent solves, whether you have actually run it, and how its guardrails are designed.
