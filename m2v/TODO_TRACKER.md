# `sheng` GPU 优化与修复进度跟踪表

- **更新时间**：2026-11-29
- **硬件安全限制**：`sheng` 仅使用 RAM `fastboot boot` 与只读 TWRP `dd`，禁止刷写或擦写 UFS
- **测试条件**：视觉核验使用置于计时窗外的 CDC 串口原图；帧率以 `GopFramebuffer` `CTL_FLUSH` 显示端确认的新内容完整窗口 FPS 及 P50/P95/P99 为准；测试前后清理残留窗口与 `Saved Application State`；GPU 频率通过 `gpu-dcvs-min=8` 锁定 `680 MHz`

## 阶段一：GPU 性能优化主线

- [x] **M1（P0 基线与观测）**：对齐上游干净 `main`，移植 Phase 1 观测与 `OBS-5` 场景，完成冗余路径审计与纯 `phase1-obs=1` A/A 基线
- [x] **M2（`OPT-B1` 动态 Feedback Loop）**：实现 `VK_EXT_attachment_feedback_loop_dynamic_state` 与 Turnip `tu_renderpass_begin` 重置修复，完成 6 轮交错 A/B 与 CDC 核验
- [x] **M3（`OBS-3` / `INV-IM` / `OBS-SH`）**：实现 Method 19 提交访问清单（`[obs3 ws]` `100%`），定位 `ImageMemory` 根因（`RangeHeight4Pad` 占 `100%`），完成 3 条冷启动路径采样并暂缓 `OPT-P2`
- [x] **M4.1–M4.5（P2 优化与 C2 修复）**：`OPT-A1`、`OPT-PF` Part A、`OPT-C`、`OPT-FE` Tier 1、`m2v-surface-use-cmdbuf=1`（解除 C2 三帧死锁）、`OPT-FB-INPASS` 与 `tu-autotune` 实机通过
- [x] **M4.6–M4.7（CPU 录制与直扫优化）**：`OPT-E1`、`m2v-cpu-prof=1`、`HandoffQueue` / `UseMemo` / `PlanNative`、`IOSurfaceGetSeed` `Pitch` 跳传、`Adreno740` 抢占老化与 `gop-vsync-pll=1` 实机通过
- [x] **M4.8–M5.2（统一优化包）**：3 级直扫流水线、`NativeScanReturn`、fence IRQ、`3D-0` `bindfs`、`P0-B1`、`R2-1`/`R3-1`、Mesa `os_misc.c` 修复、Dawn Metal 选择器与 `NativeSnapshotPin` 实机回归通过（见 [M2V_GPU_REPORT_2026-11-29.md](M2V_GPU_REPORT_2026-11-29.md)）

## 阶段二：专项修复

- [x] **M5（系统设置图标前景）**：修复 `UniXNU#325` 图标缓存清理权限问题，4 组 `3048×2032` CDC 核验通过
- [x] **M6.0–M6.4（内存回收与 Wired 压降）**：`uefi-sheng` + `DarwinBoot` 将 `hw.memsize` 提至 `7.198 GiB`；`m2v-lazy-staging=1` + `m2v-trim-reserves=1` + `tu-bo-cache-trim=1` 将全系统 Wired 从 `4.11 GiB` 降至 `1.72–2.39 GiB`（`0` swap）
- [x] **M7（应用渲染与零拷贝）**：Flutter（`LocalSend` 1.19.0）、Safari 27.3、Chrome 158（默认参数 `testufo.com` 直扫 `118.01 fps` / `bin0 = 91.77%` / HUD `120 fps READY*`）与 Krita 5.3.5 实机通过；逐段零拷贝核验完成；Krita 6.0.5 beta 的 `AppleMetalOpenGLRenderer` 闭源 SPI 限制已记录
- [x] **M8（`Macintosh` 动态壁纸）**：`3D-0` + `NativeSnapshotPin` 修复后，4 帧连续 60 fps 实机 CDC 零黑带、零撕裂、`ovl=0`

## 阶段三：收口、合并与待验证项

