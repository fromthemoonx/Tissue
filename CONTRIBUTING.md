# Contributing to Tissue

Thanks for helping. This page covers setup, the rules every change must follow, how to test
(both the automated tests and in the game), and how to format and submit your work.

## Before anything else: no game data in the repository

Tissue runs a title you own, but **nothing from that title may enter the repository**. That
covers game files, keys, dumps, frame captures and shaders, and anything derived from them,
including data embedded in source as hex, base64 or byte arrays, and test fixtures. Build test
inputs by hand.

`cargo xtask policy` enforces this. It allows only text file types, 640 KiB per file and no
long encoded runs, it also checks untracked files, and CI runs it. Install the hook so it runs
before each commit:

```powershell
cargo xtask install-hooks
```

Keep game paths, caches, logs and captures outside the repository. `victory.toml` (your local
paths) is git-ignored, and the tools refuse to write game-derived output inside the clone.

## Supported hardware

Tissue supports **AMD Ryzen CPUs with NVIDIA GeForce RTX GPUs** only, and that is what it is
tested on. Changes are judged on that hardware. Code inherited from ReVIctory for Radeon GPUs
stays, so don't break or delete it, but improving it is out of scope here.

## Setup

- Windows 10 or 11 x64.
- [Rust](https://rustup.rs/): the toolchain is pinned in `rust-toolchain.toml` and installs
  itself on first build. The target is `x86_64-pc-windows-msvc`.
- Visual Studio Build Tools with *Desktop development with C++*.
- For in-game testing: your own copy of the title. Copy `victory.example.toml` to `victory.toml`
  and set `[paths].game_dir` to the folder that holds the title's executable.

```powershell
cargo build --locked --release -p victory                                # target\release\victory.exe
cargo build --locked --profile diag -p victory --features diagnostics    # target\diag\victory.exe
```

The `diagnostics` feature adds captures, replay, debug logs and debugging switches. Code must
build and pass Clippy both with and without it.

## Finding your way around

`CLAUDE.md` has the layout table, and each crate's `lib.rs` opens with an overview of that
crate. `victory-gpu` is about half the code, with files of 5,000 to 10,000 lines, so search
before reading whole files.

## Formatting and style

- **Don't run `cargo fmt`.** Most files are not rustfmt-clean and CI doesn't check formatting,
  so running it would rewrite hundreds of files and bury your change. Format by hand to match
  the surrounding code, and keep your diff to the lines you mean to change.
- Clippy must be clean with `-D warnings` (see below).
- Every `unsafe` block needs a `// SAFETY:` comment saying why it is sound.
  `unsafe_op_in_unsafe_fn` and `unused_must_use` are denied.
- Comments explain *why*: often the symptom seen in the game, or the measurement behind a
  number. Keep them true when you change the code.
- Put risky or behaviour-changing work behind an environment switch (`VICTORY_<NAME>`) so it
  can be compared in the game. `0` means off. In `victory-gpu`, use `switch::on` for a switch
  that is off by default and the `toggled!` macro for one that is on by default.
- Every full switch name you mention in a Markdown file must appear as a quoted string in Rust
  code outside `xtask`, or the test `documented_switches_are_read` fails.
- Users see **Tissue**. Internal names keep `victory`: `victory.exe`, the crates, the
  `VICTORY_*` switches and the `%LOCALAPPDATA%\revictory` data folder, which holds existing
  saves.
- Keep the credits and the comments that attribute code to upstream projects. The project is
  GPL-3.0-or-later. If you port code, check that its licence is compatible and credit the
  source in the commit.

## Automated tests

These are what CI runs, all on Windows. Run them before you open a pull request:

```powershell
cargo xtask policy
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --locked
cargo test --workspace --all-features --locked -- --test-threads=1
```

While you work, check and test only the crate you are changing:

```powershell
cargo check -p victory-gpu
cargo test -p victory-shader <filter>
```

- `#[ignore]`d tests need particular hardware, files outside the repository, or a process of
  their own with certain switches set; the reason is in the attribute.
- Some GPU tests run on WARP (the software D3D12 device), so they need no graphics card.

## Testing in the game

**Passing tests do not show that rendering is right.** Any change to rendering, shaders,
streaming or timing needs a run in the game. Say in your pull request whether you tried it in
the game, and on which hardware.

Shaders are translated ahead of time. On a new machine, or after a translator change, translate
them once, then warm the driver's pipelines:

```powershell
.\scripts\play.ps1 -Shaders
.\scripts\play.ps1 -Warm
```

Play with logging (logs go to `%LOCALAPPDATA%\revictory\logs`):

```powershell
.\scripts\play.ps1 -Exe "C:\path\to\your\title.exe" -Log
```

Use `-Victory <path>` to run another `victory.exe` with the same settings, for example a build
of `main` against your branch. To try a switch, add `-More @{VICTORY_<NAME>='1'}`.

### Automated benchmark

`scripts\bench.ps1` plays the game for you. It presses through the menus, waits for the world,
fixes the time and weather, measures, exits, and prints a table per spot from the log:

```powershell
# Spawn only: does it reach the world, and how fast is it standing still
.\scripts\bench.ps1 -Exe "C:\path\to\your\title.exe" -Config builtin:smoke

# Spawn, then a fast glide out and back to stress world streaming
.\scripts\bench.ps1 -Exe "C:\path\to\your\title.exe" -Config builtin:cruise

# Save your own spots with F9, then bench them all
.\scripts\bench.ps1 -Exe "C:\path\to\your\title.exe" -Bookmark
.\scripts\bench.ps1 -Exe "C:\path\to\your\title.exe"

# Read the summary of the last log again; -Report also writes a scorecard to attach to a PR
.\scripts\bench.ps1 -ParseLog -Report
```

For a fair comparison, run the same configuration on `main` and on your branch, on an idle
machine, after a warm-up run, and compare `AvgFPS` and `FrameMs` per spot. The first run after a
build or driver update compiles pipelines and is always slow.

Logs and screenshots of the game are game-derived: don't commit them. If you attach them to an
issue or a pull request, keep them to what the report needs.

## Easy-to-break things

- **Shader translator version.** Bump `TRANSLATOR_VERSION` in `crates/victory-shader/src/lib.rs`
  with any change to the translation of a shader (its DXIL, or what the host binds for it), or
  stale cached shaders get used. Don't bump it for speed, diagnostics or tests, because a bump
  makes every user translate everything again.
- **Launcher and script stay in sync.** The settings in `apps/victory/src/launcher/choices.rs`
  and `scripts/play.ps1` must match. The test `the_settings_are_those_of_the_script` compares
  them.
- **Title patches are byte-checked.** A patch or hook checks the bytes it expects and stays off
  if the build differs. Keep that for new ones.
- **Small-VRAM cards.** Consider 8 GB cards in shader and residency changes. They default to
  Series S mode.

## Commits and pull requests

- Commit subjects are `area: what changed`, in lower case, for example `gpu: keep the last
  mip resident` or `shader: lower wave reductions on Wave32`. Areas in use include `gpu`,
  `shader`, `recomp`, `loader`, `launcher`, `overlay`, `menu`, `ci` and `docs`.
- The body gives the symptom, the cause and any switch that controls the change.
- Keep one topic per pull request. Open it against `main` of
  [fromthemoonx/Tissue](https://github.com/fromthemoonx/Tissue).
- In the description, say what you tested: CI, and whether and how you ran it in the game
  (hardware, configuration, before/after numbers from `bench.ps1`).
