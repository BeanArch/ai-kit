# 工作流程：全部 skill 的编排

把 50 个 skill 收成一条主线 + 若干入口 + 一层横切能力。主线的骨架来自 `ask-matt`，横切能力来自 `pstack`、`productivity` 与写作/教学类。

## 总览

```mermaid
flowchart TD
  IN["想法 / 输入"] --> ROUTE{"ask-matt<br/>该走哪条？"}
  ROUTE -->|"新想法，有仓库"| GWD["grill-with-docs"]
  ROUTE -->|"新想法，无仓库"| GM["grill-me"]
  ROUTE -->|"太大、看不清路"| WF["wayfinder<br/>decision tickets"]
  ROUTE -->|"外部 issue / PR"| TR["triage"]
  ROUTE -->|"难 bug / 回归"| DB["diagnosing-bugs"]
  ROUTE -->|"架构债"| ARCH["improve-codebase-architecture"]

  RES["research<br/>后台调研"] --> GWD
  QUES["to-questionnaire<br/>问别人"] --> GWD

  GWD <-->|"handoff 往返"| PROTO["prototype"]
  GM --> GWD
  WF -->|"map 清空"| SPEC

  GWD --> SPEC["to-spec"]
  SPEC --> TICKETS["to-tickets"]
  TICKETS --> IMPL["implement<br/>单 ticket / 小任务"]
  TICKETS --> IMPLSPEC["implement-spec<br/>整 spec，并行子 agent"]
  IMPL --> TDD["tdd"]
  IMPLSPEC --> TDD
  TDD --> REVIEW["code-review<br/>Standards + Spec"]
  REVIEW --> PR["pr"]
  PR --> RETRO["retro"]
  TR --> IMPL
  DB --> RETRO
  DB -.->|"没有可测的缝"| ARCH
  RETRO --> REFLECT["reflect<br/>沉淀进 skill"]
  ARCH -->|"选一个深化机会"| GWD
  IMPLSPEC --> RETRO
```

## 阶段 0：一次性准备（每个仓库一次）

| skill | 作用 | 产出 |
|---|---|---|
| `setup-matt-pocock-skills` | 配置 issue tracker、triage 标签词表、domain 文档布局 | `docs/agents/*.md`、`AGENTS.md`/`CLAUDE.md` 的 `## Agent skills` |
| `setup-pre-commit` | Husky + lint-staged + typecheck/test 守卫 | 提交时自动检查 |
| `git-guardrails-claude-code` | 挡住 `git push` / `reset --hard` / `clean -f` 等危险命令 | PreToolUse hook |
| `setup-ts-deep-modules` | dependency-cruiser 强制包入口 = 唯一公共面 | 深模块边界规则 |

写这些配置/文档前，先读 `writing-for-agents`（给 agent 看的文档怎么写）。

## 阶段 1：把想法变清楚

进来先 `ask-matt` 路由。核心动作是 **grilling**（一轮一轮问 frontier 上的问题，每问附带推荐答案），区别只在是否留档：

- **有工作目录** → `grill-with-docs`：驱动 `grilling` + `domain-modeling`，把术语沉淀到 `GLOSSARY.md`、把难逆转的决定写成 ADR。**默认选这个。**
- **无工作目录**（纯讨论、写作、方案） → `grill-me`：同一个 interview，不留档。
- 只想要 interview 原语本身 → `grilling`。

进入 grilling 之前可以先去补信息：

- `research`：后台 agent 查一手来源，落一份带引用的 Markdown，再带回 grilling。
- `to-questionnaire`：卡点在别人脑子里 → 给接收者写问卷；回收的答案作为 grilling / `to-spec` 的输入。

两个分流：

- **问题需要跑起来才有答案** → `prototype`：一次性代码回答一个设计问题。通过 `handoff` 进出（prototype 在独立目录），结论折回主线，prototype 以 `prototype/<name>` 分支保留并链接到 issue。
- **努力大到一整个 session 装不下** → `wayfinder`：先在 issue tracker 上画 **map**（一个 `wayfinder:map` issue），拆 `research` / `prototype` / `grilling` / `task` 四类 **decision tickets**（阻塞关系用 tracker 原生 blocking），每次 session 只解一个（research 除外）。map 清空后**不直接实现**，汇入 `to-spec` 把决策压成可建计划。只对真正"看不清路"的大活用它，别用于边界清楚的功能。

