# coding-template

编码仓库样板。新编码项目从本仓库克隆起步。

## 结构

- `AGENTS.md` — Agent 工作规则入口。
- `rules/` — 开发规则与文档门禁脚本 `check_docs.py`。
- `.agents/skills/` — 项目级技能，按场景分组索引见下。
- `agents/security-testing-gate.md` — 安全测试 Agent 定义。

## 怎么用

技能靠 description 自动触发，也可以 `/技能名` 手动调。日常主回路由 `rules/开发流程.md` 驱动：

```text
pre-plan-research → ce-plan → ce-work → Security-Testing-Gate
→ ce-simplify-code → ce-code-review → comprehensive-testing
→ ce-compound → ce-handoff
```

标 ⭐ 的是主回路成员，其余按场景查表。

## 技能索引

### 规划与决策

| 技能 | 何时用 |
|---|---|
| `ce-plan` ⭐ | 多步骤工作的结构化计划。 |
| `pre-plan-research` ⭐ | 写计划前的多维度专家调研，含近 30 天社区民意。 |
| `ce-brainstorm` | 把模糊或宏大的想法探索成需求级计划。 |
| `ce-ideate` | 出主意并评估，选型前发散。 |
| `ce-doc-review` | 用多角色视角评审需求、计划、规格。 |
| `ce-bakeoff` | 并行开发多个候选方案，合成优胜路线。 |
| `ce-pov` | 对方案或外部技术做证据裁决。 |
| `ce-prototype` | 一次性原型回答「该怎么工作、手感如何」。 |
| `ce-strategy` | 起草或更新产品策略文档。 |

### 实现与修复

| 技能 | 何时用 |
|---|---|
| `ce-work` ⭐ | 按计划或明确要求端到端实现。 |
| `ce-debug` ⭐ | bug 与失败行为的诊断闭环。 |
| `ce-explain` | 基于证据解释现状的成因。 |
| `ce-optimize` | 指标驱动的测量优化循环。 |
| `ce-noslop` | 去 AI 腔，把文字改平实。 |
| `wtf` | 当场大白话重讲上一条消息或指定文件。 |

### 质量与审查

| 技能 | 何时用 |
|---|---|
| `Security-Testing-Gate` ⭐ | 安全攻防测试（Agent，定义在 `agents/`）。 |
| `comprehensive-testing` ⭐ | 功能完成后的回归加固。 |
| `ce-code-review` ⭐ | 审查 diff/PR：bug、回归、测试、标准。 |
| `ce-simplify-code` ⭐ | 保行为简化代码，修剪无价值测试与注释。 |
| `ce-test-browser` | 当前分支受影响页面的浏览器测试。 |

### 交付与协作

| 技能 | 何时用 |
|---|---|
| `ce-handoff` ⭐ | 写会话交接文件。 |
| `ce-commit-push-pr` | 提交、推送、开 PR。 |
| `ce-resolve-pr-feedback` | 裁决并修复 PR 上已有的反馈。 |
| `ce-babysit-pr` | 看护 PR 直到可合并。 |
| `ce-dogfood` | 分支的真实浏览器 QA，顺手修小破损。 |
| `ce-polish` | 按用户实时反馈打磨交互。 |
| `lfg` | 一句话全自动端到端交付。 |
| `afg` | 定时自治：挑任务、委派、收尾。 |
| `ce-proof` | 向 Proof 平台发布或协作 markdown。 |

### 反馈与沉淀

| 技能 | 何时用 |
|---|---|
| `ce-compound` ⭐ | 把教训沉淀成测试、规则或标准。 |
| `ce-retro` | 复盘会话，找环境性损耗。 |
| `ce-setup` | 检查修复工具链，起草编码标准。 |

### 独立工具

| 技能 | 何时用 |
|---|---|
| `learn` | 系统学会一个概念：摸底、分层讲解、出题验证（`/learn`）。 |
| `last30days` | 近 30 天社区调研。 |
| `playwright-cli` | 浏览器自动化 CLI。 |
| `ub-mode` | 减法原则编码模式（`/ub-mode`）。 |
| `ce-help` | Compound Engineering 入口向导。 |

## 更新源

- [Compound Engineering 插件](https://github.com/EveryInc/compound-engineering-plugin)——`ce-*` 系列技能来源。
- [last30days 技能](https://github.com/mvanhorn/last30days-skill)——近 30 天社区调研技能来源。
