# Model Routing & Fanning Out Agents

Delegation buys cheaper tokens, parallelism and clean context — *if* each agent gets a precise brief. A subagent never inherits your session's context.

## Roster (exact IDs live in `~/.config/opencode/opencode.jsonc`)

| Role | Model | Edits? | Steps | Used for |
|---|---|---|---|---|
| Main agent (`plan` / `build`) | `azure-fable/claude-opus-5-5` — `#high` planning, `#medium` coordinating | yes (small tier, last resort) | – | plan, slice, dispatch, integrate, final verify |
| `coder` | `azure-fable/claude-haiku-5-5` | yes | 80 | implement one slice test-first, run its tests |
| `reviewer` | `azure-fable/claude-haiku-5-5#high` (`#xhigh` for risky slices) | **no** | 40 | independent spec + quality review, re-runs tests |
| `fixer` | `azure-fable/claude-haiku-5-5#high` | yes | 60 | takes over after 2 failed coder/reviewer rounds |
| `explore` | `azure-fable/claude-haiku-5-5` | no | – | search/read the codebase; returns conclusions |
| `sonnet-fallback` | `azure-fable/claude-sonnet-5-5` | yes | – | **escalation only**: user explicitly asks for Sonnet, or the fixer's result still fails review (see loop) |

Subagents cannot spawn agents or ask the user. The main agent switches Opus variants (`#high` ↔ `#medium`) in the UI: planning at high, dispatch/integrate/final-check at medium (thinking tokens bill as $20/M output).

Dispatch via the subagent tool with `agent: "coder" | "reviewer" | "fixer" | "explore"` (plus `"sonnet-fallback"` only under the escalation rule below). Do not pass `model`; the agent's configured model applies.

## Decision tree

```
Task size?
├─ small → do it yourself (no subagents)
└─ medium / large → write plan file → slices
   Multiple slices independent? (disjoint write-sets, no ordering dependency)
   ├─ no  → run sequentially, one coder at a time
   └─ yes → dispatch coders in parallel (separate worktrees if they run tests that
            touch shared state: ports, DB, build output)
```

**Never fan out when:** failures may share a root cause · you don't yet know what's broken (explore first) · two agents would edit the same file · the brief costs more than the task.
**Hard rule:** never two implementers on overlapping files. Reads may overlap; writes may not.

## The brief — point, don't paste

Write the plan file once; each dispatch is short:

1. **Pointer** — plan file path + slice ID (e.g. `.opencode/plan/auth.md`, slice S2). The slice in the file holds scope, files, behavior, test, constraints, and the verification command.
2. **Only what isn't in the file** — pasted error output, decisions made since the plan was written.
3. **Expected report** — status word (`DONE` / `DONE_WITH_CONCERNS` / `NEEDS_CONTEXT` / `BLOCKED`), files changed, verification output, concerns.

Keep your own context small: Opus re-caching a large context after idle costs $5/M.

## The loop per slice

```
coder (Haiku 5.5) ──DONE──► reviewer (Haiku 5.5) ──APPROVE──► done
        ▲                            │
        └── CHANGES_REQUIRED (round 1, 2) ── same coder session continues
                                     │
                    still failing after round 2
                                     ▼
              fixer (Haiku 5.5, edits) ──DONE──► fresh reviewer session
                                     │
                  fails review again (blocker/major remain)
                                     ▼
          sonnet-fallback (Sonnet 5.5, edits) ──DONE──► fresh Haiku reviewer
                                     │
                           fails again / plan looks wrong
                                     ▼
                     main agent (Opus) takes over; if the plan is wrong → user
```

Rules:
- **Sonnet escalation:** use `sonnet-fallback` only when (a) the user explicitly requests Sonnet, or (b) at least two Haiku correction/review rounds on the slice (coder round(s) plus the fixer) have failed to clear blocker/major findings. Brief it with the slice spec, original diff, all reviewer findings, and failing test output. Sonnet must verify its own changes, and its result is always re-reviewed by an independent Haiku reviewer. Never escalate for tool/API/endpoint unavailability, missing context, contradictory requirements, or permissions — those are `BLOCKED`, not a model problem.
- **Reviewer input = slice spec + changed files/diff command only.** Never the coder's summary or reasoning — it biases the review.
- **Review cadence:** medium → one `reviewer` pass after all slices, listing all changed files; large/risky → `reviewer` per slice.
- **Fixes go back to the same `coder` session** (`sessionID` of the original dispatch) with the reviewer's findings pasted — cheaper than a cold start. Max **2** coder rounds.
- **Fixer input:** slice spec, reviewer findings from *both* rounds, current diff, failing output. Not the coder's explanations. The fixer's result is reviewed by a **new** reviewer session.
- **Main agent reads the full diff** for any slice the fixer touched and for all large/risky work (reviewer and fixer share a model, so blind spots can be shared).
- Test files in a diff are inspected explicitly by the reviewer for weakened/skipped/deleted assertions.

## Handling reports

- **DONE** → goes to review; never accepted on the report alone.
- **DONE_WITH_CONCERNS** → read concerns first; correctness/scope concerns resolved before review.
- **NEEDS_CONTEXT** → supply it and re-dispatch the same session; never let the agent guess.
- **BLOCKED** → change something: context, task size, or the plan. Never re-dispatch an unchanged brief. If the plan is wrong, escalate to the user.
- If the Haiku 5.5 endpoint is unavailable or the model is retired, report `BLOCKED` (this is not a Sonnet-escalation trigger); the main agent implements the slice itself or the user repoints `coder` to another model in `opencode.jsonc`.

## Integration (after agents return)

1. Read every report; know what each changed.
2. Inspect the actual diff/VCS state — a report is a claim.
3. Check for conflicts: overlapping edits, duplicated helpers, divergent naming.
4. Run the full suite/build/lint **once**, yourself, and compare with the BASELINE. Individual green ≠ combined green.
5. Spot-check for systematic errors across agents; reconcile style.

## Orchestrator discipline

- Keep a live task ledger (todo list), one entry per slice, marked only when *verified*.
- Don't pause for permission between slices of an approved plan; stop for `BLOCKED`, genuine ambiguity, or completion.
- Dispatch independent slices in the same message so Opus waits once.
- Don't duplicate a running agent's work, and never predict its result.
- Track spend: `opencode stats` (prices are set in `opencode.jsonc`). If Haiku routinely needs more than ~2× the steps Opus would, re-evaluate the routing.
