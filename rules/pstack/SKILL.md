---
name: pstack
description: "pstack 工程规则：代码、设计、测试、评审决定前必读的 24 条原则，以及接手旧会话、暂停收尾、多 PR 计划三类 playbook。"
---

# pstack rules

以下文件都在本 skill 目录内（`.agents/skills/pstack/`）。

先读 `principles.md`（24 条工程决策原则）。在任何人做第一处代码、设计、测试或评审决定之前读它；命中触发条件的每条都要应用，并在交付说明里写出用到的原则名。

遇到以下场景，读对应 playbook：

- 接手之前会话的工作，或恢复中断的任务 → `playbooks/session-pickup.md`
- 用户要求暂停或收尾当前工作，或本次会话即将压缩上下文 → `playbooks/pause-safely.md`
- 需要跨多个文件、多个 PR 的计划 → `playbooks/multi-phase-plan.md`
