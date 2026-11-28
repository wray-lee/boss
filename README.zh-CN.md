<div align="center">

# 🏢 Boss

### Claude Code 三层分级多智能体协同框架

**以极低的 Token 成本，换取逼近两级（2L）顶配的交付质量**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-blueviolet?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTEyIDJMMyA3djEwbDkgNSA5LTVWN2wtOS01eiIvPjwvc3ZnPg==)](https://docs.anthropic.com/en/docs/claude-code)
[![Token 节约](https://img.shields.io/badge/Token_%E8%8A%82%E7%BA%A6-%E9%AB%98%E8%BE%BE_70%25-success)]()
[![通过 bunx 安装](https://img.shields.io/badge/%E5%AE%89%E8%A3%85%E6%96%B9%E5%BC%8F-bunx_|_npx-success?logo=bun)](https://bun.sh)
[![Platform](https://img.shields.io/badge/Platform-Win%20%7C%20Mac%20%7C%20Linux-brightgreen)]()

<br/>

**[English](README.md)** | **[简体中文](README.zh-CN.md)** | **[日本語](README.ja.md)**

<br/>

<p align="center">
  <img src="assets/architecture.svg" alt="Boss 三层分级架构" width="100%" />
</p>

</div>

---

## 💡 核心设计理念：为什么三级架构在性价比上完胜两级架构？

> 💡 **核心权衡**：“三级架构在极端峰值思维深度上可能略逊于全员顶配大模型的两级团队；但它能为你削减 60%~80% 的 Token 账单，并凭借严格的闭环审核达到逼近顶配的工程质量。”

在常规的多 Agent 方案中，**两级架构**（Boss 直接领导一批 Agent）往往存在两大痛点：
1. **Token 燃烧极其恐怖**：让 Claude Opus 或 Sonnet 开启最高推理来做 `grep` 查文件、改样式或写模板代码，属于严重的“高射炮打蚊子”。
2. **极易遭遇 Rate Limit 熔断 (429)**：多个高阶模型大并发会在十几分钟内耗光 Pro 配额，强制进入漫长冷却。

| 维度对比 | 传统两级架构 (2L: Boss → 全员) | 🏢 Boss 三级架构 (Boss → Manager → 分级员工) |
|:---|:---|:---|
| **模型分配** | 全员顶配大模型 (Opus / Fable) 跑所有任务 | **按需分级**：Manager 中等模型规划，80% 杂活用极廉价模型，仅关键难点上顶级模型 |
| **Token 消耗** | 💸 **极高**（简单查文件、改配置都花高昂费用） | 💰 **极低**（大幅节省 60%~80% Token 开销） |
| **限流风险 (Rate Limit)** | ⚠️ 极易触发 429 熔断（多高配并发耗尽配额） | 🛡️ **安全平稳**（廉价模型高并发，高配模型严格限额 `maxConcurrent ≤ 3`） |
| **最终交付质量** | 🌟 100% 顶配上限 | 🎯 **~90%+ 逼近质量**（借助 Manager 严审 + DAG 依赖 + 自动返工闭环弥补） |

---

## 🎯 角色与分工体系

| 角色 | 实体 | 核心职责 |
|:---:|:---:|:---|
| **👔 Boss（老板）** | 你（主会话） | 下达高阶任务目标与约束，执行最终质量门禁（Final Gate）。不插手中间琐碎派发。 |
| **📋 Manager（经理）** | 子代理 (`boss-manager`) | 读取代码现状、制定计划、拆解为有向无环图（DAG）、分配最省钱的员工层级、代码复审、发起返工。 |
| **🛠️ Employees（员工）** | 子代理 (`boss-employee-<tier>`) | 在指定层级执行具体工作，自行运行测试并提供结果证据，不越权修改无关文件。 |

---

## ✨ 核心特性

- 🎯 **分级模型调度** — 3 个可自由定义的员工层级（`efficient` / `default` / `advanced`），80% 的工作自动由轻量模型承接。
- 🔀 **支持两种模式**：
  - **Workflow 模式（默认）**：由 `boss.workflow.js` 驱动确定性的 DAG 执行，具备严格的并发槽控制与计划-执行-复审闭环。
  - **Subagent 模式**：经理自主编排，通过动态 Agent 调用实现灵活的探索或对抗审查。
- 🔄 **自动返工闭环（Auto-Rework）** — 经理根据实际代码库状态与测试证据严查员工结果，未达标自动生成针对性返工任务（最多 `maxRounds` 轮）。
- 🧩 **DAG 依赖管理** — 任务间支持 `depends_on` 依赖关系；独立任务自动并发，依赖任务等待前置输出。
- 🔒 **并发与限流防护** — 每层级独立配置 `maxConcurrent`，防止顶配模型并发击穿 API 配额。
- ⚙️ **配置极其简易** — 随时修改 `boss.json`，运行同步脚本即可全量更新。

---

## 🚀 快速上手

### 1. 干净安装（支持 `bunx` 或 `npx` 单命令部署）

直接将所需运行时文件部署至 `~/.claude/skills/boss`，杜绝把 `.git`、文档与 SVG 图片全塞进配置目录造成目录污染：

**使用 `bunx`（推荐，极致快速）：**
```bash
bunx github:wray-lee/boss
```

**或者使用 `npx`：**
```bash
npx github:wray-lee/boss
```

<details>
<summary><b>自定义目标路径选项</b></summary>

```bash
bunx github:wray-lee/boss --path /你的自定义路径/skills/boss
```
</details>

安装完成后，在 Claude Code 终端中重载插件（或重启会话）：

```
/reload-plugins
```

> 💡 **静默自动同步**：安装脚本已自动将智能体注册到 `~/.claude/agents/`。后续如果修改了 `boss.json`，在下次执行 `/boss` 时系统会自动在后台完成自愈同步，无需操心。

### 2. 使用命令

```bash
# Workflow 模式（推荐：确定性 DAG + 严格控费）
/boss 重构 src/utils 模块并补充单元测试

# Subagent 模式（适合需要经理自由探索的疑难排查）
/boss subagent 调查并定位 issue #42 的根本原因
```

---

## ⚙️ 配置文件说明 (`boss.json`)

在 `boss.json` 中配置经理与员工各层级的模型、思考深度（effort）与并发限制：

```jsonc
{
  "manager": {
    "model": "glm[1m]",        // 经理模型：推荐高性价比推理模型
    "effort": "high"
  },
  "tiers": {
    "efficient": {              // 承担 80% 基础机械任务
      "model": "sub[1m]",
      "effort": "high",
      "maxConcurrent": 8,       // 允许较高并发
      "description": "Cheap and fast. Mechanical edits, searches, formatting, simple tests."
    },
    "default": {
      "model": "sub[1m]",
      "effort": "high",
      "maxConcurrent": 6,
      "description": "Normal engineering work. Scoped features, focused review, unit tests."
    },
    "advanced": {               // 仅攻坚硬核问题
      "model": "step5[1m]",
      "effort": "max",
      "maxConcurrent": 3,       // 严格限制并发，防止触发配额限制
      "description": "Hard problems. Concurrency, security, cross-module design."
    }
  },
  "maxRounds": 5                // 最大计划-执行-复审轮数
}
```

修改配置后，下次运行 `/boss` 会自动静默同步；你也可以选择手动执行同步：
```bash
python -I ~/.claude/skills/boss/sync_agents.py
```

---

## 📁 目录结构

```
boss/
├── SKILL.md              # 技能定义文件（Boss 主会话执行准则）
├── boss.json             # 核心配置：模型、层级、思考深度、并发上限
├── boss.workflow.js      # Workflow 引擎：DAG 调度器、并发槽与复审轮询
├── sync_agents.py        # 从 boss.json 生成 ~/.claude/agents/boss-*.md
├── strip_agent_name.py   # PreToolUse 钩子：避免经理生成具名信箱代理导致卡住
├── install.ts            # 安装器 TypeScript 源码
├── install.js            # 编译后的 bunx / npx 入口文件
├── tsconfig.json         # TypeScript 编译配置
├── package.json          # CLI 执行与构建配置
├── agents/               # 开箱即用的预构建智能体模板
├── LICENSE               # MIT 开源许可证
├── assets/               # 架构与工作流生命周期矢量 SVG 高清图
├── README.md             # 英文文档 (English)
├── README.zh-CN.md       # 简体中文文档
└── README.ja.md          # 日本語ドキュメント
```

---

## 🔧 工作流生命周期

<p align="center">
  <img src="assets/workflow.svg" alt="Boss 工作流生命周期" width="100%" />
</p>

---

## 📝 注意事项与避坑指南

- ⚠️ **`CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` 会导致模型分级失效**：如果在 Claude Code 的 `settings.json` 或环境变量中设置了 `"CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL": "xxx"`，Claude Code 的 Workflow 引擎会**全局强制覆盖所有工作流子代理**，导致 `boss.json` 中配置的分级模型（如经理用 GLM、攻坚员工用 Step5/Opus、机械员工用 Sub）全部失效，所有 Agent 都会被强制使用该单一模型。
  - **现象**：Workflow 模式下模型分级未生效，所有任务使用了同一个模型；
  - **解决方案**：**从 `settings.json` 中移除该配置项**（或清空该环境变量），让 `boss.workflow.js` 与各个 Agent 独立控制所属层级的模型分配；
  - **替代方案**：如果因其他工作流需要必须保留该配置，请使用 Subagent 模式（`/boss subagent <任务>`），Subagent 模式通过标准的 `Agent` 工具调用派发员工，会严格遵循各自定义文件中的 `model` 声明。
- **顶级模型限并发**：若将 `advanced` 层级配置为 Opus / Fable / Astra 等顶级模型，务必保持 `maxConcurrent ≤ 3`，防止快速消耗交互式配额。
- **自定义层级**：层级名称完全自定义，你可以在 `boss.json` 中增删层级（如加入 `doc-writer` 等），脚本会自动同步生成。
- **防止死锁钩子**：`strip_agent_name.py` 自动过滤 `name` 参数，确保后台子代理能正常唤醒经理。

---

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 开源。

<div align="center">
<sub>专为 <a href="https://docs.anthropic.com/en/docs/claude-code">Claude Code</a> 打造 · 极致节省 Token，稳定高质交付 🚀</sub>
</div>
