# 01_02 Hands-off bug fixes

## Goal

Add an experimental hands-off mode, turned on by a new optional config section `## Hands-off` holding `- Bug fixes`, in which a bug-fix run approves its own goals and ends review itself, running all the way to the pull request, and stops only when: the bug cannot be reproduced, the investigation finds two or more plausible fixes with different behavior, the fix is too big to skip spec, fix rounds or the gate's repair run out, a rebase conflict, or a value only the owner holds.

## Files to modify/create

- `skills/next/setup.md`
- `skills/next/SKILL.md`
- `skills/next/steps/02-goals.md`
- `skills/next/steps/05-execute.md`
- `skills/next/steps/06-review.md`

## Background

This repository is a Claude Code plugin made of markdown instruction files that drive a workflow with steps start, goals, spec, critic, execute, review, gate, close. The driver (`skills/next/SKILL.md`) runs goals and review itself and hands spec, critic, execute and gate to a step agent. Run state lives in `.mise/` on the branch. `.mise/driver.md` holds `##` sections listed in `SKILL.md` `## Driver record` (lines 40-48), each present only while it holds something; every write is committed (`SKILL.md:37`).

Task 01_01 already rewrote `SKILL.md` `## Output`, `## Step agent` and `## Stopping` so that output is team-voice updates and every stop is a brief (what we have done, what we need from you, what happens once you answer). Use that voice for any new text that is printed. 01_01 did not change the list of stops in `## Stopping` (first paragraph).

Existing pieces this task builds on:

- `skills/next/setup.md:5-40` Config shape: the sections in order and their descriptions; `:46` the interview lists the optional sections by name.
- `skills/next/steps/01-start.md:4`: a bug fix gets branch `fix/<slug>`. A run is a bug fix when its branch is `fix/<slug>`.
- `02-goals.md` items 2-6: questions (including repro steps of a bug the investigator could not reproduce), assumptions, the mock, the proposal and its approval, and skip conditions (spec skipped when the work fits one implementer and touches nothing hard to undo).
- `05-execute.md:3`: a planner's `Hard to undo:` report → `unskip .mise spec` and `unskip .mise critic`. `:9`: no fix round left → stop.
- `06-review.md:3`: writes `review.md`, prints the summary, and the run waits; `:22` `mark .mise review done` when the owner says done.
- `07-gate.md` already stops on a rebase conflict and on a failure with no repair left; `08-close.md` already pushes and opens the pull request from `review.md`. Neither changes.
- `agents/investigator.md:14` today reports, for a bug fix, only whether it reproduced, the root cause and where the regression test belongs. Task 01_04 adds each plausible fix that behaves differently to that report, written under `goals.md` `## Investigation` (`02-goals.md:3`). The goals rule "which fix to take when the investigation finds two or more plausible fixes with different behavior" reads that list; do not edit `agents/investigator.md` here.
- `skills/next/scripts/state.ts:52` forbids skipping goals, execute, review and gate. This task does not change `state.ts`: the driver marks goals and review `done` itself.

Design decisions (from `.mise/spec.md`):

- Config section `## Hands-off`, placed after `## Skills & guides` and before `## Cleanup` in the Config shape example, with one value line `- Bug fixes`. Described as running bug fixes without waiting at the goals approval or review, an experiment.
- New driver record section `## Hands-off`, value `on`, written by `02-goals.md`, acted on by `05-execute.md` and `06-review.md`. It is the run's single record that hands-off applies.
- Goals, when the config's `## Hands-off` has `Bug fixes` and the branch is `fix/<slug>`:
  - Ask only: the repro steps of a bug the investigator could not reproduce; which fix to take when the investigation finds two or more plausible fixes with different behavior; a value only the owner holds. Resolve everything else by inference, recorded under `## Assumptions`.
  - Build no mock; when Mock conditions match, record that under `## Assumptions`.
  - Spec skipped → write `## Proposal`, write `## Hands-off` `on` to `driver.md`, mark the skips and `mark .mise goals done` without asking, and print the proposal as an update.
  - Spec not skipped → stop with a brief that the fix is too big to run hands-off, print the proposal and ask "Approve, or what should change?". On approval the run continues as a normal run, without `## Hands-off`.
- Execute: a planner's `Hard to undo:` report with `## Hands-off` present → also clear `## Hands-off` and stop with a brief: the fix needs a spec, the run goes back to spec, and it will wait for you at review.
- Review: with `## Hands-off` and no owner reply → write `review.md` as usual, `mark .mise review done` without stopping, and print an update saying the pull request is where you review.
- `SKILL.md` `## Stopping` list: the goals approval and the review stage outside a hands-off run, the unrecognized config question in Route, a value only the owner holds, and wherever a step file says to stop.

Follow `/Users/eric/Code/mise-claude-plugin/CLAUDE.md` `## Editing skill files`: every instruction appears once, in the file whose role acts on it; direct, imperative, no framing prose; one term per concept (use "hands-off run" consistently).

## Guides

none

## Implementation details

1. `setup.md`: add `## Hands-off` with `- Bug fixes` to the Config shape example between `## Skills & guides` and `## Cleanup`; add a **Hands-off** bullet to the Optional list in the same order. The interview line already lists optional sections by name, so it needs no edit unless it enumerates them.
2. `SKILL.md` `## Driver record`: add, in alphabetical position with the other bullets, `## Hands-off` → the run is a hands-off run, written by `02-goals.md`, acted on by `05-execute.md` and `06-review.md`. `## Stopping`: rewrite the first sentence's list per the design.
3. `02-goals.md`: add the hands-off rules where each item acts (item 3 for which questions are asked, item 5 for the mock, item 6 for the proposal). Define "hands-off run" once here: the config's `## Hands-off` has `Bug fixes` and the branch is `fix/<slug>`, and the goals step writes `## Hands-off` `on` to `driver.md` only when spec is skipped. Keep the non-hands-off behavior unchanged.
4. `05-execute.md`: extend the `Hard to undo:` sentence per the design.
5. `06-review.md`: add the hands-off branch before the normal wait in line 3.

## Gotchas

- `driver.md` is never written during the start step or while `in_flight` is false (`SKILL.md:42`); the goals step is fine.
- Route's unrecognized-config check (`SKILL.md:52`) reads setup.md's Config shape, so the new section must appear there or Route flags it.
- In a hands-off run a question asked at goals is still a stop; after the answer the run continues hands-off (no approval asked).
- Do not change `state.ts`, `state.test.ts`, `07-gate.md`, `08-close.md`, `README.md` or `plugin.json`.
- Run `yarn prettier --write` on each file you edit.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` all pass (state engine untouched).
- No test covers markdown. Substitute check: `grep -rn "Hands-off\|hands-off" skills` shows the section in setup.md's Config shape and Optional list, the driver record entry and the Stopping list in SKILL.md, and the rules in 02-goals.md, 05-execute.md and 06-review.md, and nowhere else. Read the edited 02-goals.md end to end and confirm a non-hands-off run reads exactly as before.
