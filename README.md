# GAMING TWEAK

**Powered by CJ7**  
**Zygisk Native Gaming Engine**  
Version 1.0.1 · Module ID `gaming_tweak` · ARM64-v8a · Android 10–17 (API 29+)

GAMING TWEAK is a Zygisk native gaming module that applies real in-process
tweaks and keeps telemetry only where the Android sandbox offers no safe lever.
All game-process logic is implemented in a native Zygisk library; there are no
`service.sh`, `post-fs-data.sh`, boot scripts, sysfs writes, game memory edits,
or runtime hooks.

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
| Adaptive thermal relief | post-specialize | relaxes thread priorities and doubles the sampling interval when hot |
| Frame/input adaptation | post-specialize | jitter and main-thread stalls widen the worker gap |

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

- **Four profiles** — BALANCED, PERFORMANCE, GAMING, BATTERY SAVER, with optional
  per-game overrides.

Status lines in logcat use `OK`, `NOT SUPPORTED`, `SKIPPED`, and `FAILED`.

## Safety boundaries

The module does **not**:

- modify game memory, files, logic, anti-cheat, or graphics APIs;
- hook JNI/PLT functions or replace vendor libraries;
- disable thermal protection or force GPU/CPU clocks;
- promise artificial FPS, ping, or touch-sampling-rate increases;
- terminate Android system processes or change system services;
- install boot scripts or shell-based tweak engines.

If a feature cannot be changed safely, it reports `NOT SUPPORTED` and explains why.

## Installation

1. Install Magisk with Zygisk enabled, then reboot.
2. Flash `GAMING-TWEAK-v1.0.1.zip` in Magisk.
3. Reboot and start a game.
4. Watch logs: `adb logcat -s GamingTweak`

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

- `config/config.json` — global switches, selected profile, log level,
  per-game profile overrides.
- `config/profiles.json` — the four profile definitions.
- `config/whitelist.txt` — extra game packages.
- `config/blacklist.txt` — packages to skip.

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
`../GAMING-TWEAK-v1.0.1.zip`, then verifies ELF architecture and the exported
`zygisk_module_entry` symbol. On conventional x86_64 hosts it uses the NDK
clang wrapper; on ARM64 hosts it uses the system clang with the official NDK
sysroot and static NDK runtime libraries.

CMake alternative:

```sh
cmake -S jni -B build \
  -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-29
cmake --build build
```

## WebUI

`webroot/` provides a dark purple neon glass interface (HTML/CSS/JS) for viewing
and editing `config.json` through supported module WebUI shells (KernelSU/APatch
`exec` API). In plain browser previews it falls back to local preview/copy mode.

## Project layout

```
GAMING-TWEAK/
├── module.prop, customize.sh, uninstall.sh, build.sh
├── config/            # config.json, profiles.json, whitelist.txt, blacklist.txt
├── webroot/           # dark purple neon glass WebUI
├── zygisk/arm64-v8a.so
├── native/            # 17 required C++ sources + common.cpp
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
