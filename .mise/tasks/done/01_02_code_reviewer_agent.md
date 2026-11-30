# 01_02 Add the code-reviewer agent and the `## Code review` config section

## Goal

A new read-only agent `agents/code-reviewer.md` runs Claude Code's built-in `code-review` skill over a range at the effort level the mise config's new optional `## Code review` section holds, and reports in mise's finding format. `skills/next/setup.md` defines that section.

## Files to modify/create

- `agents/code-reviewer.md` (create)
- `skills/next/setup.md` (modify)

## Background

This repo is a Claude Code plugin (mise). Files in `agents/` are subagent instruction files (frontmatter then body), each self-contained: a subagent gets one agent file plus the paths its prompt names. An agent's `description` lists what its prompt names. Pattern to follow: `agents/reviewer.md` (frontmatter `:1-7`, finding format `:27`) and `agents/runner.md` (a short agent that runs something and reports).

The built-in `code-review` skill is invoked with the Skill tool, args `<level> [target] [flags]`. Levels `low|medium|high|xhigh|max|ultra`; `max` and `ultra` are the costliest and run only on explicit request; `--fix` writes to the working tree; `--comment`/`--post` post to a PR. It reports correctness bugs, plus broken CLAUDE.md rules and cleanups.

The mise config is `.claude/mise-config.md`; `skills/next/setup.md` "Config shape" (`:5-45`) defines its sections, in order, with an example block and a Required/Optional list. A later task (01_03) makes the execute step spawn one `code-reviewer` per round when `## Code review` is present; task 01_04 updates the README.

Design decisions that reach this task:

- `## Code review` holds one effort level: `low`, `medium`, `high` or `xhigh`. Absent means the pass never runs. `max` and `ultra` are not accepted.
- The agent runs once per round over the round's whole range, read-only, never with `--fix`.
- Its findings join the lenses' findings in `## Defects`, so it reports exactly in the lenses' format.

## Guides

none

## Implementation details

`agents/code-reviewer.md`:

```
---
name: code-reviewer
description: mise's runner of the built-in `code-review` skill, dispatched only by /mise:next, never for other work. Its prompt names a range and the mise config.
model: opus
disallowedTools: Edit, Write, NotebookEdit
---
```

Body (`# Code reviewer`), imperative:

- Opening line: fresh-context reviewer, reports defects in committed work through the `code-review` skill and fixes none; prompt names a range and the mise config.
- Read the level from the config's `## Code review`. A value other than `low`, `medium`, `high` or `xhigh` → report exactly `code-review skipped: <value>`.
- Invoke the `code-review` skill with args `<level> <range>`. Never pass `--fix`, `--comment`, `--post` or any flag that writes or posts. Ignore the files under `.mise/`.
- The skill missing or refusing the range → report exactly `code-review unavailable: <reason>`.
- Convert each finding to `file:line — <quoted text> — <what is wrong> — <the fix>`, tagged **blocking** for a correctness bug or broken rule that would ship wrong behavior, **minor** for cleanups, quality and simplification. Nothing → exactly `none`. Every blocking finding, then at most 5 minor. Findings only, no narrative.

`skills/next/setup.md`:

- Config shape example: add between `## Skills & guides` and `## Hands-off`:

  ```
  ## Code review

  - high
  ```

- Optional list (`:42-45`): add after **Skills & guides** a bullet: **Code review** holds one effort level, `low`, `medium`, `high` or `xhigh`, at which the execute step runs the built-in `code-review` skill over each round's diff alongside the reviewers.

## Gotchas

- `setup.md` says an existing config loses any section the Config shape does not define, so the section must appear in the Config shape example, in order.
- Do not describe the execute step's merge or fix-round rules here; they live in `skills/next/steps/05-execute.md` (task 01_03).
- Do not add `Skill` to `disallowedTools`; the agent needs it. The agent keeps `Agent` because higher levels of `code-review` spawn subagents.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` (unchanged, must stay green).
- Substitute check: `grep -n "fix" agents/code-reviewer.md` shows `--fix` only in a "never" sentence; `grep -n "Code review" skills/next/setup.md` finds the example and the Optional bullet.
