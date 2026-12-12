# Usage and FAQ

## Routines, Countdowns & Streaks

- **Multi-child profiles:** Switch between children directly in `Panel.qml`; each child maintains independent routines, daily logs, streaks, rewards, and star ledger entries.
- **Scheduled windows:** Automatically selects Morning, After School, Bedtime, or Weekend routines by local day/time and highlights the bar widget when unfinished steps remain.
- **Timed steps:** Tasks like 2-minute toothbrushing or 5-minute room tidying display a Canvas circular `CountdownRing` and auto-check on completion.
- **Streaks & bonus stars:** Preserves yesterday's streak until end-of-day and awards routine completion bonus stars once per day.

## Parent PIN & Local Storage

- **Argon2id PIN protection:** Protects adding/removing child profiles, editing routines/rewards, star adjustments, and reward redemptions. Five wrong attempts trigger a 30-second cooldown, and PINs are sent strictly via stdin JSON-lines (never CLI arguments).
- **State file & testing overrides:** Persists atomically to `~/.local/state/omarchy-kids-routines/state.json` (`0600` permissions). Override the state path for testing with `OMARCHY_KIDS_STATE_DIR=/path/to/dir` or `--state-file /path/to/state.json`.