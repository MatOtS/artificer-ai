---
description: ARTIFICER · Cycle steps 3-4. Explores the code, asks the one-way design decisions and writes the map split into small slices
argument-hint: '[work item]'
model: opus
effort: high
---
Use the artificer skill. Do NOT write code.

Work item: $1

1. Read `spec.md` (must be `approved`, no `[NEEDS CLARIFICATION]`; parked questions are fine; else stop), `docs/principles.md`, `docs/architecture.md`, `docs/design.md`, the project `{{PROJECT_RULES}}` and the Work mode and Learning (`STATUS.md`, `modes.md`).
2. **Explore** without touching anything: find the code involved (codebase-memory MCP if indexed, else grep/read; delegate wide searches to `Explore` or `codebase-memory-scout`), noting each place as `file:line-range`. If Context7 MCP is available, check the docs of the libraries involved.
3. **Knowledge gate** (artificer skill; Learning on, `golem` and `familiar`): compare the involved files and symbols with the user's codemap and, if needed, explain why and offer: guided read/trace, `familiar`, `wand`, or continue. Respect the choice.
4. **Decisions** (every mode; artificer skill, Decisions belong to the human): from the spec's one-way parked questions and what Explore found, list the **one-way** decision points of this work item as open questions (context, what it costs to change later, max about 5) and cite the existing decisions that already apply (principles, architecture, earlier maps). Reversible decisions are not asked now: they are decided while building. If the work clashes with an existing decision, add it as a decision point to revisit (artificer skill): keep it or change it, the user decides. Never answer them; options only on request (in no order of preference, no recommendation); a data-based suggestion only if the user asks or says they are stuck. After each answer, flag only real risks. Record each one with the user's reason. Do not draw the map until every one-way decision point is decided.
5. If the work touches a tool missing from the tech profile and Learning is on (`learn` skill), ask its level (one question). Write `work/NNN-name/map.md` from `templates/map.md`, following the user's decisions only: explored context, change map (file, action, functions and signatures, scenarios), slices small enough to test and check on their own (about 200 changed lines or less) in dependency order, each with its scenarios and a verifiable "Done when", data changes, decisions (decided by, the user's reason), risks. Every scenario covered by at least one slice. More than 6 slices: propose splitting the work item.
6. Present it: `golem` → short map (files with `file:line-range` and one line each, slices, decisions it follows); `familiar` and `wand` → the **active map** (`modes.md`, Active map format): per file, the current code where the change goes and what will change, then the slices and decisions. With Learning on in `familiar` or `wand`, one optional question about one file ("skip" is fine). At `wand`, state the ramp in one line. Wait for approval.
7. Once approved: git proposal for the `feat/NNN-name` branch from an up to date `main` (artificer skill, Git proposals). Update `STATUS.md`. Next step: `/artificer-build NNN` (once the branch exists).
