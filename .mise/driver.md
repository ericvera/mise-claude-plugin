## Stopped

Waits for: answer

We investigated how the review works today: one reviewer per slice covers spec misses, bugs, security, tests, leftovers and stale docs, and the owner can already run `/code-review` at the review stage. We need three calls from you before we propose the change.

1. Which perspectives review each slice in the execute step?
   - a. Two lenses: correctness (spec misses, bugs, security) and coverage (tests, leftovers, stale docs), splitting today's reviewer; about 2x review tokens
   - b. Three lenses: correctness, security, coverage; about 3x review tokens
   - c. Keep the single reviewer
2. How does the built-in code-review skill fit?
   - a. Stays owner-invoked at the review stage, as today
   - b. Opt-in config entry: once the lenses pass, it runs once over the whole range, read-only, and its findings join `## Defects`
   - c. Replaces mise's own reviewer
3. Do quality and simplification findings, excluded today, come in?
   - a. No
   - b. Yes, as minor findings only, never blocking

Recommend: 1a,2b,3a (reply `rec` to take all)

Once you answer, we fold it into the goals and bring you a proposal to approve.