阶段 1–2 保持在**同一个上下文窗口**里（不要中间的 clear/compact），让 grilling、spec、tickets 长在同一份思考上。

## 阶段 2：把想法变成计划

| skill | 输入 | 产出 |
|---|---|---|
| `to-spec` | 当前对话（不重新面试） | spec 发到 tracker，打 `ready-for-agent`；包含 Problem / Solution / User Stories / Implementation Decisions / Testing Decisions / Out of Scope |
| `to-tickets` | spec / 计划 / 当前对话 | **tracer-bullet 垂直切片** tickets，每个声明 `Blocked by` 边；本地 `.scratch/<feature>/issues/NN-<slug>.md` 或 tracker 原生 blocking 链接。宽范围机械重构用 expand–contract 序列 |

`to-tickets` 会先跟你确认粒度与阻塞边，再发布。

## 阶段 3：实现

- **一个 ticket / 小工作** → `implement`：读 ticket + spec，在预先商定的缝上驱动 `tdd`（红→绿循环，一次一个切片），结束提交并调 `code-review`，修复提交在其上。
- **整个 spec** → `implement-spec`：把 tickets 当 **task graph**，在 integration branch 上按 ready **frontier** 并行起 implementer 子 agent（每个独立 worktree/branch，内部走 `tdd`），merger 子 agent 合并，全部完成后在 integration branch 上跑一次 `code-review`，用一个新子 agent 统一修复，更新/创建 draft PR，清理 worktree。适合"想编排而不是自己逐个 ticket 开车"。
- `tdd` 单独用：只想测试先行地建一个具体行为时。

## 阶段 4：评审、交付、复盘

- `code-review`：对固定基点（commit/branch/tag/merge-base）的 diff 做双轴并行评审 —— **Standards**（是否符合仓库文档化的编码标准）+ **Spec**（是否忠实实现原始 issue/spec）。
- `pr`：写 PR 正文（最小可视化 + 前后证据 + one-way/two-way door 判断）。model-invoked。
- `retro`：在同一个 session 里（clear 之前）回看，只提**环境**改进：导航指针、自动检查、编码标准、AGENTS.md、工具经济性、无操作指令、信息获取。机械错误 → 确定性检查；判断类 → 写进标准。
- `reflect`：把这次长任务的配方与教训沉淀成 skill 编辑。
- `loop-me`：把重复出现的循环（每周、每次发版…）做成 `workflows/*.md` 规格。
- `automate-me`：从最近对话历史生成自定义 `-mode` skill，固化实际工作方式。

## 入口（on-ramps）

| 场景 | 起点 | 说明 |
|---|---|---|
| 外部 issue / PR 堆积 | `triage` | 角色状态机：`needs-triage` → `needs-info` / `ready-for-agent` / `ready-for-human` / `wontfix`；分类 `bug` / `enhancement`。验证 repro、按需 grilling、写 agent brief。**不要 triage `to-tickets` 产出的 ticket**（已 agent-ready） |
| 难 bug / 间歇性失败 / 回归 | `diagnosing-bugs` | 先建立一条对本 bug 已变红的紧反馈回路，再理论化；修完带回归测试。之后同 session 跑 `retro`；若根因是没有好的测试缝 → `improve-codebase-architecture` |
| 架构维护 | `improve-codebase-architecture` | 扫描 deepening 机会出 HTML 报告；选一个 → grilling → 回主线 |

## 横切层（随时插入）

**理解与沟通**

