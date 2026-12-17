---
description: ARTIFICER · Trivial and small work in one command (intent, examples, map, build, verify) without a full work item
argument-hint: '[change]'
model: sonnet
effort: medium
---
Use the artificer skill. Read the Work mode and Learning (`STATUS.md`, else `{{ARTIFICER_HOME}}/data/projects.json`, else the profile) and follow `modes.md` for them.

Change: $ARGUMENTS

1. Size it: **trivial** (no behavior change: a text, a value, a line) or **small** (one behavior, one slice, at most 3 files, no data model change). Anything bigger: recommend `/artificer-spec` and stop.
2. Present, and wait for approval:
   - Intent (1-2 lines).
   - Decisions: any **one-way** decision point (artificer skill, Decisions belong to the human), asked and decided by the user before the map; options only on request, in no order of preference, no recommendation. Reversible ones are decided while building. None: say "no decisions" in one line.
   - Small only: 1 to 3 Given/When/Then examples.
   - Map: `golem` → files with `file:line-range` and one line each; `familiar` and `wand` → the active map (`modes.md`), the current code per file. Ask the level of any tool missing from the tech profile (Learning on).
   - Knowledge gate if the code is unknown to the user (Learning on, `golem` and `familiar`).
3. Git proposal for the branch `fix/short-name` or `feat/short-name` from an up to date `main` (artificer skill, Git proposals). Do not write code on `main`: wait until the user (or an express order at `automatic`) has created the branch.
4. Small: scenario tests first (red), then code, per mode (as in `/artificer-build`). Trivial: the change and the existing tests.
5. Layer 1 through `test-runner`, then the verification (`modes.md`): for a small change the QA guide (2 or 3 steps) and the directed reading; for a trivial one a one-step check. `golem` adds the 5-line summary. Wait for "ok" or what failed.
6. If the change alters a behavior described in a work item's examples, update those examples (living spec).
7. Note it in `STATUS.md` (projects with the method). Git proposal: commit `fix:` or `feat:`, push and PR against `main`. With Learning on, update codemap, Review queue and XP.
