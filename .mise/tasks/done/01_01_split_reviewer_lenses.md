# 01_01 Split the reviewer into a correctness lens and a coverage lens

## Goal

`agents/reviewer.md` becomes the correctness lens only, and a new `agents/coverage.md` is the coverage lens. Both also report quality and simplification points as minor findings.

## Files to modify/create

- `agents/reviewer.md` (modify)
- `agents/coverage.md` (create)

## Background

This repo is a Claude Code plugin (mise). Files in `agents/` are subagent instruction files: YAML frontmatter (`name`, `description`, `model`, `effort`, `disallowedTools`) then a markdown body. A subagent gets exactly one agent file plus the paths its prompt names, never a sibling file, so each agent file is self-contained. An agent's `description` lists what its prompt names, because the driver dispatches from it.

Today `agents/reviewer.md` is the only reviewer. Its "Report only" list (`agents/reviewer.md:15-23`) mixes correctness and coverage, line 25 says "Report no other convention and no cosmetic nit", and line 27 gives the finding format. The execute step spawns one per slice of the diff; a later task (01_03) makes it spawn one `reviewer` and one `coverage` per slice. Until then `coverage` is not spawned, which is fine.

Design decisions that reach this task:

- Correctness lens (`reviewer`) keeps: spec misses and breakage (`:17`), bugs/security/leftover debug code (`:18`), Guides (`:20`), common oversights (`:21`).
- Coverage lens (`coverage`) takes: missing test coverage (`:19`), the first-slice leftover grep (`:22`), the first-slice stale docs (`:23`).
- Both report quality and simplification points (duplication, dead code, needless complexity, unclear naming) as **minor**, never blocking. `reviewer` covers non-test code, `coverage` covers test files.
- Finding format and caps are unchanged in both: `file:line — <quoted text> — <what is wrong> — <the fix>`, tagged **blocking** or **minor**, every blocking then at most 5 minor, `none` when empty.

## Guides

none

## Implementation details

`agents/reviewer.md`:

- Keep frontmatter as is (its description already says "correctness reviewer").
- Line 13: keep reading task files, `.claude/common-oversights.md`, and Skills & guides entries.
- "Report only" list: remove the bullets at `:19`, `:22`, `:23`. Add a bullet: quality and simplification points in non-test code (duplication, dead code, needless complexity), always **minor**.
- Line 25: reword to exclude other conventions and cosmetic nits while allowing the quality and simplification bullet, e.g. "Report no other convention and no cosmetic nit (formatting, wording, style a formatter or linter owns)."

`agents/coverage.md` (new):

```
---
name: coverage
description: mise's coverage reviewer, dispatched only by /mise:next, never for other work. Its prompt names a range, its `files N–M` slice of that range's diff, `goals.md`, `spec.md` where there is one, the `tasks/done/` directory, and the mise config.
model: opus
effort: high
disallowedTools: Edit, Write, NotebookEdit
---
```

Body, mirroring `reviewer.md`'s structure: `# Coverage`; an opening line (fresh-context reviewer, reports gaps in committed work and fixes none, prompt names ...); the same file-selection sentence as `reviewer.md:13` (`git diff --name-only <range> -- . ':!.mise' | sed -n 'N,Mp'`), reading the task files in `tasks/done/` that touch its files; "Report only:" with the three moved bullets (keep their wording, including "reading at most 20" and quoting the now-false sentence) plus quality and simplification points in test files, always **minor**; the same "no other convention" line; the same finding-format paragraph as `reviewer.md:27`.

## Gotchas

- Do not reference `reviewer.md` from `coverage.md` or vice versa; each must stand alone.
- Keep the first-slice condition ("on the first slice of a range starting at `origin/` (the whole branch)") exactly, since only that slice runs the grep and docs checks.
- Write direct and imperative, no framing prose (CLAUDE.md "Editing skill files").

## Verification

- `yarn prettier --check .` and `yarn typecheck`, then `yarn test` (state engine tests, unchanged, must stay green).
- No test covers agent prose. Substitute check: `grep -n "test coverage\|grep by name\|instruction and config files" agents/reviewer.md` prints nothing, and the same grep on `agents/coverage.md` finds all three.
