# Changelog

## v1.0.13 (10013)
- Rebuilt the ARM64-v8a Zygisk native library from source.
- Updated module metadata, WebUI version labels, update URL, and flashable ZIP
  references for v1.0.13.
- Preserved the existing Zygisk and optional Combo Mode behavior.

## v1.0.12 (10012)
- Added optional **Combo Mode**: the native Zygisk engine plus a reversible
  global shell layer applied from `service.sh`.
- Combo shell can tune VM writeback (`dirty_*`, `vfs_cache_pressure`), block I/O
  (`scheduler`, `read_ahead_kb` on internal disks) and TCP buffers/fastopen.
  It never touches CPU/GPU clocks, governors, thermal limits, vendor scheduler
  nodes, GPU drivers or game memory.
- Every changed value is recorded in `config/combo_state.tsv` and restored when
  Combo Mode is turned off or the module is uninstalled.
- Added a WebUI **Combo Layer** panel with a master switch, per-group switches
  and a live status readout. Combo Mode is **OFF by default**.
- Rebuilt the Zygisk native library and repackaged the flashable ZIP.

## v1.0.11 (10011)
- Added installed-app picker in WebUI for adding apps/games to the manual list.
- Updated module metadata and WebUI version to v1.0.11.

## v1.0.10 (10010)
- Added a **Platform Interfaces** WebUI panel and native status reporting for
  FPSGO, Game Preload, Governor Settings, Scheduler Tuning, SurfaceFlinger
  latency and GPU Mali scheduling.
- Added `scheduler_tuning`, a safe switch that gates worker nice,
  broaden-only affinity and I/O priority while leaving the pre-specialize launch
  priority intact.
- Added `game_preload`, an advisory `madvise(MADV_WILLNEED)` pass over
  already-mapped executable engine libraries. It never writes game memory and
  reports `OK`, `SKIPPED` or `NOT SUPPORTED` truthfully.
- FPSGO, governor writes, SurfaceFlinger latency control and Mali scheduler
  control remain `NOT SUPPORTED`: nodes are detected/read-only and never written.
- Updated release metadata for v1.0.10.

## v1.0.9 (10009)
- Refined the WebUI into a more realistic glass control surface: layered bevel
  highlights, deeper shadows, subtle scanline/noise texture, reflective stat and
  profile cards, tactile switches/sliders, custom select chevrons and a softer
  ambient aurora.
- Added pointer-following light reflections on panels, stats and profile cards.
  This is presentation-only; every control ID, data key and config behavior is
  unchanged.
- Updated release metadata for v1.0.9.

## v1.0.8 (10008)
- Added four per-game profile presets: `iOS 18 PRO MAX`, `XIAOMI 18 PRO MAX`,
  `RED MAGIC 12 PRO` and `POCO F9 ULTRA`.
- Added a WebUI **Per-Game Profiles** panel to map an Android package to any
  profile, including the four new presets. Entries are saved to
  `per_game_profiles` in `config.json` and can be removed from the panel.
- The new presets only tune the existing safe in-process scheduler, sampling and
  affinity levers. They do not emulate iOS and do not touch device-specific
  clocks, thermal limits or touch-sampling hardware. `iOS 18 PRO MAX` is a label
  only; iOS runtime support is `NOT SUPPORTED`.
- Profile cards, the global profile selector and the native parser now recognize
  all eight profiles; malformed or unknown profile config still falls back to
  safe BALANCED defaults.
- Updated release metadata for v1.0.8.

## v1.0.7 (10007)
- Redesigned the WebUI with a premium dark-purple glass interface: ambient
  aurora background, fixed quick-navigation rail, structured hero stats,
  pipeline strip, grouped controls, richer profile cards, iconized feature
  matrix and a windowed JSON viewer.
- Added scroll-spy navigation that highlights the active section.
- All existing controls, IDs and behavior are preserved; only presentation and
  navigation changed.
- Updated release metadata for v1.0.7.

