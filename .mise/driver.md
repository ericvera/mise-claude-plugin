## Stopped

Waits for: answer

The owner's `/simplify` run produced 10 wording-only fixes, applied in b362d3a, and 5 findings held back because they change behavior. We need to know which of the 5 to take; each one taken runs as an amendment.

1. Report "a fix round has run" from `state.ts` instead of the prose test "`fix_rounds_left` is below 2" (changes the `checks` report shape, which goals put out of scope). Recommended.
2. Spawn `coverage` once per round instead of once per slice.
3. Skip the re-review after a fix round that fixed only minor findings.
4. Drop the lenses' quality bullets when `simplify` already ran.
5. Validate the `## Code review` level before spawning the `code-reviewer`.

A reply of numbers takes those; `/mise:next ship` ends the review stage with none of them.

Follow-up offer (owner asked for the cheapest sequence): `simplify` alone first; then one first round with `reviewer` per slice plus `coverage` and `code-reviewer` once each over the whole range, all at once; one fix round for everything; a later round only when the first had a blocking finding, and with `reviewer` alone. This takes held-back items 1, 2 and 3 and reverses the owner's 2b1 (code-review in every round). A reply of `go` takes it as one amendment.
