# Setup and Build

> **Branch note:** The full plugin implementation lives on the `main` branch (`master` currently holds only the initial `README.md`).

## Prerequisites

- **Build:** **Rust toolchain** (`rustc` and `cargo`, edition **2024** / Rust **1.85+**)
- **Runtime:** **Omarchy Quattro (4.5+)** running `omarchy-shell` (Quickshell / Qt 6). No external database, daemon manager, or network access required.

## Install & Build Backend

```bash
omarchy plugin add https://github.com/sumoward/omarchy-kids-routine-board.git
~/.config/omarchy/plugins/io.github.sumoward.kids-routine-board/scripts/build-backend.sh
omarchy plugin enable io.github.sumoward.kids-routine-board
omarchy bar put io.github.sumoward.kids-routine-board --section right
```

> Note: If installing from the default branch before `main` is merged into `master`, check out `main` inside the plugin directory before running `scripts/build-backend.sh`.

## Rust Tests, Clippy & QML Validation

```bash
cd rust
cargo test
cargo clippy --all-targets -- -D warnings
cargo build --release
```

On an Omarchy desktop, validate the plugin folder and QML imports:

```bash
omarchy plugin validate ~/.config/omarchy/plugins/io.github.sumoward.kids-routine-board
qmllint -I "$OMARCHY_PATH/shell" BarWidget.qml Panel.qml CountdownRing.qml PlainText.qml
```