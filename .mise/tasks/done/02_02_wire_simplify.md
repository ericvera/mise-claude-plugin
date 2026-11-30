# 02_02 Run `simplify` once before the first checks round, keep its summary, list it in review, document it

## Goal

With the config's `## Simplify` present, the execute step spawns the `simplifier` agent once per run, after the last task and before the first checks round, keeps its report in `driver.md` `## Simplify`, and then runs the round on a fresh report so the reviewers review what it changed. The review step lists that summary in `review.md` under its own heading. README names the new section and the pass.

## Files to modify/create

- `skills/next/steps/05-execute.md` (modify)
- `skills/next/SKILL.md` (modify)
- `skills/next/steps/06-review.md` (modify)
- `README.md` (modify)

## Background

This repo is a Claude Code plugin (mise). `skills/next/SKILL.md` is the driver's instructions; `skills/next/steps/*.md` are step files a step agent follows as the driver would; `skills/next/scripts/state.ts` is the state engine (not changed here).

Prior task 02_01 produced:

- `agents/simplifier.md`, agent `simplifier`: prompt names a range and the mise config. It runs `simplify` over the range, commits its changes as its own commit, runs `Check` and `Unit tests`, reverts that commit on failure, and reports one of `simplify: <hash> — <what changed>`, `simplify: no changes`, `simplify reverted: <command> — <what it changed>`, `simplify unavailable: <reason>`.
- `skills/next/setup.md`: optional config section `## Simplify` (body `- on`), an experiment.

Current text to change:

- `skills/next/steps/05-execute.md:5`: "When the report has `checks`, spawn its round all at once: one `reviewer` and one `coverage` per slice, ..." The simplify paragraph goes before it.
- `skills/next/SKILL.md:40-50` `## Driver record` (alphabetical list of sections, each "→ what, written by X, acted on by Y") and `:63` (allowed agent list ending `... \`coverage\`, \`code-reviewer\` or \`runner\``).
- `skills/next/steps/06-review.md:3`: what `review.md` holds, currently "... the open findings in `driver.md` `## Open findings`, the minor findings in `driver.md` `## Minor findings` under their own heading, and the amendments so far ...".
- `README.md:39` (`## Configuration` paragraph naming the optional sections and what `## Code review` and `## Hands-off` do) and `README.md:51` (the **execute** line).

State facts (from `state.ts`; do not restate them in prose): the report's `checks` is `{range, slices, fix_rounds_left}`, present once every task is done; `range` is `checks_from`, and slices come from `git diff --name-only <range>`, so a commit added after a report shows up only in a re-run report. An amendment that reopens a finished execute resets `checks_from` to HEAD and the fix rounds, but `driver.md` sections persist.

Design decisions that reach this task:

- `simplify` runs once per run, not again after a fix round or in an amendment's execute. The presence of `driver.md` `## Simplify` records that it ran.
- It runs only when there is something to simplify: the report's `checks` has slices.
- Its report, verbatim, is the summary kept under `## Simplify` and listed in `review.md` under its own heading so the owner can judge whether it is worth keeping. A `simplify unavailable:` report is kept the same way and never stops the run.
- After it reports, re-run `report` so the round's slices include its commit.

## Guides

none

## Implementation details

`05-execute.md`, insert a paragraph before the round paragraph (`:5`), wording may tighten:

> When the report has `checks` with slices, the config has `## Simplify`, and `driver.md` has no `## Simplify`, first spawn one `simplifier` named the `range`, write its report under `## Simplify`, print it with the step's update, and re-run `report`.

`SKILL.md`:

- `## Driver record`: add, alphabetically after `## Open findings` and before `## Stopped`: `` `## Simplify` → what the `simplifier` did, written by `05-execute.md`, which runs it only while this is absent, acted on by `06-review.md`. ``
- `:63`: allowed agents become `investigator`, `mock`, `planner`, `critic`, `implementer`, `simplifier`, `reviewer`, `coverage`, `code-reviewer` or `runner`.

`06-review.md:3`: after "the minor findings in `driver.md` `## Minor findings` under their own heading", add ", what `simplify` did in `driver.md` `## Simplify` under its own heading".

`README.md`:

- `:39`: add `## Simplify` to the optional sections list after `## Code review`, and a sentence after the `## Code review` one: `` `## Simplify` runs Claude Code's built-in `simplify` skill once before the reviewers in **execute**, an experiment. ``
- `:51`: the execute line becomes, in substance: runs an `implementer` per task, then `simplify` once when `## Simplify` is set, then a `reviewer` and a `coverage` reviewer on every slice ... Minor findings left open, and what `simplify` did, go into `review.md`.
- Use the exact terms the skill files use (`## Simplify`, `simplify`, **execute**, `review.md`). State no mechanics (commit, revert, once-per-run detection) in the README.

## Gotchas

- Do not bump `version` in `.claude-plugin/plugin.json`; it stays 3.3.0, not yet released.
- "Every instruction appears once": do not restate in these files the simplifier's commit, checks or revert behavior; it lives in `agents/simplifier.md`.
- The simplifier runs after the "before the run's first task" runner and the task loop in `05-execute.md:3`; it is not part of that paragraph.
- A fix round's later reports also have `checks` with slices; the `## Simplify` presence check is what keeps it from rerunning, so the section must be written even for `simplify: no changes` and `simplify unavailable:`.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` (state engine unchanged; must stay green).
- Substitute check: walk `05-execute.md` by hand for (a) first `checks` report with slices and `## Simplify` configured → simplifier, `## Simplify` written, report re-run, round; (b) the report after a fix round → no simplifier; (c) an amendment's execute with `## Simplify` already in `driver.md` → no simplifier; (d) config without `## Simplify` → round as before. `grep -n "simplif\|Simplify" skills/next/SKILL.md skills/next/steps/05-execute.md skills/next/steps/06-review.md README.md` finds each wiring point.
