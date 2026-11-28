# 04_01 Optional config section `## Cleanup` and the `/mise:next cleanup` argument

## Goal

Add an optional `.claude/mise-config.md` section `## Cleanup` holding instructions for closing out the worktree: prose steps or a command (e.g. run `yarn wt:rm`, which removes the current git worktree). When it is set, the close step ends with a hint line saying `/mise:next cleanup` runs them. The new skill argument `cleanup`, valid only when no run is in flight, carries the instructions out as the invocation's last action. Unset → close prints no hint, and the argument says there is nothing to run. Setup offers the section, and `README.md` names the section and the argument.

## Files to modify/create

- `skills/next/cleanup.md` (new)
- `skills/next/SKILL.md`
- `skills/next/steps/08-close.md`
- `skills/next/setup.md`
- `README.md`

## Background

- This repo is a Claude Code plugin. Its "code" is markdown skill prose read by a driver model, plus a TypeScript state engine (`skills/next/scripts/state.ts`) that this task does not touch.
- `skills/next/SKILL.md`:
  - Frontmatter `argument-hint: "[setup | what to work on | your reply]"`.
  - `## Arguments` has three bullets: empty, `` `setup` → run `${CLAUDE_SKILL_DIR}/setup.md`, then stop. ``, and anything else. The new `cleanup` bullet follows the `setup` pattern exactly.
  - `## State`: `node ${CLAUDE_SKILL_DIR}/scripts/state.ts report .mise` prints `{"in_flight": false}` when there is no `.mise/` (after close, `.mise` is removed, so a closed run reports `in_flight` false).
  - `## Output`: each step prints one status line `<step>: <what ran> — <result>`.
  - `## Stopping`: the run's last output after close ends with the `/clear` line, "after any last line a step file mandates". So a hint line mandated by `08-close.md` is printed and the `/clear` line follows it with no `SKILL.md` change to Stopping. `06-review.md` already works this way: its last printed line says `/mise:next ship` ends the stage.
  - `${CLAUDE_SKILL_DIR}` is substituted in `SKILL.md` only. `cleanup.md` is read by the driver after `SKILL.md` sent it there, like `setup.md`, so inside `cleanup.md` refer to the state script as `SKILL.md`'s State section names it (`setup.md` does not use `${CLAUDE_SKILL_DIR}` at all; keep `cleanup.md` free of it too by saying "run `report`", which `SKILL.md` State defines).
- `skills/next/steps/08-close.md` (whole file, one paragraph): "Read `review.md` and `driver.md` `## Close`, then `git rm -r -q .mise` and commit `mise: close`. Then, unless `## Close` says otherwise, `git push` and open a pull request summarizing the work from `review.md`, its open assumptions included. A failure there → report the branch and the action you tried." That `## Close` is a section of `.mise/driver.md` (an owner instruction such as "don't open a PR"), unrelated to the new config section. The config section is named `Cleanup`, not `Close`, because close is already a step name.
- `skills/next/setup.md`: `## Config shape` has a fenced example config whose `##` sections come in order (Quality commands, Mock conditions, Skills & guides), then a "Required:" list and an "Optional." list with one bold-named bullet per section (`- **Mock conditions** holds …`). `## Interview` already lists every optional section by name and fills the ones the owner names, so adding `Cleanup` to the Optional list is how setup offers it. The Optional list's lead-in already allows "inline values or a pointer", which fits prose steps or a command.
- `SKILL.md` Route flags any config section that setup.md's Config shape does not define. Defining `## Cleanup` there makes it recognized.
- `README.md`: `## Usage` is a table of commands (`/mise:next`, `/mise:next some description`, `/mise:next your reply`, `/mise:next setup`). `## Configuration`, first paragraph, says: "`## Mock conditions` and `## Skills & guides` are optional." `CLAUDE.md` requires README to name a new config section and argument using the skill files' terms, and nothing more (mechanics stay in the skill files).
- Design decisions (spec.md `### Cleanup (amendment 2026-11-27)`):
  - Close never runs the instructions. Worktrees are closed out only on the owner's explicit `/mise:next cleanup`.
  - Close prints the hint only when the push and pull request (or the `driver.md` `## Close` instruction in their place) succeeded and config `## Cleanup` is set.
  - `cleanup`: `in_flight` true → refuse (work is in flight; cleanup runs after close) and stop. No config file or no `## Cleanup` → say there is nothing to run and stop. The tree is dirty (`git status --porcelain` non-empty) or HEAD is not on its upstream (no upstream, or `git rev-list @{u}..HEAD` non-empty) → refuse, report which, and stop. Otherwise carry out the instructions in order as the last action.
  - Why the git check: `in_flight` false does not mean close succeeded. Close commits `mise: close` before `git push`, so after a failed push `report` already says `in_flight` false, and it says the same on a branch where mise never ran. Instructions that remove the worktree or branch would then lose uncommitted changes and unpushed commits.
  - The final status line (`cleanup: <what ran> — <result>`) is printed before any step that may delete the session's directory, because nothing can be printed after it.
  - A step fails → report the step and its output, run none of the rest, leave the worktree as it is.
  - No `/clear` line and no `## Stopped` for cleanup: no run is in flight.
  - Do not add anything to `SKILL.md` `allowed-tools`: the instructions are owner-defined, and a permission block is the failure path.
  - Version stays 3.1.0. This branch already bumped it over main's 3.0.2 and has not shipped, so do not bump again.
