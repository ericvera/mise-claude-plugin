# Spec

## What

- Every piece of run state the driver now holds only in its context is on disk, so `/clear` is safe at any owner wait and the next `/mise:next` resumes with nothing lost:
  - critic round count, and each round's blocking findings with accepted/fixed/declined, and the final round's unaddressed ones;
  - reviewer blocking findings and unfixed defects awaiting a fix round, including at the no-fix-round-left stop;
  - gate repair count, and which gate commands passed at the current work head (the last commit outside `.mise`);
  - an owner instruction for close other than push and open a pull request;
  - a planner's `Questions:` and the prompt to re-spawn it with, and why the run stopped at any stop other than the start step's, the goals approval and the review wait's summary, including the review step's own offers and objections.
- A bare `/mise:next` after `/clear` never redoes work the owner has not answered: it re-asks a pending stop, and re-spawns a planner on accepted critic findings before spending a new critic round.
- Close builds the pull request description from `review.md`, and follows `driver.md` `## Close`, both read before `.mise` is removed, so a `/clear` before `/mise:next ship` loses nothing from either.
- Blocking findings from the critic's last round (`rounds_left` 0) are put to the owner, not dropped.
- The driver ends every stop while a run is in flight, except the start step's, and the run's last output after close, with one line telling the owner `/clear` is safe, printed after any last line a step file mandates.
- The `runner` agent runs on `sonnet` and starts without CLAUDE.md (`omitClaudeMd: true`).
- The critic, which never needs MCP tools, withholds them.
- `version` in `.claude-plugin/plugin.json` goes 3.0.2 → 3.1.0.
- Out of tasks: the owner-habits list for reducing token usage is on disk in this spec's `## Assumptions`, which the driver copies into `review.md` with the other open assumptions (`06-review.md`), and from there into the PR description. No plugin file carries it.

## Design

### State engine (`skills/next/scripts/state.ts`), `.workflow-state` version 4

New fields, all required (strict schema as today):

- `critic_rounds: number`, integer 0..5 (`CRITIC_ROUNDS = 5`).
- `gate_repairs: number`, integer 0..1 (`GATE_REPAIRS = 1`).
- `gate_passed: { head: string; commands: string[] } | null`. `head` matches `SHA`; `commands` is an array of non-empty strings with no duplicates.

The work head is `git log -1 --format=%H -- . ':!.mise'`, the last commit that touches anything outside `.mise`. `gate_passed` is keyed on it, not on HEAD, because the driver commits `.mise` after every `gate` command and `driver.md` write; those commits move HEAD without changing what the gate checked. A rebase onto a moved base or any commit outside `.mise` changes the work head. The work head is empty when no commit touches anything outside `.mise`.

`version` is `4`. A version-3 file fails as `unsupported version 3`, the existing broken-file error. No migration.

New commands:

- `critic <dir>` spends a critic round. Fails `critic is not open` unless `next_action` is `step:critic`, and `all 5 critic rounds are spent` when 5 are spent. Prints `{ rounds_left }`, the rounds left after this one.
- `gate <dir> pass <name>...` records gate commands that passed at the current work head. When `gate_passed` is null or its `head` is not the work head, it is replaced with `{ head: <work head>, commands: [names] }`; otherwise the names are unioned in. Needs at least one name. Fails `no commit outside .mise to record the gate at` when the work head is empty. Prints the report's `gate` object.
- `gate <dir> repair` spends the gate repair. Fails `the gate repair is spent` when `gate_repairs` is 1. Prints the report's `gate` object.
- Both `gate` forms fail `gate is not open` unless `next_action` is `step:gate`.

`next_action` here is `nextAction(state, taskProgress(dir, state).remaining)`, the value `report` would print.

Resets:

