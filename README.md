# LARP no-RTX patch — GTA VI on GPUs without hardware ray tracing

DISCORD: https://discord.gg/wTxAbb9x4

A portable **bandaid** build (larp-dilih 1.2.3 lineage) with a small patch that lets the
game start and render a **lit picture instead of a black or white screen** on cards that
have no DXR hardware: GTX 10/16, RX 5000/Vega, many integrated GPUs.

> ## ⚠️ What this build does — and does not do
>
> Earlier releases of this package claimed that it "renders real ray-traced lighting and
> shadows". **That claim is retracted.**
>
> On a card below ray-tracing tier 1.1 the layer **does not build the game's acceleration
> structures at all** — its own log says `the title's build, rehydrate and copy calls make
> no structures`. The game's ray walks therefore run over memory where no BVH is built,
> and every ray misses. The patch only stops the layer from replacing those walks with a
> hardware `RayQuery` (which such cards cannot compile, so the passes used to be dropped
> and the world rendered flat/black).
>
> **What you actually see is the game's ambient lighting and its shadow maps** — not
> traced GI, not traced shadows. That is why shadows look blocky in these builds: they are
> the title's own shadow maps. If you have an RTX card, use a normal larp/bandaid build;
> this package exists for people with no other option.

> **No game files are included.** You must own a copy of the Xbox Series version of the
> game (`game_scarlett_master.exe`).

---

## 1. What is in the package

| Path | What it is |
|---|---|
| `bin\bandaid.exe` | the patched layer (larp-dilih 1.2.3 base, GPL-3.0-or-later) |
| `bin\fsr\` | AMD FidelityFX **FSR 3.1** upscaler + FSR frame generation (MIT, as published by AMD) |
| `bin\D3D12\` | Microsoft D3D12 Agility SDK runtime (D3D12Core.dll, d3d12SDKLayers.dll) |
| `empty-sr\` | empty folder used to disable the stock replacement shaders (they contain `RayQuery` and cannot run without DXR) |
| `data\7952987A\settings.ini` | graphics settings pre-tuned for a 4 GB card (FSR ultra performance, MVFG 2x, low textures/shadows, RT settings off) |
| `play.cmd` | launcher: sets every switch this build needs and starts the game |
| `configure.cmd` | asks for the game folder once and writes `game_dir.txt` |
| `CHANGELOG.md` | short list of changes in this build |
| `PATCH-soft-rt.txt` | the exact patch applied to the layer |
| `LICENSE` | GPL-3.0-or-later |

Not included: game files, the pipeline cache (it is compiled per GPU and driver on your
machine), NVIDIA DLSS / Streamline / DLSS Ray Reconstruction files (RTX only, download
them separately if you want them), DittoSR, saves.

This is a **Windows NVIDIA build**. AMD cards can work through the same layer, but this
package has only been tested on an NVIDIA GTX 1630.

## 2. What changed in this build

The layer is now based on the **bandaid** fork, plus four patches of ours and the
upstream work listed below.

**Our patches**

1. **Software ray walks** (`crates/larp-shader/src/emit/sites.rs`, `plan()`): when
   `LARP_SOFT_RT=1`, the layer no longer substitutes the console's BVH walk with an inline
   host `RayQuery`, so the translated programs are not dropped on a card without DXR and
   the picture is no longer flat.
2. **Streaming-budget loan** (upstream PR larpcity/larp#2203, ported): while the title
   sits in its "streaming around a point" pause, the layer lends it budget above the
   configured pool, so loading screens stop stalling when `--stream-budget` is below the
   title's own. Log lines: `the title's streaming pause is over with the budget at …`.
3. **Packed cache + warm manifest** (`shaders.lpc`, `blobs.lpc`, `blobs.lpc.manifest`):
   ~140 000 small cache files collapse into two append-only files with an index, and a
   manifest lets a warm start skip verifying every entry. Measured on our machine:
   **first start after a rebuild ≈ 4.5 min, warm restart ≈ 50 s** (before: 17–20 min for
   both). Switch: `LARP_PACK_CACHE=0` disables it, `LARP_WARM_MANIFEST=verify` checks it.
4. **Memory-leak fixes**: bounded view table (`LARP_VIEW_LEAKS`, `LARP_OWNERLESS_VIEWS`),
   driver shader-cache trim thread on by default (`LARP_DRIVER_CACHE_TRIM`), a ceiling for
   the kept mip-texture cache (`LARP_KEPT_MIPS_MB`), and release of title-memory mirrors
   only the address table still holds (`LARP_MEMORY_ORPHANS`).

**Inherited from bandaid**

- Translation and recording moved off the frame thread (`LARP_DEFER`, `LARP_REPLAY=lean`,
  `LARP_EXEC_HELP`), batched executes, sorted/clustered copy runs (`LARP_COPY_FAST`),
  in-place copies (`LARP_INPLACE`), lean heap pass (`LARP_HEAP_LOOKS=lean`), thread
  placement from the host topology (`LARP_CORES=smt`, `LARP_QOS=high`, `LARP_NO_BOOST=1`),
  libdeflate/storage changes, libopus audio.
