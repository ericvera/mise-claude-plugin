# Review

## Tasks

- 01_01 (2bedbdc): the driver's output is team-voice updates, silent when nothing is notable, and every stop is a brief. The "Safe to `/clear`" line is gone, and close ends with "This run is done — `/clear` before starting the next one." Verify: read `## Output`, `## Step agent` and `## Stopping` in `skills/next/SKILL.md`, the report shapes in `agents/step.md`, `skills/next/cleanup.md`, and the last lines of `skills/next/steps/08-close.md`.
- 01_02 (4f9fd7d): new optional config section `## Hands-off` holding `- Bug fixes`. With it set, a bug fix on a `fix/<slug>` branch approves its own goals and ends review itself, running to the pull request. Verify: read the Config shape in `skills/next/setup.md`, `## Driver record` in `SKILL.md`, and `02-goals.md`, `05-execute.md`, `06-review.md` in `skills/next/steps/`.
- 01_03 (1d6797c): `README.md` names `## Hands-off` and the changed waits, and the version is 3.2.0. Verify: read `README.md` `## Configuration` and `## How it works`, and `.claude-plugin/plugin.json`.
- 01_04 (69f6290): for a bug fix, the investigator also reports each plausible fix that behaves differently. Verify: read `agents/investigator.md:14`.

Check and Unit tests passed at the baseline (45/45). The change is instruction files only, so no test exercises it. `skills/next/scripts/state.ts` is unchanged: the driver marks goals and review done itself.

## Open assumptions

- Hands-off applies only to a run on a `fix/<slug>` branch with `## Hands-off` `- Bug fixes` in the config.
- A hands-off run stops when: the bug cannot be reproduced, the investigation finds two or more plausible fixes with different behavior, the fix is too big to skip spec, fix rounds or the gate's repair run out, a rebase conflict, or a value only the owner holds.
- A hands-off run builds no mock, and records under `## Assumptions` when Mock conditions matched.
- The team voice is stated once, in `SKILL.md` `## Output`, and the step agent follows it.
- A brief is what gets written under `## Stopped`.

## Open findings

None blocking. Minor, not fixed:

1. `skills/next/steps/02-goals.md:3` uses "hands-off run" for any eligible bug fix, while `SKILL.md:47` ties the term to `driver.md` `## Hands-off`. So `README.md:45` ("waits at neither goals nor review") and `README.md:3` are false for a fix too big to skip spec.
2. `skills/next/steps/05-execute.md:3`: the hands-off `Hard to undo:` stop names no `Waits for:` line. It defaults to `answer`, nothing in spec handles that reply, and a bare `/mise:next` reprints the brief each time.
3. Cleanup may print nothing before the worktree is deleted, now that a step with nothing notable is silent.
4. `spec.md` lists nothing as hard to undo, though a hands-off run pushes and opens a pull request unattended.

## Amendments

None.
