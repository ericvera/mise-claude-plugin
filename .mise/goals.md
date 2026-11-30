based on the latest research, it seems like having multiple agents review the changes with different focus or perspective is advisable/desirable. Claude code also includes a code-review skill. What would be an optimal combination and how coul dwe integrate it into mise?

## Investigation

Not a bug fix; nothing to reproduce. Paths are under the repository root.

1. One `reviewer` per slice today. The `checks` round spawns them all at once and the fix-round rules follow (skills/next/steps/05-execute.md:5-9). The step runs inside a `mise:step` agent (skills/next/SKILL.md:57, agents/step.md:12-15); SKILL.md:64 sends slices "to the subagents `05-execute.md` names". More perspectives means changing 05-execute.md, not the driver.
2. agents/reviewer.md:15-25 is the only reviewer. One agent covers spec misses and breakage, bugs and security, test coverage, Guides, common oversights, leftovers found by grep, and stale docs on the first slice only. Line 25: "Report no other convention and no cosmetic nit", so quality and simplification are excluded. Model opus, effort high (reviewer.md:4-5).
3. Allowed agents are listed in skills/next/SKILL.md:62. A new perspective agent means a new file under agents/, adding it to that list, and a `description` naming what its prompt names.
4. state.ts sets slicing and rounds: `checks()` gives range, slices and fix_rounds_left (skills/next/scripts/state.ts:392-413), SLICE=20 and FIX_ROUNDS=2 (:61-64). Perspectives per slice need no state change. A perspective field in `checks` changes the report shape and the tests at skills/next/scripts/state.test.ts:589-629 and :689-704.
5. The built-in `code-review` skill: max and ultra run only on explicit request, `--fix` writes to the working tree. `simplify` always applies fixes, which conflicts with the reviewer's read-only tools (reviewer.md:6) and its "fix none of them" rule (:11).
6. Owner-invoked review skills are already handled at the review stage: feedback is read and answered in the skill's format, and the skill never changes code itself (skills/next/steps/06-review.md:5). The owner can already run `/code-review` there.
7. Findings are `file:line — quote — problem — fix`, tagged blocking or minor, every blocking finding and at most 5 minor (reviewer.md:27). Rounds merge blocking findings into `## Defects` (05-execute.md:7-9). A new perspective reports in the same format so the merge still works.
8. "Every instruction appears once" while each agent file is self-contained: rules shared between perspectives cannot be restated across agent files.
9. Same run: README.md:51 (execute line) and `version` in .claude-plugin/plugin.json:5 (now 3.2.0). Nothing touches data, money or a schema.
10. Fixed by the code: reviewers fix nothing; review cost scales with slices; stale-docs and leftover checks run only on the first slice of an `origin/` range (reviewer.md:22-23); fix rounds are capped at 2 for all perspectives together (state.ts:61).
11. Conflict: bringing in `code-review`'s cleanups or `simplify` conflicts with reviewer.md:25 and the read-only reviewer.

## Decisions

- The built-in `code-review` skill is an opt-in config entry. When on, it runs alongside the lenses in every round of the execute step, as one more reviewer, read-only, never with `--fix`. Its blocking findings join `## Defects` in the same merge as the lenses' findings, duplicates dropped (owner, 2b1).
- The fix-round cap stays at 2 and is not configurable (owner, 4a).
- Minor findings are fixed, not dropped. Reviewers also report quality and simplification points, as minor findings (owner: "we should fix those", to reduce what the owner fixes at review).

## Assumptions

- Two lenses review each slice in the execute step, splitting today's reviewer: correctness (spec misses and breakage, bugs, security) and coverage (tests, leftovers, stale docs). The owner saw this as 1a in the diagram and the work summary and did not object.
- The existing `reviewer` agent becomes the correctness lens; the coverage lens is a new agent file. Both report in today's finding format.
- Guides and common oversights stay with the correctness lens.
- The config entry holds the `code-review` effort level; absent means the pass does not run. `max` and `ultra` are not accepted.
- `code-review` runs once per round over the whole range, not per slice.
- With the config entry absent, the run behaves as the two lenses alone.

- Minor findings join `## Defects` and go to the implementer with the blocking findings. A round with only minor findings still triggers a fix round, but only the first: after that, a further round runs only for a blocking finding or an unfixed blocking defect. This keeps a stream of new nits from using both rounds.
- Minor findings still open when the execute step ends are carried into `review.md` under their own heading, so the owner sees them at the review stage. They never stop the run on their own.
- The cap of 5 minor findings per reviewer per slice stays.

## Out of scope

- The `simplify` skill, and any reviewer that edits code.
- A configurable fix-round cap, and any change to slicing or to the `checks` report shape.
- The owner-invoked review skills at the review stage, which stay as they are.

## Proposal

- Issue: one reviewer per slice covers every concern, its minor findings are dropped, and the built-in `code-review` runs only when the owner invokes it at the review stage.
- Approach: split the reviewer into a correctness lens and a coverage lens that run on every slice, add an opt-in config entry that runs `code-review` alongside them in every round, and merge all findings into one `## Defects` list. Minor findings, now including quality and simplification points, are fixed in the fix rounds, and any left open are listed in `review.md`. README and plugin version updated.
- Skips: none. The run writes a spec and runs the critic, since this adds an agent and a config entry.
