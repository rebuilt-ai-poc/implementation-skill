# Verification & Debugging

**Iron law: no completion claims without fresh verification evidence.** Claiming work is done without verifying is dishonesty, not efficiency. Confidence is not evidence.

## The gate (run before ANY success statement)

Subagents run the commands. The main agent does IDENTIFY, READ and COMPARE on the output they return, and sends the command back to a subagent if that output is missing or stale.

```
1. IDENTIFY  what command proves this claim?
2. RUN       the full command, fresh, in this session
3. READ      the complete output — exit code, failure count, warnings
4. COMPARE   does the output actually confirm the claim?
     no  → report the real status, with the output
     yes → make the claim WITH the evidence
```

Applies to every phrasing that implies success — "done", "fixed", "should be good now", "✅", expressions of satisfaction — before commits, PRs, task completion, and moving to the next task.

## Baseline first, full suite last

- **Before any change:** a `reviewer` runs the repo's test/build/lint commands once and reports what already fails. "New failure" is only meaningful against this baseline.
- **Per slice / per change:** run the targeted tests for that slice (red, then green).
- **Once at the end:** a `reviewer` runs the full suite, build and lint a single time; the main agent compares the output with the baseline. Don't run the full suite after every slice; do re-run it after integrating parallel slices.

## What each claim requires

| Claim | Requires | NOT sufficient |
|---|---|---|
| Tests pass | test run in this session: 0 failures | an earlier run; "should pass" |
| Build succeeds | build command: exit 0 | linter passing; logs "look fine" |
| Bug fixed | original symptom re-tested: gone | code changed, fix assumed |
| Regression test works | red–green proven: fails without fix, passes with | test passing once |
| Lint/typecheck clean | full run: 0 errors | checking only edited files |
| Subagent finished | reviewer APPROVE from its own test run + you read the final suite's output (and the diff for large/risky or fixer-touched slices) | the agent's "success" report |
| No regression | full suite compared with the recorded baseline | "tests pass" with no baseline |
| Requirements met | line-by-line checklist vs the spec | "tests pass, so done" |
| Perf improved | before/after measurement | reasoning about big-O |

## Test-first (the default implementation cycle)

Where a test harness exists, production code is written to satisfy a test you have already watched fail:

1. **RED** — write one minimal test for one behavior. Run it. Confirm it fails *for the right reason* (feature missing — not a typo or import error). A test that passes immediately proves nothing: fix the test.
2. **GREEN** — write the *minimum* code to pass. No extra options, no adjacent refactors, no "improvements" beyond the test.
3. **Verify green** — run it, plus the surrounding suite. Other tests broke? Fix now, not later.
4. **REFACTOR** — only while green: remove duplication, improve names, extract helpers. No new behavior.
5. Repeat with the next behavior.

Guidance:
- Test real behavior, not mocks. If everything needs mocking, the design is too coupled — inject dependencies instead.
- One behavior per test; a name containing "and" means split it.
- Hard to write the test? The interface is unclear. Simplify the design before forcing the test.
- Every bugfix starts with a failing test that reproduces the bug — that test is the proof of fix and the permanent regression guard.
- Output must end pristine: no stray warnings or errors left in the run.

## Debugging: root cause before fixes

**Iron law: no fixes without root-cause investigation.** Guess-and-patch is slower than being systematic, and it plants new bugs.

**Phase 1 — Investigate.** Read the full error and stack trace (it often contains the answer). Reproduce reliably. Check what changed recently (diff, deps, config, environment). In multi-component paths, instrument each boundary (log what enters/exits each layer) and run once to see *where* it breaks. Trace bad values backward to their origin — fix the source, not the point of the crash.

**Phase 2 — Compare.** Find working examples of the same pattern in the codebase or reference docs; read them completely, not skimmed. List every difference between working and broken — don't assume "that can't matter".

**Phase 3 — Hypothesize.** One specific hypothesis ("X is the cause because Y"), tested with the smallest possible change, one variable at a time. Wrong? Form a new hypothesis — do not stack a second fix on the first.

**Phase 4 — Fix.** Failing test reproducing the bug → single fix at the root cause → re-run → confirm the symptom is gone and nothing else broke. No bundled refactoring.

**Escalation rule:** after **3 failed fix attempts**, stop. The pattern — each fix reveals a new problem elsewhere — signals a wrong design, not a missing fourth patch. Question the architecture with the user before continuing: present the design branches you see, each with your recommended option — don't dump an undifferentiated list.

For delegated slices the ladder is: coder → reviewer (2 rounds) → `fixer` → fresh reviewer → main agent re-plans the slice, once → user. See [FANOUT.md](FANOUT.md). Subagents never ask the user; they return `BLOCKED` / `NEEDS_CONTEXT`.

If investigation truly ends at "environmental/external": document what you ruled out, add handling (retry, timeout, clear error) and logging — but know that most "no root cause" verdicts are incomplete investigation.

## Rationalizations (all invalid)

| Excuse | Reality |
|---|---|
| "Too simple to test" | Simple code breaks; the test costs 30 seconds |
| "I'll add tests after" | Tests written after pass immediately and prove nothing |
| "I manually tested it" | Ad-hoc, unrepeatable, no record — not verification |
| "Linter passed" | Linter ≠ compiler ≠ tests |
| "The agent said success" | Reports are claims; diffs and test runs are evidence |
| "Just this once / I'm in a hurry" | Systematic is faster than thrashing; no exceptions |
| "It's probably X, let me change it" | Seeing a symptom ≠ knowing the cause |
| "One more fix attempt" (after 2+) | That's an architecture problem talking |

## Honest reporting format

End every task report with, in this order:
1. **What failed or was skipped** (with output) — first, never buried
2. **What was verified** — the commands run and their observed results
3. **What changed** — files, behavior, anything the user should re-review
4. **What remains / known risks** — open TODOs stated as open, not implied done

If everything genuinely passed: state it plainly, with the evidence, without hedging. Don't paste the whole checklist; list only unchecked or failed items.
