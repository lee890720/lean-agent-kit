# Agent Kit

> **~30-line universal engineering rules + 2 orthogonal agent skills + a concise human playbook.** Pure declarative Markdown with zero install scripts, zero runtime dependencies, cross-OS, and cross-agent — built to keep AI-assisted codebases clean, minimal, and verifiable from day one.

[简体中文](README.md) · [English Rules](templates/en/AGENTS.md) · [Templates & Bridges](templates/README.md) · [Playbook (ZH)](playbook/01-why-ai-codebases-bloat.md)

---

## Why Agent Kit?

AI coding agents write code fast — and without clear guardrails, they accumulate complexity ten times faster: endless self-audit patch loops, heavy automation before validating real demand, sycophantic workarounds when prerequisites fail, and duplicated rules drifting across repositories.

Instead of thousands of words of prose or intrusive install scripts, `agent-kit` ships **short, verifiable boundaries and three hard stop lines**:

1. **5-Minute Probe Line**: Before committing to unfamiliar ecosystems, risky assumptions, or heavy automation, run a 5-minute minimal probe or small manual validation. Stop and raise a red flag if prerequisites fail.
2. **`0 P0 / 0 P1` Freeze Line**: After a large change, run one focused diff-only review. Fix only reproducible `P0/P1` issues, freeze `P2`, and ship immediately at `0 P0 / 0 P1`.
3. **2–3 Strike Circuit Breaker**: If the same error or off-track path fails 2–3 times without converging, stop retrying and report measured root causes and alternatives.

---

## Repository Layout

```text
agent-kit/
├── plugin.json                         # Native Antigravity plugin manifest
├── .claude-plugin/plugin.json          # Native Claude Code plugin manifest
├── assets/logo.svg                     # Minimal vector logo
├── rules/
│   └── AGENTS.md                       # Canonical ~30-line rules (Chinese)
├── skills/                             # Open Agent Skills format (bilingual triggers)
│   ├── project-bootstrap/              # Day-0 triage, 5-min probe & lean skeleton
│   └── project-slimming/               # Existing-repo slimming, orphan closure & live verification (v2)
├── templates/
│   ├── en/AGENTS.md                    # 1:1 English edition of the ~30-line rules
│   ├── project-AGENTS.template.md      # Thin domain-specific AGENTS.md template (~22 lines)
│   └── bridges/                        # CLAUDE.md / Cursor .mdc / Copilot bridges
└── playbook/                           # 4 concise Chinese engineering essays (3 min each)
```

---

## 30-Second Quick Start (Zero Install)

Copy [templates/en/AGENTS.md](templates/en/AGENTS.md) (or [rules/AGENTS.md](rules/AGENTS.md) for Chinese) into your project root as `AGENTS.md`. That single file gives you all 6 engineering rules and all 3 stop lines immediately.

If your team mixes multiple AI tools, copy the matching bridge from [templates/bridges/](templates/bridges/) so every tool reads the same `AGENTS.md`.

---

## Cross-Agent Setup (Non-Intrusive)

This repository ships **no script that mutates your home directory**. Pick the native integration for your tool:

| Tool / Ecosystem | Setup | Result |
| :--- | :--- | :--- |
| **Open Skills CLI** | `npx skills add lee890720/agent-kit` | Installs `project-bootstrap` and `project-slimming` |
| **Antigravity** | Place or link this repo under global or workspace `plugins/agent-kit` | Auto-loads the canonical `rules/AGENTS.md` plus both progressive skills |
| **Codex** | Install or symlink `skills/project-bootstrap` and `skills/project-slimming`; reference `templates/en/AGENTS.md` or `rules/AGENTS.md` | Single source of truth shared across agents |
| **Claude Code** | Load as a plugin (`.claude-plugin/plugin.json`) or add [templates/bridges/CLAUDE.md](templates/bridges/CLAUDE.md) | Zero-copy `@AGENTS.md` bridge and both skills |
| **Cursor / GitHub Copilot** | Copy [lean-engineering.mdc](templates/bridges/lean-engineering.mdc) to `.cursor/rules/` or [copilot-instructions.md](templates/bridges/copilot-instructions.md) to `.github/` | Points every tool to the root `AGENTS.md` |

---

## Two Orthogonal Skills

| Skill | When to Use | What It Delivers |
| :--- | :--- | :--- |
| **[project-bootstrap](skills/project-bootstrap/SKILL.md)** | New project, major feature evaluation, heavy automation proposal, or adding `AGENTS.md` to a bare repo | 1-sentence goal, 3 non-goals, feasibility red-flag check, 5-min minimal probe, lean 4-piece skeleton |
| **[project-slimming](skills/project-slimming/SKILL.md)** | Bloated codebase, duplicate paths, fragile test suite, or repeated rework (read-only through Step 2 by default) | Step 0 health triage (no forced cuts on healthy small repos / redesign stop for broken paradigms), cross-repo orphan check, safety & retirement contracts, phased cleanup, multi-artifact live verification |

Day-to-day coding, bug fixing, and delivery are guarded directly by the always-on ~30-line rules — no extra skill needed.

---

## Public vs. Private Separation

- **This public kit** contains strictly OS-agnostic, tool-agnostic, domain-neutral engineering principles, skills, templates, and essays.
- **Keep private things private**: language preferences, machine-specific tool routing, credentials, and host paths belong only in your personal global config, while domain invariants and the single verification command belong in each repository's thin `AGENTS.md` (see [templates/project-AGENTS.template.md](templates/project-AGENTS.template.md)).

## License

[MIT License](LICENSE) · Maintained by **[GUBAI (谷白)](https://gubai.co)**.

## Related Projects

[agent-kit](https://github.com/lee890720/agent-kit) · [agent-vpn](https://github.com/lee890720/agent-vpn) · [agent-box](https://github.com/lee890720/agent-box)
