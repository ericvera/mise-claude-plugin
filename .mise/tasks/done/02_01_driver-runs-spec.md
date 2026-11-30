# 02_01 The driver runs the spec step itself

## Goal

The driver runs the spec step itself instead of handing it to a step agent. Only critic, execute and gate go to a `mise:step` agent. The spec step spawns just one planner, so a step agent costs far more than the driver context it saves.

## Files to modify/create

- `skills/next/SKILL.md`
- `README.md`

## Background

- mise is a Claude Code plugin made of markdown skill files. The driver (`skills/next/SKILL.md`) reads the state from `node skills/next/scripts/state.ts report .mise`, which returns `next_action` (for a step, `step:<name>`) and `step_file` (the step's file in `skills/next/steps/`). `step_file` is reported for every step, spec included (`skills/next/scripts/state.ts:460`), so the state engine needs no change.
- Today `SKILL.md` hands four steps to a step agent:
  - `SKILL.md:14`: "run the step it names or hand spec, critic, execute and gate to a step agent".
  - `SKILL.md:59` (`## Route`): "`next_action` `step:spec`, `step:critic`, `step:execute` or `step:gate` → `## Step agent`."
  - `SKILL.md:60`: "Otherwise read the file the report's `step_file` names, fresh each time, and act on it." Once `step:spec` is gone from line 59, spec falls through to this line, which is the behavior wanted.
- `skills/next/steps/03-spec.md` is two lines: spawn a `planner` on `goals.md`, then `mark .mise spec done`. A planner's `Questions:` report is handled by `SKILL.md` `## Subagents` (line 64), which the driver already follows. Nothing in `03-spec.md` changes.
- `agents/step.md` is generic (it names "a step file", never which steps), so it does not change.
- `README.md:3` says the driver "hands spec, critic, execute and gate each to an Opus step subagent that runs its subagents". It must stop naming spec.
- Repo rules (`/Users/eric/Code/mise-claude-plugin/CLAUDE.md`): every instruction appears once; one term per concept (steps are start, goals, spec, critic, execute, review, gate, close); README states only terms, never mechanics. Any user-visible change bumps `version` in `.claude-plugin/plugin.json`: it is already `3.2.0` on this branch against `3.1.0` on `main`, so this unreleased change ships in 3.2.0 and needs no further bump.

## Guides

none

## Implementation details

1. `SKILL.md:14`: change "hand spec, critic, execute and gate to a step agent" to "hand critic, execute and gate to a step agent".
2. `SKILL.md:59`: change to "`next_action` `step:critic`, `step:execute` or `step:gate` → `## Step agent`."
3. `README.md:3`: change "hands spec, critic, execute and gate each to an Opus step subagent" to "hands critic, execute and gate each to an Opus step subagent". Leave the rest of the sentence as is.
4. Run `yarn prettier --write skills/next/SKILL.md README.md`.

## Gotchas

- Do not add a sentence explaining why spec runs in the driver; the rationale belongs in `spec.md`'s amendment only.
- Do not touch `skills/next/scripts/state.ts` or its tests: `next_action` stays `step:spec`, and `state.test.ts:253` and `:829` assert that.
- Do not bump `version` again.

## Verification

- `yarn prettier --check .`, `yarn typecheck` and `yarn test` pass.
- No test covers skill prose. Substitute check: `grep -rn "step:spec\|hand spec\|hands spec" skills agents README.md` returns nothing, and `grep -n "step:critic" skills/next/SKILL.md` shows line 59 naming only critic, execute and gate.
