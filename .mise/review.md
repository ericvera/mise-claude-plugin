# Review

## Tasks

- 01_01: `agents/reviewer.md` is now the correctness lens only; new `agents/coverage.md` takes test coverage, the first-slice leftover grep and stale docs. Both report quality and simplification points as minor. Verify: read both files; neither references the other.
- 01_02: new `agents/code-reviewer.md` runs the built-in `code-review` skill over a range, read-only, at the level in the config's new optional `## Code review` (defined in `skills/next/setup.md`). Verify: `--fix` appears only in a "never" sentence; `max` and `ultra` are rejected.
- 01_03: `skills/next/steps/05-execute.md` spawns a `reviewer` and a `coverage` per slice plus one `code-reviewer` when configured, merges all findings into `## Defects`, and fixes minor findings. `skills/next/SKILL.md` lists the new agents and `## Minor findings`; `skills/next/steps/06-review.md` puts them in `review.md`. Verify: walk the three bullets in `05-execute.md` for minor-only at 2 rounds left, minor-only at 1, blocking at 0, and no slices after a fix round.
- 01_04: `README.md` names `## Code review` and the new execute behavior; `.claude-plugin/plugin.json` is 3.3.0.
- 02_01: new `agents/simplifier.md` runs the built-in `simplify` skill over the range, commits what it changes as its own commit, and reverts that commit when Check or Unit tests then fail. `skills/next/setup.md` defines the optional `## Simplify` (`- on`, an experiment). Verify: it stages only tracked changes outside `.mise/`, never pushes or rewrites history.
- 02_02: `skills/next/steps/05-execute.md` spawns the `simplifier` once, before the first checks round, while `driver.md` has no `## Simplify`, and writes its report there; `06-review.md` lists it in `review.md`; `SKILL.md` and `README.md` name it. Verify: read `05-execute.md` line 5.
- Fix af6dedf: the `simplifier` no longer counts or commits untracked files or `.mise/` (the one minor finding of the amendment's review).
- Fix b362d3a: 10 wording-only fixes from the owner's `/simplify` run (mechanics no longer restated in `README.md`, `setup.md` and `SKILL.md`; the simplify and round paragraphs in `05-execute.md` merged; one `state.ts` comment widened). Behavior unchanged.
- 03_01: `checks` in `skills/next/scripts/state.ts` gains `first_round`, true until a fix round has run in this checks loop, derived from existing state with no schema change. Verify: `yarn test`; read the new cases in `state.test.ts`.
- 03_02: `05-execute.md` runs `coverage` and `code-reviewer` in the first round only, later rounds spawn `reviewer` alone, and a fix round is re-reviewed only when its list had a blocking defect. Verify: walk the three rules for minor-only first round, blocking first round, and blocking with no fix round left.
- Fix 1318763: the second rule now says only what `## Defects` holds is open after a fix round that is not re-reviewed.
- Fix 93e812c (owner feedback): the loop in `05-execute.md` is rewritten as three cases keyed on what is open, behavior unchanged; quality and simplification points now come from `reviewer` alone, for every file in its slice, and `coverage` no longer reports them.

## Open assumptions

- Two lenses (1a) and quality findings (3b, later "fix those") were taken from the owner's requests rather than an explicit pick.
- A minor-only round triggers only the loop's first fix round; later rounds run only for blocking findings.
- Minor findings left open are carried in `driver.md` `## Minor findings` and listed in `review.md`; they never stop the run.
- `## Code review` holds `low`, `medium`, `high` or `xhigh`; absent means the pass never runs. It runs once, in the first round, over the whole range.
- Duplicates across reviewers are kept once, blocking winning over minor.
- A `code-review skipped:` or `code-review unavailable:` report counts as `none` and is printed with the step's update.
- Guides and common oversights stay with the correctness lens.
- `simplify` runs before the reviewers rather than after them, once per run, and a failing Check or Unit tests reverts its commit with a new revert commit.

## Amendments

- 2026-11-30: the `simplify` skill came into scope as the experimental `## Simplify` config section, with a summary of what it did in `review.md`.
- 2026-11-30: the checks loop was resequenced to cut review cost: `coverage` and `code-reviewer` in the first round only, no re-review after a minor-only fix round, and `first_round` reported by `state.ts`.
- An amendment that reopens a closed execute starts a fresh first round over its range; one made while execute is open continues the current loop (planner's call).

## Not exercised

- This run was driven by the installed 3.2.0 plugin, so the new lenses, the `code-reviewer` and `simplifier` agents and the minor-finding rules have not run. Only `first_round` in `state.ts` is covered by tests; the rest is prose.
