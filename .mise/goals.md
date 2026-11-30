3 things. 1. the message that shows at the end offering  that`/clear` is safe is a bit confusing. Perhaps we can improve the experience. 2. I would like to experiment with a way within mise for bugs where it does not require my approval at any point unless something is really ambiguous. It should go all the way to opening a PR for me. 3. I would like to improve what shows in the main session. Right now it reads like a weird status report. I would like it to be more like updates from a team working on the functionality to a manager. Lets think through what that could look like.

## Investigation

Feature work, nothing to reproduce. Paths are relative to the repository root.

1. The `/clear` line: `skills/next/SKILL.md:100-104`, "Safe to `/clear` now — `/mise:next` picks up from disk." Printed at the end of every stop while a run is in flight, including the goals approval and the review wait. Also referenced at `SKILL.md:73` (step agent's `Stop:`), `SKILL.md:78` (Output), `agents/step.md:16` (step agent never prints it), `skills/next/cleanup.md:14` (cleanup ends without it), `SKILL.md:106` (start-step stops get neither it nor `## Stopped`).
2. Where the run waits for the owner today:
   - The list of stops: `SKILL.md:96` (goals approval, review, the config question, a value only the owner holds, step-file stops).
   - Goals approval: `skills/next/steps/02-goals.md:8` (silence is not approval). Branch question: `steps/01-start.md:4`.
   - Review wait: `steps/06-review.md:3` and `:22`. Gate rebase conflict: `steps/07-gate.md:5`.
   - Fix rounds or repairs running out: `steps/05-execute.md:9`, `steps/07-gate.md:11`.
   - Close already pushes and opens the PR with no further approval (`steps/08-close.md:3`).
3. The state engine conflicts with goal 2: `skills/next/scripts/state.ts:52` lists goals, execute, review and gate as never skipped; `state.ts:206` and `:490-491` enforce it; `state.test.ts:480` and `:496` assert it. A no-approval bug mode needs either a `state.ts` change or a rule that the driver auto-approves goals and auto-ends review.
4. Bug-fix detection already exists: `fix/<slug>` at `steps/01-start.md:4`, and the bug-fix extras in `goals.md` at `steps/02-goals.md:4`.
5. What the main session shows: the Output rule at `SKILL.md:78` allows only the status line `<step>: <what ran> — <result>`, a question, the review summary, why the run stopped, or the `/clear` line, and forbids recaps. The step agent's report uses the same shape (`agents/step.md:18-22`), the driver prints it as is (`SKILL.md:72`), and cleanup has its own form (`cleanup.md:12`). Goal 3 changes all of these together.
6. Hard to undo: changing `state.ts`'s never-skipped set changes the state engine and its tests. Auto-opening PRs without approval adds a push and PR nobody signs off (`08-close.md:3`, `07-gate.md:5` force-push).
7. Repo rules: a change to where the run waits for the owner, or to a step, updates `README.md` in the same run (`README.md:45`, `:48`, `:52`). Any user-visible change bumps `version` in `.claude-plugin/plugin.json:5`, currently 3.1.0.
8. Left open by the description:
   - "Really ambiguous" has no definition. Nearest existing rule: `SKILL.md:96`, "a value only the owner holds".
   - The PR body already comes from `review.md` (`08-close.md:3`).
   - Stop text is persisted under `## Stopped` (`SKILL.md:98`), so reworded stop messages stay consistent with that record.
9. Contradictions: goal 2 ("no approval at any point") conflicts with `02-goals.md:8`, `SKILL.md:96` and `state.ts:52`. Nothing contradicts goals 1 or 3.

## Answers

- Hands-off bug runs are turned on by a config value in `.claude/mise-config.md`, not by an argument or automatically. This is an experiment ("for now").
- A hands-off bug run still stops when: the bug cannot be reproduced, the investigation finds two or more plausible fixes with different behavior, fix rounds run out, a rebase conflict, or the fix is too big to skip spec.
- The `/clear` line is dropped at every stop. After close only, the run ends with: "This run is done — `/clear` before starting the next one."
- Updates in the main session are one or two plain sentences per step, written as a team ("we") reporting to a manager: what got done, anything that went differently than planned, what is next. A step that passed with nothing notable prints nothing. Every stop is a short brief: done so far, what we need from you, what happens after you answer.

## Assumptions

- The hands-off value is a new optional section in `.claude/mise-config.md`, defined in `setup.md`'s Config shape and asked about in setup. The spec names it.
- Hands-off applies only to a run the start step classifies as a bug fix. In it the driver approves goals and ends review itself, and the pull request is where the owner reviews.
- "Really ambiguous" means exactly the stops listed under Answers, plus the existing "a value only the owner holds".
- The new voice covers the driver, the step agent's report and cleanup's output. Questions keep the numbered, lettered format with the `Recommend:` line.
- A brief is what gets persisted under `## Stopped`.
- `README.md` is updated for the new config section and the changed waits, and `version` goes to 3.2.0.

## Proposal

- Issue: the `/clear` line is noise now that step agents keep the driver small, bug fixes wait on approvals they rarely need, and the main session reads like a status log.
- Approach: drop the `/clear` line except one reworded line after close; add a config-enabled hands-off path for bug fixes that runs through to the pull request and stops only on the listed ambiguities; rewrite the output rules as team updates, silent when nothing is notable, with a brief at each stop.
- Skips: none. The work adds a config section and a new run mode and may touch `state.ts`, so spec and critic run.
