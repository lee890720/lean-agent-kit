# 模板选用指南

本目录提供零安装、纯声明式的规范与桥接模板，避免在多个项目里重复抄写同一套通用规则。

| 你的场景 | 推荐拿哪个文件 | 放到哪里 |
| :--- | :--- | :--- |
| **30 秒单项目试吃**（中文） | [../rules/AGENTS.md](../rules/AGENTS.md) | 复制为目标项目根目录的 `AGENTS.md` |
| **30 秒单项目试吃**（英文） | [en/AGENTS.md](en/AGENTS.md) | 复制为目标项目根目录的 `AGENTS.md` |
| **已启用全局宪法/插件，想新建或瘦身项目入口** | [project-AGENTS.template.md](project-AGENTS.template.md) | 复制为项目根目录 `AGENTS.md`，只填 4–8 条领域专属不变量与唯一验证入口 |
| **使用 Claude Code** | [bridges/CLAUDE.md](bridges/CLAUDE.md) | 复制为项目根目录 `CLAUDE.md`（通过 `@AGENTS.md` 单源引用） |
| **使用 Cursor** | [bridges/lean-engineering.mdc](bridges/lean-engineering.mdc) | 复制为项目根目录 `.cursor/rules/lean-engineering.mdc` |
| **使用 GitHub Copilot** | [bridges/copilot-instructions.md](bridges/copilot-instructions.md) | 复制为项目根目录 `.github/copilot-instructions.md` |

## 单一真相源约定

- 中文通用宪法只在 [../rules/AGENTS.md](../rules/AGENTS.md) 维护唯一权威正文；英文版 [en/AGENTS.md](en/AGENTS.md) 保持 1:1 条款对齐，并独立放在 `templates/en/` 下，避免支持自动合并 `rules/` 目录的插件把中英文同时加载进上下文。
- 各项目自己的 `AGENTS.md` 不要复抄通用工程原则，只写不可压缩的领域边界、验证命令与文档路由。
