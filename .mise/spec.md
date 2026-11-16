# Spec

## What

- Every piece of run state the driver now holds only in its context is on disk, so `/clear` is safe at any owner wait and the next `/mise:next` resumes with nothing lost:
  - critic round count, and each round's blocking findings with fixed/declined;
  - reviewer blocking findings and unfixed defects awaiting a fix round, including at the no-fix-round-left stop;
  - gate repair count, and which gate commands passed at the current HEAD;
  - a planner's `Questions:`, and why the run stopped at any stop other than the goals approval and the review wait.
- The driver ends every stop, and the run's last output after close, with one line telling the owner `/clear` is safe.
- The `runner` agent runs on `sonnet` and starts without CLAUDE.md (`omitClaudeMd: true`).
- Agents that never need MCP tools (critic, planner, reviewer) withhold them.
- `version` in `.claude-plugin/plugin.json` goes 3.0.2 → 3.1.0.
- Out of tasks: the owner-habits list for reducing token usage is written by the driver into the review summary and the PR description (goals.md `## Assumptions`). No plugin file carries it.

## Design

### State engine (`skills/next/scripts/state.ts`), `.workflow-state` version 4

New fields, all required (strict schema as today):

- `critic_rounds: number`, integer 0..5 (`CRITIC_ROUNDS = 5`).
- `gate_repairs: number`, integer 0..1 (`GATE_REPAIRS = 1`).
- `gate_passed: { head: string; commands: string[] } | null`. `head` matches `SHA`; `commands` is an array of non-empty strings with no duplicates.

`version` is `4`. A version-3 file fails as `unsupported version 3`, the existing broken-file error. No migration.

New commands:

- `critic <dir>` spends a critic round. Fails when `steps.critic` is not `null` (`critic is not open`) or when 5 rounds are spent (`all 5 critic rounds are spent`). Prints `{ critic_rounds_left }`.
- `gate <dir> pass <name>...` records gate commands that passed at the current HEAD. When `gate_passed` is null or its `head` is not HEAD, it is replaced with `{ head: HEAD, commands: [names] }`; otherwise the names are unioned in. Needs at least one name. Prints the report's `gate` object.
- `gate <dir> repair` spends the gate repair. Fails `the gate repair is spent` when `gate_repairs` is 1. Prints the report's `gate` object.
- Both `gate` forms fail `gate is not open` unless `steps.gate` is `null`.

Resets:

- `amend --critic` sets `critic_rounds` to 0 (the amendment's critic pass is fresh). `unskip critic` also sets it to 0.
- `reopen()` (used by `amend` and by `report`'s auto-reopen) sets `gate_repairs` to 0. `gate_passed` needs no reset: it only counts at its own HEAD.

`report` gains two keys, null except at their step, as `checks` is:

- `critic: { rounds_left }` when `next_action` is `step:critic`.
- `gate: { repairs_left, passed }` when `next_action` is `step:gate`. `passed` is `gate_passed.commands` when `gate_passed.head` is HEAD, else `[]`.

Gate command names are the names the runner prompt used: `Check`, `Unit tests`, or a Skills & guides entry's name.

### Driver record, `.mise/driver.md`

A new artifact the driver alone writes and reads. Sections, each present only while it holds something:

- `## Critic` — one line per blocking finding of every round so far: `<round> — <finding> — fixed|declined`. Written by `04-critic.md`; cleared on `amend --critic`.
- `## Defects` — the blocking findings and unfixed defects waiting for the next implementer, and the runner's failure report awaiting the gate repair. Written by `05-execute.md` and `07-gate.md` before the spawn that consumes them; cleared once they are fixed or the owner accepts them.
- `## Stopped` — at any stop other than the goals approval (`goals.md` `## Proposal` holds it) and the review wait (`review.md` holds it): the text printed to the owner. Defined in `SKILL.md`. On the owner's reply the driver reads `driver.md` first and clears `## Stopped` once the reply is handled.

A planner's `Questions:` go to `goals.md` `## Open questions` before they are asked, as the goals step already does for its own questions.

`driver.md` lives in `.mise/`, so it is committed with every `.mise` commit and removed by close's `git rm -r .mise`. `CLAUDE.md`'s artifact list gains `driver.md`.

### Skill files

- `SKILL.md`: commit `.mise` after `critic` and `gate` too; re-run `report` after them; Output allows the `/clear` line; Stopping adds the `/clear` line and `## Stopped`; Subagents sends planner `Questions:` through `goals.md` `## Open questions`. The `/clear` line is exactly: `` Safe to `/clear` now — `/mise:next` picks up from disk. ``
- `04-critic.md`: `critic .mise` before each round; `## Critic` in `driver.md`; the stop on `rounds_left` 0 replaces the prose cap (state.ts enforces it).
- `05-execute.md`: `## Defects` before each fix-round implementer and at the no-fix-round-left stop.
- `07-gate.md`: leave out the report's `gate.passed`; `gate .mise pass` after the runner; `## Defects` and `gate .mise repair` before the repair; a failure with `repairs_left` 0 stops.
- The steps whose stop text appears in `02-goals.md`, `06-review.md` and `08-close.md` stay unchanged: the `/clear` line is one rule in `SKILL.md`.

### Agents

- `agents/runner.md`: `model: sonnet`, `omitClaudeMd: true`. Its prompt already names the mise config, which holds every command it runs.
- `agents/critic.md`, `agents/planner.md`, `agents/reviewer.md`: `disallowedTools` gains `mcp__*` (planner gains a `disallowedTools: mcp__*` line). `mcpServers` is ignored for plugin subagents (Claude Code docs, sub-agents, "Plugin subagent restrictions"), so `disallowedTools` is the mechanism. Implementer, investigator, mock and runner keep MCP: they run Skills & guides entries or repro steps that may use it.
- Other agents keep `model: opus`.

### Docs and version

- `README.md:3` no longer says Opus runs the quality commands: Opus subagents read, plan, mock, implement, review and critique, and a Sonnet subagent runs the quality commands.
- `plugin.json` and `marketplace.json` descriptions say "Opus subagents that implement and review", which stays true, so they are left as is.
- `version` 3.0.2 → 3.1.0.

Nothing is removed.

## Hard-to-undo

- `.workflow-state` schema v3 → v4 with no migration: after the update, any run in flight on a v3 state file (another branch, another checkout) fails `report` with `unsupported version 3` until it is finished on 3.0.2 or its `.mise` is deleted. Accepted in goals.md `## Decisions` 3. This run itself uses the installed 3.0.2 plugin, so it is unaffected unless the driver is loaded from this checkout with `--plugin-dir`.
- Public plugin behavior ships to installed users via the version bump to 3.1.0.

## Task index

| Task | What | Files |
| --- | --- | --- |
| `01_01_state_v4.md` | State engine v4: new fields, `critic` and `gate` commands, `report` keys, resets, tests, version bump | `skills/next/scripts/state.ts`, `skills/next/scripts/state.test.ts`, `.claude-plugin/plugin.json` |
| `01_02_driver_record.md` | Skill files use the engine's new commands and `driver.md`, and print the `/clear` line | `skills/next/SKILL.md`, `skills/next/steps/04-critic.md`, `skills/next/steps/05-execute.md`, `skills/next/steps/07-gate.md`, `CLAUDE.md` |
| `01_03_agent_startup.md` | Runner on sonnet without CLAUDE.md; critic, planner, reviewer withhold MCP; README wording | `agents/runner.md`, `agents/critic.md`, `agents/planner.md`, `agents/reviewer.md`, `README.md` |
