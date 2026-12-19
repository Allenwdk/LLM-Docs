# `sheng` GPU 优化与修复进度跟踪表

> **Language**: 简体中文 | [English](../en/m2v/TODO_TRACKER.md)

> [!WARNING]
> **已弃用 / 历史参考（不建议新移植采用）**：`m2v`（`metal2vulkan` + Turnip + `AdrenoMetal`）路线已退出主线，本文仅作历史对照归档。新平台移植与持续开发请基于主线 **`NativeMetal`**（见 [../native-metal/README.md](../native-metal/README.md)）。

- **更新时间**：2026-12-01
- **硬件安全限制**：`sheng` 仅使用 RAM `fastboot boot` 与只读 TWRP `dd`，禁止刷写或擦写 UFS
- **测试条件**：视觉核验使用置于计时窗外的 CDC 串口原图；帧率以 `GopFramebuffer` `CTL_FLUSH` 显示端确认的新内容完整窗口 FPS 及 P50/P95/P99 为准；测试前后清理残留窗口与 `Saved Application State`；GPU 频率通过 `gpu-dcvs-min=8` 锁定 `680 MHz`

## 阶段一：历史 `m2v` GPU 性能优化归档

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
  - 批量入口通过 57 项导出接口核对和 macOS `arm64e` 类型检查；调度回调的顺序、失败路径及重入通过 macOS ASan/UBSan 定向测试，连续 3 次通过。早期单轮桌面实机 A/B（`sheng` / macOS 27.3 `26C5035r`、`bot-debug` `m2v-cmd-batch=1` 对照组与实验组各 1 次启动、显示端 `GopFramebuffer` `CTL_FLUSH` 确认帧率、测试包完整提交 SHA 未记录、原始采样尚未归档独立报告）中，实验组在 `stage_switch_2` 跌至 `5.23 fps` 且双组均发生 1 次 GPU 抢占超时恢复（`guilty=0`）导致计时归因受扰，结论为暂缓转正（待抢占超时根治后再做同条件多轮 A/B，当前保持默认关闭）；`m2v-single-consumer=1` 待实机 A/B。
- [ ] **N2（批量命令上的 Pass 融合 + Vulkan 绑定/布局 + 合格大面积 Pass GMEM）**：在 N1 批流上合并同附件依赖安全 pass，评估持久 descriptor pool / push descriptor / descriptor buffer 与私有 RT UBWC/tiled 对照，按 GPU 时间/DRAM 流量/上屏 P95/P99 评估 GMEM 并验证 `no_linear_height4_pad` 硬件尾行边界
  - 融合与绑定变更已接入本地 26 补丁运行时；像素、DRAM 流量和显示端帧间隔待实机 A/B。
- [ ] **N3（可并行：BO/外部导入复用 + 上传环 + 压力淘汰 + 受控可写一致性实验）**：在 `tu_knl_darwin.cc` + `Adreno740` + `AdrenoMetal` 推进 BO 分桶与外部导入 BO/VA 复用（`m2v-import-reuse=0/1`）、`m2v` block 复用与每 CB 持久上传环（`m2v-block-reuse=0/1`、`m2v-upload-ring=0/1`）、内存压力上限，以及先审计后受控的非扫描可写导入一致性实验（`gpu-import-coherent-exp=0..3`，`[walk]` 失败时保持页表 clean）；`[mfb e1]` 呈现同步独立按帧 trace 排查
  - 导入缓存的 fence 退休和世代检查通过 ASan/UBSan；`Adreno740` 通过 8 项 AArch64 回归及 5 个 `arm64e` 对象编译；模式 3 在跨 VM/显示所有权可撤销前仍保持写入导入非一致并沿用模式 2 维护策略。已补充 `m2v-pressure-poll` `speculative` 页去重修复、可选 Turnip 着色器按需上传（`tu-lazy-cache=1`）与预热归档（`tu-prime-raw=1`），以及 `NativeAdrenoMetalPlugin.mm` `getprogname()` 判空与关闭导入复用时的环境变量清理；针对 `192–576 MiB` 大型 BO 的按需上传实机对照与活动监视器 Wired 实测待完成。