- [x] **M9.1–M9.2（回归与审计）**：`m52-final` 纯观测回归通过，完成 7 仓源码审计（[GPU_SOURCE_AUDIT_2026-11-29.md](GPU_SOURCE_AUDIT_2026-11-29.md)）与汇总报告（[M2V_GPU_REPORT_2026-11-29.md](M2V_GPU_REPORT_2026-11-29.md)）
- [x] **M9.3（Post-`m52` 增量与 7 仓上游合并）**：合入 PCQQ ANGLE 同步修复 + M6.5 patch `0014`（`AdrenoMetal#78`）、`GopFramebuffer@2b9c953` `gSnapshotLock`（`GopFramebuffer#13`）、`UniXNU-sheng` `porting.toml`（`UniXNU-sheng#159`）及 `Adreno740#32`、`DarwinBoot#7`、`uefi-sheng#9`、`UniXNU#332`；通过三 SDK 编译、Rust/ObjC++/C++20 单测与 `porting-record` CI（操作参考 [GPU_DEVELOPMENT_GUIDE.md](GPU_DEVELOPMENT_GUIDE.md) 与 [GPU_BOOT_ARGS_REFERENCE.md](GPU_BOOT_ARGS_REFERENCE.md)）
- [ ] **M9.4（待执行：合并后整包实机回归）**：基于合并后的 `origin/main` 构建 `sheng` RAM 启动镜像并实机验证：① PCQQ 硬件 GPU 渲染与 CDC 截图；② M6.5 实机 `vm_stat` / descriptor pool 内存占用；③ `GopFramebuffer@96c18349` CDC 快照锁回归


## Uke 原神上游正确性修复

第一组Draft已发布（[Metal #80](https://github.com/UniXNU/AdrenoMetal/pull/80)／[core #335](https://github.com/UniXNU/UniXNU/pull/335)／[Docs #3](https://github.com/UniXNU/LLM-Docs/pull/3)）：FIFO预留清理、压缩资产用途、分离D32／S8及aspect读取；干净移植31项与16轮C接口通过，Apple目标资格待补。[依赖与验证](UKE_GENSHIN_UPSTREAM_REVIEW.md)

本轮新增独立复制优化／native feedback对照审查提交，验证和未决门禁见[Uke上游审查](UKE_GENSHIN_UPSTREAM_REVIEW.md)。

本轮新增独立opt-in共用存储审查提交，验证和未决门禁见[Uke上游审查](UKE_GENSHIN_UPSTREAM_REVIEW.md)。

本轮新增独立私有原生分离DS实验审查提交，验证和未决门禁见[Uke上游审查](UKE_GENSHIN_UPSTREAM_REVIEW.md)。


## 已发布审查系列

| 组 | 范围 | AdrenoMetal | UniXNU | LLM-Docs |
| --- | --- | --- | --- | --- |
| 1 | 正确性修复 | [#80](https://github.com/UniXNU/AdrenoMetal/pull/80) | [#335](https://github.com/UniXNU/UniXNU/pull/335) | [#3](https://github.com/UniXNU/LLM-Docs/pull/3) |
| 2 | 复制优化 | [#81](https://github.com/UniXNU/AdrenoMetal/pull/81) | [#336](https://github.com/UniXNU/UniXNU/pull/336) | [#4](https://github.com/UniXNU/LLM-Docs/pull/4) |
| 3 | opt-in共用存储 | [#82](https://github.com/UniXNU/AdrenoMetal/pull/82) | [#337](https://github.com/UniXNU/UniXNU/pull/337) | [#5](https://github.com/UniXNU/LLM-Docs/pull/5) |
| 4 | 原生分离DS实验 | [#83](https://github.com/UniXNU/AdrenoMetal/pull/83) | [#338](https://github.com/UniXNU/UniXNU/pull/338) | [#6](https://github.com/UniXNU/LLM-Docs/pull/6) |

全部保持Draft；当前组4。后组合并前须先合并依赖，再对齐正式gitlink；Apple目标CI与原生GPU资格分别按正文门禁验收。
