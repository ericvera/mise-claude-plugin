# Cleanup

Run `report`. `in_flight` true → "Work is in flight on this branch — cleanup runs after close." Stop.

No `.claude/mise-config.md`, or no `## Cleanup` in it → "Nothing to run: `.claude/mise-config.md` has no `## Cleanup`." Stop.

Refuse while either of these holds, report each that applies, and stop. `in_flight` false does not mean close's push succeeded, and removing the worktree or branch would lose this work.

- `git status --porcelain` prints anything → "The tree has uncommitted changes — commit or discard them, then run cleanup."
- HEAD has no upstream, or `git rev-list @{u}..HEAD` prints anything → "HEAD is not pushed to its upstream — push it, then run cleanup."

Otherwise carry out the `## Cleanup` instructions in order, as this invocation's last action. Print the status line `cleanup: <what ran> — <result>` before any step that may delete this session's directory, such as removing the worktree, since nothing can be printed after it. A step fails → report the step and its output, run none of the rest, and leave the worktree as it is.

End without the `/clear` line.