- `amend --critic` sets `critic_rounds` to 0 (the amendment's critic pass is fresh). `unskip critic` also sets it to 0.
- `reopen()` (used by `amend` and by `report`'s auto-reopen) sets `gate_repairs` to 0. `gate_passed` needs no reset: it only counts at its own work head.

`report` gains two keys, null except at their step, as `checks` is:

- `critic: { rounds_left }` when `next_action` is `step:critic`.
- `gate: { repairs_left, passed }` when `next_action` is `step:gate`. `passed` is `gate_passed.commands` when `gate_passed.head` is the work head, else `[]` (including when the work head is empty).

Gate command names are the names the runner prompt used: `Check`, `Unit tests`, or a Skills & guides entry's name.

### Driver record, `.mise/driver.md`

A new artifact the driver alone writes and reads. Sections, each present only while it holds something:

- `## Critic` — one line per blocking finding of every round so far: `<round> — <finding> — accepted|fixed|declined|unaddressed`. Written by `04-critic.md` before the planner is spawned: each finding the driver accepts is `accepted`, each it declines `declined`. The planner's `Findings:` are the `accepted` lines, so a planner re-spawned after `Questions:` (possibly after `/clear`) gets the same `Findings:` from disk. Once that planner reports without `Questions:`, its `accepted` lines become `fixed`. The round whose `critic .mise` printed `rounds_left` 0 is the last: its blocking findings not already in `## Critic` are written `unaddressed`, printed to the owner, and the run stops (`## Stopped`, `Waits for: answer`). The owner's reply marks each `unaddressed` line `accepted` or `declined`; the entry rules below then send the `accepted` ones to a planner with no further round and mark the critic done. On entry to `04-critic.md`, in this order:
  1. The report's `critic.rounds_left` is 5 (no round of this critic pass spent yet: a fresh run, `amend --critic` or `unskip critic`) → clear `## Critic`. The driver keys the clear on disk state, not on an `amend` it may not have seen since a `/clear`.
  2. `## Critic` has `accepted` lines → spawn the planner with them as `Findings:` before any new round. This is the bare `/mise:next` after `/clear` while a planner's `Questions:` were pending: the spec is unfixed and a new round would be spent on it. (A pending `## Stopped` is re-asked first, by the bare-invocation rule below; this rule runs once it is answered.)
  3. `critic.rounds_left` is 0 and `## Critic` has no `unaddressed` line → `mark .mise critic done`.
  4. Otherwise run the next round.
- `## Defects` — the blocking findings and unfixed defects waiting for the next implementer, and the runner's failure report awaiting the gate repair. Each writer replaces the whole section, never appends. Written by `05-execute.md` before each fix-round implementer and `07-gate.md` before the repair implementer. At the no-fix-round-left stop, `05-execute.md` replaces it with the latest checks round's blocking findings and the last fix round's unfixed defects. `05-execute.md` clears it at `mark .mise execute done`; `07-gate.md` clears it as soon as the repair implementer reports, so a gate failure never reaches a later fix round. A second gate failure goes to `## Stopped`, not `## Defects`.
- `## Close` — an owner instruction for close other than `git push` and open a pull request (`08-close.md`), written when the owner gives it, usually at review. One given in the start step's description is written at the goals step, since `driver.md` is never written during the start step. Never cleared; close reads it before `git rm -r -q .mise`.
- `## Stopped` — at any stop while a run is in flight (`report` gave `in_flight` true) other than the start step's (`01-start.md`'s branch question, or a stop after its `report .mise --write` and before its commit), the goals approval (`goals.md` `## Proposal` holds it) and the review wait's summary (the lines `06-review.md:3` prints; `review.md` holds them): the text printed to the owner, under a first line `Waits for: answer` or `Waits for: rerun`. `rerun` is a stop that asks the owner to act outside the run and then run `/mise:next` (the gate's rebase conflict and failed push, a failed baseline runner, a relayed `Task failed:` or `{error}`); `answer` is every other stop. Every other stop in the review step is covered, since `review.md` does not hold it: the voided-item re-plan offer (`06-review.md:12`), the common-oversights offer (`06-review.md:14`), a stated objection (`06-review.md:22`), and the same offers when execute's or gate's stop is handled as review feedback. Defined in `SKILL.md`.
  - When the stop is a planner's `Questions:`, `## Stopped` ends with a line `Planner: <prompt>` that is not printed: `Amendment: <text>`, `Single task: <id>`, `Findings:` (the `accepted` lines in `## Critic`), or `none` (the spec planner). On the reply the driver spawns the new planner from that line, and after an `Amendment:` planner continues `amendments.md` from after its spawn (`amend .mise`). `amendments.md` spawns the planner before `amend .mise`, so nothing else on disk marks the amendment as waiting for its planner.
  - With a description, the driver reads `driver.md` first, handles the description as the reply to `## Stopped`, and clears `## Stopped` once the reply is handled.
  - Bare `/mise:next` with `## Stopped` present (the bare-invocation rule): `Waits for: answer` → print the stopped text again (without the `Planner:` line) and stop, running nothing; `Waits for: rerun` → clear `## Stopped` and act on `next_action`. This covers execute's no-fix-round-left stop: there the report still has `checks` (`05-execute.md:5`), so without this rule a bare `/mise:next` would re-spawn the whole reviewer round instead of waiting. It also covers the gate's second-failure stop and every review-step offer.

