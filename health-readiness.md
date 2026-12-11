# CONSTO health → readiness layer (step 1)

The web app is ready for a native shell (Capacitor) to feed it watch / Health data.
Nothing changes for web users: the "Fill from my watch" button only appears when `window.MobHealth` exists.

## Native contract
`window.MobHealth.read()` → Promise of (any field may be missing):
`{ sleepMin, awakeMin, deepMin, remMin, hrv (ms, overnight avg), restingHR (bpm), stressAvg (0-100) }`
Return `null` if nothing is available. Errors / denied permission are handled quietly.

## Formulas (for CSCS review)
- **Sleep score (0-100)** = 55% duration (8 h = full, light penalty past ~9.5 h) + 20% efficiency (asleep ÷ (asleep+awake)) + 25% restorative share (deep+REM ÷ asleep, ~40% = full). Missing parts are re-weighted; duration alone is allowed.
- **Baseline**: median HRV and resting HR of the last ≤14 prior days; needs ≥5 days. Until then only sleep is filled (energy/stress stay manual).
- **Energy** = 58 + 22·HRVz + 12·RHRz + 0.25·(sleep − 60), where HRVz = relative HRV vs baseline, RHRz = relative drop in resting HR vs baseline.
- **Stress** = 45 − 25·HRVz − 15·RHRz + 0.3·max(0, 70 − sleep). If the watch gives a stress score, it is used directly.
- All results clamp to 0-100, then map to the 1-10 sliders (÷10). The person can always adjust them. Exact watch values are kept per day (`sleepW`, `energyW`, `stressW`).
- Baseline history is stored in `S.hb` (≤30 days), synced with the rest of progress.

## Native plan (next steps)
1. Capacitor shell around this PWA.
2. HealthKit (iOS) + Health Connect (Android) plugin → implement `MobHealth.read()`.
3. Local notifications for daily mission.
4. Accounts: Apple Developer $99/yr (LLC needs a D-U-N-S number), Google Play $25; a Mac (or cloud Mac) for iOS builds.
Notes: Garmin Health API is business-approval/licence only and currently paused for new apps; Apple's Sleep Score isn't exposed through HealthKit (we compute our own). Watch brands that sync to Apple Health / Health Connect work via those.
