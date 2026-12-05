# CLAUDE.md

Tissue is a Windows x64 compatibility layer, in Rust, that runs one Xbox Series title natively
on PC. It maps the title's own x86-64 executable into our process, implements the console system
APIs it imports, and translates its D3D12.X command streams and GFX10 (RDNA 2) shaders to PC D3D12
and DXIL. It is a fork of ReVIctory (`ReTerryDavis/ReVIctory`), itself built on VIctory.

Naming: everything users see says **Tissue** (README, images, launcher, overlay, window titles).
Internal names keep `victory`: `victory.exe`, crates, `VICTORY_*` switches. The data folder stays
`%LOCALAPPDATA%\revictory` because it holds existing saves, settings and caches. Keep the
credits and the comments that attribute code to upstream projects.

`README.md` is the user-facing reference for launcher, script options and switches.

## Rule #1: nothing from the game goes in the repository

- No game files, keys, dumps, captures, shaders or data derived from them, including embedded in
  source as hex, base64 or byte arrays, and including test fixtures. Build test inputs by hand.
- `cargo xtask policy` enforces this with an allowlist (text file types, 640 KiB per file, no long
  encoded runs). It also checks untracked files, and runs as a test in CI.
- Don't add to `EXCEPTIONS` in `xtask/src/policy.rs` without asking; each entry is an owner's decision.
- Game paths, caches, logs and captures live outside the repo. The tools refuse to write
  game-derived output below `.victory-root`.
- `victory.toml` (local paths) and `docs/` are git-ignored. Code comments cite files such as
  `docs/asset-policy.md` that are therefore not in a clone.

## Commands

```powershell
cargo check -p victory-gpu                        # quick check of one crate
cargo test -p victory-shader <filter>             # tests of one crate
cargo build --locked --release -p victory         # target\release\victory.exe
cargo build --locked --profile diag -p victory --features diagnostics   # target\diag\victory.exe
cargo xtask policy                                # asset policy
cargo xtask install-hooks                         # policy check before each commit
```

What CI runs, all on Windows:

```powershell
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --locked
cargo test --workspace --all-features --locked -- --test-threads=1
```

- The toolchain is pinned in `rust-toolchain.toml`; the target is `x86_64-pc-windows-msvc`.
- `diagnostics` gates captures, replay, debug logs and debugging switches. Code must build and
  pass Clippy with and without it.
- `#[ignore]`d tests need particular hardware, files outside the repo, or a process of their own
  with certain switches set; the reason is in the attribute.
- Don't run `cargo fmt`: most files are not rustfmt-clean and CI doesn't check it, so it would
  rewrite hundreds of files. Match the surrounding code by hand.

Running the game needs the user's own copy: `scripts\play.ps1 -Exe <path> -Log`, with logs in
`%LOCALAPPDATA%\revictory\logs`. Tests passing does not show that rendering is right, so say when
a change has not been tried in the game.

## Layout

| Path | What it does |
|---|---|
| `apps/victory` | CLI (`src/main.rs`), `run`, shader translation and warming, Win32 launcher (`src/launcher/`) |
| `crates/victory-loader` | Maps the title's image and applies byte-checked load-time patches |
| `crates/victory-hle` | Console system APIs (`src/modules/`): memory, DirectStorage, audio, input, profiles |
| `crates/victory-gpu` | D3D12.X on host D3D12: lists, descriptors, textures, residency, upscalers, F1/F3 overlay |
| `crates/victory-shader` | Shader containers and GFX10 → DXIL translation (`src/gfx10/`, `src/emit/`) |
| `crates/victory-dxil` | LLVM 3.7 / DXIL bitcode IR, optimization passes, container writer |
| `crates/victory-recomp` | Rust replacements for selected hot title functions |
| `crates/victory-replay` | Offline replay and analysis of frame captures (diagnostics builds) |
| `crates/victory-formats` | Pure decoders: tiled textures, BCPack, XMA |
| `crates/victory-game` | Title-specific containers and build identities |
| `crates/victory-pe`, `-pipeline`, `-core` | PE parsing; conversion cache; config, logging, runtime asset guard |
| `xtask` | Repository checks |

Each crate's `lib.rs` opens with a module-level overview; read it before working in that crate.
`victory-gpu` is about half the code, with several files of 5,000 to 10,000 lines, so search
before reading whole files.

## Things that are easy to break

- **Shader translator version.** Bump `TRANSLATOR_VERSION` in `crates/victory-shader/src/lib.rs`
  with any change to the translation of a shader (its DXIL, or what the host binds for it).
  Otherwise stale cached shaders are used. Leave it for speed, diagnostics, tests, or shaders that
  did not translate before: a bump makes every user translate everything again.
- **Launcher and script stay in sync.** The settings in `apps/victory/src/launcher/choices.rs` and
  `scripts/play.ps1` must match; the test `the_settings_are_those_of_the_script` compares them.
- **Documented switches must exist.** Every full switch name in any Markdown file, this one
  included, must appear as a quoted string in Rust code outside `xtask`, or the test
  `documented_switches_are_read` fails.
- **Title patches are byte-checked.** A patch or hook verifies the bytes it expects and stays off
  if the build differs. Keep that for new ones.
- **Tissue targets AMD Ryzen CPUs with NVIDIA GPUs only** (the owner's RTX 3060 12 GB). Tune and
  test for NVIDIA, which needs Wave32 lowering; don't spend effort on Radeon (Wave64) or Intel
  paths, but don't break or delete the upstream AMD code either. Consider both wave sizes
  and small-VRAM cards, in shader and residency changes.

## Conventions

- Risky or behaviour-changing work goes behind a `VICTORY_*` environment switch so it can be
  compared in the game. `0` means off. In `victory-gpu`, use `switch::on` for off by default and
  the `toggled!` macro for on by default.
- `unsafe` blocks need a `// SAFETY:` comment; `unsafe_op_in_unsafe_fn` and `unused_must_use` are
  denied.
- Comments explain why, often with the symptom seen in the game or the measurement behind a
  number. Keep them true when the code changes.
- Commit subjects are `area: what changed` in lower case (`gpu:`, `shader:`, `launcher:`, `menu:`),
  with a body giving the symptom, the cause and any switch.
- The project is GPL-3.0-or-later. Credit the source project in the commit when porting code, and
  check that its licence is compatible.