A planner's `Questions:` go to `goals.md` `## Open questions` before they are asked, as the goals step already does for its own questions.

`driver.md` lives in `.mise/` and is committed after every write (including clearing a section), so the tree is never dirty with it: the gate's `git rebase` refuses to run over unstaged changes. It is never written during the start step: the branch is not chosen until `01-start.md` step 2, and a commit there could land `.mise` on a branch the owner then declines, or on `<base>` after a failed fetch. Close's `git rm -r .mise` removes it. `CLAUDE.md`'s artifact list gains `driver.md`.

### Skill files

- `SKILL.md`: commit `.mise` after `critic`, `gate` and every `driver.md` write too, with no `report` re-run after `critic` or `gate`; Output allows the `/clear` line; Stopping adds the `/clear` line, printed after any last line a step file mandates (e.g. `06-review.md`'s `/mise:next ship` line), and `## Stopped` with its `Waits for:` line; Route adds the bare-invocation rule ahead of reading the step file; the `/clear` line and `## Stopped` only for stops while a run is in flight and outside the start step (the unrecognized-config question and "Describe what you want to work on:" get neither, since writing `.mise/driver.md` there would create `.mise/` and make `report` say a run is in flight; start-step stops get neither, since `driver.md` and its commit would land before the branch is chosen, and after `/clear` a reply routes to `step:goals`, so start's branch pick and commit would never run); Subagents sends planner `Questions:` through `goals.md` `## Open questions` and records the `Planner:` line in `## Stopped`; State or the driver record section defines `## Close` and when it is written. The `/clear` line is exactly: `` Safe to `/clear` now — `/mise:next` picks up from disk. ``
- `04-critic.md`: `critic .mise` before each round; `## Critic` in `driver.md`, its `accepted` lines written before the planner is spawned and sent as `Findings:`, marked `fixed` once the planner reports; stop when a round returns no blocking finding not already in `## Critic`; when that round's `critic .mise` printed `rounds_left` 0 and it returns new blocking findings, write them `unaddressed`, print them and stop; the four entry rules above, in order. This replaces the prose cap (state.ts enforces it).
- `05-execute.md`: replace `## Defects` before each fix-round implementer; at the no-fix-round-left stop, replace it with the latest checks round's blocking findings and the last fix round's unfixed defects; clear it at `mark .mise execute done`.
- `07-gate.md`: re-run `report` after the rebase and push, and leave out that fresh report's `gate.passed` (the `report` that routed to the gate predates the rebase and any repair commit); every gate run, including the re-run after the repair and the run after the owner's fix, starts again from the rebase; `gate .mise pass` after the runner; `## Defects` and `gate .mise repair` before the repair, `## Defects` cleared once the repair implementer reports; a failure with `repairs_left` 0 stops.
- `08-close.md`: before `git rm -r -q .mise`, read `.mise/review.md` and `.mise/driver.md` `## Close`; push and open a pull request unless `## Close` says otherwise; the pull request description summarizes the work from `review.md`, including its open assumptions. These are the only changes to `08-close.md`.
- `02-goals.md` and `06-review.md` stay unchanged, and `08-close.md` carries no `/clear` text: the `/clear` line and `## Stopped` are rules in `SKILL.md`. Amendment 2026-11-27 (Cleanup): `08-close.md`'s `/mise:next cleanup` hint is a last line a step file mandates, so the `/clear` line follows it by `SKILL.md`'s existing Stopping rule, unchanged.

