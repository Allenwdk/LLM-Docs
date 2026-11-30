# `m2v` Pipeline High-ROI Incremental Native-ization Roadmap (N0–N4)

> **Language**: [简体中文](../../m2v/NATIVE_HOTPATH_ROADMAP.md) | English

This document defines the incremental native-ization roadmap for the **`AdrenoMetal → metal2vulkan → Turnip (mesa-work) → Adreno740 → GopFramebuffer`** mainline on `sheng` (Xiaomi Pad 6S Pro, SM8550-AB, Adreno 740, `3048×2032 @ 120 Hz`, macOS 27.3 `26C5035r`).

- **Scope Boundary**: Do not modify the standalone `NativeAdrenoMetalV2` repository. Avoid a from-scratch full rewrite; selectively replace only the highest-ROI, cleanly bounded hot paths with direct native execution.
- **Current Status**: `Planned / Pending`; `Build: Not verified`, `Unit tests: Not verified`, `Hardware: Not verified` (`Evidence type: 46-minute hardware baseline telemetry + architectural design`).
- **Hardware Safety Limit**: Use only RAM `fastboot boot` and read-only TWRP `dd` on `sheng`; flashing or erasing UFS is strictly prohibited.

## 1. Baseline Hotspots and Metric Caveats

The hotspots below come from a 46-minute mixed-workload hardware diagnostic capture (desktop interaction, Stage Manager, Chrome; snapshot `dbg-main-2dbb8de852` / `latest.txt`). They guide prioritization and are **not guaranteed speedup predictions**:

| Dimension | 46-Minute Hardware Observation | Caveats and Engineering Implication |
| --- | --- | --- |
| **WindowServer Draw Profile** | `44,390` CBs, `1,202,149` render passes, `3,420,732` draws, `1,980` compute encoders, only `12` blit encoders; top 5 `DF` signatures are all `BGRA8Unorm (p80) <- BGRA8Unorm (s80)` 2D draws (`2,265,442` draws = `66.2%`) | Blit/copy volume is negligible and must not be the first strike; matching `p80/s80` format/blend does not imply identical shaders or resource layouts, so a single hardcoded 2D compositor is not viable |
| **CPU Encoding vs. GPU Execution** | `H frame-gpu` finishes `<8 ms` on `88.4%` of frames (`commit-to-complete` mean `3.93 ms`), but `[gpu jobs] >8ms=2195, >16ms=89, longest=123ms` (some slow frames have only `15–28 KiB` IBs); `H frame-enc` spends `4–16+ ms` on `33.1%` (`14,674`) of frames, `J scheduled wait` totals `13.37 s`, `RT2 submit` totals `7.40 s` | The hot path pays a **4-layer serialization/state-machine tax**: `NativeBridgeMetalFrontend.mm` (`EncodeBatch`/`gEncodeThread`) → per-call `nmb_*` FFI (`NativeMetalObjects.h/.rs`) → `m2v` render log + lowering thread → per-call `vkCmd*` / `VkDescriptorSet` → Turnip state machine → PM4 |
| **SYSMEM Share** | `RM gmem 10,468` vs. `sys auto 1,042,533` + `other 263,485` (`99.2%` SYSMEM) | In `tu_cmd_buffer.cc` `use_sysmem_rendering()`, `sys auto` hits `select(10)` (autotuner prefers SYSMEM for few-draw passes) and `other` hits `select(3)` (including `tu_pass_has_no_linear_height4_pad_attachment()` and feedback/non-fb barriers); `RM` area counters do not equal raw DRAM traffic, and forcing GMEM on tiny passes can regress GPU time |
| **BO / Mapping & Memory** | `[vm map]` `20,930` calls / `8.98 s`, `[vm unmap]` `20,479` calls / `11.64 s` (max `15.9 ms`); `[bo memory]` live `264 MiB` / peak `1,272 MiB`; `RT2 allocate` `13,516` calls / `15.67 s`; `[gpu pool]` inactive (`no range 3956`) | `20.6 s` is a 46-minute cumulative total, not proven per-frame stall time; reaching the idle Wired target (`~1.0–1.4 GiB`) requires splitting attribution across `m2v` blocks, Turnip BO cache, rings, import mappings, and kernel wired memory |
| **Shader Compilation** | Only `535` pipelines created in 46 minutes (`9.0 s` total, max `115 ms`, `translate 245`) | Affects cold start and first-load hitches rather than steady-state FPS; `AIR → NIR` is deferred behind hot-path execution work |
| **Presentation Sync** | `[mfb e1]` `q=37673`, `sw=83.2 s`, `gw=81.7 s`, `irq=26870`, `tfb=23272`; `[mfb lag]` positive lag `53.67%` | `[mfb lag]` is not directly equal to raw frame-drop rate; `sw/gw` and `irq/tfb` require per-frame correlated traces and must be investigated separately from BO work |

