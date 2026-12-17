# Artificer backlog

Ideas for the framework itself (not for projects). v0.2 (Artificer Method) absorbed B-008, B-012, B-013, B-015 and B-021; v0.4 (public repository) B-022, B-024, B-025 and B-026, and dropped B-020; B-007 (cold start) is partly covered by predicting the map before seeing it. Add freely; nothing here is approved until it becomes a plan.

Format: `ID | title | impact (high/medium/low) | effort (S/M/L) | status (idea / exploring / planned / done / dropped)`, then notes.

## 1. Visual RPG (pixel art)
Inspiration: [agents-pixel-dungeon](https://github.com/JoseValencia125/agents-pixel-dungeon) (MIT, Rust + egui). Live coding agents as heroes in a pixel-art dungeon: each status is a room (workshop = working, sealed door = blocked, infirmary = session limit, reading room = idle, treasure room = done), each tool is a hero (wizard = Claude, alchemist = Codex), subagents are small heroes, plan usage shown as guild HP. Needs Herdr (a terminal agent host) as data source; has a `--demo` mode. Credits "Claude Dungeon" as its own inspiration.

- **B-001 | Pixel-art character sheet | high | M | idea**
  Replace or extend `sheet.html` with a pixel hero whose look changes with the overall rank (Trainee rags → Mid armor), the nine attributes as equipment slots or stat bars, achievements as pixel badges. Static HTML/CSS, sprites as inline PNG/SVG. No new dependencies. Natural first step.
- **B-002 | Dungeon map of the project | high | L | idea**
  The cycle as a dungeon: each work item is a dungeon floor, each slice a room (locked / in progress / cleared), Verify is the boss door, trials are boss fights. Rendered from `work/*/map.md` and `STATUS.md`. Could live in the same HTML page as the sheet.
- **B-003 | Codemap as explored map | medium | M | idea**
  Fog of war over the project's folders: areas the user has `seen` / `explained` / `written` (codemap) get revealed; unknown code stays dark. Makes "knowledge of the code" visible.
- **B-004 | Live agent view à la agents-pixel-dungeon | low | L | idea**
  Fork or adapt it with an Artificer adapter (work mode per agent, XP events). Heavy: Rust app plus Herdr. Only if B-001/B-002 prove the visual layer is worth it.
- **B-005 | Pixel art source | medium | S | idea**
  Decide where sprites come from: free packs with a compatible license, commissioned, or drawn (Aseprite). Keep NOTICE/credits like agents-pixel-dungeon does.

## 2. Skill atrophy: staying sharp without losing speed
Evidence so far: Shen & Tamkin 2026 (Anthropic RCT, 52 mostly junior devs): AI group 17% lower comprehension, biggest drop in debugging, no significant speedup; engaged use (asking explanations, conceptual questions) preserved learning. Atrophy pattern described in the literature: speed drops first, then accuracy, then ability; recovery needs deliberate practice. Common advice: short scheduled no-AI practice, no AI for the first hour of new work, only delegate what you could explain yourself.

- **B-006 | Research note on skill atrophy | high | M | exploring**
  Deeper review (studies, not blogs): what decays first, how fast, what restores it. Output: `docs/research-skill-atrophy.md` with sources and what it changes in the framework.
- **B-007 | Cold start rule | high | S | idea**
  For new or hard work, the user writes a first attempt (approach, pseudocode or first function) before the AI writes anything. Could be an option of `familiar` or a per-task flag ("cold").
- **B-008 | "Could I explain it?" delegation check | medium | S | done (v0.2: knowledge gate in Explore)**
  Before a `golem` or `familiar` task, one question: "¿Podrías explicar cómo se hace esto?". If no, suggest `wand` for that task. Based on "only delegate what you understand".
- **B-009 | Weekly gym quota | high | S | idea**
  A small weekly target (e.g. 30 to 60 min of `core`/`full` or `/learn-*`), tracked in the sheet as a fitness bar. Keeps practice regular without slowing daily work.
- **B-010 | Atrophy early warning | high | M | idea**
  Detect decline from data already logged: share of tasks in `golem`/`familiar` per week, Review queue misses per attribute, calibration drifting to overconfidence, rusty flags. Warn and suggest the exercise that targets it.
- **B-011 | Katas from your own code | medium | M | idea**
  Short no-AI exercises built from the user's real projects (re-implement a function from its tests, predict outputs), instead of LeetCode-style problems.

## 3. Human code review: the new bottleneck
Context: generation got cheap, verification did not. Reports in 2026: more hours reviewing AI code than writing code, many AI pull requests merged with no real review, larger PRs. Common strategies: automate routine checks so humans review intent and design, keep the author accountable for AI output, small PRs, explicit rules for AI-authored changes, track review metrics.

- **B-012 | Review map before the diff | high | M | done (v0.2: risk map in Verify)**
  Before the user reviews, the AI ranks hunks by risk (logic changed, data, security, untested paths) and marks what is mechanical. The human reviews in that order and skips nothing, but spends attention where it matters.
- **B-013 | Two-pass review | high | S | done (v0.2: two-pass review)**
  Pass 1 automated (linter, tests, `/code-review` for nits and bugs). Pass 2 human, focused only on intent vs spec, design and risks. The human pass is never skipped.
- **B-014 | Intent-first PR description | medium | S | idea**
  PR template that starts from the spec: FRs covered, what to verify by hand, known risks, what the AI wrote vs what the user wrote (by level).
- **B-015 | Review budget per task | medium | S | done (v0.2: 200-line slices)**
  Hard cap on diff size per task (e.g. ~100-200 lines) so every diff stays reviewable; bigger work must be split into slices in `/artificer-map`.
- **B-016 | Reviewing XP from real PRs | medium | M | idea**
  A user-review mode (`modes/user-review.md`) on real pull requests (own or teammates' via `gh`), so daily review work trains the Reviewing attribute.
- **B-017 | Review metrics | low | M | idea**
  Track time to review, PR size, findings caught by human vs automated pass. Shown in the sheet.
- **B-027 | Task time tracking and estimates per work mode | high | M | exploring**
  Goal: measure how long work takes and compare work modes (`golem` / `familiar` / `wand`) with data instead of feel (e.g. whether `core` is really slower, and by how much). Idea: each cycle step logs start and end (Intent, Map, Build per slice, Verify) into `~/.claude/learning/` with project, work item, size, level and changed lines; the sheet shows time per level and per size, and estimate vs actual.
  Inspiration: [lidr-it-estimator-demo](https://github.com/MatOtS/lidr-it-estimator-demo) (MIT, fork of LIDR.co; Rails + FastAPI + pgvector + OpenAI). It does **not** track time: it estimates hours for tasks by vector search over a corpus of past budgets (weighted consensus of similar tasks; tasks with no close precedent are flagged instead of guessed), with two human review checkpoints. Reusable ideas, without its stack: (1) estimate a slice from **our own** logged slices with similar size and level, (2) flag "no precedent" honestly, (3) estimate vs actual as a calibration signal, like the confidence calibration.
  Decided (2026-11-02): timing is the user's responsibility. The user marks it in chat with four exact phrases: **"empiezo el cronometro"** (start), **"pauso el cronometro"**, **"sigo el cronometro"** (resume after a pause) and **"termino la tarea, fin del cronometro"**; paused time is excluded so idle time does not pollute the data. Capture with a Claude Code `UserPromptSubmit` hook that matches those words and appends a timestamped line to a local JSON lines file (exact time, independent of the model remembering), tagged with project, active work item and level from `STATUS.md`. Nothing is timed without an explicit "empiezo el cronometro".
  Open questions: matching tolerance (accents, case, punctuation: "cronómetro" vs "cronometro"); what happens with an "empiezo" never closed (ask at the next session); whether time per level is a fair comparison (different tasks); privacy (local only). No new dependencies: a small hook script, JSON lines and `learn-sheet`.

## 4. Framework
- **B-018 | Real run at every level | high | S | planned**
  Verify `golem`, `familiar` and `wand` on a real task; fix what does not work.
- **B-019 | Upgrade existing projects | high | S | planned**
  Run `/artificer-upgrade` on projects that already use an earlier version; in-progress work items are finished as legacy or converted.
- **B-020 | Package as a Claude Code plugin | high | L | dropped (v0.4: own repository and installer for several AI tools instead)**
  Repo with `.claude-plugin/plugin.json`, `commands/`, `skills/`, `agents/`, `hooks/`, `output-styles/`, `bin/`; installed with `/plugin marketplace add` + `/plugin install`, removed and updated the same way. Notes: plugin commands get the plugin name as prefix (check: `/artificer:spec`); a plugin cannot write the user's `CLAUDE.md`, so `ARTIFICER-RULES.md` would be loaded by a SessionStart hook or the Artificer output style (B-023); user data stays in `~/.claude/learning/` (never inside the plugin folder, which is replaced on update). Needs B-025.

- **B-021 | Command prefix | medium | M | done (v0.2: `/artificer-*`, no aliases)**
  Decide whether `/sdd-*` and `/learn-*` become `/artificer-*` (or keep both as aliases).
- **B-022 | Sheet language from profile | low | S | done (v0.4: `core/bin/sheet-strings.json`)**
  `learn-sheet` UI text is Spanish only; read `language` from the profile.
- **B-023 | Artificer output style | medium | M | idea**
  Custom output style in `output-styles/` with the level rules built in (`keep-coding-instructions: true`), reading the level itself instead of mapping to Default / Explanatory / Learning. Keep it short: how to talk and work; level detail stays in `learning-levels.md`. Best shipped with the plugin (B-020), which can force it with `force-for-plugin`. Caveats: an instruction, not a guarantee; does not reach subagents; adds tokens per response.
- **B-024 | Integrations for other AI tools | low | M | done (v0.4: Codex, Copilot in VS Code, OpenCode adapters)**
  Codex CLI, Gemini CLI, Cursor, Copilot: generate their command/rules formats from `~/.claude` like `sync-opencode` does, only for tools listed in the profile's `integrations`. Build each one when someone actually uses it.
- **B-025 | Manifest, install and uninstall | high | M | done (v0.4: `install.py`, `uninstall.py`, `~/.artificer/manifest.json`)**
  A manifest listing every Artificer file and the version; `install.sh` (copies files, adds the `@~/.claude/ARTIFICER-RULES.md` line to `CLAUDE.md` without touching the rest, onboarding on first session); `uninstall.sh` (backup first, shows the list and asks, keeps `learning/` unless asked, never deletes project files: lists what Artificer left in each project and what is safe to remove vs the user's work in `docs/` and `work/`). Superseded by the plugin for plugin users.
- **B-026 | Artificer files under git | high | S | done (v0.4: public repository)**
  A private repository with only the Artificer files (commands, skills, agents, `bin/`, `ARTIFICER-RULES.md`, README, BACKLOG, ROADMAP, MIGRATIONS), never `learning/` (personal data) nor the rest of `~/.claude` (sessions, caches, settings). Gives history and easy rollback of framework changes, replaces the `.tar.gz` backups, and is the base of the plugin (B-020) and the manifest (B-025). Either a repo outside `~/.claude` that the files are copied or linked from, or a repo in `~/.claude` with a strict allowlist `.gitignore`. Repo creation, commits and pushes only as git proposals run on the user's order.
- **B-028 | Review and explain confidence calibration | medium | S | idea**
  What calibration measures and how to read it in the sheet is not clear enough. Two parts: (1) explain it well: a short plain explanation in the sheet (what is asked, what the four counters mean, what "calibrado", "sobreestimarte" and "subestimarte" mean, and what to do about each); (2) review the mechanics in `learn` (Confidence calibration) and `learn-sheet` `calibration()`: thresholds (30% wrong at high confidence, 70% right at low) are arbitrary; the verdict is global, not per attribute; confidence 3 is discarded; small samples flip the verdict with a single answer; max 2 questions per session makes it slow to fill. Consider per-attribute calibration, a range instead of a verdict while data is small, and linking it to B-027 (estimate vs actual time as a second calibration signal).
- **B-029 | Model tiers for every AI tool | medium | M | idea**
  Today only Claude Code picks a model per command and skill (`model:` and `effort:` in frontmatter); the other adapters drop those fields and onboarding tells the user to configure it in their tool. Idea: `core/` declares a tier per command and skill (`thinking | doing | lookup`), the user maps tiers to concrete models per tool in `custom/models.json`, and the installer writes `model:` where the tool accepts it (Claude Code, OpenCode commands, Copilot prompt files) plus a one-line notice where it cannot (the model tells the user once when the task needs a different tier). Deferred in v0.4: unsure it is worth the complexity before testers ask for it.
- **B-030 | Planning is too heavy: too many questions, the human gets lost | high | M | idea**
  Reported by the user on 2026-12-05 after a long planning session on a database task (SP9-3, topics schema): the current way of planning a work item asks one question after another (dozens of decisions, many of them confirmations of things already defined by other teams), mixes layers (product, data, code) in the same thread, and the user loses the thread and cannot tell how many questions are left or why each one matters. Also bad: when a work item is too big for one human head, nothing in the cycle says "split it" early. Ideas to explore: (1) split the work item into small parts BEFORE the spec, each part with its own short intent, and ask decisions part by part; (2) group decisions in one compact table (decision, options, one line of context) answered in one go, instead of a sequential interview; (3) separate "confirm what is already defined" from "decide something new", so confirmations take one line; (4) show a progress counter and the list of what is left on demand; (5) allow taking decisions while writing a small part, showing a draft the human reacts to; (6) a size alarm: if the questions of a spec exceed a limit, propose splitting. Keep the rule that the human decides; only the shape of the conversation changes.
- **B-031 | Work item split into 3 parts: the session shape that worked | high | M | exploring**
  Reported by the user on 2026-12-05: the second pass at SP9-3 (topics schema, issue #293) felt much better than the first one that triggered B-030, and they want the framework to get closer to it. They did not understand every detail, but followed the whole thing. How that session was organized:
  1. **Restart from zero and split first.** The first attempt was dropped. Before any new decision, the work item was split by the user into 3 parts, each small enough to review by itself: (1) tables and migration, (2) save, (3) read. Each part had its own file list, its own decisions, its own tests and its own commit.
  2. **A one-sentence objective on request.** When the thread got heavy the user asked "what is the goal of the task in one simple sentence?" and "which files do we edit, yes or no?". Answering that before continuing reset the context.
  3. **Decisions per part, with context, by number.** Each part opened with a short list of numbered decisions (what it is, why it matters, options only when asked, no recommendation). The user answered by number and letter ("1. A 2. A 3. A 4. B"). Doubts ("no entiendo", "opciones") got a follow-up on that single point, then the list went on. When the source text was missing (the issue) the user pasted it instead of the AI assuming it.
  4. **Build only after the part's decisions were closed**, tests first with invented data, then the full suite and linter after each part, not at the end.
  5. **Manual QA written for a human.** For each part the AI gave a step by step check against a real local PostgreSQL (upgrade with data, downgrade, rollback of test data), and the user pasted outputs back to ask what they meant. A rollback script with invented data covered parts 2 and 3.
  6. **Line by line explanation on request** of the new model code, short, anchored to file and line.
  7. **Close with text, not with git.** At the end the AI produced the branch name, one commit message per part and the PR body (with "Decisions to REVIEW" and "Known risk" sections, and a Spanish version on request). Nothing ran in git until the user's express order.
  Why it felt better (hypotheses to check, not facts): the human always knew which part they were in and what was left; a smaller scope per part meant fewer questions per round; confirmations of what Data had already defined were mostly one line; the human could stop, test by hand and come back.
  Still rough (the user said it needs adjusting): the split itself was decided by the user after the long first attempt, so the framework did not propose it (see B-030 idea 6); the question list per part was still long in places; some terms were not understood ("no entendí 100%") so a plain-words line per decision would help; the part boundaries (what a "part" is) are not defined in the cycle.
  Idea: turn this into the default shape of `/artificer-map` for medium work items: propose the split into parts (each with files, decisions, tests, one commit) right after the intent, ask the decisions of one part at a time, and give the manual QA steps and the PR text as built-in outputs of Verify. Related: B-030 (too heavy planning), B-014 (intent-first PR description), B-015 (review budget per slice).
