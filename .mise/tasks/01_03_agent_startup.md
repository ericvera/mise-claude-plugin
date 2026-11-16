# 01_03 Cheaper subagent startup

## Goal

Cut subagent cost: the `runner` runs on Sonnet without CLAUDE.md; the critic, planner and reviewer withhold MCP tools; `README.md` stops saying Opus runs the quality commands.

## Files to modify/create

- `agents/runner.md`
- `agents/critic.md`
- `agents/planner.md`
- `agents/reviewer.md`
- `README.md`

## Background

- Frontmatter today: `agents/runner.md:1-6` (`model: opus`, `disallowedTools: Edit, Write, NotebookEdit`), `agents/critic.md:1-7` and `agents/reviewer.md:1-7` (`model: opus`, `effort: high`, `disallowedTools: Edit, Write, NotebookEdit`), `agents/planner.md:1-5` (`model: opus`, no `disallowedTools`).
- `README.md:3`: "Fresh-context Opus subagents read the code, plan, build mocks, implement, review, critique and run your quality commands."
- Design decisions (spec.md `## Design`, Agents and Docs):
  - Runner: `model: sonnet`, add `omitClaudeMd: true` (Claude Code v2.1.271+; ignored by older versions). Its prompt names the mise config, which holds every command it runs.
  - Critic, reviewer: `disallowedTools: Edit, Write, NotebookEdit, mcp__*`. Planner: add `disallowedTools: mcp__*`. `mcpServers` is ignored for plugin subagents, so `disallowedTools` with `mcp__*` (documented as "withhold every MCP tool from any server") is the mechanism.
  - Implementer, investigator, mock and runner keep MCP. No other agent's model or effort changes.
  - `.claude-plugin/plugin.json` and `marketplace.json` descriptions ("Opus subagents that implement and review") stay true and are not edited. The version bump is in task 01_01.

## Guides

none

## Implementation details

1. Edit the four frontmatter blocks as above. Leave body text unchanged.
2. `README.md:3`: reword so Opus subagents read the code, plan, build mocks, implement, review and critique, and a Sonnet subagent runs your quality commands. Change nothing else in the README.

## Gotchas

- Claude Code ignores unrecognized frontmatter keys silently, so spell `omitClaudeMd` and `disallowedTools` exactly.
- Keep each agent's `description` unchanged: the driver dispatches from it.
- Do not add `omitClaudeMd` to agents that edit or judge code (implementer, reviewer, critic, planner, investigator, mock).

## Verification

No test covers agent frontmatter. Run `yarn prettier --check .`, `yarn typecheck`, `yarn test`. Substitute check: `grep -n "^model:\|^omitClaudeMd:\|^disallowedTools:" agents/*.md` shows `sonnet` and `omitClaudeMd: true` on runner only, `mcp__*` on critic, planner and reviewer only, every other agent on `opus`; `grep -n "Opus" README.md` no longer claims Opus runs the quality commands.
