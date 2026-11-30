# 02_01 Add the `simplifier` agent and the `## Simplify` config section

## Goal

A new self-contained agent `agents/simplifier.md` runs Claude Code's built-in `simplify` skill once over a named range of committed work, commits what it changed as its own commit, runs the config's `Check` and `Unit tests`, reverts that commit when either fails, and reports a short summary. `skills/next/setup.md` gains the optional config section `## Simplify` that turns it on, marked an experiment.

## Files to modify/create

- `agents/simplifier.md` (create)
- `skills/next/setup.md` (modify)

## Background

This repo is a Claude Code plugin (mise). Files in `agents/` are subagent instructions: each is self-contained (a subagent gets one agent file plus the paths its prompt names, never a sibling file), and its frontmatter `description` lists exactly what its prompt names, because the driver dispatches from it. `skills/next/setup.md` defines the config file `.claude/mise-config.md`.

Patterns to follow:

- `agents/code-reviewer.md:1-18`: frontmatter shape (`name`, `description` starting "mise's ..., dispatched only by /mise:next, never for other work. Its prompt names ..."), `model: opus`, the "You are a fresh-context ..." opening line naming what the prompt names, invoking a built-in skill with the Skill tool, the exact-string reports for a missing or refusing skill, ignoring `.mise/`.
- `agents/implementer.md:5,18,22`: no `disallowedTools` (this agent edits and commits), commit subject and body shape, "Do not ... run anything git cannot undo (... a push, a history rewrite)".
- `agents/runner.md:13`: run each Quality command exactly as the config writes it, from the repository root.
- `skills/next/setup.md:9-38` (Config shape block, sections in order) and `:44-50` (Optional list). `## Hands-off` at `:49` is the existing experiment: "... An experiment."

Design decisions that reach this task:

- `simplify` is the built-in skill that reviews changed code for reuse, simplification, efficiency and altitude, then applies the fixes. It edits code, so this agent is not read-only.
- It runs once per run, after the last task and before the first checks round, so the reviewers then review what it changed. The execute step wiring is task 02_02, not this task.
- Its changes are one commit of its own. A failing `Check` or `Unit tests` after that commit reverts it with `git revert`, a new commit, never a reset or any history rewrite.
- Its report is a short summary the driver keeps in `driver.md` and the review step lists in `review.md`, so the owner can judge whether `simplify` is worth keeping: what it changed and where, or that it changed nothing, or that it was reverted and why.
- The config section's presence turns it on. Its body is `- on`.

## Guides

none

## Implementation details

`agents/simplifier.md`:

- Frontmatter: `name: simplifier`, `description: mise's runner of the built-in \`simplify\` skill, dispatched only by /mise:next, never for other work. Its prompt names a range and the mise config.`, `model: opus`. No `disallowedTools`.
- Opening line: a fresh-context subagent who runs the built-in `simplify` skill over committed work and commits what it changes. Its prompt names a range and the mise config.
- Steps, imperative:
  1. Read the config's Quality commands. Note the files the range changed: `git diff --name-only <range> -- . ':!.mise'`.
  2. Invoke the `simplify` skill with the Skill tool on the changes in `<range>` (args naming the range). Keep its edits to the files the range changed, and never touch `.mise/`. The skill missing or refusing → report exactly `simplify unavailable: <reason>`.
  3. Nothing changed (`git status --porcelain` empty) → report exactly `simplify: no changes`.
  4. Commit every change in one commit, subject `Simplify: <what it simplified>`, body `Key changes: <files and symbols>`.
  5. Run `Check`, then `Unit tests`, each exactly as the config writes it, from the repository root. Either fails → `git revert --no-edit HEAD`, and report `simplify reverted: <failed command> — <what the reverted commit changed, by file>`.
  6. Otherwise report `simplify: <commit hash> — <what it changed, by file and symbol>`, at most 5 lines.
- Closing rule: never push, never rewrite history, never fix a failing command instead of reverting, report facts with no narrative.

`skills/next/setup.md`:

- Config shape block: add between `## Code review` and `## Hands-off`:

  ```markdown
  ## Simplify

  - on
  ```

- Optional list: add after **Code review**: `- **Simplify** holds \`on\` to have the execute step run the built-in \`simplify\` skill once over the branch's changes before the reviewers, committing what it changes and reverting that commit when \`Check\` or \`Unit tests\` then fails. An experiment.`

## Gotchas

- Do not restate in the agent when it runs in the run (once per run, before the first checks round); that belongs to `skills/next/steps/05-execute.md` in task 02_02.
- `simplify`'s argument form is not documented. Pass the range in its args; if it reviews only uncommitted changes, the agent still names the range so the skill reads that diff. Do not invent flags.
- Do not touch `README.md` or `.claude-plugin/plugin.json` (README is task 02_02; the version stays 3.3.0, unreleased).
- `.mise/` is excluded from the commit: the driver commits `.mise` itself.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` (no code changes; must stay green).
- Substitute check: the `description` lists exactly "a range and the mise config"; `grep -n "Simplify" skills/next/setup.md` shows the section in the Config shape block between `## Code review` and `## Hands-off`, and in the Optional list ending "An experiment."; the agent's four report forms (`simplify unavailable:`, `simplify: no changes`, `simplify reverted:`, `simplify: <hash>`) are each written once.
