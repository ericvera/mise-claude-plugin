# 01_04 Update the README and bump the plugin version

## Goal

`README.md` names the new optional `## Code review` config section and the execute step's new review behavior, and `.claude-plugin/plugin.json` `version` goes from 3.2.0 to 3.3.0.

## Files to modify/create

- `README.md` (modify)
- `.claude-plugin/plugin.json` (modify)

## Background

This repo is a Claude Code plugin (mise). Its `CLAUDE.md` requires: a change that adds a config section updates `README.md` in the same run, using the exact terms the skill files use, stating only those (mechanics stay in `skills/next/steps/`); and any user-visible change bumps `version` in `.claude-plugin/plugin.json`, since installs update by version.

Prior tasks produced:

- `agents/reviewer.md` (correctness lens) and `agents/coverage.md` (coverage lens), one each per slice of the diff (01_01, 01_03).
- `agents/code-reviewer.md` running the built-in `code-review` skill once per round when the config has `## Code review` (01_02, 01_03); `skills/next/setup.md` defines `## Code review` as an optional section holding an effort level.
- Minor findings are now fixed in fix rounds, and those left open when execute ends are listed in `review.md` (01_03).

Lines to change:

- `README.md:39`: optional sections list "`## Mock conditions`, `## Skills & guides`, `## Hands-off` and `## Cleanup` are optional."
- `README.md:51`: "5. **execute** runs an `implementer` per task, then `reviewer`s over the whole diff at once, with fix rounds."
- `.claude-plugin/plugin.json:5`: `"version": "3.2.0"`.

## Guides

none

## Implementation details

- `README.md:39`: list `## Code review` among the optional sections, in setup.md's order (after `## Skills & guides`), and add one sentence: `## Code review` with an effort level also runs Claude Code's built-in `code-review` skill in every round of **execute**.
- `README.md:51`: e.g. "5. **execute** runs an `implementer` per task, then a `reviewer` and a `coverage` reviewer on every slice of the diff at once, plus `code-review` when `## Code review` is set, with fix rounds that fix minor findings too. Minor findings left open go into `review.md`."
- `plugin.json`: `"version": "3.3.0"`.

## Gotchas

- Do not describe merge rules, round limits or the minor-only fix-round rule in the README; those are mechanics.
- `README.md:3` lists what subagents do ("implement, review and critique"); it stays accurate, leave it.
- Prettier checks markdown: keep the table at `README.md:29-35` untouched and run the check.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` (unchanged, must stay green).
- Substitute check: `grep -n "Code review\|coverage" README.md` finds both lines; `grep -n '"version"' .claude-plugin/plugin.json` shows `3.3.0`.
