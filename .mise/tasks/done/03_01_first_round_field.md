# 03_01 Report in `checks` whether a fix round has run in this checks loop

## Goal

The state engine's `report` gains a boolean `first_round` in its `checks` object: `true` until a fix round has run in the current checks loop, `false` after. The execute step (next task) reads it to decide which reviewers a round spawns and whether minor findings still get a fix round. Tests cover the new field.

## Files to modify/create

- `skills/next/scripts/state.ts` (modify)

Tests: `skills/next/scripts/state.test.ts` (modify).

## Background

This repo is a Claude Code plugin (mise). `skills/next/scripts/state.ts` is the state engine, run as `node state.ts <command> .mise`, printing JSON. The driver re-runs `report` after every step and acts on it.

- `skills/next/scripts/state.ts:392-413`: `interface Checks { range; slices; fix_rounds_left }` and `function checks(dir, state)`, which returns `{ range, slices, fix_rounds_left: FIX_ROUNDS - state.fix_rounds }`. `FIX_ROUNDS = 2` at `:61`.
- `state.fix_rounds` counts fix rounds spent in the current checks loop. `fix()` (`:543-556`) increments it. `reopen()` (`:641-656`) resets it to 0 (and `checks_from` to HEAD) only when execute had already closed. An amendment arriving while execute is still open leaves it alone, so "the round under way takes the new tasks in".
- So "a fix round has run in this checks loop" is exactly `state.fix_rounds > 0`. No new stored field, no schema change, no migration.

Design decisions that reach this task:

- Field name `first_round`, value `state.fix_rounds === 0`. It replaces the execute step's prose test "`fix_rounds_left` is below 2". `fix_rounds_left` stays as is.
- How an amendment counts: an amendment that reopens a finished execute starts a new checks loop (fresh fix rounds, range from HEAD), so its first round reports `first_round: true`. An amendment while execute is still open continues the current loop, and `first_round` keeps its value. This follows what `reopen()` already resets. Add no new reset logic.
- The `fix` command's output (`{ fix_rounds_left }`) is unchanged.

## Guides

none

## Implementation details

- `Checks` gains `first_round: boolean`. `checks()` returns `{ range, slices, fix_rounds_left: FIX_ROUNDS - state.fix_rounds, first_round: state.fix_rounds === 0 }`.
- Extend the comment above `checks()` (`:398-400`) by at most one line if needed, e.g. that `first_round` holds until this loop's first fix round. Keep the header command list (`:13-25`) as is unless it names the `checks` fields (it does not).
- Tests in `state.test.ts`. Every `assert.deepEqual(ok("report", dir).checks, {...})` gains the field:
  - `:552-556` (tasks added after execute closed reopen it): `first_round: true`.
  - `:600-604` (checks slice the branch diff): `first_round: true`.
  - `:622-626` (fix test, after one `fix`): `first_round: false`.
  - `:703-707` (amend after a fix round and execute done): `first_round: true`. This is the amendment-resets-the-loop case. Keep the test name or widen it to mention the fresh first round.
- Add one assertion in `amend: while execute is open, the round under way takes the new tasks` (`:575-587`), or a new small test next to it: run `ok("fix", dir)` before `ok("amend", dir)`, then assert `ok("report", dir).checks.first_round === false`, showing that an amendment during an open execute keeps the loop. Check that the test still passes the existing `range`/`checks_from` assertions after adding the `fix` (a `fix` sets `checks_from` to HEAD, so put the new case in its own test rather than changing that test's existing assertions).

## Gotchas

- Do not add a field to the state file or touch `loadState` validation or the version migration. The field is derived.
- `report` returns `checks: null` outside execute. Leave that as is (`:205` test).
- Run prettier on the changed files. `yarn prettier --check .` is part of Check.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test`. All must pass.
- Tests this task writes or changes: the four `checks` deepEquals above with `first_round`, and the new open-execute amendment case asserting `first_round: false` after a fix.