- [ ] **N4（N0 冻结后 N4.1 可并行启动：Turnip 内部原生 2D 合成执行器直出 PM4）**：在 `mesa-work` 共置原生执行器（`tu_darwin_metal_*`）与统一提交仲裁器，N0 冻结最小契约后即并行推进 N4.1 独立切片，经跨路径顺序/可见性/fence/复位与整段回退门禁后再分批接管 N4.2 WindowServer 热路径与 N4.3 Chrome/FP16/blur/compute（开关 `m2v-native-2d=0/1`）
  - N4.1 执行器和提交仲裁已进入本地 40 补丁 Mesa 源码树，精确重放通过。完整 PM4 解码测试、WindowServer 接管与实机像素验证待做。

**本地集成基线与离线校验**。完整参数与默认状态见 [GPU_BOOT_ARGS_REFERENCE.md](GPU_BOOT_ARGS_REFERENCE.md)。
- **最新集成分支源码 pin（`CrossDarwin/*` `integrate/prs-2026-12-01`，尚未合入上游 `main` 且尚未重打整包 `boot.img`）**：`UniXNU/UniXNU` `bd96fe2b937b1b29b9d46f871b6b7d6f0d98d0f3`、`UniXNU/UniXNU-sheng` `8397e4ec1a39022d0c813bec0049db748a037ce1`（含 `ramoops` 保护与 `ShengNovatekTouch` `83ba283732d1f04cf256de74ee20375edaa67ca4`）、`UniXNU/AdrenoMetal` `3656790ea2c11eba4d39c70305960dbe25d9f57c`（含 Shader Cache 断点续传/VFX/可选绑定重试/AIR 零掩码与插件判空清理）、`UniXNU/Adreno740` `fc0b4f0f823fc956cf7c231d3dd6de6b38e4fed7`、`UniXNU/DarwinBoot` `23fb99d8c95ad934497bf8c0c0beedf45b74d0a1`、`UniXNU/RamBlock` `6f769a3ad587c839f3caca458b93dd899938acc5`、`UniXNU/ShengUfs` `1da6b40cfc12c11e03ca8c07bf05446d010a3fb6`、`UniXNU/uefi-sheng` `6058307db826659a3c687b51806d692679236b5f`。已通过 26 补丁 pin 校验、57 项根导入检查、macOS `arm64e` 桥接类型检查、双打包脚本 `--check`、7/7 runtime 输入测试与 22/22 主机快检。
- **最近一次已构建并通过回读校验的离线镜像**：基线为主仓 `0d6fc51f`、sheng `9ef7612`、AdrenoMetal `a41337a`、Adreno740 `fc0b4f0`、DarwinBoot `23fb99d`；普通 DEBUG（SHA-256 前缀 `0b9b42f6d42f`）保留手动菜单，bot-debug（`e4ddec215ddc`）使用 10 秒菜单、`pure-obs` 和 `autoreset=360`，两包均完成载荷回读与自动登录种子校验。基于最新 `bd96fe2b` 的新一版整包镜像待构建。
- **离线单测基线**（macOS 27.3，`26C5035r`）：25 补丁阶段 runtime 测试 244 通过、6 失败、2 忽略（21 补丁对照 227 通过、6 失败、2 忽略；失败测试同名，其中环境变量读取规则条目从 48 增至 75）；Linux lavapipe 桥接测试 34 通过、6 忽略；完整 PM4 解码测试仍待匹配的宿主 IR3/cffdec 构建。

**实机待验与阻塞**。全部实验开关保持默认关闭（opt-in）。普通 DEBUG 待验关于本机 Snapdragon 8 Gen 2 名称、活动监视器物理内存（目标 8 GB）与 Wired（目标约 1.4 GiB），以及游戏启动与渲染；bot-debug 待采窗口拖动、控制中心、网页滚动，以及台前调度切换、Chrome 同内容加载与 `tu-lazy-cache=1` 精确 A/B。多组桌面实机中偶发的 GPU 抢占超时恢复（`guilty=0`）仍待根因修复。

