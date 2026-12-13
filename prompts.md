# Prompts

## Data-oriented design

> Audit this codebase's performance through the lens of data-oriented design. Find the hot paths and the data they touch, then redesign them around how that data is laid out and accessed: contiguous memory, fewer pointers and allocations, data grouped by how it is used together rather than by which object owns it. Measure before and after each change, and keep only what is faster.

Adapted from [Jarred Sumner on X](https://x.com/jarredsumner/status/2117037940031496252)

## Structure of arrays

> Find the places in this codebase where hot loops walk a collection of structs or objects but only touch a few of their fields. For each one, decide whether a structure of arrays would beat the current array of structures, convert the ones where it would, and benchmark each conversion. Keep only what is faster.

Adapted from [Jarred Sumner on X](https://x.com/jarredsumner/status/2117037940031496252)

## 100x faster

> Make this codebase 100x faster.

Source: [lauren (@poteto) on X](https://x.com/poteto/status/2126754224843473374)

## Delete half the code

> Delete half of this codebase without breaking anything.

Source: [lauren (@poteto) on X](https://x.com/poteto/status/2126754224843473374)

## Every fixed bug as a property test

> Turn every bug this repo has ever fixed into a property test.

Source: [lauren (@poteto) on X](https://x.com/poteto/status/2126754224843473374)

## Prove the implicit invariants

> Find all implicit invariants in this codebase. Formally prove them or find counterexamples.

Source: [lauren (@poteto) on X](https://x.com/poteto/status/2126754224843473374)

## Replace comments with code

> Audit every code comment in this repo. Delete the ones that restate the code. For each comment that explains a workaround, hack or rule, find a way to make it unnecessary through stronger types, better API design, a lint rule or a test, then delete it. Keep only comments that explain something the code cannot, such as an outside quirk. Come back first with a plan that says which comments are best solved by refactoring and which can simply be deleted.

Adapted from [lauren (@poteto) on X](https://x.com/poteto/status/2110758788525621282)

## Replace agent docs with enforcement

> Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.
>
> 1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
>    - Restates code or types (delete)
>    - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
>    - Irreducible judgment call (candidate to keep, only if concise)
>
> 2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.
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
> 4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.

Source: [lauren (@poteto) on X](https://x.com/poteto/status/2128595523787431957)

## Implicit state machines

> Find all of the implicit state machines in this codebase: state spread across booleans, flag combinations, nullable fields and ad hoc mode tracking. For each one, map its states and transitions, then check it mechanically to find impossible or unhandled states, and report the bugs you find. In Rust, model it with `stateright` (exhaustive model checking, like TLA+) or test it against a reference model with `proptest-state-machine`; elsewhere, use TLA+ or that language's equivalent. Then make each machine explicit, as an enum with defined transitions (or typestates in Rust), so the invalid states can't be represented.

Adapted from [Steve Ruiz (@steveruizok) on X](https://x.com/steveruizok/status/2116552016218710389), with the TLA+ step from [Tobi Lütke via Anton Zolotov](https://x.com/azolotov/status/2125273542568853615)

## Types over tests

> Go through every test in this codebase and ask what property it checks. Wherever that property could be guaranteed by how the code is structured instead (types, newtypes, enums, typestates, private constructors that validate, APIs that can't be called in the wrong order, const asserts), restructure the code so the bad case cannot compile or cannot be constructed, then delete the test, since the property can no longer fail. Keep only tests for behavior the type system cannot express. Report each test you removed and the change that made it unnecessary, and each test you kept and why it can't be a type.

Source: Joseph
