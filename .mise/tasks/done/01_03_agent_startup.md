# 01_03 Cheaper subagent startup

## Goal

Cut subagent cost: the `runner` runs on Sonnet without CLAUDE.md; the critic withholds MCP tools; `README.md` stops saying Opus runs the quality commands and names the critic's new last-round wait.

## Files to modify/create

- `agents/runner.md`
- `agents/critic.md`
- `README.md`

## Background

- Frontmatter today: `agents/runner.md:1-6` (`model: opus`, `disallowedTools: Edit, Write, NotebookEdit`), `agents/critic.md:1-7` (`model: opus`, `effort: high`, `disallowedTools: Edit, Write, NotebookEdit`).
- `README.md:3`: "Fresh-context Opus subagents read the code, plan, build mocks, implement, review, critique and run your quality commands."
- Design decisions (spec.md `## Design`, Agents and Docs):
  - Runner: `model: sonnet`, add `omitClaudeMd: true` (Claude Code v2.1.271+; ignored by older versions). Its prompt names the mise config, which holds every command it runs.
  - Critic: `disallowedTools: Edit, Write, NotebookEdit, mcp__*`. It reads only `spec.md`, `goals.md`, task files and the config, and follows no Skills & guides entry. `mcpServers` is ignored for plugin subagents, so `disallowedTools` with `mcp__*` (documented as "withhold every MCP tool from any server") is the mechanism.
  - Every other agent keeps MCP: the reviewer (`agents/reviewer.md:13`) and planner (`agents/planner.md:11`) follow Skills & guides entries, and the implementer, investigator, mock and runner run them or repro steps; any may need an MCP tool (e.g. a design-source skill). Do not edit `agents/planner.md` or `agents/reviewer.md`. No other agent's model or effort changes.
  - Task 01_02 makes `skills/next/steps/04-critic.md` put blocking findings from the critic's last round (the round whose `critic .mise` printed `rounds_left` 0) to the owner and stop, instead of dropping them. That is a new place the run waits, so `CLAUDE.md` requires `README.md` to state it, using the skill files' terms (critic, blocking findings).
  - `.claude-plugin/plugin.json` and `marketplace.json` descriptions ("Opus subagents that implement and review") stay true and are not edited. The version bump is in task 01_01.

## Guides

none

## Implementation details

1. Edit the two frontmatter blocks (runner, critic) as above. Leave body text unchanged.
2. `README.md:3`: reword so Opus subagents read the code, plan, build mocks, implement, review and critique, and a Sonnet subagent runs your quality commands. 
3. `README.md` step 4 (`**critic** runs rounds over the spec, when there is one.`): add that blocking findings left when its rounds run out are put to you. One clause; no mechanics (round counts, `driver.md`). Change nothing else in the README.

## Gotchas

- Claude Code ignores unrecognized frontmatter keys silently, so spell `omitClaudeMd` and `disallowedTools` exactly.
- Keep each agent's `description` unchanged: the driver dispatches from it.
- Do not add `omitClaudeMd` to agents that edit or judge code (implementer, reviewer, critic, planner, investigator, mock).

## Verification

No test covers agent frontmatter. Run `yarn prettier --check .`, `yarn typecheck`, `yarn test`. Substitute check: `grep -n "^model:\|^omitClaudeMd:\|^disallowedTools:" agents/*.md` shows `sonnet` and `omitClaudeMd: true` on runner only, `mcp__*` on critic only, every other agent on `opus`; `grep -n "Opus" README.md` no longer claims Opus runs the quality commands; `grep -n "critic" README.md` shows step 4 naming the wait for blocking findings left when rounds run out.
