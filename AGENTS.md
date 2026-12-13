# AGENTS.md — Versemend

## What this repo is

Versemend — a fantasy role-playing game where you mend a kingdom's
failing magic by writing real Lua. A Nice Thoughts Ranch project.

In the kingdom, magic is written: spells are programs in Lua, and the
player is the Apprentice, a young spellwright who travels the kingdom
setting its enchantments right by out-diagnosing broken magic in
running code. Commissions are taken at the guildhall, one domain of
the language at a time; inscription repairs hand the player a real
program with a seam in it to fix in the game's embedded Lua
interpreter; each domain ends in a guild trial that must run under
the real interpreter and pass its full gate.

## Status (per the README)

In development. The first two domains are built and fully gated —
147 automated checks, zero failures, with identical proof
transcripts across the in-process, system-Lua, and LuaJIT-strand
routes — and the remaining domains are being built one at a time,
in curriculum order. This repo carries the Rust host, the Android
packaging, and the game itself. Free on release.

## Curriculum and conventions the evidence states

- A fourteen-domain curriculum, from first values and control flow
  through tables, closures, metatables, coroutines, and on to the
  C API and embedding — each domain a region with its own master,
  commissions, and trial.
- What is taught is Tiger Style Lua: contracts stated before code,
  every loop bounded by a named constant, errors returned as values
  and never swallowed.
- Real programs, really run: repairs and trials execute in an
  embedded Lua 5.5 interpreter (with a LuaJIT strand in the endgame
  wing), gated by the programs' own test suites — half validation,
  half adversarial.
- Deterministic by design: runs are proven, checksummed, and
  replayable, the same way on the desktop host and the Android build.
- Stack from the README: Rust and vendored Lua 5.5 (via mlua), with
  a two-process LuaJIT strand; badges name Lua 5.5, Rust, and
  Neovim nightly.

## Layout

- `host/` — the Rust host (per the README, this repo carries it).
- `jitrunner/`, `versemend-tui/` — top-level components as listed.
- Root shell scripts: `android-build.sh`, `rebuild-apk.sh`,
  `drive-a.sh`, `drive-e.sh`, `drive-full.sh`, `gate2.sh`,
  `gui-smoke.sh`, `ime-rebuild.sh`, `stage1-gates.sh`.
- `docs/` — `GATES.md` and `PHORGE-PLAN.md`.
- `flake.nix` / `flake.lock` — reproducible dev environment (fleet
  pin; dev shell provides git).

## Build and test

No Cargo.toml, package.json, Makefile, or justfile is shown in this
repo's root listing, and the README names no single build command.
The gate and build entry points evidenced are the root shell scripts
listed above (notably `stage1-gates.sh` and `gate2.sh` for gates,
`android-build.sh` / `rebuild-apk.sh` for the Android build) and the
gate record in `docs/GATES.md`. Read the relevant script and
`docs/GATES.md` before running anything; do not substitute an
invented cargo or just command.

## Memory and skills

- No `.ai/` roadmap, `.agents/memory/` directory, or `skills/`
  directory is shown in this repo's root listing. Do not invent one.
