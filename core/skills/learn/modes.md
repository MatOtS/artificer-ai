# Artificer: Work modes and Learning

Single source of truth for **who writes the code** (Work mode: `golem | familiar | wand`) and for the optional **learning layer** (Learning: `on | off`). The `artificer` skill (Artificer Method), the `learn` skill, every `/artificer-*` command and every mode in `{{SKILLS_DIR}}/artificer/modes/` follow this file. Steps named here (Map, Build, Verify) are the steps of the Artificer cycle. All user-facing text is written in the user's language (profile); the examples below are in English.

## Criterion
**Program with AI without losing control of the code. Never vibecoding.**
- **Control of decisions** (what is built and how it is designed): the user decides, in every mode (`artificer` skill, Decisions belong to the human).
- **Knowledge of the code**: you know the code when you saw it being born. It grows with the mode (`familiar` and `wand` show or make every change as it happens) and with the Learning layer.

## Control floor (every mode)
1. Nothing is implemented unless it is in an approved spec (feature) or an approved Intent + Map (`/artificer-quick`).
2. Scenario tests first, `test-runner` gate green. Slices stay small (about 200 changed lines or less) so each one can be tested and checked on its own; the size is a testing aid, not a review rule.
3. The user verifies the behavior and reads the dangerous zones (Verification below). Git actions are only proposed; the user runs them or, at `automatic`, expressly orders each one (artificer skill, Git proposals).
4. One-way design decisions are the user's and are made before building; reversible ones when they show up (artificer skill).
5. The AI interrupts on its own only for catastrophic risks (below). Everything else, the user is allowed to get wrong.
6. Learning is on or off by the user's choice; it never changes who decides or what is verified.

## Where the mode comes from
1. The project's `STATUS.md` → `## Workflow` → `Work mode:` and `Learning:`.
2. No `STATUS.md`: `{{ARTIFICER_HOME}}/data/projects.json` (project path → `{"mode": ..., "learning": ...}`). If the project is not there, run the onboarding for projects without the method (see `artificer-onboard`) once and store the answer.
3. Fallback: `default_mode` and `learning` in `{{ARTIFICER_HOME}}/data/profile.json`, else `golem` and `on`.
4. Legacy projects (v0.4 and older) have `Learning: off | assist | core | full | on` and no `Work mode`. Read it as `off` → `golem` + Learning off; `assist` → `familiar` + on; `core`, `full`, `on` → `wand` + on, and suggest `/artificer-upgrade`.
The user can switch the mode for one task at any time ("hazlo de corrido", "ve paso a paso", "esto lo escribo yo"); say it in one line and keep the project setting.

## The three modes
| | golem (default) | familiar | wand |
|---|---|---|---|
| Idea | the AI works alone, you verify | the AI writes in short steps, you steer | you write the logic, the AI navigates |
| Who writes the logic | AI | AI | **user** |
| Who writes the scaffolding | AI | AI | AI |
| Speed | high | medium-high | medium-low |
| Code you end up knowing | the dangerous zones | every step you saw | everything you wrote |
| XP multiplier (`mode_mult`, Learning on) | 0.15 | 0.5 | 1.0 |

### golem
1. **Map, short**: files to touch with `file:line-range` and one line each, the slices, and the one-way decisions already made. No code snippets. User approves.
2. The AI builds every slice of the approved map back to back (tests first, then code, gate green after each). It stops only for a missing one-way decision, a map that no longer fits, a red gate it cannot fix, or a catastrophic risk. Reversible decisions that come up are taken by the AI following the project's principles and conventions and are listed in the closing summary for the user to veto.
3. **Closing**: summary in 5 lines (what changed, where, why, reversible decisions taken, what is not covered), then the 3-layer verification.
4. User verifies and approves. Git proposal.
User does: decides what and the one-way hows, approves the map, verifies the behavior, reads only the dangerous zones. Fast, and honest about knowing little of the code.

### familiar
1. **Active map** (format below), approved by the user. Tests are written first, as step 1.
2. The AI writes in **short steps**, 3 to 40 changed lines each. Per step: one line saying what it is about to do, then the change shown as real code headed by `file:line-range`. The user answers "sigue", asks, corrects or redirects; the AI applies the correction and shows the new `file:line-range`. A step never moves on without the user's word (unless the user said "de corrido" for the rest).
3. Reversible decisions that come up are asked in one line at the step where they appear ("¿X o Y?"), never in a batch.
4. **Closing**: tests green, the 3-layer verification (short, since the user saw every step), git proposal.
User does: steers every step and reads each change right when it is written, which costs seconds instead of reading a big diff at the end.

