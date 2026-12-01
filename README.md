# GAMING TWEAK

**Powered by CJ7**  
**Zygisk Native Gaming Engine**  
Version 1.0.12 · Module ID `gaming_tweak` · ARM64-v8a · Android 10–17 (API 29+)

GAMING TWEAK is a Zygisk native gaming module that applies real in-process
tweaks and keeps telemetry only where the Android sandbox offers no safe lever.
All game-process logic is implemented in a native Zygisk library with no game
memory edits or runtime hooks. The only boot hook is `service.sh`, which runs
the optional **Combo Mode** shell layer (off by default); it is reversible and
never touches clocks, governors, thermal limits or GPU drivers.

## Active tweaks (not read-only)

These actions change real scheduler, I/O, socket or allocator state:

| Tweak | Applied by | Effect |
|-------|------------|--------|
| Launch priority boost | pre-specialize (root) | modest negative `nice` on the app thread that runs specialization |
| LMK hint | pre-specialize (root) | lower process-wide `oom_score_adj` for the game |
| Worker deprioritization | post-specialize (app UID) | positive `nice` on worker/job threads |
| Affinity widening | post-specialize | broaden game threads to the process CPU mask |
| I/O priority | post-specialize | `IOPRIO_CLASS_BE` level 0 for main/render, 6 for workers |
| Engine timer slack | post-specialize | `PR_SET_TIMERSLACK` on the native engine thread (per-thread; game threads unchanged) |
| Socket tuning | post-specialize | `TCP_NODELAY`, `TCP_QUICKACK`, larger `SO_RCVBUF`/`SO_SNDBUF` |
| Allocator tuning | post-specialize | `M_DECAY_TIME=0` for BATTERY SAVER; `-1` retention on Android 15+ |
| Combo VM/IO/network (optional) | `service.sh` (root, boot) | reversible global dirty ratios, block scheduler/read-ahead and TCP buffers |
| Adaptive thermal relief | post-specialize | relaxes thread priorities and doubles the sampling interval when hot |
| Frame/input adaptation | post-specialize | jitter and main-thread stalls widen the worker gap |

The Combo row is **opt-in**. With `combo_mode=false` (the default) nothing from
that row is applied and `service.sh` only ensures any previous Combo values were
restored.

The app UID cannot lower `nice` for render or worker threads after
specialization; those attempts are logged once and reported as `denied` instead
of being counted as active. The negative-nice call runs earlier, while the
Zygisk pre-specialize hook still has root, and targets the thread that performs
specialization; Android's per-thread `nice` semantics mean the framework may
re-evaluate it later. `oom_score_adj` is process-wide and is the more durable
part of the launch tweak. On Android 10–14, bionic has no allocator retention
mode, so the module leaves the platform default untouched and reports `SKIPPED`
rather than pretending to tune it. GPU clocks, thermal limits and touch-sampling
hardware remain platform-owned.

## Auto-add installed games

Version 1.0.3 adds automatic game registration. When an installed app first
launches, the native pre-specialize hook checks:

1. the package name for conservative game hints; or
2. the app's `base.apk` entry-name areas for Unity, IL2CPP, Unreal, Godot or
   Cocos engine libraries.

A match is appended once to `config/auto_games.txt` and treated as a whitelist
entry, so the launch-priority tweak applies on that very first launch. After
specialization the existing `/proc/self/maps` check still has to confirm a game
engine before any in-game tweak starts. This avoids shell scripts, boot-time
package scans and guessing from the launcher icon. The WebUI shows the saved
packages and the `Auto Add Games` switch can disable the behavior.

## Manual game registration

Version 1.0.6 adds a manual input in the WebUI. Type an Android package name and
tap **Tambah Manual** to save it to `config/manual_games.txt`. The file is
written to both the module directory and the saved-config directory, so it
survives upgrades. Manual packages are merged into the whitelist by the native
engine on the next process launch and appear in the game list together with
auto-detected packages. Manual chips include a `×` button for removal.

Package names are validated before writing (`^[a-z0-9._]{3,128}$`, no leading,
trailing or doubled dots) and are base64-encoded before being passed to the
shell, so the WebUI action cannot inject commands. As with auto-detected games,
a game engine must still be confirmed from `/proc/self/maps` before any in-game
tweak starts; a manual entry only enables the launch-priority tweak.

## Active-tweak notification

Version 1.0.4 posts a one-shot Android notification as soon as a game engine is
confirmed and the module's in-process tweaks are armed. It shows the package,
engine and active profile, uses a silent default-importance channel, and is
controlled by `show_active_notification` in `config/config.json` or the WebUI
switch **Notifikasi Tweak Aktif**.

The notification is posted through public Android framework APIs from a short
native thread. It does not hook the game, read or write game memory, change
notification policy, or run a shell script. On Android 13+ (API 33+) the game
must have `POST_NOTIFICATIONS` granted; if it is denied, the module reports
`SKIPPED` and no notification is posted. If no public Component context bridge
is available on a ROM, it reports `NOT SUPPORTED` instead of faking success.