### Explicitly Deprioritized Directions

1. **No Blit/Copy native fast path as the first strike**: WindowServer issued only `12` blit encoders in 46 minutes.
2. **No hardcoded single 2D compositor keyed solely on `p80/s80`**: Format and blend parity do not guarantee identical shader or binding layouts.
3. **No near-term userspace doorbell / direct `wptr` submission**: `[submit us]` averages ~`97 us`, far smaller than encoding, pass fragmentation, and mapping costs, with much higher security/preemption/reset risk.
4. **No simultaneous shader compiler ABI rewrite in Phase 1**: Retain `m2v` `AIR → SPIR-V` and Turnip `SPIR-V → NIR → IR3` while focusing engineering effort on the per-frame hot path.

## 2. Target Architecture: Cold/Hot Split + Co-Located Native Executor

Instead of building a disconnected hardware driver stack in Rust/ObjC++, **co-locate the native executor inside our own Turnip Darwin library (`mesa-work` / `libvulkan_freedreno.dylib`)**, exposing `tu_darwin_metal_*` to consume the frontend's compact POD command stream while directly reusing `tu_bo`, GPU VAs, `fdl6_layout`, compiled IR3 shader variants, `a7xx` PM4 helpers, and `tu_knl_darwin.cc` Method 19 submit/recovery:

```text
Cold path (pipeline creation):
  Metal AIR ─→ m2v (AIR→SPIR-V) ─→ Turnip (SPIR-V→NIR→IR3 + persistent cache) ─→ tu_pipeline

Hot path (per-frame commands):
  AdrenoMetal ObjC++ (NativeBridgeMetalFrontend.mm compact POD stream + strong resource refs)
    ├─ [N1–N2 stages] ──→ Batched FFI (nmb_render_encode_batch) ─→ m2v dedup/fusion ─→ Turnip ─→ PM4
    └─ [N4 native]    ──→ Fully supported render passes ─→ Turnip Darwin native executor (tu_darwin_metal_*) ─→ Direct PM4
                         Unsupported features fall back on whole-CB / whole-pass boundaries to m2v/Vulkan

Shared foundation: single tu_bo / GPU VA / unified submit arbiter / fence / Method 19 manifest / SurfaceGenTable
```

### Five Non-Negotiable Engineering Contracts

1. **Unified Submission Arbiter (Ordering Invariant)**: Native submissions and `m2v`'s async lowering thread must enter `Adreno740` Method 19 through one queue submission arbiter so Metal `commit` order strictly matches kernel execution order and shares fences and cache visibility.
2. **Record-Time Metal Semantics & Whole-Unit Pre-Execution Fallback**: ObjC++ POD batches must copy `setBytes:` by value, snapshot dynamic state at each draw, retain all referenced resources on the CB until the final fence, and release deterministically on error/cancel. Any unsupported feature must trigger **whole-CB or whole-pass fallback before execution**; never execute half a pass natively and replay.
3. **Versioned `MetalPipelineLayout` (Swap Executor First, Binding ABI Later)**: IR3 resource access depends on translated set/binding indices, dynamic offsets, push constants, viewport Y-flip, and depth range. N4 v1 populates Turnip's expected internal descriptor layout directly into a persistently mapped descriptor ring (bypassing `VkDescriptorSet`/`VkDescriptorPool` object churn); bindless translator/IR3 ABI changes follow only after N4 stabilizes.
4. **GMEM and `no_linear_height4_pad` Safety Bounds**: Do not blindly remove the `no_linear_height4_pad` GMEM guard. First verify A740 load/store/clear/resolve access bounds on unpadded trailing rows and handle tail/bounded shadow safely. Always preserve final store and cross-process/display visibility for externally consumed IOSurfaces.
5. **Independent Rollback Switches**: Keep independent toggles rather than a single master switch:
   - Frontend batched recording & FFI (`m2v-cmd-batch=0/1`)
   - Turnip native 2D executor (`m2v-native-2d=0/1`)
   - Intra-CB pass fusion & GMEM policy (separate toggle)
   - BO reuse / stable GPU VA (separate toggle)
   - Presentation sync adjustments (separate toggle)
   - GPU fault/reset recovery must fall back cleanly to the existing `m2v/Turnip` path.

