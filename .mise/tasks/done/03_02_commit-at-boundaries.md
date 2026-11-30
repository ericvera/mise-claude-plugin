# 03_02 Commit `.mise` only at step boundaries, stops and before the gate's rebase

## Goal

The driver commits `.mise` after every `mark`, before every stop, and before the gate's `## Rebase`, instead of after every `mark`, `unskip`, `fix`, `amend`, `critic`, `gate` and `driver.md` write. `README.md`'s resume wording matches: a checkout resumes from the last step boundary or stop.

## Files to modify/create

- `skills/next/SKILL.md`
- `agents/step.md`
- `README.md`

## Background

- mise is a Claude Code plugin made of markdown skill files. `skills/next/SKILL.md` is the driver's instructions. `agents/step.md` is the step agent, which follows SKILL.md's State, Driver record, Subagents, Output, Questions and Stopping sections (`agents/step.md:12`). `skills/next/steps/07-gate.md` `## Rebase` rebases onto the base and force-pushes; `git rebase` needs a clean tree. The driver runs `## Rebase` itself before each gate step agent (`SKILL.md` `## Step agent`, the `step:gate` bullet).
- The current rule, `SKILL.md:37`: "Commit `.mise` after every `mark`, `unskip`, `fix`, `amend`, `critic`, `gate` and `.mise/driver.md` write, clearing a section included, with subject `mise: <what happened>`, so any checkout of the branch resumes the run."
- `agents/step.md:15`: "Before a stop, write and commit `## Stopped` per Stopping." The "and commit" restates the State rule the step agent already follows.
- `README.md:41`: "Work in flight lives in `.mise/` on its branch, committed as it goes so any checkout resumes it."
- `skills/next/steps/08-close.md` (`git rm -r -q .mise`, commit `mise: close`) and `01-start.md` item 3 ("Commit.") keep their own commits. Gate's `mark .mise gate done` is committed by the new rule, so close starts from a clean `.mise`.
- Repo rules (`/Users/eric/Code/mise-claude-plugin/CLAUDE.md`): every instruction appears once, in the file whose role acts on it; direct, imperative, no framing prose; README states only terms. `version` in `.claude-plugin/plugin.json` is already 3.2.0 on this branch and unshipped: do not bump it.

## Guides

none

## Implementation details

1. Replace `SKILL.md:37` with: "Commit `.mise`, when it has changes, with subject `mise: <what happened>`, after every `mark`, before every stop, and before `07-gate.md` `## Rebase`."
2. `agents/step.md:15`: change "Before a stop, write and commit `## Stopped` per Stopping." to "Before a stop, write `## Stopped` per Stopping."
3. `README.md:41`: change "committed as it goes so any checkout resumes it" to say it is committed at the end of each step and at each stop, so a checkout resumes from the last of those. Keep the rest of the paragraph.
4. `grep -rn "ommit" skills agents README.md` and confirm no other line restates when `.mise` is committed (the start step's and close step's own commits, the implementer's task commits, setup's commit, cleanup's clean-tree check and `06-review.md`'s common-oversights commit stay).
5. Run `yarn prettier --write skills/next/SKILL.md agents/step.md README.md`.

## Gotchas

- `SKILL.md` `## Step agent`'s "`## Stopped` is already written and committed" stays true and stays.
- Do not add rationale about rebase needing a clean tree.
- Leave the other SKILL.md lines a sibling task edits (the Route config paragraph, `## Stopping`, `## Driver record`'s `## Defects` line, the State "Re-run it after…" line) unchanged here.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` pass (no test covers prose).
- Substitute check: `grep -n "Commit \`.mise\`" skills/next/SKILL.md` shows the one new rule; `grep -rn "unskip\`, \`fix\`" skills agents` finds nothing; `grep -n "committed as it goes" README.md` finds nothing.
