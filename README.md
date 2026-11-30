# GAMING TWEAK

**Powered by CJ7**  
**Zygisk Native Gaming Engine**  
Version 1.0.0 · Module ID `gaming_tweak` · ARM64-v8a · Android 10–17 (API 29+)

GAMING TWEAK is a universal, monitoring-first Magisk module. All game-process
logic is implemented in a native Zygisk library; there are no `service.sh`,
`post-fs-data.sh`, boot scripts, sysfs tweaks, game memory edits, or runtime hooks.

## What it does

- **Selective Zygisk initialization** — `system_server`, child zygote processes,
  blacklisted packages and non-game candidates are skipped. Duplicate
  initialization in one process is prevented.
- **Universal engine detection** — inspects `/proc/self/maps` for loaded
  libraries and validates multiple indicators before enabling any engine:
  Unity Mono, Unity IL2CPP, Unreal, Godot, Cocos2d-x, native SDL/FMOD/OpenAL
  games, and other compatible native engines.
- **CPU engine** — monitors process/thread load and applies only modest `nice`
  changes to identified main/render/worker threads. Affinity handling can only
  *broaden* a game thread back to the process CPU mask, never restrict it.
- **GPU engine** — detects Vulkan/OpenGL ES usage, observes render-thread CPU
  duty and optionally reads vendor busy counters if the app sandbox permits it.
  No clocks or drivers are touched.
- **Memory engine** — tracks RSS/VM/native heap/meminfo/pressure and logs
  growth trends. It never kills processes, trims game heaps, or touches a GC.
- **Frame pacing** — uses the official `AChoreographer` NDK API to observe vsync
  cadence, jitter, stutter events, and display refresh rate (60/90/120 Hz and
  other supported values). No render-loop hook and no fake FPS claims.
- **Input responsiveness** — estimates main-thread stall/latency from thread
  state and frame pacing. Hardware touch sampling rate is never changed.
- **Thermal guard** — uses official `AThermal` status (API 30+) with a sysfs
  fallback, and reduces scheduling aggressiveness at MODERATE heat. Thermal
  protection is never disabled.
- **Network diagnostics** — read-only procfs connection counters. No VPN,
  firewall, routing, packet or ping modification.
- **Four profiles** — BALANCED, PERFORMANCE, GAMING, BATTERY SAVER, with optional
  per-game overrides.

Status lines in logcat use `OK`, `NOT SUPPORTED`, `SKIPPED`, and `FAILED`.

## Safety boundaries

The module does **not**:

- modify game memory, files, logic, anti-cheat, or graphics APIs;
- hook JNI/PLT functions or replace vendor libraries;
- disable thermal protection or force clocks;
- promise artificial FPS, ping, or touch-sampling-rate increases;
- terminate Android system processes or change system services;
- install boot scripts or shell-based tweak engines.

If a feature cannot be observed safely, it reports `NOT SUPPORTED` and is skipped.

## Installation

1. Install Magisk with Zygisk enabled, then reboot.
2. Flash `GAMING-TWEAK-v1.0.0.zip` in Magisk.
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
`../GAMING-TWEAK-v1.0.0.zip`, then verifies ELF architecture and the exported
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
