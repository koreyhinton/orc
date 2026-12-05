---
name: orc-review
description: Review an app assembled with orc (bash scripts that print its code) for orc's architecture - main.sh as the one pipeline, snippets as straight-line leaves, model files that print only types and constants (no functions, methods or constructors), and namespaced names - starting from orc check. Use when asked to review an orc project, its snippets or models, or a branch or PR in one.
---

# orc review

Review an orc app's bash for orc's architecture: each `main.sh` is the program and the one
place its flow reads top to bottom, snippets are straight-line leaves inlined where `main.sh`
puts them, and the app's types come from model files that hold no behavior. Report findings;
don't fix them unless asked.

## What to read

- `ORC.md` (the app's copy of orc's rules) and `CLAUDE.md`, for the app's own notes.
- Every `main.sh`, and every script it calls: its snippets, model files and test scripts.
  Review the `.sh` files, never the generated outputs (`build.sh` lists each pipeline as
  `"<main.sh>|<output>|<formatter>"`), and cite `.sh` lines.
- For a branch or PR, review the changed scripts first, but run the whole check: a new call
  can break the one-level rule from a file that didn't change.

## 1. orc check

Run `orc check` from the app's root (or `./build.sh`, which runs it first). It greps the
bash for two rules and fails on either:
- **Snippets are leaves:** a script a `main.sh` calls runs no other `.sh` (backtick calls,
  `$(...)`, `./x.sh`, `.`, `source`, `bash`, `sh`, `exec`).
- **Models are types:** a model file (`models.sh` or `model.sh`, or any `.sh` in a `models/`
  or `model/` folder) defines no function: no `fn` or `function` and a name.

Report every violation it prints, as it prints them (`file:line`). If `orc` isn't on `PATH`,
say so and check both rules by hand with the greps below, rather than reporting the check as
passed.

## 2. Model files: types and constants only (the main finding)

orc apps are imperative: code that does something is a snippet, inlined where `main.sh` runs
it, so the generated program reads top to bottom with no jumps. A model file prints the
app's types (structs, enums, classes) and constants, and nothing that runs:
- functions and methods, in any form: `fn`, `function`, a Rust `impl` block with methods, a
  class method, an extension function;
- constructors and factories (`Unit::new`, a constructor body, a builder), including ones
  that only fill in defaults;
- helpers that compute or decide something (`can_place`, `next_random`, a lookup table
  wrapped in a function).

`orc check` catches `fn` and `function`. Also read each model file for what it can't: a
language's constructor syntax (Java, Kotlin, C# constructors), methods without those
keywords, and derives or trait impls that hide logic. A plain `#[derive(...)]`,
`enum`/`struct` declarations, `const` values and comments are fine.

For each finding, say where its code belongs instead: a snippet that does that one job, called
from `main.sh` where the value is needed (a constructor becomes the snippet that builds the
value; a decision becomes a snippet that sets a bool the caller tests). Name the snippets that
call it now, since each of those calls becomes a call from `main.sh`.

## 3. One pipeline, one level deep

- Each `main.sh` prints the program and inlines snippets with backtick calls
  (`` ` ./my-snippet.sh ${v}my_ ` ``). Nesting happens only there.
- A snippet does its one job; `main.sh` decides whether it runs by wrapping the call in an
  `if`. Report a snippet that takes a "when" bool to switch itself off, or that decides
  something the app should (a library snippet writing the app's error reply).
- Data passes between snippets only through `main.sh`'s maps (`export ${v}my_Input=input`),
  not through files or environment variables a snippet sets for another.

## 4. Snippets are straight-line code

A snippet is inlined wherever the caller puts it (inside a loop, an `if`, a function's top),
so it must work anywhere. Report, with `file:line`:
- a function, method or callback defined in the printed code, or work that runs later
  (`defer`, threads, async). A short closure passed straight to a standard iterator method
  (`filter`, `any`, `map`) runs in place and reads as straight-line code; report it only if
  it hides real logic;
- early exits used for control flow: `return`, `break`, `continue`, `goto`, `throw` (drive
  loops with a flag the body sets);
- an `if` whose whole body is another `if` (write `if a && b`).

## 5. Names

- Each snippet sets `v` to its first argument (the namespace it's called with) and prefixes its own variables `${v}`, so two
  snippets inlined in one scope never clash. Report an unprefixed variable in printed code.
- Inputs and outputs are bound with `. ${NSMAP}/bind ${v} Name ...` and used as `${!name}`.
  `bind` lowercases each name into a shell variable: report a bind name that lowercases to
  `v` (it overwrites the namespace) or to anything else the snippet uses in bash (`priv`,
  `bind_*`), and a generated variable named `v`.
- Outputs left unmapped get the namespaced name (`mn_my_Output`); report one `main.sh` reads
  under a different name.
- Report exports a `main.sh` doesn't need (check each `main.sh` only, not test scripts): a snippet whose bound names all map to plain
  variables made only for that call and read nowhere else (`export ${v}err_Title=name`,
  `export ${v}err_Error=error`, with `name` and `error` used only by `page-error.sh`). Those
  variables should take the namespaced names (`${v}err_Title`, `${v}err_Error`) and the exports
  go, so the call site shows which snippet they feed. Leave the exports when any bound name
  maps to something else the program uses.

## 6. Generated files

Outputs are generated and gitignored. Report any output that's committed, or edited by hand
(compare it with a fresh `./build.sh`), and any test that builds against a stale copy instead
of generating its own.

## Reporting

Group the findings by check. For each: `file:line`, what is wrong, why it matters (what
breaks or gets harder: a jump the reader must follow, logic tests can't reach without the
whole app, two snippets clashing on a name), and where it belongs instead. Put model-file
behavior and `orc check` failures first, since the build fails on them. If a check finds
nothing, say it was checked and passed.
