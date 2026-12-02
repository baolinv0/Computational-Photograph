# 高分辨率恢复、生成与编辑：4K SR 的技术演进与竞争路线

版本：v0.1｜建立与核验：2026-12-02｜主主题 T03｜连接 T02 / T04 / T05 / T06 / X01  
性质：用户请求的主题调研与历史 backfill；不作为新增论文通知。证据为原论文选定方法、实验、附录和官方工程记录；未运行模型、未独立复现。

目录：[核心判断](#核心判断) · [调研计划与范围](#调研计划与范围) · [问题边界](#问题边界) · [阶段演进](#阶段演进) · [当前竞争路线](#当前竞争路线) · [生成与编辑的交叉](#生成与编辑的交叉) · [数据与评价](#数据与评价) · [成果与成本](#成果与成本) · [完整方案回忆](#完整方案回忆) · [判断与开放瓶颈](#判断与开放瓶颈) · [身份纠错与覆盖](#身份纠错与覆盖) · [References](#references)

## 核心判断

**4K SR 已从“把低清图变大”发展为一个联合问题：缺失信息如何推断、整张大图如何分配计算、细节如何受控，以及怎样证明新增细节符合原图。** 演进由多条路线汇合，并不是 CNN → Transformer → Diffusion 的单向替代。

三个问题必须分开：

1. **能输出多少像素？** 插值、分块、重建网络、扩散都能输出 4K。
2. **这些像素之间有什么有效关系？** 全局构图、局部纹理、邻接边界、重复结构和视频时序需要不同的信息通路。
3. **新增细节依据什么？** 真实观测、高清参考、原始高清源图、生成先验和文本提示的证据强度不同。

当前主视图保留四条空间计算路线，控制、数据、评价作为横向层：

| 路线 | 记忆锚点 | 主要价值 | 主要边界 |
|---|---|---|---|
| 低分辨率计算、末端重建 | ESPCN → 移动 NPU SR | 低延迟、确定性、易部署 | 严重未知退化和不可辨识细节 |
| 局部生成、重叠融合及上下文协调 | StableSR / Kandinsky ImageSR 2.0 | 大图可运行、复用生成先验 | 跨块结构、内容漂移和重复计算 |
| 渐进放大、全图结构与局部语义协同 | MagnifiQ | 把大倍率任务拆成更容易的阶段 | 前级幻觉被后级强化、caption 成本 |
| 压缩表示、稀疏交互、整图生成 | OP4KSR / FlashVSR+ | 同时处理大图关系并控制资源 | 压缩损失、位置外推、局部与全局信息交换 |

箭头 ESPCN → 移动 NPU 表示长期机制延续的综合归纳，非所有挑战方法都直接继承 ESPCN。其他路线之间为竞争/互补。

本页补足 SR 的技术演进与跨任务计算机制；不替代以下既有正文：

- [高效生成恢复](efficient-generative-restoration.md)：少步训练目标与潜空间路线。
- [手机高分辨率编辑](https://github.com/baolinv0/CameraPaper/blob/main/trend_analysis/functions/mobile-high-resolution-editing.md)：产品与端侧编辑问题。
- [非配准导引恢复](unaligned-guided-restoration.md)：真实参考、遮挡与对齐。
- [LR 锚定的偏好优化](lr-anchored-real-isr-preference-optimization.md)、[文字事实保真](scene-text-faithfulness-and-reasoning.md)：真实性与控制的专门分支。

## 调研计划与范围

本次先恢复 Computational-Photograph 的协议、registry 两个现存集合、总图、专题索引，并检索 CameraPaper 的同问题正文。随后平行推进三条证据线：基础 SR 历史、当前 4K 恢复、相邻高分辨率生成/编辑；最后按问题和机制合并，不按团队或月份机械分组。

| 步骤 | 问题 | 完成条件 |
|---|---|---|
| 统一定义 | 4K 指输出尺寸、训练尺寸、整图处理还是端侧能力？ | 明确输入输出、倍率、任务与硬件 |
| 回溯历史 | 每一代解决哪一个瓶颈？ | 查原论文/官方实现，区分直接继承与共同机制 |
| 当前路线比较 | 一步、分块、渐进、压缩和稀疏分别改变什么？ | 比较完整链路，不只比较 NFE |
| 相邻领域 | 生成、编辑、视频有哪些可借鉴的信息通路？ | 说明已有迁移及尚未验证的接口 |
| 数据和评价 | 细节来自哪里、指标实际测什么？ | 区分真实配对、合成退化、偏好与实例保真 |

覆盖至 2026-12-02 可访问的原始材料。历史代表不是穷尽列表；日期默认记录已核验 arXiv v1，若会议更早则另列。当前重点论文读取到方法/表格；MultiDiffusion、ScaleCrafter、PixArt-Σ、DiffBIR、SeeSR、FlashVSR 初版等仅作已核验摘要级机制锚点。完整阅读边界见末尾可搜索证据索引。

## 问题边界

### 4K 不是一个统一任务

| 名称 | 实际输入 → 输出 | 是否有目标区域的真实高清证据？ | 主要成功标准 |
|---|---|---|---|
| 合成退化 SR | 已知下采样 LR → HR | 测试有配对 GT，推理不提供 GT | 重建误差、运行成本 |
| 真实世界单图 SR | 未知模糊/噪声/压缩 LR → HR | 通常只有不完整低清观测 | 结构与身份保持、自然度、鲁棒性 |
| 参考/多帧 SR | LR + 参考/多帧 → HR | 可能有额外采样和细节，但有配准/遮挡风险 | 参考收益、错误参考抑制、真实细节 |
| 高分辨率编辑 | 高清原图 + 指令 → 高清编辑图 | 原图保留区已有真实高清细节 | 指令执行、保留区不变、对应关系 |
| 高分辨率生成 | 文本/布局/参考 → 高清图 | 无唯一自然场景 GT | 语义满足、全局一致、局部真实感 |

UHD 3840×2160 为 8.29 MP；4096×4096 为 16.78 MP。两者经常都被称为 4K，后者像素量约为前者两倍。1024²→4096² 是每边 ×4、像素 ×16；720×1280→2160×3840 是每边 ×3。倍率、目标尺寸和原图长宽比应分别记录。

“原生 4K 数据”“原生 4K 训练”“整图 4K 恢复”“4K 输出”“手机 4K 推理”分别表示数据来源、训练计算范围、推理计算范围、输出尺寸和部署证据，不可互相替代。网络内局部 attention 不等于独立切图；VAE 分块解码也不等于恢复主干分块。

### 计算为什么会突然变难？

在固定 latent 压缩倍数 f、token patch 边长 p 和模型宽度下，图像 token 数近似：

```math
N = HW/(fp)^2, \qquad C_{dense\ attention} \propto N^2.
```

从 1024² 到 4096²，N 增加 16 倍，稠密注意力的成对交互项增加约 256 倍；卷积/MLP、显存读写、VAE 等并不都按 256 倍增长。FlashAttention 减少中间矩阵存储与访存，不自动改变稠密 attention 的二次计算项；结构稀疏、线性 attention、token 压缩则改变被计算的内容。

因此少步与高分辨率效率是两个变量：减少网络调用次数后，每次调用的空间规模、解码和数据搬运仍可能支配总成本。

## 阶段演进

以下阶段时间重叠，表示主要问题进入研究中心的顺序，不表示旧路线失效。

| 阶段 | 主要解决的问题 | 代表工作 | 机制演进 | 遗留瓶颈 |
|---|---|---|---|---|
| 2014–2017 | 学习 LR→HR 重建，并减少放大后的昂贵运算 | SRCNN、ESPCN、EDSR、DIV2K | 端到端卷积；LR 特征计算；PixelShuffle；深残差 | 主要针对已知退化，纹理易平滑 |
| 2016–2021 | 像素准确之外的自然纹理；真实照片退化失配 | SRGAN、ESRGAN、RealSR、BSRGAN、Real-ESRGAN | 感知/对抗损失；实采配对；复杂合成退化 | 好看与真实细节不相同；设备和退化覆盖有限 |
| 2019–2023 | 高分辨率数据不足、远距离结构利用不足 | DIV8K、UHDSR4K/8K、SwinIR、HAT、LIIF | UHD benchmark；窗口与跨窗口关系；连续坐标解码 | 原生大图数据不等于整图训练；任意尺寸不等于任意真实细节 |
| 2021–2024 | 用更大图像先验处理强退化 | SR3、LDM、StableSR、DiffBIR、SeeSR、SUPIR | 条件扩散、latent、冻结生成先验与输入控制 | 多步、先验幻觉、VAE损失、局部条件失配 |
| 2023–2025 | 缩短恢复路径与压缩整个执行器 | ResShift、SinSR、OSEDiff、InvSR、AdcSR | 改桥接路径；蒸馏；LQ latent 起点；学习起始状态；模块剪除 | 一步仍可能是大模型、多块、多解码 |
| 2025–2026 | 在真实大画布上组织上下文、细节和完整预算 | 4KLSDB、OP4KSR、MagnifiQ、DreamSR、Kandinsky 2、FlashVSR+、Mobile AI | 数据/表示/空间策略/位置编码/控制/系统共同设计 | 事实保真、长尾细节、跨尺度校准、端侧持续运行 |

### 第一阶段留下的机制仍然有效

SRCNN 在目标分辨率做卷积；ESPCN 把主体计算留在 LR，最后重排通道形成空间像素。EDSR 强化残差重建和高质量图源。今天手机 NPU 的低延迟 SR 仍大量沿用“LR 计算＋末端上采样”的原则，再加结构重参数化、量化与算子适配。[ESPCN](https://arxiv.org/abs/1609.05158) 的原实时证据为 1080p，不是 4K；[EDSR](https://arxiv.org/abs/1707.02921) 使用小块训练，不能因为 DIV2K 图像是 2K 就称为整图高分辨率训练。

**判断：** 轻量重建路线没有被生成模型淘汰；它保留了低延迟和低生成自由度这一明确位置。

### 第二阶段把“恢复什么”与“怎么训练”分开了

SRGAN/ESRGAN 通过感知与对抗学习提升自然纹理；RealSR 用真实光学变焦获取配对；BSRGAN/Real-ESRGAN 改造合成退化覆盖。数据机制与网络机制可以独立贡献收益。[Real-ESRGAN](https://arxiv.org/abs/2107.10833) 的重要性之一正是：不必每次更换基础执行器，训练分布本身可以改变真实输入表现。

[Perception–Distortion Tradeoff](https://arxiv.org/abs/1711.06077) 刻画给定条件下的可达边界，并非宣称任意两模型间提高自然度必然降低 PSNR。更关键的区分是：输出分布更像自然照片，不代表每一张图上的字、脸和纹理都符合原场景。

### 第三阶段：4K 不是到扩散模型之后才出现

[DIV8K](https://www.research-collection.ethz.ch/entities/publication/9535ac6e-9215-4bdc-9dc7-0c717247aaa0) 在 2019 年已服务于大倍率 SR；[Benchmarking Ultra-High-Definition Image Super-Resolution](https://github.com/HDCVLab/UHD4K_UHD8K) 在 ICCV 2021 提供 4K/8K 数据与多退化设置。因此近期工作声称填补 4K 空白时，须说明是**生成式恢复、真实退化、大规模数据还是整图系统**的哪一种空白。

[SwinIR](https://github.com/JingyunLiang/SwinIR) 和 [HAT](https://arxiv.org/abs/2205.04437) 扩大可利用关系；[LIIF](https://arxiv.org/abs/2012.09161) 用局部特征与连续坐标表示任意尺寸输出。前者不等于免费获得全局关系，后者也不改变低清输入的信息上限。

### 第四阶段：生成先验把能力上限与约束问题一起带入 SR

SR3 从条件像素扩散研究恢复，LDM 把生成转到压缩 latent；StableSR 等借用预训练图像先验再用 LQ 条件约束输出。SUPIR 进一步扩大模型、数据与语义先验。这里的“高分辨率”须核查原实验：SR3 主要是自然图 64→256、人脸 64→512 及级联到 1024，不能追溯改写为原生 4K 系统。

[StableSR](https://arxiv.org/abs/2305.07015) 已有逐步重叠块融合和质量/保真控制；[InvSR 官方实现](https://github.com/zsyOAOA/InvSR) 已明确提供 1K→4K 分块参数。新工作若仅能生成大文件，价值有限；若处理了跨块语义、微结构、成本或可控性，则有独立增量。

### 第五阶段：先减少步数，再减少每一步和周边系统的负担

直接继承有证据的链包括：

- ResShift → SinSR：对恢复扩散路径进行单步蒸馏，原方法均为潜空间实现。
- SeeSR 的 DAPE → OSEDiff：复用退化感知语义组件，不代表整个系统同一方法。
- OSEDiff → AdcSR：后者直接压缩蒸馏前者，移除/替换 encoder、prompt/text、time 等组件，并剪枝主干和 decoder。
- ESRGAN → Real-ESRGAN：沿用生成器基础并改造退化与训练。

这些关系见各原文 Related Work / Method；它们与“按发表先后连箭头”不同。[OSEDiff](https://arxiv.org/html/2406.08177v1) 与 [AdcSR](https://arxiv.org/html/2411.13383v1) 的历史小图计时不作为本页 4K 速度证据。

## 当前竞争路线

### 1. 空间处理与信息来源

| 路线 | 输入/输出与监督 | 推理与控制 | 适用条件 | 强简单替代与主要失败 |
|---|---|---|---|---|
| LR 网格重建 | LR→HR；像素/感知配对监督 | CNN/窗口模型；末端放大；量化部署 | 退化受控、实时或低延迟优先 | 插值+锐化、轻量 SR；复杂真实退化受限 |
| 独立局部生成 | LR块→HR块；生成先验+恢复配对 | 多块、重叠融合；噪声/细节控制 | 显存受限、大图任意尺寸 | 固定 tile baseline；重叠只缓解接缝，未必协调远处语义 |
| 上下文协调的分块 | 局部 LR＋全局/局部语义→HR | 多尺度/跨块条件、逐步融合 | 局部内容与全图 caption 不同 | 同 caption 全图条件；局部语义仍可能错 |
| 渐进全图处理 | LR→1K→2K→…；高效全图 backbone | 分阶段恢复，局部文字路由 | 大倍率、质量优先、可容忍工具成本 | 同骨干直接放大；前级错误反复强化 |
| 压缩 latent 整图 | LR→整幅4K；配对/分布/伪影损失 | 压缩器＋位置适配＋少步/稀疏计算 | 全局关系重要且预算足够 | 相同 backbone 分块；压缩丢失细节、周期伪影 |

额外观测是横向输入轴：参考、多帧或编辑原图可以与这些路线组合，但需要对齐、可见性和置信控制；错参考也会引入错误细节。

后两列是综合评审，不声称统一基准已确定胜负。这里没有把“分块/整图”与“窗口/稀疏 attention”混为一类：MagnifiQ 的局部化主要位于文本 cross-attention，其余网络仍处理完整 latent；FlashVSR+ 的局部时空 attention 属网络内部结构。

### 2. 当前代表的准确位置

| 工作及首传 | 主增量 | 在地图上的位置 | 价值判断 |
|---|---|---|---|
| [OP4KSR](../papers/arxiv-2605.13457.md)，2026-05-13 v1 | F16 整图一步恢复＋RoPE/自相关伪影抑制 | T03/X01，Engineering maturity / Boundary refinement | GO-E：整图系统与伪影诊断；压缩细节仍有限 |
| [DreamSR](../papers/arxiv-2605.15682.md)，2026-05-15 v1 | 主干全局 prompt 与局部 ControlNet 条件协调 | T03/T02，Supporting evidence / Boundary refinement | PROBE：局部条件对齐，非已证 4K 保真领先 |
| [4KLSDB](../papers/arxiv-2605.24762.md)，2026-05-23 v1 | 高分辨率图源、清洗和多模型基准 | T05/T03/X01，Supporting evidence | GO-E：数据资产；合成 LR 与原生整图训练分开 |
| [MagnifiQ](../papers/arxiv-2608.14543.md)，2026-08-14 v1 | 高效全图算子、渐进放大、局部文本路由 | T03/T02/X01，Bridge / Boundary refinement | PROBE：质量取向系统；更多阶段可离参考更远 |
| [FlashVSR+](../papers/arxiv-2610.17552.md)，2026-10-13 v1 | 局部/全局混合 attention、reward 蒸馏与显存调度 | T03/X01/T04，Engineering maturity | GO-E：消费 GPU 空间整图 4K 视频；非实时 |
| [DetailScale-SR](../papers/arxiv-2611.24212.md)，2026-11-18 v1 | 恢复适配与连续细节条件分开学习 | T03/T02/T04，Boundary refinement | GO-E：控制接口；专门 4K 成本证据未核到 |
| [Qwen-Image-HD](../papers/arxiv-2611.32736.md)，2026-11-24 v1 | 局部训练、全局历史缩略图与边界条件 | T03/T02/X01，Engineering maturity / Bridge | GO-E：高分辨率生成系统，SR 接口待验证 |
| [Kandinsky ImageSR 2.0](../papers/model-kandinsky-imagesr-2-0.md)，官方首发日待核 | 每 tile 一步、无运行时文字网络、编译/量化部署 | T03/X01，Engineering maturity | GO-E：可用工程 release；没有虚构 arXiv 身份 |

表中的裁决限定于对应价值，不代表现有系统应一律替换。列出的公开时间早于本次整理；本轮为 backfill 和重新核验，不作新研究推送。

### 3. 三个值得记住的技术区别

**整图不等于没有局部性。** OP4KSR 用高压缩表示减少 token，FlashVSR+ 用大量局部交互和少量全局交互。全图输入只是开始，关键是哪些信息真正交换，以及表示中是否保住需要的细节。

**分块不等于只能简单拼接。** StableSR 每步融合；DreamSR 协调局部/全局语义；Qwen-HD 使用历史缩略图与高清邻边。融合像素、共享语义和共享空间状态是不同层次。

**单步不等于一次完整调用。** Kandinsky 2 每块一次网络，整张 4K 包含多个 tile；DetailScale 的直接标量控制和可选双分支 Detail-CFG 成本不同；Agent 再增加候选和验证调用。

### 4. 细节控制成为独立横向层

DetailScale-SR 固定低清输入，第一阶段适配 SR LoRA，第二阶段冻结恢复路径并学习标量到注意力条件的映射。RTV 平滑目标与原 HR 插值构成连续监督。它不是首个可控 SR：StableSR 已提供质量/保真控制；它的新意是尝试让控制变量更专指细节偏好。[原文 §3–4](https://arxiv.org/html/2611.24212v1)

当前证据支持一条可调节的输出族，不支持“高细节端更忠实”或“所有图上同一数值表示相同细节量”。文字提示中可能直接包含正确字符，必须与从模糊像素中辨认字符分开。Kandinsky 的 timestep/creativity 控制属于另一种实现；控制机制有相似目标，不据此认定直接继承。

## 生成与编辑的交叉

### 1. 高分辨率生成的四个阶段

| 时间/代表 | 原问题 | 机制 | 对 SR 的启发与边界 |
|---|---|---|---|
| 2023 MultiDiffusion / ScaleCrafter | 固定尺度生成器扩大画布时结构重复、资源增加 | 局部扩散协调；U-Net 感受野调整 | 提供拼块/外推工具，不自动保证观测保真 |
| 2023–2024 DemoFusion / HiDiffusion | 局部块缺少全局布局，直接升尺度不稳 | 渐进放大、低分辨率残差/全局视图；动态特征分辨率 | 结构先稳定、细节后生成；早期错误也可能传递 |
| 2024–2025 PixArt-Σ / SANA / Diffusion-4K / UltraFlux | 原生大图 token、表示细节与训练数据共同受限 | KV 压缩、深压缩AE、线性注意力、wavelet监督、RoPE外推 | 降计算与保细节要共同优化，不能只看采样步数 |
| 2026 Qwen-Image-HD | 全图4K训练贵，局部纹理易出现周期模式 | 1K目标tile＋历史thumbnail＋高清邻边＋共享画布坐标 | 全局摘要/局部证据分工，接入 SR 尚须 LR 约束 |

[DemoFusion](https://arxiv.org/abs/2311.16973) 已把 MultiDiffusion 作为基础，原实验说明普通显卡可生成大图，但存在内容重复且耗时高。[SANA](https://arxiv.org/html/2410.10629v3) 同时改 AE、attention、采样与系统；F32 对 F8 的空间 latent 数减少 16 倍，但 F32P1 对 F8P2 的 DiT token 只减少 4 倍，不能混算。

[Diffusion-4K](https://arxiv.org/html/2503.18352v1) → [UltraFlux](https://arxiv.org/html/2511.18050v1) 的 F16 VAE 是经原文确认的组件继承；OP4KSR 又明确使用 UltraFlux 先验。这是一条实际发生的生成→恢复迁移。高压缩新增的周期伪影和细节损失也随之成为恢复任务的瓶颈。

### 2. Qwen 的 4K 工作为什么相关？

Qwen-Image-HD 将大画布分块生成，每个目标 tile 读取已生成部分的低分辨率全局历史，以及上方/左侧高清边界；各条件映射到统一画布坐标。历史 thumbnail 的未来区域为空白，**不是先生成一张完整布局草图**。串行和 wavefront 并行还存在质量/延迟权衡。[原文 §3–4](https://arxiv.org/html/2611.32736v1)

这对 SR 有明确机制启发：局部块需要知道自己在整张图中的位置，且同时需要宏观结构与边界细节。但 Qwen-HD 以文本生成图像，没有证明加入 LR 测量后即可忠实恢复。应记录为 T03/X01 的技术 Bridge，而不是因为标题无 SR 就排除，也不是放进普通 SR PSNR 排行。

### 3. 编辑比单图 SR 多一份可利用信息

| 编辑路线 | 实际输入 | 已验证机制 | 不能直接转移的部分 |
|---|---|---|---|
| MobilePicasso | 原图、编辑指令 | 低分辨率编辑、latent 投影、上下文保留分块 SR | 手机上可完成；SR阶段没有显式回注原始HR源图细节，不代表强编辑语义和高清微细节全部原生处理 |
| ScaleEdit | 高清源图、低清源图、低清编辑图 | 源图细节变换与编辑轨迹协同、块间同步 | 主要定量1K/2K，8K定性；不能写成大规模真实4K结论 |
| EditBridge | 高清源图＋低清编辑结果 | 源—目标对应决定稀疏跨图 attention，桥接细化 | 模块耗时不是整个编辑链；对应失败会带错细节 |
| FLASH | 高清源图/目标状态＋1K语义分支 | 全局语义与高清局部交互、跨分辨率去噪对齐 | 1K分支未必看见小字；25.3×attention加速不是同倍E2E |
| BluePixel | 高清源图＋指令 | 深压缩表示、SFT/RL/蒸馏、源图锚定 | 模型延迟和Agent候选循环成本不同 |

详见既有 [CameraPaper 手机高分辨率编辑正文](https://github.com/baolinv0/CameraPaper/blob/main/trend_analysis/functions/mobile-high-resolution-editing.md) 与原文：[MobilePicasso](https://arxiv.org/html/2510.06295v1)、[ScaleEdit](https://arxiv.org/abs/2511.19945)、[EditBridge](https://arxiv.org/abs/2608.18063)、[FLASH](https://arxiv.org/abs/2611.04416)、[BluePixel](https://arxiv.org/abs/2610.19882)。

**综合推断：** 编辑保留区已有高清像素，优先回收它们是合理的信息使用；单图 SR 对应高频可能根本没被记录，只能在观测、外部参考与先验之间分配信任。因此“编辑→参考SR”比“编辑→任意盲SR”的接口更直接；尚未验证的组合不能写成已运行系统。

### 4. 视频带来的共同经验

SeedVR2 用一步对抗后训练和自适应窗口；FlashVSR 研究流式局部计算与轻量 decoder；FlashVSR+ 加入少量全局交互和 reward 引导蒸馏。它们是同一问题上的竞争/延续线索，只有作者明确引用与采用时才称直接方法继承。

[SeedVR2 v2](https://arxiv.org/html/2506.05301v2) 说明降到一步后 VAE 可以支配成本；[FlashVSR+ 附录 B](https://arxiv.org/html/2610.17552v1) 把 KV-cache 传输纳入 4K 实测。可借给单图系统的是完整链路成本分解、局部/全局交互与轻量解码。视频还额外涉及遮挡、运动、跨帧细节一致和缓存状态；不能以静态图片无接缝替代时序检验。

## 数据与评价

### 数据路线也有自己的演进

| 数据/基准 | 解决的问题 | 必须保留的边界 |
|---|---|---|
| DIV2K（2017） | 高质量监督图源与标准SR | 图源分辨率不等于训练整图；常用合成下采样 |
| DIV8K（2019） | 更高分辨率/极大倍率SR | 细节源丰富不代表LR是实际拍摄 |
| UHDSR4K/8K（ICCV2021） | 专门的4K/8K恢复benchmark | 不是2026才出现4K SR评价；本文本轮只核官方入口/摘要/概述 |
| RealSR / DRealSR | 真实光学、设备和空间变化 | 配准、设备覆盖和成像差异仍限制GT解释 |
| 4KLSDB（2026） | 大规模高分辨率源图和多任务验证 | 129,484训练＋2,000验证＋1,984测试；合成LR、裁块训练不能升格为真实整图配对 |
| Aesthetic-4K / MultiAspect-4K | 生成用原生细节、画幅和caption | 生成图源不自动成为真实SR退化基准 |
| VINS-120K | 高分辨率编辑数据 | 约25K原生视频对＋95K放大编辑对，不全是原生4K GT |
| HR-Bench（2024） | MLLM能否理解4K/8K细节与关系 | 高分辨率感知问答，不是SR质量或保真排行榜 |

[4KLSDB](https://arxiv.org/html/2605.24762v1) 的跨模型改进是有价值的数据证据，但数据规模、清洗、细节分布与额外训练预算要分开归因；并非全部指标均改善。[VINS-120K](https://nju-pcalab.github.io/projects/VINS-120K/) 的混合来源说明：以“4K数据量”统计而不区分真实高频来源，会掩盖监督质量差异。

### HR-Bench 应放在哪里？

本轮核验到的 HR-Bench 来自 [Divide, Conquer and Combine](https://arxiv.org/abs/2408.15556)，首传 2024-08-28。它测 MLLM 在高分辨率图像中的感知理解，提出分块感知、文本记忆和全局组合。它对 SR/编辑的意义在于：**评价器先要看得见局部证据，再谈是否能判断恢复正确。** 这属于评价输入与证据组织层，不能作为 SR 生成质量的直接结论。

### 建议采用多轴评价，而非统一“质量分”

| 轴 | 要回答的问题 | 能支持的证据 | 常见误读 |
|---|---|---|---|
| 观测与GT一致性 | 结构、字符、身份是否仍相符？ | 合适配准的GT、已知算子一致性、专门文字/身份测试 | 把PSNR低全解释成“更有感知质量” |
| 感知自然度 | 看起来是否像自然照片？ | 人评、NR-IQA、分布指标 | 把自然纹理当成原场景真实纹理 |
| 局部高频 | 是否有细节、伪影、重复条纹？ | 原尺寸crop、频谱、边界和小字 | 将噪声、锐化或虚构纹理当有效细节 |
| 全局关系 | 对象、布局、长线条与跨块结构是否一致？ | 全图检查、关系任务 | 只看crop，漏掉全局错误 |
| 视频一致性 | 纹理是否闪烁、传播错误是否积累？ | 对齐后的时序指标、人评 | 只逐帧计算IQA |
| 系统预算 | 实际等待多久、占多少资源？ | 指定硬件端到端、显存、P95/热/功耗 | 用NFE、FLOPs或kernel倍速代替全链 |

[True Detail Restoration](https://arxiv.org/abs/2203.08923) 早已强调字符/数字/脸等真实细节问题；[Evaluating and Preserving High-level Fidelity](https://arxiv.org/html/2512.07037v1) 又把高层语义变化显式标注。后者来自筛选的合成退化案例，不能用其错误比例推断真实照片中的自然发生率。

缩小整张4K后评分会丢掉高频；只评局部会丢掉结构。全局和局部的结论不同可能是测量对象不同，并非某个指标自动无效。生成的纹理数量、感知偏好与实例真实性分别评价。

## 成果与成本

以下为作者/官方实测，不是本次复现；不同任务与硬件之间不作速度排名。

| 系统 | 输入→输出/规模 | 硬件与配置 | 报告结果 | 测量与质量边界 |
|---|---|---|---|---|
| OP4KSR v1 Table5 | 1024²→4096²；一步、恢复主干空间整图 | 单H20 | 5.75s；32.88GB | 比较基线先验/分块方式不同；高压缩细节仍受限 |
| Kandinsky ImageSR 2.0 当前native release | 1024²→4096²；1024输出tile，25%重叠 | H100 80GB、BF16、tile batch1、compiled DiT+decoder+FA3 | 4.04s；9.35GiB峰值PyTorch分配 | 包括结果回CPU，不含warmup/编译/PNG；每块一步；优化表PSNR是对自身BF16输出，不是真GT保真 |
| Mobile AI 2026 INT8冠军 | 720×1280→2160×3840，×3 | Snapdragon 8 Elite Gen 5 NPU | 4.33ms | 模型测量、DIV2K/bicubic协议；不代表相机全链或复杂真实退化 |
| MobilePicasso | 低清语义编辑→4K | Snapdragon 8 Gen 2 NPU | 42.0s端到端；1.15GB峰值 | 对比为同机IP2P直接高分辨率分块方案；非与所有当前模型通用比较 |
| FlashVSR+ Turbo / Base | 4K视频、89帧、空间不切块 | RTX4090 24GB＋CPU KV offload/prefetch | 90s / 177s墙钟 | 传输计入；不是4K实时视频 |
| MagnifiQ 默认quality配置 | 渐进至4096²，多阶段、每级多步 | H100；附录Table4 | 393s：caption243、去噪114、其他36 | 大倍率/质量取向；不能与不同输入倍率的一步系统作统一榜 |

来源：[OP4KSR Table5](https://arxiv.org/html/2605.13457v1)、[Kandinsky 优化记录](https://github.com/kandinskylab/kandinsky-image-sr/blob/main/docs/optimizations.md#native-resolution-release)、[Mobile AI](https://arxiv.org/abs/2611.00963)、[MobilePicasso Table3](https://arxiv.org/html/2510.06295v1)、[FlashVSR+ AppendixB](https://arxiv.org/html/2610.17552v1)、[MagnifiQ AppendixC](https://arxiv.org/pdf/2608.14543v1)。

另有三个不能混写的速度口径：Diffusion-4K 的2.42s是每step；FLASH的25.3×是attention；EditBridge的61.10s含对应prior估计，但不宜直接当低清编辑＋高清细化总链。SANA的笔记本约1s对应1024²而非4096²。

**现在已经做到：** 轻量合成SR在手机NPU毫秒级4K输出，生成式4K图像在指定服务器GPU数秒到分钟范围运行，消费24GB显卡可完成特定空间整图4K视频，高分辨率编辑可通过分工走到手机。**还没有共同证明：** 这些配置同时实现未知退化下的事实保真、任意文字身份准确、跨设备稳定及低功耗持续运行。

## 完整方案回忆

这是文献机制的组合视图，非宣称已经验证的统一系统，也不记录私人项目状态。

### 在线推理层

```mermaid
flowchart TD
    A["观测、目标尺寸与细节偏好"] --> B["退化与可用证据"]
    B --> C["LR重建执行器"]
    B --> D["分块或渐进生成执行器"]
    B --> E["压缩表示整图执行器"]
    C --> F["全图、局部与事实验收"]
    D --> F
    E --> F
    F --> G["输出、保持或回退"]
```

三种执行器是可选竞争路线，不要求全部串联。控制变量包括放大倍率、保真/细节强度、空间交互方式、语义条件、tile overlap和预算。高清参考或多帧只有在真实存在且匹配可信时才提供额外观测。

### 离线数据与训练层

高质量图源或真实配对 → 明确退化/配准和目标来源 → 训练恢复能力 → 按需要做少步蒸馏、分布/感知学习、结构压缩或细节条件学习 → 独立测试真实退化、局部事实与跨分辨率行为。

目标可能由像素GT、摄影偏好、文字指令或用户细节条件定义，必须标明。强简单基线是相同输入与预算下的插值/轻量重建、Real-ESRGAN或强重建网络、固定tile生成器；不能用较弱旧backbone单独证明新控制机制。

### Agent 控制层

[4KAgent](https://arxiv.org/html/2507.07105v1) 是工具选择、候选生成与反馈控制的代表；它增加策略层，不是自动新增一种像素恢复主干。原文多数实验使用两张RTX4090，Fast4K选项并未用于报告实验。DIV4K50是50张HQ中心裁4096²后合成退化；不能把全部26个任务benchmark都称为原生4K真实性基准。

Agent 层的成本包括诊断、caption、工具、候选数、judge、回滚与重试。分开检查：

- **可达性**：执行器及其参数域内是否能产生正确结果。
- **可发现性**：策略能否在有限调用预算内找到它。
- **可选择性**：judge能否正确识别，而非只喜欢更强纹理。

“生成器可组合”“评价器分数更高”和“完整闭环已验证”是三个不同结论。当前文献尚未共同验证把本页全部组件接成的系统。

## 判断与开放瓶颈

### 旧判断如何更新

| 原判断 | 新证据与条件 | 现在判断 |
|---|---|---|
| 4K主要靠分块跑起来 | OP4KSR的F16整图、FlashVSR+混合交互、Kandinsky成熟tile执行 | 整图和分块都在发展，比较重点是表示/信息/总成本 |
| 少步就能解决高分辨率速度 | SeedVR2的VAE、MagnifiQ的caption、Kandinsky的编译收益 | NFE只是乘子之一，优化重点会迁移 |
| 更丰富纹理就是更好SR | DetailScale控制谱、MagnifiQ渐进反例、独立真实性任务 | 自然度、偏好与事实正确应分别控制和评价 |
| 4K生成和SR只在输出尺寸上相似 | Diffusion-4K→UltraFlux→OP4KSR；语义路由/分块/位置机制 | 存在真实机制迁移；测量约束仍决定恢复任务边界 |
| 高分辨率编辑等于低清编辑后SR | ScaleEdit/EditBridge/FLASH利用高清源图 | 保留区细节回收与新区域生成应分工 |

这些是有限代表证据上的综合判断，尚不足以称整个领域已达共识。

### 最值得继续观察的五个瓶颈

1. **压缩表示的细节上限。** VAE把什么丢掉了，后续是重建还是生成？应单独看小字、边缘、规则图案、肤质，而不只看平均rFID。
2. **全局结构与局部证据交换。** 简单融合可以消接缝，未必消语义错误。高分辨率系统需要同时处理局部真实性与远距离关系。
3. **训练分辨率与监督来源。** 原生HQ、放大数据、合成退化、真实采集各自提供什么证据；大量crop是否充分训练跨块行为。
4. **细节偏好的可校准性。** 一个全局标量能否跨场景、跨倍率保持同义；如何防止“多细节”变成过锐、假纹理或文字变化。
5. **完整系统的质量—成本边界。** 字幕/语义工具、VAE、缓存传输、候选和评估必须进入同一预算账本；服务器秒级与手机持续低功耗是不同目标。

行动层面保留轻量重建、固定分块生成和强整图生成作为不同成本/真实性边界的代表；新增高分辨率表示与输入证据路线的比较。当前没有共同证据要求放弃非生成式SR或把所有任务改成Agent。

### 五个记忆锚点

- ESPCN：主体计算先留在低分辨率。
- Real-ESRGAN：训练退化分布能决定实际可用性。
- StableSR/OSEDiff：先验、观测与采样路径是三个变量。
- OP4KSR/MagnifiQ：整图压缩与渐进语义是竞争的空间策略。
- DetailScale/编辑源图：细节要多少和细节从哪里来，应独立回答。

## 身份纠错与覆盖

- **DetailScale-SR** 已在 2026-11-20 周报和registry.records归档；本轮保留首次覆盖，不标“首次发现”。首次只检查registry.items会产生错误漏收判断，因此本轮跨两个集合去重。
- **Mobile AI 4K SR** 已在2026-11-06覆盖。原论文摘要“Full HD→4K”与表格720×1280→2160×3840、×3不一致，本页按明确表格尺寸记录。
- **FLASH** 同一arXiv身份2611.04416，准确题名为 *Efficient and Faithful High-Resolution Image Editing with Sparse Cross-Resolution Denoising*；旧卡题名保留为纠错轨迹，不另建对象。
- **Kandinsky ImageSR 2.0** 是已核验官方模型/工程release；独立论文ID与最早官方公开日未核到，日期置空，不用二手新闻填补。
- **Qwen-Image-HD** 是2611.32736，2026-11-24首传，文生图；**DetailScale模型Qwen-Image-2.1-SR** 是另一工作，不混为一篇。
- **HR-Bench** 本轮核验为2408.15556所含高分辨率MLLM理解基准，2024旧文；如未来出现同名对象，应按ID另行核对。
- 早期资料回填和本轮证据修订不改变原始公开日期；未修改任务schedule、时区、condition_watch或通知开关。

### 未覆盖与下一步

本轮已足以建立主路线，但未穷尽所有任意尺度SR、RAW/burst/跨摄像头SR、各类频域/状态空间轻量模型、2026下半年的全部原生4K生成模型与工业私有实现。新分支应以问题变化为依据，插入本页相应路线，不能只在末尾追加论文名。

下一次优先补：相同骨干/数据/输入尺寸下整图vs上下文分块的公平对照；VAE直接重建与SR新增细节的分离；真实高清配对的文字/身份与退化覆盖；Qwen-HD式历史上下文在SR中的实际迁移证据；Kandinsky带日期的官方首发记录与独立比较。以上是覆盖backlog，不是已执行实验或研究结论。

## References

### 主要原始入口

- [OP4KSR v1](https://arxiv.org/html/2605.13457v1)；[DreamSR v1](https://arxiv.org/html/2605.15682v1)；[MagnifiQ v1 PDF](https://arxiv.org/pdf/2608.14543v1)。
- [4KLSDB v1](https://arxiv.org/html/2605.24762v1)；[官方项目](https://4klsdb.github.io/)。
- [DetailScale-SR v1](https://arxiv.org/html/2611.24212v1)；[Qwen-Image-HD v1](https://arxiv.org/html/2611.32736v1)。
- [Kandinsky ImageSR 2.0官方模型](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)；[机制说明](https://kandinskylab.ai/en/models/image-super-resolution-2/)；[优化与计时](https://github.com/kandinskylab/kandinsky-image-sr/blob/main/docs/optimizations.md#native-resolution-release)。
- [SeedVR2 v2](https://arxiv.org/html/2506.05301v2)；[FlashVSR](https://arxiv.org/abs/2510.12747)；[FlashVSR+ v1](https://arxiv.org/html/2610.17552v1)。
- [Mobile AI 2026 4K SR](https://arxiv.org/abs/2611.00963)；[AIM2025 Efficient Perceptual SR](https://openaccess.thecvf.com/content/ICCV2025W/AIM/html/Longarela_Efficient_Perceptual_Image_Super_Resolution_AIM_2025_Study_and_Benchmark_ICCVW_2025_paper.html)。
- [HR-Bench / DC²](https://arxiv.org/html/2408.15556v1)；[4KAgent](https://arxiv.org/html/2507.07105v1)；[True Detail Restoration](https://arxiv.org/abs/2203.08923)；[High-level Fidelity](https://arxiv.org/html/2512.07037v1)。
- [完整文献证据索引](high-resolution-evidence-index.md)：历史22项与生成/编辑15项，逐项列出身份、日期、读取范围、机制和成本条件；新近SR对象另见上文canonical cards。这是同一专题的参考索引，不是第二套技术正文。

