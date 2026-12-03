# Versemend — gate-script index

The nine operational scripts at the repo root, one line each, read
from the scripts themselves (2026-12-02). Most operate on the
re-host tree under `~/.local/share/pax/versemend-rehost/` (host in
`host/`, evidence in `evidence/`) rather than on this checkout, and
the Android drives expect emulator `emulator-5560`.

| Script | What it gates / does |
|---|---|
| `stage1-gates.sh` | Stage 1 host gates: `cargo test`, clippy `-D warnings`, `cargo fmt --check`, release builds of host + jitrunner, then the adoption check — `--selftest` transcript compared byte-for-byte with the slice transcript. |
| `gate2.sh` | Second host gate pass: `cargo fmt` + `--check`, clippy `-D warnings`, `cargo test`, release build, each with its own log in evidence. |
| `gui-smoke.sh` | Desktop GUI smoke: runs the release host 25 s under Xvfb (software GL, null sink), then screenshot mode; pass evidence is the `FIRST_FRAME_MS` / `SHOTS_COLLECTED` lines. |
| `android-build.sh` | Android build: release libs for x86_64 + arm64 Android targets, then Gradle `assembleRelease`; lists and checksums the APK. |
| `rebuild-apk.sh` | Rebuild-only APK pass: Gradle `assembleRelease`, checksum, install on the emulator, relaunch, screenshot of the title screen. |
| `ime-rebuild.sh` | IME rebuild: Android-target clippy, release libs for both Android targets, Gradle assemble, install, force-stop and data clear. |
| `drive-a.sh` | Android drive part 1: APK badging, install, version assert via `dumpsys` (versionCode/versionName) before screenshots, launch, title screenshot. |
| `drive-e.sh` | Android drive part 2: editor reset by keyevent surgery, re-enter the L1 editor, clear the starter program, with IME-visibility checks and screenshots. |
| `drive-full.sh` | Full-loop Android drive: fresh launch through title/hub into the L1 editor with soft-key IME typing proof, screenshots at each beat. |

Run order (as the filenames imply): `stage1-gates.sh` → `gate2.sh`
→ `gui-smoke.sh` for the host; `android-build.sh` (or
`ime-rebuild.sh` / `rebuild-apk.sh` for rebuilds) → `drive-a.sh` →
`drive-e.sh` / `drive-full.sh` for Android.

## Version-register correction — NOTE (proposed, not enacted)

`host/Cargo.toml` carries `version = "1.0.0"`. Under the estate
two-register rule, 1.0.0 is a production-register commitment
(gates green + public surface stable across two consecutive
releases + Owner ruling), while this title's own README records
2 of its 14 curriculum domains built and fully gated — a
development-register state (SemVer 0.x). The satellite crates
already sit in the development register (`versemend-jitrunner`
0.1.0, `versemend-tui` 0.1.0).

**Proposal for an Owner ruling:** re-version the host crate into
the development register (e.g. 0.2.0) at the next host change.
Crossing — or un-crossing — a register boundary is an Owner act;
this note proposes and does not enact it. No version string in
this repo was changed by the change that added this note.
