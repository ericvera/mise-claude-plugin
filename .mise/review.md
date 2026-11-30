# Review

## Tasks

- 01_01 (2bedbdc): the driver's output is team-voice updates, silent when nothing is notable, and every stop is a brief. The "Safe to `/clear`" line is gone, and close ends with "This run is done — `/clear` before starting the next one." Verify: read `## Output`, `## Step agent` and `## Stopping` in `skills/next/SKILL.md`, the report shapes in `agents/step.md`, `skills/next/cleanup.md`, and the last lines of `skills/next/steps/08-close.md`.
- 01_02 (4f9fd7d): new optional config section `## Hands-off` holding `- Bug fixes`. With it set, a bug fix on a `fix/<slug>` branch approves its own goals and ends review itself, running to the pull request. Verify: read the Config shape in `skills/next/setup.md`, `## Driver record` in `SKILL.md`, and `02-goals.md`, `05-execute.md`, `06-review.md` in `skills/next/steps/`.
- 01_03 (1d6797c): `README.md` names `## Hands-off` and the changed waits, and the version is 3.2.0. Verify: read `README.md` `## Configuration` and `## How it works`, and `.claude-plugin/plugin.json`.
- 01_04 (69f6290): for a bug fix, the investigator also reports each plausible fix that behaves differently. Verify: read `agents/investigator.md:14`.
- 02_01 (521db21): the driver runs the spec step itself; the step agent runs only critic, execute and gate. Verify: read the role line and `## Route` in `skills/next/SKILL.md`, and `README.md:3`.
- 03_01 (95f524c): `mark execute done` refuses when the last fix round or amendment committed nothing outside `.mise`, and `report` no longer returns `amendments`, `tasks.done` or `tasks.remaining`. Verify: `yarn test` (47 pass, two new regression tests), and read the guard in `skills/next/scripts/state.ts`.
- 03_02 (a045e25): `.mise` is committed only at stops, at step boundaries and before the gate's rebase and close. The rule is stated once, in `SKILL.md`. Verify: read `## State` in `SKILL.md`, `agents/step.md`, and the resume wording in `README.md`.
- 03_03 (54b948d): repeated prose cut, the gate's `## Defects` record dropped, the unrecognized-config question dropped. Verify: read `## Route`, `## Subagents` and `## Stopping` in `SKILL.md`, `steps/amendments.md`, `steps/04-critic.md`, `steps/07-gate.md`, and `README.md`.

Check and Unit tests passed at the baseline (45/45) and after the last tasks (47/47). Apart from 03_01, the change is instruction files, which no test exercises. Hands-off needed no `state.ts` change: the driver marks goals and review done itself.

## Open assumptions

- Hands-off applies only to a run on a `fix/<slug>` branch with `## Hands-off` `- Bug fixes` in the config.
- A hands-off run stops when: the bug cannot be reproduced, the investigation finds two or more plausible fixes with different behavior, the fix is too big to skip spec, fix rounds or the gate's repair run out, a rebase conflict, or a value only the owner holds.
- A hands-off run builds no mock, and records under `## Assumptions` when Mock conditions matched.
- The team voice is stated once, in `SKILL.md` `## Output`, and the step agent follows it.
- A brief is what gets written under `## Stopped`.

## Open findings

None blocking. Minor, not fixed:

1. An interrupted gate repair is not resumed: the next gate run fails with no repair left and asks the owner. Accepted by the owner when dropping the gate's `## Defects` record.
2. `spec.md` lists nothing as hard to undo, though a hands-off run pushes and opens a pull request unattended.

## Review fixes

- ee5dd06: an eligible bug fix is now called hands-off eligible in `02-goals.md`, and "hands-off run" means only a run whose `driver.md` has `## Hands-off`. `README.md` limits hands-off runs to a bug fix small enough to skip spec. The hands-off `Hard to undo:` stop in `05-execute.md` writes `Waits for: rerun` and tells the owner to run `/mise:next`. Verify: read `02-goals.md`, `05-execute.md:3`, and `README.md` lines 3, 39 and 45.
- e1477b9, from the owner's code review (7 of 8 findings):
  - `mark execute done` checks for a missing commit only once a fix round is spent, and `mark .mise execute done --accept` closes execute when the owner accepts unfixed defects. An amendment is held open only by its remaining tasks. Verify: `yarn test` (48 pass, two new).
  - Stops in the start step neither commit `.mise` nor write `## Stopped`. Verify: `SKILL.md` `## State` and `## Stopping`.
  - The question limit and the no-mock rule apply only to a hands-off fix, an eligible fix that skips spec. Eligibility reads "Work on a `fix/<slug>` branch". Verify: `02-goals.md`.
  - Unskipping spec in an amendment clears `## Hands-off`. Verify: `steps/amendments.md`.
  - Cleanup always prints its line before deleting the directory. Verify: `cleanup.md`.
  - Beyond the findings: in `05-execute.md` an empty last fix round goes to the accept path instead of closing, and two `README.md` lines say a hands-off run is a fix on a `fix/<slug>` branch.

## Amendments

- 2026-11-30 The driver runs the spec step itself — the spec step only spawns one planner, so a step agent costs far more than the driver context it saves — tasks: 02_01
- 2026-11-30 Six simplifications from an audit: the dead `mark execute done` guard, commits only at stops and step boundaries, unread report fields, repeated prose, the gate's `## Defects` record, the unrecognized-config question — tasks: 03_01, 03_02, 03_03
