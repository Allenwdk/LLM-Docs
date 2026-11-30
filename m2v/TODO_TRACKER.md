# `sheng` GPU 优化与修复进度跟踪表

> **Language**: 简体中文 | [English](../en/m2v/TODO_TRACKER.md)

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
- [x] **M9.3+（上游 `Switch` 优化合入，2026-11-29 增量）**：`m2v` 参考上游 `Switch` 优化更新后性能大幅提升，可达成全局 120 fps（在 [GPU_ARCHITECTURE_AND_ROADMAP.md](GPU_ARCHITECTURE_AND_ROADMAP.md) §5 系统 120 Hz 解锁基础上）
  - 进度状态：已完成（`m2v` 已更新；上游 `Switch` 所指仓库、提交与合入基线未记录）
  - 验证结果：构建 未记录；单测 未记录；实机 未记录（「性能大幅提升」「全局 120 fps」为进度通报结论，量化指标与测试条件待补充）
  - 适用基线：`sheng`（Xiaomi Pad 6S Pro，SM8550-AB，`3048×2032 @ 120 Hz`，macOS 27.3 `26C5035r`）；boot-args、相关仓库与提交 SHA 未记录
  - 结果：通报全局 120 fps 可达成；与 M7 Chrome 158 直扫 `118.01 fps`、3K 模糊 `119.44–119.66 fps` 基线的对比未记录
  - 下一步：补充上游 `Switch` 优化来源与清单、量化性能对比与实机回归数据；M9.4 整包回归应覆盖全局 120 fps 场景
- [ ] **M9.4（待执行：合并后整包实机回归）**：基于合并后的 `origin/main` 构建 `sheng` RAM 启动镜像并实机验证：① PCQQ 硬件 GPU 渲染与 CDC 截图；② M6.5 实机 `vm_stat` / descriptor pool 内存占用；③ `GopFramebuffer@96c18349` CDC 快照锁回归

## Uke 合成工作线程调度

PR 已发布，待上游审查：合并worker-start QoS、编码参考策略继承和围栏watcher QoS接线。生产移植版已获用户流畅度验收；上游独立导出树与实际验证范围见 [开发指南](GPU_DEVELOPMENT_GUIDE.md#uke-合成工作线程调度策略)。
