# Model Routing & Fanning Out Agents

Delegation buys cheaper tokens, parallelism and clean context — *if* each agent gets a precise brief. A subagent never inherits your session's context.

## Roster

Models are defaults. [HARNESSES.md](HARNESSES.md) says how to dispatch, continue and configure these roles in each harness, and what to use when a model isn't available.

| Role | Model and effort | Edits? | Max steps (where configurable) | Used for |
|---|---|---|---|---|
| Main agent | Opus 5.6 — `high` planning, `medium` coordinating | **no** (plan file and decision log only) | – | plan, slice, dispatch, orchestrate, final check |
| `coder` | Haiku 5.5 | yes | 80 | implement one slice test-first, run its tests |
| `reviewer` | Haiku 5.5, `high` (`xhigh` for risky slices) | **no** | 40 | independent spec + quality review, re-runs tests; runs the baseline and the final full suite |
| `fixer` | Haiku 5.5, `high` | yes | 60 | takes over after 2 failed coder/reviewer rounds |
| `explore` | Haiku 5.5 | no | – | search/read the codebase; returns conclusions |

Subagents must not spawn agents (some harnesses allow it) and cannot ask the user. Where the harness lets the user switch the main agent's effort: planning at high, dispatch/integrate/final-check at medium (thinking tokens bill as $20/M output).

**Hard rule:** all coding, reviewing, fixing and test runs go to Haiku. The main agent never takes them over, however small the change or however many rounds have failed. Only the user can approve another model for this work.

## Decision tree

```
Task size?
├─ small → one coder, then one reviewer (slice goes in the brief, no plan file)
└─ medium / large → write plan file → slices
   Multiple slices independent? (disjoint write-sets, no ordering dependency)
   ├─ no  → run sequentially, one coder at a time
   └─ yes → dispatch coders in parallel (separate worktrees if they run tests that
            touch shared state: ports, DB, build output)
```

**Never fan out when:** failures may share a root cause · you don't yet know what's broken (explore first) · two agents would edit the same file.
**Hard rule:** never two implementers on overlapping files. Reads may overlap; writes may not.

## The brief — point, don't paste

Write the plan file once; each dispatch is short:

1. **Pointer** (small tier: the slice itself) — plan file path + slice ID (e.g. `<plan dir>/auth.md`, slice S2). The slice in the file holds scope, files, behavior, test, constraints, and the verification command.
2. **Only what isn't in the file** — pasted error output, decisions made since the plan was written, companion skills to load ([SKILLS.md](SKILLS.md)).
3. **Expected report** — status word (`DONE` / `DONE_WITH_CONCERNS` / `NEEDS_CONTEXT` / `BLOCKED`), files changed, concerns, and for each verification command: the command, exit code, pass/fail counts and the actual output of any failure.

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
     main agent (Opus) rewrites the slice ──► fresh coder, same loop, once
                                     │
                               fails again
                                     ▼
                                   user
```

Rules:
- **Reviewer input = slice spec + changed files/diff command only.** Never the coder's summary or reasoning — it biases the review.
- **Review cadence:** medium → one `reviewer` pass after all slices, listing all changed files; large/risky → `reviewer` per slice.
- **Fixes go back to the same `coder` session** (continue it as [HARNESSES.md](HARNESSES.md) describes) with the reviewer's findings pasted — cheaper than a cold start. Max **2** coder rounds.
- **Fixer input:** slice spec, reviewer findings from *both* rounds, current diff, failing output. Not the coder's explanations. The fixer's result is reviewed by a **new** reviewer session.
- **Re-plan:** if the fixer's result still fails review, the main agent looks for what is wrong with the slice (spec, size, missing context), rewrites it, and restarts the loop **once** with a fresh `coder`. If that fails too, stop and take it to the user with the findings. Tool or endpoint outages, missing context, contradictory requirements and permissions are `BLOCKED`, not a reason to re-plan.
- **Main agent reads the full diff** for any slice the fixer touched and for all large/risky work (reviewer and fixer share a model, so blind spots can be shared).
- Test files in a diff are inspected explicitly by the reviewer for weakened/skipped/deleted assertions.

## Handling reports

- **DONE** → goes to review; never accepted on the report alone.
- **DONE_WITH_CONCERNS** → read concerns first; correctness/scope concerns resolved before review.
- **NEEDS_CONTEXT** → supply it and re-dispatch the same session; never let the agent guess.
- **BLOCKED** → change something: context, task size, or the plan. Never re-dispatch an unchanged brief. If the plan is wrong, escalate to the user.
- If the configured `coder` model stops working mid-task, report `BLOCKED` and ask the user which model to use. The main agent does not implement the slice itself.

## Integration (after agents return)

1. Read every report; know what each changed.
2. Inspect the actual diff/VCS state — a report is a claim.
3. Check for conflicts: overlapping edits, duplicated helpers, divergent naming. Send anything that needs changing to a `coder`.
4. Have a `reviewer` run the full suite/build/lint **once** on the combined result; read its output and compare with the BASELINE. Individual green ≠ combined green.
5. Spot-check for systematic errors across agents; have a `coder` reconcile style.

## Orchestrator discipline

- Keep a live task ledger (todo list), one entry per slice, marked only when *verified*.
- Don't pause for permission between slices of an approved plan; stop for `BLOCKED`, genuine ambiguity, or completion.
- Dispatch independent slices in the same message so Opus waits once.
- Don't duplicate a running agent's work, and never predict its result.
- Track spend where the harness reports it. If Haiku routinely hits its step limit, make the slices smaller.
