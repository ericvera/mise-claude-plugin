# Critic

On entry, in this order:

1. The report's `critic.rounds_left` is 5 → clear `## Critic` in `driver.md`.
2. `## Critic` has `accepted` lines → spawn a `planner` with them as `Findings:`. Once any planner spawned with these `Findings:`, a re-spawn after `Questions:` included, reports without `Questions:`, mark them `fixed`.
3. `critic.rounds_left` is 0 and `## Critic` has no `unaddressed` line → `mark .mise critic done`.
4. Otherwise run the next round.

Each round, run `critic .mise`, then spawn a round of `critic`s over `spec.md`, or, after `amend .mise --critic`, over that amendment's task files alone, each prompt also naming it as `Amendment:`. Then:

- No blocking finding not already in `## Critic` → `mark .mise critic done`.
- That round's `critic .mise` printed `rounds_left` 0 → write its new blocking findings under `## Critic` as `unaddressed`, ask the owner whether to send each to a planner without another round or decline it, and stop. On the reply, mark each `unaddressed` line `accepted` or `declined`, then apply the entry rules.
- Otherwise record its new blocking findings under `## Critic`, one line each, `<round> — <finding> — accepted|declined`. Any line `accepted` → apply entry rule 2. Otherwise run the next round.
