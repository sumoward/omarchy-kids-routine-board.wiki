# Architecture

Kids Routine Board splits a thin Quickshell/Qt 6 QML frontend from a compiled Rust crate (`omarchy-kids-routines`) communicating over newline-delimited JSON (`daemon`, `oneshot`, and `bar-summary` modes).

## Component & IPC Flow

```mermaid
flowchart TD
    BAR["BarWidget.qml (Bar Summary & Scheduled Reminder Polling)"] -->|bar-summary| BIN["bin/omarchy-kids-routines (rust/src/main.rs)"]
    PANEL["Panel.qml (Checklist, Star Jar, Parent Mode, CountdownRing.qml)"] <-->|stdin/stdout JSON-lines daemon| BIN
    BIN --> PROTO["rust/src/protocol.rs"]
    PROTO --> SCHED["schedule.rs & streaks.rs"]
    PROTO --> PIN["pin.rs (Argon2id + 5-Attempt Lockout)"]
    PROTO --> LEDGER["ledger.rs (Star Balance & Rewards)"]
    PROTO --> STORE["storage.rs (Atomic fsync + rename, 0600)"]
    STORE --> FILE["~/.local/state/omarchy-kids-routines/state.json"]
```

## Directory Breakdown (`main` branch)

| Path | Responsibility |
| --- | --- |
| `manifest.json` | Omarchy Quattro plugin manifest (`io.github.sumoward.kids-routine-board`, `bar-widget`, `showNextStep`, `autoReminderHighlight`) |
| `BarWidget.qml` | Compact bar widget (`☀️ 3/5 ★ · 🪥 Brush teeth`) and scheduled reminder polling |
| `Panel.qml` | `KeyboardPanel` UI for Checklist, Star Jar, and Parent Mode |
| `CountdownRing.qml`, `PlainText.qml`, `Helpers.js` | Canvas circular countdown ring, plain-text wrapper, and markup/duration helpers |
| `i18n/en.json` | English localization catalog |
| `scripts/build-backend.sh` | Compiles release Rust binary into `./bin/omarchy-kids-routines` |
| `rust/src/` (`models.rs`, `pin.rs`, `schedule.rs`, `streaks.rs`, `ledger.rs`, `storage.rs`, `protocol.rs`, `main.rs`) | Rust backend crate using `argon2`, `chrono`, `serde`, `serde_json`, `dirs`, `thiserror`, and `uuid` |