## v1.0.6 (10006)
- Added manual game registration in WebUI. Enter a package name and tap
  **Tambah Manual**; entries are saved to `config/manual_games.txt` in both
  module and saved-config locations.
- Manual entries are merged into the whitelist by the native engine and shown
  together with auto-detected games. Manual chips have a `×` button to remove
  them.
- Package names are validated in the UI and in the shell writer; injection is
  avoided by base64-encoding the value before writing.
- Existing tweak behavior, safety boundary and config keys are unchanged.
- Updated release metadata for v1.0.6.

## v1.0.5 (10005)
- Consolidated every native implementation from `native/` into a single
  translation unit, `native/engine_performance.cpp`.
- `build.sh` and `jni/CMakeLists.txt` now compile only that unified source;
  the old per-topic `.cpp` files were removed. Headers remain in `include/`.
- No behavior, safety boundary, config key or WebUI control changed.
- Updated release metadata for v1.0.5.

## v1.0.4 (10004)
- Added a one-shot Android notification when a confirmed game starts and the
  native in-process tweaks are armed. It shows package, engine and profile.
- Added `show_active_notification` config switch and the WebUI control
  **Notifikasi Tweak Aktif**.
- The notification bridge uses public Android APIs from a short native thread;
  no game hooks, memory edits, shell scripts or notification-policy changes.
  Android 13+ permission denial is reported as `SKIPPED`, and a missing public
  context bridge is reported as `NOT SUPPORTED`.
- Updated release metadata for v1.0.4.

## v1.0.3 (10003)
- Added automatic game registration: the native pre-specialize hook recognises
  installed games by conservative package hints or read-only APK engine markers
  and saves them once to `config/auto_games.txt`.
- Auto-added packages are merged into the effective whitelist, so launch
  priority applies on the first launch; `/proc/self/maps` still gates in-game
  tweaks after specialization.
- Added the `auto_add_games` config switch and a WebUI panel that lists saved
  packages.
- Updated release metadata for v1.0.3. No game memory, hook, boot script or
  driver/thermal boundary changed.

## v1.0.2 (10002)
- Added Unreal `TaskGraph` and Unity job-queue worker thread names to the
  deprioritization matcher.
- Rebuilt and republished the module so the v1.0.1 installation can detect a
  newer `versionCode` through the Magisk update channel.
- Release metadata and changelog URLs refreshed; no safety boundary changed.

## v1.0.1 (10001)
- Fixed worker deprioritization: the engine now only raises nice, the direction an
  app UID is allowed to change, and no longer undoes the pre-specialize negative
  nice inherited by game threads.
- Pinned the resolved per-game profile so CPU, memory and other engines agree.
- Corrected allocator behavior and reporting: `M_DECAY_TIME=0` for BATTERY SAVER,
  retention `-1` on Android 15+, and `SKIPPED` on older Android instead of
  claiming a change.
- Moved timer slack to the native engine thread and labeled it accurately; game
  threads and hardware touch sampling are unchanged.
- Network status now reports `SKIPPED` when no socket exists yet, and the
  `/proc/self/net/dev` field bounds check was corrected.
- WebUI saves config to both the module directory and the saved config path.
- README, TESTING and status text now separate active tweaks from telemetry.

## v1.0.0 (10000)
- Initial release of GAMING TWEAK (Zygisk native module).
- ARM64-v8a, Android 10-17 target, Magisk installer.
- Real tweaks: pre-specialize launch nice + process-wide oom hint, worker nice,
  broaden-only affinity, IOPRIO_BE, engine-thread timer slack,
  TCP_NODELAY/QUICKACK/socket buffers, and bionic allocator decay where
  supported.
- Telemetry engines for game/engine detection, GPU, memory, frame pacing,
  input stalls, thermal status and network counters.
- Thermal and frame/input adaptation change scheduling pressure and sampling
  cadence only; platform thermal protection, clocks and touch sampling are never
  modified.
- Four profiles, whitelist/blacklist, config validation with safe defaults.
- Dark purple neon glass WebUI in `webroot/`.
- Magisk in-app update metadata via `update.json`.
