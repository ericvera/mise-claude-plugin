# 02_01 Unattended steps run in a step subagent

## Goal

The driver (`skills/next/SKILL.md`) no longer runs the spec, critic, execute and gate steps in its own context. It hands each to one new `mise:step` subagent that runs that step file, spawns the mise agents itself as nested subagents, and returns one status line or the stop to put to the owner. The driver keeps the goals and review conversations, printing every stop and the `/clear` line. Why: `/clear` cannot be triggered programmatically, so on an unattended run only a smaller driver context saves tokens.

## Files to modify/create

- `agents/step.md` (create)
- `skills/next/SKILL.md`
- `skills/next/steps/07-gate.md`
- `README.md`

## Background

- Amendment text: `.mise/spec.md` `## Amendments`, entry 2026-11-27.
- Prior tasks of this run (all committed): `.mise/driver.md` with `## Critic`, `## Defects`, `## Close`, `## Stopped` (`SKILL.md:164-168`, `:204-216`); the bare-invocation rule (`SKILL.md:177`); the `/clear` line (`SKILL.md:210-214`); engine commands `critic .mise`, `gate .mise pass|repair` (`skills/next/scripts/state.ts`). None of these change.
- `report` prints `next_action` (`step:<name>`) and `step_file` (`state.ts:444-446`). The four steps that need no owner are `step:spec`, `step:critic`, `step:execute`, `step:gate`. Goals, review and close stay with the driver; start has no `next_action` of its own (it runs from Route, `SKILL.md:176`).
- Agent file pattern: frontmatter `name`, `description`, `model`, optional `effort`, `disallowedTools` (`agents/runner.md:1-7`); body opens "You are a fresh-context subagent who …. Your prompt names …" and ends with a report format (`agents/runner.md:9-15`). The `description` lists what its prompt names, because the driver dispatches from it (`CLAUDE.md`, Editing skill files).
- `CLAUDE.md`: a subagent gets one agent file as instructions plus the paths its prompt names; `${CLAUDE_SKILL_DIR}` is substituted in `SKILL.md` only, so dispatched agents get absolute paths. Every instruction appears once, in the file whose role acts on it. The step agent therefore reads `SKILL.md` (named by the skill directory in its prompt) for the rules it shares with the driver, rather than `agents/step.md` restating them.
- Claude Code docs (https://code.claude.com/docs/en/sub-agents.md, "Let subagents spawn their own subagents" and "Available tools"): a subagent may spawn subagents up to three layers below the main conversation; `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` lowers it (`1` turns nesting off); at the limit the `Agent` tool is withheld from every non-fork subagent. Omitting `tools` inherits every tool, `Agent` included. A nested subagent with its own `model` runs on it, so the mise agents keep their pinned models. Driver (main) → step agent (layer 1) → mise agents (layer 2) fits the default.
- `SKILL.md:134` `allowed-tools` pre-approves only `node ${CLAUDE_SKILL_DIR}/scripts/state.ts push .mise`, the gate's force push, for the skill running in the main conversation. Nothing shows that pre-approval reaches a subagent, and plugin subagents ignore `permissionMode` (docs, "Plugin subagent restrictions"). So the gate's rebase and push stay with the driver.

Design decisions:

1. New agent `agents/step.md`, `name: step`, `model: opus` (Opus capacity is preferred over the session model for orchestration; the driver stays on the session model), no `effort`, no `tools`/`disallowedTools` (it writes `driver.md`, `goals.md`, `spec.md` amendments and `.claude/common-oversights.md`, commits, and needs `Agent`). It keeps CLAUDE.md.
2. Its prompt names: the step file's absolute path (for the gate, its `## Run` section), the skill directory's absolute path, the mise config's absolute path, and, when the driver's invocation carries the owner's reply, `Reply:` with that text verbatim.
3. The step agent reads `SKILL.md` and follows its State, Driver record, Subagents, Questions and Stopping sections as the driver would, `${CLAUDE_SKILL_DIR}` meaning the skill directory from its prompt. It skips Arguments, Load, Route and Output, and never prints the `/clear` line (the driver does). It runs from the repository root, so `<command> .mise` works unchanged.
4. One step agent per step: it returns once `report`'s `next_action` names a different step, or where the step file says to stop or (gate) to return. It writes `## Stopped` itself per `SKILL.md` Stopping and commits it, so the stop is on disk before the driver sees it.
5. Report, one of: the status line `<step>: <what ran> — <result>` (plus anything the step file says to show the owner, e.g. `06-review.md`'s pattern count, on following lines); `Stop:` then the text it wrote under `## Stopped`, without the `Waits for:` and `Planner:` lines; or exactly `No Agent tool` when `Agent` is missing from its tools, before it reads or changes anything.
6. Driver side, new `SKILL.md` section `## Step agent` (Route's last bullet sends the four steps there; every other `next_action` still reads `step_file`):
   - Spawn one `mise:step` with the prompt above. Its report → print the status line (and any following lines), re-run `report`, act on `next_action` in the same turn.
   - `Stop:` → `## Stopped` is already written and committed: print the text, then the `/clear` line, and stop. Do not write `## Stopped` again.
   - A reply (Route's in-flight-with-description case, once judged a reply and not new work) to a stop in one of these four steps → spawn the step agent with `Reply:`; do not handle the reply in the driver.
   - `step:gate` without a reply → run `07-gate.md` `## Rebase` yourself, then spawn the step agent naming `## Run`. With a reply → skip `## Rebase`, name `## Run`. One-line rationale: the `push .mise` pre-approval covers the driver only.
   - `No Agent tool` (nesting turned off) → run the step file yourself, as before this change, and skip the step agent for the rest of the conversation.
   - `Subagents` (`SKILL.md:182`) keeps its seven-agent list; do not add `step` there, so a step agent following that section never spawns another step agent.
7. `07-gate.md` splits into `## Rebase` (the current first three sentences: fetch, rebase, `push .mise`, the conflict stop, the failed-push stop) and `## Run` (from "Then re-run `report`" on). In `## Run`, after the repair implementer reports and `## Defects` is cleared, return instead of "run the gate once more from the rebase": the next gate run starts again from `## Rebase` (the driver re-runs `report`, still `step:gate`). Likewise "the gate runs again from the rebase once the fix lands" becomes "from `## Rebase`". `## Rebase` ends handing off to `## Run`. Keep every other rule as is.
8. Intro paragraph of `SKILL.md` (`SKILL.md:139`): the driver hands spec, critic, execute and gate to a step agent. Keep it to one clause.
9. `README.md:3`: the driver, on your session model, talks with you and routes the work, hands spec, critic, execute and gate each to an Opus step subagent that runs its subagents, and reads no code itself. No other README change: no step, section or wait changes.
10. `version` stays 3.1.0 (`.claude-plugin/plugin.json`; `origin/main` is 3.0.2, so this unreleased bump covers the change).

## Guides

none

## Implementation details

1. Create `agents/step.md` per decisions 1–5. Description: `mise's step runner, dispatched only by /mise:next, never for other work. Its prompt names a step file (for the gate, its `## Run` section), the skill directory, the mise config, and on the owner's reply a `Reply:`.` Body, direct and imperative: the `No Agent tool` check first; read the config and `SKILL.md` and follow the named sections; run `report .mise` and act on the step file (only the named section), a `Reply:` being the owner's reply to `## Stopped`; read a sibling step file only where the step file sends you to it (e.g. `06-review.md` for execute's and gate's replies, `amendments.md`); return per decision 4; never print to or ask the owner; report per decision 5, facts only.
2. `SKILL.md`: intro clause (decision 8); Route last bullet becomes: the four `next_action`s → `## Step agent`; otherwise read `step_file` as today. Add `## Step agent` after `## Subagents` per decision 6.
3. `07-gate.md` per decision 7.
4. `README.md:3` per decision 9.
5. Run `yarn prettier --write` on the four files if `--check` flags them.

## Gotchas

- Do not restate in `agents/step.md` any rule `SKILL.md` already holds (commit after `mark`, `## Stopped` format, question format, slices and batches); point to the section.
- The `/clear` line stays printed by the driver only; the step agent's `Stop:` text must not include it.
- The bare-invocation rule (`SKILL.md:177`) runs in the driver before any step agent is spawned; leave it in Route.
- Spawning the step agent while `next_action` is `step:goals`, `step:review` or `step:close` is wrong: goals and review wait for the owner, and close runs `git push`; only the four named steps go to it.
- Spawn nested mise agents in the foreground (the step agent's report must come after its work).
- Keep `disable-model-invocation: true` and `allowed-tools` in `SKILL.md` unchanged.
- One term per concept: call it the "step agent" in prose, `mise:step` as the `subagent_type`, and use the step names spec, critic, execute, gate, and the artifact names, exactly.

## Verification

No test covers skill prose or agent frontmatter. Run `yarn prettier --check .`, `yarn typecheck`, `yarn test` (all green, unchanged count).

Substitute checks:
- `grep -n "^name:\|^model:\|^tools:\|^disallowedTools:" agents/step.md` shows `name: step`, `model: opus`, and no `tools`/`disallowedTools` line.
- `grep -n "step agent\|mise:step" skills/next/SKILL.md` shows the Route bullet and `## Step agent`; `grep -n "mise:<agent>" skills/next/SKILL.md` still lists seven agents without `step`.
- `grep -n "^## " skills/next/steps/07-gate.md` shows `## Rebase` then `## Run`; `grep -n "once more from the rebase" skills/next/steps/07-gate.md` finds nothing.
- Walk these against the prose and confirm each resolves to one action: (a) bare `/mise:next` at `step:critic` → driver spawns step agent, prints its status line, re-runs `report`, spawns another for `step:execute`; (b) the step agent at execute hits a planner's `Questions:` → writes `goals.md` `## Open questions` and `## Stopped` with `Planner:`, commits, returns `Stop:`; driver prints it and the `/clear` line; (c) the owner's reply to (b) after `/clear` → driver spawns step agent with `Reply:`, which spawns the planner from the `Planner:` line; (d) `step:gate` → driver rebases and pushes, step agent runs `## Run`, a failure with a repair left → repair implementer, step agent returns, driver re-runs `report` and rebases again; (e) `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1` → step agent reports `No Agent tool`, driver runs the step file itself for the rest of the conversation.