## 3. Top-4 High-ROI Incremental Native-ization Roadmap (N0 → N4)

Each milestone builds directly on the prior milestone's command stream and telemetry contracts with zero throwaway work and independent A/B verification.

### N0: Baseline Decomposition and Contract Freeze (No Execution Behavior Change)

- **Objective**: Establish per-frame/per-CB correlated traces and wired-memory attribution, and freeze shared N1–N4 contracts.
- **Code Locations**:
  - `AdrenoMetal/NativeBridgeMetalFrontend.mm`: Record per-CB command types, pass/draw counts, batchable hit rates, and fallback reasons.
  - `AdrenoMetal/bridge/`: Audit existing `0005-runtime-opt-fe-state-dedup.patch` coverage; freeze versioned POD batch format and pipeline reflection/binding schema.
  - `mesa-work/src/freedreno/vulkan/` and `Adreno740/`: Verify `tu_darwin_metal_*` extension boundary, Method 19 ordering, and fence contract.
- **Gate**: Correlated traces for window drag, Stage Manager, Control Center, and Chrome (per-CB draws, passes, CPU/GPU times, presentation) plus idle/desktop/Chrome wired breakdown (`m2v` blocks, Turnip BO cache, command/descriptor rings, import mappings, kernel wired).

### N1 (First Strike): Frontend POD Command Batching + Batched FFI + State Deduplication

- **Objective**: Cut per-draw ObjC++ closure dispatch, per-call `nmb_*` FFI overhead, and redundant state binds across 3.42M draws without altering the hardware renderer, establishing the shared POD stream for N2/N4.
- **Layers Bypassed**: Per-call ObjC++ closure dispatch and per-call ObjC++ → Rust FFI.
- **Layers Retained**: `m2v` runtime, Vulkan command recording, descriptors, and Turnip PM4 (isolating frontend batching ROI).
- **Code Locations**:
  - `AdrenoMetal/NativeBridgeMetalFrontend.mm`: Extend `EncodeBatch` to append compact POD records for contiguous hot render calls (pipeline, buffer/offset, texture, sampler, value-copied `setBytes:`, viewport/scissor, draw/drawIndexed) with CB resource retention; auto-flush and fall back to legacy calls on uncovered ops.
  - `AdrenoMetal/bridge/NativeMetalObjects.h` and `NativeMetalObjects.rs`: Add a versioned batch entrypoint (e.g., `nmb_render_encode_batch`) replaying records in exact Metal order into `m2v`.
  - `m2v` `render_encoder.rs` (after verifying `0005` coverage): Deduplicate semantically identical intra-encoder binds while preserving dynamic offsets, dynamic state, and read→write hazard upgrades (never pointer-only comparison).
- **Toggle & Gate**:
  - Same-binary interleaved A/B via `m2v-cmd-batch=0/1`.
  - Host unit tests covering `setBytes:` value copy, dynamic offsets, read→write upgrades, encoder boundaries, commit order, and error/cancel cleanup.
  - Hardware metrics: pixel and error parity; caller-thread CPU, encode-thread CPU/wait, FFI call counts, batch hit rates separately for Stage Manager and Chrome, `H frame-enc` P95, and display present P95/P99.

### N2: Intra-Batch Pass Fusion + Qualified Large-Area GMEM

- **Objective**: Reduce 1.20M fragmented passes and 2.95M barriers on top of the N1 batch stream, eliminating redundant intermediate store/load traffic and addressing 9–123 ms GPU spikes on small 15–28 KiB IBs.
- **Code Locations**:
  - `m2v` pass-fusion path (building on patches `0002`/`0006`/`0007`/`0009`) and `mesa-work/src/freedreno/vulkan/tu_cmd_buffer.cc`, `tu_autotune.cc`.
