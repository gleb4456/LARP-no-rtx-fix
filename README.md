# GTA VI on GPUs without hardware ray tracing (software RT port)

A portable **larp** (DelusionFix 1.6.0) build with a patched layer that traces the
game's ray queries **in software**, on shader ALUs, instead of handing them to DXR
hardware.

The game requires DXR tier 1.1 and normally refuses to start on cards without
ray-tracing units (GTX 10/16 series, RX 5000/Vega, many iGPUs). With this build it
starts **and renders the real lighting, shadows and GI** on such cards —
at the cost of speed.

Tested on an **NVIDIA GTX 1630 4 GB**: 11-13 fps native, 21-26 fps displayed with
MVFG frame generation, at 1280x720 output (FSR performance, 640x368 internal).

> **No game files are included.** You must own a copy of the Xbox Series version of
> the game (`game_scarlett_master.exe`). This repository ships only the compatibility
> layer and its patches.

---

## How it works

GTA VI's shaders contain their own BVH traversal walks (`image_bvh_intersect_ray`
node tests). larp translates the console GPU code to HLSL/DXIL. Because Windows has
no such instruction, larp already ships a **software emulation of the node test**
(`crates/larp-shader/src/emit/intersect.rs`): it reads BVH nodes out of the title's
memory and does the slab/triangle tests in plain arithmetic.

For speed, larp normally **replaces the whole walk** with one hardware inline
`RayQuery` per program listed in a substitution table
(`crates/larp-shader/src/emit/sites.rs`). On a GPU without DXR those programs
cannot compile, their dispatches are dropped, and the world renders flat
(black interiors or a white wash).

The patch makes `sites::plan()` return `None` when `LARP_SOFT_RT=1`, so the walk
stays in the translated program and runs on the emulated node test. Ray tracing
then works on any D3D12 card.

The exact change:

```rust
pub(crate) fn plan(hash: u64, native: &crate::NativeProgram, p: &Program) -> Option<Result<Plan, String>> {
    static SOFT: std::sync::OnceLock<bool> = std::sync::OnceLock::new();
    if *SOFT.get_or_init(|| std::env::var_os("LARP_SOFT_RT").is_some_and(|v| v != "0")) {
        return None;
    }
    let entry = TABLE.iter().find(|e| e.hash == hash)?;
    Some(check_all(entry, native, p))
}
```

Runtime switches used by `play.cmd`:

| Variable | Why |
|---|---|
| `LARP_ALLOW_NO_RT=1` | start on a device without DXR (otherwise exit code 78) |
| `LARP_SOFT_RT=1` | the patch above: keep the BVH walks |
| `LARP_SHADER_REPLACE=<empty folder>` | disable the precompiled replacement shaders, they are built with `RayQuery` and cannot run on this GPU |
| `LARP_MOUSE_CAMERA=stick` | mouse drives the right stick (weapon wheel, menus) |
| `LARP_LOW_VRAM=1`, `LARP_KEPT_MIPS_MB=256` | 4 GB card tuning |
| `LARP_PRELOAD_THREADS=8` | pipeline compiler workers |

---

## Requirements

- Windows 10 22H2+ / Windows 11, 64-bit
- Any DirectX 12 GPU (ray-tracing hardware **not** required)
- 16 GB RAM, SSD strongly recommended
- Your own game files (`game_scarlett_master.exe`)
- Recent GPU driver

---

## Install

1. Download the release ZIP and extract it to a folder of its own
   (not `Program Files`, not inside the game folder).
2. Run `configure.cmd` once:
   - point it at your game folder;
   - keep the resolution at `1280x720` (already set in `options.ini`);
   - accept the Agility SDK / runtimes offers if it asks.
   Alternatively put the path into `options.ini` on the `game_dir` line.
3. Run `play.cmd`.

### First start is slow

`warm = all` in `options.ini` makes the layer compile **all** recorded pipelines
up front: 40 minutes to a few hours depending on CPU, once. Later starts read the
cache and load in about a minute.

