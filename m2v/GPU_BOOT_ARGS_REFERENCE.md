# `sheng` GPU 与显示启动参数参考

> **Language**: 简体中文 | [English](../en/m2v/GPU_BOOT_ARGS_REFERENCE.md)

本文档列出 `AdrenoMetal`、`Adreno740`、`GopFramebuffer` 与 `DarwinBoot` 提供的图形、显示与内存启动参数。所有默认开启的优化项均保留 `=0` 回退开关，用于在同一镜像上进行问题隔离与 A/B 对比。

> [!NOTE]
> 标注 **`[待合入]`** 的参数或收紧后的默认值仅存在于集成开发分支（`CrossDarwin/*` `integrate/prs-2026-12-01` 或对应的上游 Draft PR），尚未合入 `UniXNU/*:main`。

## 1. 传递方式

通过内核 `boot-args` 传入参数，多个参数以空格分隔。示例：

```text
gpu-dcvs-min=8 m2v-inline=0 tu-autotune=0
```

## 2. `AdrenoMetal` / `metal2vulkan` / Turnip 参数

由 `AdrenoMetal/NativeAdrenoMetalPlugin.mm` 解析并转换为对应环境变量：

| 启动参数 | 默认状态 | 对应环境变量 | 作用 |
| --- | --- | --- | --- |
| `m2v-ds-native=1` | Uke本地原型默认关闭 | `NATIVE_METAL_DS_NATIVE=1` | 选择Turnip版本化原生分离DS接口，需query接受；值型标记NativeAdrenoMetal.ds-native等价 |
| `m2v-ds-shared=0` | Uke本地候选默认开启 | `NATIVE_METAL_DS_SHARED=0` | 关闭首次配对共用D32S8存储；旁置标记`NativeAdrenoMetal.ds-shared-disabled`等价 |
| `m2v-ds-prune=0` | Uke本地候选默认开启 | `NATIVE_METAL_DS_PRUNE=0` | 回退分离深度／模板动作与区域裁剪；进程启动时固定 |
| `m2v-ds-continue=0` | Uke本地候选默认开启 | `NATIVE_METAL_DS_CONTINUE=0` | 关闭同CB相邻组合附件延迟回写 |
| `m2v-ds-feedback=1` | Uke本地候选默认关闭 | `NATIVE_METAL_DS_FEEDBACK=1` | 开启原生深度／模板feedback对照；Uke性能待验 |
| `m2v-dyn-fb=0` | 默认开启 | `METAL2VULKAN_DYN_FEEDBACK_LOOP=0` | 关闭动态 feedback loop，回退静态 feedback 位 |
| `m2v-ds-prune=0` | 默认开启 `[待合入]` | `NATIVE_METAL_DS_PRUNE=0` | `[待合入]`（[AdrenoMetal#81](https://github.com/UniXNU/AdrenoMetal/pull/81) / 集成分支）关闭分离 depth/stencil 冗余传输裁剪 |
| `m2v-ds-continue=0` | 默认开启 `[待合入]` | `NATIVE_METAL_DS_CONTINUE=0` | `[待合入]`（[AdrenoMetal#81](https://github.com/UniXNU/AdrenoMetal/pull/81) / 集成分支）关闭分离 depth/stencil 续接优化 |
| `m2v-ds-shared=1` / `=0` | 默认关闭 `[待合入]` | `NATIVE_METAL_DS_SHARED=1` / `0` | `[待合入]`（[AdrenoMetal#82](https://github.com/UniXNU/AdrenoMetal/pull/82) / 集成分支）可选启用共享 depth/stencil 存储（也支持 `NativeAdrenoMetal.ds-shared` / `NativeAdrenoMetal.ds-shared-disabled` 标记；显式关闭优先于开启） |
| `m2v-ds-native=1` | 默认关闭 `[待合入]` | `NATIVE_METAL_DS_NATIVE=1` | `[待合入]`（[UniXNU#338](https://github.com/UniXNU/UniXNU/pull/338) / 集成分支）实验开关：仅向运行时请求版本化原生分离 D/S 路径（也支持 `NativeAdrenoMetal.ds-native` 标记）；不自动启用未注册的 Mesa 编译器补丁 |
| `m2v-ds-feedback=1` | 默认关闭 `[待合入]` | `NATIVE_METAL_DS_FEEDBACK=1` | `[待合入]`（[AdrenoMetal#81](https://github.com/UniXNU/AdrenoMetal/pull/81) / 集成分支）可选启用原生 depth/stencil 反馈对照路径（也支持 `NativeAdrenoMetal.ds-feedback` 标记） |
| `m2v-fe-dedup=0` | 默认开启 | `METAL2VULKAN_FE_DEDUP=0` | 关闭前端/运行时渲染状态值去重 |
| `m2v-pass-fusion=0` | 默认开启 | 取消 `METAL2VULKAN_PASS_FUSION` | 关闭同 CB 相邻安全 render encoder 融合 |
| `m2v-fb-inpass=0` | 默认开启 | 取消 `METAL2VULKAN_FB_INPASS` | 关闭 pass 内 `BY_REGION` 反馈屏障与懒启动 |
| `m2v-surface-use-cmdbuf=0` | 默认开启 | `METAL2VULKAN_SURFACE_USE_CMDBUF=0` | 回退 render-server IOSurface 计数到纹理生命周期（用于隔离 C2 问题） |
| `m2v-inline=0` / `m2v-inline-encode=0` | 默认开启 | 取消 `METAL2VULKAN_INLINE_ENCODE` | 关闭调用线程内联编码，恢复独立编码线程 |
| `m2v-lazy-staging=0` | 默认开启 | 取消 `METAL2VULKAN_LAZY_STAGING` | 关闭 staging 内存懒分配 |
| `m2v-trim-reserves=0` | 默认开启 | 取消 `METAL2VULKAN_TRIM_RESERVES` | 关闭空闲 reserve / `PlaceBlock` 内存回收 |
| `m2v-reserve-idle-ms=N` | 未设（运行时默认；集成分支 `[待合入]` 改为 `2000`） | `METAL2VULKAN_RESERVE_IDLE_MS=N` | 设定空闲 reserve 回收超时（毫秒） |
| `m2v-reserve-low-water-mb=N` | 未设（运行时默认） | `METAL2VULKAN_RESERVE_LOW_WATER_MB=N` | 覆盖 reserve 回收低水位（MiB） |
| `m2v-purge-age-ms=N` | 未设 `[待合入]` | `NATIVE_METAL_PURGE_AGE_MS=N` | `[待合入]` 覆盖可回收资源老化阈值（毫秒） |
| `m2v-import-idle-ms=N` | 未设 `[待合入]` | `NATIVE_METAL_IMPORT_IDLE_MS=N` | `[待合入]` 覆盖外部导入资源空闲回收阈值（毫秒） |
| `m2v-dontcare-store=0` | 默认开启 | `METAL2VULKAN_DONTCARE_STORE=0` | 关闭 `DONT_CARE` 末写消除 |
| `m2v-over-directional=0` | 默认开启 | `METAL2VULKAN_OVER_DIRECTIONAL=0` | 关闭 `Over` 影子纹理定向拷贝跳过 |
| `m2v-over-seed-skip=0` | 默认开启 | `METAL2VULKAN_OVER_SEED_SKIP=0` | 关闭基于 `IOSurfaceGetSeed` 与 `SurfaceGenTable` 的上传跳过 |
| `m2v-mac-family=0` | 默认开启 | `METAL2VULKAN_MAC_FAMILY=0` | 关闭 Mac GPU family 能力声明 |
| `m2v-wait-sched-surface=0` | 默认开启 | `METAL2VULKAN_WAIT_SCHED_SURFACE=0` | 关闭表面提交等待调度同步 |
| `m2v-msaa=1` | 默认关闭 | `NATIVE_METAL_SINGLE_SAMPLE=0` | 启用多采样（默认单采样） |
| `m2v-honest-samples=1` | 默认关闭 | `METAL2VULKAN_HONEST_SAMPLES=1` | 按实际支持上报采样数 |
| `tu-bo-cache-trim=0` | 默认开启 | 取消 `TU_DARWIN_BO_CACHE_IDLE_TRIM` | 关闭 Turnip 大 BO 去重缓存与空闲驱逐 |
| `tu-bo-cache-tight=0` | 默认开启 `[待合入]` | 调整 `TU_DARWIN_BO_CACHE_MAX_MB` 与 `TU_DARWIN_BO_CACHE_MAX_BO_MB` 默认值 | `[待合入]` 关闭集成分支收紧后的 Turnip BO 缓存默认上限（合成器 `WindowServer`/`backboardd` `24/8 MiB`、其余进程 `4/2 MiB` 回退到上游 `48/16` 与 `16/8 MiB`；显式数值参数优先生效） |
| `tu-bo-cache-max-mb=N` | 未设（上游默认 `48`/`16`；集成分支 `[待合入]` 为合成器 `24` / 其余 `4`） | `TU_DARWIN_BO_CACHE_MAX_MB=N` | 显式覆盖 Turnip BO 缓存总上限（MiB，覆盖 `tu-bo-cache-tight`） |
| `tu-bo-cache-max-bo-mb=N` | 未设（上游默认 `16`/`8`；集成分支 `[待合入]` 为合成器 `8` / 其余 `2`） | `TU_DARWIN_BO_CACHE_MAX_BO_MB=N` | 显式覆盖 Turnip 单个可缓存 BO 上限（MiB，覆盖 `tu-bo-cache-tight`） |
| `tu-linear-exact-h=0` | 默认开启 | `TU_EXPLICIT_LINEAR_EXACT_HEIGHT=0` | 关闭采样线性纹理精确高度布局（`OPT-C`） |
| `tu-rt-h=0` / `tu-linear-exact-h-rt=0` | 默认开启 | 取消 `TU_EXPLICIT_LINEAR_EXACT_HEIGHT_RT` | 关闭 `COLOR_ATTACHMENT` 精确高度布局 |
| `tu-autotune=0..4` | 默认 `profiled` | `TU_AUTOTUNE_ALGO` / `TU_AUTOTUNE_FLAGS` | `0` 回退 `bandwidth`；`2` 为 `profiled+tune_small`；`3` 为 `bandwidth+big_gmem`；`4` 为 `prefer_gmem` |
| `tu-cb=0` | 默认开启 | `tu_allow_concurrent_binning=false` | 关闭 A7xx 并发 binning |
| `tu-fbc=0` | 默认开启 | `tu_enable_fast_border_color_for_undefined_formats=false` | 关闭硬件快速 border color |
| `m2v-cmd-batch=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_CMD_BATCH=1` | `[待合入]` N1 实验开关：启用前端 POD 渲染命令批处理与语义去重（实机 A/B 暂缓中） |
| `m2v-single-consumer=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_SINGLE_CONSUMER=1` | `[待合入]` N1 实验开关：启用单消费线程直编与内联提交 |
| `m2v-async-pso=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_ASYNC_PSO=1` | `[待合入]` G1 实验开关：启用受限并发异步管线状态编译 |
| `m2v-caps-strict=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_CAPS_STRICT=1` | `[待合入]` G1 实验开关：启用严格单采样能力一致性回答 |
| `m2v-pass-fusion-v2=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_PASS_FUSION_V2=1` | `[待合入]` N2 实验开关：启用批内扩展 Pass 融合 |
| `m2v-desc-opt=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_DESC_OPT=1` | `[待合入]` N2 实验开关：启用 Vulkan 绑定与 push-constant 优化 |
| `tu-gmem-qual=1` | 默认关闭 `[待合入]` | `TU_DARWIN_GMEM_QUAL=1` | `[待合入]` N2 实验开关：对合格大面积 2–4 draw Pass 启用 GMEM 剖析准入（保留 `no_linear_height4_pad` 守卫） |
| `m2v-block-reuse=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_BLOCK_REUSE=1` | `[待合入]` N3 实验开关：启用 `m2v` 设备内存块按 fence 退休复用 |
| `m2v-block-reuse-cap-mb=N` | 合成器 `32` / 其余 `12` `[待合入]` | `METAL2VULKAN_BLOCK_REUSE_CAP_MB=N` | `[待合入]` 设定 `m2v` 块复用缓存上限（MiB；合成器指 `WindowServer`/`backboardd`） |
| `m2v-upload-ring=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_UPLOAD_RING=1` | `[待合入]` N3 实验开关：启用每 CB 持久上传环 |
| `m2v-upload-ring-kb=N` | 合成器 `2048` / 其余 `512` `[待合入]` | `METAL2VULKAN_UPLOAD_RING_KB=N` | `[待合入]` 设定每 CB 持久上传环大小（KiB；合成器指 `WindowServer`/`backboardd`） |
| `m2v-import-reuse=1` | 默认关闭 `[待合入]` | `TU_DARWIN_IMPORT_REUSE=1`（并设 `TU_DARWIN_IMPORT_CACHE_*`） | `[待合入]` N3 实验开关：启用 Turnip 外部导入 BO/VA 复用（比较 17 成员导入身份结构含 `version`/`reserved`，合成器上限 `48/8 MiB`、其余 `16/4 MiB`） |
| `m2v-pressure-poll=1` | 默认关闭 `[待合入]` | `METAL2VULKAN_PRESSURE_POLL=1` | `[待合入]` N3 实验开关：启用低空闲内存轮询回退触发缓存回收 |
| `tu-lazy-cache=1` | 默认关闭 `[待合入]` | `TU_DARWIN_LAZY_CACHE=1` | `[待合入]` Turnip 实验开关：将导入的着色器缓存对象延迟至首次使用时再上传 |
| `tu-prime-raw=1` | 默认关闭 `[待合入]` | `TU_DARWIN_PRIME_ARCHIVE=1` | `[待合入]` macOS `ShaderCacheWorker` 专用实验开关：归档预热编译后的 Turnip 着色器对象 |
| `m2v-native-2d=1` | 默认关闭 `[待合入]` | `TU_DARWIN_NATIVE_2D=1` | `[待合入]` N4.1 实验开关：启用 Turnip 共置 2D BGRA8 原生执行路径与每队列提交仲裁器 |

## 3. `Adreno740` 内核驱动参数

| 启动参数 | 默认值 | 作用 |
| --- | --- | --- |
| `gpu-maint-scoped=0` | `1`（开启） | 关闭按提交清单局部缓存维护（回退全表） |
| `gpu-maint-all=1` | `0`（关闭） | 强制全表缓存维护，同时禁用 `gpu-maint-scoped` 与 `gpu-impw-seed-skip` |
| `gpu-impw-seed-skip=0..2` | `1` | 控制已导入表面提交期 CPU 缓存刷写跳过策略：`0` 关闭，`1` 跳过合格只读提交的 `WorkSubmit` clean，`2` 进一步扩展到合格写入提交（所有模式均保留 `WorkComplete` `dc civac`） |
| `gpu-import-coherent-exp=0..3` | `0`（关闭）`[待合入]` | `[待合入]` N3 实验开关：`1` 仅影子审计，`2` 保留非一致 PTE 并对合格单属主非扫描写入提交跳过冗余 `WorkSubmit` clean，`3` 为 WB-IS 预留入口（在跨 VM 与显示所有权可撤销前仍保持写入导入非一致并沿用模式 2 维护策略；`[walk]` 页表 clean 保持开启） |
| `gpu-status-page=0` | 开启 | 关闭只读共享 fence/status 页（回退 `GetStatus` 陷入） |
| `gpu-fence-wake=0` | 开启 | 关闭硬件中断驱动 fence 唤醒 |
| `gpu-pool=0` | `1`（开启） | 关闭内核内存池复用 |
| `gpu-dcvs-min=N` | 按板级配置 | 设定最低 GPU OPP 档位；SM8550-AB `gpu-dcvs-min=8` 对应 `680 MHz` |

## 4. `GopFramebuffer`、`DarwinBoot` 与内存参数

| 启动参数 | 默认值 | 作用 |
| --- | --- | --- |
| `vsync=N` | `60`（板级可设 `120`） | 设置面板刷新率（Hz，有效范围 `1..240`） |
| `gop-vsync-pll=0` | `1`（开启） | 关闭 VSync PLL 锁定 |
| `gop-latch-2stage=0` | `1`（开启） | 关闭 2 级 PLL `latchTimer` |
| `gop-timed-present=1` | `0`（关闭） | 开启按时间戳呈现 |
| `legacy-swap-time=0` | `1`（开启） | 关闭 `kLegacySwapInfoTime` 写入 |
| `legacy-frame-info=0` | `1`（开启） | 关闭 `FrameInfo` 回调上报 |
| `early-retire=0` | `1`（开启） | 关闭提前退休路径 |
| `payload-disk-outside=0` | 开启 | 禁止 `DarwinBoot` 将 `DARWIN_INPUT_PAYLOAD_DISK` 移至低窗口之外 |
| `outside-bs=0` | 开启 `[待合入]` | `[待合入]` 禁止 `DarwinBoot` 回收低窗口外 `BsCode`/`BsData`/`Loader` 区间 |
| `outside-splash-tail=0` | 开启 `[待合入]` | `[待合入]` 禁止 `DarwinBoot` 回收活动帧缓冲保护区之后的 splash 尾部内存 |
| `outside-unused-pil=1` | `0`（关闭）`[待合入]` | `[待合入]` 实验开关：允许 `DarwinBoot` 回收未使用的非 macOS PIL 区间（保留 `/reserved-memory` 与 `/memreserve/`） |
| `ramblock-seed-prune=0` | 开启 `[待合入]` | `[待合入]` 禁止 `RamBlock` 在直连持久化叠加挂载后裁剪被遮蔽的 Data seed 页 |
| `wifi-dma-mib=N` | `96`（`48..128`）`[待合入]` | `[待合入]` 调整 WCN7850 Wi-Fi DMA 窗口大小（上游默认 `128`；传 `128` 回退旧值） |
| `diag-keep-staging=1` | `0`（关闭）`[待合入]` | `[待合入]` 诊断导出完成后保留约 `48–50 MiB` 暂存缓冲（集成分支默认成功后释放） |

## 5. 观测与诊断参数

以下参数默认关闭，仅用于性能剖析或故障复现：

| 启动参数 | 作用 |
| --- | --- |
| `phase1-obs=1` | 开启轻量观测环（`GopFramebuffer` 与 `AdrenoMetal`） |
| `phase1-stamps=1` | 配合 `phase1-obs=1` 采集短时 GPU 时间戳 |
| `phase1-sh=1` | 配合 `phase1-obs=1` 采集冷启动着色器编译语料 |
| `phase1-im-detail=1` | 记录 `>256 KiB` 的 `IC3` 影子拷贝明细 |
| `m2v-cpu-prof=1` | 开启单帧 CPU 录制分段剖析 |
| `diag=1` | 开启整栈诊断遥测与导出（引入额外开销，不用于正式帧率测量） |
| `gpu-trace=1` | 开启 GPU 追踪并设置 `SHENG_GPU_TRACE`（引入额外开销，不用于正式帧率测量） |
| `diag=1` / `gpu-trace=1` | 开启完整诊断与追踪（会引入额外开销，不用于正式帧率测量） |

## Uke 板级输入提频

| 参数 | 默认 | 作用与解析位置 |
| --- | --- | --- |
| `cpufreq-hid-boost` | `1` | Uke `package/CpuFreqProbe.cpp` 将真实按键、键盘和触摸板报告计入已有 CPU boost 窗口；排除周期 idle tick。`=0` 恢复仅按触摸活动延长窗口。 |

该参数来自 `UniXNU/UniXNU-sheng@09c206be27343ba899bba76bc861b66bae979ecf`，Uke 保留本板 SM7675 频率表、CPU 映射及 MMIO 资源。

Uke原生深度／模板feedback对照也可由插件旁只读标记`NativeAdrenoMetal.ds-feedback`开启，以保持A/B相同的999B CommandLine；默认包不带此标记。

共用存储候选的对照标记按首字节读取：`ds-shared-disabled=0`启用共用、`=1`关闭；包中两态始终显式列出。addon安装保留未列出的Data文件，仅省略标记无法复位旧选择。宿主回归覆盖同文件1→0复位。

资格包可显式写NativeAdrenoMetal.ds-native-probe=1，只在原神进程的设备创建时运行一次逐位GPU自检并记录syslog结果；干净包须写0。原型私有GPU路径待实机资格，已通过的Khronos层回归对应ABI缺失时的标准回退。
