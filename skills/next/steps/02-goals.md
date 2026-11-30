# Goals

Work on a `fix/<slug>` branch is **hands-off eligible** while the config's `## Hands-off` has `Bug fixes`. Once `goals.md` has `## Investigation`, answer the skip conditions below. An eligible fix is a **hands-off fix** while it skips spec, and after goals while `driver.md` has `## Hands-off`.

1. `goals.md` has no `## Investigation` yet → spawn an `investigator` on it, and write its report there under `## Investigation`.
2. Read `goals.md` for contradictions, unstated assumptions, and scope the description leaves open. Each point that needs the owner's call becomes a question below, and so do the repro steps of a bug the investigator could not reproduce. Everything else becomes an edit to `goals.md`. An owner instruction for the close step in the start step's description → write it to `driver.md` under `## Close`.
3. A question remains → write it to `goals.md` under `## Open questions`, then ask one round at a time, in SKILL.md's question format. Ask about the owner's calls, the edge cases and error behavior the spec would otherwise have to guess at, and what is out of scope. For a hands-off fix, ask only the repro steps of a bug the investigator could not reproduce, which fix to take when `## Investigation` lists two or more plausible fixes with different behavior, and a value only the owner holds. Resolve every other point by inference.
4. Fold the answers into `goals.md`, clearing `## Open questions`, and record under `## Assumptions` every inference you made instead of asking. A bug fix's `goals.md` also records the repro steps, the expected behavior, and where its regression test goes.
5. The config's Mock conditions match and `.mise/mock/` does not exist yet → spawn a `mock` on `.mise/mock/`. Record what it had to guess under `## Assumptions`. The owner's feedback on the mock goes to a new `mock` as `Feedback:`, and the proposal below is printed and asked again. For a hands-off fix, build no mock, and when the Mock conditions match, record under `## Assumptions` that none was built.
6. Answer the skip conditions again. A fix that is no longer a hands-off fix → first ask the full round by item 3 and build the mock by item 5. Write at most 3 lines to `goals.md` under `## Proposal`, covering the issue, the fix or approach you propose, and what the run will skip. Print them with the path of the mock's `index.html` when there is one, and ask "Approve, or what should change?" Feedback, questions and silence are not approval. On approval, `mark .mise <step> skipped` for each skip `## Proposal` names, then `mark .mise goals done`. For a hands-off fix, instead write `## Hands-off` `on` to `driver.md`, mark the skips and `mark .mise goals done` without asking, and print the proposal as an update. For an eligible fix that does not skip spec, the brief says the fix is too big to run hands-off, and on approval the run continues without `## Hands-off`.

## Skip conditions

Every step runs except these:

- Skip **spec** when the work fits one implementer's context (roughly one module, no schema or API change, no new concept) and touches nothing hard to undo.
- Skip **critic** when spec is skipped.
