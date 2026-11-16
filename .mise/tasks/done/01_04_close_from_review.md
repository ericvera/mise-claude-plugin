# 01_04 Close builds the PR description from review.md

## Goal

Make the close step read `.mise/review.md` and `.mise/driver.md` `## Close` before `.mise` is removed: the pull request description comes from `review.md`, and push and pull request happen unless `## Close` says otherwise. A `/clear` before `/mise:next ship` then loses neither the PR content nor an owner's instruction not to open one.

## Files to modify/create

- `skills/next/steps/08-close.md`

## Background

- `skills/next/steps/08-close.md:3` today: "`git rm -r -q .mise` and commit `mise: close`. Then, unless the owner asked for something else, `git push` and open a pull request summarizing the work. A failure there → report the branch and the action you tried." It reads nothing, so after a `/clear` the driver has nothing to summarize from, and once `.mise` is removed `review.md` is gone from the tree.
- `skills/next/steps/06-review.md:3`: `review.md` holds one line per task (what changed and how to verify it), then the open assumptions from `goals.md` and `spec.md`, and the amendments so far, at most 60 lines.
- Task 01_02 defines, in `skills/next/SKILL.md`, the driver record `.mise/driver.md` and its section `## Close`: an owner instruction for close other than `git push` and open a pull request, written when the owner gives it (usually at review). Today that instruction ("unless the owner asked for something else") lives only in the driver's context, so after a `/clear` close could open a PR the owner declined. `## Close` may be absent (no such instruction).
- Design decision (spec.md `## What` and `## Design`, Skill files): before `git rm -r -q .mise`, read `.mise/review.md` and `.mise/driver.md` `## Close`; push and open a pull request unless `## Close` says otherwise; the pull request description summarizes the work from `review.md`, including its open assumptions. These are the only changes to `08-close.md`; it carries no `/clear` text (the `/clear` line is a `SKILL.md` rule from task 01_02).
- The owner-habits list for this run lives in `spec.md` `## Assumptions`, reaches `review.md` as an open assumption, and reaches the PR description through this rule. No plugin file carries the list.
- Repo rules (`CLAUDE.md` "Editing skill files"): each instruction once, in the file whose role acts on it; direct and imperative; one term per concept (`review.md`, close). This changes no config section, step or wait, so `README.md` is not edited (step 8 already says close pushes and opens a pull request unless you asked for something else).

## Guides

none

## Implementation details

1. `08-close.md`: make the first sentence read `.mise/review.md` and `.mise/driver.md` `## Close` before `git rm -r -q .mise`; replace "unless the owner asked for something else" with "unless `## Close` says otherwise" (do that instead); make the pull request "summarizing the work from `review.md`, its open assumptions included". Keep everything else in the file as is.

## Gotchas

- Do not restate `review.md`'s contents or line cap in `08-close.md`; `06-review.md` defines them. Do not define `## Close` or when it is written here; `SKILL.md` does.
- Do not touch `SKILL.md`, other step files or `README.md`.
- Run `yarn prettier --write skills/next/steps/08-close.md` only, never `.`-wide.
- The version bump is in task 01_01; do not bump again.

## Verification

No test covers skill prose. Run `yarn prettier --check .`, `yarn typecheck`, `yarn test` (all must stay green). Substitute check: `grep -n "review.md" skills/next/steps/08-close.md` finds the read placed before `git rm -r -q .mise` and the PR description sourced from it; `grep -n "## Close" skills/next/steps/08-close.md` finds it read before `git rm` and gating the push and pull request; `grep -n "asked for something else" skills/next/steps/08-close.md` finds nothing; `git diff skills/next/steps/08-close.md` shows no other change.
