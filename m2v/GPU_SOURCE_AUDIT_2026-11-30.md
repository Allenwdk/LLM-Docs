# Uke 全局零额外复制源码审查

| 维度 | 记录 |
| --- | --- |
| 状态 | 源码／规范审查完成；真实发命令函数的宿主录制探针通过；原生分离DS接口与GPU验证待实现 |
| 适用平台 | Xiaomi Pad7／SM7675／Adreno732／iPadOS27.0.1 24A446 |
| 当前实现 | `AdrenoMetal@5bd0467ee6b4e16315a8bef42586c324ca5bca42`，桥接`e3009fb70273a3c5e15c93f98f27c9cab012940f`；运行时`27ce2141f2d0585c99b40d5dc2e6db26` |
| Turnip | Mesa `85fda3b36405bcaea8bffc64aa4f2651dc90770d`，工作树diff SHA-256 `04ee01583de1c362d5749351d396650b1ad4b7bd533c9c36a20981b5f9fcbc6a`，与C包profile相同 |
| 工作范围 | 本次只研究及宿主探针，不改生产代码、默认构建输入或设备；无新增代码PR |

## 结论

| 目标 | 可行性 |
| --- | --- |
| 普通optimal D32／S8在已使用、换搭档时也不合并／回写 | 有原生分离绑定路线；需新接口与完整状态模型，随后做Adreno732实测 |
| 所有Metal格式、任意导入布局均0搬运 | 当前栈不提供统一实现；线性渲染、外部行距／绑定与格式转换需要布局约束、另行实现或物化 |

零拷贝指兼容层额外像素搬运。正常附件读写、应用明确blit／resolve、GMEM加载／存储与CPU缓存维护分开统计。

## 关键证据

| 位置 | 源码事实 |
| --- | --- |
| `tu_image.cc:36`／`:51` | D32S8拆为Z32_FLOAT和S8_UINT两个FDL平面 |
| `tu_image.cc:312` | 分别形成depth／stencil base、pitch、layer stride |
| `tu_cmd_buffer.cc:760` `tu6_emit_zs` | 深度、模板分别写独立BASE／PITCH／ARRAY_PITCH，模板启用separate_stencil |
| Adreno XML `a6xx.xml:2487`／`:2524` | 两个独立64位地址寄存器，A7xx模板另有tilemode字段 |
| `tu_cmd_buffer.cc:8210` | 动态渲染当前只保存一个common DS view；上层需改为两个来源 |
| m2v `pass.rs` | 不同DS view触发拒绝；`targets()`有depth时省略stencil，原生分离分支必须重新追踪两图 |
| `tu_formats.cc:323`／`fd6_layout.c:165` | 当前驱动不支持线性D/S sysmem附件，D/S mip保持tiled |
| `tu_knl_darwin.cc:1637`／`:2630` | sparse绑定入口未实现，has_sparse=false，现有栈无法直接用稀疏别名拼接 |

宿主探针提取真实`tu6_emit_zs`函数，以外围状态／命令录制替身运行3组非相邻64位平面地址和独立pitch，深度字段不随模板变化；禁用附件分支也通过。函数SHA-256：`6b18a04f17a4c6302b426a1576a288238de3a193341b727f1cdf4b35d3656a46`。探针验证字段选择，未执行GPU绘制；BO驻留、清除、LRZ／UBWC及最终像素进入后续门禁。

## 推荐接口模型

```mermaid
flowchart LR
    D[原深度图与BO] --> P[非拥有的原生配对描述]
    S[原模板图与BO] --> P
    P --> R[Turnip分离DS绑定]
    D --> DS[原深度采样描述符]
    S --> SS[原模板采样描述符]
```

| 契约 | 要求 |
| --- | --- |
| 能力与入口 | 显式版本化私有能力／入口，不伪报标准Vulkan能力、不向标准动态渲染传不合规范的view |
| 资源 | 两个原图保留身份、mip／layer、BO与heap lease，不迁移像素、不改在途描述符 |
| 图形状态 | 逐aspect保存Load／Store／Clear、真实格式、行距、UBWC、LRZ及GMEM槽；同步二级命令和resolve |
| 依赖与驻留 | runtime追踪两个图像，包含源BO、元数据和物理重叠；两面grants／view／内存保留到实际GPU完成 |
| 性能 | 原地采样仍需feedback及屏障；保留GMEM／sysmem选择，恢复LRZ／UBWC后再交付性能候选 |

## 已排除的快捷方法

| 方法 | 结论 |
| --- | --- |
| 两个不同view直接送标准vkCmdBeginRendering | 违反VkRenderingInfo 06085 |
| 仅启用separateDepthStencilLayouts | 只允许同图像两面不同layout，不改变附件同view约束 |
| 仅启用maintenance7 | separateDepthStencilAttachmentAccess是读改写规则，不是独立图像绑定；Turnip报告false的原因涉及D24S8，不能推广为D32硬件禁止 |
| 只改两个BASE或删复制 | 清除／加载存储／LRZ／驻留／同步仍按原组合图解释，未形成完整功能 |
| DISJOINT plane接口 | Vulkan多平面YCbCr与D/S aspect不同，不能直接用plane0／plane1替代depth／stencil |
| sparse拼虚拟地址 | Darwin尚无绑定实现；即使补齐，也须满足别名格式、tile形状、页与mip tail规则 |

## 实现门禁

1. 最小原型：两个已写入的D32／S8原图，直接渲染、读写后采样和换搭档；合并／回写计数为0，逐位回读一致。
2. 完整状态：UBWC／LRZ、GMEM／sysmem、BO驻留、提前释放、反序提交、跨队列event／fence与二级命令。
3. 扩展矩阵：heap／别名、不同mip／尺寸／layer、MSAA／resolve；未覆盖情况给明确原因。
4. Uke实机：与C固定场景交错对照，采集实际直接／回退计数、字节、帧时间P50／P95／P99及GPU时间。

## 规范来源

- [VkRenderingInfo：06085](https://docs.vulkan.org/refpages/latest/refpages/source/VkRenderingInfo.html)
- [Separate depth/stencil layouts](https://docs.vulkan.org/refpages/latest/refpages/source/VK_KHR_separate_depth_stencil_layouts.html)
- [Maintenance7](https://docs.vulkan.org/features/latest/features/proposals/VK_KHR_maintenance7.html)
- [Sparse alias一致性](https://docs.vulkan.org/spec/latest/chapters/sparsemem.html)
- [VkImagePlaneMemoryRequirementsInfo](https://docs.vulkan.org/refpages/latest/refpages/source/VkImagePlaneMemoryRequirementsInfo.html)
- [线性颜色附件扩展范围](https://docs.vulkan.org/refpages/latest/refpages/source/VK_NV_linear_color_attachment.html)
