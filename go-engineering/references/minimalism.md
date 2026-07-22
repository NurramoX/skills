# Minimalism & Scope Discipline

Distilled from runc's `PRINCIPLES.md`. These projects are deliberately small and slow to grow. The default answer to "should we add this?" is **no**.

## The principles

- **Fewer components are better.** "Do you really need to add one more class/struct/package?" Usually not.
- **Readable beats clever.** 50 lines of straightforward, readable code is better than 10 lines of magic that nobody can understand.
- **Don't do later what you can do now.** `// TODO: refactor` is **not acceptable in new code**. If it needs refactoring, refactor it before merging.
- **Prefer reversible decisions.** When hesitating between two options, choose the one that is easier to undo.
- **"No" is temporary; "Yes" is forever.** If you're unsure about a new feature/flag/API, leave it out. You can always add it later; you can rarely remove it.
- **Be an ingredient, not a replacement.** Don't try to absorb every adjacent tool's job. Provide a clean primitive others build on.
- **Don't merge it unless you document it. Don't document it unless you can keep it up to date.**
- **Don't merge it unless you test it.**

## How to apply when writing code

- **Don't add abstraction for hypothetical futures.** No interface with a single implementation "in case we need to swap it." Introduce the interface when the second implementation actually arrives.
- **Don't add config/flags speculatively.** Each option is a permanent compatibility commitment and a combinatorial test burden.
- **Inline over indirection.** A small helper used once is usually clearer inlined. Extract only when there are real call sites or the name genuinely aids reading.
- **Three similar lines beat a premature generic.** Duplication is cheaper to delete than the wrong abstraction is to unwind.
- **Finish what you start.** No half-implemented features, no dead branches, no commented-out "future" code.
- **Question every new dependency.** A dependency is code you don't control but are still responsible for. containerd uses `depguard` to *forbid* specific imports (e.g. it refuses to depend on runc/libcontainer). Prefer the standard library; prefer a few lines of your own over a transitive dependency tree.

## How to apply when reviewing

Ask, in order:

1. **Can this change be smaller?** Can any of it be deleted?
2. **Does this new abstraction/component earn its keep right now**, or is it speculative?
3. **Is this decision reversible?** If not, is the irreversibility justified and documented?
4. **Is it tested and documented in the same change?** A feature without tests/docs is incomplete.
5. **Does it widen the public API?** Every exported symbol is a forever-promise — push back on unnecessary exports.

## Duplication vs. coupling — the real cost isn't line count

The tempting (and wrong) way to read every minimalism principle is "fewer lines of code." It's a slogan that *sounds* right and produces bad code in practice — it pushes people toward premature DRY, parameter-soup helpers, and abstractions that exist only to dedupe surface text. With agentic tooling, generating and later refactoring 200 lines of similar-but-not-identical code across files is nearly free. **What hasn't gotten cheaper is the wrong abstraction.** Tight coupling between unrelated call sites is as expensive to unwind as it ever was.

So when these principles say "smaller" or "fewer," read it as fewer abstractions, fewer components, and fewer hidden dependencies between call sites — not fewer source lines. The things that actually matter:

- **Fewer hidden couplings.** A shared helper used in two unrelated call sites makes those sites move together forever — every change has to re-validate both.
- **Fewer reversibility traps.** A premature extraction is far harder to unwind than the duplication was to delete (this is the "reversible decisions" principle applied to code structure).
- **Fewer concepts a reader must hold in their head.** Two straightforward implementations are often easier to understand than one clever generalization that handles both.

A lot of software gets complicated *because* we tried to avoid repeating ourselves — the shared abstraction grew arms and legs accommodating every caller's edge cases until it was harder to understand than the duplication would have been.

### Practical guidance

- **Default to duplicating, not extracting.** If two pieces of code look similar, leave them. Extract only when they're proven to evolve in lockstep — and even then, not every co-occurrence wants to be merged.
- **Be much more interface-focused than implementation-focused.** When you *do* share, share through a small interface defined *at the consumer*, with concrete implementations that can diverge freely (see `style-naming.md`). Callers depend on a contract, not on a chunk of code that happens to also be used elsewhere.
- **Prefer copy-and-adapt over parameterizing.** A second copy customized for its caller is usually clearer than a single function with a flag-bag of options covering both cases. If it later diverges further, it's already in the right place.
- **DRY is about knowledge, not lines.** Knowledge that *must* stay consistent — a business rule, a wire-format constant, a security check — belongs in one place. Two functions that happen to *look* alike but encode different concepts should stay separate even if the source rhymes.

### What this doesn't relax

- Still no half-finished features, no `// TODO: refactor`, no speculative APIs.
- Still ruthless about dependencies: 40 duplicated lines under your control beat a new transitive dependency tree almost every time.
- Still "No is temporary, Yes is forever" for *public surface* — duplicated internals are cheap to change later; an exported function is not.

The short version: **prefer duplication over tight coupling; prefer small interfaces over shared concrete code; let "less code" mean less *load-bearing* code, not literally fewer lines.**

## Why this matters

containerd and runc sit at the base of nearly all container infrastructure. A needless abstraction or speculative feature there propagates risk to everything above. The same discipline keeps *any* codebase cheap to change: the code you don't write is the code you never have to debug, secure, or migrate — and the code you don't *couple* is the code you can change without re-validating half the system.
