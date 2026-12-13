# Prompts

## Less code

> Make this codebase as small as it can be without losing behavior.
>
> - Delete dead code.
> - Merge near-duplicate functions into one, including ones told apart only by a comment or a name suffix.
> - Merge types that can be unified.
> - Find facts that live in more than one place: constants, config, schemas, enum variants, lists of names, validation rules, derived state stored next to what it's derived from, and data duplicated between client and server or code and docs. Give each one a single owner and make every other place derive from it (shared types, generated code, a build step, or computing it on demand), so the copies can't drift.
>
> Report what you removed, merged or gave an owner, and why each change was safe.

## Make bad states impossible

> Restructure this codebase so that bad states can't be represented: a type, enum, newtype, typestate, validating constructor or API shape that makes the bad case fail to compile or impossible to build.
>
> 1. Past bugs: go through every bug this repo has ever fixed and make each one impossible by construction.
> 2. Implicit invariants: find every invariant the code relies on but doesn't enforce. Make each hold by construction with a type. Formally prove the ones a type can't express (in Rust, with Kani) or find counterexamples, and fix those.
> 3. Implicit state machines: find state spread across booleans, flag combinations, nullable fields and ad hoc mode tracking. Map each machine's states and transitions and check it mechanically for impossible or unhandled states: in Rust with `stateright` (exhaustive model checking, like TLA+) or `proptest-state-machine` against a reference model, elsewhere with TLA+ or that language's equivalent. Report the bugs, then make each machine explicit as an enum with defined transitions (or typestates in Rust). A large explicit state machine is fine; an implicit one of any size is not. Keep a model or property test afterwards only if it checks something the types can't.
>
> 4. Boundaries: parse, don't validate. At every place outside data enters (CLI args, HTTP, files, env, database rows), parse it once into types that can only hold valid values, so the code inside never re-checks it.
>
> Where the type system truly can't express something, cover it with an end-to-end test instead.

## Prose into code

> This codebase should have zero comments, zero docstrings and no READMEs or other prose about the code. Only agents read it, and they don't need the handholding: names and types carry the what, and prose goes stale, gets ignored, and teaches the next agent to leave a workaround instead of fixing the design. Move everything prose says into code, in this order of preference: types, then names, then lints, then tests.
>
> - A tuple whose fields are explained by a comment becomes a struct with named fields.
> - Return values and parameters explained by comments become enums or structs.
> - A comment that enforces a rule ("always call X before Y", "never pass a negative", "do it this way because...") becomes a type invariant: a newtype, a typestate, a private constructor that validates, or an API that can't be misused. If no type can hold it, a lint.
> - A comment or docstring that says what a variable, block or function does becomes its name. Long, very specific names are fine.
> - Behavior, an odd invariant or a hardware or outside-service quirk that can't be a type, name or lint becomes a test whose name states it.
> - Where data came from and its licence become a structured manifest next to the data that the build reads.
> - Agent-facing text (AGENTS.md, CLAUDE.md, skills, cursor rules, architecture and spec docs): list every file and its size, and sort each claim into restates the code (delete), mechanically enforceable (move into a type, lint or test, then delete) or irreducible judgment call (keep only if concise). Before keeping any of the remaining text, prove it earns its context: pick one or two real tasks from this repo with an objective rubric, pre-register a prune rule, and run three fresh replicates each with the full text, with domain-only text, and with minimal root instructions only, on commits that differ only in that text. Check transcripts for which files were actually opened, grade the blinded diffs with a separate judge, and delete whatever fails the rule.
>
> Then add a check to CI that fails on any comment, docstring or README, so none come back. Report what each piece of prose turned into, and the eval scorecard.

## Tests

> Go through every test in this codebase and ask what property it checks. Wherever that property could be guaranteed by how the code is structured instead (types, newtypes, enums, typestates, private constructors that validate, APIs that can't be called in the wrong order, const asserts), restructure the code so the bad case cannot compile or cannot be constructed, then delete the test, since the property can no longer fail. Keep only tests for behavior the type system cannot express, each named for what it checks:
>
> - Features get end-to-end tests that give irrefutable proof they work: run the real program the way a user would and show the evidence.
> - An odd invariant gets a unit test or const assert.
> - A quirk of hardware or an outside service gets a fake of that device or service that enforces the quirk (a mock camera that fails if it's sent a command too soon after waking, a fake API that rate-limits), and a test that runs the real code against it.
>
> Report each test you removed and the change that made it unnecessary, and each test you kept and why it can't be a type.

## Refresh

> Refresh this codebase by running these passes in order, committing after each one: Less code, Prose into code, Make bad states impossible, Tests, then Upgrade below. Deleting first shrinks the work for every later pass, turning prose into code exposes the rules the types pass then enforces, and tests go last because by then the types have made many of them redundant. Finish with one report of what each pass changed.
>
> Upgrade: every rule in the codebase sits on a rung of this ladder, from weakest to strongest: prose < test < lint < runtime check < type. For each rule, try to move it up a rung or more:
>
> - A lint like "never call X before Y" becomes a typestate.
> - A runtime assert or validation check becomes a validating constructor, so bad values never exist.
> - A test of a property becomes a type or a const assert.
> - A string or integer that carries a meaning becomes a newtype or an enum.
>
> Report each rule you moved and where it landed, and each one you couldn't move and why.
