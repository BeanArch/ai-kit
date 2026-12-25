# pstack (10 skills, omp + Codex)

Selected skills from [cursor/plugins `pstack`](https://github.com/cursor/plugins/tree/main/pstack) v0.15.51 (Lauren Tan / poteto).

## Layout

- `skills/` — omp version. Install: copy each folder to `~/.agents/skills/<name>/`.
- `codex/` — Codex version. Install: symlink `~/.codex/skills/<name>` to `codex/<name>`, or copy the folder.

Included: `automate-me`, `bro`, `how`, `in-your-own-words`, `recall`, `reflect`, `reframe`, `show-me-your-work`, `unslop`, `why`.

## Harness differences

| Item | omp | Codex |
|---|---|---|
| Read-only subagent | `task` tool with `agent: scout` | `explorer` subagent |
| Structured question | `ask` | `request_user_input` |
| Chat history | `session://`, `history://<id>` | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`; archive in `~/.codex/archived_sessions/*.jsonl.zst` (`zstd -dc`) |
| Skill folder | `~/.agents/skills` (project `skills/`) | `~/.codex/skills` (project `.agents/skills`) |
| Authoring reference | `writing-for-agents` | `writing-for-agents` |
| Implicit trigger | no `disable-model-invocation` (omp hides flagged skills) | no flag (Codex reads `agents/openai.yaml` policy) |

The files that differ between the two versions are `automate-me`, `how`, `recall`, `reflect`, and `show-me-your-work`. Each carries a harness note at the top that points to the other version. The other five are identical in both folders.

Codex CLI 0.176+ does not list skill descriptions in the initial prompt. Mention the skill by name or use `$<name>` (for example, `$how`). Run `/skills` to pick one.

To update from upstream, copy a skill folder from `pstack/skills/<name>/`, then apply the table above again.