- [ ] 启动内存回收（`m2v` 路线基线）：以实测 7.313 GiB 为基线，先核对 74.54 MiB 旧内核预留区，再核对 56.10 MiB DXE 堆，逐段记录新增页数和睡眠唤醒结果。[候选区间与验证方法](GPU_DEVELOPMENT_GUIDE.md#sheng-boot-memory)（注：NativeGPU 路线已在 `sheng` 上推进至 `7,699.5 MiB` / `8,073,469,952 B`，详见 [../reports/TestTodo.md](../reports/TestTodo.md) §1）

## 上游 `m2v` 基线小项收口（NativeGPU 合入前）

- [x] **Uke 合成工作线程调度与围栏 watcher QoS**：已合并 `UniXNU/AdrenoMetal#84`（`bfb49d4e`）、`UniXNU/UniXNU#346`（含 `13774047` pin 对齐）与 `UniXNU/LLM-Docs#7`（`0d896a03`）；`sheng` macOS 27.3 `spindump` A/B 实测 `m2v-*` 工作线程由 `31` 提升至 `79`、`darwin_fence_watcher` 由 `31` 提升至 `37`。详述见 [开发指南](GPU_DEVELOPMENT_GUIDE.md#uke-合成工作线程调度策略)。
- [x] **`m2v` / `AdrenoMetal` 小项修复合入**：已合并 `UniXNU/metal2vulkan#1`（`development` `edfe6cad`，`UniXNU` 仍锁定 `87a869f7`）、`UniXNU/AdrenoMetal#77`（iOS 线性纹理对齐钳制至 64 B）与 `UniXNU/AdrenoMetal#79`（命令缓冲回调与表面退休改用私有锁避免调用方 monitor 死锁），主仓 `UniXNU` 已同步锁定 `AdrenoMetal@bfb49d4e`（`13774047`）。
## Uke 上游整合

| 目标 | 进度 | 验证 | 依据 |
| --- | --- | --- | --- |
| SM7675／Adreno 732／iPadOS 27.0.1 24A446 七仓整合 | 已完成本地源码合并与镜像构建 | Rust 231 通过、2 ignored；Core 53 项、GPU 5 组、显示 5 组、加载器 6 组与 UEFI/FAT/签名回读通过；实机待验证 | [适配与内存约束](GPU_DEVELOPMENT_GUIDE.md#uke-七仓整合与内存边界) |

Uke 本地代码整合：`AdrenoMetal@021c4b458ee2641a289bf107b9513af8b2d924f3`、`Adreno740@c1ec6cc`、`GopFramebuffer@f81e833b30afd17bf0d1d2232a9204b8fcc8b2f3`、`DarwinBoot@809a918`、设备 `f89e120`、UEFI `215061d`。源码提交均留在本地。

## Uke 原神命令缓冲队列候选

| 维度 | 记录 |
| --- | --- |
| 状态 | 进行中，实机待验证 |
| 基线 | Xiaomi Pad 7／Adreno 732，iPadOS 27.0.1／24A446；`UniXNU/AdrenoMetal` 本地提交 `7bbdb84`，m2v `87a869f7` 加补丁 0090 |
| 实机现象 | 原神两次 `FRONTBOARD 0x8BADF00D`；主线程等待信号量，Unity 渲染线程停在 `nmb_command_buffer_new` 的队列名额等待 |
| 源码与复现 | 显式 enqueue 的未提交命令由 FIFO 强持有；旧前端 release 后第一轮即残留一个命令缓冲。候选在最终 release 时只撤销未提交预留，锁外释放引用并唤醒后续工作 |
| 构建／单测 | 新预留清理、跨线程顺序、空命令、万次提交及资源保留等 9 项 llvmpipe 队列回归通过；bridge 32 项及两组 ObjC monitor 回归通过。llvmpipe 运行未启用 validation layer |
| 实机验证 | 未验证；shader 不支持及 IR3 缓存权限问题另行保留 |
| 下一步 | 构建配对镜像，核查启动、实际画面、进入场景及连续操作；验收后移除临时队列采样 |

## Uke 原神背景黑屏：附件与压缩纹理

| 维度 | 记录 |
| --- | --- |
| 进度 | 进行中，候选 `864e03ce1df5` 构建／签名／完整镜像回读通过，实机待验证 |
| 基线与实机 | Xiaomi Pad 7／Adreno 732，iPadOS 27.0.1／24A446；队列修复镜像 `ecde81471f1e` 已启动，创建／enqueue／释放持续推进；用户看到隐私及登录弹窗，背景仍黑 |
| 直接错误 | `TextureFormat ASTC6x6LDR/SRGB`、`RenderPass DepthStencilViews`、`RenderPipeline DepthStencilFormats` |
| 源码修复 | `UniXNU/AdrenoMetal` 本地 `9e64db1`：压缩格式 Unknown usage 收敛至采样与格式视图；32位深度和8位模板经每队列 D32S8 临时图像及 GPU 分面复制保留独立附件内容，配平管线格式与附件采样 |
| 构建／单测 | bridge 34 项通过，包括 llvmpipe 真实绘制、深度／模板回读、局部清除带及带外像素；实际 C ABI fallback、附件绑定、调用方先释放及连续16次完成通过；压缩用途回归通过 |
| 适用边界 | 单采样、非分层、无 resolve 的深度／模板 pass；其他形态明确返回错误 |
| 实机 | 候选待当次部署授权和游玩验证 |

## Uke 原神登录后闪烁：深度反馈与显式压缩用途

| 维度 | 记录 |
| --- | --- |
| 状态／实机 | 第三版 `a6523bc6d82e` 构建、签名、完整镜像回读通过，待实机；第二版 `864e03ce1df5` 用户登录成功，部分画面仍黑屏闪烁卡住 |
| 源码证据 | Unity实际分配设置usage=5；第二版Unknown用途修正未覆盖此分支。Draw AttachmentRead来自尚未支持的深度／模板附件读取 |
| 本地修复 | `UniXNU/AdrenoMetal` `addfd080f99cfd3c34642c0e4646af6ce1919c73`，保留压缩资产Metal元数据、以原生采样用途分配；0092让单采样深度／模板读取走GPU影子复制，复制按aspect拆分，屏障后刷新 |
| 回归 | 36项通过；原runtime在同GPU测试准确复现AttachmentRead。新路径回读清除值及绘制后的深度值，BC1块往返与实际压缩附件拒绝通过；C ABI16次完成通过 |
| 下一步 | 获当次部署授权后继续Uke实机验证 |

## Uke 原神第三版实机验收与收尾

| 维度 | 记录 |
| --- | --- |
| 实机基线 | `a6523bc6d82e`，AdrenoMetal `addfd08`，Runtime `896c479ee3e39192f8d8f50bcbcacf89`，Xiaomi Pad7／Adreno732／iPadOS27.0.1 24A446 |
| 用户反馈 | 2026-11-29先确认画面稳定、可操作，资源完成后明确确认“大世界没问题”；验收镜像 `a6523bc6d82e` |
| 日志 | 启动 `1CEECA35-EE53-4C2E-8293-B69FFCB9255B` 采样内ASTC及AttachmentRead拒绝消失；135.418秒记录一次reason=2恢复，status=0、replay=11，SMMU fsr／far为0，应用继续运行 |
| 收尾 | 移除临时队列采样的本地 `UniXNU/AdrenoMetal@1e6fcc1` 已通过36项回归；收尾镜像 `3d2115795a10` 默认构建、签名及完整回读通过，默认输入已固化；用户当次授权后，收尾版四分区、A槽、重启命令全部成功，设备交还用户 |

## Uke 原神无损性能方案审查

| 状态 | 结果 |
| --- | --- |
| 已实现／主机验证；A已部署 | AdrenoMetal `0fd7eeb4edab025a99dd0a0e6f083b800507f8df`：动作／区域裁剪、同CB相邻附件保留；固定C接口复制32→22→6条、81920→59392→18432B。原生depth／stencil feedback默认关闭，三种模式各5轮颜色哈希一致，Khronos层回归无验证错误；arm64e签名及A/B镜像回读通过，A `8a3f74726f56`已按当次授权四分区写入、设A槽与重启；用户已完成A测试，主观反馈流畅度似乎略有改善；帧时间与B `f4a69dc4f095`实机对照待进行。详见 [开发指南](GPU_DEVELOPMENT_GUIDE.md#uke-原神兼容路径无损降开销审查) |


## Uke 共用深度／模板存储候选

| 状态 | 结果 |
| --- | --- |
| 本地实现／主机与镜像通过；C已测试，性能数据待采集 | AdrenoMetal `5bd0467ee6b4e16315a8bef42586c324ca5bca42`，首次配对Private D32／S8共用D32S8，后续不回写；39项×2模式、旧C接口16轮通过。16pass／4提交的共用路径与普通组合附件均0条复制，独立B为28条。B用户主观反馈略流畅；C `0e71ec69b7f7`、reference `821b2676ef90`已签名及完整回读，默认输入固定C，C已按当次授权完成部署与重启，用户反馈C相对B无明显主观变化；实际覆盖率和帧时间待采集。[设计与验证](GPU_DEVELOPMENT_GUIDE.md#uke-共用深度模板存储) |


## Uke 全局零额外复制研究

| 状态 | 结果 |
| --- | --- |
| 源码／规范审查与宿主字段探针完成 | 锁定Turnip的D32S8独立depth／stencil BASE和pitch提供原生分离附件路线；3组独立地址录制探针通过。标准同view契约、LRZ／GMEM／BO驻留／同步需要联动修改；Darwin sparse不可用，任意外部布局未有统一0搬运方案。当前设备及构建输入保持C，原型与实机未执行。[审查及门禁](GPU_SOURCE_AUDIT_2026-11-30.md) |


## Uke 原生分离DS v1实现

| 状态 | 结果 |
| --- | --- |
| 本地实现／宿主契约通过，实机待验 | AdrenoMetal `8a9e3dcfb15e4ea8c0f79d0d0c97a56c4580cdd6`＋Turnip私有ABI v1＋m2v0095直接绑定独立D32／S8；10类拒绝、3组独立plane／cleanup通过，llvmpipe缺ABI时40项回归通过，Turnip arm64e编译通过。GPU逐位资格自检已编写，D `647c8d717217`已正式构建／签名／完整回读通过，默认输入固定；D已按当次授权完成部署与重启，用户主观反馈D略流畅；原生GPU自检结果与实际回退覆盖率待核对。[实现门禁](GPU_DEVELOPMENT_GUIDE.md#uke-原生分离ds-v1原型) |

## Uke 应用切换与 GPU 工作者调度

| 项目 | 状态 |
| --- | --- |
| 平台 | Uke／SM7675／Adreno 732／iPadOS 27.0.1 24A446 |
| 实机证据 | 用户确认连续开关应用很卡；合成／编码线程优先级54，runtime提交／完成线程主要31，就绪等待最长约135／162ms |
| 采样边界 | 在线日志同步反射进入桌面主线程；事件触发栈计数不作为时间占比，后续回归关闭在线syslog |
| 进行中修复 | runtime通用worker-start回调，consumer在渲染服务设置user-interactive QoS；围栏watcher继承请求线程QoS |
| 主机验证 | 回调启动顺序2项、桥接35项通过；缓存、视频表面与退役锁检查通过；iPadOS插件和Turnip交叉构建通过；runtime新源227通过／旧源225通过，6项同名既有失败 |
| 实机验收 | `6cdaf4aaef60` kernel／payload与整包回读通过，默认输入已固化；待部署后统一复测开关应用、键盘触摸板、视频和游戏 |
| 证据入口 | 工作区 docs/status/gpu.md、uke-artifacts/evidence/2026-11-30-app-animation-fix/ |


## Uke OpenGL ES设备发现

| 维度 | 记录 |
| --- | --- |
| 状态 | 进行中；主机回归、默认kernel／payload与完整镜像回读通过，实机待验证 |
| 基线 | Uke／Adreno732／iPadOS27.0.1 24A446；AdrenoMetal `c46b99f1f0953ce466b18b76e761ddd5b70c4f20` |
| 实机证据 | 微信MagicBrush广告渲染线程SIGABRT；复现stdout记录EAGL上下文为空和`root_ctx_ != nullptr`断言 |
| 源码审查 | libGFXShared读取IOGLESBundleName、IOGLESMetalBundleName；原发布路径缺失两项，设备被跳过 |
| 候选修复 | 板级发布系统AppleMetalGLRenderer，默认Metal；保留既有Metal身份，属性失败时停止发布 |
| 主机验证 | 生产函数ASan／UBSan覆盖发现、偏好及分配失败；ES3／ES2独立探针交叉构建签名通过；系统库274函数解析通过 |
| 镜像 | Uke候选`2573e20bd41f`；发现属性已回读，既有GPU运行时与trust完整性结果复用 |
| 下一步 | 按当次授权部署，验证sharegroup、GLESIR编译、GPU绘制与精确像素读回 |

板级实现与复现入口：`UniXNU-uke/docs/GPU-GLES-DISCOVERY-20261130.md`；设备仓本地提交`5d08bbdd633debd4f8476d955cdaf577be41c521`，尚未创建PR。

## Uke metal2vulkan 上游 89fb4207 集成

| 维度 | 结果 |
| --- | --- |
| 进度 | 本地已合并、默认镜像构建与完整回读通过；未推送或创建 PR |
| 基线 | steelbrain `89fb4207`＋UniXNU `87a869f7` 历史，development 集成 `28b527f39`；AdrenoMetal `52b8228` |
| 配套 | UniXNU／Metal／KMD／显示／DarwinBoot 官方最新 main 已在本地历史；Mesa 保持 `85fda3b3`，ArmCpu 休眠与 GIC 更新独立处理 |
| 适配 | 24 项消费端补丁逐项迁移，0097 保留新版 coherence／屏障分类及旧原生 DS／QoS；模板逐位绘制后清空动态状态缓存；0089 使用上游旧 MTLB 解析并保留 section 边界回归 |
| 已通过 | 上游 nextest 3,636 项（25 项跳过）及全目标 clippy；消费端 252 项、bridge 41 项、验证层下队列 reservation／C ABI 16 次完成、原生 DS 10 类拒绝／3 组独立地址；clippy、Rustdoc、公开接口、iOS／macOS arm64e 检查与正式插件签名 |
| 镜像 | `245f2c91a8cb`，69,369,856字节，默认输入固定；同时保留设备仓已有键盘取证 `0982c0d`，5个键盘函数布局变化已记录 |
| 缓存身份 | semantics 2310／artifact 599／runtime 2551；Runtime ID `ac6b392a253dd78151b045841b40951b` |
| 待验证 | 完整 golden 重生成需 macOS metal-as；实机桌面／应用／游戏／视频与帧时间待部署验收 |
| 证据 | 工作区 `uke-artifacts/evidence/2026-12-01-m2v-upstream/`；设备仓 `docs/GPU-M2V-UPSTREAM.md`；发布目录 `2026-12-01-uke-m2v-89fb4207` |

## Uke runtime 工作者调度策略继承

| 项目 | 结果 |
| --- | --- |
| 用户结果 | `245f2c91a8cb` 合并版应用切换再次卡顿 |
| 定位 | QoS补丁仍在；编码线程54，提交／完成／分配／回收主要37；栈分别匹配对应run函数 |
| 修复候选 | AdrenoMetal `c9421e8` 将编码线程已继承的CoreAnimation Mach调度策略传给四个runtime工作者 |
| 验证 | 有界注册／失败重试／死线程／晚注册宿主测试通过，iOS插件编译／PAC／签名通过；默认kernel／payload及整包 `d453fd276e7c` 回读通过，默认输入固定；用户授权部署后确认“流畅了”，应用切换主观验收通过 |
| 证据 | 工作区 `uke-artifacts/evidence/2026-12-01-m2v-qos-recheck/`，设备仓 `docs/GPU-M2V-UPSTREAM.md` |
