# Companion Skills

Other skills that do one phase of this loop well. They are optional: if one isn't installed, this skill's own files cover the phase.

## Which skill, when, loaded by whom

Load a skill only when its phase starts, and only in the agent that does that work. Where two are listed, use the first one installed, never both.

| Phase | Agent | Skill | Load when |
|---|---|---|---|
| SKILLS | main | `find-skills` | installed skills leave a gap (medium/large) |
| PLAN | main | `grilling` (Matt Pocock), else `brainstorming` (Superpowers) | requirements or design are still open |
| PLAN | main | `codebase-design` (Matt Pocock) | the work adds or reshapes a module interface |
| SLICE | main | `writing-plans` (Superpowers) | medium/large |
| IMPLEMENT | `coder` | `ponytail` | every slice |
| IMPLEMENT | `coder` | `test-driven-development` (Superpowers), else `tdd` (Matt Pocock) | a test harness exists |
| Bugs | `coder`, `fixer` | `systematic-debugging` (Superpowers), else `diagnosing-bugs` (Matt Pocock) | the cause isn't known yet |
| REVIEW | `reviewer` | `ponytail-review` | every review |

- **Limit:** two companion skills per subagent. For a bug, that is debugging plus test-first.
- **Names:** plugin installs add a prefix, such as `superpowers:writing-plans` or `ponytail:ponytail`. Use the name your available-skills list shows.
- **Subagents:** name the skills to load in the brief. If a subagent has no skill tool, give it the path to the `SKILL.md`. Don't paste the contents.

## Where they conflict, this skill wins

User and project instructions still come first. After those, this skill's roles, models, loop and paths override a companion skill, including any rule that says to load a skill whenever it might apply.

- **Don't load these during this loop.** They run their own dispatch loop or have the main agent do the work: `subagent-driven-development`, `executing-plans`, `dispatching-parallel-agents`, `requesting-code-review` (Superpowers); `implement`, `implement-spec`, `code-review` (Matt Pocock).
- **`writing-plans`:** save to the plan file path in [HARNESSES.md](HARNESSES.md), and leave out its header line that requires a Superpowers execution skill.
- **`tdd`:** it confirms with the user where tests go. Settle that in the plan and write it in the slice, because a `coder` can't ask.
- **Any skill that tells a subagent to ask the user:** return `NEEDS_CONTEXT` instead.
- **User-only skills:** agents can't start `grill-with-docs` or `to-tickets` (Matt Pocock). Suggest that the user types them if they would help.

## Sources

Install only after the user approves.

| Skills | Source | Install |
|---|---|---|
| `find-skills` | `vercel-labs/skills` | `npx skills add vercel-labs/skills@find-skills` |
| Superpowers | `obra/superpowers` | Claude Code: `/plugin install superpowers@claude-plugins-official`. Others: see its README. |
| Matt Pocock | `mattpocock/skills` | Claude Code: `claude plugin install mattpocock-skills@claude-plugins-official`. Others: `npx skills@latest add mattpocock/skills`. |
| Ponytail | `DietrichGebert/ponytail` | Claude Code: `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail`. Others: see its `INSTALL.md`. |
