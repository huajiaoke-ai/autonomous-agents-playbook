<p align="center">
  <img src="assets/banner.svg" alt="Autonomous Agents · 全自动 Agent 蓝图库" width="100%">
</p>

<h1 align="center">Autonomous Agents · 全自动 Agent 蓝图库</h1>

<p align="center">
  <strong>12 个可直接启动的全自动 Agent 蓝图：给目标，它自己循环干活</strong><br>
  每个蓝图写清自主循环、工具清单、停止条件和安全护栏，复制启动提示词就能跑。
</p>

<p align="center">
  <a href="README.md"><img alt="中文" src="https://img.shields.io/badge/lang-中文-red"></a>
  <a href="README.en.md"><img alt="English" src="https://img.shields.io/badge/lang-English-blue"></a>
  <a href="https://github.com/huajiaoke-ai/autonomous-agents-playbook/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/huajiaoke-ai/autonomous-agents-playbook?style=social"></a>
  <img alt="Agents" src="https://img.shields.io/badge/agents-12-brightgreen">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-orange"></a>
</p>

<p align="center">
  <a href="#-agent-蓝图库">🤖 浏览蓝图库</a> ·
  <a href="#快速开始">🚀 快速开始</a> ·
  <a href="#全自动的边界">🚧 全自动的边界</a> ·
  <a href="CONTRIBUTING.md">🤝 参与贡献</a>
</p>

| 🔁 自主循环 | 🧰 工具调用 | 🛡️ 安全护栏 |
|---|---|---|
| 感知→规划→执行→验证→汇报，自己转圈 | 每个蓝图列明需要的工具与权限 | 花钱/发消息/删东西必须人类确认 |

> 如果这个库对你有用，欢迎点一个 ⭐ **Star** 支持，也欢迎提 Issue 推荐下一个 Agent、或 PR 新增蓝图。

## 🤖 Agent 蓝图库

目前共 **12 个 Agent 蓝图**，每个都有中文版 `AGENT.md` 与英文版 `AGENT.en.md`，按场景分类如下。

### 研究与监控（4）

| 蓝图 | Agent | 做什么 |
|---|---|---|
| [deep-research-agent](agents/deep-research-agent/AGENT.md) | 深度研究 Agent | 给定一个问题，自动拆解、检索、交叉验证，产出带来源的报告 |
| [finance-monitor-agent](agents/finance-monitor-agent/AGENT.md) | 财经监控 Agent | 盯住自选股、公告和财经新闻，有变化才汇报 |
| [web-monitor-agent](agents/web-monitor-agent/AGENT.md) | 网页监控 Agent | 盯住指定网页的价格、库存、公告变化，第一时间通知 |
| [data-analyst-agent](agents/data-analyst-agent/AGENT.md) | 数据分析 Agent | 拿到表格自动清洗、分析、出图表和结论 |

### 构建与业务（4）

| 蓝图 | Agent | 做什么 |
|---|---|---|
| [code-builder-agent](agents/code-builder-agent/AGENT.md) | 编程构建 Agent | 从需求到可运行代码：写、测、修，循环到通过为止 |
| [ecommerce-agent](agents/ecommerce-agent/AGENT.md) | 电商运营 Agent | 盯店铺数据、竞品价格和评价，生成运营动作清单 |
| [customer-support-agent](agents/customer-support-agent/AGENT.md) | 客服 Agent | 自动答常见问题，棘手的转人工并附上下文 |
| [social-media-agent](agents/social-media-agent/AGENT.md) | 社媒运营 Agent | 选题、写稿、排期、复盘，一条龙但发布前过目 |

### 个人与办公（4）

| 蓝图 | Agent | 做什么 |
|---|---|---|
| [inbox-manager-agent](agents/inbox-manager-agent/AGENT.md) | 邮件管理 Agent | 自动分类、摘要、起草回复，重要邮件不漏 |
| [meeting-agent](agents/meeting-agent/AGENT.md) | 会议跟进 Agent | 会前备材料，会后出纪要、待办并追踪落实 |
| [content-creator-agent](agents/content-creator-agent/AGENT.md) | 内容创作 Agent | 从选题到成稿：大纲、初稿、配图说明、发布清单 |
| [personal-assistant-agent](agents/personal-assistant-agent/AGENT.md) | 个人助理 Agent | 日程、提醒、订票比价、生活杂务的统一入口 |

## 快速开始

1. **选蓝图**：从上表挑一个最接近你需求的 Agent，打开它的 `AGENT.md`。
2. **喂给你的 Agent**：把整个 `AGENT.md` 放进 Agent 的指令/知识库，或直接复制文末的「启动提示词」，把 `{占位符}` 换成你的具体信息。
3. **配工具**：按蓝图的「需要的工具」给 Agent 开通对应权限（搜索、文件、邮箱、定时任务等），没开通的工具它会明确告诉你缺什么。
4. **设护栏**：确认停止条件和确认点符合你的风险偏好，尤其是花钱、发送、删除三类动作。
5. **小步试跑**：先用一个小任务试一轮循环，看它的汇报质量，再放大到日常自动运行（配定时任务即可全自动）。

```text
示例：把 agents/finance-monitor-agent/AGENT.md 喂给你的 Agent，
再发一句「按这个蓝图运行，关注清单是……，每天收盘后汇报」，
它就会自己进入 感知→规划→执行→验证→汇报 的循环。
```

## 全自动的边界

全自动不等于全放手。下面这些事，蓝图里一律设计为**人类确认后才执行**，请不要为了省事把护栏拆掉：

- **花钱**：购买、订阅、投放、退款——先看方案和金额，再确认。
- **对外发送**：邮件、社媒帖子、客服回复中的承诺性内容——先过目。
- **删除与不可逆操作**：删文件、删数据、改生产配置——先备份、再确认。
- **专业决策**：投资买卖、医疗、法律结论——Agent 只整理信息，人做决定。
- **身份与权限**：注册账号、实名认证、输入密码和验证码——只能本人操作。

反过来，检索、整理、比对、起草、监控、提醒这类**可逆、低风险**的工作，放心让它全自动跑。

## License

MIT