- **F10 in-game settings menu** drawn with Dear ImGui (see section 5), **F9** performance
  panel.
- `LARP_PIPE_PRELOAD`: pipelines first asked for in play are written down and made at the
  next start's menu instead of stuttering in the middle of a drive.

**Fixes we had to add for this GPU class**

- `LARP_MESH_WARM=0` in `play.cmd`: bandaid's mesh-pipeline warm-up deadlocks two
  pipelines on this layer + soft-RT combination (the "Compiling pipelines 90432 / 90434"
  hang). With it off the warm pass completes.
- `LARP_MESH_EDGE_FLAGS=1`: read the corner edge-flag bits, otherwise primitives with the
  flag set are culled (missing geometry, holes in models).
- Auto hardware preset is **off by default** in this build (`LARP_AUTO_PRESET=0`): it
  creates a throwaway D3D12 device at start-up on some systems we do not want to touch.
  It can be turned back on from the F10 menu (row "Automatic preset").

## 3. Requirements

- Windows 10 22H2+ or Windows 11, 64-bit
- Any DirectX 12 GPU — ray-tracing hardware is **not** required
- 16 GB RAM minimum (the game itself wants 20+ GB with the layer; page file ≥ 24 GB is
  strongly recommended, on an SSD if you have one)
- 4 GB VRAM minimum; 6 GB+ is much more comfortable
- A recent NVIDIA driver (tested on 581.94)
- Your own game files (`game_scarlett_master.exe`)

## 4. How to run

1. Extract the archive into its own folder — not `Program Files`, not inside the game
   folder.
2. Run **`configure.cmd`** once and paste the path to the folder that contains
   `game_scarlett_master.exe` (it is written to `game_dir.txt`; you can also edit that
   file by hand).
3. Run **`play.cmd`**.

### The first start is slow — and it is not your disk

