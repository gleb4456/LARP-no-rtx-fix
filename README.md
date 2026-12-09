# LARP no-RTX patch v1.3 — GTA VI on GPUs without hardware ray tracing

**Release v1.3 — 09.12.2026.** A portable **bandaid** build (larp-dilih 1.2.3 lineage, with
cherry-picks from larpcity/larp v1.3.0) and a small patch that lets the game start and render
a **lit picture instead of a black or white screen** on cards that have no DXR hardware:
GTX 10/16, RX 5000/Vega, many integrated GPUs.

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
| `bin\` | the patched layer (`bandaid.exe`, bandaid, GPL-3.0-or-later; this release is built from the v1.3 tree) |
| `bin\D3D12\` | Microsoft D3D12 Agility SDK runtime (D3D12Core.dll, d3d12SDKLayers.dll) |
| `bin\fsr\` | AMD FidelityFX **FSR 3.1** upscaler + FSR frame generation (MIT, as published by AMD) |
| `controls.ini` | keyboard/mouse bindings: the full default GTA V-style layout, documented; the rebind template (section 5) |
| `data\7952987A\settings.ini` | graphics settings pre-tuned for a 4 GB card (FSR ultra performance, MVFG 2x, low textures/shadows, ray-traced shadows at the title's own) |
| `empty-sr\` | empty folder used to disable the stock replacement shaders (they contain `RayQuery` and cannot run without DXR) |
| `play.cmd` | launcher: sets every switch this build needs and starts the game |
| `bin\play-log.ps1` | the launcher's log wrapper: `play.cmd` starts the game through it, and it copies the whole console output to `data\play.log` at every start |
| `configure.cmd` | asks for the game folder once and writes `game_dir.txt` |
| `README.md` | this description (English) |
| `README-RU.txt` | the same description in Russian |
| `CHANGELOG.md` | short list of changes in this build |
| `PATCH-soft-rt.txt` | the exact patch applied to the layer |
| `LICENSE` | GPL-3.0-or-later |

Not included: game files, the pipeline cache (it is compiled per GPU and driver on your
machine), NVIDIA DLSS / Streamline / DLSS Ray Reconstruction files (RTX only, download
them separately if you want them), DittoSR, saves.

This is a **Windows NVIDIA build**. AMD cards can work through the same layer, but this
package has only been tested on an NVIDIA GTX 1630.

## 2. What changed in v1.3

**New in this update (v1.3.1, 09.12.2026):** two switches for crashes and stalls
(`LARP_STACKS_AT_KILL`, `LARP_TITLE_WATCHDOG`), a gray-shadow lift for dark interiors
(`LARP_SHADOW_LIFT`), a VRAM pressure ladder that now acts on red plus a small-card budget
cap, the F10 **Memory** page, and three fixes ported from larpcity/larp v1.3.1-rc.2
(alias-pool residency priority, `LARP_RESIDENCY_ALIAS_POOL`; a one-time low-stream-budget
WARN; DLSS frame generation given up when NGX refuses it) — details in sections 6, 7, 9 and
10 and in the v1.3.1 entry of `CHANGELOG.md`.

This release is still the bandaid layer with our soft-RT patch. The new work is a warm
start that survives your settings, a selective pipeline warm-up, a priority pipeline
scheduler (off by default), a bounded warm-up hold, keyboard and mouse controls, and
fixes ported from upstream larpcity/larp v1.3.0. This build also adds the NVIDIA shader
heap fix for the device-removed crash, crash breadcrumbs and a kept log (points 9–11
below).

### New in v1.3

1. **Warm start no longer throws its manifest away for runtime settings.** The manifest's
   identity now hashes only the inputs a translated blob actually follows from (the
   executable, the translator's settings, the replacement shaders, the static-sampler
   places, the D3D12 runtime in use, and the environment variables a translation reads).
   Changing the **stream/card budget, the output resolution, thread placement or any other
   runtime knob does not rebuild it any more**. The manifest is written as soon as the warm
   batch is drained, so a crash later in play still leaves a usable file for the next
   start. If a file is refused, the log's WARN names the **part that changed** and the
   **environment values that changed / are new / are gone**
   (`changed=… env_values_changed=… env_values_new=… env_values_gone=…`).
2. **Selective warm-up — `LARP_WARM_SELECTIVE`.** At a warm start with a preload list the
   warm-up now prepares only the pipelines that draws and dispatches asked for in earlier
   play, every compute pipeline, and what the title asks for at its menu. The rest of the
   title's pipeline list is left to its first draw. The log lines are
   `pipelines: … prepared=… deferred=…` and, at the end, `deferred=N asked=M`. It is on by
   default at a warm start that has keys from play; `LARP_WARM_SELECTIVE=0` turns it off
   and `=1` forces it on. The point: the title's world pipeline batch is no longer made
   while the menu holds.
3. **Background pipeline creation — `LARP_PIPE_SCHED` (off by default).** The pipeline
   makers get priority classes instead of one FIFO queue: a draw's immediate need first,
   then the pipelines a draw or dispatch first asked for in an earlier run (the same draw
   history the selective warm-up uses), then the idle-only ones. With
   `LARP_PIPE_SCHED=lazy` (or `=1`, `on`, `true`, `yes`) the warm-up hands its listed
   pipelines to that queue and **does not hold the title at its menu** for the full set:
   the first interactive frame comes in seconds while the makers work in the background.
   `=order` (or `hold`) keeps the menu hold and only orders the queue; unset or `=0` is the
   one FIFO queue and the hold, exactly as before. The switch is off by default and its
   priority path is not yet proven in play; when it is on, the log's `pipelines:` lines say
   what the makers created and where the queue stands. An optional ordering for it,
   `LARP_PIPE_WAIT_ORDER=1` (reader only, both builds, off by default), puts the pipelines
   with the worst waits measured in earlier runs in a measured-wait rank band ahead of the
   draw-history band (the queue then has two bands); it changes only the order the prepared
   pipelines are made in, never which ones the warm-up selects, holds or bounds, and it
   needs a waits history from runs with `LARP_PIPE_WAIT_STATS` (section 9). It is not yet
   proven in play either.
4. **Bounded warm-up hold — `LARP_WARM_HOLD_TIMEOUT` / `LARP_WARM_STALL_TIMEOUT`.** A
   pipeline that cannot be made used to keep the title at "Compiling pipelines
   90432/90434" for as long as the process lived. Now the menu hold is bounded: the whole
   hold lets the title go after **120 s** on a warm start and after **900 s** on a first
   start after an update, when there is no warm manifest and every pipeline has to be made
   (`LARP_WARM_HOLD_TIMEOUT`, seconds; `0` = no deadline), and a pipeline making for longer
   than **60 s** is released from the hold and from the wait (`LARP_WARM_STALL_TIMEOUT`,
   seconds; `0` = none). The title gets its input, the progress bar is dismissed and the
   makers go on behind the frames; both can be set in `play.cmd` like the other switches if
   you need other values. **A long first start after an update is expected and is held on
   purpose: the title is held at the loading bar while the pipelines are made, and later,
   warm starts are short.** (The same mechanism also stops queueing when the card or
   Windows commit runs low — `LARP_WARM_VRAM_FLOOR`, `LARP_WARM_COMMIT_FLOOR`.)
5. **Keyboard and mouse, in the style of a modern open-world game** — see section 5 for the
   full table. GTA V's PC layout mapped onto the game's pad buttons: WASD, 1:1 mouse look
   with per-axis sensitivity and invert, LMB/RMB, R, Space, Shift, Ctrl, Tab weapon wheel,
   keyboard menus, map and phone, and full vehicle controls. **On-screen prompts show the
   key you press instead of the Xbox glyph** (`LARP_PROMPTS=auto`, the default with
   keyboard/mouse). The package ships `controls.ini`, the documented default layout and
   the template for rebinding.
6. **Ported from larpcity/larp v1.3.0** (each one line):
   - **descriptor-table crash fix**: a descriptor table built from the previous list could
     panic with `index out of bounds` after long play when that list was short of records;
     it is now built whole, with a warning said once (#3844);
   - **4-billion vertex range**: a draw whose vertex range passes 4 billion can no longer
     wrap the bounds check and hand the GPU a tiny vertex span (#3546);
   - **tiled shadows**: ten tiled-shadow programs (`CS_ShadowRenderTiledMisc*`,
     `CS_ShadowRenderTiledCascadesAlpha*`) now run as lane pairs on 32-lane NVIDIA waves,
     which removes the 16×16-pixel stair steps where see-through casters' tiles meet
     (#2586);
   - **screen-space reflections**: a reciprocal that feeds a rounding is now correctly
     rounded, so the reflection ray bins stop slipping by one ULP and SSR no longer
     resolves in 4×4 squares (#3251);
   - **faster archive reads**: on a drive that does not pay for seeks (an SSD) archives are
     read through several handles side by side instead of one synchronous read at a time
     (#3951);
   - **less CPU in the submit path**: the descriptor stage's cleanup is swept a quarter of
     its pages at a time and its retired entries are batched instead of one by one (#3986);
   - **opt-in NVIDIA float forms — `LARP_HOST_FLOAT=1`** (or a bitmask `1..7`: native
     FMax/FMin, legacy_mul, med3 clamp). Off by default; it changes what is translated and
     the shader cache is keyed by the mode. On some systems it can cost frame rate — if
     v1.3 is slower for you, try without it first (#484, #3059, #3354).
7. **Diagnostics** (see section 9): GPU timers by work category, VRAM counters that separate
   system use from the layer's own accounting, a VRAM pressure classifier that now acts while
   red (v1.3.1: its ladder runs, section 9), a mirror/double-residency check for title memory
   held twice on the card, the `LARP_HAZARDS=1` stale-read/window census with the owner, owner
   epoch, fence state and call site of every hit, and (diagnostics build only) the
   `LARP_PIPE_WAIT_STATS=1` per-pipeline wait and hitch/burst census.
8. **Optional offline precompile.** `bin\bandaid.exe precompile` replays the pipelines an
   earlier run recorded and makes their cached blobs without opening the title;
   `--used-only` limits it to the pipelines used in play before (and every compute
   pipeline), and `--if-needed` leaves out the entries the warm manifest already has on
   disk. It writes to the same cache `play.cmd` uses, and the game still compiles anything
   that was not recorded. The command sets the launcher's translation switches itself
   (`LARP_SOFT_RT=1`, `LARP_MESH_EDGE_FLAGS=1`, and the packaged `empty-sr`) and prints
   what it used, so the blobs it makes are the ones the launcher's next start reads; it
   warns when the replacements folder is missing. This is optional tooling, not a required
   step. **Honest note:** the offline command is driver-bound — it runs the recorded
   pipelines through the driver's compiler again without the title, so on a slow GPU plan
   for **minutes even with a warm cache, not seconds**; the v1.3 warm-start gain is the
   in-game selective warm-up, not this command.
9. **NVIDIA's shader heap — the device-removed fix (`nv-profile`).** NVIDIA's driver keeps
   the compiled code of the pipelines a run has used and kept in a heap of **512 MiB** by
   default; this layer creates a whole console title's pipeline set (some 80 000 to 90 000
   pipelines), the heap fills up, the card is lost (`0x887A0005`, `device removed`) and the
   process exits with `-2005270523` after a couple of minutes of play. In this build
   `bin\bandaid.exe nv-profile` raises that heap through the driver's own profile — setting
   `0x001ABC0F` (the size in **bytes**, 64 KiB aligned), profile `"Larp (shader heap)"`,
   named for `bandaid.exe`, the executable that creates the D3D12 device:
   - `bin\bandaid.exe nv-profile` — set it to **2048 MiB** (the command's default);
   - `bin\bandaid.exe nv-profile --mb 1024` or `--mb 3072` — another size (the command
     accepts only these three; **3072 is experimental**: the largest offered, try 1024 or
     2048 first);
   - `bin\bandaid.exe nv-profile show` — report the profile and what the driver has for
     this program, change nothing; **no administrator right needed**;
   - `bin\bandaid.exe nv-profile --remove` — delete the `"Larp (shader heap)"` profile
     this command made and leave the driver's own settings; a profile someone else made
     under another name is untouched.

   Writing the driver's settings database needs **Administrator once**: run it from an
   administrator prompt (NvAPI refuses the save with `-137`, invalid user privilege, and
   the command says so). The driver reads a program's profile when the program starts, so
   a raised heap applies from the **next start**; after the save the command asks the
   driver again and prints the value, its bytes and its `settingLocation`. It is a
   **driver-profile setting, not VRAM reservation** — it changes where the driver keeps
   the compiled shader code, not the card's memory budget. At start-up the layer checks
   the heap (read-only, no admin right) and names the effective value in the log on every
   start (`nvidia shader heap: effective …`); when it is still below 1024 MiB and the
   process is not elevated, the same line names the exact command with this program's full
   path. Started **as Administrator**, the game writes the profile itself: **1024 MiB** by
   default, or **2048 MiB** with `LARP_SHADER_HEAP_MB=2048` (the second step of the test
   order; any other value warns and 1024 is written); 3072 is only set by the command.
   `LARP_SHADER_HEAP_STATS=1` (off by default, section 9) makes the layer count the used
   pipelines' shader-code bytes as a proxy for the heap.
10. **Crash breadcrumbs — `LARP_BREADCRUMBS` (on by default).** When the host device is
    removed, the run's `device removal:` report now carries a `breadcrumbs:` block: the
    last host command lists sent to the card (graphics, compute and copy queues, oldest
    first, with draws, dispatches and the render/depth target), the pipelines each list
    bound (FNV-1a hashes with the pipeline identity text), and the settings a removal is
    read against — the shader loop limit, software ray tracing, frame generation, the
    console and the output resolution. Recording is always on and costs next to nothing;
    the dump only fires when the process is already ending, which is why it is on by
    default. It is for bug reports only; `LARP_BREADCRUMBS=0` (or `off`, `false`, `no`)
    disables the dump.
11. **The run's log is kept — `data\play.log`.** `play.cmd` now starts the game through
    `bin\play-log.ps1`, which copies the full console output to `data\play.log` at every
    start (the file is written anew each run) while still showing it in the window. The
    crash log `data\7952987A\crashes.log` and the stall log `data\stalls.log` are as
    before (section 10).
12. **Mouse turn cap — `TurnCap` / `LARP_TURN_CAP` (on by default at 6° a frame).** The 1:1
    look now caps how far the mouse may turn the camera in one frame: 6 degrees by default,
    `turn_cap` in `controls.ini` (or `LARP_TURN_CAP`) sets another value and wins over the
    environment, `0` turns the cap off. The point: a fast flick at a low frame rate, or with
    frame generation, no longer overshoots the camera — the rest of the flick is dropped. The
    cap is on the 1:1 look only (the stick fallback is not capped); the start log says it
    (`mouse: the camera turns at most that far a frame from the mouse, the rest of a flick
    dropped (TurnCap; 0 none)`, with `degrees_a_frame=…`).
13. **Tiled shadows can no longer hang the card.** The tiled shadow programs' stripped forms
    now keep the **whole** stall guard by default: LarpCity found that leaving out its
    cautious half (the larp-dilih 1.2.2 form, PR #432) could hang the card, so the nine tiled
    shadow programs whose stripped forms may drop it keep the whole guard, as every other
    stripped program does. `LARP_TILED_SHADOWS_OPEN=1` (or `on`, `true`, `yes`) leaves it out
    again for an A/B only; each of those programs' translation is keyed on the form it took
    (and the warm manifest hashes the switch), so flipping it translates those programs again
    and no other.

### From v1.2, still in this build

- **Packed cache + warm manifest** (`shaders.lpc`, `blobs.lpc`, `blobs.lpc.manifest`):
  ~140 000 small cache files collapse into two append-only files with an index, and the
  manifest lets a warm start skip verifying every entry.
- **Memory-leak fixes**: bounded view table (`LARP_VIEW_LEAKS`, `LARP_OWNERLESS_VIEWS`),
  driver shader-cache trim thread on by default (`LARP_DRIVER_CACHE_TRIM`), a ceiling for
  the kept mip-texture cache (`LARP_KEPT_MIPS_MB`), and release of title-memory mirrors
  only the address table still holds (`LARP_MEMORY_ORPHANS`).
- **Streaming-budget loan** (larpcity/larp#2203): while the title sits in its "streaming
  around a point" pause, the layer lends it budget above the configured pool, so loading
  screens stop stalling when `--stream-budget` is below the title's own. Log line:
  `the title's streaming pause is over with the budget at …`.
