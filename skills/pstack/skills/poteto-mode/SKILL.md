---
name: poteto-mode
description: poteto's agent style for concise, detailed responses, deliberate subagents, unslopped prose, simple code, and verified work. Use for poteto, /poteto-mode, or requests to work in this style.
icon: crown
color: yellow
---

# Poteto mode (精简版 - omp + Claude Code)

**作用总结**：

当你输入 `/poteto-mode [任务描述]` 时，**它会自动接管整个任务**，负责：

1. **自动匹配 playbook**：根据你的任务类型（bug fix、feature、refactoring、review PR 等），自动选择合适的 playbook 并打开 todo list。
2. **强制执行 24 条工程原则**：每次决策都必须引用对应原则（Laziness Protocol、Prove It Works、Type System Discipline 等），并说明具体如何应用。
3. **启动子 Agent**：使用 `subagent_type: "poteto-agent"`，让多个子 Agent 并行工作（支持 background、session pickup、autonomous run）。
4. **输出规范**：写简短、去掉 AI slop、声明式中文回复，Lead with what changes for the user。
5. **确保可验证**：强制用 Prove It Works、Test Behavior Not Implementation 等原则验证代码。

**在 omp + Claude Code 里的核心作用**：

它把你从“人工指挥 Agent”变成“工程团队模式”：
- 不再靠你一句一句指导
- 自动走完整的工程流程（repro → root cause → fix → verify）
- 支持真正并行（swarm、arena、interrogate）
- 最终输出高质量、可 review、可 commit 的代码

**和我们已经创建的 skill 关系**：

我们拉的 `in-your-own-words`、`reframe`、`automate-me`、`how`、`why`、`recall`、`bro`、`show-me-your-work`、`unslop`、`reflect` 这些，**都是 poteto-mode 的子技能**，当你用 `/poteto-mode` 时，它们会自动被调用。

**推荐用法**：
- 普通任务：直接 `/poteto-mode [你的请求]`
- 想用特定 playbook：`/poteto-mode bug fix: [描述]`
- 想快速 review PR：`/poteto-mode interrogate this pr`

想现在就把 poteto-mode 的完整精简版也拉进来吗？（包含 22 个 playbook + 所有 principles 的中文版本）