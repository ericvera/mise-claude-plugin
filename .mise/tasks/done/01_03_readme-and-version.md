# 01_03 README and version for hands-off and team-voice output

## Goal

Update `README.md` for the new optional config section `## Hands-off` and the changed waits, and bump the plugin version to 3.2.0 so installed users receive the change.

## Files to modify/create

- `README.md`
- `.claude-plugin/plugin.json`

## Background

Tasks 01_01 and 01_02 changed the skill files:

- 01_01: the driver's output is team-voice updates (`skills/next/SKILL.md` `## Output`), every stop is a brief (`## Stopping`), the "Safe to `/clear`" line is gone, and close ends with "This run is done — `/clear` before starting the next one." (`skills/next/steps/08-close.md`).
- 01_02: new optional config section `## Hands-off` holding `- Bug fixes` (`skills/next/setup.md` Config shape). In a hands-off run (a bug fix on a `fix/<slug>` branch with that section set) the run waits at neither goals nor review and runs to the pull request, stopping only when it needs the owner (`skills/next/steps/02-goals.md`, `06-review.md`).

Repo rules (`/Users/eric/Code/mise-claude-plugin/CLAUDE.md`): a change that adds a config section or changes where the run waits for the owner updates `README.md`, using the exact terms the skill files use. The README states only those; mechanics live in `skills/next/steps/` and are never restated in the README. Any user-visible change bumps `version` in `.claude-plugin/plugin.json`.

Places to edit:

- `README.md:39` `## Configuration`: lists the optional sections `## Mock conditions`, `## Skills & guides` and `## Cleanup`. Add `## Hands-off` in Config shape order (after `## Skills & guides`, before `## Cleanup`).
- `README.md:45` `## How it works`: "The run waits for you at **goals** and **review**, at the unrecognized config question, and whenever it needs an answer only you hold." Add that a hands-off bug fix waits at neither goals nor review and runs through to the pull request, stopping only when it needs you.
- `.claude-plugin/plugin.json:5`: `"version": "3.1.0"` → `"3.2.0"`.

## Guides

none

## Implementation details

1. Read `skills/next/setup.md`'s Hands-off description and `02-goals.md` to take their exact terms ("hands-off run", `## Hands-off`, `Bug fixes`).
2. Edit the two README sentences. One sentence each; name the section and the behavior, never the steps' mechanics (no driver.md, no state commands, no list of the stop conditions beyond "when it needs you"). Mention it is an experiment if setup.md does.
3. Bump the version.

## Gotchas

- Do not restate the team-voice output rules in the README; they change no config section, step or wait.
- Run `yarn prettier --write README.md .claude-plugin/plugin.json`.

## Verification

- `yarn prettier --check .`, `yarn typecheck`, `yarn test` all pass.
- Substitute check: `grep -n '"version"' .claude-plugin/plugin.json` shows `3.2.0`; `grep -n "Hands-off" README.md` shows the Configuration and How it works mentions.
