# Harness Adapters

The rest of this skill describes roles and actions. This file maps them to the harness you are running in. Identify it from the tools you actually have, read only its section, and trust your live tool schemas over this file if they differ.

## Rules for every harness

- **Roles are not built in.** If an agent named `coder`, `reviewer` or `fixer` is configured, use it. Otherwise dispatch the harness's general agent and start the brief with the role: what it does, whether it may edit (from the [FANOUT.md](FANOUT.md) roster), "do not spawn agents", "do not ask the user; return `NEEDS_CONTEXT`", and the report format.
- **A read-only role needs enforcement or a check.** If its tools can't be restricted, state "do not edit files" in the brief and compare `git status` and the diff before and after the review.
- **Model not available?** If Haiku can't be selected for the subagents, ask the user which cheap model to use. Never let them silently inherit the main agent's model.
- **No subagent tool?** Write the plan, then stop and ask the user to run it in a Haiku session, or to approve doing it in this one.
- **Plan file:** `.agents/plan/<task>.md`, except where a section below says otherwise.

## Claude Code

- **Dispatch:** `Agent` with `subagent_type` (`general-purpose`, or `Explore` for searches), `model: "haiku"` on every dispatch and, where the tool offers it, the roster's `effort`.
- **Continue the same agent:** `SendMessage` to its ID or name.
- **Isolation:** `isolation: "worktree"`. By default the worktree branches from the default branch, not your current `HEAD`, so don't use it for a slice that needs unmerged work.
- **Custom agents (optional):** `~/.claude/agents/` or `.claude/agents/`, with `model`, `effort`, `tools` and `maxTurns`.

## OpenCode

- **Dispatch:** the `subagent` tool with the configured agent's name; built-ins are `general` and `explore`. The model comes from the agent's configuration, so don't pass one. Before using `general` or `explore`, check that they are configured for Haiku; otherwise they inherit the main agent's model.
- **Continue the same agent:** pass the `sessionID` returned by the original dispatch.
- **Isolation:** create a git worktree yourself.
- **Plan file:** `.opencode/plan/<task>.md`.
- **Custom agents:** `~/.config/opencode/agents/`, `.opencode/agents/`, or `opencode.jsonc`. Models are `provider/model#variant`, where the variant sets effort. The IDs this skill was written with:

| Role | Model |
|---|---|
| Main agent (`plan` / `build`) | `azure-fable/claude-opus-5-6`, `#high` planning, `#medium` coordinating |
| `coder`, `explore` | `azure-fable/claude-haiku-5-5` |
| `reviewer`, `fixer` | `azure-fable/claude-haiku-5-5#high` (`reviewer` at `#xhigh` for risky slices) |

- **Spend:** `opencode stats`.

## OpenClaw

- **Dispatch:** `sessions_spawn` with `task`, `taskName`, `model`, `thinking` and `cwd` set to the repository; keep the default isolated context. An invalid `model` falls back to the default with only a warning, so check that `resolvedModel` in the result is Haiku.
- **Wait:** `sessions_yield`. Don't poll.
- **Continue the same agent:** `sessions_send` to the child's session key. If that is refused, spawn a new child with the slice spec, the diff and the findings.
- **Isolation:** `worktree: true`.

## Antigravity

- **Dispatch:** `invoke_subagent` with `TypeName` (`self` for `coder`, `fixer` and `reviewer`, which must run tests; `research` for `explore`), `Role` and `Prompt`.
- **Continue the same agent:** `send_message`. This works while it is idle, not after it is killed.
- **Isolation:** the `Workspace` option set to `branch`.
- **Models:** agent definitions take a tier, not a model ID. Haiku can't be selected this way, so ask the user to approve `flash` for the subagents. Set it explicitly; the default is `inherit`.
- **Custom agents:** `.agents/agents/<name>.md` or `~/.gemini/config/agents/`.
- **Task ledger:** there is no todo tool, so keep a task artifact. `manage_task` is for background processes.
