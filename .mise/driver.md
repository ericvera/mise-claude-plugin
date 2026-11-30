# Driver

## Stopped

Waits for: answer

goals: investigated the three goals — 3 questions before the proposal (the update voice comes next round)

1. What should replace the `/clear` line?
   - a. Print it only at the goals approval, the review wait and after close, reworded to say what to do: "Reply here, or `/clear` first and reply with `/mise:next <answer>` — nothing is lost."
   - b. Keep it at every stop, reworded as in a.
   - c. Drop it everywhere and explain `/clear` once in the README.
2. How does a bug run become hands-off?
   - a. Explicit: `/mise:next fix <description>`. The driver approves goals and ends review itself; the PR is where you review.
   - b. Automatic: every run the start step classifies as a bug fix runs hands-off.
3. In a hands-off bug run, what still stops for you?
   - a. Only: the bug cannot be reproduced, the investigation finds two or more plausible fixes with different behavior, fix rounds run out, or a rebase conflict.
   - b. Those, plus any fix too big to skip spec.

Recommend: 1a, 2a, 3b (reply `rec` to take all)
