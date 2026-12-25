# implementation-skill

An agent skill (`implementation-discipline`) for AI coding agents: plan first, write minimal code, verify with tests, and delegate cheaply. Written for Claude Code, OpenCode, OpenClaw and Antigravity, based on their docs.

## Who does what

| Agent | Default model | Does |
|---|---|---|
| Main agent | Opus 5.6 | Plans, delegates, orchestrates and does the final check. Never codes, reviews slices, fixes or runs tests. |
| `coder` | Haiku 5.5 | Implements one slice, test-first |
| `reviewer` | Haiku 5.5 | Reviews against the spec; runs the baseline and the full test suite |
| `fixer` | Haiku 5.5 | Takes over after two failed review rounds |
| `explore` | Haiku 5.5 | Searches the codebase |

If the fixer's work still fails review, the main agent rewrites the slice and tries once more, then asks you. These are instructions to the agent, not enforced limits; to enforce them, restrict the main agent's edit permissions in your harness.

## How it works

1. **Orient and baseline:** read the relevant code and record which tests already fail.
2. **Find skills:** for medium and large work, check installed skills, then search online. Nothing is installed without your approval.
3. **Plan and slice:** settle open questions with you, then split the work into testable slices.
4. **Implement, verify, review:** Haiku subagents code, test and review each slice, with the process scaled to the size of the task.
5. **Final check and report:** the main agent reads the test output and the diff, then reports failures and skipped steps first.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Entry point: operating loop and hard rules |
| `CHECKLIST.md` | Pre-flight and completion checklists |
| `FANOUT.md` | Model routing and the coder, reviewer, fixer loop |
| `HARNESSES.md` | Tools, models and paths for Claude Code, OpenCode, OpenClaw and Antigravity |
| `MINIMALISM.md` | Minimal-code and modularity guidance |
| `SKILLS.md` | Which companion skills (find-skills, Superpowers, Matt Pocock, Ponytail) to load, when, and by which agent |
| `VERIFICATION.md` | Evidence-based verification gates |

## Install

Copy this folder, named `implementation-discipline`, into a skills directory your harness reads:

| Harness | All projects | One project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenCode | `~/.config/opencode/skills/`, `~/.claude/skills/` or `~/.agents/skills/` | `.opencode/skills/`, `.claude/skills/` or `.agents/skills/` |
| OpenClaw | `~/.agents/skills/` or `~/.openclaw/skills/` | `<workspace>/skills/` or `<workspace>/.agents/skills/` |
| Antigravity | `~/.gemini/config/skills/` or `~/.agents/skills/` | `.agents/skills/` |

To cover all four, install to `~/.claude/skills/` and `~/.agents/skills/`. OpenCode reads both, so keep the copies identical.

## Set up

- **Models:** the main agent runs on whatever model your session uses, so select Opus 5.6 yourself. Subagents need access to Haiku 5.5; if it isn't available, the agent asks which model to use. Antigravity's agent settings don't offer Haiku, so there it asks you to approve `flash`.
- **Agents (optional):** you can define `coder`, `reviewer` and `fixer` in your harness. Without them, the skill uses general-purpose subagents. See [HARNESSES.md](HARNESSES.md).
- **Companion skills (optional):** find-skills, Superpowers, Matt Pocock's skills and Ponytail. [SKILLS.md](SKILLS.md) has the install commands and when each one loads.

## Use

Ask your agent to implement a feature, bugfix or plan, and the skill should load by itself. To load it explicitly, name it: "Use implementation-discipline to add password reset."

The agent keeps a decision log in `decisions.md`, which it adds to `.gitignore`.

## License

See [LICENSE](LICENSE).
