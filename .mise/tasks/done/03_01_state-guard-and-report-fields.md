# 03_01 Fix the `mark execute done` guard and drop unread report fields

## Goal

In `skills/next/scripts/state.ts`, `mark .mise execute done` refuses when the last fix round or amendment committed nothing outside `.mise`, instead of comparing `checks_from` to `HEAD` (a guard that never fires). `report` stops returning `amendments`, `tasks.done` and `tasks.remaining`.

## Files to modify/create

- `skills/next/scripts/state.ts`

(Tests: `skills/next/scripts/state.test.ts`.)

## Background

- mise is a Claude Code plugin. `state.ts` is its state engine, run by Node 24 directly (`node state.ts <cmd> .mise`), printing JSON. The driver (`skills/next/SKILL.md`) is its only reader.
- `checks(dir, state)` (`state.ts:400`) returns `{ range, slices, fix_rounds_left }`. `range` is `${checks_from}..HEAD` when `state.checks_from` is set (set by `fix` at `state.ts:551`, by `amend` and by `reopen` at about `:646`), else `origin/<base>...HEAD`. `slices` is built from `git diff --name-only <range> -- . :!.mise`, so it is empty exactly when that range changes nothing outside `.mise`. It currently returns `object`.
- The dead guard, `mark()` at about `state.ts:505-511`: refuses `execute done` when `state.checks_from === git rev-parse HEAD`. The driver commits `.mise` after state commands, which moves HEAD, so it never fires.
- `report()` at about `state.ts:458-478` returns `tasks: { done, remaining, next_id, next_file }` and `amendments: state.amendments`. No skill or agent file reads `amendments`, `tasks.done` or `tasks.remaining`. `05-execute.md` reads `tasks.next_file` and `next_id`.
- `taskProgress()` (`state.ts:322-382`) returns `Progress { done, remaining, next }`. `remaining` is used by `report`, `mark`, `nextAction` and `openState`. `done` is used only by `report`.
- The header comment at `state.ts:13-15` lists report's fields, `amendments` among them.
- The comment above `workHead()` (about `state.ts:414-415`) says "The driver commits .mise after every gate command". A sibling task changes the driver to commit `.mise` only after every `mark`, before every stop and before the gate's rebase.
- Test helpers in `state.test.ts`: `started`, `noSpec`, `commit(dir, files)` (commits files at the repo root, excluding `.mise`), `sources(n, prefix)`, `markDone(dir, file)`, `place(dir, files)`, `ok`, `fails`, `state`, `git(root, ...args)`.

## Guides

none

## Implementation details

1. Type `checks()`'s return as `{ range: string; slices: string[]; fix_rounds_left: number }` (a named interface is fine).
2. Replace the guard in `mark()` with: when `step === "execute"` and `state.checks_from` is set and `checks(dir, state).slices.length === 0`, `fail("the last fix round or amendment has committed nothing outside .mise yet")`. Keep it after the remaining-tasks check. Update its comment to "A fix round or amendment that has committed nothing outside .mise has not run yet."
3. In `report()`, return `tasks: { next_id, next_file }` only and drop `amendments`. Drop `done` from `Progress` and `taskProgress()` (both return sites), and from the destructuring in `report()`.
4. Remove `amendments` from the header comment's report field list.
5. Change the `workHead()` comment to say the driver commits `.mise` before each gate rebase, so keying on HEAD would forget what passed.
6. Tests in `state.test.ts`:
   - Drop `amendments` and `tasks.done`/`tasks.remaining` from every report assertion (`deepEqual` at about lines 197, 285, 295, 317, 420; `report.amendments` at about 521).
   - About line 365 (`mark: index rows name task files…`): replace the `tasks.remaining` count with `next_id` assertions showing both indexed files are tasks: `next_id` is `01_01`; after `markDone(dir, "01_01_notes.md")` it is `01_02`; after `markDone(dir, "01_02_more.md")` it is `null`.
   - About lines 403-404: replace with `assert.equal(report.tasks.next_id, null)`.
   - Add a helper `commitMise(dir)` that runs `git add -A .mise` and `git commit -q -m "mise: state"` at `dirname(dir)`, as the driver does.
   - Regression test for the guard (put it in the `// --- checks and fix rounds` section, after the `fix:` test at about line 611): a run with spec skipped, `commit(dir, sources(3))`, `markDone(dir, "01_01_fix.md")`, `ok("fix", dir)`, `commitMise(dir)`, then `mark execute done` fails matching `/committed nothing/`; then `commit(dir, { "src/01.ts": "export const n = 0\n" })`, `commitMise(dir)`, and `mark execute done` succeeds. Add the same `.mise`-commit-in-between check for an amendment, set up as in `amend: its checks cover only its commits` (about line 638, execute already done, since `amend` sets `checks_from` only then): after `amend` and a new task's `.mise`-only commit, with its task file moved to done and no source commit, mark fails; after a source commit it succeeds.
   - The existing `fix:` test's `/committed nothing yet/` assertion must still pass; update the regex if the message changed.

## Gotchas

- Keep the `state.checks_from &&` condition: with no fix round or amendment, the whole-branch range is never refused.
- Do not change the state file schema, its validation, or the v3 to v4 migration. `state.amendments` stays in the file and in `amend`'s own output (`{ amendments, reopened }`).
- Keep `next_id` and `next_file`.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` all pass.
- New tests: the fix-round and amendment cases with a `.mise` commit in between, described above.
