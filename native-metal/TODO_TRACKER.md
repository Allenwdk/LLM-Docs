# `NativeMetal`（Adreno 740）桌面渲染进度与性能优化跟踪表

> **Language**: 简体中文 | [English](../en/native-metal/TODO_TRACKER.md)

- **更新时间**：2026-11-30
- **硬件安全限制**：`sheng` 仅使用 RAM `fastboot boot` 与只读 TWRP `dd`，禁止刷写或擦写 UFS
- **适用实机基线**：Xiaomi Pad 6S Pro（`sheng`，12 GiB，SM8550-AB，Adreno 740 `chip_id=0x43050a01`，`3048×2032 @ 120 Hz`），macOS 27.3 `26C5035r`
- **关键启动参数**：`gpu-metal=1 fb-gpu=1 fb-bgra=1 gpu-dcvs=1 gpu-addon=1 gpu-owned-coherent=1 ci-mps=0`（默认 `gpu_backend = "native"`）；120 Hz 实机基准详见 [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md)
- **上游代码基线**：`UniXNU/NativeMetal` 分支 `feat/a740-bringup`（PR `#1`–`#18` 合入点 `e27eb323b04fa9c914827677c4e6a0851dbb6392`，其后已推送 `nm01`–`nm04a` 变基提交 `9cc52aebfe88761726d0b4e37b3d7eb4735fc74b` 与测试工具路径清理 `87877edc491c869bff5288178ee4d6609bce562b`；早期 PR 开发基线 `ed1ac63e`），Mesa 编译器锁版本 `85fda3b36405bcaea8bffc64aa4f2651dc90770d`
- **对标参考**：[README.md](README.md)（120 Hz 三档验收门槛）、[M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md)（`m2v` 实测帧率/延迟/内存基线）、[NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md)（`nm01`–`nm04a` 实机优化报告）

---

## 1. 当前总体状态

### 桌面渲染与核心应用正确性收敛（Phase 3 / Phase 4 功能闭环）

- 进度状态：已合并（`UniXNU/NativeMetal#1`–`#18` 共 18 个 PR 已合入 `feat/a740-bringup` `e27eb323`，并已基于该合入点完成 `nm01`–`nm04a` 120 Hz 优化迭代并推送至 `87877edc`；另有少量 macOS 27 选择器与 CoreImage SPI 增量改动待按需对齐）
- 验证结果：构建：通过（macOS 27.3 `arm64e` release 驱动包，`air_cache_entries = 296`，零 `m2v`/`Turnip` 运行时依赖）；单测：通过（各 PR 对应 Rust `metal-plan` / `pm4_a740_test` ASan+UBSan / 实 Mesa `test_air_v6_unit` ASan+UBSan / ObjC++ 语法检查全过）；实机：通过（`sheng` 单轮实机验证）
- 证据类型：单轮实机（功能/视觉核验 + 裸 Metal / CoreAnimation / CoreImage 硬件微测）；120 Hz 显示端量化帧率（`GopFramebuffer` `CTL_FLUSH` FPS / P50 / P95 / P99 / Wired 占用）**未记录**，列为 Phase 5 首要 TODO
- 结果：
  - 桌面全链路渲染正常：菜单栏透明、Dock 玻璃底板与全部图标、窗口圆角与阴影、音量 HUD、控制中心图标、Music 界面、Safari 网页与中文地址栏均无斜线、无空白方块、无缺失矢量。
  - 硬件微测通过：`MTLVertexFormatFloat2 -> float4` 中心像素读回 `(0.062500, -0.062500, 0.000000, 1.000000)`（匹配 Apple Silicon）；原生 `512×512` `CAShapeLayer`（默认及 `CA_DISABLE_GENERIC_SHADERS=1`）`inside_blue = 30172/30171`、`outside_nonwhite = 0`；`get_num_samples()` 在 `1× / 2× / 4×` 读回 `1.000 / 2.000 / 4.000`；`8 bpp` 私有纹理采样 `8/8` 格式通过；`CoreImage` 滤镜 `7/7` 非零；`32` 个自重叠帧缓冲读取三角形全部累加为 `32/255`；`300×150` 未对齐线性目标 `4× MSAA` 清除返回 `status 4`。
  - 系统健康：`WindowServer` `runs = 1`，驱动 `runtime-stderr.log` 0 报错，Safari/WebKit 统一日志 `ANGLE: ERR` **0 条**，`MTLFunctionStitching` / `Metal library creation failed` **0 条**，无新增 `.ips` 崩溃。