- **Software ray walks** (`LARP_SOFT_RT=1`, the patch in `PATCH-soft-rt.txt`).
- **F10 settings menu** in English/Russian with the Mode page (and, new in v1.3.1, the Memory
  page), and the **F9** performance panel (section 6).
- Inherited from bandaid: translation and recording off the frame thread (`LARP_DEFER`,
  `LARP_REPLAY=lean`, `LARP_EXEC_HELP`), batched executes, sorted/clustered copy runs
  (`LARP_COPY_FAST`), in-place copies (`LARP_INPLACE`), lean heap pass (`LARP_HEAP_LOOKS=lean`),
  thread placement from the host topology (`LARP_CORES=smt`, `LARP_QOS=high`,
  `LARP_NO_BOOST=1`), `LARP_PIPE_PRELOAD` (pipelines first asked for in play are made at the
  next start's menu), libdeflate, libopus.
- Bundled FSR 3.1 loader + frame generation and the D3D12 Agility runtime.

### Fixes we had to add for this GPU class

- `LARP_MESH_WARM=0` in `play.cmd`: bandaid's mesh-pipeline warm-up deadlocks two
  pipelines on this layer + soft-RT combination (the "Compiling pipelines 90432 / 90434"
  hang). With it off the warm pass completes.
- `LARP_MESH_EDGE_FLAGS=1`: read the corner edge-flag bits, otherwise primitives with the
  flag set are culled (missing geometry, holes in models).
- Auto hardware preset is **off by default** in this build (`LARP_AUTO_PRESET=0`): it
  creates a throwaway D3D12 device at start-up on some systems we do not want to touch.
  It can be turned back on from the F10 menu (row "Automatic preset").

### Updating from v1.2

- Extract the v1.3 folder, then copy `game_dir.txt` (and `controls.ini`, if you made one)
  from the v1.2 folder. The cache lives outside the package
  (`%LOCALAPPDATA%\larp\cache`), so the new folder finds it automatically.
- **The first start after updating builds translations again**: this release changes the
  shader translator, so the cached translations are made again once — expect the long first
  start. Keep the cache folder — nothing needs deleting, and later starts are warm again.
- After that, changing budgets, resolution or other runtime switches no longer forces a
  rebuild (point 1 above). If a warm start passes nothing over anyway, the log's
  `pipeline warm manifest:` WARN says what it did not like.
- Optional: after updating you can run `bin\bandaid.exe precompile` to prebuild the recorded
  pipelines without opening the game (point 8 in section 2).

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

Every run keeps its full log in `data\play.log`: `play.cmd` starts the game through
`bin\play-log.ps1`, which copies the console output there at every start (the file is written
anew each run and the text still shows in the window). The crash log is
`data\7952987A\crashes.log` and the stall log `data\stalls.log` in the package folder
(section 10). The cache is `%LOCALAPPDATA%\larp\cache` unless you set `LARP_CACHE_DIR`.

### The first start is slow — and it is not your disk

The layer compiles every pipeline the game asks for **once per GPU and driver**. That is
CPU work (the driver's compiler), so an NVMe does not make it faster. Expect tens of
minutes on a weak CPU for the first start after installing or after updating to this
release; warm starts reuse the cache (on our machine, v1.2 measured ≈ 50 s — see
section 8). The title is held at its loading bar while this happens — that is the warm-up
hold of section 2, point 4 (900 s on a first start like this), not a freeze, and it is on
purpose; the progress line at the top of the picture counts the pipelines as they are made.

Rules that save a lot of time:

- do not clear the cache folder unless a build explicitly asks for it;
- put the cache on an SSD if you have one: `set "LARP_CACHE_DIR=D:\larp-cache"` in
  `play.cmd`;
- add the cache folder and the game folder to Windows Defender exclusions (real-time
  scanning of 100k+ cache files costs minutes);
- don't replace the `.exe`, the D3D12 runtime or a driver between runs unless you need to —
  each change recompiles part of the cache. Budget and resolution changes are the
  exception in v1.3: the warm manifest stays valid for them now.

## 5. Controls (keyboard and mouse)

Keyboard and mouse are **on by default** (`play.cmd` sets `LARP_CONTROLS=mnk`). The layout
is GTA V's PC default, played on this game's pad buttons: every pad control is reachable
from the keyboard, the mouse is the 1:1 look, and the on-screen prompts name the key you
press. A gamepad still works (`LARP_CONTROLS=pad` makes it controller-only). A key that
means two things is bound twice and the game's context picks: Space jumps on foot and is
the handbrake in a vehicle, E interacts on foot and changes the vehicle camera.

### On foot

| Key | Pad function |
|---|---|
| W / A / S / D | Move (left stick) |
| Mouse | Look (1:1 through the game's camera) |
| LMB | Fire (RT) |
| RMB | Aim (LT) |
| R | Reload (X) |
| Space | Jump (A) |
| Shift | Sprint (left stick click) |
| Ctrl | Crouch / stealth (left stick) |
| Q | Take cover (RB) |
| Tab / Mouse4 (hold) | Weapon wheel (LB) |
| V | Melee (B) |
| E | Interact (D-pad Right) |
| F | Enter / exit a vehicle (Y) |
| C / Mouse3 / X | Look behind (R3) |
| Z (hold) | Rest (left stick held) |
| Esc | Pause (Start) |
| M | Map (Back/View) |
| Up arrow | Phone (D-pad Up) |
| B | Partner menu (D-pad Down) |
| . or / | Radio (D-pad Left) |
| T | Focus (left + right stick click) |

### In a vehicle

| Key | Pad function |
|---|---|
| W / S | Throttle / brake and reverse (RT / LT: automatic in a vehicle) |
| A / D | Steer (left stick) |
| Mouse | Look around (1:1; the camera re-centres after 1.5 s still) |
| Space | Handbrake (RB) |
| H | Horn (left stick click) |
| E | Next camera (Back/View) |
| Tab (hold) | Radio wheel (LB) |
| C / Mouse3 / X | Look behind (R3) |
| F | Exit the vehicle (Y) |
| L | Headlights (D-pad Right) |

The pad's X (reload) and the on-foot actions rest in a vehicle; if the driving keys do not
respond, CapsLock switches them on by hand (`W`/`S` = throttle/brake). This is only needed
where the layer cannot see the vehicle.

### Menus, the map, the phone and the weapon wheel

| Key | Pad function |
|---|---|
| Arrows | Navigate (D-pad; lists, map, phone, wheel) |
| Enter | Select / confirm / phone select (A) |
| Backspace | Back / cancel (B) |
| Esc | Pause / back out (Start) |
| Tab (hold) | Weapon wheel: release to take the item (LB) |
| Mouse motion / wheel | Weapon wheel and radio wheel: the selection (right stick) |
| Mouse | The map's cursor and the menus' hover |
| LMB | Fire / select (RT) |

The phone opens with Up and closes with Backspace or Esc; Enter selects. The weapon wheel
is hold-Tab: flick the mouse or roll the wheel toward the item, let go of Tab.

### Mouse look and rebinding

The look is **1:1**: mouse counts turn the camera directly (through the layer's look hook)
with no acceleration, no dead zone and no smooth curve, so the same motion turns the same
angle at 30 or 240 fps. A frame's turn is capped at `turn_cap` degrees (6 by default; `0` =
no cap), so a fast flick at a low frame rate or with frame generation does not overshoot the
camera — the rest of the flick is dropped; the cap is on the 1:1 look only, the stick
fallback is not capped. On the title's menus and wheels the mouse acts as the right stick.

A **`controls.ini`** in the package root rebinds any key and sets the look. It is shipped
with the full default layout written out — every pad action and the keys on it — so it is
both the reference and the place to change one; deleting it keeps the same controls. The
layer reads `LARP_CONTROLS_INI` first, then `controls.ini` in the folder above the program
(the package root) and next to it (`bin\`). It is a `key = value` file; the first lines:

```ini
sensitivity   = 1.0    ; master multiplier (LARP_MOUSE_SENS)
sensitivity_x = 1.0    ; horizontal multiplier (LARP_MOUSE_SENS_X)
sensitivity_y = 1.0    ; vertical multiplier (LARP_MOUSE_SENS_Y)
invert_y      = 0      ; invert the vertical axis (LARP_MOUSE_INVERT_Y=1)
mouse_mode    = direct ; `direct` = 1:1 look; `stick` = right stick only
turn_cap      = 6      ; degrees a frame the mouse may turn the camera (0 = no cap; LARP_TURN_CAP)
; rebind one action (it keeps no other key)
melee = V
```

Below them is the whole pad as named actions (`weapon_wheel = Tab, Mouse4`,
`rest = Z | long`, `handbrake = Space`, `long_press_ms = 600`). Format:
`action = keys | how`, with `how` one of `held`, `tap`, `long`, `toggle`;
`Mouse1`..`Mouse5`, `WheelUp`, `WheelDown` and the arrow and named keys work. The default
look is about 0.086° a count on both axes; `sensitivity_y` at `0.7` is a common narrower
vertical, and `invert_y = 1` gives a flight-style look.

### On-screen button prompts

With `LARP_PROMPTS=auto` (the default) the layer redraws the game's own button-icon movie
so each prompt shows the key the control is bound to (Enter, R, Space, Tab…) whenever
keyboard and mouse are in charge. `LARP_PROMPTS=keys` forces key caps; `off` (or `xbox`)
keeps the game's Xbox glyphs. The labels come from the same bindings a key press goes
through, so a cap cannot drift from what the key does. The launcher's log says the chosen
mode and how many pad controls the key caps name (`prompts: key caps for … pad controls`).

### Gamepad

Xbox pads work as before. PlayStation pads (DualShock 4, DualSense, USB or Bluetooth) are
found on their own (`LARP_DUALSENSE=0` turns that off), and a DualSense gets the title's
adaptive-trigger effects (`LARP_DS_TRIGGERS=0` turns them off).

## 6. The F10 menu

Press **F10** in game. It is drawn by the layer (Dear ImGui) and works with keyboard,
mouse or a gamepad. The menu is in **English or Russian**; the language follows Windows by
default and can be switched in the menu.

Tabs (left/right arrows, <kbd>Q</kbd>/<kbd>E</kbd>, or the mouse): **Режим/Mode**,
**Память/Memory**, **Picture**, **Shadows**, **Ray Tracing**, **Lighting**, **Textures**,
**Texture distance**, **Details**, **Water**, **Other**.

The **Mode** page (the first one) is specific to this build:

| Row | What it does |
|---|---|
| **Renderer** | read-only: `Software RT (GTX mode)` when the card has no DXR tier 1.1, `Hardware RT` on an RTX card |
| **Automatic preset** | `off` / `auto` / `low` / `medium` / `high` / `ultra`. Auto detects the GPU, its VRAM, whether it has hardware RT, system RAM and CPU cores, and picks a preset; a weak part always caps it downwards. It is **off in this package**, turn it on if you want the defaults chosen for you |
| **Reset to auto preset** | applies the preset chosen for the detected hardware |
| **Force software ray tracing (GTX mode)** | forces the software walks even on an RTX card (applies to shaders translated from now on — best after a restart) |
| **Low VRAM (4 GB cards)** | the low-VRAM behaviour: streamed textures one level down |
| **Shadow softness** | same option as on the Shadows page |
| **Menu language** | Auto / English / Русский (or `LARP_MENU_LANG=ru`) |

The **card and stream budgets are on the Memory page** now (the second tab, below), not on the
Mode page.

### The Memory page (second tab, v1.3.1)

The **Memory** page sets the memory limits the layer and the title run by, as numbers instead of
environment variables:

| Row | What it is | Default | Steps |
|---|---|---|---|
| **Card budget (VRAM), MB** | the video-memory budget the layer plans against, i.e. `--card-budget` | the system's budget; the layer's own **2200 MB** cap on a card of 4.5 GB or less when no budget is named | 128 MB, 1024 MB up to the card's memory (4096 MB at most) |
| **Stream budget, MB** | the title's streamed-texture pool, i.e. `--stream-budget`; too low stalls the loading screen (2400 MB is a good value for 4 GB / 16 GB) | the title's own pool budget; the small-card cap never lowers it | 100 MB, 512 MB up to the title's own pool budget |
| **Kept mips, MB** | the mip textures the layer keeps for reuse, `LARP_KEPT_MIPS_MB` | the layer's own, a 24th of the card's memory target clamped to 128–512 MB | 32 MB, 0 to 1024 MB |

The page also repeats the texture distance, grass detail distance, resolution and
frame-generation rows its figures are about, so a 4 GB card has them in one place. Above the
rows
the page shows live figures, refreshed while it is open: the card's memory in use over the
budget the layer goes by, the title's streaming pool, what the layer accounts for, the mip
textures kept now, and the VRAM pressure state (green/yellow/red, with `LARP_MEM_PRESSURE=1`;
F9 shows the same line).

The three budget rows are **startup values** — "next start" is shown beside each — and are read
at the next start. They are kept in the layer's settings file; in this package that is
`data\7952987A\settings.ini`, in its `[memory]` section, and the title's own settings are not
touched. The card and stream budgets come from the launch's flag, then the environment, then
the file's row, then the layer's own; the kept-mips row is overridden by `LARP_KEPT_MIPS_MB` /
`LARP_KEPT_MAX_MB`. The log says one line per budget a run takes and where it came from. A
stream budget set here that starves streaming is also called out once at WARN (section 7).

Other pages hold the upscaler (FSR), upscaler mode (quality … ultra performance),
sharpening, frame generation and generator, texture quality, LOD scales, shadow/lighting/
reflection/water quality, and the RT-quality fields. Values marked `NEXT START` only apply
after a restart; the rest apply immediately.

**F9** (and the F10 "Hide" hint) shows the performance panel: fps (the green number in
brackets is the frame-generated rate), 1 %/0.1 % lows, GPU/CPU time, RAM, VRAM and the
memory breakdown by pool.

Keyboard in the menus: arrows navigate, Enter = A/select, Backspace = B/back, Esc = menu.
In game: F10 settings, F9 panel.

## 7. Settings for a 4 GB card

`play.cmd` sets the important numbers; `data\7952987A\settings.ini` holds the graphics
settings. The package ships:

```ini
upscaler = fsr
upscaler_mode = ultra performance   ; one third of the output size; see "Output resolution"
upscaler_sharpening = 0.8
frame_generation = 2x
frame_generator = mvfg              ; does not need tensor cores
reflex = on
taa = 0
motion_blur = off
texture_quality = low
texture_streaming_quality = low
texture_detail = 1 level down
lod_scale = 0.25
tex_lod_scale_global = 0.25
grass_lod = 0.25
shadow_soft_shadows = low
directional_shadow_quality = low
local_shadow_quality = low
reflection_quality = low
water_quality = low
particle_quality = low
volumetrics_quality = low
tessellation = low
bvh_quality = low
rt_directional_shadows = default ; the title's own value: off on the Series-S profile
rt_local_shadows = default
```

The game only accepts values from its own lists: **0.25 is the lowest distance scale these
three settings offer** (0.35 and 0.15 are not in their lists; the log reports an unlisted
value and ignores it), and **ray-traced shadows have no `off` value** —
`rt_directional_shadows` takes `default`/`medium`/`high`/`ultra`, `rt_local_shadows` takes
`default`/`low`/`medium`/`high`/`ultra`. `default` keeps the title's own value, which on
this Series-S build is off; `off` would be rejected.

`play.cmd` passes `--card-budget 2600 --stream-budget 1800` and sets:

```
LARP_CACHE_DIR       cache location (commented out: uncomment and move it to an SSD)
LARP_SOFT_RT=1       the patch
LARP_SHADER_REPLACE  points at empty-sr
LARP_MESH_EDGE_FLAGS=1
LARP_MESH_WARM=0     avoids the pipeline-warm deadlock
LARP_LOW_VRAM=1
LARP_KEPT_MIPS_MB=128
LARP_AUTO_PRESET=0
LARP_RESOLUTION=1152x648  the output size (see "Output resolution")
LARP_FRAME_RATE=30
LARP_CONTROLS=mnk    keyboard and mouse
LARP_MOUSE_THREAD=1  the mouse is read on a thread of its own
LARP_FSR_PATH        bin\fsr
```

New switches you normally do not need to touch:

```
LARP_WARM_SELECTIVE      on by default at a warm start with a preload list; =0 off, =1 force
LARP_WARM_MANIFEST       default on; =verify checks every entry, =0 off
LARP_PIPE_SCHED          off; `order` = priority classes with the menu hold, `1`/`lazy` = classes and no menu hold (section 2)
LARP_PIPE_WAIT_ORDER     off; orders preparation by the worst waits measured in earlier runs (order only; needs LARP_PIPE_SCHED and a waits history; not yet proven in play)
LARP_PIPE_WAIT_STATS     off; diagnostics build only: per-pipeline waits, hitches and bursts, F9 row, pipeline-waits.tsv (section 9)
LARP_WARM_HOLD_TIMEOUT   seconds; the whole warm-up hold's deadline, default 120 on a warm start and 900 on a cold one (no warm manifest: a first start after an update); 0 = no deadline
LARP_WARM_STALL_TIMEOUT  seconds; a pipeline making longer is released from the wait, default 60; 0 = none
LARP_WARM_VRAM_FLOOR     MB free under the card's target below which the warm-up stops queueing, default 256; 0 = none
LARP_WARM_COMMIT_FLOOR   MB of Windows' commit still free below which it stops queueing, default 2048; 0 = none
LARP_PROMPTS=auto        key caps with keyboard/mouse; keys forces them; off keeps Xbox glyphs
LARP_HOST_FLOAT=1        opt-in NVIDIA float forms (off by default; see section 2)
LARP_HAZARDS=1           every stale-read/window hazard line with owner/epoch/fence/call site (section 9)
LARP_NO_DLSS=1           never load or call NVIDIA's NGX: DLSS and DLSS Ray Reconstruction are not offered, the upscaler falls back to FSR or the title's own, and NGX's frame generation is off too (section 10)
LARP_SHADER_HEAP_MB      1024 = the size the start-up advisor writes when the game runs as Administrator; =2048 writes 2048 MiB (section 2, point 9)
LARP_BREADCRUMBS         on by default; the breadcrumbs block in a device-removal report; =0 turns the dump off (section 2, point 10)
LARP_PRELOAD_THREADS     workers that make pipelines: 1..32 or low/medium/high/max; unset = three quarters of the logical processors, 2-24 (advanced tuning)
LARP_TURN_CAP            degrees a frame the 1:1 mouse look may turn the camera, default 6; 0 = no cap; controls.ini `turn_cap` wins over it
LARP_TILED_SHADOWS_OPEN  off; =1 leaves the cautious half of the tiled shadow programs' stall guard out again (the larp-dilih 1.2.2 form) for an A/B only; the whole guard is the default
LARP_SHADOW_LIFT         0…0.3, default 0 (v1.3.1): Darner's gray shadow lift for dark interiors — raises the darkest pixels of the SDR scene only (the HUD is untouched), no extra pass, and 0 leaves the present path exactly as it was; our no-DXR launcher sets 0.12. A cosmetic stand-in, not GI (section 2)
LARP_RESIDENCY_ALIAS_POOL on by default (v1.3.1): the shared alias pool's heaps (the title's render targets and depth buffers, a card with a memory budget under 10 GiB) at the render targets' WDDM residency priority; =0 (or off/false/no) leaves them at the default, for an A/B. This build has no general residency-priority switch
```

### Under Wine/Proton

This package is a Windows build, but the layer also runs under Wine/Proton and these three
switches are for those runs (inherited from upstream larp; they are not needed on native
Windows):

| Switch | What it does |
|---|---|
| `LARP_WINE_NO_SPARSE` | **on by default under Wine on a card that is not AMD's**, off elsewhere; `=0` keeps reserved (tiled) buffers. With it on, ray tracing's structure memory, the positions pool and streamed geometry's buffers are made whole, which works around an NVIDIA GPU-VA mapping failure under Proton + vkd3d-proton (`intermapRegisterDmaMapping`); on RADV the reserved buffers are wanted, so `=0` there (e.g. a 12 GB card's Series X run) |
| `LARP_GUARD_HOT=<ms>` | how long a guarded block the title writes again soon after it was guarded rests unguarded and is re-copied at each refresh; under Wine the default is adaptive (1.75 × the frame interval, clamped 20–200 ms), a positive number fixes the window, `0` is off; on Windows it is off unless set |
| `LARP_PIPELINE_BLOBS=0` | keep no compiled pipelines on disk and load none: every pipeline is made anew, while the lists of earlier runs' pipelines are kept (the driver's own cache stays either way); the workaround for blob corruption under Wine with Mesa RADV on RDNA2 (#732). Default on |

### Budgets by VRAM

`play.cmd` ships the 4 GB row. Start at the row for your card; it is a starting point, not
a promise:

| Card | `--stream-budget` | `--card-budget` |
|---|---|---|
| 4 GB | 1800 | 2600 (the package default) |
| 6 GB | 2400 | 3200 |
| 8 GB and more | start at 2400 and raise one step at a time | start at 3200 and raise one step at a time |

On a card of **4.5 GB or less** the layer caps only the **card** budget itself: when no card
budget is named anywhere (`--card-budget`, `LARP_CARD_BUDGET` or the F10 Memory page), it goes
by **2200 MB** of the card. The **stream budget is never lowered by the cap**: it stays exactly
as the launch named it, or the title's own when none was named. A stream budget held down by the
layer on a 4 GB card starved the title's streamer in its streaming pause until the title's own
pager asserted, so the overcommit the card budget leaves is handled by the pressure ladder, not
by refusing the title's streaming. The log line and the console name the cap and how to override
it (`--card-budget` / `LARP_CARD_BUDGET`); `--stream-budget` / `LARP_STREAM_BUDGET` and the F10
Memory row for the stream stay the player's alone. `play.cmd` passes both numbers itself, so the
cap does not apply to it. The same budgets are on the F10 **Memory** page (section 6).

**A stream budget that starves streaming is called out once.** If a stream budget was asked
for below the title's own (`--stream-budget`, `LARP_STREAM_BUDGET` or the F10 Memory row) and
at least **10,000** streamed loads were refused for it over a **60 s** report period, the log
(`data\play.log`) gets one WARN for the run, naming the budget and saying to raise the
Streaming budget or leave it at default. Blurry or missing streamed textures and models can
be this. Nothing else changes and there is no switch for it.

A budget **above what the card really has does not make the game faster**: the VRAM runs
out, the title's streaming pool has no room for what it waits for, and its pager asserts
(`+0x2279daa`, section 10). A budget that is too low stalls the loading screen instead.
**The correct value is the highest one that runs stable for an hour** — raise
`--stream-budget` first in steps of a few hundred MB, and step back when you see the
assert, the loading screen stall again, or F9's VRAM pinned at the card's limit.

A **community report** on a 6 GB card: `--stream-budget 2400 --card-budget 3200` with the
F10 settings changed from the package's defaults gave "17–22 fps stable" (their numbers,
not measured by us).

### Output resolution

`play.cmd` asks for **`LARP_RESOLUTION=1152x648`** — a 16:9 size below 1280x720 for the
4 GB card. The layer accepts `1152x648`, `1024x576` and `960x540` in addition to the sizes
it already offered (the title's own five 16:9 sizes and the native ultra-wide ones). A
size the title's own display-mode list does not have is **made the title's own display
mode**; the start log says so:

```
resolution     the title's output size this run: 1152x648 from LARP_RESOLUTION; not one of the title's own five: made its display mode
```

A 16:10 or 4:3 size cannot fill the title's 16:9 interface: it falls back to the nearest
supported 16:9 size and the log says which
(`... is not an output size the title can take; using ...`).

**FSR caveat:** at 1152x648 with `ultra performance` the internal render is one third of
the output — 384x216 (the layer rounds each side to its 16-pixel grid, so the FSR context
is asked for 384x224). That is small for the FidelityFX runtime: watch the log for
`the title's upscaler context was not made` (the runtime refused it) and, if it appears,
use 1280x720 or the `balanced` upscaler mode instead.

On 16 GB of RAM keep the page file at 24 GB or more. If the game exits with a memory
error, that is the reason.

## 8. Measured performance (GTX 1630 4 GB, 16 GB RAM)

**These numbers were measured on the v1.2 build (08.12.2026) and are historical; v1.3 has
not been re-measured yet.** They are kept as the last known figures for this machine.

| Scene | Result |
|---|---|
| Prison cell / corridor (4–5k draws) | **6 fps native, 12 fps displayed** with MVFG 2x, frame time ≈ 166 ms |
| Lighter rooms | 8–10 fps native |
| Without the patch | starts, flat black/white picture, 3–5 fps |
| Warm start (cached) | ≈ 50 s |
| First start after a rebuild | ≈ 4.5 min |

The GPU sits at 100 %: this is a GPU-bound build, and the ray walks are the reason. A
faster CPU will not help much; a card with hardware RT would.

## 9. Diagnostics switches

Everything here writes to the normal log; nothing is required to play (the pressure ladder acts
on the card only when `LARP_MEM_PRESSURE=1` is set, and the two crash switches only when asked).

| Switch | What it does |
|---|---|
| `LARP_GPU_TIMERS=1` | the card's time, by work category (ray walks, shadows, post, UI, copies, other), by pipeline and by program; the heaviest are printed every five seconds with the frame line, and F9 prints one summary of the run so far. Off by default |
| `LARP_MEM_STAT` | VRAM counters, on by default: a line every 30 s with the card's own memory in use against its budget, the PC memory shared with the card, the layer's accounted pools, and how much of the system's use is in no pool of the layer's. `=0` silences it |
| `LARP_MEM_PRESSURE=1` | a green/yellow/red pressure classifier from the card's own use over its budget (red at 92 %, left below 86 %; yellow at 80 %, left below 72 %) and the PC's shared memory rising. **New in v1.3.1: it now acts while red** — one rung at a time, each once, with the figures that took it: the kept mip textures drop to their floor and the layer's empty heap space is released (and the driver's shader-cache views are taken out of the working set again), then the title-memory copies no list or slot holds are let go, then the streamed pool is held at its use so no loan is raised into the card's room; five green seconds give one rung back. An `E_OUTOFMEMORY` (`0x8007000E`) runs the safe rungs at once whether the switch is set or not, retries the allocation once, and a read-back that still fails is skipped with a WARN. Off by default; the optional layer work (the light estimate, the shadow lift) is not switched off by it, and the title's mandatory draws are never touched |
| `LARP_STACKS_AT_KILL=1` | **v1.3.1.** At a kill (an unhandled exception, or the host GPU failing) every other thread's stack is printed — the thread, its name and priority, and its frames as `module+rva` — and kept in `data\7952987A\crashes.log`, so a bug report names what the frame loop was stuck in. The walk is given 5 s; if it does not come in, the process ends without it. Off by default; for bug reports (section 10) |
| `LARP_TITLE_WATCHDOG=0` | **v1.3.1.** Tells the title's own 30 s hang watchdog to quit, so a stall that outlasts 30 s is ridden out instead of ending the run — what a long first-time compilation may need; a real hang then stays a hang (the process no longer ends itself). Left alone by default; the log says which it did |
| `LARP_HAZARDS=1` | stale-read/window hazard lines in full: every hit instead of only the first 16 and each doubling, each with the GPU-owned pages' owner and owner epoch, whether the layer's fence would be complete or pending, whether a flight in the air may write the bytes, whether the bytes are a readback object's, and the call site. Off by default; the census of hazards is the diagnosis |
| `LARP_PIPE_WAIT_STATS=1` | diagnostics build only, off by default: every wait of 1 ms or more that a draw or dispatch had on a pipeline, per key — worst and total wait, count, skips, and the hitch/burst classification. A 30 s INFO totals line, the end-of-run top 20, a next-start `prior worst waits:` line saying of each whether it was prepared at the warm-up, deferred to its first draw or not listed, a `pipe waits` row in F9, and `pipeline-waits.tsv` in the pipeline cache folder (`<cache>\pipelines`) for the next run's measured order |
| `LARP_PIPE_WAIT_ORDER=1` | reader only, both builds, off by default: the warm-up prepares the pipelines with the worst waits measured in earlier runs in a rank band ahead of the draw-history band (order only: it never changes which pipelines are selected, held or bounded); needs a waits history from `LARP_PIPE_WAIT_STATS` runs and `LARP_PIPE_SCHED` (sections 2 and 7) |
| `LARP_SHADER_HEAP_STATS=1` | off by default (on for `1`, `on` or `true`): a **proxy** for NVIDIA's driver shader heap — the host pipelines created, first used and still retained, and the retained used ones' cached-blob bytes (`GetCachedBlob` summed), with the three largest by name. The line is `shader heap (proxy): created=… used=… unused=… retained_used=… blob_mb=… top=…`, written at the start, every 30 s and at the end; a device removal's report carries the same numbers (`the shader heap at the removal (proxy): …`). It counts used-pipeline shader-code bytes, **not the heap's own size** — read it as a trend against 512/1024/2048 MiB. A first use pays one cached-blob copy, which is why it is off; it is a measuring run only |
| mirror / double-residency check | part of the `LARP_MEM_STAT` line: how many title-memory mirrors the layer keeps on the card, and how much of that covers live streamed data — the same bytes held twice. Also reports the padding granted on the 64 KiB allocation step and the title memory copied to the card and back each second |

`LARP_CARD_TIMES=1` (a bandaid switch) has the card's time summed by what ran and printed
per frame behind the frame line; the GPU timers above are the finer, per-category reader of
the same stamps.

## 10. Crashes and how to avoid them

`play.cmd` prints the exiting code of the run at the end (`bandaid exited with …`), and the
crashing module with its `+0x…` offset in the crash log (below) tells the crash types apart.
The quick decoder:

| Exit code | Hex | What it is | What to do |
|---|---|---|---|
| `-2005270523` | `0x887A0005` | `DXGI_ERROR_DEVICE_REMOVED`: the card was lost (NVIDIA's driver shader heap, or VRAM) | **NVIDIA:** `bin\bandaid.exe nv-profile --mb 2048` **once as Administrator** (`--mb 1024` on 8–10 GB cards), restart, test. **AMD or a lower-VRAM card:** Series S mode (`play.cmd`), a lower `--stream-budget`, delete the cache folder |
| `-1073741819` | `0xC0000005` | access violation; on the newest AMD cards often the driver's shader compiler (`amdxc64.dll`) | update to this build, delete the `cache` folder (`%LOCALAPPDATA%\larp\cache`), relaunch |
| `-1073740791` | `0xC0000409` | fail-fast: the layer stopped on `WaterTarget: no host copy of the texture; stopping` | often the **wrong GPU** (a laptop or a CPU with an iGPU / dual-GPU): set `bin\bandaid.exe` to **High performance** in **Windows Settings → System → Display → Graphics**; or VRAM pressure: Series S mode with `--stream-budget 2000` |
| `-2147483645` | `0x80000003` | `int3` breakpoint: an assert of the game itself, **not the layer** | take the `+0x…` offset from `data\7952987A\crashes.log` and match it below |

When the `+0x…` offset in `data\7952987A\crashes.log` matches one of these, the game's own
code asserted: the line is `larp: unhandled exception 0x80000003 at larp-image-<hash>.dll+0x…`,
where `larp-image-<hash>.dll` is the game's own executable as the layer loads it — this is the
game's assert, not a crash of the layer. An offset that matches nothing here is new: send the
crash log (the end of this section).

### The game's own `0x80000003` asserts, by `+0x…` offset

| `+0x…` | The game's assert | What to do |
|---|---|---|
| `+0x3e42541` | a few seconds after the title screen: the game's graphics texture database is missing | restore `data\ttdb\graphics\ttdb_graphics.ttpf` (exactly **34,411,776** bytes) from a complete game copy — incomplete dumps sometimes have `data\ttdb\` without the `graphics\` subfolder; check that `game_dir.txt` points at the complete folder |
| `+0x247af2d` | immediately at startup, `System Init`, frame 0, after a custom output resolution | delete the `resolution` line from `data\7952987A\settings.ini` (or leave `resolution = default`) to go back to the console preset's size |
| `+0x2219650` | during the boot screens on Series S with native 1080p and the upscaler at native 1.0 | set the upscaler mode to `quality` (0.667) or `performance` (0.5) in `data\7952987A\settings.ini` (or F10 → **Graphics**), or use Series X mode |
| `+0x2237178` / `+0x2237320` | within a second, `System Init`, frame 0: the game package did not mount | keep `game_scarlett_master.exe` in the same folder as `appdata0.rpf` and the other archives (not renamed, not corrupted), then run `configure.cmd` again |
| `+0x1ce6e13` / `+0x29defb1` | during boot or 1–4 minutes into the loading screen: a truncated or zero-filled `.rpf` from an interrupted copy/download | re-verify the game files (Force Recheck in the launcher, or copy the bad `.rpf` again from the original backup) |
| `+0x4dcbc9d` | about 15 s after launch: the game could not set up an audio device (Windows spatial audio) | set a real playback device as the default and restart (16-bit, 48 kHz; the in-game menu's sound settings) |
| `+0x2215c35` / `+0x23cf683` | a 30-second freeze, then the crash: the title's own 30 s hang watchdog fired on a long first-time shader compilation (it kills the process by writing to address 0, so `crashes.log` may name `0xc0000005` with this offset) | just start again — the compiled pipeline blobs are kept in the cache, so the next start picks up where this one stopped; or set `LARP_TITLE_WATCHDOG=0` for that run (v1.3.1) to ride the stall out instead (a real hang then stays a hang) |
| `+0x2279daa` | the title's pager assert (the game's streamed-memory pool is full) | the pager-assert bullet below, in order |

The crash types are reported on this build in detail below: the device-removed one, the
DLSS/NGX one, the title's pager assert, and a rare null read in the layer's own code. The
decoder and the offset table above are the one-line answers; the bullets are the long ones.

- **Crash `-2005270523` / `0x887A0005` (`device removed`) after a couple of minutes of play.**
  The run ends with the negative exit code (`DXGI_ERROR_DEVICE_REMOVED` as a signed int). On
  NVIDIA this is almost always the driver's **512 MiB shader heap** filling with the pipeline
  set, and this build's `nv-profile` command is the fix: run
  `bin\bandaid.exe nv-profile --mb 2048` **once from an Administrator prompt** (or start the
  game once as Administrator: it writes 1024 MiB itself, or 2048 with
  `LARP_SHADER_HEAP_MB=2048`), restart, then test (section 2, point 9). It is a driver-profile
  setting, not VRAM reservation. If it does not help, send `data\play.log` and
  `data\7952987A\crashes.log`: every start names the effective heap
  (`nvidia shader heap: effective …`), and with `LARP_SHADER_HEAP_STATS=1` the layer counts the
  used pipelines' shader-code bytes as a proxy for the heap.
- **Crash in `_nvngx.dll` (DLSS).** It happens when you press **Play** or while a level
  loads: `unhandled exception 0xc0000005 at _nvngx.dll+…` (e.g. `+0x686f0`), with
  `dxgi.dll` frames above it — the layer's dxgi path calls into NVIDIA's NGX. That is the
  DLSS upscaler or DLSS frame generation; DLSS needs an RTX card, its NVIDIA files are not
  part of this package, and it is **the most crash-prone path** in the build right now.
  Set the upscaler to `fsr` (F10 → **Picture**, the upscaler row, or `upscaler = fsr` in
  `data\7952987A\settings.ini`) and/or the frame generator to `mvfg` (F10 → **Picture**).
  `LARP_NO_DLSS=1` (a switch shipped in this build) makes the layer never load
  `_nvngx.dll`: DLSS and DLSS Ray Reconstruction are then not offered, the upscaler falls
  back to FSR or the title's own, NGX's own frame generation is off too, and one INFO line
  names the switch; `1`/`on`/`true`/`yes` turn it on, unset or any other value is unchanged.
  **v1.3.1:** if NGX refuses DLSS frame generation outright (`FeatureNotSupported` /
  `FeatureNotFound` at its creation), that generator is given up for the rest of the run
  instead of being retried at every picture size — the log says why once, the menu says it is
  not there, other refusals are kept for the picture they were for, and where no generator was
  named (`LARP_FRAME_GENERATOR` unset) FSR frame generation takes over where AMD's runtime
  offers it. No switch.
- **Crash `0x80000003` at `larp-image-<hash>.dll+0x2279daa` (the title's pager assert).**
  It has `int3` and `rax=0x2` and usually comes right after a loading screen or with the
  streaming pool full. This is **the game's own pager assert, not the layer**: its
  streamed-memory pool has no room for what it waits for and the title takes that for a
  deadlock. We reproduce the same offset in our own runs; the layer's log may say
  `streamed memory: … pool is full at … MB` and the game's own crash dump shows
  `TileHeap: used (1179Mb) - total (1200Mb)`.
- **How to avoid the pager assert — in this order:** (1) lower `--stream-budget` and/or
  `--card-budget` to the row for your card (section 7) or one step below it, changing one
  number at a time; (2) lower `texture_quality` and the LOD scales —
  `texture_quality = low`, `lod_scale = tex_lod_scale_global = grass_lod = 0.25` in
  `data\7952987A\settings.ini` (or F10 → **Textures** / **Texture distance** /
  **Details**); (3) raise the Windows page file to 24 GB or more, on an SSD if you have
  one; (4) close other GPU apps — a hardware-accelerated browser, overlays, other games;
  (5) if it still happens, set `LARP_MEM_STAT=1` (the VRAM counters; on by default) in
  `play.cmd` and send the VRAM lines from `data\play.log`.
- **4 GB cards — the world-load crash (`0x8007000E`, then the title's pager assert):
  mitigated, needs confirmation.** v1.3's worst crash came while the world loaded on a 4 GB
  card: an `E_OUTOFMEMORY` (`0x8007000E`) in the layer, then the title's own pager assert
  (above). v1.3.1 mitigates it with the small-card cap on the budgets (section 7), the VRAM
  pressure ladder and the F10 **Memory** page (sections 6 and 9); treat it as mitigated, not
  proven. If it still happens, start `play.cmd` once with `LARP_MEM_PRESSURE=1` and
  `LARP_STACKS_AT_KILL=1` and send `data\play.log` and `data\7952987A\crashes.log`.
- **Crash at `larp-image-<hash>.dll+0x7b5799`, reading address `0x8`.** A null read in the
  layer's own code; it is rare and **under investigation**. Send the logs below and say
  exactly what you were doing (entering a car, opening the map, the first shot…).
- **Where the logs are.** The layer appends every unhandled exception and panic to
  `data\7952987A\crashes.log` in the package folder — the `#0` line names the crashing
  module and offset, and that is the file to send. The same folder's `temp\` holds the
  game's own `game_scarlett_master-<date>-<time>-<pid>.crash.log` (with `TileHeap`, the
  pools and its last debug lines) and a `.dmp`; `data\stalls.log` holds the layer's stall
  dumps. The layer's ordinary log is `data\play.log`: `play.cmd` starts the game through
  `bin\play-log.ps1`, which writes the whole console output there at every start (the file
  is made anew each run) and still shows it in the window. On a device removal the report
  also carries the `breadcrumbs:` block (the last command lists, pipeline hashes, the
  settings) — send it whole.

### When the game just ends: the stacks and the watchdog (v1.3.1)

- **`LARP_STACKS_AT_KILL=1` — every thread's stack at a fatal end.** Add the line
  `set "LARP_STACKS_AT_KILL=1"` to `play.cmd` for one run and take it out after (that launcher
  starts the game with its own switches). At a kill — an unhandled exception, or the host GPU
  failing — the layer prints every other thread's stack (the thread, its name and priority, its
  frames as `module+rva`) and appends it to `data\7952987A\crashes.log`, which names what the
  frame loop was stuck in. The walk is given 5 s; if it does not come in, the process ends
  without it. Off by default.
- **`LARP_TITLE_WATCHDOG=0` — ride out a stall that outlasts 30 s.** The title's own watchdog
  ends the process when it sees no progress for 30 s (the `+0x2215c35` / `+0x23cf683` row above;
  its place in the title's code is that of version 1.0.2.1). With
  `set "LARP_TITLE_WATCHDOG=0"` for one run the watchdog is told to quit, so a long first-time
  compilation is ridden out; **a real hang then stays a hang** — the process no longer ends
  itself, so end it yourself. Unset (the default) leaves the watchdog alone. The start log says
  which it did.

### How to report a bug

Send `data\play.log` (the whole run's console log — it keeps the `pipelines:` and
`pipeline warm manifest:` lines the cache and the hold are read from), `data\7952987A\crashes.log`
(the crash report: its `#0` line names the crashing module and the `+0x…` offset) and
`data\stalls.log` (when the game froze); add your GPU model and VRAM, the driver version,
the CPU and the amount of RAM, the launcher you used (`play.cmd` or a copy of it), and the
exit code from the last line together with the `+0x…` address when the game ended on an
assert. If the game just disappeared and `crashes.log` has no stack, run once with
`set "LARP_STACKS_AT_KILL=1"` in `play.cmd` (above) and send the stack block it appends.

## 11. Troubleshooting

| Symptom | Fix |
|---|---|
| Game runs ~2 minutes, then exits with `-2005270523` / `0x887A0005` (device removed) | run `bin\bandaid.exe nv-profile --mb 2048` **once as Administrator** (or start the game once as Administrator; section 2, point 9), restart, then test. It raises NVIDIA's driver shader heap from its 512 MiB default (the advisor writes 1024 MiB by itself; `--mb 3072` is the experimental largest). A driver-profile setting, not VRAM reservation. If it does not help, send `data\play.log` and `data\7952987A\crashes.log` — `nv-profile show` reports what the driver has, `LARP_SHADER_HEAP_STATS=1` counts the used pipelines' shader-code bytes as a proxy, and the `breadcrumbs:` block lists the last command lists and pipelines |
| Stuck at `Compiling pipelines N / N+2` | set `LARP_MESH_WARM=0` (it is already in `play.cmd`); the warm-up hold also lets the title go after 120 s by default on a warm start and after 900 s on a cold one (`LARP_WARM_HOLD_TIMEOUT`), and the makers go on behind the frames |
| Endless loading screen | raise `--stream-budget` (2400 on this machine); check `game_dir.txt` |
| Flat black or white world | `LARP_SOFT_RT=1` missing, or `LARP_SHADER_REPLACE` pointing at `bin\shader-replace` instead of `empty-sr` |
| Very low fps / VRAM pinned | lower `--stream-budget`/`--card-budget` (or use the F10 **Memory** page, section 6), `texture_quality`, LOD scales |
| Blurry or missing streamed textures/models | the log's once-a-run WARN may name a low stream budget: raise the Streaming budget (F10 **Memory** page or `--stream-budget`) or leave it at default (section 7) |
| Frame generation is on but DLSS is not offered | NGX refused the feature (`FeatureNotSupported` / `FeatureNotFound`): this build gives DLSS frame generation up for the run (the log says so once); where no generator is named FSR takes over, or name `fsr`/`mvfg` explicitly (section 10) |
| Warm start passes nothing over | the log's `pipeline warm manifest:` WARN names the changed part and the changed/new/gone environment values; expected after a new build, not after a budget change |
| Old picture after updating | the first start after an update translates again by itself; if it still looks stale, remove only the cache folder (`%LOCALAPPDATA%\larp\cache`) |
| No sound | set a real playback device as default, 16-bit 48 kHz |
| Game waits at the account screen | press **Enter** (that is the A button in the default bindings) |
| Crash `index out of bounds` building descriptor tables | fixed in this build (#3844); if it still happens, send `data\play.log` |
| Stair-step tiled shadows on an NVIDIA card | fixed for the ten tiled shadow programs in this build (#2586); if they persist, send `data\play.log` |
| Blocky 4×4 squares in reflections | fixed in this build (#3251); if they persist, send `data\play.log` |

## 12. Credits and licence

A repack of existing open-source work:

- [dsvk/bandaid](https://github.com/dsvk/bandaid) and its upstream —
  the layer this package is built on, GPL-3.0-or-later;
- [larpcity/larp](https://github.com/larpcity/larp) — the layer, GPL-3.0-or-later; PR
  [#2203](https://github.com/larpcity/larp/pull/2203) (stream-budget loan) is ported here,
  and this release carries cherry-picks from
  [v1.3.0](https://github.com/larpcity/larp/releases/tag/v1.3.0): #3844 (descriptor-table
  build guard), [#3546](https://github.com/larpcity/larp/pull/3546) (vertex-range check),
  [#2586](https://github.com/larpcity/larp/pull/2586) (tiled shadows on 32-lane NVIDIA),
  [#3251](https://github.com/larpcity/larp/pull/3251) (correctly rounded reciprocal for
  SSR), [#3951](https://github.com/larpcity/larp/pull/3951) (archive reads),
  [#3986](https://github.com/larpcity/larp/pull/3986) (descriptor-stage sweep), and
  #484/#3059/#3354 (`LARP_HOST_FLOAT`);
- larp-dilih 1.2.3 and the people it credits — first-person view, ultrawide/HDR, DLSS RR,
  MVFG and Skodar frame generation, view-table fixes;
- VIctory by Marvisak, CNF, Darner by TrustNo1, XCL by ivall;
- the mouse and keyboard support (bindings, the 1:1 look hook, map/menu hooks) is Darner's,
  and the on-screen key caps are a reduced port of upstream larpcity/larp's prompt drawing;
  the NVIDIA shader-heap profile (`nv-profile`) is Darner's `nvprofile.rs` work, as carried
  by the VIctoryLarp2077 fork;
- AMD FidelityFX (FSR) — MIT;
- Dear ImGui, libopus, libdeflate, Inter — their respective licences.

Featured in a YouTube video by Undocumented Behavior:
[GTA 6 Is Running on GTX Cards Now…](https://www.youtube.com/watch?v=-Y-agwAZhsI).

The patched `bin\bandaid.exe` is distributed under **GPL-3.0-or-later** together with
`PATCH-soft-rt.txt` and the upstream links above. No game code or assets are distributed
here.
