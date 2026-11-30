# 01_04 Investigator reports plausible fixes for a bug fix

## Goal

Make the investigator report, for a bug fix, each plausible fix that behaves differently from the others, so the goals step can see when there are two or more and ask the owner which to take.

## Files to modify/create

- `agents/investigator.md`

## Background

This repository is a Claude Code plugin made of markdown instruction files. `agents/investigator.md` is a self-contained subagent instruction file: the investigator reads code and changes nothing. The driver spawns it on `goals.md` in the goals step (`skills/next/steps/02-goals.md:3`) and writes its report under `goals.md` `## Investigation`. The driver never investigates itself, so the investigator's report is the only place competing fixes can come from.

Current state: `agents/investigator.md:14` says, for a bug fix, report whether it reproduced and how, the root cause at `file:line`, and where its regression test belongs. `:17` caps the report at 15 lines, each claim with its `file:line`.

Task 01_02 added to `02-goals.md` a hands-off run rule: ask the owner "which fix to take when the investigation finds two or more plausible fixes with different behavior" and stop. That rule reads the list this task adds.

Design decision (from `.mise/spec.md`): for a bug fix, the investigator also reports each plausible fix that behaves differently from the others. The list applies to every bug fix, hands-off or not; the investigator knows nothing about hands-off.

Follow `/Users/eric/Code/mise-claude-plugin/CLAUDE.md` `## Editing skill files`: agent files are self-contained (never reference a sibling file or the hands-off mode); direct, imperative, no framing prose; one term per concept.

## Guides

none

## Implementation details

1. `agents/investigator.md:14`: extend the bug-fix report list. Suggested text, adjust for concision:
   > Report whether it reproduced and how, the root cause at `file:line`, each plausible fix that behaves differently from the others with how its behavior differs, and where its regression test belongs.
2. Leave the frontmatter `description` unchanged: what the prompt names does not change.
3. Keep the 15-line cap.

## Gotchas

- Do not mention hands-off, the goals step or the owner in `agents/investigator.md`; it is self-contained and only reports facts.
- Fixes that differ only in implementation, not behavior, are not separate entries; the wording must say "behaves differently".
- Do not touch `README.md` or `.claude-plugin/plugin.json`.
- Run `yarn prettier --write agents/investigator.md`.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` all pass.
- No test covers markdown. Substitute check: `grep -n "plausible fix" agents/investigator.md` prints the bug-fix line; `grep -n "hands-off\|Hands-off" agents/investigator.md` prints nothing.