## Platform interfaces (v1.0.11)

The WebUI now has a **Platform Interfaces** panel and logcat reports the same
statuses. Direct control of vendor/kernel interfaces is deliberately not faked:

| Requested feature | Status | What GAMING TWEAK actually does |
|-------------------|--------|---------------------------------|
| FPSGO | `NOT SUPPORTED` | Detects FPSGO nodes read-only; never writes MediaTek vendor scheduler nodes. |
| Game Preload | `OK` | Advisory `madvise(MADV_WILLNEED)` on already-mapped executable engine libraries; no game memory writes. |
| Governor Settings | `NOT SUPPORTED` | Reads CPU/GPU governor values when visible; never writes sysfs or forces clocks. |
| Scheduler Tuning | `OK` | Gates worker nice, broaden-only affinity and I/O priority with `scheduler_tuning`. |
| SurfaceFlinger Latency | `NOT SUPPORTED` | SurfaceFlinger is a system compositor; only AChoreographer telemetry is observed. |
| GPU Mali Scheduling | `NOT SUPPORTED` | Detects Mali nodes read-only; never changes the Mali driver scheduler. |

Both new switches are in `config/config.json` and the WebUI feature matrix:

- `scheduler_tuning` — disables the worker/affinity/I/O-priority pass while the
  pre-specialize launch priority remains unchanged.
- `game_preload` — disables the advisory page warm-up. It is skipped
  (`SKIPPED`) when no matching engine mapping exists.

## Combo Mode — Zygisk + shell tweak

Version 1.0.12 adds a **hybrid** mode: the Zygisk engine keeps handling
per-process tweaks, and an optional shell layer applies global settings that an
app UID cannot change from inside the game process. Combo is controlled by
`combo_mode` in `config/config.json` or the **Combo Layer** panel in the WebUI,
and is **off by default**.

| Group | Config key | What it changes | Restored by |
|-------|-----------|-----------------|-------------|
| VM writeback | `combo_vm` | `vm.dirty_background_ratio`, `vm.dirty_ratio`, `vm.vfs_cache_pressure` | `combo_restore` |
| Block I/O | `combo_io` | `scheduler` and `read_ahead_kb` on internal disks (zram/loop/dm skipped) | `combo_restore` |
| TCP buffers | `combo_network` | `net.core.rmem_max/wmem_max`, `tcp_rmem/wmem`, `tcp_fastopen`, `tcp_low_latency` | `combo_restore` |

Every value is written only if the node exists and is writable, and the original
value is recorded first in `config/combo_state.tsv`. Turning Combo off, upgrading
or uninstalling restores those originals. Runs are logged to `logs/combo.log`
with `OK`, `SKIP`, `FAIL` and `RESTORE` lines.

Combo deliberately does **not** write CPU/GPU clocks, governors, thermal limits,
vendor scheduler nodes (FPSGO/Mali), or GPU drivers. If an interface is missing,
it is skipped and reported instead of faked.

## Telemetry (no safe in-process lever)

GPU clocks, thermal limits, touch sampling hardware, display pacing and network
routing are owned by the platform/kernel, not by an app-UID process. Those are
observed and reported truthfully; the module does not fake them.

- **Engine detection** — `/proc/self/maps` validation for Unity Mono, Unity
  IL2CPP, Unreal, Godot, Cocos2d-x and native SDL/FMOD/OpenAL games.
- **GPU** — Vulkan/OpenGL ES detection, render-thread CPU duty, optional vendor
  busy counters. Render threads are scheduled by the CPU engine; no clocks or
  drivers are touched.
- **Memory** — RSS/VM/native heap/meminfo/pressure plus the allocator decay
  tweak where the Android version supports it. It never kills processes, trims
  game heaps, or touches a GC.
- **Frame pacing** — official `AChoreographer` vsync/jitter/refresh-rate
  observation driving adaptive scheduling. No render hook, no fake FPS.
- **Input** — engine-thread timer slack plus main-thread stall/latency estimate.
  Timer slack is per-thread, so it does not alter game threads; hardware touch
  sampling rate is never changed.
- **Thermal** — official `AThermal` status (API 30+) with sysfs fallback.
  Protection is never disabled; relief happens in the scheduler.
- **Network** — real socket tuning plus read-only procfs counters. No VPN,
  firewall, routing, packet or ping modification.

- **Eight profiles** — BALANCED, PERFORMANCE, GAMING, BATTERY SAVER,
  `iOS 18 PRO MAX`, `XIAOMI 18 PRO MAX`, `RED MAGIC 12 PRO` and `POCO F9 ULTRA`,
  with optional per-game overrides.

## Per-game presets

Version 1.0.8 adds a **Per-Game Profiles** panel in the WebUI. Enter an Android
package name, choose one of the eight profiles, and save. The mapping is written
to `per_game_profiles` in `config/config.json` and overrides the global profile
only for that package. Removing a chip deletes the override.

