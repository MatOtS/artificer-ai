---
description: ARTIFICER · Cycle steps 5-6. Builds per the Work mode (golem runs all slices, familiar and wand one slice), tests from the examples first, then the three-layer verification
argument-hint: '[work item] [slice, e.g. S2]'
model: sonnet
effort: medium
---
Use the artificer skill. Read the Work mode and Learning in `STATUS.md` (legacy `Learning: off | assist | core | full | on`: see `modes.md`) and follow `{{SKILLS_DIR}}/learn/modes.md` for them.

Work item: $1
Slice: $2 (if empty: `golem` runs every unchecked slice of `map.md` in order; `familiar` and `wand` the first unchecked one)

Legacy work item (a `specs/NNN/` folder the user chose to finish before converting): the task in `tasks.md` is the slice and its FRs are the scenarios; write `tasks.md` checkboxes instead of `map.md`.

1. Read the slice in `map.md`, its Decisions (the user's, binding), its scenarios in `spec.md`, `docs/principles.md` and the project `{{PROJECT_RULES}}` (including `## Verification tools`). With Learning on, a warm-up from the Review queue (max 1 item, anchored to a `file:line-range`). Map written before v0.3: confirm its one-way decisions with the user first (artificer skill).
2. Announce in 2 lines: the slice, its scenarios, the files.
3. **Tests first**: one test per scenario of the slice, named after it, in the project's test framework; run them through `test-runner`: they must fail. Who writes them: the AI in `golem` and `familiar`; in `wand` the AI writes the structure and the user the assertions.
4. **Code** until they pass, per mode:
   - `golem`: the AI writes it without stopping. It stops only for a missing one-way decision, a map that no longer fits, a red gate it cannot fix or a catastrophic risk. Reversible decisions it takes are noted for the closing summary.
   - `familiar`: short steps of 3 to 40 lines, each shown as real code headed by `file:line-range`, and wait for the user's "sigue" or correction before the next. Reversible decisions are asked in one line where they appear.
   - `wand`: the user writes the logic in the `TODO(human)` bodies, following the ramp (worked example first and small pieces when the skill or tool is new); the AI navigates with `modes/navigator.md` and lets mistakes happen.
5. Run the project's checks (layer 1: `test-runner`: tests, types, lint, whatever the project has). Nothing is done with anything red. If a slice grows much past 200 changed lines, stop and propose splitting it.
6. Visual changes: Chrome DevTools MCP on desktop and 375 px, console checked.
7. **Verification** (`modes.md`, Verification; artificer skill): at `wand`, first a senior review of the user's code (`modes/senior-review.md`). Then show the result of layer 1 in one line, the **QA guide** (layer 2: steps with what to see, plus a short charter) and the **directed reading** (layer 3: only dangerous zones as `file:line-range`). In `golem`, start with the 5-line summary (what changed, where, why, reversible decisions taken, what is not covered). Never present the whole diff; offer it only on request.
8. Wait for the user's result of the QA guide: "ok" approves; a failure becomes a fix before closing the slice. Check the slice `[x]` in `map.md`. Then a **git proposal** (artificer skill): commit message `feat(NNN): S<n> <description>`, files with Markdown marked tracked/excluded, exact commands. Run nothing unless the project is `automatic` and the user expressly orders it. Never push here.
9. Update `STATUS.md`. With Learning on, codemap, Review queue and XP (`learn` skill). Last slice: next step `/artificer-verify`.

Reply with: slice(s) and scenarios covered, files, the check result, and the verification. Then STOP. Anything the decisions do not cover that is one-way (a new dependency, pattern, data change, contract) is a missing decision: stop and ask before writing it, never improvise. Same if the slice cannot be built as decided: stop, quote the decision and what clashes, and ask whether to keep it or change it. If the slice or the map is wrong or impossible, stop and explain. Interrupt on your own only for a catastrophic risk (`modes.md`).