- **Execution Details**:
  - Merge dependency-safe adjacent passes sharing attachments in the batch stream before re-evaluating GMEM vs. SYSMEM (no blanket forced GMEM).
  - Audit `other` (`263k` passes) across feedback, non-fb barriers, and `no_linear_height4_pad` hardware tail-row bounds; preserve final visibility for externally consumed IOSurfaces.
- **Gate**: Measure **candidate-pass GPU time, real DRAM traffic, and present P95/P99** rather than raw GMEM percentage alone; same-binary A/B + zero CDC visual regressions.

### N3 (Parallelizable with N1/N2): Bucketed BO Reuse + Stable GPU VA + Pressure-Aware Eviction

- **Objective**: Cut tail latency from repeated BO allocation and `vm map/unmap` (`20.6 s` cumulative, `15.9 ms` max) while balancing residency against the `~1.0–1.4 GiB` idle Wired goal.
- **Prerequisites / Synergy**: Builds on locally pending `Adreno740` `preflight()` `O(1)` physical-page indexing and `AdrenoMetal` per-process Turnip BO cache caps + `gHeldImports` idle eviction.
- **Code Locations**:
  - `mesa-work/src/freedreno/vulkan/tu_knl_darwin.cc`: Size/type-bucketed BO pool, fence-deferred recycling, stable GPU VA pool, hard residency caps, and memory-pressure eviction hooks.
  - `Adreno740/`: Evaluate/enable kernel GPU pool ranges and batched page-table/import maintenance; keep non-coherent `import rw` handling conservative (never substitute an unchanged seed for full ownership proof).
- **Separate Presentation Track**: Investigate `GopFramebuffer/NativeLegacyDisplay.cpp` `[mfb e1]` (`sw`/`gw`/`irq`/`tfb`) with per-frame correlated traces under an independent toggle, decoupled from BO changes.
- **Gate**: Confirm map/unmap count and tail-latency reductions correlated with slow frames; report idle/Stage Manager/Chrome Wired peaks with `0` swap; zero new faults under soak and device reset.

### N4 (High-Leverage Native Cutover): In-Turnip Native 2D Compositing Executor Emitting Direct PM4

- **Objective**: Once N1–N3 contracts and shared infrastructure are proven, bypass `m2v` runtime, `vkCmd*`, and `VkDescriptorSet` entirely for capability-matched render passes by emitting A740 PM4 directly inside Turnip.
- **Code Locations**:
  - `AdrenoMetal/NativeBridgeMetalFrontend.mm`: Extend N1 POD stream and capability matching for whole-CB / whole-pass routing with pre-execution fallback.
  - `mesa-work/src/freedreno/vulkan/`: Add Darwin Metal native executor (`tu_darwin_metal_*`), versioned `MetalPipelineLayout`, persistent descriptor ring fills, and direct PM4 emission.
  - `mesa-work/src/freedreno/vulkan/tu_knl_darwin.cc`: Wire both native and `m2v/Vulkan` paths through the unified submission arbiter.
- **Incremental Cutover Sequence (Capability-Driven, Never Process-Name Hardcoded)**:
  1. **N4.1 Standalone Slice**: BGRA8 textured quad, viewport/scissor, common alpha blend, load/store, IOSurface input, and sync; verify native/Turnip CB interleaving on the same queue, pixel parity, resource lifetime, and fault recovery.
  2. **N4.2 WindowServer Hot-Path Takeover**: Route capability-matched WindowServer compositing CBs natively and validate end-to-end `GopFramebuffer` handoff across drag, resize, Stage Manager, Control Center, and sleep/wake.
  3. **N4.3 Chrome & Complex Compositing Expansion**: Expand per Chrome/Dawn traces to FP16, blur chains, additional IOSurface formats, fragment feedback, and hot compute; pair with persistent IR3/pipeline caching and independent `AIR → NIR` evaluation.

## 4. Related Documents

- Historical optimization phases and core mechanisms: [GPU_ARCHITECTURE_AND_ROADMAP.md](GPU_ARCHITECTURE_AND_ROADMAP.md)
- Active milestone status and regression checklist: [TODO_TRACKER.md](TODO_TRACKER.md)
- Boot arguments and `=0` fallback toggles: [GPU_BOOT_ARGS_REFERENCE.md](GPU_BOOT_ARGS_REFERENCE.md)
- Development, troubleshooting, and memory governance guide: [GPU_DEVELOPMENT_GUIDE.md](GPU_DEVELOPMENT_GUIDE.md)
