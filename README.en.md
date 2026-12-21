<p align="center">
  <img src="assets/banner.svg" alt="Autonomous Agents Playbook" width="100%">
</p>

<h1 align="center">Autonomous Agents Playbook</h1>

<p align="center">
  <strong>12 ready-to-run autonomous agent blueprints: give a goal, it loops on its own</strong><br>
  Each blueprint specifies the autonomous loop, tool list, stop conditions, and guardrails. Copy the starter prompt and run.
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
  <a href="#-agent-blueprints">🤖 Browse Blueprints</a> ·
  <a href="#quick-start">🚀 Quick Start</a> ·
  <a href="#the-boundaries-of-autonomy">🚧 Boundaries</a> ·
  <a href="CONTRIBUTING.md">🤝 Contribute</a>
</p>

| 🔁 Autonomous Loop | 🧰 Tool Use | 🛡️ Guardrails |
|---|---|---|
| Sense → Plan → Act → Verify → Report | Tools and permissions listed per blueprint | Spending/sending/deleting needs human approval |

> If this playbook helps you, a ⭐ **Star** is appreciated. Issues suggesting the next agent and PRs adding blueprints are welcome.

## 🤖 Agent Blueprints

Currently **12 agent blueprints**, each in Chinese (`AGENT.md`) and English (`AGENT.en.md`), organized by scenario below.

### Research & Monitoring (4)

| Blueprint | Agent | What it does |
|---|---|---|
| [deep-research-agent](agents/deep-research-agent/AGENT.en.md) | Deep Research Agent | Turns one question into a sourced, cross-checked report |
| [finance-monitor-agent](agents/finance-monitor-agent/AGENT.en.md) | Finance Monitor Agent | Watches watchlists, filings, and finance news; reports only on change |
| [web-monitor-agent](agents/web-monitor-agent/AGENT.en.md) | Web Monitor Agent | Watches pages for price, stock, or announcement changes |
| [data-analyst-agent](agents/data-analyst-agent/AGENT.en.md) | Data Analyst Agent | Cleans, analyzes, and charts tabular data with conclusions |

### Build & Business (4)

| Blueprint | Agent | What it does |
|---|---|---|
| [code-builder-agent](agents/code-builder-agent/AGENT.en.md) | Code Builder Agent | From spec to working code: write, test, fix, repeat until green |
| [ecommerce-agent](agents/ecommerce-agent/AGENT.en.md) | E-commerce Agent | Tracks store metrics, competitor prices, and reviews into action lists |
| [customer-support-agent](agents/customer-support-agent/AGENT.en.md) | Customer Support Agent | Answers common questions; escalates hard cases with full context |
| [social-media-agent](agents/social-media-agent/AGENT.en.md) | Social Media Agent | Topics, drafts, scheduling, and review — human approves before posting |

### Personal & Office (4)

| Blueprint | Agent | What it does |
|---|---|---|
| [inbox-manager-agent](agents/inbox-manager-agent/AGENT.en.md) | Inbox Manager Agent | Triages, summarizes, and drafts replies so nothing important slips |
| [meeting-agent](agents/meeting-agent/AGENT.en.md) | Meeting Agent | Preps briefs, writes minutes, and tracks action items to done |
| [content-creator-agent](agents/content-creator-agent/AGENT.en.md) | Content Creator Agent | From topic to publishable draft: outline, draft, visuals, checklist |
| [personal-assistant-agent](agents/personal-assistant-agent/AGENT.en.md) | Personal Assistant Agent | One entry point for schedule, reminders, bookings research, and errands |

## Quick Start

1. **Pick a blueprint** from the tables above and open its `AGENT.en.md`.
2. **Feed it to your agent**: drop the whole file into your agent's instructions/knowledge base, or copy the starter prompt at the end and fill in the `{placeholders}`.
3. **Wire up tools**: grant the tools listed in the blueprint (search, files, email, scheduling). Missing tools will be reported explicitly.
4. **Set guardrails**: confirm stop conditions and approval points match your risk appetite — especially spending, sending, and deleting.
5. **Trial small**: run one cycle on a small task, review the report quality, then schedule it for full autonomy.

```text
Example: feed agents/finance-monitor-agent/AGENT.en.md to your agent and say
"Run this blueprint. Watchlist: ... Report after market close daily."
It will enter the Sense → Plan → Act → Verify → Report loop on its own.
```

## The Boundaries of Autonomy

Autonomous does not mean unsupervised. These actions are designed as **human-approved** in every blueprint — do not strip the guardrails for convenience:

- **Spending**: purchases, subscriptions, ads, refunds — review plan and amount first.
- **Outbound sending**: emails, social posts, commitment-bearing support replies — review first.
- **Deletion & irreversible ops**: deleting files/data, production config — back up, then approve.
- **Professional decisions**: trading, medical, legal conclusions — agents organize information, humans decide.
- **Identity & credentials**: account registration, real-name verification, passwords, OTPs — the account owner only.

Conversely, searching, organizing, comparing, drafting, monitoring, and reminding are **reversible, low-risk** work — let those run fully autonomously.

## License

MIT
