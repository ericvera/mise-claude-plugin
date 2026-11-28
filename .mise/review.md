# Review

## Tasks

- 01_01 State engine v4 (`skills/next/scripts/state.ts`, `state.test.ts`, `plugin.json` → 3.1.0): persists critic rounds, gate repairs and gate-passed commands; new `critic` and `gate pass|repair` commands; `report` gains `critic`/`gate`. Verify: `yarn test` (43 pass), v3 state fails `unsupported version 3`.
- 01_02 Driver record and `/clear` line (`SKILL.md`, `04-critic.md`, `05-execute.md`, `07-gate.md`, `CLAUDE.md`): `.mise/driver.md` holds `## Critic`, `## Defects`, `## Stopped`, `## Close`; every in-flight stop ends with the safe-to-`/clear` line; bare `/mise:next` re-prints a pending stop. Verify: read the walks (a)–(f) in the task against the prose.
- 01_03 Cheaper subagent startup (`agents/runner.md`, `agents/critic.md`, `README.md`): runner on sonnet with `omitClaudeMd: true`; critic `disallowedTools` adds `mcp__*`; README line 3 and step 4 updated. Verify: `grep -n "^model:\|^omitClaudeMd:\|^disallowedTools:" agents/*.md`.
- 02_01 Step agent (`agents/step.md`, `SKILL.md`, `07-gate.md`, `README.md`): the driver hands spec, critic, execute and gate to a `mise:step` subagent that spawns the mise agents itself and returns one status line or `Stop:`; gate split into `## Rebase` (driver) and `## Run`; `No Agent tool` falls back to the driver. Verify: `git log --oneline 73badc4..HEAD -- agents skills README.md`.
- 03_01 Migrate v3 state (`state.ts`, `state.test.ts`): a version 3 `.workflow-state` is read as version 4 (counters 0, `gate_passed` null) and saved as v4 on the next write. Verify: `yarn test` (44 pass), test `a version 3 state file migrates to version 4`.
- 04_01 Cleanup (`skills/next/cleanup.md`, `SKILL.md`, `08-close.md`, `setup.md`, `README.md`): optional `## Cleanup` config; close hints `/mise:next cleanup`, which refuses mid-run, on a dirty tree or unpushed HEAD, else prints its status line and runs the instructions. Verify: read `cleanup.md`.
- 05_01 No critic wait (`04-critic.md`, `06-review.md`, `SKILL.md`, `README.md`): last-round findings are `declined` and listed under `driver.md` `## Open findings`, which `review.md` shows; no owner stop. Verify: read `04-critic.md` entry rules.
- 01_04 Close from review (`08-close.md`): close reads `review.md` and `## Close` before `git rm`; PR description comes from `review.md`. Verify: `git diff origin/main -- skills/next/steps/08-close.md`.

## Open assumptions

- With all state persisted, the clear hint appears at every in-flight owner wait (not the start step, config question or "Describe" prompt).
- `.workflow-state` v3 migrates to v4 on read; once written as v4, plugin 3.0.2 cannot read it (restore the last v3 `mise:` checkpoint to go back).
- `mcpServers` is ignored for plugin subagents, so MCP is withheld with `disallowedTools: mcp__*`, on the critic only (planner and reviewer follow Skills & guides, which may need MCP).
- plugin.json and marketplace.json keep "Opus subagents that implement and review" (still true).
- Owner habits for reducing token usage:
  1. Run `/clear` whenever mise prints that it is safe; `/mise:next` picks up from disk.
  2. After a break longer than the prompt cache lifetime, `/clear` before `/mise:next`: the first request after the break reprocesses the whole conversation anyway.
  3. `/clear` when switching to unrelated work, and between review sittings rather than keeping one session open for hours.
  4. Batch review feedback into one reply; every reply reprocesses the driver's whole context.
  5. Keep `CLAUDE.md` files and the memory index short, and Skills & guides conditions narrow.
  6. Read a `/usage` share as how much usage the row applies to, not what acting on it saves.

## Review feedback

- Prose trim (commit 73badc4): 15 editing-rule breaks cut or moved (`## Close` at goals → `02-goals.md`, post-`Amendment:` planner → `amendments.md`), and every `Findings:` planner, re-spawns included, marks its lines `fixed`. Verify: `git show 73badc4 --stat`.

## Review feedback (round 2)

- `/code-review` findings 1–7 fixed (e77d03e, fb5428f, cdafef6): gate reply re-runs Rebase, quoted gate names, Rebase no longer runs Run, critic round recorded before spending, empty gate name rejected, README waits sentence, driver.md sections declared.

## Amendments

- 2026-11-27 Unattended steps run in a step subagent, since `/clear` cannot be triggered programmatically — tasks: 02_01.
- 2026-11-27 A version 3 `.workflow-state` migrates to version 4 on read instead of failing — tasks: 03_01.
- 2026-11-27 Optional `## Cleanup` config and `/mise:next cleanup` argument — tasks: 04_01.
- 2026-11-28 No critic wait: last-round findings go to `review.md` instead of stopping — tasks: 05_01.
