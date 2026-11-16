Looking at my mise usage, I see the following observations:
- Review sessions active over many hours · whole sessions with requests in 8 or more separate hours
86%
- Start fresh when you switch tasks · run /clear
62%
- Review the "mise" plugin
36%
- Check which model "mise:implementer" subagents use 

Any insights that I can use to educe my token usage without affecting efficiency. In particular the `/clear` seems promissing. Any ideas? Whether it is you or a subagent figuring out possibilities, that agent should use Fable with 'Extra High' effort.

## Investigation

1. Deliverable is open: the description asks for insights and names no change, while steps after goals assume a diff and a PR.
2. `/clear` mid-run is already survivable: every invocation recomputes the run from disk (state.ts:353-391), tasks are done by file location, `.mise` is committed after every mark/unskip/fix/amend, and a reply in a new invocation routes to the waiting step.
3. Lossless clear points: the goals approval wait, the review wait, and after close. Goals-step edits are uncommitted until `mark goals done`, so they survive `/clear` but not another checkout.
4. Lossy clear points (held only in driver context; State has no field): critic round count and fixed/declined findings; reviewer findings and unfixed defects between a check round and its fix, and at the no-fix-round-left stop; gate repair count and which commands passed; the config question's "rest of the conversation".
5. Nothing tells the owner to clear; no tracked file outside `.mise/` mentions `/clear`, compaction, tokens or cache. The Output rule (SKILL.md:56) fixes what the driver prints, so a hint means changing it or the stop text at 02-goals.md:8, 06-review.md:3, 08-close.md:3.
6. Driver context peaks right before its longest wait: at review the driver reads every task file in `tasks/done/`, `git log`, `goals.md`, `spec.md` to write `review.md` (06-review.md:3), then waits for the owner.
7. Driver round trips per state change are separate calls (report, commit, step-file re-read, config read); payloads are small, so the cost is request count against accumulated context. `mark`/`unskip`/`fix`/`amend` commit nothing themselves.
8. All seven agents pin `model: opus` (agents/*.md:4). `effort: high` only on critic and reviewer. Driver runs on the session model.
9. Runner is opus for a run-and-report job, spawned at execute start, gate, and gate re-run.
10. Quality commands repeat: baseline runner, every implementer (twice, after self-review fixes), gate runner. The smallest run still spawns six opus subagents.
11. Subagent startup overhead is unrestricted: frontmatter keys are only name, description, model, effort, disallowedTools. Each dispatch loads CLAUDE.md hierarchy, memory index, skill listing, MCP instructions.
12. Patterns to follow: report caps in agents (critic.md:21 uncapped), one status line per step, small engine output, checks narrowed to fix commits, `review.md` ≤60 lines.
13. Hard to undo: none. `.workflow-state` schema is strict (unknown/missing field fails), so persisting new driver state breaks in-flight runs on another engine version. Needs version bump from 3.0.2; changing a wait needs README; changing a model makes "Opus subagents" false at README.md:3, plugin.json:4, marketplace.json:12.
14. Contradiction: the description wants the analyzing agent on Fable at Extra High; investigator.md:4 pins opus and SKILL.md:50 has no per-call model/effort. (This investigation was dispatched with a per-call Fable/xhigh override.)
15. Claude Code docs: a `/usage` share is how much usage the row applies to, not the saving; the first request after a break longer than the cache lifetime reprocesses the full context; `/clear` costs nothing; unset `effort` inherits session level only when the subagent's model matches the session's; non-fork subagents load the whole CLAUDE.md hierarchy unless `omitClaudeMd: true` and inherit MCP tools unless `mcpServers` scopes them.

## Decisions

1. Deliverable: plugin edits, plus a short list of owner habits for reducing token usage.
2. Levers in scope: (a) driver prints a "safe to `/clear` now" hint at the goals wait, the review wait and after close; (b) runner moves to sonnet; (c) cut subagent startup cost with `omitClaudeMd` and scoped `mcpServers` where an agent does not need them.
3. Persist the driver-only state to disk (critic round count and fixed/declined findings, reviewer defects awaiting a fix, gate repair count and passed commands) so `/clear` is safe at any point, accepting the strict-schema break for runs in flight.

## Assumptions

- With all state persisted, the clear hint may appear at every owner wait, not only the original lossless three.
- The `.workflow-state` version bumps; a state file of another version keeps failing with a clear error (no migration), as today.
- The config question's "rest of the conversation" stays conversation-scoped; it only fires when no run is in flight.
- The owner-habits list goes in the review summary and PR description, not the README (CLAUDE.md limits what the README states).
- Runner on sonnet updates "Opus subagents" wording in README.md, plugin.json and marketplace.json; other agents stay on opus.
- `omitClaudeMd` applies only to agents that never need project instructions (runner); agents that edit or judge code keep CLAUDE.md.
- No per-agent model/effort pin changes for the investigator; the Fable/xhigh request applied to this run's analysis.
- Version bumps from 3.0.2 (minor: state schema change).

## Proposal

Issue: long mise sessions reprocess large contexts, and the owner has no signal for when `/clear` is safe; some run state lives only in driver context.
Approach: persist critic/review/gate driver state in the engine, print a "safe to `/clear`" hint at every owner wait and after close, move runner to sonnet, trim subagent startup (`omitClaudeMd`, scoped `mcpServers`), bump version, deliver a habits list in the review summary.
Skips: none — the state schema change needs spec and critic.
