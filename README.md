# LARP-no-rtx | SUPPORTED!!!

# Right now, the most stable version is 1.3.5 for GTX 16xx-series graphics cards. If your card doesn't support mesh shaders, it’s better to wait; I’m currently short on both time and money, so I’m focusing on fully squashing all bugs for the GTX 16xx versions first—I’ll get to the rest of you guys later.

# Official statement. The AURA launcher stole all my work before I had even published my code for GTX graphics cards. I am very unhappy that they are using my old fork and passing it off as their own new development. Consequently, I am filing a complaint against them and returning to work on a new build, aimed at ensuring more stable and optimized performance for GTA 6.

# please, support me https://www.donationalerts.com/r/gleb4456

**Two downloads, one project.** Pick the build for your card — the layer, the launcher and the
settings are the same.

| Your card | Download | Archive SHA-256 |
|---|---|---|
| **RTX 20/30/40, RX 6000+** (hardware mesh shaders), and anything that already worked | **LARP-no-rtx v1.3.6 (hotfix 2) — stable build** | `9BD9EF06FD8E8A5EC398F537D2C136584A1B56B079E81694D8F294486917990F` |
| **GTX 10xx (Pascal), RX 5000 (RDNA 1)**, or anyone who wants to try mesh emulation on any card | **LARP-no-rtx v1.3.7 — mesh test build** | `595CE4B2CACA72D9CD52CF9D349DB99321FDEE1FE11AF9394E28A6427A863FA4` |

Both are a compatibility layer: it translates the Xbox Series build's system and graphics calls
to Windows, so the game runs on a PC from the files you own. No game files are included.
GPL-3.0-or-later, built on larp / VIctory, with performance and picture fixes from several
community forks.

- The **stable build** is the safe choice on a card with hardware mesh shaders. Executable
  `FA57E0CC…`, launcher `165777A8…`.
- The **mesh test build** contains everything the stable one has **plus the mesh-shader
  emulation**, so it also runs fine on an RTX card (the emulation stays off there).
  Executable `D66612A5…`, launcher `165777A8…`. This is a test build: the emulation is proven by
  the package's WARP self-test and by earlier MESH TEST runs, but not on every system.

**First start after updating re-translates the shader cache once** (the translator changed since
the previous release). Let the counter at the top of the window finish; later starts are warm.

---

## What is in both builds

### The card's VRAM is helped by the PC's RAM
- The title's **memory copies live in system memory** on cards under 6 GB
  (`LARP_SHARED_COPIES = auto|1|0`): on a 4 GB card that frees about **635 MB** of the card's own
  memory, which the streamed textures then use — fewer refusals, fewer white/low-detail walls.
  `=0` restores the old placement for an A/B.
- The dynamic eviction engine (D3D12 `Evict`/`MakeResident`, residency priorities, prefetch,
  tiled-resource texture paging) is designed and its decision logic ships with counters in the
  `mem_stat` line; the engine itself is the next step.
- Auto budgets by VRAM: 4 GB → 2600/1800, 6 GB → 3200/2400, 8 GB → 4500/3000, 12 GB+ → 6500/4000
  (card / stream); every number is overridable in the launcher.

### Picture and performance
- **Shadow masks and tiled shadows** are built by the translator itself (fewer blocky 8x8
  squares and fewer bleached highlights); soft shadows default to medium.
- **Variable rate shading** (`LARP_VRS = auto|off|1x1|1x2|2x1|2x2`): auto follows the card's
  queried tier on any vendor; UI, characters, vehicles, the final composite, shadows and unknown
  programs always stay at full rate. **Off by default in both builds**; `auto` gives the fps win
  once you like the picture.
- **16-bit shader math** uses the short exact form by default; `LARP_FAST_MATH=1` is optional.
  **Sampler and mip-bias fixes** keep textures sharp under upscaling.
- **Frame generation** up to 4x where offered; on a card under 6 GB the launcher writes **2x**
  (3x/4x overflow the card and ghost cutscenes), and `frame_generation = off` gives the lowest
  input latency.
- Shipping profile: 1280x720, FSR performance, TAA on, texture detail "1 level down", soft
  shadows medium — every value is a launcher row or a `settings.ini` key.
- 30/40/50/60 fps cap, `-skipToIIS` intro skip, `LARP_PRELOAD_THREADS` for the pre-compilation.

### Controls
- **R in a vehicle pushes the right stick right** — a plain held direction, the way D pushes the
  left stick — and it **adds to the mouse look instead of being overwritten by it**. That is the
  car-theft lock and other mini-games that read an axis rather than a button. On foot R is the
  reload. `stick_left` can be bound for the other direction.
- **Backspace closes the phone** (a 100 ms D-pad Up tap — the title's own toggle; a tap with the
  phone closed opens it). The cancel key (B) is unchanged.
- The launcher's **Keys** page edits `controls.ini` (54 actions, Primary/Alternate, capture,
  reset, one backup); the on-screen key prompts are drawn from the same table.

### Launcher
- **Presets**: Performance / Balanced / Quality — one click sets a coherent set of rows and game
  settings.
- **Rows**: Variable rate shading, Copies in RAM, Spill cold VRAM to RAM (experimental), Skip
  distant shadow meshes (mesh build), mesh one-prep-a-run (mesh build, experimental), NVIDIA
  shader heap (one administrator prompt, `nv-profile --mb` 1024/2048), and **HLX FSR 4**: detects
  the upscaler in `bin\fsr` and runs `install-helixsr.cmd`, which downloads the official HelixSR
  release and verifies its SHA-256 (**no HelixSR files are bundled**), or switches back to AMD
  FSR 3.1.
