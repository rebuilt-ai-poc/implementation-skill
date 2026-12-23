# Minimal Code with Real Modularity

The goal is not "few lines" or "few files" — it is **no speculative structure**. Every unit of structure (file, class, abstraction, option, dependency) must be paid for by a requirement that exists today.

## The two failure modes

**Over-engineering** — building for imagined futures:
- Options, flags, and generics with a single caller
- Interfaces/base classes with one implementation
- "Manager", "Factory", "Service" layers wrapping a single function call
- Premature performance work with no measurement
- Handling error cases that cannot occur at this call site

**Fragmentation** — modularity theater:
- Ten 20-line files where two cohesive files would do
- A "utils" file per function
- Layers that only forward calls to the next layer
- Splitting by technical kind (all interfaces here, all impls there) instead of by responsibility, so every change touches five files

Both are the same mistake: structure that isn't earned by a current requirement. When you feel the pull to build for a "likely" future, that is a **question for the user, not a design decision for you**: ask it — one question, with your recommended answer attached — and build only what the answer earns.

## KISS / DRY / YAGNI — with the sharp edges

- **KISS:** the simplest design that meets the *stated* requirement wins. Clever code is a maintenance debt. If you need a comment to explain the trick, first try removing the trick.
- **YAGNI:** don't build capability before a caller exists. Deleting is harder than adding — unused capability rots and misleads readers about what the system does.
- **DRY — carefully:** duplication of *knowledge* (a business rule, a constant, a schema) must be eliminated immediately. Duplication of *incidental code shape* should survive until the **rule of three**: extract on the third occurrence, when the true shape of the abstraction is visible. A wrong abstraction is far more expensive than duplicated lines, because every future divergence gets forced through it.

## File and structure budget

Before creating a file, pass this gate:

1. Does an existing file already own this responsibility? → extend it.
2. Is this a genuinely new responsibility (would need its own one-line description that no current file matches)? → new file is justified.
3. Am I creating it because the current file "feels long"? → length alone is not a reason. Two reasons to change is.

Placement rules:
- **Files that change together live together.** Split by feature/responsibility, not by layer.
- **Follow the host codebase.** If it uses large files, don't unilaterally restructure. If a file you're *already modifying* has grown unwieldy, propose the split as its own task — don't smuggle it into a feature diff.
- **Prefer functions over classes, classes over frameworks, config over code generation** — move up that ladder only when the simpler tier demonstrably fails.

## The modularity you must keep

Minimal is not monolithic. Even in the smallest solution, preserve:

- **One responsibility per unit** — each file/function should be describable in one sentence without "and".
- **Explicit interfaces** — modules interact through typed signatures / documented contracts, not shared mutable state or reach-ins.
- **One-directional dependencies** — core logic never imports from the edges (UI, transport, storage). Swappable parts (a model, a provider, a transport) sit behind a single seam.
- **Pure center, effectful edges** — computation as pure functions; I/O, globals, and clocks pushed to the boundary. This is also what makes code testable without heavy mocking.
- **Stable contracts over shared internals** — reuse via a small public surface, not by exporting everything.

Agent-friendly architecture (you will likely be edited by agents later): explicit boundaries, typed interfaces, deterministic tests, no implicit behavior spread across hidden conventions.

## Everyday code quality (the floor)

- **Naming:** descriptive, verb–noun for functions (`fetchMarketData`, `isValidEmail`); no single-letter or `flag`/`data2` names; booleans read as predicates.
- **Early returns over deep nesting;** aim for ≤3 nesting levels.
- **Named constants over magic numbers** (`MAX_RETRIES = 3`, not `> 3`).
- **Immutability by default;** mutate only for a measured reason, and comment why.
- **Error handling at the right level:** catch where you can act (retry, translate, report); never swallow silently; error messages carry the failing value/context.
- **Comments explain *why*, not *what*.** Self-documenting code first; a comment on every surprising decision.
- **Functions do one thing;** if the name needs "and", split it — into functions, not necessarily files.
- **Parallelize independent async work** (`Promise.all` / task groups) instead of accidental sequential awaits.

## Anti-patterns to strip in self-review

Before delivering, remove:
- Dead code, commented-out blocks, unused imports/params
- Debug prints and temporary logging
- `any`/untyped escapes where the codebase is typed
- Wrapper functions that add no behavior
- Defensive checks for states the type system or caller already excludes
- Copies of existing utilities you failed to find (search first: the codebase probably has a `formatDate` already)

## The tie-breaker

When two designs both work, choose the one that is **easier to delete**. Code that is easy to delete is loosely coupled, well-bounded, and honestly scoped — which is the whole goal.