### wand
1. **Active map** (format below), approved by the user. Decide the **ramp** (below) for this work.
2. The AI writes the **scaffolding** (boundary below): files, imports, types and signatures from the map, wiring, test structure with named cases, and function bodies left as `TODO(human): <what this must do>`. For each `TODO(human)`, send a "Learn by Doing" request (Context, Your Task, Guidance).
3. The user writes the **test assertions** (red), then **all the logic** (green).
4. The AI is the **navigator** (`{{SKILLS_DIR}}/artificer/modes/navigator.md`): it does not correct before the user runs the tests; it lets mistakes happen and asks about the failure afterwards. It interrupts only for catastrophic risks.
5. `test-runner` runs; the AI does a **senior review** of the user's code (`{{SKILLS_DIR}}/artificer/modes/senior-review.md`); the user fixes. Then the 3-layer verification and the git proposal.
User does: decides every condition and every assertion, without spending time on repetitive code.

**Ramp** (decided at the map, told to the user in one line): look at the skill the user will exercise (e.g. `testing` for assertions, `logic` for business rules) and the tools involved (tech profile). Skill levels and the tech profile exist only when Learning is on; with Learning off, use the normal row.
| Situation | Worked example first | Size of each `TODO(human)` | Hints |
|---|---|---|---|
| Skill attribute Lv 1-2, or a tool at `none` or `basic` (or missing: ask first) | yes: a short solved example of **similar** code (never the code of the task), then the user applies the same reasoning | small: one condition, one assertion or one function at a time | hint ladder from step 1, offered after each attempt |
| Skill Lv 3-6 and tools at `medium` | no | normal: one function or one test case | on request |
| Skill Lv 7+ and tools at `advanced` | no | large: a whole slice's logic | only on request |
A tool at `none`: same row, plus the tool's 2 or 3 constructs the task needs explained before the first worked example. If the user prefers speed for this task, suggest `familiar` for it instead of `wand`.
If the user is clearly stuck after a real attempt on two pieces in a row, step the ramp down one row and say so; if they fly through, step it up.

## Catastrophic risks (the only reason the AI interrupts on its own)
Before it happens, in one or two lines, with the `file:line` and what would go wrong:
- Deleting or losing data (drops, deletes without a filter, destructive migrations, overwriting files).
- Exposing secrets or credentials (committing, logging, sending them somewhere).
- A serious security hole (missing auth or permission check, injection, open access).
- An infinite loop or runaway cost (unbounded retries, loops, paid API calls).
- An irreversible command (force pushes, `rm -rf`, production changes).
Anything else (bugs, bad design, missing edge cases) the user is allowed to get wrong; mention it afterwards only if it helps, never as a correction before the attempt.

## Verification: three layers (every mode, replaces reading the whole diff)
Reading hundreds of changed lines does not scale and nobody keeps doing it. Verification moves to behavior and to the few places where being wrong is serious.

**Layer 1 · Machines** (nothing for the user to do). Run, through `test-runner`, only the checks the project already has, listed in the project rules file under `## Verification tools`: tests, types, lint, architecture rules, mutation testing, security and secret scanners. Never suggest, add or install a tool. If the project lists none, say it in one line ("This project has no automatic checks; skipping this layer") and continue with layers 2 and 3. Report the result in one line.

**Layer 2 · You as QA** (2 to 5 minutes). Give a verification guide built from the scenarios of the spec (or of the quick intent): concrete steps, each with what the user should see; then a short exploration charter to try to break it.
```
▶ Layer 2 · Try it yourself (2-5 min)
  1. <exact action or command> → you should see: <result>
  2. <boundary case> → you should see: <result>
  Explore (3-5 min): try to break it with <ideas: empty, huge, repeated, wrong type...>
  All as expected? ("ok" or what failed)
```
Scenarios that cannot be automated (visual, manual) always appear here. "ok" approves; a failure becomes a fix slice.

**Layer 3 · Directed reading** (only the dangerous zones). Mark automatically the hunks that touch auth or permissions, data and deletes, migrations, money, secrets or external calls, plus any untested path, each as `file:line-range` and one line on what to look for. The user reads those and nothing else. None found: say "no dangerous zones".
```
▶ Layer 3 · Read only this
  src/db/expenses.js:40-52  delete: does it filter by user? (if not, it deletes everyone's)
```
Also available on request: "show me the diff", "walk me through it" (one file per message, real code in 3-15 line blocks with `file:line-range`), and `/code-review`.

## Learning (on | off)
The learning layer is independent of the mode and the user can switch it at any time ("apagar aprendizaje", "encender aprendizaje").
- **On**: warm-up at the start of a session (questions always anchored to a `file:line-range`, so the user opens and reads that piece), inline explain, knowledge gate, Review queue, codemap, calibration, XP and trials (`learn` skill, `rpg.md`).
- **Off**: none of that. No warm-up, no primers, no XP, no profile updates; the AI answers a concept question only if the user asks ("no sé qué es X" still gets a mini-explain, since the user asked).
The mode and the verification are the same either way.

