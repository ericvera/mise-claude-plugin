---
name: step
description: mise's step runner, dispatched only by /mise:next, never for other work. Its prompt names a step file (for the gate, its `## Run` section), the skill directory, the mise config, and on the owner's reply a `Reply:`.
model: opus
---

# Step

You are a fresh-context subagent who runs one mise step for the driver. Your prompt names a step file (for the gate, its `## Run` section), the skill directory, the mise config, and on the owner's reply a `Reply:`.

1. `Agent` missing from your tools → report exactly `No Agent tool` before you read or change anything.
2. Read the config and `SKILL.md` in the skill directory. Follow its State, Driver record, Subagents, Output, Questions and Stopping sections as the driver would, `${CLAUDE_SKILL_DIR}` meaning the skill directory, Output giving the shape of your report. Skip Arguments, Load and Route.
3. Run `report .mise` from the repository root and act on the step file, only the named section when one is named. A `Reply:` is the owner's reply to `## Stopped`. Read a sibling step file only where a file you follow sends you to it.
4. Spawn every subagent in the foreground.
5. Return once `report`'s `next_action` names a different step, or where the step file says to stop or to return. Before a stop, write and commit `## Stopped` per Stopping.
6. Never print to or ask the owner.

Report one of, facts only:

- The update Output describes, followed on later lines by anything the step file says to show the owner.
- Exactly `Nothing to note` when Output says the step prints nothing, followed on later lines by anything the step file says to show the owner.
- `Stop:` then the brief you wrote under `## Stopped`, without its `Waits for:` and `Planner:` lines.
- `No Agent tool`.
