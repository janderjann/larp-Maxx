# larp-Maxx

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

**larp-Maxx** is a curated, AMD RDNA 3-verified fork of the open-source Xbox Series compatibility layer (targeting GTA VI on Windows x64 from user-supplied files), built from [LarpCity (`larp`)](https://github.com/gamingwithhomie/larp) and [`iceboerg00/larp-amd`](https://github.com/iceboerg00/larp-amd), inheriting the [VIctory](https://github.com/Marvisak/VIctory), CNF `larp`, [Darner](https://github.com/tyr0nsur/Darner), and [XCL](https://github.com/ivall/xcl) foundations (`GPL-3.0-or-later`).

Its goal is maximum runtime stability and smooth **AMD FSR Frame Generation** frame pacing on Windows 11 x64 by selectively integrating vetted upstream fixes onto a known-good Frame Generation baseline rather than pulling experimental DX12 queue rewrites unverified on RDNA 3.

> **Disclaimer:** This repository contains **no game files, executables, keys, or proprietary assets**. You must supply your own legally obtained console files. Not affiliated with or endorsed by Rockstar Games, Take-Two Interactive, or Microsoft.

---

## What Makes `larp-Maxx` Different (`v1.3.2-max`)

### 1. Dedicated Present-Queue Frame Generation Baseline
`larp-Maxx` preserves the dedicated Present-Queue architecture (`1636426d` from the `v1.3.1-max` baseline) and intentionally excludes single-queue FG/heap rewrites (`ef2e77cc` / `278c8452`) that caused frame-pacing hitches and instability during testing on Radeon RX 7900 XT.

### 2. 19 Curated Stability, Shader & Performance Patches over `v1.3.1-max`
- **GPU / Sparse Memory & Subrender Performance**
  - Ordered graphics queue submission before sparse tile map/unmap operations (`e9dc4e2d`)
  - Zero-lock TLS cache with 64-way sharded fallback for `track_cell` and `shadow_view` (`1b2e597f`)
- **RDNA / DXIL Shader Translation & Correctness**
  - Lazy shader decode slot initialization on reachable control flow (`beac7c1c`)
  - Operandless VOP1 and VOP3 `CMPX` execution mask decoding (`0e46ff86`)
  - Wave32 `lane_uniform` implicit dst VGPR tracking & `console_lane` DPP `row_mask` (`77339dad`)
  - Multi-wave `s_barrier` guard preventing unsafe wave-wide widening (`35711e9e`)
  - 16-bit integer operand inline float bit reading (`a929d303`)
  - `host_is_amd` vendor flag wiring (`e165ee72`)
  - Native DXIL `Ubfe` / `Ibfe` bitfield extract lowering (`7f2153fa`)
  - Conditional ballot extract rewrite and mod-64 `WAVE_READ_AT` lane wrapping (`293c81e0`)
- **DirectStorage, HLE, Input & Localization**
  - DirectStorage staging size `u64` clamp (`0c9aec33`) and manifest `SizeMB` saturation (`843b8009`)
  - `0x`-prefixed and spaced manifest `TitleId` parsing (`f4df4de9`)
  - Vehicle binding migration for older Classic profiles (`761505fc`)
  - Captured mouse cursor clip restoration when dropped by Windows (`db1bec4a`)
  - Active profile key shown in `F10 -> Controls` default hint (`66dfd2c8`)
  - Long `winmm.dll` host path support past 520 units (`f89a9525`)
  - `GetUserPreferredUILanguages` buffer-growth retry (`a86372bd`)
  - Whitespace-trimmed exact `LARP_*` opt-in environment switches (`6e458b36`)

---

## Verified Test Environment (`v1.3.2-max`)

| Component | Tested Configuration |
|---|---|
| **CPU** | AMD Ryzen 9 7900X3D (12-Core) |
| **GPU** | AMD Radeon RX 7900 XT (Adrenalin Driver `32.0.32015.7029`) |
| **Memory** | 32 GB DDR5 (31.1 GB usable) |
| **OS** | Microsoft Windows 11 Pro (Build `26300`) |
| **Workspace Test Suite** | `cargo test --workspace` — **1402 passed, 0 failed, 60 ignored** |
| **In-Game Verification** | Verified stable in-world gameplay with **FSR Frame Generation** active (`frame_rate = 60`, `gpu_debug = off`) |
| **Release Binary SHA-256 (`larp.exe`)** | `F7ECA47EB4749CB6E179D949E6DDED59463C9CEF2DB48A164FF2CD06B86BDA7C` (`21,043,200` bytes) |

### Recommended Runtime Settings
For RDNA 3 (`RX 7900 XT` / Series X profile):
- `options.ini`: `frame_rate = 60`, `gpu_debug = off`, `stream_budget = default`, `wave_lanes = default`, `fsr_fg_version = default`, `heap_first_lane = default`
- Launcher environment tuning: `LARP_PIPELINE_WAIT_MS=8`, `LARP_PRELOAD_THREADS=18`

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
