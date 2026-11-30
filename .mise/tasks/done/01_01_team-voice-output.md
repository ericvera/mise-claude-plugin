# 01_01 Team-voice output, briefs at stops, and the `/clear` line

## Goal

Make everything the mise driver prints to the owner read as a team ("we") reporting to a manager, make every stop a short brief, remove the "Safe to `/clear` now" line from every stop, and end the close step with "This run is done — `/clear` before starting the next one."

## Files to modify/create

- `skills/next/SKILL.md`
- `agents/step.md`
- `skills/next/cleanup.md`
- `skills/next/steps/08-close.md`

## Background

This repository is a Claude Code plugin made of markdown instruction files. `skills/next/SKILL.md` instructs the **driver** (the main session). `agents/step.md` instructs a **step agent**, a subagent the driver spawns for the spec, critic, execute and gate steps. The step agent reads `SKILL.md` and follows some of its sections (`agents/step.md:12`). Its report is printed by the driver (`SKILL.md:72-73`). `skills/next/cleanup.md` is run by the driver for `/mise:next cleanup`. `skills/next/steps/08-close.md` is the last step of a run.

Current state to change:

- `SKILL.md:78` `## Output`: one status line per step, `<step>: <what ran> — <result>`; prints only that line, a question, the review summary, why the run stopped, or the `/clear` line.
- `SKILL.md:72-73` `## Step agent`: handles a status-line report and a `Stop:` report (which prints the `/clear` line).
- `SKILL.md:96-106` `## Stopping`: line 98 says to write "what you print" under `## Stopped`; lines 100-104 hold the `/clear` block; line 106 says "Stops in the start step get neither."
- `agents/step.md:12` item 2 skips Output; `:16` item 6 forbids printing the `/clear` line; `:18-22` the report shapes.
- `cleanup.md:12` prints a status line `cleanup: <what ran> — <result>`; `cleanup.md:14` "End without the `/clear` line."

Design decisions (from `.mise/spec.md`):

- `SKILL.md` `## Output` is the one place the voice is stated. The step agent follows Output too, instead of carrying its own copy.
- After a step: one or two plain sentences, first person plural, covering what we got done, anything that went differently than planned, and what comes next. A step that went as planned with nothing worth noting prints nothing.
- Every stop is a brief: what we have done so far, what we need from you, what happens once you answer. A question set sits inside the brief in the `## Questions` format (numbered, lettered, ending with `Recommend:`), unchanged. The brief is what is written under `## Stopped`. The existing exceptions (goals approval and the review wait's summary write no `## Stopped`) stay.
- The step agent's report is one of: the update Output describes, followed on later lines by anything the step file says to show the owner; exactly `Nothing to note` when Output says the step prints nothing; `Stop:` then the brief it wrote under `## Stopped`, without its `Waits for:` and `Planner:` lines; `No Agent tool`.
- The close line belongs in `08-close.md` as close's last output line, after the cleanup line when there is one, whether or not the push and pull request succeeded (`.mise` is already removed by then, so the run is over).

Follow `/Users/eric/Code/mise-claude-plugin/CLAUDE.md` `## Editing skill files`: every instruction appears once, in the file whose role acts on it; direct, imperative, no framing prose; one term per concept.

## Guides

none

## Implementation details

1. `SKILL.md` `## Output`: replace the paragraph with the voice rule. Suggested text, adjust for concision:
   > Write to the owner as the team building the work, reporting to its manager, in the first person plural. After a step, print one or two plain sentences: what we got done, anything that went differently than planned, and what comes next. A step that went as planned with nothing worth noting prints nothing. Print to the owner only these updates, a question set in the format below, the review summary, a stop's brief, and any line a step file says to print. Never print a recap of a file, a diff or a subagent's report.
2. `SKILL.md` `## Step agent`: replace the status-line bullet with: an update or `Nothing to note`, with any lines after it → print the update and those lines, never the words `Nothing to note`, re-run `report`, and act on `next_action` in the same turn. Change the `Stop:` bullet to: print the brief after `Stop:` and stop (drop "then the `/clear` line").
3. `SKILL.md` `## Stopping`: add the brief definition; change line 98's "write what you print under `## Stopped`" to say the brief is what is written; delete the `/clear` block (lines 100-104 and its lead-in sentence); replace line 106 with "Stops in the start step write no `## Stopped`." Do not change the line 96 list of stops (task 01_02 edits it).
4. `agents/step.md`: item 2 follows Output as well (still skipping Arguments, Load and Route), noting Output gives the shape of its report since it never prints to the owner itself. Item 6 becomes "Never print to or ask the owner." Rewrite the report list to the four shapes above.
5. `cleanup.md:12`: replace the status line with "print an update, by SKILL.md's Output," before any step that may delete this session's directory. Delete line 14.
6. `08-close.md`: append that close's output ends with the line `This run is done — `/clear` before starting the next one.`, after the cleanup line when there is one. Render it as a fenced block like the old `/clear` block so the exact text is unambiguous.

## Gotchas

- The closed list in `## Output` must keep the clause "and any line a step file says to print": without it the list forbids close's end line (item 6), close's cleanup line (`08-close.md:3`) and the goals proposal print (`02-goals.md:8`).
- Do not leave any reference to "status line" or "Safe to `/clear`" in `skills/` or `agents/`.
- `SKILL.md:57` (Route, `Waits for: answer` reprints `## Stopped`) keeps working because the brief is what `## Stopped` holds; no change needed there.
- Do not touch `README.md` or `.claude-plugin/plugin.json`; task 01_03 does.
- Prettier checks markdown. Run `yarn prettier --write` on each file you edit.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` all pass.
- No test covers markdown. Substitute check: `grep -rn "status line\|Safe to \`/clear\`\|/clear\` line" skills agents` prints nothing; `grep -n "This run is done" skills/next/steps/08-close.md` prints one line; `grep -rn "This run is done" skills agents` prints only that line.
