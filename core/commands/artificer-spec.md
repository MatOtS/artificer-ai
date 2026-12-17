---
description: ARTIFICER · Cycle steps 1-2. Intent, rules and Given/When/Then examples (the spec), closed in about 25 minutes with the rest parked
argument-hint: '[short-name] [idea]'
model: opus
effort: high
---
Use the artificer skill. Do NOT write code at any point.

Short name: $1
Idea (the text after the name): $ARGUMENTS

1. Read `STATUS.md`, `docs/product.md`, `docs/principles.md` and `docs/backlog.md`. Read the Work mode and Learning (`modes.md`).
2. Create `work/NNN-$1/spec.md` from `templates/spec.md` (next free number). Propose a size (trivial, small, feature); trivial or small → suggest `/artificer-quick` instead and stop if the user agrees.
3. **Aim: a spec good enough to start, in about 25 minutes** (artificer skill, "Spec in about 25 minutes"). Say it in one line so the user knows the frame.
4. **Intent**: write 2-3 lines from the idea; ask one question at a time (max 3) only if the problem or the user is unclear.
5. **Rules and examples**: behavior is the user's decision (artificer skill, Decisions belong to the human). Write the 3 to 6 rules and the scenarios of the main path and the key errors only from what the user stated; an outcome they did not state becomes a question ("What happens if the amount is 0?"), never an answer of yours. In `wand` with Learning on, before showing your draft, ask the user to write the one scenario they think matters most, then compare.
6. **Missing scenarios**, as a demanding QA, numbered and short: ambiguous outcomes (not observable), contradictions between scenarios, errors that change the main path. Ask them one at a time. Anything that does not change the main path (rarer boundaries, extra errors, nice-to-haves) goes to `## Parked questions`, marked `reversible` or `one-way`, and is **not** discussed now.
7. **Break the loop**: if an answer opens another question, park both and move on. After about 10 exchanges, or if the questions keep multiplying, propose to stop, park what is open and approve. More than about 7 parked questions or 8 examples: propose splitting the work item and specify only the first part. If the open questions are about how it looks or feels, offer a throwaway spike and write the examples from what the user sees.
8. Only the WHAT and WHY: no stack, architecture or file names. Non-functional only if measurable. Only a question that stops the main path from being written stays as `[NEEDS CLARIFICATION]`.
9. Show the final spec. When there is no `[NEEDS CLARIFICATION]` and the user approves, set `Status: approved`. If the idea was in the backlog, mark it.
10. Update `STATUS.md`: active work, next step `/artificer-map`.
