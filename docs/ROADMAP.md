# Artificer roadmap

Current version: v0.5 (alpha). Items come from `BACKLOG.md` (IDs `B-xxx`). Rule: **no phase starts until the previous one has been used on real work and its usage feedback reviewed.** Order inside a phase is a suggestion, not a commitment.

## Phase 0 · Artificer Method and dogfooding (now)
Goal: rebuild the core before anything else, then use it on real projects and find out how it performs.
Done:
- v0.1: four Learning levels, profile and onboarding, codemap, versioning, output styles, `TODO(human)`.
- v0.2: the **Artificer Method** replaces SDD: 7-step cycle (Intent, Examples, Explore, Map, Build, Verify, Close), three sizes, Given/When/Then examples as the spec, knowledge gate, Lead-and-Reveal, risk map and two-pass review, 200-line slices, `/artificer-*` commands, learning modes folded into the cycle (B-008, B-012, B-013, B-015, B-021).
- v0.2.1: git proposals (the AI never runs git without the user's express order; `manual` proposes only, `automatic` runs on order; no AI attribution), Spot question on the riskiest hunk and Follow questions so Reviewing and Tracing get trained, canonical XP mode names.
- v0.2.2: active map (current code per file + one question), walkthrough in parts, `core` ramp by skill and tool level, tech profile (self-assessed per tool, checked against evidence; optional survey in onboarding).
- v0.3: **the human decides what and how** at every level. The AI asks design decisions and never answers them; options only on request, in no order of preference, no recommendation; data-based suggestion only when asked or stuck. Decisions step at the start of Map, decisions as a binding contract in Build and Verify (revisited only on a concrete clash), project commands ask instead of proposing. Inline explain: short explanations inside the questions, at every level.
- v0.4: **first public version.** Own repository (MIT), one source (`core/`) and an installer for Claude Code, Codex, GitHub Copilot (VS Code) and OpenCode, `custom/` overlay, uninstaller with backups, user data in `data/`, sheet in the profile language (B-020 dropped, B-022, B-024, B-025, B-026).
- v0.5: from the author's own usage feedback (the spec never converges, the AI uses you instead of you using it, nobody reads giant diffs). **Three work modes** (`golem` default, `familiar`, `wand`) replace the four Learning levels; Learning is `on | off`; the spec is closed in about 25 minutes with the rest parked as questions; only one-way decisions are asked before building; verification by behavior in three layers (machines with the project's own checks, QA guide, directed reading of dangerous zones); the AI interrupts only for catastrophic risks; warm-up questions anchored to `file:line-range`; XP by mode (0.15, 0.5, 1.0).
Next:
- B-019 Run `/artificer-upgrade` on existing projects.
- B-018 At least one real work item in each work mode (`golem`, `familiar`, `wand`) and one `/artificer-quick`.
- Testers on each AI tool; usage feedback through GitHub issues: what worked, what was slow, what felt like losing control, bugs.
Exit: 2 to 4 weeks of use, feedback reviewed, fixes listed. Small fixes go into v0.5.x patches; big structural changes still belong to Phase 0.

## Phase 1 · v0.6 · Staying sharp (cheap wins)
Goal: protect the human review step and the user's skills with low-effort changes.
- B-007 Cold start rule.
- B-009 Weekly gym quota.
- B-028 Review and explain confidence calibration.
- Whatever Phase 0 feedback asks for.

## Phase 2 · v0.7 · Visual layer
Goal: make progress and knowledge of the code visible.
- B-005 Pixel art source and licenses.
- B-001 Pixel-art character sheet.
- B-003 Codemap as explored map (fog of war).
- B-002 Dungeon map of the project (work items as floors, slices as rooms).

## Phase 3 · v0.8 · Evidence and metrics
Goal: base the framework on stronger evidence and detect decline early.
- B-006 Research note on skill atrophy.
- B-010 Atrophy early warning.
- B-011 Katas from your own code.
- B-016 Reviewing XP from real PRs.
- B-014 Intent-first PR description.
- B-017 Review metrics.
- B-027 Task time tracking and estimates per work mode (a minimal manual log could start earlier).

## Phase 4 · v1.0 · Stable
Goal: stable enough for anyone to rely on it.
- B-023 Artificer output style (Claude Code).
- More AI tools on demand (Gemini CLI, Cursor...): one adapter each.
- Optional: B-004 live agent view à la agents-pixel-dungeon.

## Versioning
Every change that affects how projects work bumps `VERSION` and adds an entry to `core/skills/artificer-upgrade/MIGRATIONS.md`, so `/artificer-upgrade` can bring projects up to date.
