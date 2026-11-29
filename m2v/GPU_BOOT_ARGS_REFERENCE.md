# `sheng` GPU 与显示启动参数参考

> **Language**: 简体中文 | [English](../en/m2v/GPU_BOOT_ARGS_REFERENCE.md)

本文档列出 `AdrenoMetal`、`Adreno740`、`GopFramebuffer` 与 `DarwinBoot` 提供的图形、显示与内存启动参数。所有默认开启的优化项均保留 `=0` 回退开关，用于在同一镜像上进行问题隔离与 A/B 对比。

## 1. 传递方式

通过内核 `boot-args` 传入参数，多个参数以空格分隔。示例：

```text
gpu-dcvs-min=8 m2v-inline=0 tu-autotune=0
```

## 2. `AdrenoMetal` / `metal2vulkan` / Turnip 参数

由 `AdrenoMetal/NativeAdrenoMetalPlugin.mm` 解析并转换为对应环境变量：

| 启动参数 | 默认状态 | 对应环境变量 | 作用 |
| --- | --- | --- | --- |
| `m2v-dyn-fb=0` | 默认开启 | `METAL2VULKAN_DYN_FEEDBACK_LOOP=0` | 关闭动态 feedback loop，回退静态 feedback 位 |
| `m2v-fe-dedup=0` | 默认开启 | `METAL2VULKAN_FE_DEDUP=0` | 关闭前端/运行时渲染状态值去重 |
| `m2v-pass-fusion=0` | 默认开启 | 取消 `METAL2VULKAN_PASS_FUSION` | 关闭同 CB 相邻安全 render encoder 融合 |
| `m2v-fb-inpass=0` | 默认开启 | 取消 `METAL2VULKAN_FB_INPASS` | 关闭 pass 内 `BY_REGION` 反馈屏障与懒启动 |
| `m2v-surface-use-cmdbuf=0` | 默认开启 | `METAL2VULKAN_SURFACE_USE_CMDBUF=0` | 回退 render-server IOSurface 计数到纹理生命周期（用于隔离 C2 问题） |
| `m2v-inline=0` / `m2v-inline-encode=0` | 默认开启 | 取消 `METAL2VULKAN_INLINE_ENCODE` | 关闭调用线程内联编码，恢复独立编码线程 |
| `m2v-lazy-staging=0` | 默认开启 | 取消 `METAL2VULKAN_LAZY_STAGING` | 关闭 staging 内存懒分配 |
| `m2v-trim-reserves=0` | 默认开启 | 取消 `METAL2VULKAN_TRIM_RESERVES` | 关闭空闲 reserve / `PlaceBlock` 内存回收 |
| `m2v-dontcare-store=0` | 默认开启 | `METAL2VULKAN_DONTCARE_STORE=0` | 关闭 `DONT_CARE` 末写消除 |
| `m2v-over-directional=0` | 默认开启 | `METAL2VULKAN_OVER_DIRECTIONAL=0` | 关闭 `Over` 影子纹理定向拷贝跳过 |
| `m2v-over-seed-skip=0` | 默认开启 | `METAL2VULKAN_OVER_SEED_SKIP=0` | 关闭基于 `IOSurfaceGetSeed` 与 `SurfaceGenTable` 的上传跳过 |
| `m2v-mac-family=0` | 默认开启 | `METAL2VULKAN_MAC_FAMILY=0` | 关闭 Mac GPU family 能力声明 |
| `m2v-wait-sched-surface=0` | 默认开启 | `METAL2VULKAN_WAIT_SCHED_SURFACE=0` | 关闭表面提交等待调度同步 |
| `m2v-msaa=1` | 默认关闭 | `NATIVE_METAL_SINGLE_SAMPLE=0` | 启用多采样（默认单采样） |
| `m2v-honest-samples=1` | 默认关闭 | `METAL2VULKAN_HONEST_SAMPLES=1` | 按实际支持上报采样数 |
| `tu-bo-cache-trim=0` | 默认开启 | 取消 `TU_DARWIN_BO_CACHE_IDLE_TRIM` | 关闭 Turnip 大 BO 去重缓存与空闲驱逐 |
| `tu-linear-exact-h=0` | 默认开启 | `TU_EXPLICIT_LINEAR_EXACT_HEIGHT=0` | 关闭采样线性纹理精确高度布局（`OPT-C`） |
| `tu-rt-h=0` / `tu-linear-exact-h-rt=0` | 默认开启 | 取消 `TU_EXPLICIT_LINEAR_EXACT_HEIGHT_RT` | 关闭 `COLOR_ATTACHMENT` 精确高度布局 |
| `tu-autotune=0..4` | 默认 `profiled` | `TU_AUTOTUNE_ALGO` / `TU_AUTOTUNE_FLAGS` | `0` 回退 `bandwidth`；`2` 为 `profiled+tune_small`；`3` 为 `bandwidth+big_gmem`；`4` 为 `prefer_gmem` |
| `tu-cb=0` | 默认开启 | `tu_allow_concurrent_binning=false` | 关闭 A7xx 并发 binning |
| `tu-fbc=0` | 默认开启 | `tu_enable_fast_border_color_for_undefined_formats=false` | 关闭硬件快速 border color |

## 3. `Adreno740` 内核驱动参数

| 启动参数 | 默认值 | 作用 |
| --- | --- | --- |
| `gpu-maint-scoped=0` | `1`（开启） | 关闭按提交清单局部缓存维护（回退全表） |
| `gpu-maint-all=1` | `0`（关闭） | 强制全表缓存维护，同时禁用 `gpu-maint-scoped` 与 `gpu-impw-seed-skip` |
| `gpu-impw-seed-skip=0..2` | `1` | 控制已导入表面 CPU 缓存刷写跳过策略（`0` 关闭，`1`/`2` 开启） |
| `gpu-status-page=0` | 开启 | 关闭只读共享 fence/status 页（回退 `GetStatus` 陷入） |
| `gpu-fence-wake=0` | 开启 | 关闭硬件中断驱动 fence 唤醒 |
| `gpu-pool=0` | `1`（开启） | 关闭内核内存池复用 |
| `gpu-dcvs-min=N` | 按板级配置 | 设定最低 GPU OPP 档位；SM8550-AB `gpu-dcvs-min=8` 对应 `680 MHz` |

## 4. `GopFramebuffer` 与 `DarwinBoot` 参数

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

## 5. 观测与诊断参数

以下参数默认关闭，仅用于性能剖析或故障复现：

| 启动参数 | 作用 |
| --- | --- |
| `phase1-obs=1` | 开启轻量观测环（`GopFramebuffer` 与 `AdrenoMetal`） |
| `phase1-stamps=1` | 配合 `phase1-obs=1` 采集短时 GPU 时间戳 |
| `phase1-sh=1` | 配合 `phase1-obs=1` 采集冷启动着色器编译语料 |
| `phase1-im-detail=1` | 记录 `>256 KiB` 的 `IC3` 影子拷贝明细 |
| `m2v-cpu-prof=1` | 开启单帧 CPU 录制分段剖析 |
| `diag=1` / `gpu-trace=1` | 开启完整诊断与追踪（会引入额外开销，不用于正式帧率测量） |
