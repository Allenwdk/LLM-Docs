# `sheng` GPU Optimization and Fix Progress Tracker

> **Language**: [简体中文](../../m2v/TODO_TRACKER.md) | English

- **Last Updated**: 2026-11-29
- **Hardware Safety Limit**: Use only RAM `fastboot boot` and read-only TWRP `dd` on `sheng`; flashing or erasing UFS is strictly prohibited
- **Test Conditions**: Visual verification uses native CDC serial captures taken outside timed windows; frame rate is measured from `GopFramebuffer` `CTL_FLUSH` display-confirmed distinct-content full-window FPS plus P50/P95/P99; stale windows and `Saved Application State` are cleared before/after runs; GPU clock is locked to `680 MHz` via `gpu-dcvs-min=8`

## Phase 1: Core GPU Performance Optimization

- [x] **M1 (P0 Baseline & Observation)**: Realigned onto clean upstream `main`, ported Phase 1 observation and `OBS-5` scenarios, completed redundant-path audit and pure `phase1-obs=1` A/A baseline
- [x] **M2 (`OPT-B1` Dynamic Feedback Loop)**: Implemented `VK_EXT_attachment_feedback_loop_dynamic_state` and Turnip `tu_renderpass_begin` reset fix; passed 6-round interleaved A/B and CDC visual verification
- [x] **M3 (`OBS-3` / `INV-IM` / `OBS-SH`)**: Implemented Method 19 submit access manifest (`[obs3 ws]` `100%`), identified `ImageMemory` root cause (`RangeHeight4Pad` accounted for `100%`), sampled 3 cold-start shader paths and deferred `OPT-P2`
- [x] **M4.1–M4.5 (P2 Optimizations & C2 Fix)**: Verified `OPT-A1`, `OPT-PF` Part A, `OPT-C`, `OPT-FE` Tier 1, `m2v-surface-use-cmdbuf=1` (resolved C2 3-frame deadlock), `OPT-FB-INPASS`, and `tu-autotune` on hardware
- [x] **M4.6–M4.7 (CPU Recording & Direct-Scanout Optimization)**: Verified `OPT-E1`, `m2v-cpu-prof=1`, `HandoffQueue` / `UseMemo` / `PlanNative`, `IOSurfaceGetSeed` `Pitch` upload skip, `Adreno740` preemption aging, and `gop-vsync-pll=1` on hardware
- [x] **M4.8–M5.2 (Unified Optimization Package)**: Verified 3-stage direct-scanout pipeline, `NativeScanReturn`, fence IRQ, `3D-0` `bindfs`, `P0-B1`, `R2-1`/`R3-1`, Mesa `os_misc.c` fix, Dawn Metal selectors, and `NativeSnapshotPin` in hardware regression (see [M2V_GPU_REPORT_2026-11-29.md](M2V_GPU_REPORT_2026-11-29.md))

## Phase 2: Targeted Fixes

- [x] **M5 (System Settings Icon Foregrounds)**: Fixed `UniXNU#325` icon-cache cleanup permission denial; passed 4 sets of `3048×2032` CDC visual captures
- [x] **M6.0–M6.4 (Memory Reclamation & Wired Reduction)**: `uefi-sheng` + `DarwinBoot` raised `hw.memsize` to `7.198 GiB`; `m2v-lazy-staging=1` + `m2v-trim-reserves=1` + `tu-bo-cache-trim=1` reduced system-wide Wired from `4.11 GiB` to `1.72–2.39 GiB` (`0` swap)
- [x] **M7 (App Rendering & Zero-Copy)**: Verified Flutter (`LocalSend` 1.19.0), Safari 27.3, Chrome 158 (default flags, `testufo.com` direct scanout `118.01 fps` / `bin0 = 91.77%` / HUD `120 fps READY*`), and Krita 5.3.5 on hardware; completed stage-by-stage zero-copy verification; documented closed-source `AppleMetalOpenGLRenderer` SPI boundary for Krita 6.0.5 beta
- [x] **M8 (`Macintosh` Dynamic Wallpaper)**: After `3D-0` + `NativeSnapshotPin`, 4 consecutive 60 fps hardware CDC captures showed zero black bands, zero tearing, and `ovl=0`

## Phase 3: Wrap-Up, Upstream Merge, and Pending Verification

- [x] **M9.1–M9.2 (Regression & Audit)**: Passed `m52-final` pure-observation regression; completed 7-repo source audit ([GPU_SOURCE_AUDIT_2026-11-29.md](GPU_SOURCE_AUDIT_2026-11-29.md)) and consolidated report ([M2V_GPU_REPORT_2026-11-29.md](M2V_GPU_REPORT_2026-11-29.md))
- [x] **M9.3 (Post-`m52` Increments & 7-Repo Upstream Merge)**: Merged PCQQ ANGLE sync fix + M6.5 patch `0014` (`AdrenoMetal#78`), `GopFramebuffer@2b9c953` `gSnapshotLock` (`GopFramebuffer#13`), `UniXNU-sheng` `porting.toml` (`UniXNU-sheng#159`), plus `Adreno740#32`, `DarwinBoot#7`, `uefi-sheng#9`, and `UniXNU#332`; passed 3-SDK compilation, Rust/ObjC++/C++20 unit tests, and `porting-record` CI (see [GPU_DEVELOPMENT_GUIDE.md](GPU_DEVELOPMENT_GUIDE.md) and [GPU_BOOT_ARGS_REFERENCE.md](GPU_BOOT_ARGS_REFERENCE.md))
- [ ] **M9.4 (Pending: Post-Merge Full-Package Hardware Regression)**: Build a `sheng` RAM-boot image from merged `origin/main` and verify on hardware: (1) PCQQ hardware GPU rendering and CDC capture; (2) M6.5 on-device `vm_stat` / descriptor pool memory usage; (3) `GopFramebuffer@96c18349` CDC snapshot-lock regression
