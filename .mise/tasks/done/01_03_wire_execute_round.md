# 01_03 Run both lenses and the optional code-review pass each round, fix minor findings, carry open ones to review

## Goal

The execute step's checks round spawns a `reviewer` and a `coverage` per slice plus, when configured, one `code-reviewer` over the range; merges all findings, blocking and minor, into `## Defects`; lets a minor-only round trigger only the loop's first fix round; and carries minor findings left open into `driver.md` `## Minor findings`, which the review step lists in `review.md`.

## Files to modify/create

- `skills/next/steps/05-execute.md` (modify)
- `skills/next/SKILL.md` (modify)
- `skills/next/steps/06-review.md` (modify)

## Background

This repo is a Claude Code plugin (mise). `skills/next/SKILL.md` is the driver's instructions; `skills/next/steps/*.md` are step files a step agent follows; `skills/next/scripts/state.ts` is the state engine (not changed here).

Prior tasks produced:

- `agents/reviewer.md` (01_01): correctness lens. `agents/coverage.md` (01_01): coverage lens, agent `coverage`, same prompt names as `reviewer` (range, `files N–M` slice, `goals.md`, `spec.md`, `tasks/done/`, config).
- `agents/code-reviewer.md` (01_02): prompt names a range and the mise config; reports findings, `none`, `code-review skipped: <value>` or `code-review unavailable: <reason>`.
- `skills/next/setup.md` (01_02): optional config section `## Code review` holding an effort level.

All reviewers report `file:line — quote — problem — fix`, tagged **blocking** or **minor**.

Current text to change:

- `skills/next/steps/05-execute.md:5-9`: the round paragraph and its three bullets (spawn one `reviewer` per slice; done when no blocking finding and no unfixed defect; fix round with blocking findings while `fix_rounds_left` above 0; stop when none left).
- `skills/next/SKILL.md:40-49` `## Driver record` (sections list) and `:62` (allowed agent list `investigator`, `mock`, `planner`, `critic`, `implementer`, `reviewer` or `runner`).
- `skills/next/steps/06-review.md:3`: what `review.md` holds.

State facts (from `state.ts`, do not restate them in prose): the report's `checks` is `{range, slices, fix_rounds_left}`; the cap is 2, so `fix_rounds_left` is 2 until the loop's first `fix .mise`; an amendment that reopens execute resets it to 2; `mark .mise execute done` fails after a fix round that committed nothing outside `.mise` unless `--accept` is passed.

Design decisions that reach this task:

- Minor findings are fixed, not dropped. They join `## Defects` with the blocking ones and go to the implementer.
- A round with only minor findings (and no unfixed blocking defect) triggers a fix round only when none has run yet (`fix_rounds_left` at 2). Afterwards a fix round runs only for a blocking finding or an unfixed blocking defect.
- Duplicates across reviewers (same `file:line`, same problem) are kept once, blocking winning over minor.
- Minor findings and unfixed minor defects open when execute ends or stops go into `driver.md` `## Minor findings`, added to (not replaced), so an amendment's execute keeps earlier ones. They never stop the run.
- `code-review` runs once per round over the whole range, only when the config has `## Code review`.

## Guides

none

## Implementation details

`05-execute.md`, replace `:5-9` with (wording may tighten, rules must hold):

- When the report has `checks` with slices, spawn its round all at once: one `reviewer` and one `coverage` per slice, and one `code-reviewer` named the `range` when the config has `## Code review`. With no slices, spawn nothing. A `code-review skipped:` or `code-review unavailable:` report counts as `none`; print its line with the step's update.
- Merge every finding, keeping a finding the same `file:line` and problem once, as blocking when either is. "Open" below means the merged findings plus the defects the last fix round left unfixed.
- Bullets, first match wins:
  - Nothing open blocking, and nothing open minor or `fix_rounds_left` below 2 → add the open minor ones to `## Minor findings`, clear `## Defects`, then `mark .mise execute done`, with `--accept` when the report's `checks` has no slices after a fix round.
  - `fix_rounds_left` above 0 → replace `## Defects` with everything open, each with its tag, then `fix .mise`, then one implementer with that list as `Defects:` (and `Fix scope:`). Once it reports, replace `## Defects` with what it left unfixed, then the next round.
  - No fix round left → add the open minor ones to `## Minor findings`, replace `## Defects` with the open blocking ones, then stop, surfacing them. Handle the owner's reply as review feedback, by `06-review.md`, and once they accept what is left, clear `## Defects` and `mark .mise execute done --accept`.

`SKILL.md`:

- `## Driver record`: add, alphabetically between `## Hands-off` and `## Open findings`: `` `## Minor findings` → minor findings the execute step ended with, added to by `05-execute.md`, acted on by `06-review.md`. ``
- `:62`: allowed agents become `investigator`, `mock`, `planner`, `critic`, `implementer`, `reviewer`, `coverage`, `code-reviewer` or `runner`.
- `:64` stays: the `code-reviewer` is named in `05-execute.md` with the range alone and its description lists that.

`06-review.md:3`: in the list of what `review.md` holds, after "the open findings in `driver.md` `## Open findings`", add "the minor findings in `driver.md` `## Minor findings` under their own heading".

## Gotchas

- "Every instruction appears once": do not restate the finding format, lens scopes, or the code-review level rules here; they live in the agent files. Do not restate the cap or state.ts checks beyond naming `fix_rounds_left` values.
- The `--accept` case: after a minor-only fix round whose implementer committed nothing, the next report's `checks` has no slices, nothing spawns, unfixed minor defects remain, and a plain `mark` would fail.
- `README.md` is updated by task 01_04, not here.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` (state engine unchanged; must stay green).
- Substitute check: walk the bullets by hand for (a) only minor findings with `fix_rounds_left` 2 → fix round; (b) only minor with `fix_rounds_left` 1 → done, minors in `## Minor findings`; (c) a blocking finding with `fix_rounds_left` 0 → stop; (d) no slices after a fix round with unfixed minor defects → done with `--accept`. `grep -n "coverage\|code-reviewer\|Minor findings" skills/next/SKILL.md skills/next/steps/05-execute.md skills/next/steps/06-review.md` finds each wiring point.
