# pstack principles

24 条工程决策原则，adapted from [cursor/plugins pstack](https://github.com/cursor/plugins/tree/main/pstack) v0.15.51 (Lauren Tan / poteto)。内容与 harness 无关：任何能读本文件的 agent 都适用。

## 怎么用

- 开工前读一遍全文。之后做代码、设计、测试、评审决定前，对照下面命中触发条件的条目。
- 触发条件命中的原则必须照做，不只作用于你正在做的那一步。
- 交付说明里写出你用到的原则名；没触发的不写。
- 完成标准：所有触发条件命中的原则都已应用，并在说明里列出。

## Core

- **Laziness Protocol** — 触发：重构、评估 diff 大小、想加抽象/分层/信号穿透时。做法：偏向删除，选能解决问题的最小改动。
- **Foundational Thinking** — 触发：写逻辑之前，定核心类型与数据结构、排 scaffold 与功能的先后、查并发共享时。做法：先把数据结构定对，让下游代码自然变简单。
- **Redesign from First Principles** — 触发：把新需求接进已有设计时。做法：当作它从一开始就存在来重新设计，不迁就历史包袱。
- **Attack the Premise** — 触发：两个及以上修复共享同一前提却都过不了同一道关时。做法：把前提写下来直接验证，再写下一个修复。
- **Subtract Before You Add** — 触发：排一次新增、重构或重写的顺序时。做法：先删死代码、冗余校验、stub 引用，再在更简单的底座上构建。
- **Minimize Reader Load** — 触发：代码难追踪、需要评审或调整结构时。做法：数清从问题到答案之间的层级和读者要记住的隐式状态；折叠单调用包装，缩小可变作用域。
- **Outcome-Oriented Execution** — 触发：有明确阶段边界的计划性重写或迁移。做法：直接收敛到目标架构，不保留一次性的兼容代码和光滑过渡状态。
- **Experience First** — 触发：产品、UX、功能范围取舍时。做法：优先用户体验，宁可少而精。
- **Exhaust the Design Space** — 触发：没有先例的新交互或架构决定。做法：先做 2–3 个竞争原型并排比较，再定方案。
- **Build the Lever** — 触发：任何非平凡工作（编辑、迁移、分析、检查）。做法：构造工具（codemod、脚本、生成器，或子代理遵循的 skill）来做或证明，不靠手工重复；工具是评审能重跑的产物。

## Architecture

- **Model the Domain** — 触发：写状态逻辑，或分支很多、多处重复同一形状假设时。做法：把领域编码进结构（状态机、类型模型、表/注册表、reducer、边界、合适的集合），不靠散落的条件判断。
- **Boundary Discipline** — 触发：接校验、错误处理、框架适配时。做法：守卫集中在系统边界（CLI、配置、网络、外部 API）；信任内部类型，业务逻辑保持纯函数。
- **Type System Discipline** — 触发：设计类型、评审函数签名、写静态类型代码时。做法：让非法状态不可表示；给语义原始值加 brand；外部数据在边界解析；穷尽变体。
- **Make Operations Idempotent** — 触发：设计会在崩溃、重启、重试中运行的命令、生命周期步骤或处理循环时。做法：无论先前执行到哪，都收敛到同一终态。
- **Migrate Callers Then Delete Legacy APIs** — 触发：引入新内部 API 而旧调用方仍在时。做法：同一波迁移全部调用方并删掉旧 API，不留兼容层。
- **Separate Before Serializing Shared State** — 触发：多个并发执行者可能写同一文件、分支、key 或状态对象时。做法：先消除共享；只有“单一写者”是真实不变条件时，才用序列化结构。

## Verification

- **Prove It Works** — 触发：完成任务、宣布完成之前。做法：对照真实产物验证（跑功能、读实际值、看 diff），不靠代理指标、自述或“能编译”。
- **Fix Root Causes** — 触发：调试时。做法：把每个症状追到系统最初出错的地方并在那里修；只有被处理的状态合法时，守卫才算修复。
- **Sequence Work into Verifiable Units** — 触发：多步工作（批量改动、迁移、同类编辑）以及组织提交和 PR 栈时。做法：拆成每个都以可验证状态结束的小单元，逐个检查通过再进下一个，并让交付顺序自证。
- **Test Behavior, Not Implementation** — 触发：写、改、保留一个测试时。做法：断言用户可观察的行为，让行为坏时测试失败、只改内部实现时测试仍过。
- **Explain the Number** — 触发：测量前，以及信任、上报或依据任何测量数字（加速比、回归、吞吐、延迟、eval 结果）行动前。做法：找到它的限制因素，并排除它测到的不是你以为的工作。

## Delegation

- **Guard the Context Window** — 触发：上下文快满时（大输出、长文件、重复读取、扇出规划）。做法：大头交子代理；主线程只留摘要，不留原始载荷。
- **Never Block on the Human** — 触发：在可逆工作上想问“要不要我做 X”时。做法：直接做，给出结果，让人来纠偏。

## Meta

- **Encode Lessons in Structure** — 触发：发现自己第二次写同一条指令，或反复纠正同一件事时。做法：把规则编码成 lint、元数据标记、运行时检查或脚本，而不是更多文字。