Want in faster? Set `warm = off`; pipelines will be compiled during play (with
hitches).

Pipelines are compiled **per GPU and driver**, so the cache cannot be shipped.
Each user builds their own.

---

## Controls

| Key | Action |
|---|---|
| F9 | performance panel (fps, VRAM; the green number in brackets is the frame-generated rate) |
| F10 | settings: upscaler (FSR), mode, frame generation, exposure |
| Tab | weapon wheel (hold and move the mouse, left click selects) |
| Enter | A |
| R / Backspace | B |
| Q | RB |
| F | Y |
| Esc | Menu |

Mouse + keyboard work out of the box, a controller works too.

---

## Settings tuned for weak cards

Already applied in `data/<title>/settings.ini`:

```ini
upscaler = fsr                 ; FSR works on any GPU
upscaler_mode = performance    ; 640x368 internal -> 1280x720 output
frame_generation = 2x
frame_generator = mvfg         ; motion-vector frame gen, no tensor cores needed
rt_directional_shadows = low
rt_local_shadows = low
bvh_quality = low
lod_scale = 0.5
texture_quality = low
taa = 0
```

Fewer pixels means fewer rays: dropping the output to `640x360` in `options.ini`
gives roughly 4x less ray work.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Game exits with `unsupported GPU ... DXR tier 0.0` | `LARP_ALLOW_NO_RT=1` is missing (it is set in `play.cmd`) |
| Flat white or black world | `LARP_SOFT_RT=1` missing, or the replacement-shader folder is not empty |
| Shaders seem to be ignored / old picture | delete `cache\shaders` so translations are rebuilt with the walks |
| Very low fps | lower the output resolution; keep FSR performance |
| No sound | set a real playback device as default (not a virtual cable), 16-bit 48 kHz |
| Long first launch | pipeline compilation, see above |

---

## Performance reference (GTX 1630 4 GB, 16 GB RAM)

| Build | Result |
|---|---|
| 1.x without the patch (`LARP_ALLOW_NO_RT`) | runs, but the world is flat: black interiors or a white wash, 3-5 fps |
| **this build (software RT)** | real lighting, 11-13 fps native, 21-26 fps with MVFG, 3600-5000 draws/frame |

A hardware-RT card does the same rays in hardware; this build trades speed for
correctness on cards that cannot do them natively.

---

## Building the patched layer

```powershell
git clone <this repo>
cd src/larp-src
# apply the patch to crates/larp-shader/src/emit/sites.rs (see PATCH-soft-rt.txt)
cargo build --release -p larp
# low-RAM machines: cargo build --release -p larp -j 2   with CARGO_PROFILE_RELEASE_DEBUG=0
```

The built `larp.exe` goes to `bin\larp.exe` of the portable package.

---

## What is in the release

```
bin\larp.exe        patched layer (software ray tracing)
bin\fsr             AMD FidelityFX upscaler + frame generation
bin\D3D12           Agility SDK runtime
bin\shader-replace  stock replacement shaders (disabled by play.cmd)
empty-sr            empty folder used to disable replacements
data\               settings
options.ini         game path, resolution, memory budgets, warm-up mode
play.cmd            launcher with the needed environment
```

Not included: game files, shader/pipeline cache (per GPU), DLSS (RTX only),
saves.

---

## Credits and license

This is a repack of existing open-source work with one small patch:

- [larpcity/larp](https://github.com/larpcity/larp) — the compatibility layer (GPL-3.0-or-later)
- [DelusionalWizard/DelusionFix](https://github.com/DelusionalWizard/DelusionFix) — the fork the package is built on (GPL-3.0-or-later)
- VIctory by Marvisak, CNF, Darner by TrustNo1, XCL by ivall — the foundations the layer credits
- AMD FidelityFX (FSR) — MIT, files as published by AMD

The patched `larp.exe` is distributed under **GPL-3.0-or-later**, together with
`PATCH-soft-rt.txt` (the exact change) and a link to the upstream sources above.
No game code or assets are distributed here.
