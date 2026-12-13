# Kids Visual Routine & Chore Board — Wiki

Welcome to the documentation Wiki for **Kids Routine Board** (`io.github.sumoward.kids-routine-board`), an [Omarchy Quattro](https://omarchy.org/manual/shell-plugins/) shell plugin built with a **Rust backend** (`omarchy-kids-routines`) and a **thin QML UI** for Morning, After School, Bedtime, and Weekend checklists.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — offline-first family software with visual countdown rings, daily streaks, and a parent-PIN-protected star reward ledger.

> **Branch note:** The full plugin implementation lives on the `main` branch of this repository (while `master` currently holds only the initial `README.md`).

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Rust 1.85+ (edition 2024) prerequisites, `scripts/build-backend.sh`, `cargo test` / `clippy`, and Omarchy bar placement
- **[Architecture](Architecture)** — QML UI (`BarWidget.qml`, `Panel.qml`, `CountdownRing.qml`), Rust JSON-lines daemon (`rust/src/`), and Mermaid diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Multi-child profiles, scheduled reminders, Argon2id parent PIN rules, and atomic state storage

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Bridging Rust + QML over JSON-lines, security-first Argon2id PIN flows, and testing desktop widgets headlessly

## What Was Explored Here

- Bridging a lightweight Quickshell/Qt 6 `bar-widget` with a compiled Rust backend over **stdin/stdout JSON-lines** (`daemon`, `oneshot`, `bar-summary`)
- Designing a security-conscious **Argon2id** parent PIN flow with brute-force lockout (5 attempts → 30s cooldown) where PINs never touch CLI arguments
- Persisting state atomically via temp-file + `fsync` + rename with `0600` permissions