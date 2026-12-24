# pstack + matt 结合使用流程建议

**版本**：omp + Claude Code 友好版  
**说明**：本建议是**不合并 skill**，而是**结合使用**，给出清晰的开发流程建议。

---

## 推荐开发流程建议

以下是推荐的**完整开发流程**，你可以按这个顺序执行：

### 阶段1：理解阶段（理解需求 + 看代码）
**目标**：确保自己和 matt 都完全理解了需求和代码。

**推荐调用**：
- matt: /in-your-own-words [你的任务描述]
- pstack: /in-your-own-words [你的任务描述]
- matt: /how [你想理解的子系统或代码]
- pstack: /how [你想理解的子系统或代码]
- matt: /why [为什么这么设计的]
- pstack: /why [为什么这么设计的]

**示例**：
```
matt, /in-your-own-words build a new user profile feature
pstack, /how does the current authentication flow work?
```

### 阶段2：澄清描述阶段（让描述更清晰）
**目标**：把模糊的需求描述改成清晰、精确的描述。

**推荐调用**：
- matt: /reframe [你的请求]
- pstack: /reframe [你的请求]

**示例**：
```
matt, /reframe the current login flow is messy
pstack, /reframe the current login flow is messy
```

### 阶段3：深入理解阶段（看代码、看历史）
**目标**：深入了解代码实现和设计历史。

**推荐调用**：
- matt: /how [具体功能或代码]
- pstack: /how [具体功能或代码]
- matt: /why [为什么这么设计]
- pstack: /why [为什么这么设计]

### 阶段4：设计阶段（架构设计）
**目标**：决定系统边界、接口、模块结构。

**推荐调用**：
- matt: /architect [设计问题]
- pstack: /architect [设计问题]

**示例**：
```
matt, /architect this feature boundary should be here
pstack, /architect this feature boundary should be here
```

### 阶段5：Review 阶段（代码审查）
**目标**：快速 review PR 或代码。

**推荐调用**：
- matt: /no-comments [PR 或代码]
- matt: /interrogate [PR 或代码]
- pstack: /no-comments [PR 或代码]
- pstack: /interrogate [PR 或代码]

### 阶段6：输出优化阶段（让回复更干净）
**目标**：让 matt 的回复更简洁、去掉 slop。

**推荐调用**：
- matt: /unslop [回复内容]
- pstack: /unslop [回复内容]

### 阶段7：记录决策阶段
**目标**：把重要决策记录下来。

**推荐调用**：
- matt: /show-me-your-work
- pstack: /show-me-your-work

### 阶段8：总结复用阶段
**目标**：把这次任务的 lesson 记录下来。

**推荐调用**：
- matt: /reflect [任务描述]
- pstack: /reflect [任务描述]

---

## 使用建议

1. **推荐顺序**（日常最常用）：
   - 先 `/in-your-own-words` 确保理解
   - 再 `/reframe` 让描述更清晰
   - 最后 `/unslop` 让回复更干净

2. **长期习惯**：可以用 `/automate-me` 把你的工作方式固化成 reusable skill。

3. **全流程自动**：可以用 `/poteto-mode` 开启自动模式（可选）。

---

**文件已保存在**：
`/Users/dou.zhang/Documents/code/ai-kit/skills/pstack/README-omp.md`

---

**请问**：这个版本**理解正确**了吗？

如果你觉得还可以，我可以再帮你把这个流程写得更详细一些，或者把示例改成更具体的代码项目。