- GPU mode Auto/Native/Emulated, auto budgets by VRAM, preflight on an incomplete package, clear
  exit-code explanations, `launcher.log`, resizable window, 12 languages. The in-game **F10 menu
  is off** by default: every option is in the launcher.

### Compatibility
- **NVIDIA shader heap**: the launcher checks the driver profile and offers the one-prompt fix;
  without it some cards end with `0x887A0005` (device removed).
- Device-removed fixes (staged descriptors, budget-check CAS, empty-cache recovery), the folder
  picker fix, and a **5 s save window** (`LARP_SUSPEND_DEADLINE_MS`) so a save is not lost
  mid-write when the window is closed.

---

## What the mesh test build adds

- **Mesh-shader emulation in the normal package**, turned on automatically only on a card
  without hardware mesh shaders (GTX 10xx, RX 5000): the console's `DispatchMesh` (direct and
  indirect) is translated to a compute pass plus a generated unpack vertex program; culled
  primitives get a NaN position; group grids are clamped and the ring bounds in-flight draws.
- `LARP_MESH_EMULATION=1` forces the emulation (an oracle on an RTX card), `=0` refuses mesh draws
  exactly as before. On an emulating card the log says `mesh shaders supported=false
  emulation=true` and counts the work in `mesh_emu/frame`.
- Far shadow cascades are skipped by default under emulation (`LARP_SKIP_SHADOW_MESH=far`, `0`
  returns them at an fps cost).
- Experimental: if you get a driver hang or a TDR, run with `LARP_MESH_EMULATION=0` and send the
  logs.

---

## Requirements

- Windows 10 or 11, 64-bit.
- A DirectX 12 card: NVIDIA GeForce GTX 10xx / 16xx / RTX, AMD Radeon RX 5000 or newer.
  RX 400/500 (Polaris) is not supported at all (no enhanced barriers).
- 4 GB of VRAM minimum — the layer is tuned for it; 6–8 GB comfortable.
- 8 GB of RAM minimum, 16 GB recommended; an 8–16 GB page file; a few GB of free disk for the
  shader cache (`%LOCALAPPDATA%\larp\cache`).
- Your own copy of the game (Xbox Series build 1.0.2.1).

## Install (either build)

1. Extract the **whole** archive — do not copy only `bandaid.exe`: `bin\D3D12\D3D12Core.dll`
   must stay beside it.
2. Run `LARP-no-rtx-launcher.exe`, let it find the game folder (or use the "…" button / paste the
   path), press **PLAY**.
3. Let the first-run shader translation finish; later starts are warm.
4. Optional: `install-helixsr.cmd` installs HLX FSR 4 / DLSS networks as the FSR path (the
   official HelixSR release is downloaded and SHA-verified at that moment); `remove` returns
   AMD FSR 3.1.

`configure.cmd` and `play.cmd` remain for the classic-script workflow.

## Known issues in both builds

- **The 4K UI plane adds an extra scaling step** (1280x720 picture → 4K interface plane →
  window): some scenes look softer than the upscaler alone. The upscaler itself works (log:
  `runs="HLX FSR 4 (4.1.2)"`, `848x480 -> 1280x720` on a 4 GB card). The present-path fix is the
  next build.
- **No hardware ray tracing on cards without RT cores** (GTX 16xx): the console's rays run as
  software traversal inside the translated shaders — close to the console, not identical, and it
  costs GPU time.
- **Blocky 16x16 tiles on lit walls/people** are a known larp-family bug; soft shadows at `low`
  hide them (both packages default to medium).
- **Antivirus false positives**: some ML/heuristic scanners flag the unsigned `bin\bandaid.exe`
  (a new program that starts another program). Add an exclusion or send it to Microsoft as a
  false positive; build from source if you prefer.
- Frame generation 3x/4x is an RTX 40-class feature; other cards get 2x.
- The 10 machine-translated launcher languages need native review.

## Quick troubleshooting

- `0x887A0005` (device removed): launcher → GPU → **NVIDIA shader heap → Fix it** (one UAC
  prompt), update the driver (do not use developer driver 635.05), turn off overlays, then lower
  the budgets. See `FIX-0x887A0005.txt`.
- `0x80000003` at `+0x2279daa`: the game's streamed-memory assert — lower `stream_budget` by
  200–400 MB and restart.
- Textures load poorly: check `data\play.log` for `streamed loads were refused`; raise
  `stream_budget` slightly; let the first-run compilation finish.
- Mesh test build: `LARP_MESH_EMULATION=0` reverts to the old refusal; the log names what the
  emulation did.
- Logs: `data\play.log`, `data\7952987A\crashes.log`, `launcher.log` (package root).

## Credits and licence

GPL-3.0-or-later. Built on **larp / VIctory** (CNF, Marvisak, the larp community), with fixes and
ideas from **GimzzyLarp**, **Yotikz**, **Nerr**, **LarpCity-AMD** (RDNA 1 mesh-as-compute and
barycentrics), **Atlas/Loom**, larp-dilih, VODKA, and **HelixSR** for the optional upscaler. No
game files are included or distributed; all trademarks belong to their owners.