The layer compiles every pipeline the game asks for **once per GPU and driver**. That is
CPU work (the driver's compiler), so an NVMe does not make it faster. Expect tens of
minutes on a weak CPU for the first start after installing or after changing graphics
settings; warm starts reuse the cache (on our machine: ~50 s).

Rules that save a lot of time:

- do not clear the cache folder unless a build explicitly asks for it;
- do not change graphics settings or the `.exe` between runs — each change recompiles
  part of the cache;
- put the cache on an SSD if you have one: `set LARP_CACHE_DIR=D:\larp-cache` in
  `play.cmd`;
- add the cache folder and the game folder to Windows Defender exclusions (real-time
  scanning of 100k+ cache files costs minutes).

The layer's cache lives in `%LOCALAPPDATA%\larp\cache` by default; this package points it
to the same place unless you set `LARP_CACHE_DIR`.

## 5. The F10 menu

Press **F10** in game. It is drawn by the layer (Dear ImGui) and works with keyboard,
mouse or a gamepad. The menu is in **English or Russian**; the language follows Windows by
default and can be switched in the menu.

Tabs (left/right arrows, <kbd>Q</kbd>/<kbd>E</kbd>, or the mouse): **Режим/Mode**,
**Picture**, **Shadows**, **Ray Tracing**, **Lighting**, **Textures**, **Texture distance**,
**Details**, **Water**, **Other**.

The **Mode** page (the first one) is specific to this build:

| Row | What it does |
|---|---|
| **Renderer** | read-only: `Software RT (GTX mode)` when the card has no DXR tier 1.1, `Hardware RT` on an RTX card |
| **Automatic preset** | `off` / `auto` / `low` / `medium` / `high` / `ultra`. Auto detects the GPU, its VRAM, whether it has hardware RT, system RAM and CPU cores, and picks a preset; a weak part always caps it downwards. It is **off in this package**, turn it on if you want the defaults chosen for you |
| **Reset to auto preset** | applies the preset chosen for the detected hardware |
| **Force software ray tracing (GTX mode)** | forces the software walks even on an RTX card (applies to shaders translated from now on — best after a restart) |
| **Low VRAM (4 GB cards)** | the low-VRAM behaviour: streamed textures one level down |
| **Stream budget (MB)** | the title's streamed-texture pool, i.e. `--stream-budget`; takes effect at the next start. Too low → the loading screen stalls: 2400 is a good value for 4 GB / 16 GB |
| **Card budget (MB)** | the video-memory budget the layer plans against, i.e. `--card-budget`. 2600–3000 for a 4 GB card |
| **Shadow softness** | same option as on the Shadows page |
| **Menu language** | Auto / English / Русский (or `LARP_MENU_LANG=ru`) |

Other pages hold the upscaler (FSR), upscaler mode (quality … ultra performance),
sharpening, frame generation and generator, texture quality, LOD scales, shadow/lighting/
reflection/water quality, and the RT-quality fields. Values marked `NEXT START` only apply
after a restart; the rest apply immediately.

**F9** (and the F10 "Hide" hint) shows the performance panel: fps (the green number in
brackets is the frame-generated rate), 1 %/0.1 % lows, GPU/CPU time, RAM, VRAM and the
memory breakdown by pool.

Controls in game: <kbd>F10</kbd> settings, <kbd>F9</kbd> panel, <kbd>Tab</kbd> weapon wheel,
<kbd>Enter</kbd> = A, <kbd>R</kbd>/<kbd>Backspace</kbd> = B, <kbd>Q</kbd> = RB, <kbd>F</kbd> = Y,
<kbd>Esc</kbd> = menu.

## 6. Settings for a 4 GB card

`play.cmd` sets the important numbers; `data\7952987A\settings.ini` holds the graphics
settings. The package ships:

```ini
upscaler = fsr
upscaler_mode = ultra performance   ; internal render ~426x240 at 1280x720 output
upscaler_sharpening = 0.8
frame_generation = 2x
frame_generator = mvfg              ; does not need tensor cores
reflex = on
taa = 0
motion_blur = off
texture_quality = low
texture_streaming_quality = low
texture_detail = 1 level down
lod_scale = 0.35
tex_lod_scale_global = 0.35
grass_lod = 0.15
shadow_soft_shadows = low
directional_shadow_quality = low
local_shadow_quality = low
reflection_quality = low
water_quality = low
particle_quality = low
volumetrics_quality = low
tessellation = low
bvh_quality = low
rt_directional_shadows = off      ; nothing to trace on a non-DXR card
rt_local_shadows = off
```

`play.cmd` passes `--card-budget 2600 --stream-budget 1800` and sets:

```
LARP_CACHE_DIR       cache location (move it to an SSD)
LARP_SOFT_RT=1       the patch
LARP_SHADER_REPLACE  points at empty-sr
LARP_MESH_EDGE_FLAGS=1
LARP_MESH_WARM=0     avoids the pipeline-warm deadlock
LARP_LOW_VRAM=1
LARP_KEPT_MIPS_MB=128
LARP_AUTO_PRESET=0
LARP_FSR_PATH        bin\fsr
```

On 16 GB of RAM keep the page file at 24 GB or more. If the game exits with a memory
error, that is the reason.

## 7. Measured performance (GTX 1630 4 GB, 16 GB RAM)

| Scene | Result |
|---|---|
| Prison cell / corridor (4–5k draws) | **6 fps native, 12 fps displayed** with MVFG 2x, frame time ≈ 166 ms |
| Lighter rooms | 8–10 fps native |
| Without the patch | starts, flat black/white picture, 3–5 fps |
| Warm start (cached) | ≈ 50 s |
| First start after a rebuild | ≈ 4.5 min |

The GPU sits at 100 %: this is a GPU-bound build, and the ray walks are the reason. A
faster CPU will not help much; a card with hardware RT would.

## 8. Troubleshooting

| Symptom | Fix |
|---|---|
| Stuck at `Compiling pipelines N / N+2` | set `LARP_MESH_WARM=0` (it is already in `play.cmd`) |
| Endless loading screen | raise `--stream-budget` (2400 on this machine); check `game_dir.txt` |
| Flat black or white world | `LARP_SOFT_RT=1` missing, or `LARP_SHADER_REPLACE` pointing at `bin\shader-replace` instead of `empty-sr` |
| Very low fps / VRAM pinned | lower `--stream-budget`/`--card-budget`, `texture_quality`, LOD scales |
| Old picture after updating | delete the cache folder so translations are rebuilt |
| No sound | set a real playback device as default, 16-bit 48 kHz |
| Game waits at the account screen | press **Enter** (that is the A button in the default bindings) |

## 9. Credits and licence

A repack of existing open-source work:

- [dsvk/bandaid](https://github.com/dsvk/bandaid) and its upstream —
  the layer this package is built on, GPL-3.0-or-later;
- [larpcity/larp](https://github.com/larpcity/larp) — the layer, GPL-3.0-or-later, and
  PR #2203 (stream-budget loan) that is ported here;
- larp-dilih 1.2.3 and the people it credits — first-person view, ultrawide/HDR, DLSS RR,
  MVFG and Skodar frame generation, view-table fixes;
- VIctory by Marvisak, CNF, Darner by TrustNo1, XCL by ivall;
- AMD FidelityFX (FSR) — MIT;
- Dear ImGui, libopus, libdeflate, Inter — their respective licences.

The patched `bin\bandaid.exe` is distributed under **GPL-3.0-or-later** together with
`PATCH-soft-rt.txt` and the upstream links above. No game code or assets are distributed
here.
