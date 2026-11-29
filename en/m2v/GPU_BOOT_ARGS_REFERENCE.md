# `sheng` GPU and Display Boot-Args Reference

> **Language**: [简体中文](../../m2v/GPU_BOOT_ARGS_REFERENCE.md) | English

This document lists graphics, display, and memory boot arguments exposed by `AdrenoMetal`, `Adreno740`, `GopFramebuffer`, and `DarwinBoot`. Every optimization enabled by default retains a `=0` fallback toggle for fault isolation and same-binary A/B testing.

## 1. Passing Arguments

Pass space-separated flags via kernel `boot-args`. Example:

```text
gpu-dcvs-min=8 m2v-inline=0 tu-autotune=0
```

## 2. `AdrenoMetal` / `metal2vulkan` / Turnip Arguments

Parsed by `AdrenoMetal/NativeAdrenoMetalPlugin.mm` and translated into environment variables:

| Boot-Arg | Default | Environment Variable | Effect |
| --- | --- | --- | --- |
| `m2v-dyn-fb=0` | Enabled | `METAL2VULKAN_DYN_FEEDBACK_LOOP=0` | Disable dynamic feedback loop and fall back to static feedback bits |
| `m2v-fe-dedup=0` | Enabled | `METAL2VULKAN_FE_DEDUP=0` | Disable frontend/runtime render-state deduplication |
| `m2v-pass-fusion=0` | Enabled | Unset `METAL2VULKAN_PASS_FUSION` | Disable safe adjacent render-encoder fusion within the same CB |
| `m2v-fb-inpass=0` | Enabled | Unset `METAL2VULKAN_FB_INPASS` | Disable in-pass `BY_REGION` feedback barrier and lazy pass start |
| `m2v-surface-use-cmdbuf=0` | Enabled | `METAL2VULKAN_SURFACE_USE_CMDBUF=0` | Revert render-server IOSurface use-count to texture lifetime (for C2 isolation) |
| `m2v-inline=0` / `m2v-inline-encode=0` | Enabled | Unset `METAL2VULKAN_INLINE_ENCODE` | Disable caller-thread inline encoding and restore dedicated encoder thread |
| `m2v-lazy-staging=0` | Enabled | Unset `METAL2VULKAN_LAZY_STAGING` | Disable lazy staging-memory allocation |
| `m2v-trim-reserves=0` | Enabled | Unset `METAL2VULKAN_TRIM_RESERVES` | Disable idle reserve / `PlaceBlock` memory trimming |
| `m2v-dontcare-store=0` | Enabled | `METAL2VULKAN_DONTCARE_STORE=0` | Disable `DONT_CARE` final-store elision |
| `m2v-over-directional=0` | Enabled | `METAL2VULKAN_OVER_DIRECTIONAL=0` | Disable directional copy skip on `Over` shadow textures |
| `m2v-over-seed-skip=0` | Enabled | `METAL2VULKAN_OVER_SEED_SKIP=0` | Disable `IOSurfaceGetSeed` + `SurfaceGenTable` upload skip |
| `m2v-mac-family=0` | Enabled | `METAL2VULKAN_MAC_FAMILY=0` | Disable Mac GPU family capability advertisement |
| `m2v-wait-sched-surface=0` | Enabled | `METAL2VULKAN_WAIT_SCHED_SURFACE=0` | Disable surface submission wait-for-scheduled sync |
| `m2v-msaa=1` | Disabled | `NATIVE_METAL_SINGLE_SAMPLE=0` | Enable multisampling (single-sample by default) |
| `m2v-honest-samples=1` | Disabled | `METAL2VULKAN_HONEST_SAMPLES=1` | Report only actually supported sample counts |
| `tu-bo-cache-trim=0` | Enabled | Unset `TU_DARWIN_BO_CACHE_IDLE_TRIM` | Disable Turnip large-BO dedup caching and idle eviction |
| `tu-linear-exact-h=0` | Enabled | `TU_EXPLICIT_LINEAR_EXACT_HEIGHT=0` | Disable exact-height layout for sampled linear textures (`OPT-C`) |
| `tu-rt-h=0` / `tu-linear-exact-h-rt=0` | Enabled | Unset `TU_EXPLICIT_LINEAR_EXACT_HEIGHT_RT` | Disable exact-height layout for `COLOR_ATTACHMENT` linear targets |
| `tu-autotune=0..4` | `profiled` | `TU_AUTOTUNE_ALGO` / `TU_AUTOTUNE_FLAGS` | `0` reverts to `bandwidth`; `2` = `profiled+tune_small`; `3` = `bandwidth+big_gmem`; `4` = `prefer_gmem` |
| `tu-cb=0` | Enabled | `tu_allow_concurrent_binning=false` | Disable A7xx concurrent binning |
| `tu-fbc=0` | Enabled | `tu_enable_fast_border_color_for_undefined_formats=false` | Disable hardware fast border color |

