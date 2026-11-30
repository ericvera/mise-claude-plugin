# 03_03 Cut repeated prose, the gate's `## Defects` record and the unrecognized-config question

## Goal

Remove skill prose that restates another file or `state.ts`, drop the gate's `## Defects` record, and drop the driver's question about config sections or lines setup does not define.

## Files to modify/create

- `skills/next/SKILL.md`
- `skills/next/steps/amendments.md`
- `skills/next/steps/04-critic.md`
- `skills/next/steps/07-gate.md`
- `README.md`

## Background

- mise is a Claude Code plugin made of markdown skill files. `skills/next/SKILL.md` is the driver's instructions; `skills/next/steps/*.md` are step files; `skills/next/scripts/state.ts` is the state engine, whose `amend .mise --critic` already fails when there is no spec ("unskip spec and critic").
- Line numbers below are from before task 03_02, which rewrote `SKILL.md`'s State commit line (about line 37) and touched `README.md:41`; locate lines by their text.
- Lines to change:
  - `SKILL.md:35`: "Re-run it after every `mark` and `critic`, finished task, fix round, amendment and planner, and act on the new `next_action` in the same turn."
  - `SKILL.md:46`: "`## Defects` → the open defects of a fix loop, acted on by `05-execute.md` and `07-gate.md`."
  - `SKILL.md:53`: the Route paragraph beginning "`in_flight` false and any `##` section, or any line outside the title and sections, in `.claude/mise-config.md` that … Config shape does not define → before routing, ask one question…".
  - `SKILL.md:64` (`## Subagents`): ends "On the reply, once the answers are folded in, spawn a new `planner` from the `Planner:` line, `Findings:` from `## Critic`."
  - `SKILL.md:97` (`## Stopping`): "Stop only at the goals approval and the review stage outside a hands-off run, the unrecognized config question in Route, a value only the owner holds, and wherever a step file says to stop."
  - `SKILL.md:103`: "Stops in the start step write no `## Stopped`." It restates `## Driver record`'s "Never write it while `in_flight` is false or during the start step."
  - `amendments.md:9`: "… Once it, or a planner re-spawned after its `Questions:`, reports without `Questions:`, `amend .mise`, adding `--critic` when there is a spec and the planner reports a `## Hard-to-undo` item it wrote. Nothing is re-approved, and no other amendment goes to the critic except through an unskipped spec."
  - `amendments.md:11`: "Read `## Amendments` only when re-answering skip conditions and when writing `review.md`."
  - `04-critic.md:6`: "… Once any planner spawned with these `Findings:`, a re-spawn after `Questions:` included, reports without `Questions:`, mark them `fixed`."
  - `07-gate.md:9` (`## Run`): opens with two sentences on a `## Defects` left by an interrupted repair, then "Then re-run `report`." and later "Every one in that fresh report's `gate.passed`".
  - `07-gate.md:11`: "A failure with `repairs_left` above 0 → replace `## Defects` in `driver.md` with the runner's report of the failure, `gate .mise repair`, then one implementer (`Fix scope:`, and that report as `Defects:`). Clear `## Defects` as soon as it reports, then return; …"
  - `README.md:39`: last sentence "Anything else in `.claude/mise-config.md` is called out once per conversation, before a run starts, with an offer to remove it, and setup removes it."
  - `README.md:45`: "The run waits for you at **goals** and **review**, at the unrecognized config question, and whenever it needs an answer only you hold."
- `05-execute.md`'s use of `## Defects` stays. `skills/next/setup.md:3` still removes undefined sections and lines on a re-run; it does not change.
- Repo rules (`/Users/eric/Code/mise-claude-plugin/CLAUDE.md`): every instruction appears once; direct, imperative; README states only terms and must change when a config section, a step or a wait changes. `version` is already 3.2.0 on this branch and unshipped: do not bump it.

## Guides

none

## Implementation details

1. `SKILL.md:35` → "Re-run it after every state command and every subagent, and act on the new `next_action` in the same turn."
2. `SKILL.md:46` → "acted on by `05-execute.md`." (drop "and `07-gate.md`").
3. Delete the `SKILL.md:53` Route paragraph entirely.
4. `SKILL.md` `## Subagents`: after the `Planner:` re-spawn sentence, add "A re-spawned planner's report stands in for the report of the planner it replaces."
5. `SKILL.md:97`: remove "the unrecognized config question in Route, ".
6. Delete `SKILL.md:103`.
7. `amendments.md:9`: "Once it, or a planner re-spawned after its `Questions:`, reports without `Questions:`" → "Once it reports without `Questions:`". End the paragraph at "Nothing is re-approved." (drop the clause after it).
8. Delete `amendments.md:11`.
9. `04-critic.md:6`: "Once any planner spawned with these `Findings:`, a re-spawn after `Questions:` included, reports without `Questions:`, mark them `fixed`." → "Once that planner reports without `Questions:`, mark them `fixed`."
10. `07-gate.md` `## Run`: delete the two opening sentences about an interrupted repair's `## Defects` and "Then re-run `report`."; change "that fresh report's `gate.passed`" to "the report's `gate.passed`". The paragraph then starts "The gate's commands are…".
11. `07-gate.md:11`: → "A failure with `repairs_left` above 0 → `gate .mise repair`, then one implementer (`Fix scope:`, and the runner's report of the failure as `Defects:`). Once it reports, return; the next gate run starts from `## Rebase`." Keep the rest of the paragraph.
12. `README.md:39`: delete the last sentence. `README.md:45`: remove ", at the unrecognized config question".
13. Run `yarn prettier --write` on the five files.

## Gotchas

- Do not touch `05-execute.md` or `setup.md`.
- Do not add rationale for any cut.
- `grep -rn "Defects" skills agents` afterwards must show `## Defects` only in `SKILL.md`'s Driver record and `05-execute.md` (plus the `Defects:` prompt term in `06-review.md`, `07-gate.md` and `agents/implementer.md`, which stays).

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` pass (no test covers prose).
- Substitute check: `grep -rn "unrecognized\|re-spawn\|Read \`## Amendments\`\|interrupted repair\|Stops in the start step" skills agents README.md` finds only the new `## Subagents` sentence (if it uses "re-spawned").
