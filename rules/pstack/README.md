# rules/pstack

pstack 工程原则与 playbook 的规则包。以**仓库内 skill**（`.agents/skills/pstack/`）分发，不修改仓库共用的 `AGENTS.md`。本 README 写给执行安装的 agent 看：按下面的步骤做就能完成安装和 harness 切换。

## 文件

- `SKILL.md` — 入口与路由，skill 名 `pstack`。
- `principles.md` — 24 条工程决策原则。
- `playbooks/session-pickup.md` — 接手之前会话 / 恢复中断任务。
- `playbooks/pause-safely.md` — 暂停前落盘并写恢复检查点。
- `playbooks/multi-phase-plan.md` — 多阶段 / 多 PR 计划。
- `README.md` — 本文件，不随规则安装。

## 给 agent 的执行清单

目标：把本目录装成目标 git 仓库的 `.agents/skills/pstack/`，并让本机的 omp 与 Codex 常驻触发它。

1. 定位目标仓库根目录：在该仓库运行 `git rev-parse --show-toplevel`。
2. 复制规则文件到 `<repo>/.agents/skills/pstack/`：复制本目录下的 `SKILL.md`、`principles.md`、`playbooks/`，不复制 `README.md`。不要修改 `<repo>/AGENTS.md`。

   ```bash
   src="<本 README 所在目录>"
   repo="$(git -C <目标仓库> rev-parse --show-toplevel)"
   mkdir -p "$repo/.agents/skills/pstack"
   rsync -a --exclude README.md "$src/" "$repo/.agents/skills/pstack/"
   ```

   完成标准：`$repo/.agents/skills/pstack/SKILL.md` 存在，且 `principles.md`、`playbooks/session-pickup.md`、`playbooks/pause-safely.md`、`playbooks/multi-phase-plan.md` 都在。
3. 配置本机常驻路由（默认做；用户明确只要仓库内 skill 时跳过）。把下面这段追加到 `~/.agents/AGENTS.md`（omp）和 `~/.codex/AGENTS.md`（Codex）。文件不存在就新建；已有 `## pstack 规则` 段就跳过，不要重复追加：

   ```markdown
   ## pstack 规则

   - 若当前仓库有 `.agents/skills/pstack/SKILL.md`，开工前先读它，并按里面的规则执行。
   ```

   完成标准：两个文件都包含且只包含一份该路由句。
4. 可选（仅 Codex）：想让 Codex 的 skill 列表显示描述，在 `~/.codex/config.toml` 的 `[features]` 下设置 `omit_skill_descriptions = false`。已有 `[features]` 段就合并，不覆盖其它键；不确定时跳过，不影响触发。
5. 验证并报告：

   ```bash
   cd "$repo"
   test -f .agents/skills/pstack/SKILL.md && echo "files ok"
   omp render-system 2>/dev/null | grep -q 'pstack' && echo "omp ok"
   codex debug prompt-input "hi" 2>/dev/null | grep -q 'pstack' && echo "codex ok"
   ```

   `codex` 不在 PATH 时跳过该项并说明。若第 3 步已做，两个 prompt 里都应能找到路由句 `若当前仓库有`。

   报告内容：安装的文件路径、各行检查结果、跳过的步骤。

## 触发方式

- omp：skill 描述可见，按描述自动匹配；也可直接提 `pstack`。
- Codex：0.176+ 默认只显示 skill 名和路径。配了第 3 步的全局路由句后，Codex 会在开工前主动读它；也可用 `$pstack`、`/skills` 或提 `pstack`。
- 适用范围：任何扫描 `.agents/skills` 的 agent（omp、Codex 实测）。只扫自有目录（如 `.claude/skills`）的 agent 需要自行映射到 `.agents/skills/pstack/`。
- 其它环境要常驻触发：在它自己的全局规则文件里加同一句路由。

## 卸载

- 删除 `<repo>/.agents/skills/pstack/`。
- 从 `~/.agents/AGENTS.md`、`~/.codex/AGENTS.md` 删除 `## pstack 规则` 段。

## 新增 playbook

把文件放到 `playbooks/<name>.md`，在 `SKILL.md` 的 playbook 列表加一行：`<触发场景> → playbooks/<name>.md`。

## 来源

[cursor/plugins pstack](https://github.com/cursor/plugins/tree/main/pstack) v0.15.51（Lauren Tan / poteto）。原则名和 playbook 名保留英文原文，说明改写为中文并去掉 harness 绑定。
