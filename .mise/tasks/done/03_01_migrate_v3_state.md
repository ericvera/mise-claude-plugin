# 03_01 Migrate a version 3 state file on read

## Goal

A `.mise/.workflow-state` at version 3 is read as version 4, with `critic_rounds` 0, `gate_repairs` 0 and `gate_passed` null, instead of failing `unsupported version 3`. Runs in flight when the plugin updates to 3.1.0 keep going; only their critic and gate counts restart.

## Files to modify/create

- `skills/next/scripts/state.ts`
- (tests) `skills/next/scripts/state.test.ts`

## Background

- `state.ts` (Node >= 24 runs it directly) is the only reader/writer of `.workflow-state`. Task 01_01 moved the schema to version 4 by adding three required fields: `critic_rounds`, `gate_repairs`, `gate_passed`. A version 3 file is exactly a version 4 file without those three fields and with `version: 3`.
- `parseState(text)` at `state.ts:134-215` checks strictly: unknown key (`state.ts:148-149`, against `FIELDS` at `state.ts:55-58`), missing key (`state.ts:151-152`), `version !== 4` (`state.ts:155`), then each field. It returns `{ state }` rebuilt field by field, or `{ problems }`.
- `readState` at `state.ts:266-271` calls `parseState` and fails `state file is broken (...)` on problems. `writeState` at `state.ts:274-277` writes the whole state. Every mutating command (`mark`, `unskip`, `fix`, `critic`, `gate`, `amend`) writes the full state, so a migrated state is persisted as version 4 by the next write; `report` without `--write` leaves the file as it is. Re-migrating an unchanged v3 file on each read is harmless.
- Design decision (amendment 2026-11-27): migrate on read, in memory. No new command, no backup, no change to `report` output. This replaces spec.md's v3 "no migration" decision.

## Guides

none

## Implementation details

1. In `parseState`, after the `isObject` check and before the field checks, when `r.version === 3`: if any of `critic_rounds`, `gate_repairs`, `gate_passed` is present in `r`, push `unknown field "<key>"` for each present one (a version 3 file never had them; do not trust them); otherwise rebuild `r` as `{ ...r, version: 4, critic_rounds: 0, gate_repairs: 0, gate_passed: null }`. Then run the existing checks unchanged on the result, so a v3 file missing a v3 field, or with an invalid v3 field, is still broken.
2. Keep the version check at `state.ts:155` as is: any version other than 3 or 4 still fails `unsupported version N`.
3. Update the comment above `parseState` (`state.ts:132-133`) to say a version 3 file is upgraded and any other deviation is reported broken. Keep it to one or two lines.

## Gotchas

- The schema test `report: state files that break the schema are errors` (`state.test.ts:892-943`) has a case `v3 = { ...good, version: 3 }` that asserts `/unsupported version 3/`. `good` carries the v4 fields, so under step 1 this file is now broken as `unknown field "critic_rounds"` etc. Replace the `v3` variable and its `unsupported version 3` assertion with a `{ ...good, version: 5 }` case asserting `/unsupported version 5/`; keep `{ ...good, version: 2 }` and `{ version: 3, started: good.started }` (missing v3 fields, still broken). Add `{ ...good, version: 3 }` back to the list as a plain broken case.
- The unparseable-state test (`state.test.ts:882-890`) uses raw `'{"version": 3'`; it is invalid JSON and stays broken. Leave it.
- Do not migrate in `freshState` or `writeState`; `writeState` always writes the in-memory v4 state.
- This repo's own `.mise/.workflow-state` belongs to the run in flight. Do not touch it.

## Verification

Run `yarn prettier --check .`, `yarn typecheck`, `yarn test`.

Write a test in `skills/next/scripts/state.test.ts`, `report: a version 3 state file migrates to version 4`, in the subprocess style:

- Reach the critic step with the existing helper `atCritic()` (`state.test.ts:663-669`), then spend one round with `ok("critic", dir)` so `critic_rounds` is 1. Read `state(dir)`, delete `critic_rounds`, `gate_repairs` and `gate_passed`, set `version: 3`, and write it back to `<dir>/.workflow-state`. This is a v3 file of a run at the critic step.
- `report` succeeds with `next_action` `step:critic` and `critic` `{ rounds_left: 5 }` (the count restarted), and the file on disk is unchanged (still `version: 3`; compare the raw text).
- `ok("critic", dir)` then prints `{ rounds_left: 4 }`, and `state(dir)` has `version: 4`, `critic_rounds: 1`, `gate_repairs: 0`, `gate_passed: null`, with `started`, `base`, `steps`, `amendments`, `checks_from`, `fix_rounds` equal to the v3 file's values.
- A v3 file that also carries `critic_rounds: 0` fails `report` with `/broken/` and `/unknown field "critic_rounds"/`.