- 下一步：推进 `UniXNU/NativeMetal` 待合并 PR 合入与基线对齐，随后进入 Phase 5（120 Hz 量化基线采集与系统性性能优化）。

---

## 2. `UniXNU/NativeMetal` PR 合并汇总（`feat/a740-bringup`）

> 下表列出 `UniXNU/NativeMetal#1`–`#18` 全部 PR；均已通过双父合并链合入 `feat/a740-bringup`（含 2 笔合入后集成修复，总合入基线 `e27eb323b04fa9c914827677c4e6a0851dbb6392`），随后在其上推送了 `nm01`–`nm04a` 优化提交（`9cc52aeb` / `87877edc`）。

| PR | 范围 / 主题 | PR Head SHA | 进度状态 | 验证结果（构建 / 单测 / 实机） | 证据类型 / 备注 |
| --- | --- | --- | --- | --- | --- |
| [UniXNU/NativeMetal#1](https://github.com/UniXNU/NativeMetal/pull/1) | `fix(pm4,plan)`: Adreno 740 禁用 8 bpp 单平面 UBWC（对齐 Mesa `has_8bpp_ubwc=false`） | `d7806429a7dcddc20d693f6a22a3de5d6b7cd1d9` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（A8/R8 私有纹理 8/8 通过）；`#11` 内含同类改动 |
| [UniXNU/NativeMetal#2](https://github.com/UniXNU/NativeMetal/pull/2) | `fix(objc)`: 上报 `isFramebufferReadSupported` / `supportsProgrammableBlending` | `2d38833cb73d5602905541c7d364ea36e3f77d04` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（圆角遮罩恢复圆弧）；已与 `#12` 一并合入 |
| [UniXNU/NativeMetal#3](https://github.com/UniXNU/NativeMetal/pull/3) | `fix(objc)`: `newBufferWithBytesNoCopy:` 支持未页对齐指针与非整页长度 | `3699c2eeb00d70203627d2489e7c7ac07a161743` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（消除 `iconservicesagent` 270 次 `Could not make MTLBuffer`） |
| [UniXNU/NativeMetal#4](https://github.com/UniXNU/NativeMetal/pull/4) | `fix(objc)`: 未对齐 `constant` 缓冲暂存改为 `-commit` 时复制 | `b65246f1c8471052a1ddbc1d6d30d4d99f143da8` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（偏移 8 编码后写入通过；>256 KiB 截断见 §3） |
| [UniXNU/NativeMetal#5](https://github.com/UniXNU/NativeMetal/pull/5) | `fix(objc)`: 遵循每次绑定的采样器 LOD 钳制与偏置 | `d1e8a2098468cc390e308ffc8c5b956da1d55e69` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（`lodMaxClamp:0` 采样正确） |
| [UniXNU/NativeMetal#6](https://github.com/UniXNU/NativeMetal/pull/6) | `feat(objc)`: 支持平铺/UBWC 纹理间子矩形拷贝 | `1d8afae1737f425c0415d8b1880d3729464b28e6` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（私有 RGBA8 子矩形拷贝 `status 4`） |
| [UniXNU/NativeMetal#7](https://github.com/UniXNU/NativeMetal/pull/7) | `fix(objc)`: 接受含颜色附件但无片元函数的渲染管线 | `5ea415d1303c20bfeaac8c405bb8759304f16a22` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（RenderBox 前置检查失败 369 → 0，功能已由 `#11` 覆盖并以等价树合入） |
| [UniXNU/NativeMetal#8](https://github.com/UniXNU/NativeMetal/pull/8) | `fix(objc)`: 失败的命令缓冲区仍触发已编码事件 | `0db204507271129cd337ec027396389c3929a89f` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（防止事件等待方永久挂起） |
| [UniXNU/NativeMetal#9](https://github.com/UniXNU/NativeMetal/pull/9) | `feat(objc)`: 实现 Metal 3 动态顶点属性步长（`MTLBufferLayoutStrideDynamic`） | `57654319aaa1e93a6f4023206b881dcb2828dd59` | 已合并（`e27eb323`） | 构建：通过；单测：通过；实机：通过 | 单轮实机（动态步长三角形渲染通过） |
| [UniXNU/NativeMetal#10](https://github.com/UniXNU/NativeMetal/pull/10) | `perf`: 降低 Metal 前端、Bindless 与 PM4 提交 CPU 开销（社区提交） | `769191127f984b708f9de9f536e2451e12d664d2` | 已合并（`e27eb323`） | 构建：通过；单测：通过；A740 实机：随 `nm01`–`nm04a` 验证通过 | 芯片无关核心优化；A740 120 Hz 实测见 [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) |
| [UniXNU/NativeMetal#11](https://github.com/UniXNU/NativeMetal/pull/11) | `feat`: Adreno 750 支持、16 槽顶点输入、scoped submit、跨进程 `MTLSharedEvent` 等（社区提交） | `768806b1c9022f9c8824b14f3ab8a51a9ba997ef` | 已合并（`e27eb323`） | 构建：通过；单测：通过；A740 实机：随 `nm01`–`nm04a` 验证通过 | 叠在 `#10` 上；与 `#1`、`#7`、`#13`、`#16` 已统一冲突合入 |
| [UniXNU/NativeMetal#12](https://github.com/UniXNU/NativeMetal/pull/12) | `fix(pm4,plan)`: 帧缓冲读取自反馈 pass 设 `FLUSH_PER_OVERLAP_AND_OVERWRITE` | `f90e39359e34d3483c53b0a26ffa5fc847fdf8f7` | 已合并（`e27eb323`） | 构建：通过；单测：通过（PM4 ASan + `metal-plan` 20/20）；实机：通过 | 单轮实机（32 重叠三角形全像素 32/255）；`#2` 必需配套 |
| [UniXNU/NativeMetal#13](https://github.com/UniXNU/NativeMetal/pull/13) | `fix(pm4,plan,ffi)`: 未 16×4 对齐线性 MSAA 解析目标走 `store_cp_blit` 留 GMEM + 拒绝原因诊断 | `b044711c75039c496cfdcb41f62c6cf01a7c16bb` | 已合并（`e27eb323`） | 构建：通过；单测：通过（PM4 ASan + `metal-plan` 22/22）；实机：通过 | 单轮实机（`300×150` IOSurface 4× MSAA 清除 `status 4`）；`#11` 含同类改动 |
| [UniXNU/NativeMetal#14](https://github.com/UniXNU/NativeMetal/pull/14) | `fix(pm4,plan)`: 动态计算 A740 guardband + 对齐 `A8_UNORM` Sysmem A2D 清除到 DW3 | `bd5dde33b655570628514f71ccb48312ff6becc0` | 已合并（`e27eb323`） | 构建：通过；单测：通过（PM4 ASan + `metal-plan` 21/21）；实机：通过 | 单轮实机（桌面回归 + A8 掩码验证通过） |
| [UniXNU/NativeMetal#15](https://github.com/UniXNU/NativeMetal/pull/15) | `fix(air-to-nir)`: 大/不定长 `constant` 缓冲转只读 SSBO、支持 `fmedian3`、扩展指针预分析（v10） | `5f3fa7fac082074b858f2cc23fda06f86e484011` | 已合并（`e27eb323`） | 构建：通过（`-Werror`）；单测：通过（实 Mesa ASan 17/17）；实机：通过 | 单轮实机（桌面、CoreImage、Safari 回归通过） |
| [UniXNU/NativeMetal#16](https://github.com/UniXNU/NativeMetal/pull/16) | `fix(pm4,objc)`: `VFD_DEST_CNTL.WRITEMASK` 按着色器输入 `compmask` 编程 | `59acfdd83953a67974aa3debd75c4b6fda0969e6` | 已合并（`e27eb323`） | 构建：通过；单测：通过（PM4 ASan + ObjC 0 错）；实机：通过 | 单轮实机（根治 Safari/Music/音量 HUD/控制中心全屏斜线与缺失图标）；`#11` 含同类改动 |
| [UniXNU/NativeMetal#17](https://github.com/UniXNU/NativeMetal/pull/17) | `feat(air-to-nir,objc)`: 支持 `air.get_num_samples.i32/i16` 并按采样数（1/2/4）特化编译 | `57adcf19181a8220e1645005c5535bf11c4bdded` | 已合并（`e27eb323`） | 构建：通过（`-Werror`）；单测：通过（实 Mesa ASan 14/14 + ObjC 0 错）；实机：通过 | 单轮实机（`1/2/4` 读回精确，WebKit `ANGLE: ERR` 清零） |
| [UniXNU/NativeMetal#18](https://github.com/UniXNU/NativeMetal/pull/18) | `fix(objc,plan,ffi)`: 自有线性 RT 高度 4 行补齐、延迟 `set*StoreAction:` 与只读缓存回退 | `9007a2d34889ae4739c334531390a10aeb481682` | 已合并（`e27eb323`） | 构建：通过；单测：通过（`metal-plan` 23/23 + ObjC 0 错）；实机：通过 | 单轮实机（桌面回归通过） |

### 暂缓提交上游的本地基础改动（待与 `#10` / `#11` 合入后再对齐重放）

- **macOS 27 选择器补全 + 桌面像素格式扩展 + hangcheck 保持活 VM + CoreImage SPI 拼接门控**：其中可恢复 hangcheck 保持 SMMU VA 代次、扩展桌面像素格式、CoreImage DAG 拼接与 `os_unfair_lock` 锁替换在 `#10` / `#11` 中已有大面积交叉实现。待 `#10` / `#11` 结论明确后再做增量 diff 补提，避免制造大面积合并冲突。

---

## 3. 已确认负结果与系统边界（防重复排查）

1. **Adreno 740 不支持 8 bpp 单平面 UBWC**：
   - 基线：`UniXNU/NativeMetal` `ed1ac63e`；`sheng` Adreno 740，macOS 27.3 `26C5035r`。
   - 观测：私有 `A8Unorm`/`R8Unorm` 启用 UBWC 后采样全 0，且同命令缓冲区内会污染后续线性 R8 采样；锁版本 Mesa `85fda3b36405` 中 A740 `has_8bpp_ubwc = false`。
   - 边界：8 bpp 单平面格式固定走线性/TILE6_3，不进 UBWC（见 `#1`）。
2. **CoreAnimation 满屏斜线与缺失图标的根因是 VFD `WRITEMASK`，而非光栅序或动态步长**：
   - 基线：`#1`–`#9`、`#12` 已合入的本地集成构建；`sheng` Adreno 740。
   - 观测：仅修自重叠光栅序（`#12`）或动态步长（`#9`）均不能消除斜线；`MTLVertexFormatFloat2 -> float4 [[attribute(0)]]` 实测读回 `.z = 38.8428, .w = 0.2803`（SP 寄存器残留），系 `VFD_DEST_CNTL_INSTR.WRITEMASK` 被截断为格式宽度 `0x3` 导致 VFD 默认 `(0, 0, 1)` 写入被掩蔽。按 `compmask` 编程后彻底消除（见 `#16`）。
3. **未对齐 `constant` 缓冲暂存 > 256 KiB 限制**：
   - `#4` 将未对齐 `constant` 缓冲暂存推迟到 `-commit` 时复制，解决了编码后写入丢失，但受 256 KiB 数据块限制，读取 320,000 B 偏移仍会截断；需在后续改为按余数绑定替代大拷贝（见 §4 P2）。
4. **已证伪/非 GPU 根因（无需在图形驱动侧排查）**：
   - **AVIF 图片空白**：ImageIO 报 `AVIF initImage failed err=-39`（CPU / VideoToolbox 侧解码失败，非 Metal 驱动）。
   - **WindowServer 色彩矩阵报错**：`Failed to set ICC matrix/curve 0xE00002C7` 为显示色彩管理层，非 Metal 驱动。
   - **Music 播放无声**：旧版 Python sidecar `MusicKit.js` 报 `CONTENT_EQUIVALENT`，并非音频或 GPU 问题；切换 `UniXNU` `main`（`5659aef`，进程内 C++ EME 引擎）后已解除旧 sidecar 依赖。
   - **宿主机导入仅首次提交清缓存假设 / 三角带 `[[flat]]` 提供顶点假设 / IOSurface 读写后 CPU 改写污染假设**：均已在 `sheng` 上对照 Apple Silicon 实测证伪（全部 0 错）。

---

## 4. `NativeMetal` 性能优化与后续 TODO（Phase 5 / Phase 6）

> 已结合 [README.md](README.md) §4、 [M2V_REFERENCE_BASELINE.md](M2V_REFERENCE_BASELINE.md) 及社区 PR `#10` / `#11` 去重排序。每项优化落地须按 `CONTRIBUTING.md §4` 在 `sheng` 上以 `gpu-dcvs-min=8`（680 MHz）做交错 A/B 并输出显示端 `CTL_FLUSH` FPS、P50/P95/P99 与 Wired 内存对比。

### P0：120 Hz 量化基线建立与前端 CPU 提交税压降

- [x] **PERF-1（合入并实机验证 `UniXNU/NativeMetal#10` 及 `nm01`–`nm04a` 前端/PM4 压降）**
  - 进度状态：已完成（`#10` 已随 `e27eb323` 合入；后续在 `nm01`–`nm04a` 追加 IB2 抽离、`OPT-NM1` GMEM `[[color(0)]]`、不可变 PSO `CP_SET_DRAW_STATE`、`PERF-2` 4 MiB PM4 Ring Arena、不可变 RO 导入与 Draw Bundle FFI，已推送至 `9cc52aeb` / `87877edc`）
  - 实机结果：在 `sheng`（`gpu-dcvs-min=8`、`3048×2032 @ 120 Hz`）`nm04a` 实测 `obs5_blur_chain_3k_window` `119.36 fps`（`P50 8.32 / P99 9.07 ms`，`0%` dup），`obs5_fetch_blend_heavy` `2.474–2.502 ms`（P99 快于 `m2v` `2.35×`），Wired `1,207–1,617 MiB`、BO 峰值 `426 MiB`；完整数据见 [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md)。
- [x] **PERF-2（建立 `NativeMetal` 120 Hz 实机量化基线）**
  - 进度状态：已完成（已完成 `nm01`–`nm04a` 四轮 360 s `bot-debug` / `P1DISP01` / `Obs5Bench` 串联基线，见 [NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md](NATIVE_METAL_BRINGUP_REPORT_2026-11-30.md) 与 [reviews/NM04A_FINAL_AUDIT.md](reviews/NM04A_FINAL_AUDIT.md)；剩余 3 项桌面交互场景待 `nm04b` `OPT-NM2` A740 HW VSC 分箱收敛，人工真机应用复验待执行）

### P1：着色器冷启动编译延迟与内核提交/同步税

- [ ] **PERF-3（扩大离线预编译 AIR 种子库与跨进程共享缓存）**
  - 进度状态：待处理
  - 内容：当前冷启动时 RenderBox（`path_exterior`、`filter_blur`、`primitive_image`、`filter_distance`）、QuartzCore 特化着色器与 WebKit/ANGLE 常见 MSAA 着色器首次编译单条耗时约 1 s。扩展预编译种子语料覆盖高频桌面与浏览器着色器，并结合 `#11` / `#18` 完善沙盒进程只读系统缓存命中路径。
- [ ] **PERF-4（拆解全局着色器编译锁）**
  - 进度状态：待处理
  - 内容：排查并细化 `air-to-nir` / IR3 编译路径的全局互斥锁，避免多管线并行创建时串行阻塞主线程或 `WebKit.GPU`。
- [ ] **PERF-5（采用 Scoped Import 提交 ABI 与缩短 `commit` 持锁）**
  - 进度状态：待处理
  - 内容：在 Adreno 740 上对接并实测 `#11` 中的 `NativeAdrenoAbiSubmitScoped`（160 项作用域提交，自动回退 3104 B 旧 ABI）与 `HashMap` lease 去重；缩短 `-commit` 临界区，减少完成通知路径冗余系统调用。
- [ ] **PERF-6（跨进程 `MTLSharedEvent` 与超时等待语义）**
  - 进度状态：待处理
  - 内容：合入 `#11` 的 `IOSurfaceSharedEvent` 跨进程句柄支撑，并补全 `encodeWaitForEvent:value:timeout:` 超时处理，消除跨进程同步退化与 Safari/WebKit GPU 等待卡顿。

### P2：GPU 端 GMEM / UBWC / Pass Fusion / FP16 与内存长稳

- [ ] **PERF-7（GMEM 收尾屏障顺序与冗余 Resolve / Cache Maintenance 清理）**
  - 进度状态：待处理
  - 内容：审计 GMEM 收尾阶段 `CACHE_INVALIDATE7` 与 `CP_WAIT_MEM_WRITES` 的发射顺序，消除非必要 resolve 与多余 `CACHE_CLEAN` / `CP_WAIT_FOR_IDLE`。
- [ ] **PERF-8（Liquid Glass / QuartzCore GMEM 成本模型与合法 Pass Fusion 调优）**
  - 进度状态：待处理
  - 内容：针对 `3048×2032` 多层模糊链（`backdrop-filter`、窗口圆角阴影、桌面合成）调优 GMEM tile 成本模型与跨 pass 融合条件，对标 `m2v` `obs5_blur_chain_offscreen` `P50 2.26 ms`。
- [ ] **PERF-9（≥16 bpp 私有渲染目标 UBWC 写/采样闭环验证）**
  - 进度状态：待处理
  - 内容：在保持 8 bpp 禁用 UBWC（`#1`）前提下，核验 `BGRA8` / `RGBA16F` 等 ≥16 bpp 私有 RT 的 UBWC 压缩写入与采样带宽收益（硬件上限：Private 相对 Linear 快 `4.2×–7.1×`）。
- [ ] **PERF-10（Milestone 0B：排查 Adreno 740 FP16 吞吐未翻倍）**
  - 进度状态：待处理
  - 内容：定位硬件基线中 `alu_fp16_fma`（`746 GFLOPS`）未相对 `alu_fp32_fma`（`743 GFLOPS`）翻倍的根因（核查 `air-to-nir` fp16 类型保留、IR3 半精度打包与 OPP 频点）。
- [ ] **PERF-11（`constant` 缓冲余数绑定、16 槽顶点输入与协议补齐）**
  - 进度状态：待处理
  - 内容：以余数绑定替代未对齐 `constant` 缓冲暂存（解除 256 KiB 截断与额外拷贝 BO）；合入 `#11` 的 16 槽顶点输入（满足 ANGLE 需求）；评估并补齐遮挡查询与三次插值过滤。
- [ ] **PERF-12（内存压力治理与 Phase 6 长稳验收）**
  - 进度状态：待处理
  - 内容：完善 BO 池、Staging 与 IOSurface 导入 LRU 在内存压力下的主动裁剪；在 `sheng` 上完成 Phase 6 验收（空闲 10 min `wired ≤ +128 MiB`、100 次应用开关 `≤ +256 MiB`、2 小时混压、100 次 GPU reset 注入恢复、WebGL/WebGPU 与 H.264/HEVC/P010 视频播放）。
