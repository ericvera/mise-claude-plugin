# Close

Read `review.md` and `driver.md` `## Close`, then `git rm -r -q .mise` and commit `mise: close`. Then, unless `driver.md` `## Close` says otherwise, `git push` and open a pull request summarizing the work from `review.md`, its open assumptions included. A failure there → report the branch and the action you tried. Once the push and pull request, or the `driver.md` `## Close` instruction in their place, succeed and `.claude/mise-config.md` has a `## Cleanup`, end with a line saying `/mise:next cleanup` runs it.
