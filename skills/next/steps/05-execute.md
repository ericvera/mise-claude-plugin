# Execute

Before the run's first task, spawn a `runner` on the config's `Check` and `Unit tests`. A failure there stops the run. Then, one task at a time, spawn an `implementer` on the file the report's `tasks.next_file` names. When `next_file` is null and `next_id` is not, first spawn a `planner` with `Single task:` and that id. Its `Hard to undo:` report → `unskip .mise spec` and `unskip .mise critic`, so the run goes back to spec. With `## Hands-off` in `driver.md`, also clear `## Hands-off` and stop with a brief under `Waits for: rerun`: the fix needs a spec, the run goes back to spec and will wait for you at review, and run `/mise:next` to continue. A `Task failed:` report → stop and relay it.

When the report has `checks` with slices: first, when the config has `## Simplify` and `driver.md` has none, spawn one `simplifier` named the `range`, write its report under `## Simplify`, and print it with the step's update. Then spawn the round all at once: one `reviewer` per slice, and when `first_round` is true also one `coverage` per slice and one `code-reviewer` named the `range` when the config has `## Code review`. A `code-review skipped:` or `code-review unavailable:` report counts as `none`. Print its line with the step's update.

Merge every finding, keeping a finding with the same `file:line` and problem once, as blocking when either copy is. Open means the merged findings plus the defects the last fix round left unfixed in `driver.md` `## Defects`. Then:

- Nothing open → clear `## Defects`, then `mark .mise execute done`, with `--accept` when `checks` has no slices.
- Only minor ones open:
  - `first_round` true → replace `## Defects` with everything open, each with its tag, then `fix .mise`, then one implementer with that list as `Defects:` (and `Fix scope:`). Once it reports, with no further round, add what it left unfixed to `## Minor findings` and finish as when nothing is open.
  - `first_round` false → add them to `## Minor findings` and finish as when nothing is open.
- A blocking one open:
  - `fix_rounds_left` above 0 → replace `## Defects` with everything open, each with its tag, then `fix .mise`, then one implementer with that list as `Defects:` (and `Fix scope:`). Once it reports, replace `## Defects` with the defects it left unfixed, then run the next round.
  - No fix round left → add the open minor ones to `## Minor findings`, replace `## Defects` with the open blocking ones, then stop, surfacing them. Handle the owner's reply as review feedback, by `06-review.md`, and once they accept what is left, clear `## Defects` and `mark .mise execute done --accept`.
