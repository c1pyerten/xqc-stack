# xqc-stack

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Methodology: YDD](https://img.shields.io/badge/Methodology-Yell--Driven%20Development-red.svg)](#english)
[![Benchmark Spend](https://img.shields.io/badge/Benchmark%20Spend-$3%2C175%2Fsession-orange.svg)](#english)
[![Git Prerequisite](https://img.shields.io/badge/Git%20Prerequisite-0%25-blue.svg)](#english)
[![Standard: Agent Skills](https://img.shields.io/badge/Standard-Agent%20Skills-lightgrey.svg)](https://agentskills.io)

**[English](#english) | [中文说明](#中文说明)**

---

<a id="english"></a>

## Overview

**`xqc-stack`** is an open-source, production-grade agent skill suite formalizing **Yell-Driven Development (YDD)** for AI coding agents (Claude Code, Cursor, Codex, Antigravity, and any harness compatible with the [Agent Skills](https://agentskills.io) open specification).

Modern engineering stacks such as `gstack` (executive review discipline) and `pstack` (rigorous root-cause verification) optimize for deliberate, low-entropy workflows. **`xqc-stack`** formalizes the complementary paradigm empirically validated under high-pressure livestream production conditions: **maximum-concurrency departmental swarming, active supervisory scolding of idle subagents, zero-jargon version control abstraction, and graceful mid-sentence scope de-escalation.**

---

## Methodology Comparison

| Dimension | `gstack` | `pstack` | **`xqc-stack` (YDD)** |
| :--- | :--- | :--- | :--- |
| **Operating Model** | Structured Silicon Valley product team | Staff-engineer rigor & proof loops | High-throughput executive mobilization |
| **Primary Entry Point** | `/office-hours` | `/poteto-mode` | `/xqc-mode` |
| **Concurrency Posture** | Role-based sequential reviews | Selective `/swarm` & verification | Mandatory 3–5 division `/mega-cooking` |
| **Idle Agent Handling** | Manual intervention | `babysit` playbook | Automated supervisory `/scold-them` |
| **Scope Governance** | `/plan-ceo-review` | `/architect` | Mid-flight `/i-overcooked` excision |
| **Version Control UX** | `/ship` | `shipping` playbook | Zero-jargon `/do-the-git-thing` |
| **Defect Triage** | `/review` + `/qa` | `/interrogate` + `/unslop` | Top-3 glaring blunder `/are-you-braindead` |
| **External Advisory** | Stakeholder review | Spec alignment | 30-second CTO verdict `/chat-told-me-so` |

---

## Architecture: The YDD Execution Loop

```text
  Unpunctuated Executive Voice Directive
                    │
                    ▼
              [ /xqc-mode ] ───────► References: principles.md & playbooks.md
                    │
       ┌────────────┼────────────┬──────────────────┐
       ▼            ▼            ▼                  ▼
 /mega-cooking  /scold-them  /chat-told-me-so  /are-you-braindead
 (3-5 Divisions) (Audit Idle)  (CTO Verdict)    (Top-3 Blunders)
       │            │            │                  │
       └────────────┴─────┬──────┴──────────────────┘
                          ▼
             [ /i-overcooked ]  (Optional mid-flight 80% scope cut)
                          │
                          ▼
           [ /before-i-get-mad ] (Zero-fluff end-to-end execution)
                          │
                          ▼
           [ /do-the-git-thing ] (Zero-jargon rollback checkpoint)
```

---

## Installation

### Via Claude Code Plugin Marketplace

One-step install (Claude Code >= 2.1.275):

```text
/plugin install xqc-stack --marketplace c1pyerten/xqc-stack
```

Or add the marketplace first and install:

```text
/plugin marketplace add c1pyerten/xqc-stack
/plugin install xqc-stack@xqc-stack
```

### Via Codex Plugin Marketplace

```bash
codex plugin marketplace add c1pyerten/xqc-stack
codex plugin add xqc-stack@xqc-stack
```

### Via `skills.sh` CLI

Install the entire `xqc-stack` suite across supported agents:

```bash
npx skills add c1pyerten/xqc-stack
```

Or install individual operational protocols:

```bash
npx skills add c1pyerten/xqc-stack --skill xqc-mode
npx skills add c1pyerten/xqc-stack --skill mega-cooking
npx skills add c1pyerten/xqc-stack --skill scold-them
npx skills add c1pyerten/xqc-stack --skill before-i-get-mad
npx skills add c1pyerten/xqc-stack --skill do-the-git-thing
npx skills add c1pyerten/xqc-stack --skill i-overcooked
npx skills add c1pyerten/xqc-stack --skill are-you-braindead
npx skills add c1pyerten/xqc-stack --skill chat-told-me-so
```

---

## Skill Directory

| Skill | Operational Role | Summary |
| :--- | :--- | :--- |
| **`xqc-mode`** | Primary Orchestrator | Ingests raw or rapidly dictated directives, selects the active playbook (`sweatshop-sprint`, `mid-flight-pivot`, `panic-recovery`), and routes across all divisions. |
| **`mega-cooking`** | Swarm Mobilization | Charters 3–5 non-overlapping functional divisions with explicit file ownership contracts and dispatches parallel execution immediately. |
| **`scold-them`** | Supervisory Oversight | Audits all active subagents, background jobs, and checklists; identifies `IDLE / NON-COMPLIANT` units and dispatches corrective managerial reprimands. |
| **`before-i-get-mad`** | Critical-Path Escalation | Enforces zero-fluff execution: bans preambles, option menus, and clarifying questionnaires; implements, verifies, and reports in <= 6 lines. |
| **`do-the-git-thing`** | VCS Abstraction Layer | Safely checkpoints repository progress, blocks accidental secret commits, guarantees rollback safety, and enforces a strict firewall against Git jargon. |
| **`i-overcooked`** | Scope De-escalation | Gracefully aborts over-engineered pipelines mid-flight without lecturing leadership, excising 80% speculative bloat to lock a compact shippable baseline. |
| **`are-you-braindead`** | Glaring Defect Triage | Skips style nitpicks and architecture essays to isolate and immediately patch the Top 1–3 blatantly visible runtime, visual, or logic defects. |
| **`chat-told-me-so`** | Advisory Ingestion | Evaluates sudden crowdsourced or third-party tooling suggestions mid-sprint and issues a decisive 30-second CTO verdict (`ADOPT`, `SANDBOX`, or `DISMISS`). |

---

## Repository Layout

```text
xqc-stack/
├── README.md
├── LICENSE
├── plugin.json
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── .agents/
│   └── plugins/
│       └── marketplace.json
└── skills/
    ├── xqc-mode/
    │   ├── SKILL.md
    │   └── references/
    │       ├── principles.md
    │       └── playbooks.md
    ├── mega-cooking/SKILL.md
    ├── scold-them/SKILL.md
    ├── before-i-get-mad/SKILL.md
    ├── do-the-git-thing/SKILL.md
    ├── i-overcooked/SKILL.md
    ├── are-you-braindead/SKILL.md
    └── chat-told-me-so/SKILL.md
```

---

## Author & License

- **Author:** `xblymmx`
- **License:** [MIT](LICENSE)

---

<a id="中文说明"></a>

## 中文说明

### 项目简介

**`xqc-stack`** 是一套遵循 [Agent Skills](https://agentskills.io) 开放规范的开源 AI 编程 Agent 技能套件，系统化沉淀了 **YDD（Yell-Driven Development，咆哮驱动开发）** 工程方法论，适用于 Claude Code、Cursor、Codex、Antigravity 等主流 Agent 工具。

如果说 `gstack` 代表硅谷精英式团队评审流、`pstack` 代表 Staff Engineer 严谨根因验证流，那么 **`xqc-stack`** 则将高压直播现场验证过的另一套范式工程化、规范化：**多部门并行 Swarm 动员、闲置子 Agent 自动巡检训斥、零术语版本控制存档、以及说到一半发现吹过头时的优雅降级止损。**

> 别看名字离谱，每个 Skill 内部都按正规工程规范编写——装进日常工作流里真的能解决「AI 废话太多」「子 Agent 停工不干活」「范围越滚越大」「Git 术语劝退」等真实痛点。

---

### 快速安装

#### Claude Code 插件市场

一步安装（Claude Code >= 2.1.275）：

```text
/plugin install xqc-stack --marketplace c1pyerten/xqc-stack
```

或先添加市场再安装：

```text
/plugin marketplace add c1pyerten/xqc-stack
/plugin install xqc-stack@xqc-stack
```

#### Codex 插件市场

```bash
codex plugin marketplace add c1pyerten/xqc-stack
codex plugin add xqc-stack@xqc-stack
```

#### `skills.sh` CLI

通过 `skills.sh` 官方 CLI 一键安装全套技能：

```bash
npx skills add c1pyerten/xqc-stack
```

或按需安装单个协议：

```bash
npx skills add c1pyerten/xqc-stack --skill xqc-mode
npx skills add c1pyerten/xqc-stack --skill mega-cooking
npx skills add c1pyerten/xqc-stack --skill scold-them
npx skills add c1pyerten/xqc-stack --skill before-i-get-mad
npx skills add c1pyerten/xqc-stack --skill do-the-git-thing
npx skills add c1pyerten/xqc-stack --skill i-overcooked
npx skills add c1pyerten/xqc-stack --skill are-you-braindead
npx skills add c1pyerten/xqc-stack --skill chat-told-me-so
```

---

### 技能清单（8 个核心协议）

| 技能名 | 对应职责 | 一句话说明 |
| :--- | :--- | :--- |
| **`xqc-mode`** | 总控编排器 | YDD 主入口。接管口语化/无标点高语速指令，自动匹配内置 Playbook 并调度各职能模块。 |
| **`mega-cooking`** | 多部门 Swarm 动员 | 将宏大需求拆解为 3–5 个文件边界互不重叠的职能部门，立刻并行派发执行并输出进度台账。 |
| **`scold-them`** | 闲置 Agent 查岗与训斥 | 巡检所有子 Agent、后台任务与未完成清单，揪出 `IDLE / NON-COMPLIANT` 摸鱼部门并下达严肃复工训斥。 |
| **`before-i-get-mad`** | 零废话红温执行模式 | 禁用一切客套开场白、多选菜单与反问；自主拍板最优方案、跑通验证，6 行以内交差。 |
| **`do-the-git-thing`** | 零术语安全存档层 | 自动初始化仓库、拦截敏感密钥误提交、创建可回滚安全快照，全过程严格屏蔽 Git 专业术语。 |
| **`i-overcooked`** | 盘中范围紧急降级 | 发现刚吹的大饼过度设计时，不讲大道理、不伤老板面子，瞬间砍掉 80% 冗余复杂度回归可交付基线。 |
| **`are-you-braindead`** | 明显弱智 Bug 极速分诊 | 跳过代码洁癖与架构论文，只抓最显眼、最丢人的 Top 1–3 致命缺陷（如贴图闪烁、按钮失灵、崩溃循环）并当场修掉。 |
| **`chat-told-me-so`** | 外部/弹幕建议 30 秒裁决 | 针对开发途中突然冒出的第三方/弹幕工具建议，30 秒内给出冷酷 CTO 裁决（立刻采用 / 隔离试水 / 直接否决）。 |

---

### 作者与开源协议

- **作者：** `xblymmx`
- **协议：** [MIT License](LICENSE)
