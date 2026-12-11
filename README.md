# CONSTO

A free, single-file daily workout app. Each day you do a 30-second check-in (sleep, energy, stress, pain areas, time, equipment) and CONSTO builds a fresh mission around it, then tracks your progress over time.

## Features

- **New workout every day**: seeded by the date and your check-in, so reloading gives the same plan. Recently done exercises are deprioritized and the focus rotates (lower, upper, full body).
- **Pain-aware**: exercises that load a painful joint are excluded. If nothing safe is left, it falls back to breathing work rather than ignoring your input.
- **Red-flag check**: sharp or worsening pain, numbness, chest pain or dizziness replaces the workout with a rest message.
- **Time-based planning**: the plan is built to fit your available minutes.
- **Explainable**: each mission shows why it looks the way it does.
- **Progress tracking**: streak, weekly count, readiness trend, 28-day grid, recent workouts, and automatic target progression.
- **Private**: no ads, no tracking. Works without an account (data stays in your browser's localStorage). If you sign in with your email, progress is also synced to your account in Supabase. Your Progress tab has a Delete my account button for signed-in users. See `privacy.html` and `terms.html`.

## Run it

No build step. Open `index.html` in a browser.

## Deploy with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Customize

### Add or reorder exercises
Open `index.html` on GitHub, press the pencil icon, and search for `EXERCISE LIBRARY`. Each exercise is one line:

    Name | equipment | joints it loads | unit | coaching cue | rep range (optional) | load (optional) | intensity 1-10 | letter A/B/C

- **Intensity** is the 1-10 score. Add `i` after it (like `7i`) for jumping or landing moves.
- **Letter** picks the set and rep scheme for strength moves (see `SCH=` in `index.html`). A: 2x10, 2x12, 2x15, 3x10, 3x15. B: 2x8, 3x6, 3x8, 4x5, 4x6. C: 2x3, 3x3, 5x4, 5x5. Core, mobility and cardio can leave the letter blank.
- Equipment codes: `bw db band kb bench bb hex bar cable med`. A comma means either one (`db,kb`), a plus means both (`db+bench`).
- Joints: `neck shoulder back hip knee ankle wrist`. People with pain there are not given the move.
- Units: `r` reps, `rs` reps each side, `s` seconds, `ss` seconds each side, `m` slow mobility reps, `rd` rounds, `x` one steady effort (the range is minutes).
- `load` / `noload` forces a weight box on or off. If left off, moves needing `db`, `kb`, `bb`, `hex` or `cable` get one automatically.
- A line starting with `#` starts a new group: `# id | pattern | Title | ladder`.

### Weight tracking
- Loaded exercises get a weight box. The app estimates a one-rep max from each logged set (weight divided by the percentage for the reps done: 1 rep 100%, 3 reps 93%, 5 reps 85%, 7 reps 77%, 10 reps 67%, 12 reps 62%, 15 reps 58%, 20 reps 50%, straight lines in between) and suggests a weight for the target reps next time.
- To change the percentages, search for `PCT=` in `index.html`.

### How progression works
- Each movement group (push, pull, vertical pull, hip, squat, core) is a ladder from easiest to hardest by intensity score. Each ladder remembers the person's current step. New users pick Beginner, Intermediate or Advanced once to set their starting step.
- The letter on an exercise sets its sets and reps, and only those. A: 2x10, 2x12, 2x15, 3x10, 3x15. B: 2x8, 3x6, 3x8, 4x5, 4x6. C: 2x3, 3x3, 5x4, 5x5. An A exercise is only ever prescribed in the A scheme, and so on. Change them in `SCH=` in `index.html`. Timed holds, core, mobility and cardio use their own rep or second ranges.
- After each workout the person rates how good they feel (1 rough, 10 great). Hit the target and feel 3/10 or better and that exercise moves up one scheme step.
- At the top of its scheme, with reps logged, the person moves up one step on the ladder and starts that exercise at the first scheme step.
- Feeling 1-2/10 while missing the target steps the exercise back one scheme step, then down the ladder.
- **2-week level check:** every 14 days, if the person finished at least 4 workouts and logged reps on at least half of their strength moves (and rated them 3/10 or better), every movement they trained at least twice moves up one ladder step. A movement that already levelled up in the last 14 days is skipped. Change `RV_DAYS` and `RV_MIN` in `index.html`.
- **Fitness test:** five quick questions (push-ups, pull-ups, squats, single-leg glute bridges, plank) set where each ladder starts (`FTF=` in `index.html`). It is offered to new users and can be retaken from the Progress tab.
- Low-readiness days run one step easier and hold targets. After 10+ days away, targets drop slightly.
- Moves the person has no equipment for, or that load a painful joint, are skipped automatically.

## Disclaimer

CONSTO provides educational fitness guidance only. It is not medical advice, diagnosis or treatment. Stop any exercise that causes sharp, worsening or unusual pain, and consult a doctor before starting a new program.

## License

All rights reserved, see `LICENSE`.

## Health / watch readiness layer
A native shell can provide `window.MobHealth.read()`; step 1 of the daily check-in then shows "Fill from my watch" (sleep, energy, stress from sleep + HRV + resting HR vs your own baseline). See `docs/health-readiness.md`.

## Workout layout
- Every mission: Movement Prep (3 mobility drills + 1 core move), then 2 circuits (15 and 30 min) or 3 circuits (45 and 60 min), then a cool-down. Conditioning is only in bonus workouts.
- Main moves are grouped into circuits of 2-3. Everyone in a circuit does the same number of rounds, never more sets than that move's A/B/C scheme allows.
- A bonus workout never repeats a move from the day's workout or from other bonus workouts that day.
- If a logged set is 60% or less of the target (for example 10 of 20), the next target steps back even when the workout felt okay.
- Nothing repeats in a day: the mission, bonus workouts and swaps never reuse a move already in another workout that day, and bonus picks avoid next-door steps of the same ladder.

## Daily structure and periodization
Every mission is Movement Prep (3 mobility + 1 core), 2 or 3 circuits of 3 moves, Cool-down (2). A 4-week cycle (Foundation, Build, Push, Deload) runs automatically. See `docs/periodization.md`.
- Weekly rhythm: Heavy, Moderate and Light days inside each week. Pacing rules and move rotation are in `docs/periodization.md`.
- Pain areas steer the mobility and cool-down drills toward that area (see docs/periodization.md).
- Progression audit: see docs/progression-checklist.md.
- Per-set weight logging (docs/set-weights.md).

## Privacy and safety features
- Health screen, Terms and Privacy agreement, delete account, erase this device, download data, and updates opt-in are all in the app. See `docs/legal-audit-v58.md`.
- Run all of `supabase.sql` in the Supabase SQL editor, then the audit queries at the end of the file.
- The page's content security policy allows `*.supabase.co`. If you add a new outside service (analytics, fonts, video), add its address to the `Content-Security-Policy` line in `index.html` or the browser will block it.
