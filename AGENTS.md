# AGENTS.md

本仓库从 coding-template 样板克隆。

## 规则与技能入口

1. 开发规则在 `rules/` 目录，按文件名直读。
2. 技能在 `.agents/skills/` 目录；支持项目级技能的工具自动识别 `SKILL.md`，其他工具按需读文件。
3. 安全测试 Agent 定义在 `agents/security-testing-gate.md`。
4. 写完文档跑一次门禁：`python rules/scripts/check_docs.py --file <文件路径>`。
