# Driver

## Stopped

Waits for: answer

On 1: the line dates from when the driver ran every step and its context filled up. Now spec, critic, execute and gate run in a step agent, so the driver stays small and the line is mostly noise. What still holds is that a run resumes from disk, and that a finished run is a good moment for a fresh session.

1. What happens to the `/clear` line?
   - a. Drop it at every stop. Print one reworded line after close only: "This run is done — `/clear` before starting the next one."
   - b. a, and also keep it at the review wait, the one stop that follows a long driver turn.
   - c. Drop it everywhere.
2. What shape do the updates take? Today: `execute: 4 tasks ran — all passed`.
   - a. One or two plain sentences per step, from the team: "We built the fix and its regression test. The retry ended up in the client wrapper because two callers needed it. Review is next."
   - b. a, but silent for a step that passed with nothing notable.
   - c. a, and every stop is a short brief: done so far, what we need from you, what happens after you answer.

Recommend: 1a, 2c (reply `rec` to take all)
