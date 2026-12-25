# implementation-skill

An agent skill (`implementation-discipline`) for AI coding agents: plan first, write minimal code, verify with tests, and delegate cheaply (Opus plans, orchestrates and does the final check; Haiku codes, reviews, fixes and tests).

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
