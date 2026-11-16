# 01_02 Driver record and the /clear line

## Goal

Make the driver keep everything it used to hold only in context on disk (`.mise/driver.md`, the engine's `critic` and `gate` commands, `goals.md` `## Open questions` for planner questions), and end every stop with one line saying `/clear` is safe.

## Files to modify/create

- `skills/next/SKILL.md`
- `skills/next/steps/04-critic.md`
- `skills/next/steps/05-execute.md`
- `skills/next/steps/07-gate.md`
- `CLAUDE.md`

## Background

- Task 01_01 added to `skills/next/scripts/state.ts`: commands `critic .mise` (spends one of 5 critic rounds, prints `{ critic_rounds_left }`), `gate .mise pass <name>...` (records gate commands passed at HEAD), `gate .mise repair` (spends the one gate repair); `report` keys `critic: { rounds_left }` at `step:critic` and `gate: { repairs_left, passed }` at `step:gate`, null elsewhere. `amend --critic` resets critic rounds; amendments reset the gate repair. Gate names are `Check`, `Unit tests`, or a Skills & guides entry's name.
- `SKILL.md` today: State section commits `.mise` after `mark`, `unskip`, `fix`, `amend` (`SKILL.md` "Commit `.mise` after every…") and re-runs `report` after every `mark`, finished task, fix round, amendment and planner; Subagents section handles a planner's `Questions:`; Output section limits what is printed; Stopping section lists where the run stops.
- `04-critic.md:3` holds the round loop and the "hard cap of 5 rounds" prose.
- `05-execute.md:5-9` holds the checks round, fix round and no-fix-round-left stop.
- `07-gate.md:3` ends "Leave out a command that passed at the gate with no commit since."; `07-gate.md:5` holds the one repair and the second-failure stop.
- `CLAUDE.md` "Editing skill files" lists the artifacts: `goals.md`, `mock/`, `spec.md`, `tasks/`, `tasks/done/`, `review.md`.
- Design decisions (spec.md `## Design`, Driver record and Skill files):
  - `.mise/driver.md` is written and read by the driver alone. Sections exist only while they hold something: `## Critic` (`<round> — <finding> — fixed|declined`, one line per blocking finding of every round; cleared on `amend --critic`), `## Defects` (blocking findings and unfixed defects awaiting the next implementer, and the runner's failure report awaiting the gate repair; written before the spawn that consumes them, cleared once fixed or accepted by the owner), `## Stopped` (text printed at any stop other than the goals approval and the review wait; cleared once the reply is handled).
  - On the owner's reply the driver reads `driver.md` first.
  - A planner's `Questions:` go to `goals.md` `## Open questions` before they are asked.
  - The `/clear` line is exactly `` Safe to `/clear` now — `/mise:next` picks up from disk. `` It ends every stop and the run's last output after close. It is one rule in `SKILL.md`; `02-goals.md`, `06-review.md` and `08-close.md` stay unchanged.
  - `04-critic.md` drops the prose cap (state.ts enforces it): stop when a round has no blocking finding not already in `## Critic`, or when `rounds_left` is 0.

## Guides

none

## Implementation details

Follow `CLAUDE.md` "Editing skill files": each instruction once, in the file whose role acts on it; direct and imperative; no prose restating what `state.ts` enforces or reports; one term per concept.

1. `SKILL.md`
   - State: commit list becomes `mark`, `unskip`, `fix`, `amend`, `critic` and `gate`. Re-run list adds critic round and gate command (or equivalent wording naming `critic` and `gate`).
   - Add a short `## Driver record` section (or fold into State) defining `.mise/driver.md` as the driver's own file for what it would otherwise hold only in context, that the step files name its sections, and that the driver reads it first on any invocation with `in_flight` true. `## Stopped` is defined here.
   - Subagents: a planner's `Questions:` → write them to `goals.md` under `## Open questions`, then ask, fold the answers in clearing the section, and spawn the new planner.
   - Output: the allowed prints include the `/clear` line.
   - Stopping: before any stop other than the goals approval and the review wait, write what you print under `## Stopped` in `driver.md`; clear it once the reply is handled. End every stop, and the run's last output after close, with the exact `/clear` line.
2. `04-critic.md`: before each round, `critic .mise`. Record each round's blocking findings in `driver.md` under `## Critic`, each marked fixed or declined. Stop when a round returns no blocking finding not already in `## Critic`, or `rounds_left` is 0. `amend .mise --critic` → clear `## Critic` first (put this where the critic round over an amendment is described).
3. `05-execute.md`: before `fix .mise` and its implementer, write the blocking findings and the last round's unfixed defects under `## Defects` in `driver.md`; the implementer gets that list as `Defects:`. Replace the list with the implementer's unfixed ones after it reports. No fix round left → the blocking findings stay under `## Defects` when the run stops. Clear `## Defects` at `mark .mise execute done`.
4. `07-gate.md`: replace the "Leave out a command…" sentence with: leave out the report's `gate.passed`; after the runner, `gate .mise pass` each command that passed. A failure with `repairs_left` above 0 → write the runner's failure report under `## Defects`, `gate .mise repair`, then the implementer and one re-run. A failure with `repairs_left` 0 → print it and stop (keep the existing owner-reply handling).
5. `CLAUDE.md`: artifact list adds `driver.md`.

## Gotchas

- Do not restate the caps (5 rounds, 1 repair, 2 fix rounds) in prose: state.ts enforces and reports them.
- Do not change `README.md`: no config section, step or wait changes here (CLAUDE.md rule).
- Do not touch `02-goals.md`, `06-review.md`, `08-close.md`, `amendments.md`.
- `yarn prettier --check .` covers these `.md` files; run `yarn prettier --write` on the files you touched only, never `.`-wide format commits that touch unrelated files.
- `SKILL.md` frontmatter stays as is (`disable-model-invocation: true`, `allowed-tools` only the push command).

## Verification

No test covers skill prose. Run `yarn prettier --check .`, `yarn typecheck`, `yarn test` (all must stay green). Substitute check: `grep -n "critic .mise\|gate .mise\|driver.md\|/clear" skills/next/SKILL.md skills/next/steps/*.md CLAUDE.md` shows the new commands only in `SKILL.md`, `04-critic.md`, `07-gate.md`, `driver.md` sections only where the design places them, the exact `/clear` line once (in `SKILL.md`), and `grep -n "5 rounds" skills/next/steps/04-critic.md` finds nothing.