### Cleanup (amendment 2026-11-27)

- New optional config section `## Cleanup` in `.claude/mise-config.md`: instructions for closing out the worktree, prose steps or a command (e.g. run `yarn wt:rm`, which removes the current git worktree). Defined in `setup.md`'s Config shape and Optional list, after `## Skills & guides`. Setup offers it through its existing optional-sections interview. Route's unrecognized-config check accepts it because it reads setup.md's Config shape. The name is not `Close` because close is already a step, and `driver.md` already has a `## Close` section.
- `08-close.md`: once the push and pull request (or the `driver.md` `## Close` instruction in their place) succeed and a config `## Cleanup` is set, close's last line says `/mise:next cleanup` runs it, like `06-review.md`'s `/mise:next ship` line. The `/clear` line follows it under `SKILL.md` Stopping, unchanged. A push or pull request failure, or no `## Cleanup` → no hint. Close never runs the instructions itself: worktrees are closed out only on the owner's explicit `/mise:next cleanup`.
- New `SKILL.md` argument `cleanup` → run `${CLAUDE_SKILL_DIR}/cleanup.md`, then stop, the same shape as `setup`. `argument-hint` gains `cleanup`.
- New file `skills/next/cleanup.md` holds the mechanics: run `report`; `in_flight` true → say work is in flight and cleanup runs after close, and stop. No config file or no `## Cleanup` → say there is nothing to run and stop. The tree is dirty (`git status --porcelain` non-empty) or HEAD is not on its upstream (no upstream, or `git rev-list @{u}..HEAD` non-empty) → refuse, report which, and stop: `in_flight` false does not mean close succeeded, since close commits `mise: close` before `git push` and a branch where mise never ran also reports it. Otherwise carry out the instructions in order as the invocation's last action. Print the final status line (`cleanup: <what ran> — <result>`) before any step that may delete the session's directory (removing the worktree, deleting the checkout), since nothing can be printed after it. A step fails → report the step and its output, run none of the rest, and leave the worktree as it is. Its output ends without the `/clear` line, so the owner is not told `/mise:next` resumes from a removed worktree, and there is no `## Stopped`: no run is in flight. No `allowed-tools` entry: the instructions are owner-defined, and a permission block is the failure path.
- `README.md`: `## Configuration` lists `## Cleanup` with the other optional sections, and the Usage table gains a `/mise:next cleanup` row. No other README change. Version stays 3.1.0 (already bumped on this branch over main's 3.0.2, unreleased).
- `state.ts` and the other step files are unchanged.

### Agents

- `agents/runner.md`: `model: sonnet`, `omitClaudeMd: true`. Its prompt already names the mise config, which holds every command it runs.
- `agents/critic.md`: `disallowedTools` gains `mcp__*`. It reads only `spec.md`, `goals.md`, task files and the config, and follows no Skills & guides entry. `mcpServers` is ignored for plugin subagents (Claude Code docs, sub-agents, "Plugin subagent restrictions"), so `disallowedTools` is the mechanism. Every other agent keeps MCP: the reviewer and planner follow Skills & guides entries (`agents/reviewer.md:13`, `agents/planner.md:11`), and the implementer, investigator, mock and runner run Skills & guides entries or repro steps; any of these may need an MCP tool (e.g. a design-source skill).
- Other agents keep `model: opus`.

### Docs and version

- `README.md:3` no longer says Opus runs the quality commands: Opus subagents read, plan, mock, implement, review and critique, and a Sonnet subagent runs the quality commands.
- `README.md` step 4 (critic) adds that blocking findings left when its rounds run out are put to you: a new place the run waits (CLAUDE.md rule).
- `plugin.json` and `marketplace.json` descriptions say "Opus subagents that implement and review", which stays true, so they are left as is.
- `version` 3.0.2 → 3.1.0.

Nothing is removed.

### No critic wait (amendment 2026-11-28)

Replaces the `unaddressed` status and the critic's last-round owner stop above (What, `## Critic`, its entry rules, the `04-critic.md` bullet, and the README critic wait under Docs and version):

- The round recorded while the report's `critic.rounds_left` is 1 marks each new blocking finding `declined` in `## Critic` and adds it to a new `driver.md` section `## Open findings`, then `critic .mise` runs; with no `accepted` lines the entry rules mark the critic done. No owner stop.
- `## Open findings` is written by `04-critic.md` and read by `06-review.md`, which lists it in `review.md` with the open assumptions; close's PR description carries it from there. No critic pass clears it (entry rule 1 clears only `## Critic`, also on an amendment's pass), so it lasts until close removes `.mise`. `SKILL.md` `## Driver record` lists it.
- `04-critic.md` entry rules become: 1 `rounds_left` 5 → clear `## Critic`; 2 `accepted` lines → planner; 3 `rounds_left` 0 → `mark .mise critic done`; 4 otherwise the next round. `unaddressed` is removed everywhere.
- `README.md` drops the critic clause from the waits sentence and from step 4. Version stays 3.1.0 (unreleased).

