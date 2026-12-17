---
description: ARTIFICER · Cycle steps 6-7. Verifies the whole work item scenario by scenario in three layers, gives a verdict and closes it
argument-hint: '[work item]'
model: opus
effort: high
---
Use the artificer skill. Do NOT modify any code file.

Work item: $1

1. Read `spec.md`, `map.md` and the branch changes (`git diff main...HEAD`, for you to read, not to show the user). Every slice must be checked; else stop.
2. **Layer 1, machines**: through `test-runner`, every check the project has (`## Verification tools` in `{{PROJECT_RULES}}`). None listed: say it in one line and continue.
3. Table, scenario by scenario: scenario, test that covers it, result. Scenarios without an automated test go to the QA guide.
4. Also check: the **decisions** in `map.md` (and project ADRs): any hunk that departs from one is a finding with `file:line` and the decision it breaks; non-functional requirements, `docs/principles.md`, and for UI `docs/design.md` (tokens, states, accessibility; web-design-guidelines skill if installed).
5. **Layer 2, you as QA**: one guide for the whole work item (`modes.md`, Verification): steps from the scenarios with what the user should see, plus a short charter. Manual checks: Chrome DevTools MCP (desktop and 375 px) or the guide. Wait for "ok" or what failed.
6. **Layer 3, directed reading**: the dangerous zones across all slices as `file:line-range` with what to look for, and whether the slices fit together (contracts, data). None: say so.
7. Reply with the verdict format (artificer skill).
8. APPROVED and the user confirms: `Status: done` in the spec, update `STATUS.md`, then a git proposal: commit `docs(NNN): work item done`, push and PR against `main` (artificer skill, Git proposals; PR description with How to verify). The user decides the merge. With Learning on, update the codemap and XP.
9. CHANGES REQUESTED: propose fix slices (`F1`, `F2`...) for `map.md`; when a fix needs a design choice, ask it as a decision point instead of choosing; once approved, add them. Next step: `/artificer-build`.
10. Third verification in a row with changes: stop and analyze with the user whether the problem is in the examples or in the map.
