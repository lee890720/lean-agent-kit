# Agent Kit｜AI 编程防膨胀与干净工作流工具包

> **约 30 行通用工程宪法 + 2 个正交技能 + 4 篇 3 分钟科普短文**。纯声明式 Markdown，零安装脚本、零依赖、跨操作系统、跨 AI Agent，帮你把项目从立项到演进始终保持清爽、纯净、守规矩。

[English](README.en.md) · [约 30 行通用宪法](rules/AGENTS.md) · [模板与桥接](templates/README.md) · [科普手册](playbook/01-why-ai-codebases-bloat.md)

---

## 为什么需要它？

AI 写代码的速度极快，但没有护栏时，**它堆积复杂度的速度同样快十倍**：无限“自审→打补丁→引新 Bug”循环、未验证价值就铺重型自动化、盲目硬凑视觉/建模结果、以及每个仓库各抄一遍规则导致的漂移。

`agent-kit` 不提供动辄五千字的教条，也不提供侵略性安装脚本；它只提供**短、准、可核验的硬边界与三条救命停止线**：

1. **5 分钟前提探针线**：陌生生态、高风险假设或重投入自动化前，先做 5 分钟最小实证或手工试跑；行不通立刻亮红灯止损。
2. **`0 P0 / 0 P1` 封板停表线**：大改后仅做一次聚焦差分终审，只修可复现 `P0/P1`、冻结 `P2`，达到零高危立即封板，终结无限自审。
3. **2–3 次受阻熔断线**：同一报错或偏离路径连续 2–3 次未收敛，强制停止试错汇报根因，禁止偷换工具硬绕。

---

## 三态同源结构（零重复、零侵入）

```text
agent-kit/
├── plugin.json                         # Antigravity 原生 Plugin 清单
├── .claude-plugin/plugin.json          # Claude Code 原生 Plugin 清单
├── assets/logo.svg                     # 极简矢量图标
├── rules/
│   └── AGENTS.md                       # 【唯一中文权威正文】约 30 行通用工程宪法
├── skills/                             # 【开放 Agent Skills 规范，双正交技能】
│   ├── project-bootstrap/              # 事前防病：立项预检、5 分钟探针与极简骨架
│   └── project-slimming/               # 事后治病：存量减法、跨仓孤儿与多形态验活 (v2)
├── templates/                          # 【30 秒试吃与多端零复制桥接层】
│   ├── en/AGENTS.md                    # 约 30 行通用宪法规范英文版（1:1 对齐）
│   ├── project-AGENTS.template.md      # 极薄项目专属不变量骨架模板（~22 行）
│   └── bridges/                        # CLAUDE.md / Cursor .mdc / Copilot 桥接示范
└── playbook/                           # 【人类可读科普短文，每篇 3 分钟读完】
    ├── 01-why-ai-codebases-bloat.md    # 为什么 AI 编程项目越改越胖、越审越乱？
    ├── 02-six-principles-and-stops.md  # 六条工程宪法与三条停表铁律
    ├── 03-full-lifecycle-workflow.md   # 从立项到瘦身的全生命周期心智图
    └── 04-human-verification-guide.md  # 人类如何高效验收 AI 产出
```

---

## 30 秒极速上手（零安装、直接复制）

只需将 [rules/AGENTS.md](rules/AGENTS.md)（英文选 [templates/en/AGENTS.md](templates/en/AGENTS.md)）复制为任意项目根目录的 `AGENTS.md`，即刻获得完整的 6 条工程宪法与 3 条停表铁律。

如果仓库同时使用多种 AI 编码工具，从 [templates/bridges/](templates/bridges/) 取对应桥接文件即可共同指向同一份 `AGENTS.md`（不维护多份副本）。

---

## 多 Agent 原生挂载（零入侵 `$HOME`）

本仓库**不包含任何自动改写宿主目录的安装脚本**，你可以按使用的工具选择最干净的原生方式：

| 工具 / 生态 | 推荐接入方式 | 效果 |
| :--- | :--- | :--- |
| **开放 Skills 生态** | `npx skills add lee890720/agent-kit` | 自动安装 `project-bootstrap` 与 `project-slimming` 两个正交技能 |
| **Antigravity** | 将本仓库作为原生 Plugin 放入全局或工作区 `plugins/agent-kit` | 一次挂载，自动加载约 30 行 `rules/AGENTS.md` + 2 个按需披露技能 |
| **Codex** | 通过内置技能安装器或目录软链挂载 `skills/project-bootstrap` 与 `skills/project-slimming`；全局或项目 `AGENTS.md` 引用 `rules/AGENTS.md` | 与 Antigravity 共享同一权威源，零漂移 |
| **Claude Code** | 作为 Plugin 安装（已内置 `.claude-plugin/plugin.json`），或在项目根目录放 [templates/bridges/CLAUDE.md](templates/bridges/CLAUDE.md) | 零复制读取 `AGENTS.md` 与双技能 |
| **Cursor / GitHub Copilot** | 复制 [lean-engineering.mdc](templates/bridges/lean-engineering.mdc) 至 `.cursor/rules/` 或 [copilot-instructions.md](templates/bridges/copilot-instructions.md) 至 `.github/` | 统一指向根目录 `AGENTS.md` |

---

## 两个正交技能如何分工？

| 技能 | 触发时机 | 核心交付 |
| :--- | :--- | :--- |
| **[project-bootstrap](skills/project-bootstrap/SKILL.md)** | 新建项目、评估重大新特性、准备搭建重型自动化前，或给无规则老仓补入口 | 1 句目标 + 3 条 Non-Goals + 可行性红灯预检 + 5 分钟最小探针 + 极薄 4 件套骨架 |
| **[project-slimming](skills/project-slimming/SKILL.md)** | 存量项目变胖、逻辑双轨、测试臃肿或频繁返工时（首次默认仅只读到步骤 2） | 步骤 0 健康度分流（健康小仓不硬凑减法 / 坏范式直接停损）+ 跨仓孤儿核查 + 护城河与退场契约 + 分波次收敛与多形态产物验活 |

日常开发、修 Bug 与交付验收无需额外技能，直接由常驻约 30 行 [rules/AGENTS.md](rules/AGENTS.md) 守护。

---

## 科普手册（3 分钟 / 篇）

1. [为什么 AI 编程项目越改越胖、越审越乱？](playbook/01-why-ai-codebases-bloat.md)
2. [六条工程宪法与三条停表铁律](playbook/02-six-principles-and-stops.md)
3. [从立项到瘦身的全生命周期心智图](playbook/03-full-lifecycle-workflow.md)
4. [人类如何高效验收 AI 产出](playbook/04-human-verification-guide.md)

## 设计原则：公私彻底分离

- **公版规则**：只承载跨项目、跨操作系统、跨 Agent 通用的工程原则、技能与手册，不含任何私有业务口径、个人设备偏好、账号凭据或绝对路径。
- **个人偏好与项目边界**：个人习惯留在你自己的全局配置；项目专属架构分层、合规底线与验证命令留在各自极薄的 `AGENTS.md`（见 [templates/project-AGENTS.template.md](templates/project-AGENTS.template.md)）。

## 开源协议与署名

本项目采用 [MIT License](LICENSE) 开源。由 **[GUBAI (谷白)](https://gubai.co)** 维护发布。

## 相关开源项目

[agent-kit](https://github.com/lee890720/agent-kit) · [agent-vpn](https://github.com/lee890720/agent-vpn) · [agent-box](https://github.com/lee890720/agent-box)
