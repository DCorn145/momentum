# Weight logging per set

- Every loaded move with 2 or more sets shows one weight box per set ("Set 1", "Set 2", "Set 3") right under the move. Nothing to tap first.
- Moves with 1 set keep the single weight box.
- Leave a later set blank to mean "same as the set above". The blank box shows the previous weight as its hint.
- Stored per day as `log[name].ks` (kg, one per set). The heaviest set is saved as `log[name].kg`, so next-time suggestions, estimated max and the weight history use the top set.
- Day history shows "135 / 145 / 155 lb" when the sets differ. The CSV export has a `weight_kg_by_set` column (semicolon separated).
- Reps are still one box per move.
- The word "rounds" is now "sets" everywhere in the app (Circuit 2 · 3 sets).
- The Strength / Conditioning / HIT choice was removed. The program decides the schemes by cycle week.
