# Gate

## Rebase

Rebase onto the latest base with `git fetch origin <base>` and `git rebase origin/<base>`, then force-push the rebased branch with `push .mise`. A conflict → `git rebase --abort` and stop, naming the conflicting files and asking the owner to rebase by hand, then run `/mise:next`. A failed push → relay it and stop.

## Run

The gate's commands are the config's `Check` and `Unit tests`, then the e2e suite, named `e2e`, when a `required` Skills & guides entry names one. Every one in the report's `gate.passed` → `mark .mise gate done`. Otherwise spawn one `runner` on those not in it, the e2e suite through its entry and never directly. After the runner, `gate .mise pass` the names of the commands that passed, each name one quoted argument, as in `gate .mise pass "Unit tests"`.

A failure with `repairs_left` above 0 → `gate .mise repair`, then one implementer (`Fix scope:`, and the runner's report of the failure as `Defects:`). Once it reports, return; the next gate run starts from `## Rebase`. A failure with `repairs_left` 0 → print it and stop. Handle the owner's reply as review feedback, by `06-review.md`, then return once the fix lands; the next gate run starts from `## Rebase`. On success, `mark .mise gate done`.