| skill | 用途 |
|---|---|
| `in-your-own-words` | 动手前先用自己的话复述目标与问题 |
| `reframe` | 用相关领域的专家词汇把模糊请求重述得更精确 |
| `wait-what` | 上一条消息没听懂 → 用简化技术英语 + `GLOSSARY.md` 术语重讲 |
| `bro` | 把上一条消息翻译成无术语的人话 |
| `how` / `why` | 讲清一个子系统/特性怎么运作 / 当初为什么这么设计 |
| `recall` | 从聊天历史与共享记录重建某主题的当前状态简报 |

**留痕与交接**

| skill | 用途 |
|---|---|
| `show-me-your-work` | 把任务中的决策持续记进 TSV，留下可审阅的决策链 |
| `handoff` | 把当前会话压成交接文档（写到系统临时目录，含 suggested skills） |
| `claude-handoff` | 同上，并直接 `claude --bg` 起一个后台 agent 接手 |

**写作**

流程：`writing-fragments`（探索、只产片段，不做结构）→ `writing-shape`（把素材塑造成文章，逐段）或 `writing-beats`（素材编排成一条 beats 旅程）。完稿用 `unslop` 去 AI 味、行话和废话。

**词汇与设计底层**（被上层 skill 拉入，也可单独用）

| skill | 用途 |
|---|---|
| `domain-modeling` | 主动打磨领域模型：挑战模糊术语、记录 ADR、维护 `GLOSSARY.md` |
| `codebase-design` | 深模块词汇（module / interface / depth / seam / adapter / leverage / locality），设计模块形状时用 |
| `software-factory` | 设计"软件工厂"（tasks / runs / services）时的统一术语 |

**执行与特殊场景**

| skill | 用途 |
|---|---|
| `wizard` | 只有人能做的步骤 → 生成交互式 bash 向导（开 URL、收集值、写 `.env`/GitHub secrets） |
| `teach` | 用当前目录做有状态教学空间，多会话学习（lessons/reference/learning-records） |
| `chief-of-staff` | 单 session 长期目标：协调子 agent 与 schedule，同时管战术与战略 |
| `migrate-to-shoehorn` | 把测试里的 `as` 断言迁到 `@total-typescript/shoehorn` |
| `scaffold-exercises` | 生成能过 lint 的练习目录结构 |
| `writing-for-agents` | 写/改 skill、`AGENTS.md`、`CLAUDE.md` 时的参考（含 SKILL-MECHANICS） |

## 上下文卫生

- 阶段 1–2（grilling → spec → tickets）不 clear。
- 每个 `implement` 用新窗口，只读 ticket + spec。
- 接近 smart zone（~150k tokens）时，在最近的**阶段边界**处理，不要带病继续。
- 阶段边界五选一：**Continue**（默认，先排除）→ **clear**（后面用不到当前上下文）→ **handoff**（换 harness/目录/同事/分叉）→ **subagent**（紧范围任务）→ **compact**（兜底默认）。详见 `skills/engineering/ask-matt/PHASE-BOUNDARIES.md`。

## 全部 skill 归类索引

| 类别 | skills |
|---|---|
| 准备/环境 | `setup-matt-pocock-skills` `setup-pre-commit` `git-guardrails-claude-code` `setup-ts-deep-modules` |
| 澄清/计划 | `ask-matt` `grilling` `grill-with-docs` `grill-me` `research` `to-questionnaire` `prototype` `wayfinder` `to-spec` `to-tickets` |
| 实现/评审/交付 | `implement` `implement-spec` `tdd` `code-review` `pr` |
| 入口 | `triage` `diagnosing-bugs` `improve-codebase-architecture` |
| 复盘/沉淀 | `retro` `reflect` `loop-me` `automate-me` |
| 沟通/理解 | `in-your-own-words` `reframe` `wait-what` `bro` `how` `why` `recall` `show-me-your-work` |
| 交接 | `handoff` `claude-handoff` |
| 写作 | `writing-fragments` `writing-shape` `writing-beats` `unslop` `writing-for-agents` |
| 词汇/设计 | `domain-modeling` `codebase-design` `software-factory` |
| 特殊场景 | `wizard` `teach` `chief-of-staff` `migrate-to-shoehorn` `scaffold-exercises` |
