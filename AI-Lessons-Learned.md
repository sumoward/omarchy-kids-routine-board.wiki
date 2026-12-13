# AI & Agent Lessons Learned (Kids Routine Board)

This page records what we learned about working with AI and autonomous coding agents while building **Kids Visual Routine & Chore Board** (`sumoward/omarchy-kids-routine-board`).

## How AI & Agents Interacted with Rust + QML

- **JSON-lines stdin/stdout is an ideal agent-friendly boundary:** Splitting the plugin into a compiled Rust backend (`omarchy-kids-routines` supporting `daemon`, `oneshot`, and `bar-summary`) and a thin QML UI (`BarWidget.qml`, `Panel.qml`, `CountdownRing.qml`) let agents verify every routine rule, streak transition, and ledger mutation with `cargo test` and `cargo clippy`.
- **Security constraints work best when stated as invariants:** Requiring Argon2id hashing, brute-force lockout (5 attempts → 30s cooldown), atomic `0600` temp-file + `fsync` + rename persistence, and forbidding PINs in CLI arguments gave the agent crisp acceptance criteria to enforce and test.
- **Rust edition 2024 + strict Clippy catches logic bugs early:** Compiler borrow checks and `clippy` lints turned state-management and serialization mistakes into immediate, actionable errors during agent builds.

## Verification Boundaries

- **Backend invariants vs. Qt 6 visual polish:** Streak preservation, star ledger math, and lockout timing are 100% verifiable via Rust tests, whereas QML canvas countdown rings, multi-child panel layout, and bar-widget truncation still need a visual pass in Omarchy Quattro.
- **Branch visibility:** Keeping the full implementation on `main` while `master` stayed a 2-line stub meant visitors saw an almost empty landing page until `master`'s README was synced.

## Practical Takeaways

- **Put all state and security logic in the compiled backend:** Treat QML strictly as a renderer and input forwarder so agents can prove correctness with fast unit tests.
- **Never pass secrets over CLI flags:** Using stdin JSON-lines avoids leaking parent PINs in `ps` output and gives both humans and agents a single uniform protocol.
- **Test crash-safe persistence explicitly:** Verify temp-file + `fsync` + rename atomic writes in automated tests so power-loss safety isn't left to chance.
