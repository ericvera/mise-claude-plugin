# Spec: multi-perspective review in the execute step

## What

- Each slice of a round's diff in the execute step gets two lenses instead of one reviewer: the correctness lens (`reviewer`: spec misses and breakage, bugs, security, leftover debug code, Guides, common oversights) and the coverage lens (new `coverage`: missing tests, leftovers found by grep, stale docs).
- Both lenses also report quality and simplification points, always as minor findings. The correctness lens covers non-test code, the coverage lens covers tests.
- A new optional config section `## Code review` holds one effort level (`low`, `medium`, `high` or `xhigh`). When present, every round of the execute step also runs Claude Code's built-in `code-review` skill once over the round's whole range, through a new read-only agent `code-reviewer`, never with `--fix`. Absent, the run behaves as the two lenses alone. `max` and `ultra` are never run.
- All findings, blocking and minor, from all reviewers in a round merge into one `## Defects` list, duplicates dropped, and go to the fix-round implementer.
- A round whose findings are all minor triggers a fix round only when no fix round has run yet in this loop. After that, a further fix round runs only for a blocking finding or an unfixed blocking defect. The cap of 2 fix rounds stays.
- Minor findings and unfixed minor defects still open when the execute step ends are kept in `driver.md` `## Minor findings` and listed in `review.md` under their own heading. They never stop the run.
- README and plugin version updated.

## Design

Agents (all in `agents/`, each self-contained, each `disallowedTools: Edit, Write, NotebookEdit`):

- `reviewer.md` keeps its name, frontmatter, prompt shape and finding format. Its "Report only" list drops the three coverage items (missing test coverage, the first-slice leftover grep, the first-slice stale docs) and adds quality and simplification points in non-test code as minor. Line 25 ("Report no other convention and no cosmetic nit") is reworded so quality and simplification points are allowed as minor while other conventions and cosmetic nits stay excluded.
- `coverage.md` (new, `name: coverage`, opus, effort high). Same prompt names as `reviewer` (range, `files N–M` slice, `goals.md`, `spec.md` where there is one, `tasks/done/`, mise config). Reports only the three coverage items moved out of `reviewer.md`, verbatim in substance, plus quality and simplification points in tests as minor. Same finding format and caps (every blocking, at most 5 minor, `none` when empty).
- `code-reviewer.md` (new, `name: code-reviewer`, opus). Prompt names a range and the mise config. Reads the level from the config's `## Code review`. A level outside `low`, `medium`, `high`, `xhigh` → reports exactly `code-review skipped: <value>`. Otherwise invokes the `code-review` skill with `<level> <range>`, never `--fix`, `--comment` or any posting flag, and converts its findings into the mise finding format: correctness bugs **blocking**, cleanups and rule/quality points **minor**, every blocking and at most 5 minor. The skill unavailable or refusing the target → reports exactly `code-review unavailable: <reason>`.

Execute step (`skills/next/steps/05-execute.md`), the round paragraph and its three bullets are rewritten:

- A round spawns, all at once, one `reviewer` and one `coverage` per slice, and, when the config has `## Code review`, one `code-reviewer` named the round's `range`. A round with no slices spawns nothing.
- A `code-review skipped:` or `code-review unavailable:` report counts as no findings, and its line goes into the step's update.
- Merge: every finding from every reviewer, findings naming the same `file:line` and the same problem kept once, keeping the blocking tag when tags differ.
- "A fix round has run" is read as `fix_rounds_left` below 2 (state.ts resets `fix_rounds` to 0 when an amendment reopens execute, so this is per loop).
- Rules, in order:
  1. No blocking finding, no unfixed blocking defect, and either no minor finding and no unfixed minor defect or a fix round has run → add the open minor findings and unfixed minor defects to `## Minor findings`, clear `## Defects`, `mark .mise execute done`. When the last fix round committed nothing (the report's `checks` has no slices), use `mark .mise execute done --accept`, since state.ts refuses a plain mark then.
  2. `fix_rounds_left` above 0 → replace `## Defects` with every finding (blocking and minor, each keeping its tag) and every defect the last fix round left unfixed, `fix .mise`, one implementer with that list as `Defects:` (and `Fix scope:`). Once it reports, replace `## Defects` with what it left unfixed, then the next round.
  3. No fix round left → move minor findings and unfixed minor defects to `## Minor findings`, replace `## Defects` with the blocking ones, stop surfacing them. The reply is handled as review feedback by `06-review.md`; once accepted, clear `## Defects` and `mark .mise execute done --accept`.

Driver record (`skills/next/SKILL.md` `## Driver record`): new entry `## Minor findings` → minor findings the execute step ended with, written by `05-execute.md`, acted on by `06-review.md`. Written by adding to it, so an amendment's execute keeps earlier entries.

Subagents (`skills/next/SKILL.md:62`): the allowed list adds `coverage` and `code-reviewer`.

Review step (`skills/next/steps/06-review.md:3`): `review.md` also lists the minor findings in `driver.md` `## Minor findings` under their own heading.

Config (`skills/next/setup.md`): Config shape gains `## Code review` (example body `- high`) between `## Skills & guides` and `## Hands-off`, and the Optional list describes it. No validation code: the config is markdown read by agents.

README: `## Configuration` names `## Code review` among the optional sections; the execute line in `## How it works` names the two lenses and the optional `code-review` pass, and that minor findings left open go into `review.md`. `.claude-plugin/plugin.json` `version` 3.2.0 → 3.3.0.

Removed: the coverage items from `agents/reviewer.md` (moved, in the same task that creates `agents/coverage.md`). Nothing in `state.ts` or its tests changes; the `checks` report shape is unchanged.

## Hard-to-undo

none

## Task index

| Task file                        | What it does                                                                                    | Files touched                                                                   |
| -------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 01_01_split_reviewer_lenses.md   | Narrows `reviewer` to the correctness lens and adds the `coverage` lens agent                   | `agents/reviewer.md`, `agents/coverage.md`                                      |
| 01_02_code_reviewer_agent.md     | Adds the `code-reviewer` agent and the `## Code review` config section                          | `agents/code-reviewer.md`, `skills/next/setup.md`                               |
| 01_03_wire_execute_round.md      | Runs the lenses and the optional pass each round, fixes minor findings, carries open ones to review | `skills/next/steps/05-execute.md`, `skills/next/SKILL.md`, `skills/next/steps/06-review.md` |
| 01_04_readme_and_version.md      | Updates README for the new config section and execute behavior, bumps the plugin version        | `README.md`, `.claude-plugin/plugin.json`                                       |
| 02_01_simplifier_agent.md        | Adds the `simplifier` agent and the `## Simplify` config section                                | `agents/simplifier.md`, `skills/next/setup.md`                                  |
| 02_02_wire_simplify.md           | Runs `simplify` once before the first checks round, keeps its summary for `review.md`, updates README | `skills/next/steps/05-execute.md`, `skills/next/SKILL.md`, `skills/next/steps/06-review.md`, `README.md` |
| 03_01_first_round_field.md       | Reports `first_round` in `checks`: true until a fix round has run in this checks loop            | `skills/next/scripts/state.ts`                                                  |
| 03_02_resequence_checks_loop.md  | `coverage` and `code-reviewer` in the first round only, re-review only after a blocking fix      | `skills/next/steps/05-execute.md`, `skills/next/setup.md`                       |

## Amendments

- 2026-11-30 The built-in `simplify` skill comes into scope, reversing "Out of scope: the `simplify` skill, and any reviewer that edits code". A new optional config section `## Simplify`, marked an experiment like `## Hands-off`, turns it on. When on, the execute step runs `simplify` once over the branch's changes after the last task and before the first checks round, so the reviewers review what it changed. It commits its changes as its own commit, and a failing `Check` or `Unit tests` afterwards reverts that commit. A short summary of what it did (what it changed and where, or that it changed nothing or was reverted) is kept in `driver.md` and listed in `review.md` under its own heading, so the owner can judge whether it is worth keeping. It runs once per run, not again after a fix round. Driver assumptions, not owner picks: placement before the reviewers rather than after them, the revert on failure, and once per run. README and setup.md gain the section; the version stays 3.3.0, not yet released. — owner asked where `simplify` would fit, suggested before the review, with a short summary and as another experimental config — tasks: new
- 2026-11-30 The checks loop is resequenced to cut review cost, reversing "`code-review` runs alongside the lenses in every round" (owner, 2b1) and "Out of scope: any change to the `checks` report shape". `simplify` still runs alone first. In the first round, all at once: one `reviewer` and one `coverage` per slice, and one `code-reviewer` over the whole range when configured. `coverage` and `code-reviewer` run in the first round only. One fix round then fixes blocking and minor findings together. A later round runs only when the round before had a blocking finding or left a blocking defect unfixed, and spawns `reviewer` alone; a fix round that fixed only minor findings is not re-reviewed, and execute ends with any unfixed minor ones carried to `## Minor findings`. `state.ts` reports in `checks` whether a fix round has run in this checks loop, replacing the prose test "`fix_rounds_left` is below 2"; its tests cover the new field. The planner settles how an amendment's reopened execute counts as a first round, keeping to what `state.ts` already resets. README stays free of mechanics; version stays 3.3.0. — owner found the reviewers expensive and asked for the optimal sequence, then said `go`; follows the `/simplify` run's efficiency and altitude findings — tasks: new