The four new names are conservative scheduler presets, not hardware emulation.
They use only the existing in-process levers: main/render/worker `nice`, affinity
widening, sample interval and thermal downgrade policy. They never force clocks,
change thermal limits, alter touch-sampling hardware, or claim iOS support.
`iOS 18 PRO MAX` is a label preset; running iOS is `NOT SUPPORTED` because this
module requires Android with Magisk/Zygisk.

Status lines in logcat use `OK`, `NOT SUPPORTED`, `SKIPPED`, and `FAILED`.

## Safety boundaries

The module does **not**:

- modify game memory, files, logic, anti-cheat, or graphics APIs;
- hook JNI/PLT functions or replace vendor libraries;
- disable thermal protection or force GPU/CPU clocks;
- promise artificial FPS, ping, or touch-sampling-rate increases;
- terminate Android system processes or change system services;
- install hidden or irreversible boot scripts. The optional Combo layer runs
  from `service.sh` only when enabled, logs every change and restores the
  original values on disable/uninstall.

If a feature cannot be changed safely, it reports `NOT SUPPORTED` and explains why.

## Installation

1. Install Magisk with Zygisk enabled, then reboot.
2. Flash `GAMING-TWEAK-v1.0.12.zip` in Magisk.
3. Reboot and start a game. The first launch auto-adds a confirmed game.
4. Watch logs: `adb logcat -s GamingTweak`
5. Optional: open the WebUI and enable **Combo Mode**, then reboot. Without it
   the module runs exactly like the Zygisk-only build.

The installer validates root/Magisk environment, Zygisk state, ARM64-v8a,
API 29+, the native library, and preserves your config across upgrades.

## Magisk Update Notification

`module.prop` includes:

```prop
updateJson=https://raw.githubusercontent.com/Hafiezanarman/GAMING-TWEAK-v1.0.0/main/update.json
```

The repo must host `update.json` and `CHANGELOG.md` on the `main` branch, and
the GitHub release must contain the ZIP referenced by `zipUrl`. Update
`version`, `versionCode`, `zipUrl`, and changelog for each new release.

## Configuration

Files are installed in the module directory:

- `config/config.json` — global switches (`auto_add_games` and
  `show_active_notification` included), selected
  profile, log level, per-game profile overrides.
- `config/profiles.json` — the eight profile definitions.
- `config/whitelist.txt` — extra game packages.
- `config/blacklist.txt` — packages to skip.
- `config/auto_games.txt` — packages added automatically after engine detection.
- `config/manual_games.txt` — packages added from the WebUI manual input.

Malformed JSON never crashes a game: the native parser validates depth, size,
types, and value ranges, then falls back to built-in safe defaults.

## Building

Requirements: Android NDK r25c (or compatible), CMake 3.18+ for the CMake route,
and `zip`.

```sh
cd GAMING-TWEAK
./build.sh /path/to/android-ndk-r25c
```

The script produces `zygisk/arm64-v8a.so` and
`../GAMING-TWEAK-v1.0.12.zip`, then verifies ELF architecture and the exported
`zygisk_module_entry` symbol. On conventional x86_64 hosts it uses the NDK
clang wrapper; on ARM64 hosts it uses the system clang with the official NDK
sysroot and static NDK runtime libraries.

All native code is unified in `native/engine_performance.cpp`; build scripts no
longer glob multiple `.cpp` files. Public declarations stay in `include/`.

CMake alternative:

```sh
cmake -S jni -B build \
  -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-29
cmake --build build
```

## WebUI

`webroot/` provides a premium dark-purple glass interface (HTML/CSS/JS) with a
more realistic material treatment: layered shadows, bevel highlights, subtle
surface noise, tactile switches/sliders, pointer-following glass reflections and
an ambient aurora background. It includes a quick-navigation rail, grouped engine
controls, iconized feature matrix, selectable profile cards, a per-game profile
editor, a Combo Layer panel (master switch, per-group switches and live status)
and a windowed JSON viewer. Navigation highlights the active section while
scrolling.
It edits `config.json` and the manual game list through supported module WebUI
shells (KernelSU/APatch `exec` API). In plain browser previews it falls back to
local preview/copy mode.

## Project layout

```
GAMING-TWEAK/
├── module.prop, customize.sh, uninstall.sh, service.sh, build.sh
├── common/combo.sh    # optional Combo shell layer (reversible)
├── config/            # config.json, profiles.json, whitelist.txt, blacklist.txt, auto_games.txt, manual_games.txt
├── webroot/           # premium dark-purple glass WebUI
├── zygisk/arm64-v8a.so
├── native/            # single unified engine_performance.cpp source
├── include/           # public headers + official zygisk.hpp
├── jni/CMakeLists.txt
├── META-INF/com/google/android/
├── README.md, TESTING.md, LICENSE
```

## Limitations

Real-device compatibility and performance have **not** been verified in this
build environment. See `TESTING.md` for executed tests and the pending device
checklist. Do not claim device compatibility until those tests pass on your own
rooted ARM64 Android 10–17 device.

---

**GAMING TWEAK — Powered by CJ7 — Zygisk Native Gaming Engine.**
