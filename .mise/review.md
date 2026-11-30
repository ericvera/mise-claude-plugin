# Review

## Tasks

- 01_01: `agents/reviewer.md` is now the correctness lens only; new `agents/coverage.md` takes test coverage, the first-slice leftover grep and stale docs. Both report quality and simplification points as minor. Verify: read both files; neither references the other.
- 01_02: new `agents/code-reviewer.md` runs the built-in `code-review` skill over a range, read-only, at the level in the config's new optional `## Code review` (defined in `skills/next/setup.md`). Verify: `--fix` appears only in a "never" sentence; `max` and `ultra` are rejected.
- 01_03: `skills/next/steps/05-execute.md` spawns a `reviewer` and a `coverage` per slice plus one `code-reviewer` when configured, merges all findings into `## Defects`, and fixes minor findings. `skills/next/SKILL.md` lists the new agents and `## Minor findings`; `skills/next/steps/06-review.md` puts them in `review.md`. Verify: walk the three bullets in `05-execute.md` for minor-only at 2 rounds left, minor-only at 1, blocking at 0, and no slices after a fix round.
- 01_04: `README.md` names `## Code review` and the new execute behavior; `.claude-plugin/plugin.json` is 3.3.0.

## Open assumptions

- Two lenses (1a) and quality findings (3b, later "fix those") were taken from the owner's requests rather than an explicit pick.
- A minor-only round triggers only the loop's first fix round; later rounds run only for blocking findings.
- Minor findings left open are carried in `driver.md` `## Minor findings` and listed in `review.md`; they never stop the run.
- `## Code review` holds `low`, `medium`, `high` or `xhigh`; absent means the pass never runs. It runs once per round over the whole range.
- Duplicates across reviewers are kept once, blocking winning over minor.
- A `code-review skipped:` or `code-review unavailable:` report counts as `none` and is printed with the step's update.
- Guides and common oversights stay with the correctness lens.

## Not exercised

- This run was driven by the installed 3.2.0 plugin, so the new lenses, the `code-reviewer` agent and the minor-finding rules have not run. The changes are prose only; no test covers them.