## Hard-to-undo

- `.workflow-state` schema v3 → v4, migrated on read (amendment 2026-11-27, `03_01_migrate_v3_state.md`): a v3 run in flight continues with `critic_rounds` 0, `gate_repairs` 0 and `gate_passed` null, so its critic and gate counts restart. One-way: once any command writes the migrated state as v4, plugin 3.0.2 can no longer read it (`unsupported version 4`); restore the last v3 `mise:` checkpoint commit of `.workflow-state` to go back.
- Public plugin behavior ships to installed users via the version bump to 3.1.0.
- New optional config section `## Cleanup` and `SKILL.md` argument `cleanup` (amendment 2026-11-27, `04_01_cleanup_command.md`): public config and command surface. Once shipped, owners' configs carry the section, and renaming or removing it later makes Route flag it as unrecognized. At runtime its instructions may delete the worktree; they run only on the owner's `/mise:next cleanup`, with no run in flight, a clean tree (`git status --porcelain` empty) and HEAD on its upstream (`git rev-list @{u}..HEAD` empty); otherwise cleanup refuses and reports which.

## Task index

| Task | What | Files |
| --- | --- | --- |
| `01_01_state_v4.md` | State engine v4: new fields, `critic` and `gate` commands, `report` keys, resets, empty work head, tests, version bump | `skills/next/scripts/state.ts`, `skills/next/scripts/state.test.ts`, `.claude-plugin/plugin.json` |
| `01_02_driver_record.md` | Skill files use the engine's new commands and `driver.md`, and print the `/clear` line | `skills/next/SKILL.md`, `skills/next/steps/04-critic.md`, `skills/next/steps/05-execute.md`, `skills/next/steps/07-gate.md`, `CLAUDE.md` |
| `01_03_agent_startup.md` | Runner on sonnet without CLAUDE.md; critic withholds MCP; README wording (runner, critic's last-round wait) | `agents/runner.md`, `agents/critic.md`, `README.md` |
| `01_04_close_from_review.md` | Close reads `review.md` and `driver.md` `## Close` before `.mise` is removed: PR description from `review.md`, push and PR unless `## Close` says otherwise | `skills/next/steps/08-close.md` |
| `02_01_step_agent.md` | Amendment 2026-11-27: new `mise:step` agent runs spec, critic, execute and gate as nested-subagent orchestrator; driver dispatches it, keeps gate rebase/push and owner stops; `07-gate.md` split into `## Rebase` and `## Run`; README line 3 | `agents/step.md`, `skills/next/SKILL.md`, `skills/next/steps/07-gate.md`, `README.md` |
| `03_01_migrate_v3_state.md` | Amendment 2026-11-27: a version 3 `.workflow-state` is read as version 4 (`critic_rounds` 0, `gate_repairs` 0, `gate_passed` null) instead of failing, with a test | `skills/next/scripts/state.ts`, `skills/next/scripts/state.test.ts` |
| `04_01_cleanup_command.md` | Amendment 2026-11-27: optional config section `## Cleanup`; close ends with a `/mise:next cleanup` hint when it is set; new `cleanup` argument carries the instructions out after close; setup offers it; README config list and Usage row | `skills/next/cleanup.md`, `skills/next/SKILL.md`, `skills/next/steps/08-close.md`, `skills/next/setup.md`, `README.md` |
| `05_01_no_critic_wait.md` | Amendment 2026-11-28: the last critic round's new blocking findings are marked `declined`, kept in `driver.md` `## Open findings` and carried into `review.md`; critic done with no owner stop; `unaddressed` removed; README drops the critic wait | `skills/next/steps/04-critic.md`, `skills/next/steps/06-review.md`, `skills/next/SKILL.md`, `README.md` |

## Assumptions

- Owner habits for reducing token usage (goals.md `## Decisions` 1), open until the owner reads them; `review.md` and the PR description carry them as written:
  1. Run `/clear` whenever mise prints that it is safe; `/mise:next` picks up from disk.
  2. After a break longer than the prompt cache lifetime, `/clear` before `/mise:next`: the first request after the break reprocesses the whole conversation anyway.
  3. `/clear` when switching to unrelated work, and between review sittings rather than keeping one session open for hours.
  4. Batch review feedback into one reply; every reply reprocesses the driver's whole context.
  5. Keep `CLAUDE.md` files and the memory index short, and Skills & guides conditions narrow: every subagent but the runner loads the first, and matching entries reach every task.
  6. Read a `/usage` share as how much usage the row applies to, not what acting on it saves.

## Amendments
- 2026-11-27 Unattended steps run in a step subagent: the driver hands each step that needs no owner (spec, critic, execute, gate) to one subagent that runs that step file, spawns the mise agents itself (nested subagents, up to three layers per https://code.claude.com/docs/en/sub-agents.md), and returns one status line or the stop to put to the owner; the driver keeps the goals and review conversations and owner stops — `/clear` cannot be triggered programmatically, so the persisted state alone does not shrink driver context on unattended runs — tasks: new
- 2026-11-27 A version 3 `.workflow-state` migrates to version 4 on read (`critic_rounds` 0, `gate_repairs` 0, `gate_passed` null) instead of failing `unsupported version 3`, with a test — runs in flight when the plugin updates to 3.1.0 would otherwise be stranded; the migration is cheap and only restarts an old run's critic and gate counts — tasks: new
- 2026-11-27 Optional config section `Cleanup` holds instructions (prose steps or a command, e.g. run `yarn wt:rm`) for closing out the worktree; when it is set, close ends with a hint line that `/mise:next cleanup` runs them, and `/mise:next cleanup` (a new argument, after close) carries them out as the run's last action, printing its final line before any step that deletes the session's directory; unset → no hint, and the argument says there is nothing to run — the owner wants worktrees closed out after ship on their explicit say-so; removing a worktree deletes the session's directory, so nothing can follow it; "close" is already a step name — tasks: 04_01 (rewritten)
- 2026-11-28 No critic wait: when the last critic round still raises new blocking findings, mark them `declined` in `## Critic`, carry them into `review.md` as open findings, and mark critic done — no owner stop; README drops the critic wait — the owner wants unattended runs, and the review stage already puts open findings in front of them — tasks: new
