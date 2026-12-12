# larp-Maxx

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

**larp-Maxx** is a curated, AMD RDNA 3-verified fork of the open-source Xbox Series compatibility layer (targeting GTA VI on Windows x64 from user-supplied files), built from [LarpCity (`larp`)](https://github.com/gamingwithhomie/larp) and [`iceboerg00/larp-amd`](https://github.com/iceboerg00/larp-amd), inheriting the [VIctory](https://github.com/Marvisak/VIctory), CNF `larp`, [Darner](https://github.com/tyr0nsur/Darner), and [XCL](https://github.com/ivall/xcl) foundations (`GPL-3.0-or-later`).

Its goal is maximum runtime stability and smooth **AMD FSR Frame Generation** frame pacing on Windows 11 x64 by selectively integrating vetted upstream fixes onto a known-good Frame Generation baseline rather than pulling experimental DX12 queue rewrites unverified on RDNA 3.

> **Disclaimer:** This repository contains **no game files, executables, keys, or proprietary assets**. You must supply your own legally obtained console files. Not affiliated with or endorsed by Rockstar Games, Take-Two Interactive, or Microsoft.

---

## What Makes `larp-Maxx` Different (`v1.3.5-max`)

### 1. Dedicated Present-Queue Frame Generation Baseline
`larp-Maxx` preserves the dedicated Present-Queue architecture (`1636426d` from `v1.3.1-max`) and intentionally excludes experimental queue/single-queue FG rewrites (`ef2e77cc` / `278c8452`) that caused frame-pacing hitches during testing on Radeon RX 7900 XT.

### 2. Curated Patch Progression (`v1.3.2-max` → `v1.3.5-max`)
- **`v1.3.5-max` (Latest):**
  - Bounded 1 s card-wait slices with `GetDeviceRemovedReason` checks (`#3372`) & avoiding premature D3D12 device initialization during early CPU fence waits (`#6123`)
  - Texture upload queue epoch accounting on concurrent releases during `read_late` (`#3732`) & descriptor kept-view second chance (`#3438`)
  - RT shared BLAS slab buffer deduplication (`#6124`) & 1D unknown-format `XGCreateTextureComputer` probe fix (`#6248`)
  - `v_dot4_i32_i8` / `v_dot4c_i32_i8` GFX10 integer dot-product lowering (`#5590`)
  - `fast-bcpack v0.2.0` DirectStorage texture decoding (`#3784`)
  - Opt-in `LARP_OPT_RECORD_PRIORITY=1` raising title recording threads to `THREAD_PRIORITY_HIGHEST` (`#6004`)
  - Delayed crash-dump exception lifetime fix (`#6188`)
- **`v1.3.3-max` & `v1.3.4-max`:**
  - `host_float` `min`/`max`/`med3` fast-paths (`0b101`), WaveSize(32) compute emission, RDNA3 repeated branch-condition folding, fast constant-mask `cmp_class`/`trunc24` + `readfirstlane` empty-EXEC fix
  - `copy_into_block` out-of-range fail-closed guard, `LARP_RAY_TRACING=0` off toggle, `F10` session/total playtime display, gamepad access to LARP Settings from pause menu, PE section/RVA bounds hardening, and `larp tdr` timeout CLI helper
- **`v1.3.2-max`:**
  - 19 stability, sparse memory ordering (`e9dc4e2d`), lockless `track_cell`/`shadow_view` TLS cache (`1b2e597f`), DXIL shader, DirectStorage clamp & input fixes

---

## Verified Test Environment (`v1.3.5-max`)

| Component | Configuration |
|---|---|
| **CPU** | AMD Ryzen 9 7900X3D (12-Core) |
| **GPU** | AMD Radeon RX 7900 XT (Adrenalin Driver `32.0.32015.7029`) |
| **Memory** | 32 GB DDR5 (31.1 GB usable) |
| **OS** | Microsoft Windows 11 Pro (Build `26300`) |
| **Workspace Test Suite** | `cargo test --workspace` — **1477 passed, 0 failed, 60 ignored** |
| **Checksums (`larp.exe` & archive)** | Listed in the GitHub [**Release Notes**](https://github.com/janderjann/larp-Maxx/releases/latest) and `BUILD.txt` |

### Recommended Runtime Settings
For RDNA 3 (`RX 7900 XT` / Series X profile):
- `options.ini`: `frame_rate = 60`, `gpu_debug = off`, `stream_budget = default`, `wave_lanes = default`, `fsr_fg_version = default`, `heap_first_lane = default`
- Launcher environment tuning: `LARP_PIPELINE_WAIT_MS=8`, `LARP_PRELOAD_THREADS=18`, `LARP_OPT_RECORD_PRIORITY=1`
- If Windows resets the GPU on heavy shader stalls (`0x887A0006`): run `larp tdr --delay 10` as Administrator once and restart Windows.

---

## Quick Update (Existing `Larp` / `Larp-AMD` Package)

If you already have a working `Larp-AMD` / `Larp` folder containing your redistributable runtime DLLs (`D3D12\`, `fsr\`, `dlss\`):
1. Download the `UPDATE` archive from [**Releases**](https://github.com/janderjann/larp-Maxx/releases/latest).
2. Back up your existing `bin\larp.exe` and `bin\shader-replace\` folder.
3. Extract `bin\larp.exe` and `bin\shader-replace\` into your existing `Larp\` directory (preserving your `data\`, `cache\`, `options.ini`, and `game-dir.txt`).
4. Verify the binary checksum against the release notes (`Get-FileHash .\bin\larp.exe -Algorithm SHA256`).

---

## Building from Source

### Prerequisites
- Windows 10 / 11 x64
- Rust (`stable` toolchain via `rustup`)
- Visual Studio 2022 C++ Build Tools & Windows 10/11 SDK (`dxc.exe`)

### Build & Test Commands
```powershell
$env:RUSTUP_TOOLCHAIN = 'stable'
cargo test --workspace -- --test-threads=16
cargo build --release -p larp
```

Outputs are generated at:
- `target\release\larp.exe`
- `target\shader-replace\` (162 compiled replacement shaders)

Copy both into your `Larp\bin\` runtime folder alongside the redistributable D3D12 Agility SDK and FSR/DLSS libraries, then launch via `series-x.cmd` or `series-s.cmd`.

---

## Upstream Credits & License

`larp-Maxx` builds directly on the work of the upstream projects and contributors:
- **LarpCity (`larp`)** — `gamingwithhomie/larp` / `larpcity/larp`
- **`larp-amd`** — `iceboerg00/larp-amd`
- **VIctory** — `Marvisak/VIctory`
- **Darner** — `tyr0nsur/Darner`
- **CNF `larp`** — original `1c2a608` base
- **XCL** — `ivall/xcl` (`GPL-2.0-only` behavioral reference)

Licensed under **GNU General Public License v3.0 or later (`GPL-3.0-or-later`)**. See [LICENSE](LICENSE).