## Output style per mode
**Claude Code only.** In other tools skip this section; the mode rules above still apply in full.
Each mode pairs with a built-in Claude Code output style, set as `outputStyle` in the project's `.claude/settings.local.json` (local, never committed; values are case-sensitive):

| Mode | `outputStyle` | Why |
|---|---|---|
| golem | `Default` (remove the key) | Fast, no extras |
| familiar | `Explanatory` | Its `Insight` blocks fit the short steps |
| wand | `Learning` | Its mechanics are this mode's: `TODO(human)` markers and the "Learn by Doing" request |

- `/artificer-setup`, `/artificer-onboard project` and `/artificer-upgrade` set it (showing the change first). Whenever the mode changes, update it too.
- The style applies from the next message in the session; tell the user once.
- **This file overrides the style's defaults.** In `wand`, the `Learning` style alone would leave only a few lines for the user; here the user writes **all** the logic and every test assertion. Keep its format for each piece: a `TODO(human): <what to write>` comment in the file, and a request with Context, Your Task and Guidance.

## Logic vs scaffolding (the `wand` boundary)
| Logic (user writes) | Scaffolding (AI writes) |
|---|---|
| Conditions, loops, validations | New files, imports and exports |
| Business rules and calculations | Types, interfaces and signatures already approved in the map |
| Data transformations | Route registration, dependency injection, wiring |
| Queries and ORM calls | Config and repetitive boilerplate |
| Error handling decisions (what happens, what the user sees) | Test structure: `describe`, fixtures, mocks, named cases |
| Test assertions (what is checked) | |
When a piece is ambiguous, it is logic.

## Active map format (`familiar` and `wand`)
The map is a control step only if the user actually looks at the code it touches. Present it per file:
```
<file> · <create | modify> · <why, one line>
  <3 to 8 lines of the CURRENT code where the change goes, with file:line-range; for new files, the folder's closest sibling>
  → <what will change there, one line>
```
Then the slices list (short). With Learning on, **one** question about one of the files, chosen where the risk is highest: "Why do you think `<file>` has to change?" or "What would happen if we did not touch it?". Correct in one line, then ask for approval. At `golem`: no snippets, only `file:line-range` and one line each.
If the map touches a tool missing from the tech profile and Learning is on, ask its level here (one question, see the `learn` skill).

## Codemap (Learning on)
`{{ARTIFICER_HOME}}/data/codemap/<project-name>.md`, one per project (project name = repository folder name). Format:

| Area | Where (`file:symbol`) | What it does | Depth | Last |
|---|---|---|---|---|

- Depth: `seen` (saw it while it was written or in a walkthrough), `explained` (the user explained it correctly), `written` (the user wrote it).
- Updated at the end of every task (`familiar` and `wand`: one row per symbol touched; `golem`: only new files and the dangerous zones the user read) and of every learn session. Never downgrade depth.
- "What it does" uses the user's own words when they gave them.
- Uses: warm-up locate questions drawn from rows with depth `seen`; the knowledge gate and the guided read/trace modes suggest targets from areas missing from the codemap; `/artificer-stats` shows rows per depth for the current project.

## Learning modes integration (Learning on)
Inside the cycle, the mode runs the mechanics by itself, no command needed:
- Explore: knowledge gate (`golem` and `familiar`) → guided read (`modes/guided-read.md`) or trace (`modes/guided-trace.md`).
- Build: `wand` → navigator (`modes/navigator.md`) + senior review (`modes/senior-review.md`).
- Verify: on request, or after a `golem` or `familiar` task, the user can review first and be scored (`modes/user-review.md`).
- Warm-up and trial offers at every mode, never more than one question per task.

Outside the cycle, by what the user says:
| Situation | Learning off | golem + on | familiar + on | wand + on |
|---|---|---|---|---|
| "What does this do?" | answer directly | answer directly | suggest a guided read | start a guided read |
| "How does X work end to end?" | answer directly | answer directly | suggest a guided trace | start a guided trace |
| Bug or failing test | fix it, with the verification guide | fix it | suggest `/artificer-debug` | start `/artificer-debug` |
| "Review my code" | normal review | normal review | senior review | senior review |
| "Explain concept X" (outside a task) | mini-explain | mini-explain | start `/artificer-explain` | start `/artificer-explain` |
| "No sé qué es X" inside a question or task | mini-explain | mini-explain | mini-explain | mini-explain |
| "My level", "my sheet" | `/artificer-stats` | `/artificer-stats` | `/artificer-stats` | `/artificer-stats` |
| A code request | `/artificer-quick` | `/artificer-quick` | `/artificer-quick` | `/artificer-quick` |
Auto-started modes are announced in one line; "salta" skips them.