- Repo rules (`CLAUDE.md` "Editing skill files"): every instruction appears once, in the file whose role acts on it. Write direct and imperative, with no framing prose. Give rationale only where a reader would otherwise get the rule wrong (here, why the final line comes before a deleting step). Use one term per concept: close, `driver.md`, the `/clear` line.

## Guides

none

## Implementation details

1. `skills/next/cleanup.md` (new), titled `# Cleanup`, along these lines:
   - Run `report`. `in_flight` true → "Work is in flight on this branch — cleanup runs after close." Stop.
   - No `.claude/mise-config.md` or no `## Cleanup` in it → "Nothing to run: `.claude/mise-config.md` has no `## Cleanup`." Stop.
   - `git status --porcelain` prints anything → "The tree has uncommitted changes — commit or discard them, then run cleanup." Stop. No upstream for HEAD, or `git rev-list @{u}..HEAD` prints anything → "HEAD is not pushed to its upstream — push it, then run cleanup." Stop. Report each that applies. Give the one-line reason: `in_flight` false does not mean close's push succeeded, and removing the worktree or branch would lose this work.
   - Otherwise carry out its instructions in order, as this invocation's last action. Print the status line `cleanup: <what ran> — <result>` before any step that may delete this session's directory (such as removing the worktree), since nothing can be printed after it.
   - A step fails → report the step and its output, run none of the rest, and leave the worktree as it is.
   - Cleanup's output ends without the `/clear` line, so the owner is not told `/mise:next` resumes from a removed worktree. Say so in `cleanup.md` without quoting the `/clear` line's text (e.g. "End without the `/clear` line.").
2. `skills/next/SKILL.md`: `argument-hint` becomes `"[setup | cleanup | what to work on | your reply]"`. In `## Arguments`, after the `setup` bullet, add `` - `cleanup` → run `${CLAUDE_SKILL_DIR}/cleanup.md`, then stop. `` Change nothing else.
3. `skills/next/steps/08-close.md`: name the file in the existing `## Close` mention in the second sentence ("unless `driver.md` `## Close` says otherwise"). Append: "Once the push and pull request, or the `driver.md` `## Close` instruction in their place, succeed and `.claude/mise-config.md` has a `## Cleanup`, end with a line saying `/mise:next cleanup` runs it." Do not mention the `/clear` line.
4. `skills/next/setup.md`: in the Config shape example, add after `## Skills & guides`:
   ```markdown
   ## Cleanup

   - Run `yarn wt:rm` to remove this worktree
   ```
   In the Optional list, add `- **Cleanup** holds the steps or command that \`/mise:next cleanup\` carries out after close to close out the worktree.`
5. `README.md`: add a Usage row `` | `/mise:next cleanup` | Run `## Cleanup` after close | `` (reformat the table with prettier). Change the Configuration sentence to "`## Mock conditions`, `## Skills & guides` and `## Cleanup` are optional." Change no other README line.

## Gotchas

- Do not run the instructions from close, and do not put the cleanup mechanics in `SKILL.md` or `08-close.md`; they live once, in `cleanup.md`.
- Do not restate the `/clear` line's text anywhere. `cleanup.md` says its output ends without the `/clear` line, naming it by that term only.
- Do not add to `SKILL.md` `allowed-tools`.
- Re-read each file right before editing it and use exact-string edits; never rewrite an existing file whole.
- Run `yarn prettier --write` on the five files only, never `.`-wide.
- Do not bump `version` in `.claude-plugin/plugin.json`.

## Verification

No test covers skill prose. Run `yarn prettier --check .`, `yarn typecheck` and `yarn test`; all must pass. Substitute checks:
- `cat skills/next/cleanup.md` shows the in-flight refusal, the nothing-to-run case, the dirty-tree and not-on-upstream refusals (`git status --porcelain`, `git rev-list @{u}..HEAD`, no upstream) before any instruction runs, the final status line before any deleting step, and the failure clause leaving the worktree, and the rule that it ends without the `/clear` line, with no `/clear` line text and no `${CLAUDE_SKILL_DIR}`.
- `grep -n "cleanup" skills/next/SKILL.md` finds only the `argument-hint` and the `## Arguments` bullet.
- `grep -n "Close\|Cleanup" skills/next/steps/08-close.md` shows `driver.md` `## Close` named with its file, and the hint sentence conditioned on the push and pull request or the `## Close` instruction in their place succeeding, and on config `## Cleanup`.
- `grep -n "Cleanup" skills/next/setup.md` finds the section in the Config shape example after Skills & guides, and in the Optional list.
- `git diff README.md` shows only the Usage row (plus prettier's table realignment) and the Configuration sentence.
- `git diff .claude-plugin/plugin.json` is empty.
