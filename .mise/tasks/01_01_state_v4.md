# 01_01 State engine v4

## Goal

Persist the driver's critic round count, gate repair count and gate passed commands in `.mise/.workflow-state` (schema version 4), expose them through two new commands and two new `report` keys, and bump the plugin version to 3.1.0.

## Files to modify/create

- `skills/next/scripts/state.ts`
- `.claude-plugin/plugin.json`
- (tests) `skills/next/scripts/state.test.ts`

## Background

- `state.ts` is the only reader/writer of `.workflow-state`. Schema: `interface State` at `state.ts:29-37`, `FIELDS` at `state.ts:42-43`, `freshState` at `state.ts:72-82`, strict `parseState` at `state.ts:115-184` (unknown or missing field, or any invalid value, is a problem; the returned state is rebuilt field by field at `state.ts:172-182`).
- Pattern for a spendable counter with a cap: `FIX_ROUNDS` (`state.ts:45`), its validation (`state.ts:152-157`), the `fix` command (`state.ts:451-464`).
- Pattern for a step-scoped `report` key that is null elsewhere: `checks` at `state.ts:385-388`.
- `reopen()` at `state.ts:494-507` is shared by `amend` and `report`'s auto-reopen. `amend --critic` sets `steps.critic = null` at `state.ts:480-483`. `unskip` at `state.ts:432-448`.
- `git(dir, ["rev-parse", "HEAD"])` gives HEAD (`state.ts:421`, `state.ts:460`). `SHA` regex at `state.ts:47`.
- Command table `COMMANDS` at `state.ts:536-543`, usage line `state.ts:549`, header comment listing commands `state.ts:12-21`.
- Design decisions (spec.md `## Design`, State engine):
  - `version: 4`. A version-3 file fails as `unsupported version 3` through the existing broken-file path. No migration.
  - New required fields: `critic_rounds` (integer 0..5, `CRITIC_ROUNDS = 5`), `gate_repairs` (integer 0..1, `GATE_REPAIRS = 1`), `gate_passed` (`null` or `{ head: <SHA>, commands: <non-empty, distinct strings> }`; any other key in it is invalid). Fresh state: `0`, `0`, `null`.
  - `critic <dir>`: fails `critic is not open` unless `steps.critic === null`; fails `all 5 critic rounds are spent` at 5; else `+1`, writes, prints `{ critic_rounds_left }`. Takes no extra args (usage error otherwise).
  - `gate <dir> pass <name>...`: needs at least one name; fails `gate is not open` unless `steps.gate === null`. If `gate_passed` is null or its `head` is not HEAD, replace with `{ head: HEAD, commands: names }` (deduplicated); else union the names in. Writes, prints the `gate` object below.
  - `gate <dir> repair`: fails `gate is not open` as above; fails `the gate repair is spent` when `gate_repairs >= 1`; else `+1`, writes, prints the `gate` object. No extra args.
  - Any other `gate` form → usage error `usage: state.ts gate .mise pass <name>... | repair`.
  - `report` gains `critic: { rounds_left }` when `next_action === "step:critic"`, else `null`; and `gate: { repairs_left, passed }` when `next_action === "step:gate"`, else `null`. `passed` is `gate_passed.commands` when `gate_passed.head` equals HEAD, else `[]`. Only compute HEAD when at the gate step.
  - Resets: `amend --critic` and `unskip critic` set `critic_rounds = 0`. `reopen()` sets `gate_repairs = 0`.

## Guides

none

## Implementation details

1. Add the three fields to `State`, `FIELDS`, `freshState`, `parseState` validation and the rebuilt state. Validate `gate_passed` with a helper; `commands` must be an array of non-empty strings without duplicates.
2. Change `version: 3` to `4` in the interface, `freshState`, the version check, and the rebuilt state. Update the header comment (`state.ts:2`, "mise v3" may stay as product version; the commands list must name `critic` and `gate`).
3. Add `critic` and `gate` functions and register them in `COMMANDS` and the usage string.
4. A small `gateView(dir, state)` returning `{ repairs_left: GATE_REPAIRS - state.gate_repairs, passed }` is reused by `report` and both `gate` forms.
5. Apply the resets in `amend` (inside the `critic` branch), `unskip` (when step is `critic`), and `reopen`.
6. `.claude-plugin/plugin.json`: `"version": "3.1.0"`.

## Gotchas

- `parseState` must keep rejecting unknown and missing fields; the existing test `report: state files that break the schema are errors` (`state.test.ts:766`) builds a `good` object — add the three new fields to it and set `version: 4`, or every case fails for the wrong reason. Keep a `{ ...good, version: 3 }` case.
- `report: --write initializes the state file` asserts `written.version` 3 (`state.test.ts:208`); update to 4 and assert the new fields' fresh values.
- The unparseable-state test uses raw `'{"version": 3'`; leave it, it is invalid JSON regardless.
- Gate command names contain spaces (`Unit tests`); they arrive as single argv entries. Do not split them.
- Keep output small: `report` adds only the two keys.
- This repo's own `.mise/.workflow-state` is v3. Do not touch it; the run uses the installed plugin.

## Verification

Run `yarn prettier --check .`, `yarn typecheck`, `yarn test`.

Write tests in `skills/next/scripts/state.test.ts`, following its subprocess style (`started`, `noSpec`, `markDone`, `commit`, `ok`, `fails`, `state`):

- `critic`: spends rounds to 5 then fails `/5 critic rounds are spent/`; fails `/not open/` once critic is done or skipped; `report.critic` is `{ rounds_left }` at `step:critic` and `null` elsewhere; `amend --critic` resets `critic_rounds` to 0.
- `gate pass`: at `step:gate` (noSpec, markDone `01_01_fix.md`, mark execute done, mark review done), `pass Check` then `pass "Unit tests"` gives `passed: ["Check", "Unit tests"]`; after a new `commit(...)`, `report.gate.passed` is `[]` and the next `pass` replaces the list; duplicate names are not repeated; `gate pass` with no name fails; `gate` fails `/not open/` before the gate step.
- `gate repair`: `repairs_left` 1 → 0, second call fails `/repair is spent/`; `amend` resets `gate_repairs` to 0.
- Schema: v3 file fails `/unsupported version 3/`; invalid `critic_rounds` (6, -1), `gate_repairs` (2), `gate_passed` (`{head: "HEAD", commands: []}`, `{head: <sha>, commands: [""]}`, extra key) are broken.
- `commands: only report --write opens a run` (`state.test.ts:821`) gains `["critic"]` and `["gate", "repair"]`.
