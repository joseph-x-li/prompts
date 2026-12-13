# Prompts

## Delete and unify code

> Find three kinds of code in this codebase that don't need to exist: dead code, near-duplicate functions, and types that can be unified. Delete the dead code, and merge each group of near-duplicate functions or types into one. Cut as much as you can without losing behavior, and report what you removed or merged and why it was safe.

Adapted from [lauren (@poteto) on X](https://x.com/poteto/status/2126754224843473374)

## Make every fixed bug impossible

> Go through every bug this repo has ever fixed. For each one, restructure the code so that bug is impossible by construction: a type, enum, newtype or API shape that makes the bad case fail to compile or impossible to build. Where the type system truly cannot express it, cover it with an end-to-end test instead.

Adapted from [lauren (@poteto) on X](https://x.com/poteto/status/2126754224843473374)

## Prove the implicit invariants

> Find all implicit invariants in this codebase. For each one, first try to make it hold by construction with a type, so it can't be violated. For the rest, formally prove them (in Rust, with Kani) or find counterexamples, and fix the counterexamples.

Adapted from [lauren (@poteto) on X](https://x.com/poteto/status/2126754224843473374)

## Replace comments with code

> This codebase should have zero comments, zero docstrings and no READMEs or other prose docs about the code. Only agents read this code, and they don't need the handholding: names and types carry the what, and comments go stale, get ignored, and teach the next agent to leave a workaround instead of fixing the design. Remove every comment, docstring and README by moving what it says into the code:
>
> - A tuple whose fields are explained by a comment becomes a struct with named fields.
> - Return values and parameters explained by comments become enums or structs.
> - A comment that enforces a rule ("always call X before Y", "never pass a negative", "do it this way because...") becomes a type invariant: a newtype, a typestate, a private constructor that validates, or an API that can't be misused.
> - A comment or docstring that says what a variable, block or function does becomes its name. Long, very specific names are fine.
> - Near-duplicate functions that comments tell apart get unified into one.
> - Behavior or an odd invariant that isn't obvious from the code and can't be a type goes in a unit test, const assert or end-to-end test whose name states it.
> - A quirk of hardware or an outside service becomes a fake of that device or service that enforces the quirk (a mock camera that fails if it's sent a command too soon after waking, a fake API that rate-limits), plus a test named for the quirk that runs the real code against it.
> - Where data came from and its licence become a structured manifest next to the data that the build reads.
>
> Then add a check to CI that fails on any comment, docstring or README, so none come back. Report what each removed comment turned into.

Source: Joseph

## Replace agent docs with enforcement

> Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code: types first, then lints, then end-to-end tests. Then prove empirically what text actually earns its context window.
>
> 1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
>    - Restates code or types (delete)
>    - Mechanically enforceable (convert into a typed API or compiler check, else a lint, else an end-to-end test, then delete the prose)
>    - Irreducible judgment call (candidate to keep, only if concise)
>
> 2. Prune and enforce: move enforceable rules into types, lints and CI first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.
>
> 3. Run a blinded ablation eval before keeping any remaining instructions/skills:
>    - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
>    - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
>    - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
>      - A: full current instructions/skills
>      - B: domain-only instructions
>      - C: minimal root instructions only (0 skills/extra docs)
>    - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
>    - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.
>
> 4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into types, lints or end-to-end tests, not new prose.

Adapted from [lauren (@poteto) on X](https://x.com/poteto/status/2128595523787431957)

## Implicit state machines

> Find all of the implicit state machines in this codebase: state spread across booleans, flag combinations, nullable fields and ad hoc mode tracking. For each one, map its states and transitions, then check it mechanically to find impossible or unhandled states, and report the bugs you find. In Rust, model it with `stateright` (exhaustive model checking, like TLA+) or test it against a reference model with `proptest-state-machine`; elsewhere, use TLA+ or that language's equivalent. Then make each machine explicit, as an enum with defined transitions (or typestates in Rust), so the invalid states can't be represented. A large explicit state machine is fine; an implicit one of any size is not. The model check is for finding bugs: once a machine is explicit, keep its model or property test only if it checks something the types can't.

Adapted from [Steve Ruiz (@steveruizok) on X](https://x.com/steveruizok/status/2116552016218710389), with the TLA+ step from [Tobi Lütke via Anton Zolotov](https://x.com/azolotov/status/2125273542568853615)

## Types over tests

> Go through every test in this codebase and ask what property it checks. Wherever that property could be guaranteed by how the code is structured instead (types, newtypes, enums, typestates, private constructors that validate, APIs that can't be called in the wrong order, const asserts), restructure the code so the bad case cannot compile or cannot be constructed, then delete the test, since the property can no longer fail. Keep only tests for behavior the type system cannot express, and make those end-to-end tests that give irrefutable proof the feature works: run the real program the way a user would and show the evidence. Report each test you removed and the change that made it unnecessary, and each test you kept and why it can't be a type.

Source: Joseph, with the end-to-end proof from Thorsten Ball (@thorstenball) via [goodprompts.bot](https://www.goodprompts.bot/)

## Single source of truth

> Audit this codebase for facts that live in more than one place: constants, config, schemas, enum variants, lists of names, validation rules, derived state stored alongside what it's derived from, and data duplicated between client and server or code and docs. For each one, pick a single owner and make every other place derive from it (shared types, generated code, a build step, or computing it on demand), so the copies can't drift. Report each fact, where its copies were, and what now owns it.

Adapted from Kit Langton (@kitlangton) via [goodprompts.bot](https://www.goodprompts.bot/)
