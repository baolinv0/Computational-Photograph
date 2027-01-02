# 高分辨率恢复、生成与编辑：4K SR 的技术演进与竞争路线

版本：**v0.3**｜技术证据核验：2026-12-02｜图示修订：2026-12-02｜主主题 T03｜连接 T02 / T04 / T05 / T06 / X01  
性质：用户请求的主题调研、历史回填和结构纠错；不作为新增论文通知。模型结果来自原论文选定章节与官方工程记录，本轮未运行模型。一个主综述，三个证据附录：[历史文献](high-resolution-evidence-index.md)、[系统配置与实测](high-resolution-systems-evidence.md)、[六篇综述的分类审计](high-resolution-survey-audit.md)。

目录：[当前形态](#当前形态) · [代表系统与性能](#代表系统与性能) · [主要架构与分类](#主要架构与分类) · [问题边界](#问题边界) · [技术方案演进图](#技术方案演进图) · [阶段演进](#阶段演进) · [生成与编辑的交叉](#生成与编辑的交叉) · [数据与评价](#数据与评价) · [成果与成本](#成果与成本) · [完整方案回忆](#完整方案回忆) · [综述组织审计与修订](#综述组织审计与修订) · [判断与开放瓶颈](#判断与开放瓶颈) · [身份纠错与覆盖](#身份纠错与覆盖) · [References](#references)

## 当前形态

**目前的 4K SR 已形成分工：轻量重建负责低延迟、生成式恢复补足纹理，高分辨率生成提供大画布计算方法，高清编辑和多视图研究提供保留已有细节的路径。研究焦点正从“能输出 4K”转向“在多大预算下，保住哪些真实信息，并控制新增细节”。** 这是对所核验代表工作的综合判断，不是统一排行榜。

![当前版图：四类任务、输入证据及可借鉴接口](assets/high-resolution/current-landscape-v2.png)

| 先问的问题 | 当前主要答案 | 尚未解决的部分 |
|---|---|---|
| 要恢复的是原场景，还是生成自然的纹理？ | 重建损失、生成先验、偏好/细节控制各有位置 | 纹理自然、用户喜欢与实例真实仍不等价 |
| 只有一张低清图，还是有高清源图/参考/其他帧？ | 单图推断、源细节回收、多观测融合分别建模 | 错误对应、遮挡、相机变化、不可见区域 |
| 整张图怎样进入网络？ | LR 特征、高压缩整图 latent、局部执行与跨块状态可以组合 | 压缩损失、局部幻觉、长距离关系、状态误差积累 |
| 时间花在哪里？ | 主干、VAE、caption、tile 重叠、缓存与候选分别优化 | 少步或小主干不自动带来低端到端成本 |

阅读顺序：先看下面两张系统表建立量级，再看四幅架构图理解信息流；重点用新增的四条机制演进线理解技术变化，再用确证采用关系图区分组件复用与跨任务启发，最后沿三条并行历史线回看时间脉络。完整数字与版本条件进入证据附录。这里保留非生成式 SR 的位置，也纳入 Qwen、vivo、Tianfan Xue 团队等相关工作的跨任务价值。

本页承接 [高效生成恢复](efficient-generative-restoration.md) 的空间规模分支；[手机高分辨率编辑](https://github.com/baolinv0/CameraPaper/blob/main/trend_analysis/functions/mobile-high-resolution-editing.md)、[非配准导引恢复](unaligned-guided-restoration.md)、[多参考场景控制](multi-reference-executable-scene-control.md)、[LR 锚定的偏好优化](lr-anchored-real-isr-preference-optimization.md) 继续各自维护专门问题，不以通用地图替代。

## 代表系统与性能

### 2027-01-02｜SparkVSR++：关键帧从给定条件变成控制动作（Update）
[Canonical](../papers/arxiv-2603.16864.md)：旧版2026-03-17已公开，扩展版2026-12-31，旧版与新版共用身份。对比旧版稀疏锚传播、StreamST长期参考/近期状态、DeCache写入可靠性（后两者为综合关联，非继承）：新版改变的是锚点位置选择、质量反馈与AE成本，而非首次引入锚点。Pro扩大像素时窗及flow warp训练；Agent选锚→ISR→一致性重绘→VSR→人评校准NR critic→补锚/回滚。Flash蒸馏tiny AE及DiT适配。

| 对照 | 作者数据 | 判断 |
|---|---|---|
| 同9锚 uniform / MLLM | DOVER .739/.753，warp×1e3 .492/.523 | 感知提高、时序代价，需强确定性选择器 |
| 17 uniform / Agent+rollback | 17/10.3保留锚，297/980处理帧 | 少锚非低总成本，估计API $2.51/$1.63 |
| Pro→Flash 单H200 BF16无参考 | 1K 3.34→26.3 FPS；2K .719→3.09；4K .257→.706 | VAE 1K占比89→15%，非手机/Agent E2E，感知和tLPIPS退化 |

**判断变更：**锚点内容、跟随强度、选择位置、回滚与执行成本必须分账；已知错误锚仍可能跨帧扩散。在线LR+可编辑锚→受控传播→独立审计；离线配对训练及AE蒸馏；Agent可选、非必需。测试相同生成+传播总预算下uniform/运动模糊规则/MLLM并注入错误锚；同一候选可达性与评价控制分开。旧图仍是旧快照；交叉[IQA Map H2](artifact-grounded-reward-and-verification.md)。原文 https://arxiv.org/html/2612.49794v1 Tables V,VIII,IX,S3；历史 https://arxiv.org/abs/2603.16864 。

### 2026-12-03｜像素整图路线：对齐训练尺度而非压缩空间

[ScaleSR](../papers/arxiv-2612.01466.md)（2026-12-01 v1；GO-E，New route / Boundary refinement）为昨天的空间计算图增加一个竞争分支：**无VAE的patchified pixel DiT＋逐token内移滑窗＋窗口匹配噪声尺度条件**。不是将独立tile输出拼起来，也不要求以4K全图微调。

| 方案 | 空间表示与交互 | 训练/控制 | 证据与边界 |
|---|---|---|---|
| OP4KSR（历史锚点） | F16 VAE+P2，整图latent全局 | 高清微调、格纹抑制 | 压缩损失；与ScaleSR未做同协议公平横比 |
| Kandinsky 2（历史锚点） | latent独立tile+重叠融合 | 每块一步，编译 | 局部执行重复，跨块信息有限 |
| ScaleSR（New） | 32px/token；16×16 token滑窗；整图一次执行，无VAE | 512²重叠views训练；noise-scale取窗口值；频带局部输出gate | 8.17B生成器（完整预训练骨干17.5B），A100 80GB BF16 4096² 3.11s，10,240² 21.2s；不含磁盘和加载；配对4K为合成，未验证全局身份/文字真实 |

作者同模型的非重叠tile 4.96s，有边缘错误；重叠融合相对非重叠5.3× runtime、3.5× FLOPs。Table3 SLR 24.35→完整24.57dB，MUSIQ39.95→41.40；Syn4K-50完整DISTS.2346劣于ODTSR .1808，故核心增量不是普遍保真SOTA。VOSR-s1 11.7s（同文A100 FP16）；不与其他文献的H20/H100时间直接排序。原文 Appendix I 明确采用 [FreeSwim](https://arxiv.org/abs/2511.14712) 的内移滑窗；[PixRestore](https://arxiv.org/abs/2608.16793) 已有无VAE像素恢复，不把pixel称新思想。原文 [v1](https://arxiv.org/html/2612.01466v1) §3–4/Table S1/H/I。

在线：LQ上采样→像素patch/token→尺度匹配窗口attention→一次clean pixel预测→局部频带步长融合→颜色对齐。离线：512²重叠views配对→低频重建/感知/对抗/一致性及步长监督→LoRA+gate；无Agent。保留压缩整图与独立tile基线，优先试同一patch放入不同尺度画布，单独开关窗口/条件，判断局部质量是否稳定。旧图v0.3是截至12-02的快照，本段是补充，不把旧图冒充已含新节点。下一次图修订应在“空间计算”轴增加像素整图+内部局部attention，非新互斥类别。


### 2026-12-11｜流式空间恢复与时间插值的协同：StreamST
[Canonical](../papers/arxiv-2612.14373.md)（T03/X01，GO-E / Engineering maturity + Boundary refinement）。竞争/互补的历史锚点：[FlashVSR](https://arxiv.org/abs/2510.12747)一步流式空间恢复，[SwiftVR](https://arxiv.org/abs/2606.09516)低延迟窗口与AE，[OSDEnhancer](https://arxiv.org/abs/2601.20308)一步联合时空恢复。StreamST改为一步空间恢复与RIFE流水、近期KV与长期I-frame参考分离；在线StrSR增强选定参考（非新增实测），离线LucidFlux教师DMD与像素/时序监督、最后联合细化插帧。
| 对照（作者协议） | 观测 | 边界 |
|---|---|---|
| Table1 Tiny vs OSDEnhancer | 28.75 vs .713 input FPS，双GPU，270p→1080p、2×时间 | UDM10质量评估为4×时间，PSNR22.74 vs25.97，不可混为同一速度质量点 |
| Table3 UDM10 full / 无IPD / 无RRM | CLIPIQA .5882/.5424/.4417 | 感知指标非真实纹理 |
| Appendix C Tiny chunk5→1 | P50 1183→418ms，P95 1637→846ms；UDM10 LPIPS .3318→.3573 | 24FPS模拟实时到达；吞吐不等于响应时间 |
**判断变更：**从仅空间吞吐/显存拓展到时间重建流水及首帧/P95；分离长期参考与近期运动状态有NR支持，但陈旧/错误生成参考传播、同预算真实视频、设备热稳定均待验。不外推4K或手机实时。原专题图为旧快照，本段补充时间轴；保持空间tile/整图比较不变。

### 流式状态写入：保持历史可靠性，而不是增加历史容量（2026-12-28 backfill）

[DeCache canonical](../papers/arxiv-2612.40488.md)（T03/X01，PROBE，Boundary refinement + Counter-evidence；12-24 v1，12-26 已列候选）。本次补上状态更新这一维：同一个帧既是当前输出的测量，又是以后帧的条件，两者不必共享写入表示。

| 路线 | 历史与当前输入 | 主要干预 | 证据边界 |
|---|---|---|---|
| BasicVSR/BasicVSR++ | 双向传播、当前帧 | 对齐与传播 | 非等价实时因果部署；历史原摘要 |
| FlashVSR / FlashVSR+ | 当前LR与近期KV | 一步生成、局部交互与高效训练 | KV质量不由速度保证 |
| Stream-STVSR | 当前LR、近期KV、滚动生成参考 | 长短历史分工及插帧流水 | 参考错误/陈旧风险待审计 |
| DeCache | 当前真实LR、固定draft生成的伪干净条件 | 输出读真实输入、历史写混合KV；只修订一次 | 单骨干、额外计算，非普遍保真提升 |

在线：固定骨干的先行流 → draft恢复并降采样 → memory pass产生候选KV；当前LR + 同一已修订历史 → render pass产生输出及真实候选KV；择K、混合V、FIFO写入。离线仅调K来源/混合系数，不重训骨干，无在线GT或Agent。不能把自生成条件称为新增实测观测。

证据（原文Table1/Fig3/A.3 Table3）：TAPE FlashVSR→DeCache PSNR 20.24→20.08、MUSIQ 70.91→72.28；BSD 21.63→21.69 dB。更多修订轮次的FR下降，CLIP-IQA第一轮最佳；收敛不等于真值。A800-80GB bf16 512² TAPE incremental基线→K_real、lambda=.5配置：20.80→9.06 FPS、首chunk 0.91→1.93 s、后续8帧chunk 0.35→0.85 s；三次前向两次解码，非端侧。两者均不含直播输入等待、加载权重/磁盘写。原文另有缩短历史、额外恢复pass消融，尚缺统一等成本跨骨干强对照。

旧判断：时间缓存和参考增强有助于空间恢复。新判断：还要独立控制历史写入的证据来源和修订次数；错误历史可以传播，伪干净历史也可能引入错误。保留真实LR作为渲染锚点，受控损坏停止后审计恢复帧数、文字/身份漂移及FR/NR/延迟，不因单文将递归修订定为默认。来源及待补实验见canonical。

### 怎样读模型大小和运行时间

**B/M 表示十亿/百万参数；KB、GB、GiB 是文件或内存单位。主干参数、全系统参数、可训练参数、权重存储和峰值显存分别记账。** 例如“9B 主干”不含文字编码器和 VAE；“54.9 KB INT8 文件”不是 54.9 K 参数；LoRA rank 不能直接换成完整模型大小。未核到的数字写“未披露”，不按模型名字猜测。

以下时延是作者/官方在注明配置下的报告。不同硬件、任务、画幅、倍率和计时范围不排序；“4K”须继续查看确切尺寸。表中的代表性不等于每一项都是当下最新版本。

### A. 恢复与视频 SR

| 代表系统 | 主要架构与空间执行 | 参数或文件大小 | 已核验运行条件 | 效果与实际边界 |
|---|---|---|---|---|
| [Mobile AI 2026：AntYSP](../papers/arxiv-2611.00963.md) | LiteRF，LR 卷积、重参数化、末端 PixelShuffle | **54.9 KB INT8 模型文件**；不据此推算参数 | **720×1280→2160×3840，×3；4.33 ms**，Snapdragon 8 Elite Gen 5 NPU | DIV2K/bicubic：PSNR **29.96 dB**、SSIM **0.8729**。成立于明确退化协议，非相机完整链路 |
| [OP4KSR](../papers/arxiv-2605.13457.md) | UltraFlux/FLUX 系先验，F16 VAE＋2×2 packing；整幅画布一步；RoPE/自相关损失抑制格纹 | 精确主干/总参数未披露；rank64 适配不代表总规模 | **1024²→4096²，5.75 s**，单 H20；原表显存 **32.88 G**，单位未进一步解释 | 4KSR-Syn：PSNR **24.31**、LPIPS **0.3297**；感知/伪影价值突出，像素精度非全面最佳 |
| [Kandinsky ImageSR 2.0](../papers/model-kandinsky-imagesr-2-0.md) | Kandinsky 5 T2I Lite DiT＋FLUX VAE；每 tile 一步，1024 输出块/25%重叠；预计算文字与时间条件 | 精确参数未披露；native BF16 transformer **9.55 GiB**，baked **7.39 GiB**；均不是全系统显存 | **1024²→4096²，4.04 s / 9.35 GiB**，H100 80GB、BF16、compiled DiT＋decoder＋FA3、tile batch1 | 包括输出回 CPU，不含编译/预热/PNG。官方优化表检验相对自身 BF16 的数值变化，未核到统一真实 GT 排名 |
| [MagnifiQ](../papers/arxiv-2608.14543.md) | SDXL-PD U-Net；高效全图交互，局部文字路由，1K→2K→3K→4K | 恢复模型 **3.61B**；**18.0 GB**峰值分配，两者均不含外部 captioner；默认另用 LLaVA-v1.5-7B | **256²→4096²，393 s**，H100；caption **243 s**、去噪 **114 s**、其他 **36 s** | 四阶段各50采样步。小规模人评偏好更高，但 DIV8K 全局 LPIPS **0.504**，FaithDiff **0.407**；细节丰富不能写成更准 |
| [DreamSR](../papers/arxiv-2605.15682.md) | 冻结 FLUX.1-dev＋9 block MMControlNet；全局/局部文本条件；粗恢复1步＋细化16步 | 精确总参数未披露；另有 caption、ControlNet、加速 LoRA | **2560×1440，86 s 去噪**，H20；这项计时不是4K，也非完整链 | RealSR 裁块 LPIPS **0.4079**，FaithDiff **0.2949**；MUSIQ 更高。官方仓库当次仅 README，未核到可运行代码/权重 |
| [FlashVSR+](../papers/arxiv-2610.17552.md) Turbo / Base | **1.3B 主干**；一步、时间分段/KV，空间整图；Turbo 25局部层＋5全局层；TCDecoder | 1.3B 不含全部辅助组件；RTX4090 用 CPU offload/prefetch | **89帧“4K”，90 / 177 s 墙钟**，RTX4090 24GB；作者未在该图明确H×W | Realis4K：Turbo PSNR **32.06**、LPIPS **0.1625**。改善不覆盖所有指标；这不是实时4K视频 |

来源定位：Mobile AI §2/团队与结果表；OP4KSR Tables3/5/6；Kandinsky 官方 `docs/optimizations.md` native release；MagnifiQ Appendix C、用户研究和消融；DreamSR §3–4/Table1与官方树；FlashVSR+ Tables1–2/Appendix B。完整原链接、版本和测试字段见[系统证据附录](high-resolution-systems-evidence.md)。

### B. 生成、编辑与多视图：技术邻居

| 代表系统与任务 | 主要架构 | 参数与辅助成本 | 已核验运行条件 | 能支持的判断 |
|---|---|---|---|---|
| [SANA](https://arxiv.org/html/2410.10629v3)，文生图 | F32C32P1 AE、线性 attention、Mix-FFN、Flow-DPM | 表中 DiT **590M / 1604M**；Gemma 文字编码器约2B量级另计，AE亦另计 | 590M：**4096²、A100 FP16、9.6 s** | 高效生成系统锚点。部分质量比较在1024²；1.6B计时原文图表冲突，不选作速度依据 |
| [Qwen-Image-HD](../papers/arxiv-2611.32736.md)，文生图 | Qwen-Image-2.0；16个1K tile，历史thumbnail＋高清邻边＋全画布坐标；wavefront | HD 主干/完整参数未披露；不拿其他版本的20B填空 | 4096²，40步/tile；**520 s 单GPU**；**139 s 四GPU优化调度**，GPU型号未披露 | 同协议降低周期纹理并改善评测；尚无将其等同SR恢复器的证据 |
| [FLASH](../papers/arxiv-2611.04416.md)，高清编辑 | **FLUX.2 Klein Base 4B**；共享参数的1K语义分支＋HR局部源/目标交互；rank32 HR LoRA | **4B 主干**，两分支不是两套4B；额外模块/完整显存未披露 | 4K、28步、CFG4、batch1；直接 **309.69 s**，渐进K12 **215.31 s**；GPU型号未披露 | 保留区结构指标优于作者的低清编辑＋SR基线；该指标本身不验证指令执行 |
| [BluePixel](../papers/arxiv-2610.19882.md)，高清编辑 | **9B DiT**＋F64C128 DCAE＋Qwen3文字编码器；SFT/RL/SATP蒸馏 | 9B仅主干；当前Turbo FP32 transformer文件 **36.3 GB**，VAE约2.7GB、TE约8.2GB另计 | 论文四步 **4096²、8.7 s、P800 BF16**；不含Agent多候选闭环 | 论文质量与官方Turbo/INT8 release不是同一已验证配置；官方release建议80GB+显存 |
| [MobilePicasso](https://arxiv.org/html/2510.06295v1)，端侧编辑 | 512²语义编辑→latent投影→保留上下文的分块SR→TinyAE | **860M**编辑U-Net；TinyAE **1.2M**、投影 **6K**；SR/文字网络与总参数未完全披露 | Galaxy S23，Snapdragon8Gen2 NPU，**42 s端到端 / 1.15 GB峰值**；4K确切画幅未核清 | 主要提速来自把编辑移至低分辨率；这会改变小物体/小字的可见性 |
| [AnyStitch](../papers/arxiv-2611.37898.md)，多视图拼接 | **FLUX.2 klein 9B**＋DA3几何；不硬扭曲图像特征，投影位置编码＋局部自回归 | 9B主干＋rank32 LoRA，DA3等另计 | §5：**2K约5 min / 40 GB，单A800等效GPU**；Table4平均3337×1586条件为**7.2 min** | 大视差与多投影几何的相邻路线，不是单图4K SR；GT几何与估计几何结果必须分列 |

AnyStitch 的主专题仍是[多参考场景控制](multi-reference-executable-scene-control.md)，本页只复用“几何条件、局部状态与大画布”的比较。模型规模与时延更详细的缺口、代码版本及 checkpoint 区别见[系统证据附录](high-resolution-systems-evidence.md)。

### C. 效果到底提高在哪里：只在共同协议内横比

| 同一来源与协议 | 比较结果 | 具体结论 |
|---|---|---|
| OP4KSR Table3，4KSR-Syn | OSEDiff：PSNR25.79 / LPIPS0.3478 / DISTS0.1678；OP4KSR：24.31 / 0.3297 / 0.1496 | 配对像素误差与感知特征距离方向不一致；不存在“所有质量更好” |
| OP4KSR Table6，格纹模块消融 | base→完整：PSNR25.32→24.31，LPIPS0.2976→0.3297，MUSIQ52.94→56.51 | 周期格纹与自然度改善有代价；不要把跨方法成绩全部归因于单一损失 |
| FlashVSR+ Table2，Realis4K | FlashVSR：30.84 / 0.1671；Turbo：32.06 / 0.1625；SeedVR2-3B：30.88 / 0.1929（PSNR / LPIPS） | 作者同表证据支持该数据上的改善；VideoLQ的MUSIQ却从旧作49.70降到Turbo46.93 |
| Qwen-HD Table4，同一HD评测 | 全图SFT：Overall58.27、NSE0.0316；HD串行：59.44、0.0124；优化并行：58.52、0.0123 | 支持历史条件/局部生成对周期纹理与调度的价值；并行化也有质量—时间权衡 |
| FLASH Table1，VINS-4K-Eval 509样本 | 低清编辑＋FaithDiff：HaarPSI0.3630 / 保留区mSSIM0.6578；FLASH直接：0.4067 / 0.7621；渐进：0.3775 / 0.7369 | FLASH完整系统在该协议下保持内容更好；渐进提速降低部分保留指标，且这些不是指令遵循分 |
| MagnifiQ，DIV8K及其人评 | 全局LPIPS0.504 vs FaithDiff0.407；250票：161偏好MagnifiQ、50偏好FaithDiff、39平局 | 人评偏好与配对距离可能分离；64.4%是含平局占比，76.3%只对非平局计算 |

这些都是作者在各自论文中的对比，并非本次统一重跑，也不是把前作重新复现成功的声明。定性效果最可靠的阅读方式是同时看全图、原尺寸局部、输入/GT对应和失败样本；本页架构示意图不伪装成模型生成效果图。

## 主要架构与分类

### 四种典型架构组合

![典型架构：LR重建、压缩整图、局部状态、跨分辨率证据](assets/high-resolution/architecture-patterns-v2.png)

**A：主体在 LR 特征网格，最后才放大。** 对网络而言，直接把每边尺寸放大四倍会让特征位置增加16倍。ESPCN式末端重排避免所有层都在HR上计算，后续轻量模型再叠加重参数化、量化和NPU算子适配。它解决计算成本和受控退化重建，严重丢失的语义细节仍需要其他信息或先验。

**B：把整幅画布压成较少 latent token，再解码。** OP4KSR 的F16 VAE加2×2 packing，使4096²对应128²图像token；SANA的F32P1同样得到128²，BluePixel的F64P1进一步得到64²。相同token数不代表表示等价：通道数、编码器保留能力、解码器和先验不同。生成可以接受“合理新纹理”，SR则需额外检查是否忠实于输入。位置外推和周期伪影随大画布与压缩进入问题中心。[OP4KSR §3](https://arxiv.org/html/2605.13457v1)、[SANA §3](https://arxiv.org/html/2410.10629v3)、[BluePixel §3](https://arxiv.org/abs/2610.19882)。

**C：局部执行，用信息交换补回全局联系。** 最弱的形式是Kandinsky的独立块预测与重叠融合；DreamSR增加全局/局部语义条件；Qwen-HD增加已生成区域的缩略图和高清邻边；AnyStitch把投影几何与窗口历史结合。它们共享“大画布分解”的抽象思想，但共享的内容分别是像素、语义、空间状态或几何，并不是同一算法。图中返回画布状态的回路适用于历史条件路线，不代表所有tile系统都有回路。

**D：低分辨率负责编辑决策，高清路径保存源证据。** FLASH让1K分支维护全局语义，HR分支只作局部源/目标交互并读取对应LR条件；编辑范围之外的原始细节有真实来源。MobilePicasso也用低清编辑＋SR分工，但不能因此认为它与FLASH具有相同的HR源细节回注。两者主要差别是细节路径，而不只是模型大小。

### 不能把这四幅图当成互斥分类

v0.1把“LR计算、独立/协同分块、渐进全图、压缩latent整图”并排列为路线，便于初读，但混合了不同属性。**v0.2改为典型组合＋多维属性索引**：同一方法可以既压缩latent、又分块、又多阶段、又少步。

| 分类维度 | 可选属性 | 它决定什么 |
|---|---|---|
| 任务与观测 | 已知退化SR、盲SR、参考、多帧、编辑、文生图 | 可用的真实信息与成功标准 |
| 训练数据/目标 | 实拍配对、合成退化、生成/放大目标；像素/感知/分布/偏好 | 恢复分布与监督真实性 |
| 表示 | 像素、LR特征、latent；压缩倍数/通道/packing | 信息损失、token量与解码成本 |
| 空间执行 | 整幅画布、独立tile、协同tile、局部自回归 | 每次调用覆盖范围及状态依赖 |
| 信息交互 | 卷积、窗口、稀疏/全局层、局部文本、缩略图/邻边、几何 | 哪些远处或跨源信息能够交换 |
| 尺度进程 | 一次到目标尺寸、逐级放大、LR/HR双分辨率 | 大倍率稳定性、前级错误传递 |
| 时间与调用 | 采样步数、CFG分支、tile数、帧块、候选/重试 | 真正的网络调用量 |
| 控制与部署 | 细节偏好、语义条件、精度/编译、offload、硬件 | 输出可调性及完整成本 |

### 代表工作的组合矩阵

| 工作 | 表示/空间范围 | 主要信息交互 | 尺度与采样 | 关键输入/控制 |
|---|---|---|---|---|
| Mobile AI AntYSP | LR特征，单图重建 | 局部卷积 | 单次×3 | bicubic监督，INT8 |
| OP4KSR | F16＋P2，整图latent | DiT＋RoPE适配 | 一步到4K | LQ约束、格纹损失 |
| Kandinsky2 | FLUX VAE，重叠tile | tile内网络，输出融合 | 每块一步 | 无运行时文字网络；时间/creativity控制 |
| MagnifiQ | 全图latent，各阶段扩大 | PADRe，局部文字cross-attention | 四阶段，各50步 | 全局/局部caption，CFG |
| DreamSR | 局部大图执行＋全局语义 | 主干全局prompt、ControlNet局部条件 | 粗1步＋细16步 | 图像条件与局部语义 |
| FlashVSR+ | 空间整图，时间分段 | 局部/全局attention＋KV | 一步，时间缓存 | LQ视频、TCDecoder |
| SANA | F32P1，全图latent | 线性attention＋Mix-FFN | 多步flow采样 | 文本条件 |
| Qwen-HD | 1K局部生成，共享画布 | 历史thumbnail、邻边、画布坐标 | 16tile×40步，串行/wavefront | 文字；未来历史区为空白 |
| FLASH | 同一模型的LR/HR分支 | LR全局＋HR局部＋跨分辨率 | 28步；可渐进 | HR源图、指令 |
| BluePixel | F64P1，整图latent | 高压缩DiT | 论文蒸馏后4步 | HR源图、指令；Agent另计 |
| AnyStitch | 局部窗口与自回归画布 | HPRoPE几何＋历史 | 40步，1024窗/768步幅 | 多视图、DA3深度/位姿 |

**细节控制是独立横向层。** [DetailScale-SR](../papers/arxiv-2611.24212.md)先学习恢复适配，再冻结恢复路径、学习标量细节条件；它可以与不同空间执行策略组合，不能单列为一种4K画布架构。其RealSR控制从低到高时PSNR26.69→25.48、MUSIQ60.94→65.53；当前支持可调输出族，而不是越大越真实。专门4K时延与完整模型参数仍缺核验。[原文 §3–4](https://arxiv.org/html/2611.24212v1)

### 2026-12-12｜裁剪外上下文是观测接口，不是新增高清细节
[LOB-SR](../papers/arxiv-2612.15991.md)（PROBE，Bridge + Boundary refinement）：数码变焦前保留同传感器更宽视场，目标crop与宽图独立条件，SmartRoPE编码相对尺度与位置；FLUX.2 Klein 4B LoRA，25 NFE。离线合成crop/宽图/HR配对→条件flow+重建；在线不必增加另一摄像头；双ISP或缓存为作者提出的接口，未测端侧成本。
| 条件 | 可用信息 | 边界 |
|---|---|---|
| crop-only SR | crop及其语义推断 | 不能看到裁剪外环境 |
| CoZ | 较宽视场经VLM转成文字条件 | 文本压缩可能损失空间/视觉细节 |
| LOB-SR | 同一传感器宽视场及目标crop | 语义歧义减少，非独立局部HR测量 |
| 多摄/多帧RefSR | 额外视角或曝光、可能有真实细节 | 对应、遮挡、成本 |
同模型Table2图像/文本context MUSIQ71.134/68.815、MANIQA .706/.672、NIQE4.845/4.591（负例）；Table3 concat→multi-stream（均采用SmartRoPE） MUSIQ70.545→71.134。跨CoZ非等NFE/骨干。真实手机10x无对齐HR真值，不能声称保真提高。旧路线：crop-only与宽图转文本；新证据：宽图直接视觉条件有局部增量；不变：事实细节依赖真实测量。固定模型预算，crop-only/正确宽图/错配宽图/文字条件对照，检验HR真值与纹理文字错误，核算缓存/带宽。Capture Map仅C2/C4接口，不是动作策略；[IQA Map](artifact-grounded-reward-and-verification.md) Q1/Q2分开。原文 https://arxiv.org/html/2612.15991v1 。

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

## 技术方案演进图

### 先沿瓶颈读四条并行路线

![4K超分、生成与编辑：四条机制演进线](assets/high-resolution/mechanism-evolution-v3.png)

[高清PNG](assets/high-resolution/mechanism-evolution-v3.png) · [矢量SVG](assets/high-resolution/mechanism-evolution-v3.svg)

**本图是技术问题的演进，不是论文之间的完整继承树。** 虚线表示综合归纳的机制联系；同一系统可以同时采用多条路线。LDM标最早公开年2021，不以CVPR 2022接收年代替。图中早期基础方法并不都已验证原生4K能力。

| 路线 | 怎样逐层读 | 现在重点解决什么 |
|---|---|---|
| 空间计算 | 从像素域转入压缩latent；进一步联合设计压缩率、注意力和高清训练；再适配整图恢复与编辑 | 降低大画布成本，同时保住压缩过程中易丢失的细节。SANA的F32与Diffusion-4K/UltraFlux的F16是并行取舍，不是同一压缩率阶梯 |
| 空间联系 | 从重叠块融合，发展到尺度间全局信息、局部语义，再到显式保存已生成历史与高清邻边 | 局部计算获得足够上下文。MagnifiQ保持完整latent画布；Qwen-HD的历史缩略图未来区域为空白，两者不能简化成相同的全局低清草图 |
| 执行成本 | 多步恢复缩短为更短路径或一步映射；之后继续删模块、剪主干、轻解码、预计算与优化运行链 | 步数下降之后，单次调用及周边组件仍占成本。SinSR的教师轨迹蒸馏与OSEDiff的直接一步恢复并行；Kandinsky每块一步不等于整图只调用一次 |
| 细节依据 | 单图依靠低清观测与生成先验；若额外有高清源图或多视图，转向细节回收与几何对应 | 区分新增纹理与有观测依据的细节。高清源图编辑和AnyStitch多视图几何是不同输入条件下的并行分支 |

四条路线的组合示例：**OP4KSR＝压缩表示＋整图＋一步；Kandinsky ImageSR 2.0＝局部tile＋一步＋系统优化；AnyStitch＝多视图证据＋几何对应＋局部历史。** 这里说明机制组合，不作跨任务性能排名。

### 再区分直接采用与可迁移接口

![原文支持的采用链与待验证的跨任务接口](assets/high-resolution/adoption-and-transfer-v3.png)

[高清PNG](assets/high-resolution/adoption-and-transfer-v3.png) · [矢量SVG](assets/high-resolution/adoption-and-transfer-v3.svg)

实线只表示箭头上注明的采用对象，不将组件复用扩大为整套方法继承：Diffusion-4K→UltraFlux是F16 VAE路线；UltraFlux→OP4KSR是生成先验与表示；SeeSR DAPE→OSEDiff是语义组件；OSEDiff→AdcSR是蒸馏教师与结构压缩对象；MultiDiffusion→DemoFusion是局部扩散融合基础；ResShift→SinSR是教师轨迹蒸馏。

下半图的虚线是**综合推断的迁移接口**。Qwen-HD的历史状态若用于SR，需要补充LR观测一致性；高清编辑的源细节对应若用于参考SR，需要处理可见性与置信度；AnyStitch的几何与历史窗口若用于多帧SR，需要控制几何误差。它们可以指导后续研究，但图中不将跨论文组合声称为已验证系统。

原始依据及继承范围见[历史证据索引](high-resolution-evidence-index.md)与[系统证据附录](high-resolution-systems-evidence.md)。本次绘图复用既有核验，不升级单篇阅读范围；尤其MultiDiffusion、SeeSR本体仍保留原摘要级范围，其采用关系分别由DemoFusion、OSEDiff原文支持。

直接采用关系的原文入口：[UltraFlux](https://arxiv.org/html/2511.18050v1)、[OP4KSR](https://arxiv.org/html/2605.13457v1)、[DemoFusion](https://arxiv.org/abs/2311.16973v2)、[SinSR](https://arxiv.org/abs/2311.14760)、[OSEDiff](https://arxiv.org/html/2406.08177v3)、[AdcSR](https://arxiv.org/html/2411.13383v1)。跨任务接口来源：[Qwen-Image-HD](https://arxiv.org/html/2611.32736v1)、[EditBridge](https://arxiv.org/abs/2608.18063v1)、[FLASH](https://arxiv.org/pdf/2611.04416v1)、[AnyStitch](https://arxiv.org/html/2611.37898v1)。

## 阶段演进

![三条并行历史线：重建先验、数据证据、执行系统](assets/high-resolution/parallel-evolution-v2.png)

以下阶段时间重叠。图中箭头表示阅读顺序与问题演进，不表示每对论文之间存在引用或直接继承；表中“遗留瓶颈”解释后续为什么继续发展。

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

SeedVR2 用一步对抗后训练和自适应窗口；FlashVSR 研究流式局部计算与轻量 decoder；FlashVSR+ 将多数原有全局注意力层替换为时空局部注意力，保留少量全局层，并加入 reward 引导蒸馏。它们是同一问题上的竞争/延续线索，只有作者明确引用与采用时才称直接方法继承。

[SeedVR2 v2](https://arxiv.org/html/2506.05301v2) 说明降到一步后 VAE 可以支配成本；[FlashVSR+ 附录 B](https://arxiv.org/html/2610.17552v1) 把 KV-cache 传输纳入 4K 实测。可借给单图系统的是完整链路成本分解、局部/全局交互与轻量解码。视频还额外涉及遮挡、运动、跨帧细节一致和缓存状态；不能以静态图片无接缝替代时序检验。

### 5. AnyStitch：多视图几何与大画布的桥

[AnyStitch](../papers/arxiv-2611.37898.md)的主要任务是大视差拼接。多张图中已经存在的纹理应尽量保留，投影位置用于告诉生成器“这些patch在目标视图里怎样对应”；不先硬扭曲原始patch特征，再通过局部自回归扩展画布。可借鉴的是几何约束、可见性和跨窗口状态，不是把拼接成绩直接当成SR增益。

原文Table3在GT几何下，vanilla→投影图像输入→HPRoPE的PSNR为13.71→20.72→21.39，说明可靠几何本身贡献很大。Table1使用DA3估计几何的成绩是另一条件；动态人群仍会重影或重复。主判断和完整前序保留在[多参考场景控制专题](multi-reference-executable-scene-control.md)，本页只建立Bridge。[原文 §3–5、Tables1/3/4](https://arxiv.org/html/2611.37898v1)

### 哪些迁移已经发生，哪些仍是设计推断？

| 接口 | 证据状态 | 保留的条件 |
|---|---|---|
| 生成模型的压缩AE/先验→SR | Diffusion-4K→UltraFlux→OP4KSR有原文采用关系 | 迁移后仍需LQ约束及压缩细节检查 |
| 历史thumbnail/邻边→SR跨块协调 | Qwen-HD验证的是文生图；SR接口为综合推断 | 必须补观测一致性，不能只追求跨块自然 |
| 编辑HR源证据→参考SR | FLASH/EditBridge显示源细节路径价值；跨任务组合作为推断 | 错参考、遮挡和身份冲突须显式处理 |
| 多视图几何→参考/多帧恢复 | AnyStitch提供几何与生成结合的证据 | 几何误差与GT信息不可藏在平均分里 |
| 视频完整成本→单图系统优化 | VAE、缓存、传输的成本经验可复用 | 时序一致性结果不能转写成静态保真结果 |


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

前部系统表给出现状量级；本节解释这些量级的成因。完整硬件、精度、尺寸、计时范围、参数与版本记录统一保存在[系统证据附录](high-resolution-systems-evidence.md)。

### 完整链路必须拆账

对于存在多阶段、分块或候选的系统，可用下面的近似成本账本组织测量，而不是当精确性能模型：

$$
T_{total}=T_{condition}+T_{encode}+\sum_{stage,tile,step,branch}T_{network}+T_{decode}+T_{transfer}+T_{judge/retry}.
$$

并行调度改变总和的墙钟实现；缓存改变重复计算；CFG不一定以两次独立kernel执行，但其分支成本仍应计入。模型加载、编译、warmup和磁盘写入是否包含需要单列。

| 系统证据 | 说明什么 | 应如何使用 |
|---|---|---|
| MagnifiQ的393秒里caption占243秒 | 去噪已经不是最大项；3.61B/18GB口径不含外部caption模型 | 优化主干前先分解外部工具成本；质量收益需连同caption算力一起比较 |
| Kandinsky eager7.96秒→compiled4.04秒；峰值11.22→9.35GiB | 同模型工程执行能显著改变成本 | 比较准确配置与输出偏差，不能把后续改变细节的encoder优化都叫无损 |
| SeedVR2在720p/100帧分析中VAE超过总时间95% | 少步以后编解码会成为主项 | 这是该设置的分析，不能推广为所有4K系统固定占比 |
| FlashVSR+在H200-equivalent报告GPU时间，在4090报告墙钟 | CPU KV传输改变硬件利用与真实等待 | 30.59秒H200 GPU时间和90秒4090墙钟不能直接算跨GPU加速比 |
| FLASH attention单前向15.2→0.60秒，完整前向17.33→4.13秒 | 局部kernel倍速会被其他模块稀释 | 25.3倍是attention，4.2倍是该前向，二者都不是整个编辑链25.3倍 |
| BluePixel论文8.7秒与Turbo下载文件36.3GB | 计算精度、存储精度、后训练checkpoint是三个属性 | 不能按论文质量+INT8文件大小+BF16时间拼成一个未经验证的最优配置 |

来源：[MagnifiQ Appendix C](https://arxiv.org/pdf/2608.14543v1)、[Kandinsky优化](https://github.com/kandinskylab/kandinsky-image-sr/blob/f09333ebc068dc95ce40e315b87899269d17b6f0/docs/optimizations.md)、[SeedVR2 §4.3](https://arxiv.org/html/2506.05301v2)、[FlashVSR+ AppendixB](https://arxiv.org/html/2610.17552v1)、[FLASH Tables1/4](https://arxiv.org/pdf/2611.04416v1)、[BluePixel官方release](https://huggingface.co/openvivo/BluePixel-Turbo)。

### 当前成果应分四个层次陈述

1. **可运行性：** 手机NPU可以完成指定合成协议的毫秒级UHD重建；服务器GPU可以在数秒到分钟内完成若干生成式4K配置；24GB消费卡可运行特定4K视频方案。
2. **任务质量：** 已出现配对指标、感知自然度、内容保持或周期伪影的局部改善；收益取决于任务、数据和测量对象。
3. **工程可用性：** Kandinsky已有具体编译/量化/推理配置；DreamSR当次只有README；论文实验与可下载checkpoint仍须对应。
4. **尚未共同满足的目标：** 未知真实退化、细小文字和身份正确、全图/时序一致、低成本、跨设备长期稳定，尚未由同一组共同基准证明同时成立。

**主要趋势判断：** 4K效率越来越依赖表示、信息交换、采样、解码和调度共同设计；“大模型更强”“一步更快”“整图更好”都不足以单独排序系统。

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

图中执行器是常用组合示例，实际可包含混合属性，不要求全部串联。控制变量包括放大倍率、保真/细节强度、空间交互方式、语义条件、tile overlap和预算。高清参考或多帧只有在真实存在且匹配可信时才提供额外观测。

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

### 完整方案检查卡

| 要素 | 文献综合视图中的明确内容 |
|---|---|
| 目标/非目标 | 指定倍率/尺寸下恢复可观测结构、改善自然度；不把不可见细节的猜测当作已测得真值 |
| 输入输出与目标定义者 | LR/参考/视频或HR编辑源→HR；GT、指令、摄影偏好或用户细节标量分别定义目标 |
| 执行表示 | LR特征或不同压缩latent；整图/tile、交互和尺度策略按预算组合 |
| 数据与监督 | 明确真实采集、合成退化、放大/生成目标、训练crop及跨相机覆盖 |
| 评价与反馈 | 全图结构＋原尺寸局部＋事实对应＋自然度＋完整成本；失败回退、候选复核按需加入 |
| 成本与强基线 | 指定硬件E2E、显存、外部模块；插值/轻量重建、强普通SR、固定tile作为基线 |
| 失败边界 | 无观测高频、错误caption/几何/参考、压缩损失、跨块状态错误、视频闪烁 |
| 实现状态 | 各原论文的模块已由作者实验支持；本文跨论文组合是设计抽象，未实现或实测统一系统 |


## 综述组织审计与修订

本轮读取六篇真实综述的分类、比较表或评价章节。它们提供组织方法，不作为2026最新系统数字的替代来源；原始身份、阅读版本和图表定位见[审计证据附录](high-resolution-survey-audit.md)。

| 综述及本次读取版本 | 最值得借鉴的组织 | 本页实际采用 |
|---|---|---|
| Wang等，*Deep Learning for Image Super-resolution: A Survey*，1902.06068v2 | Fig.2按上采样位置；Table2交叉记录组件；Fig.8同时看质量/参数/计算 | 分开表示/上采样/网络组件；现状表补模型规模与成本 |
| Liu等，*Blind Image Super-Resolution: A Survey and Beyond*，2107.03055v1 | Fig.7将退化建模和数据来源分轴；比较强调共同条件 | 任务/真实观测/训练退化前置；GT/oracle与估计几何不混合 |
| Moser等，*Diffusion Models, Image Super-Resolution And Everything: A Survey*，2401.00736v3 | 表示、条件、引导、退化路径和高效采样分别组织 | latent、一步、分块、渐进分属不同维度 |
| Liu等，*Video Super Resolution Based on Deep Learning: A Comprehensive Survey*，2007.12928v3 | 以对齐作主轴，同时承认传播/网络机制跨类 | 视频单列时序观测与缓存，允许系统多标签 |
| Huang等，*Diffusion Model-Based Image Editing: A Survey*，2402.17525v4 | 学习策略、控制条件、任务分开；EditEval共同协议 | 编辑单列“改得对”和“原内容保住”，不以保持指标替代指令分 |
| Yang等，*Text to Image Generation and Editing: A Survey*，2505.02527v1 | 按主要贡献写一次，次要贡献交叉标记；编码器与资源表 | 一个canonical主文，跨主题链接；主干/文字/AE/资源分别列示 |

### 旧稿差距与本次对应修订

| v0.1存在的差距 | v0.2修改 | 还欠缺的证据 |
|---|---|---|
| 先讲历史，读者难判断今天可用的形态 | 现状图→系统表→架构→历史的层级顺序 | 没有用同一机器重跑所有方法 |
| 五条路线混合正交维度，且前后数量不一致 | 四种非互斥典型架构＋八维属性＋组合矩阵 | 全部历史条目的结构化属性尚未填满 |
| 列时延但缺模型规模、辅助模块和发布配置 | 参数/文件/显存分开；主干外caption/AE/TE单列 | OP4KSR、DreamSR、Qwen-HD等精确总参数仍未披露 |
| 方法效果多为定性判断 | 增加同协议原文结果表，保留反向指标和消融代价 | 缺统一真实4K文字/身份/相机泛化测试 |
| 生成/编辑仅作为附属线索 | 前置并列版图；标明SR迁移的事实/推断；加入AnyStitch接口 | Qwen历史状态迁移SR仍未由这些论文验证 |
| 历史容易读成单线替代 | 重建先验、数据证据、执行系统三条并行图 | RAW/burst/多摄像头的完整历史仍在backlog |
| 论文结果与模型release容易拼接 | BluePixel checkpoint差异、Kandinsky自参照PSNR、DreamSR发布成熟度独立记录 | 部分官方首次发布日期与完整下载配置仍缺核验 |

审计中的修订映射以本主文现有章节为验收对象。六篇survey也有边界：年代和任务范围不同，资源表常混有不同分辨率/硬件，因此借鉴其字段与组织，不继承跨论文绝对排名。本轮未找到可直接替代本页任务的最新“4K恢复—生成—编辑统一专门综述”，不据此断言不存在。

### 后续更新模板

新增工作先填：任务与可用证据→去术语命题→主要贡献→组合属性→公平结果与失败→模型/全系统成本→官方版本成熟度→影响哪条判断。只在一个主章节展开，在其他主题做指针；若只是支持已有判断，追加证据而不再命名新路线。读过或收藏过不等于已掌握，主视图仍只保留少量记忆锚点。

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
- OP4KSR/MagnifiQ：压缩、空间范围、渐进和语义是可组合的不同属性。
- DetailScale/编辑源图：细节要多少和细节从哪里来，应独立回答。

## 身份纠错与覆盖

- **DetailScale-SR** 已在 2026-11-20 周报和registry.records归档；本轮保留首次覆盖，不标“首次发现”。首次只检查registry.items会产生错误漏收判断，因此本轮跨两个集合去重。
- **Mobile AI 4K SR** 已在2026-11-06覆盖。原论文摘要“Full HD→4K”与表格720×1280→2160×3840、×3不一致，本页按明确表格尺寸记录。
- **FLASH** 同一arXiv身份2611.04416，准确题名为 *Efficient and Faithful High-Resolution Image Editing with Sparse Cross-Resolution Denoising*；旧卡题名保留为纠错轨迹，不另建对象。
- **Kandinsky ImageSR 2.0** 是已核验官方模型/工程release；独立论文ID与最早官方公开日未核到，日期置空，不用二手新闻填补。
- **Qwen-Image-HD** 是2611.32736，2026-11-24首传，文生图；**DetailScale模型Qwen-Image-2.1-SR** 是另一工作，不混为一篇。
- **HR-Bench** 本轮核验为2408.15556所含高分辨率MLLM理解基准，2024旧文；如未来出现同名对象，应按ID另行核对。
- 早期资料回填和本轮证据修订不改变原始公开日期；未修改任务schedule、时区、condition_watch或通知开关。

### v0.2新增纠错轨迹

- v0.1将五种混合组合称作同级“空间路线”，且开头写四条；本轮统一为四个示意架构＋八维组合属性，旧表述在Git历史和本次变更记录中保留。
- OP4KSR显存原表为32.88 G，旧稿直接标GB；本轮保留原单位，不新增单位推断。
- DreamSR的86秒只对应2560×1440去噪，未升级为4K端到端；当前官方README存在不等于可运行代码已发布。
- MagnifiQ的3.61B/18GB不含captioner，而393秒全链包含caption；补齐口径。人评76.3%分母排除了平局，含平局占比为64.4%。
- SANA的590M主干9.6秒4K记录可相互印证，1.6B图表存在5.9/15.9秒冲突；不选后者作为确定计时。
- BluePixel论文后训练模型、公开Turbo中间checkpoint、INT8文件与代理闭环成本分别记录，不能拼成同一系统的性能承诺。
- 六篇survey为历史证据回填，不创建新论文通知；本轮没有变更alphaXiv已有主题或阅读状态。

### 未覆盖与下一步

本轮已足以建立主路线，但未穷尽所有任意尺度SR、RAW/burst/跨摄像头SR、各类频域/状态空间轻量模型、2026下半年的全部原生4K生成模型与工业私有实现。新分支应以问题变化为依据，插入本页相应路线，不能只在末尾追加论文名。

下一次优先补：相同骨干/数据/输入尺寸下整图vs上下文分块的公平对照；VAE直接重建与SR新增细节的分离；真实高清配对的文字/身份与退化覆盖；Qwen-HD式历史上下文在SR中的实际迁移证据；Kandinsky带日期的官方首发记录与独立比较。以上是覆盖backlog，不是已执行实验或研究结论。

## References

- [DeCache v1](https://arxiv.org/html/2612.40488v1)（2026-12-28历史补核）；[BasicVSR](https://arxiv.org/abs/2012.02181)、[BasicVSR++](https://arxiv.org/abs/2104.13371)、[FlashVSR](https://arxiv.org/abs/2510.12747)（摘要级回溯）。

### 主要原始入口

- [OP4KSR v1](https://arxiv.org/html/2605.13457v1)；[DreamSR v1](https://arxiv.org/html/2605.15682v1)；[MagnifiQ v1 PDF](https://arxiv.org/pdf/2608.14543v1)。
- [4KLSDB v1](https://arxiv.org/html/2605.24762v1)；[官方项目](https://4klsdb.github.io/)。
- [DetailScale-SR v1](https://arxiv.org/html/2611.24212v1)；[Qwen-Image-HD v1](https://arxiv.org/html/2611.32736v1)。
- [Kandinsky ImageSR 2.0官方模型](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)；[机制说明](https://kandinskylab.ai/en/models/image-super-resolution-2/)；[优化与计时](https://github.com/kandinskylab/kandinsky-image-sr/blob/main/docs/optimizations.md#native-resolution-release)。
- [SeedVR2 v2](https://arxiv.org/html/2506.05301v2)；[FlashVSR](https://arxiv.org/abs/2510.12747)；[FlashVSR+ v1](https://arxiv.org/html/2610.17552v1)。
- [Mobile AI 2026 4K SR](https://arxiv.org/abs/2611.00963)；[AIM2025 Efficient Perceptual SR](https://openaccess.thecvf.com/content/ICCV2025W/AIM/html/Longarela_Efficient_Perceptual_Image_Super_Resolution_AIM_2025_Study_and_Benchmark_ICCVW_2025_paper.html)。
- [HR-Bench / DC²](https://arxiv.org/html/2408.15556v1)；[4KAgent](https://arxiv.org/html/2507.07105v1)；[True Detail Restoration](https://arxiv.org/abs/2203.08923)；[High-level Fidelity](https://arxiv.org/html/2512.07037v1)。
- [完整文献证据索引](high-resolution-evidence-index.md)：历史22项与生成/编辑15项，逐项列出身份、日期、读取范围、机制和成本条件；新近SR对象另见上文canonical cards。这是同一专题的参考索引，不是第二套技术正文。

### 本次组织审计所读综述

- [Deep Learning for Image Super-resolution: A Survey，1902.06068v2](https://arxiv.org/html/1902.06068v2)。
- [Blind Image Super-Resolution: A Survey and Beyond，2107.03055v1](https://arxiv.org/html/2107.03055v1)。
- [Diffusion Models, Image Super-Resolution And Everything: A Survey，2401.00736v3](https://arxiv.org/html/2401.00736v3)。
- [Video Super Resolution Based on Deep Learning: A Comprehensive Survey，2007.12928v3](https://arxiv.org/html/2007.12928v3)。
- [Diffusion Model-Based Image Editing: A Survey，2402.17525v4](https://arxiv.org/html/2402.17525v4)。
- [Text to Image Generation and Editing: A Survey，2505.02527v1](https://arxiv.org/html/2505.02527v1)。
- [系统配置与原始计时/效果证据](high-resolution-systems-evidence.md)；[综述审计证据](high-resolution-survey-audit.md)；[AnyStitch](https://arxiv.org/html/2611.37898v1)。

### 范围与方法

先恢复两仓库相关目录、既有专门综述与registry，再平行核验SR历史、当前系统、生成编辑与综述分类。本轮当前系统读方法、设置、表格与部分官方代码说明；历史文献阅读范围逐项沿用证据索引，不把摘要锚点升级为全文结论。检索与判断截至2026-12-02，不声称所有来源均为站点最新版本。公开正文不记录私人项目状态或未公开实验。



## 2026-12-17｜PixRestore v2：像素域恢复不再必然等于多步高成本

[PixRestore](../papers/arxiv-2608.16793.md) v2（2026-12-15）作为像素DiT恢复锚点的实质更新：VAE-free pixel flow matching以patchification控制token量，DINO多层可靠性路由作为退化条件，flow预训练后单步微调。作者A800 512² batch-1约44ms，约53.70M总参数；不与其他论文不同GPU/分辨率/计时口径直接排名。它修正“像素域保真与迭代成本绑定”的边界，但没有证明4K/手机可部署，也没有解决超高分辨率全局上下文和分块一致性。与ScaleSR同属像素空间路线，ScaleSR着重画布尺度匹配与内部滑窗，PixRestore着重统一退化条件和单步执行；属于分析者的机制比较，不是继承关系。真实无GT结果只作NR证据，不能纳入真实GT保真比较。
