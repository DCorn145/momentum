# CONSTO progression and regression checklist

Last audited with a simulation of 14,573 workout days across 150 simulated users (crushers, steady, strugglers, mixed, never-log, sloppy-log; random pain flags, low-readiness days and 30-day breaks) plus 14 targeted tests. Zero rule violations at the end.

## A. When can a user move UP?
- [ ] Only on a finished main mission. Bonus workouts never change levels.
- [ ] Only on a **Heavy** day. Each cycle week, a user's first 3 sessions are Heavy, the 4th and 5th are Moderate, the 6th and beyond are Light. Moderate and Light days hold everything.
- [ ] Never in a **Deload** week. Never on a **low-readiness** (recovery) day.
- [ ] The exercise must be ticked done, the target hit (or no reps entered) and the user rated the workout effort 8 or lower out of 10 (the finish question is "How hard was this workout?", 1 = very easy, 10 = all out).
- [ ] **Two good heavy days in a row** are needed for each step ("Hit it once more to move up"), and at least 6 days between steps on the same movement.
- [ ] Inside a movement: sets/reps climb the scheme steps first (A, B, C schemes). Only at the top step does the **ladder level** go up.
- [ ] A ladder level-up needs reps logged. If the user never types reps, they stop at the top of the range with the message "log your reps".
- [ ] A ladder level-up only happens from the user's **own current level**. If a swapped or substituted move was shown, the level stays the same.
- [ ] Skipped steps are only ones the user cannot do today for equipment reasons.
- [ ] If the next level would load a painful area today, the level change **waits** (message shown). Pain never drops or skips a level.
- [ ] After a step back, level-ups are blocked for 7 days.

## B. When can a user move DOWN?
- [ ] Only on a heavy, non-deload, non-low-readiness day, and not in a Push week (the harder week).
- [ ] The user must have entered reps below target AND either felt it was very hard (rpe 9 or more) or got 60% of target or less.
- [ ] First the **target** drops one step (fewer reps or a lighter scheme step).
- [ ] Only when already at the lowest target does the **ladder level** step back one level.
- [ ] Only from the user's own current level (not from a swapped move).
- [ ] At most **one step back per week** per movement, and none within 7 days of a level-up.
- [ ] At the very bottom step, the app shows a regression tip (steeper wall angle, lighter band, and so on) instead of going lower.
- [ ] Unlogged reps never cause a step back.

## C. Two-week review (every 14 days)
- [ ] Needs at least 4 workouts in the 14 days.
- [ ] Needs the user to have **hit** at least 60% of their targets (before this audit it only needed them to log something).
- [ ] The final workout of the check must not feel too hard.
- [ ] Each trained movement moves up one level, once. Skipped if it already moved in the last 14 days or stepped back in the last 14 days.
- [ ] Never moves into a movement that loads a painful area. Progress card shows "% of targets hit".

## D. Breaks and returns
- [ ] 10 to 27 days away: set/rep steps drop 1, timed and rep targets drop 2.
- [ ] 28 to 59 days away: set/rep steps drop 2, targets drop 4.
- [ ] 60 or more days away: also **each ladder steps back one level**.
- [ ] 14 or more days away: the 4-week cycle restarts at Foundation.
- [ ] Pacing counters reset so the first sessions back cannot level up.
- [ ] (Fixed in this audit: a break used to corrupt saved targets with NaN and never lowered set/rep steps.)

## E. Safety nets
- [ ] Finishing a mission twice on the same day changes nothing the second time.
- [ ] Bad or hand-edited saved data is cleaned on load: set/rep steps limited to 0-9, targets to 0-900, junk entries removed.
- [ ] Sync: if one device stepped back more recently, the other device's older, higher level cannot undo it. A newer level-up on either device wins.
- [ ] Changing the fitness test restarts only the tested movements.

## F. Known limits (not bugs, decide later)
- [ ] A user who never enters reps can still climb set/rep steps (not ladder levels) at the pace of 2 good heavy days per step.
- [ ] Sync of individual set/rep targets still prefers the higher target when both devices changed them.
- [ ] Steps are the same for every user. Per-user pace by age or injury history is not modeled.
- [ ] The pace is tuned from simulation, not real users yet. A steady user typically climbs about one ladder level every 2 to 3 weeks. Review this after your testers' first month.