## 3. `Adreno740` Kernel Driver Arguments

| Boot-Arg | Default | Effect |
| --- | --- | --- |
| `gpu-maint-scoped=0` | `1` (enabled) | Disable manifest-scoped cache maintenance (fall back to full table) |
| `gpu-maint-all=1` | `0` (disabled) | Force full-table cache maintenance, also disabling `gpu-maint-scoped` and `gpu-impw-seed-skip` |
| `gpu-impw-seed-skip=0..2` | `1` | Control CPU cache-flush skip policy for imported surfaces (`0` off, `1`/`2` on) |
| `gpu-status-page=0` | Enabled | Disable read-only shared fence/status page (fall back to `GetStatus` traps) |
| `gpu-fence-wake=0` | Enabled | Disable hardware-IRQ-driven fence wakeup |
| `gpu-pool=0` | `1` (enabled) | Disable kernel memory-pool reuse |
| `gpu-dcvs-min=N` | Board default | Set minimum GPU OPP index; on SM8550-AB, `gpu-dcvs-min=8` corresponds to `680 MHz` |

## 4. `GopFramebuffer` and `DarwinBoot` Arguments

| Boot-Arg | Default | Effect |
| --- | --- | --- |
| `vsync=N` | `60` (board may set `120`) | Set panel refresh rate in Hz (valid range `1..240`) |
| `gop-vsync-pll=0` | `1` (enabled) | Disable VSync PLL lock |
| `gop-latch-2stage=0` | `1` (enabled) | Disable 2-stage PLL `latchTimer` |
| `gop-timed-present=1` | `0` (disabled) | Enable timestamped presentation |
| `legacy-swap-time=0` | `1` (enabled) | Disable `kLegacySwapInfoTime` reporting |
| `legacy-frame-info=0` | `1` (enabled) | Disable `FrameInfo` callback reporting |
| `early-retire=0` | `1` (enabled) | Disable early-retire path |
| `payload-disk-outside=0` | Enabled | Prevent `DarwinBoot` from relocating `DARWIN_INPUT_PAYLOAD_DISK` outside the low window |

## 5. Observation and Diagnostic Arguments

Disabled by default; use only for profiling or fault reproduction:

| Boot-Arg | Effect |
| --- | --- |
| `phase1-obs=1` | Enable lightweight observation rings (`GopFramebuffer` and `AdrenoMetal`) |
| `phase1-stamps=1` | Collect short-duration GPU timestamps alongside `phase1-obs=1` |
| `phase1-sh=1` | Capture cold-start shader compilation corpus alongside `phase1-obs=1` |
| `phase1-im-detail=1` | Log `IC3` shadow-copy details for copies `>256 KiB` |
| `m2v-cpu-prof=1` | Enable per-frame CPU recording breakdown profiling |
| `diag=1` / `gpu-trace=1` | Enable full diagnostics and tracing (adds overhead; do not use for formal FPS benchmarks) |
