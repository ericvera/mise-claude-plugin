# 03_02 Resequence the execute step's checks loop

## Goal

The execute step's checks loop costs less. `coverage` and `code-reviewer` run in the first round only, alongside the per-slice `reviewer`. One fix round fixes blocking and minor findings together. A later round runs only when the fix round's list had a blocking defect, and it spawns `reviewer` alone. A fix round that fixed only minor findings is not re-reviewed: execute ends, and what it left unfixed is carried to `driver.md` `## Minor findings`. The rules read `checks.first_round` in place of the prose test "`fix_rounds_left` is below 2".

## Files to modify/create

- `skills/next/steps/05-execute.md` (modify)
- `skills/next/setup.md` (modify)

## Background

This repo is a Claude Code plugin (mise). `skills/next/steps/05-execute.md` is the execute step, followed by a `mise:step` agent as the driver would (`skills/next/SKILL.md`). The driver re-runs `report` after every subagent (`SKILL.md:35`), so each rule reads the latest report's `checks`.

Prior task 03_01 produced `checks.first_round` in `skills/next/scripts/state.ts` `checks()`. It is `true` until a fix round has run in this checks loop, `false` after. An amendment that reopens a finished execute starts a new loop (`first_round` true again, range from HEAD). An amendment while execute is open keeps the loop. `checks` is `{ range, slices, fix_rounds_left, first_round }`.

Current text (`skills/next/steps/05-execute.md`):

- `:5`: the simplifier runs first when `## Simplify` is configured and `driver.md` has none. Then "spawn the round all at once: one `reviewer` and one `coverage` per slice, and one `code-reviewer` named the `range` when the config has `## Code review`", plus the `code-review skipped:`/`unavailable:` handling.
- `:7`: merge and the definition of open. Unchanged.
- `:9`: rule 1 "Nothing open is blocking, and nothing open is minor or `fix_rounds_left` is below 2 → …".
- `:10`: rule 2, the fix round. It ends "Once it reports, replace `## Defects` with the defects it left unfixed, then the next round."
- `:11`: rule 3, no fix round left. Unchanged.

`skills/next/setup.md:52`: "**Code review** holds one effort level … at which the execute step runs the built-in `code-review` skill over each round's diff alongside the reviewers." "each round's diff" is no longer true.

Design decisions that reach this task:

- `simplify` is unchanged and still runs alone first. Its `## Simplify` presence check keeps it from rerunning in later rounds and in an amendment's execute.
- The first round of a checks loop (`first_round` true) spawns, all at once, one `reviewer` and one `coverage` per slice, and one `code-reviewer` named the `range` when configured. A later round spawns one `reviewer` per slice only.
- An amendment's reopened execute counts as a first round, because state.ts resets the fix rounds there. Its first round runs all three reviewers over the amendment's range. This needs no prose: `first_round` already reports it.
- After a fix round, the next round runs only when the `Defects:` list it was handed had a blocking defect. Otherwise execute ends by rule 1: nothing open is blocking and `first_round` is now false, so the unfixed minor ones go to `## Minor findings`.
- The cap of 2 fix rounds, the merge, rule 3 and the `--accept` handling are unchanged.

## Guides

none

## Implementation details

`05-execute.md:5`: replace the round sentence, wording may tighten:

> Then spawn the round all at once: one `reviewer` per slice, and when `first_round` is true also one `coverage` per slice and one `code-reviewer` named the `range` when the config has `## Code review`.

Keep the simplifier clause and the `code-review skipped:`/`unavailable:` sentences as they are.

`05-execute.md:9` (rule 1): replace "`fix_rounds_left` is below 2" with "`first_round` is false". Rest unchanged.

`05-execute.md:10` (rule 2): replace the last sentence with, in substance:

> Once it reports, replace `## Defects` with the defects it left unfixed, then the next round when the list it got had a blocking defect, else the first rule with no round.

`setup.md:52`: drop "over each round's diff", e.g. "… at which the execute step runs the built-in `code-review` skill alongside the reviewers." State no round mechanics there.

## Gotchas

- Walk the rules after editing:
  - (a) First round, nothing open → rule 1, done.
  - (b) First round, only minor → rule 2, fix. The list has no blocking defect, so no round follows. Rule 1 (`first_round` false) carries what is left to `## Minor findings` and marks done, with `--accept` when the fix committed nothing (`checks` has no slices).
  - (c) First round, blocking and minor → fix both. The list had a blocking defect, so the next round spawns `reviewer` alone. Blocking there → fix round 2 → third round `reviewer` alone → blocking left → rule 3 stops. Only minor there → rule 1 carries them.
  - (d) An amendment's execute → `first_round` true → all three reviewers.
- Do not restate in prose what `state.ts` enforces or reports (CLAUDE.md "Editing skill files"). Do not explain how `first_round` is computed or that an amendment resets it.
- README.md stays unchanged. Its execute line names the reviewers without mechanics. Do not bump `version` in `.claude-plugin/plugin.json`, which stays 3.3.0.
- `SKILL.md:66` ("Each slice goes to the subagents `05-execute.md` names") needs no change.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test`. All must pass. This task changes no code.
- Substitute check: walk cases (a)–(d) above against the edited `05-execute.md` by hand. Run `grep -n "fix_rounds_left is below\|below 2\|each round" skills/next/steps/05-execute.md skills/next/setup.md`, which must find nothing. Run `grep -n first_round skills/next/steps/05-execute.md`, which must find the round sentence and rule 1.
