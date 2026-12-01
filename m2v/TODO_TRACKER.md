# `sheng` GPU 优化与修复进度跟踪表

> **Language**: 简体中文 | [English](../en/m2v/TODO_TRACKER.md)

- **更新时间**：2026-12-01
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

## 阶段四：`m2v` 链路高 ROI 渐进原生化（N0–N4）

完整基线数据、架构契约、并行子项与验收门禁见 [NATIVE_HOTPATH_ROADMAP.md](NATIVE_HOTPATH_ROADMAP.md)（不动 `NativeAdrenoMetalV2` 仓库）。

- [ ] **N0（基线拆解与契约冻结）**：补齐窗口拖动、台前调度、控制中心、Chrome 每 CB 关联 trace（含 `>8 ms`/`>100 ms` GPU 长尾归因与持久 pipeline/IR3 cache 命中基线）及空闲/桌面/Chrome 三档 Wired 归因；核对 `0005` 及 `0090–0096` 补丁实际接线，冻结最小版本化 POD 批格式、`MetalPipelineLayout`、资源与同步契约
  - 已整理批量命令、资源与提交契约。四类桌面场景的对照采样待做。
- [ ] **N1（第一刀：前端 POD 批量命令流 + 批量跨 FFI + 状态去重 + 缩短调度链）**：在 `AdrenoMetal/NativeBridgeMetalFrontend.mm` 现有 `EncodeBatch` 上构建紧凑 POD 批，通过 `NativeMetalObjects.h/.rs` 版本化批量入口 `nmb_render_encode_batch` 驱动 `m2v`，补全语义等价绑定去重，并评估单消费者/合并任务队列（独立开关 `m2v-cmd-batch=0/1`、`m2v-single-consumer=0/1`）
  - 批量入口通过 57 项导出接口核对和 macOS arm64e 类型检查。调度回调的顺序、失败路径及重入通过 macOS ASan/UBSan 定向测试，连续 3 次通过。
- [ ] **N2（批量命令上的 Pass 融合 + Vulkan 绑定/布局 + 合格大面积 Pass GMEM）**：在 N1 批流上合并同附件依赖安全 pass，评估持久 descriptor pool / push descriptor / descriptor buffer 与私有 RT UBWC/tiled 对照，按 GPU 时间/DRAM 流量/上屏 P95/P99 评估 GMEM 并验证 `no_linear_height4_pad` 硬件尾行边界
  - 融合与绑定变更已接入本地 25 补丁运行时。像素、DRAM 流量和显示端帧间隔待实机 A/B。
- [ ] **N3（可并行：BO/外部导入复用 + 上传环 + 压力淘汰 + 受控可写一致性实验）**：在 `tu_knl_darwin.cc` + `Adreno740` + `AdrenoMetal` 推进 BO 分桶与外部导入 BO/VA 复用（`m2v-import-reuse=0/1`）、`m2v` block 复用与每 CB 持久上传环（`m2v-block-reuse=0/1`、`m2v-upload-ring=0/1`）、内存压力上限，以及先审计后受控的非扫描可写导入一致性实验（`gpu-import-coherent-exp=0/1`，`[walk]` 失败时保持页表 clean）；`[mfb e1]` 呈现同步独立按帧 trace 排查
  - 导入缓存的 fence 退休和世代检查通过 ASan/UBSan。Adreno740 通过 8 项 AArch64 回归及 5 个 arm64e 对象编译。模式 3 暂以非一致映射处理可写导入。Wired 待活动监视器实测。
- [ ] **N4（N0 冻结后 N4.1 可并行启动：Turnip 内部原生 2D 合成执行器直出 PM4）**：在 `mesa-work` 共置原生执行器（`tu_darwin_metal_*`）与统一提交仲裁器，N0 冻结最小契约后即并行推进 N4.1 独立切片，经跨路径顺序/可见性/fence/复位与整段回退门禁后再分批接管 N4.2 WindowServer 热路径与 N4.3 Chrome/FP16/blur/compute（开关 `m2v-native-2d=0/1`）
  - N4.1 执行器和提交仲裁已进入本地 40 补丁 Mesa 源码树，精确重放通过。WindowServer 接管与实机像素验证待做。

**离线镜像通过校验**。主仓 `0d6fc51f`，sheng `9ef7612`，AdrenoMetal `a41337a`，Adreno740 `fc0b4f0`，DarwinBoot `23fb99d`。普通 DEBUG（SHA-256 前缀 `0b9b42f6d42f`）保留手动菜单。bot-debug（`e4ddec215ddc`）使用 10 秒菜单、`pure-obs` 和 `autoreset=360`。两包均完成载荷回读与自动登录种子校验。新批量录制与原生 2D 的实验开关保持默认关闭，A/B 数据待采。

**本轮离线验证**（macOS 27.3，`26C5035r`）。25 个补丁的 runtime 测试有 244 项通过、6 项失败、2 项忽略。21 个补丁的对照有 227 项通过、6 项失败、2 项忽略。失败测试同名，其中环境变量读取规则报告的条目从 48 增至 75。Linux lavapipe 桥接测试有 34 项通过、6 项忽略。完整 PM4 解码测试仍待匹配的宿主 IR3/cffdec 构建。

**实机待验**。普通 DEBUG 检查关于本机的 Snapdragon 8 Gen 2 名称、活动监视器中的物理内存与 Wired，以及游戏画面和启动。bot-debug 采集窗口拖动、控制中心与网页滚动。台前调度切换与 Chrome 页面加载另用相同内容做 A/B。物理内存 8 GB 和 Wired 约 1.4 GiB 均为目标。

- [ ] 启动内存回收：以实测 7.313 GiB 为基线，先核对 74.54 MiB 旧内核预留区，再核对 56.10 MiB DXE 堆，逐段记录新增页数和睡眠唤醒结果。[候选区间与验证方法](GPU_DEVELOPMENT_GUIDE.md#sheng-boot-memory)
