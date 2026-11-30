# Close

Read `review.md` and `driver.md` `## Close`, then `git rm -r -q .mise` and commit `mise: close`. Then, unless `driver.md` `## Close` says otherwise, `git push` and open a pull request summarizing the work from `review.md`, its open assumptions included. A failure there → report the branch and the action you tried. Once the push and pull request, or the `driver.md` `## Close` instruction in their place, succeed and `.claude/mise-config.md` has a `## Cleanup`, end with a line saying `/mise:next cleanup` runs it.

End close's output with this line, after the cleanup line when there is one, whether or not the push and pull request succeeded:

```
This run is done — `/clear` before starting the next one.
```
