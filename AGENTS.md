# AGENTS.md — Sonar Invariants

Sonar is a zero-trust GNOME Shell extension under `studio2201`.

## Verify
- Run headless suites in `tests/` (`test_functional.js`, `test_refusal.js`) via `gjs -m`.

## Hard Invariants
- **Page rule:** Every `.js` file is `16..=256` lines, `<= 128` chars/line, `<= 32` `.js` pages total.
- **Directory density:** `<= 8` visible entries per directory; no banned generic names.
- **Headers & ES2022:** SPDX line 1 + concise description line 2; zero `var`, strict `===`/`!==`.
- **Safety:** Zero `eval`/`Function`, bounded loops, named `GLib` timers cleaned up on `disable()`.
- **Process boundary:** `prefs.js` and its imports must never import compositor typelibs (`Meta`, `Clutter`, `St`, `Shell`).

See `README.md` and `tests/test_refusal.js` for module inventory and invariants.

- Git: Commit & push to https://git.donkey-augmented.ts.net/ (SSH :2222); weekly Tue 06:00 HST sync mirrors to GitHub.
