# Spec: owner experience — the `/clear` line, hands-off bug fixes, team-voice updates

## What

1. The line "Safe to `/clear` now — `/mise:next` picks up from disk." is gone from every stop. Only close ends the run with: "This run is done — `/clear` before starting the next one."
2. An experimental hands-off mode for bug fixes, turned on by a new optional config section `## Hands-off`. In a hands-off run the driver approves goals and ends review itself, and the run goes all the way to the pull request. It still stops when: the bug cannot be reproduced, the investigation finds two or more plausible fixes with different behavior, the fix is too big to skip spec, fix rounds run out (execute, and the gate's repair), a rebase conflict, or a value only the owner holds.
3. The main session reads as a team ("we") reporting to a manager. After a step: one or two plain sentences, covering what got done, anything that went differently than planned, and what is next. A step that went as planned with nothing worth noting prints nothing. Every stop is a short brief: what is done so far, what we need from you, and what happens once you answer. Questions keep the numbered, lettered format with the `Recommend:` line. The brief is what gets persisted under `## Stopped`.
4. `README.md` names the new config section and the changed waits. `version` in `.claude-plugin/plugin.json` goes from 3.1.0 to 3.2.0.

## Design

### Output voice (goal 3) and the `/clear` line (goal 1)

- `skills/next/SKILL.md` `## Output` is rewritten as the one place for the voice: updates after a step, silence when nothing is notable, and the closed list of what reaches the owner (updates, a question set, the review summary, a stop's brief, and any line a step file says to print). The `<step>: <what ran> — <result>` status line is removed everywhere.
- `## Stopping` defines the brief (done so far, what we need from you, what happens after you answer, any question set inside it in the Questions format) and says the brief is what is written under `## Stopped`. The existing exceptions (goals approval, the review wait's summary) stay.
- The `/clear` block at `SKILL.md:100-104` is deleted, with its references at `SKILL.md:73`, `:78`, `:106`, `agents/step.md:16` and `skills/next/cleanup.md:14`. `SKILL.md:106` ("Stops in the start step get neither") becomes "Stops in the start step write no `## Stopped`."
- The close line lives in `skills/next/steps/08-close.md`, the file whose role acts on it, as close's last output line, after the cleanup line when there is one.
- `agents/step.md` stops carrying its own report shape for updates. Its item 2 adds `Output` to the SKILL.md sections it follows (it already reads SKILL.md), so the voice is stated once. Its report becomes one of: the update Output describes, followed by anything the step file says to show the owner; exactly `Nothing to note` when Output says the step prints nothing; `Stop:` then the brief; `No Agent tool`.
- `SKILL.md` `## Step agent` handles the new report: an update or `Nothing to note`, with any lines after it → print the update and the lines (never the words `Nothing to note`), re-run `report`, act on `next_action` in the same turn. `Stop:` → print the brief and stop.
- `skills/next/cleanup.md` prints an update per SKILL.md's Output, not a status line, before any step that may delete the session's directory.

### Hands-off bug fixes (goal 2)

- Config: new optional section `## Hands-off`, after `## Skills & guides` and before `## Cleanup` in setup.md's Config shape, with one possible value line `- Bug fixes`. Described in setup.md as: runs bug fixes without waiting at the goals approval or review, an experiment. Setup's interview lists it with the other optional sections. Route's unrecognized-config check reads Config shape, so it accepts the section with no further change.
- A run is a bug fix when its branch is `fix/<slug>` (the start step already names bug fixes that way). Nothing in the start step changes.
- New driver record section `## Hands-off` in `.mise/driver.md`, value `on`, listed in `SKILL.md` `## Driver record`: "written by `02-goals.md`, acted on by `05-execute.md` and `06-review.md`." It is the run's one record that hands-off applies, so later invocations and step agents read it instead of re-deriving it. It goes away with `.mise` at close.
- `02-goals.md`, when the config's `## Hands-off` has `Bug fixes` and the branch is `fix/<slug>`:
  - Item 2/3: ask only (a) the repro steps of a bug the investigator could not reproduce, (b) which fix to take when the investigation finds two or more plausible fixes with different behavior, (c) a value only the owner holds. Everything else the owner would have been asked is resolved by inference and recorded under `## Assumptions`.
  - Item 5: no mock is built. Record that under `## Assumptions` when the Mock conditions match.
  - Item 6: answer the skip conditions. Spec skipped → write `## Proposal` as usual, write `## Hands-off` `on` to `driver.md`, `mark` the skips and `mark .mise goals done` without asking, and print the proposal as an update. Spec not skipped (too big for hands-off) → stop with a brief saying the fix is too big to run hands-off, print the proposal and ask "Approve, or what should change?"; on approval the run continues as a normal run, without `## Hands-off`.
- `05-execute.md`: a planner's `Hard to undo:` report with `## Hands-off` present → also clear `## Hands-off` (commit) and stop with a brief: the fix needs a spec, the run goes back to spec and will wait for you at review. The other existing stops (runner failure, `Task failed:`, no fix round left) are unchanged and already stop in a hands-off run.
- `06-review.md`: with `## Hands-off` in `driver.md` and no owner reply → write `review.md` as usual, `mark .mise review done` without stopping, and print an update that the pull request is where you review. The gate and close run unchanged: the gate's rebase conflict and its spent repair already stop, and close already pushes and opens the pull request from `review.md`.
- `SKILL.md` `## Stopping`'s list becomes: the goals approval and the review stage outside a hands-off run, the unrecognized config question, a value only the owner holds, and wherever a step file says to stop.
- `agents/investigator.md`: for a bug fix, it also reports each plausible fix that behaves differently from the others, so goals can detect two or more plausible fixes with different behavior and ask which to take. The driver never investigates, so this report is the only source of that stop.
- `state.ts` is not changed. The driver marks goals and review `done` itself, so the never-skipped rule at `state.ts:52` holds as is.

### Docs and version

- `README.md`: `## Configuration` lists `## Hands-off` among the optional sections. `## How it works`'s wait sentence (line 45) says a hands-off bug fix waits at neither goals nor review and runs to the pull request, stopping only when it needs you. Terms only; no mechanics.
- `.claude-plugin/plugin.json` `version` → `3.2.0`.

## Hard-to-undo

none

## Task index

| Task file                    | What it does                                                                  | Files touched                                                                                                         |
| ---------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `01_01_team-voice-output.md` | Team-voice updates and briefs, drops the `/clear` line, adds close's end line | `skills/next/SKILL.md`, `agents/step.md`, `skills/next/cleanup.md`, `skills/next/steps/08-close.md`                   |
| `01_02_hands-off-bug-fixes.md` | Adds the `## Hands-off` config section and the hands-off bug-fix run          | `skills/next/setup.md`, `skills/next/SKILL.md`, `skills/next/steps/02-goals.md`, `skills/next/steps/05-execute.md`, `skills/next/steps/06-review.md` |
| `01_03_readme-and-version.md` | Updates `README.md` for the new section and waits, bumps version to 3.2.0     | `README.md`, `.claude-plugin/plugin.json`                                                                             |
| `01_04_investigator-plausible-fixes.md` | Has the investigator report each plausible fix with different behavior for a bug fix | `agents/investigator.md` |
| `02_01_driver-runs-spec.md` | The driver runs the spec step itself; only critic, execute and gate go to a step agent | `skills/next/SKILL.md`, `README.md` |
| `03_01_state-guard-and-report-fields.md` | `mark execute done` refuses a fix round or amendment with no commit outside `.mise`; `report` drops `amendments`, `tasks.done`, `tasks.remaining` | `skills/next/scripts/state.ts` |
| `03_02_commit-at-boundaries.md` | Commit `.mise` only after `mark`, before stops and before the gate's rebase; README resume wording | `skills/next/SKILL.md`, `agents/step.md`, `README.md` |
| `03_03_cut-repeated-prose.md` | Cuts repeated prose, the gate's `## Defects` record and the unrecognized-config question | `skills/next/SKILL.md`, `skills/next/steps/amendments.md`, `skills/next/steps/04-critic.md`, `skills/next/steps/07-gate.md`, `README.md` |

## Amendments

- 2026-11-30 The driver runs the spec step itself; the step agent runs only critic, execute and gate — the spec step only spawns one planner, so a step agent costs far more than the driver context it saves — tasks: 02_01
- 2026-11-30 Simplifications: fix the dead `mark execute done` guard in `state.ts`; commit `.mise` only at stops and step boundaries; drop the unread report fields `amendments`, `tasks.done`, `tasks.remaining`; cut repeated prose; drop the gate's `## Defects` record; drop the unrecognized-config question — an audit found each costs more per run than the quality it protects — tasks: 03_*
