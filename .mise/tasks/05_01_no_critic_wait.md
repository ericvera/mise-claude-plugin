# 05_01 No critic wait

## Goal

When the critic's last round (the one recorded while the report's `critic.rounds_left` is 1) still raises new blocking findings, the run no longer stops for the owner. Those findings are marked `declined` in `driver.md` `## Critic`, kept in a new `driver.md` section `## Open findings`, carried by the review step into `review.md` as open findings, and the critic is marked done. The `unaddressed` status is removed. README drops the critic wait.

## Files to modify/create

- `skills/next/steps/04-critic.md`
- `skills/next/steps/06-review.md`
- `skills/next/SKILL.md`
- `README.md`

## Background

This is a Claude Code plugin made of Markdown instruction files ("skill files") read by an LLM driver, plus a TypeScript state engine. No test reads the Markdown.

- `skills/next/steps/04-critic.md` (whole file, 15 lines) runs the critic step. Today: entry rule 2 (line 6) stops and asks the owner about `unaddressed` lines in `## Critic`; line 14 records a round's new blocking findings as `accepted|declined`, or `unaddressed` when the report's `critic.rounds_left` is 1 (the last round: `critic .mise` runs after recording, and then `rounds_left` is 0). `unaddressed` appears nowhere else outside `.mise/`.
- `.mise/driver.md` is the driver record. `skills/next/SKILL.md:40-47` (`## Driver record`) lists its sections, each with who writes and who acts on it. Each section is present only while it holds something; each write replaces a whole section. `SKILL.md:37` commits `.mise` after every `driver.md` write, so no new commit rule is needed.
- `04-critic.md` entry rule 1 clears `## Critic` at the start of every critic pass (`critic.rounds_left` 5), including an amendment's pass (`amend .mise --critic`). Findings kept only in `## Critic` would be lost before review, and `review.md` is rewritten from its sources whenever a task is missing from it (`06-review.md:3`). That is why the open findings go in their own section, which no critic pass clears: it is removed only with `.mise` at close.
- `skills/next/steps/06-review.md:3` writes `review.md`: one line per task, then the open assumptions from `goals.md` and `spec.md`, and the amendments so far, at most 60 lines. Close (`08-close.md`) builds the PR description from `review.md`, so open findings reach the PR with no change there.
- The critic step runs inside a `mise:step` subagent (`agents/step.md`); with no stop left in `04-critic.md`, it always returns a status line. `agents/step.md` needs no change.
- `README.md:45` (waits sentence) contains `, at the blocking findings left when the **critic**'s rounds run out`; `README.md:50` (step 4) ends `, and puts to you any blocking findings left when its rounds run out.`
- `version` in `.claude-plugin/plugin.json` is already 3.1.0 on this branch over main's 3.0.2 and unreleased; leave it.
- Design decision (amendment 2026-11-28): every new blocking finding of the last round goes to `## Open findings`, whatever the driver's verdict would have been; no owner stop.

## Guides

none

## Implementation details

1. `04-critic.md`:
   - Delete entry rule 2 and renumber: 1 clear `## Critic` at `rounds_left` 5; 2 `accepted` lines → planner; 3 `rounds_left` 0 → `mark .mise critic done`; 4 otherwise next round.
   - Line 14 becomes: otherwise record its new blocking findings under `## Critic`, one line each, `<round> — <finding> — accepted|declined`; when the report's `critic.rounds_left` is 1, mark each `declined` and also add it to `## Open findings` (append to the section's existing lines, rewriting the whole section). Then run `critic .mise` and apply the entry rules.
   - Do not clear `## Open findings` anywhere in this file.
2. `SKILL.md` `## Driver record`: add, in alphabetical position after `## Defects`, `` - `## Open findings` → blocking findings the critic's rounds ran out on, written by `04-critic.md`, acted on by `06-review.md`. `` Change nothing else in `SKILL.md`.
3. `06-review.md:3`: after "then the open assumptions from `goals.md` and `spec.md`," add "the open findings in `driver.md` `## Open findings`," keeping the rest of the sentence and the 60-line cap.
4. `README.md`: delete the critic clause from the waits sentence (line 45), leaving "…at **goals** and **review**, at the unrecognized config question, and whenever…". Step 4 becomes `4. **critic** runs rounds over the spec, when there is one.` No other README change.

## Gotchas

- CLAUDE.md: one term per concept; every instruction appears once, in the file whose role acts on it. Do not restate the open-findings rule in `SKILL.md` beyond its Driver record line, and do not mention it in `08-close.md` or `agents/step.md`.
- The README states only steps, config sections and where the run waits; do not add a sentence about open findings there.
- Do not touch `.mise/` files or `skills/next/scripts/state.ts`.
- Write terse imperative prose matching the surrounding lines; no rationale.

## Verification

No test covers skill prose. Run `yarn prettier --check .`, `yarn typecheck`, `yarn test`; all stay green.

Substitute checks:

- `grep -rn "unaddressed" skills agents README.md CLAUDE.md` finds nothing.
- `grep -rn "Open findings" skills agents` finds it only in `SKILL.md` (Driver record line), `04-critic.md` (the last-round rule) and `06-review.md` (line 3).
- `grep -n "critic" README.md` finds no "rounds run out" text.
- `04-critic.md` has exactly four numbered entry rules and no "stop" or "ask the owner".
- Walk through: the round recorded at `rounds_left` 1 returns two new blocking findings → both written `declined` in `## Critic` and added to `## Open findings`; `critic .mise` prints `rounds_left` 0; entry rules: no `accepted` lines → `mark .mise critic done`, no stop. Then an amendment's critic pass clears `## Critic` (rule 1) but `## Open findings` remains, and `review.md` lists both findings.
