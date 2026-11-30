# Driver

## Stopped

Waits for: answer

The same bug run, three ways. Today it reads `execute: 2 tasks ran — all passed`.

**a. A sentence or two per step**

> We reproduced it: the last request in a batch is dropped when the retry fires. The cause is an off-by-one in the retry queue. We propose fixing it there, with a regression test beside the queue's tests. Approve, or what should change?
>
> We built the fix and its regression test. The fix moved into the client wrapper because two callers hit the same bug.
>
> Two reviewers read the change and found nothing blocking. Summary below. Approve, or what should change?
>
> Checks and unit tests pass on the rebased branch.
>
> The PR is open: <url>

**b. Same, silent when nothing is notable**

The gate line above disappears. So does the execute line on a run where the build went exactly as planned. You hear from us at goals, at review, at close, and whenever something went differently.

**c. Same as a, and each stop is a brief**

> **Done so far:** reproduced the bug and found the cause, an off-by-one in the retry queue.
> **Need from you:** approve fixing it in the queue with a regression test, or say what should change.
> **After that:** we build it and bring you the review.

1. What shape do the updates take?
   - a. A sentence or two per step.
   - b. a, silent when nothing is notable.
   - c. a, and each stop is a brief.
   - d. b and c together: silent when nothing is notable, a brief at each stop.

Recommend: 1c — silence in b makes a long execute look stalled
