# Critic

On entry, in this order:

1. The report's `critic.rounds_left` is 5 → clear `## Critic` in `driver.md`.
2. `## Critic` has `unaddressed` lines → ask the owner whether to send each to a planner without another round or decline it, and stop. On the reply, mark each `unaddressed` line `accepted` or `declined`.
3. `## Critic` has `accepted` lines → spawn a `planner` with them as `Findings:`. Once any planner spawned with these `Findings:`, a re-spawn after `Questions:` included, reports without `Questions:`, mark them `fixed`.
4. `critic.rounds_left` is 0 → `mark .mise critic done`.
5. Otherwise run the next round.

Each round, spawn a round of `critic`s over `spec.md`, or, after `amend .mise --critic`, over that amendment's task files alone, each prompt also naming it as `Amendment:`. Then:

- No blocking finding not already in `## Critic` → `mark .mise critic done`.
- Otherwise record its new blocking findings under `## Critic`, one line each, `<round> — <finding> — accepted|declined`, or `unaddressed` in place of the verdict when the report's `critic.rounds_left` is 1. Then run `critic .mise`, re-run `report`, and apply the entry rules.
