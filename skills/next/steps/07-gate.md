# Gate

## Rebase

Rebase onto the latest base with `git fetch origin <base>` and `git rebase origin/<base>`, then force-push the rebased branch with `push .mise`. A conflict → `git rebase --abort` and stop, naming the conflicting files and asking the owner to rebase by hand, then run `/mise:next`. A failed push → relay it and stop.

## Run

A `## Defects` in `driver.md` left by an interrupted repair, with `repairs_left` 0 → spawn one implementer (`Fix scope:`, and it as `Defects:`), clear it as soon as it reports, then return; the next gate run starts from `## Rebase`. With `repairs_left` above 0 → clear it. Then re-run `report`. The gate's commands are the config's `Check` and `Unit tests`, then the e2e suite, named `e2e`, when a `required` Skills & guides entry names one. Every one in that fresh report's `gate.passed` → `mark .mise gate done`. Otherwise spawn one `runner` on those not in it, the e2e suite through its entry and never directly. After the runner, `gate .mise pass` the names of the commands that passed, each name one quoted argument, as in `gate .mise pass "Unit tests"`.

A failure with `repairs_left` above 0 → replace `## Defects` in `driver.md` with the runner's report of the failure, `gate .mise repair`, then one implementer (`Fix scope:`, and that report as `Defects:`). Clear `## Defects` as soon as it reports, then return; the next gate run starts from `## Rebase`. A failure with `repairs_left` 0 → print it and stop. Handle the owner's reply as review feedback, by `06-review.md`, then return once the fix lands; the next gate run starts from `## Rebase`. On success, `mark .mise gate done`.
