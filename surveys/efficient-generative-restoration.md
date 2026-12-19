# 高效生成式图像恢复：少步能力从哪里来？

版本 v0.2 | 首次建图 2026-10-24，最近更新 2026-12-02 | T03 / X01（跨 T01 低光）

目录：[一分钟回忆](#一分钟回忆) · [路线地图](#路线地图) · [横向证据](#横向证据) · [系统方案](#系统方案) · [判断与缺口](#判断与缺口) · [References](#references)

> Living survey，围绕恢复生成器的**训练目标、执行步数、潜空间与成本**组织，不是“一步模型列表”。首次由 GLOW-FM 的公开 v1 及其原文前序搭建；其余锚点并未在本轮逐篇全文复核，不能宣称穷尽或社区共识。

## 一分钟回忆

关键问题不是「一步是否比多步先进」，而是 **在源图可观察内容、生成自由度、质量与完整推理预算固定时，计算该分配给哪些步骤/表示？**

- **多步恢复**：Diff-Retinex / PyDiff 等，迭代控制更细，但 NFE 与重复计算高。
- **蒸馏少步**：ReDDiT 等通过 Teacher 轨迹、端点或噪声条件监督迁移生成能力；DMD/DMD2 则匹配生成分布。**历史补发现 PMD (2026-11-19 v1)** 进一步约束不同噪声状态的条件后验，但只有通用文生图证据，未证明真实恢复的观测保真。
- **潜空间低层恢复**：ELIR / GLOW-FM，先减少自动编码器开销，再重新设计少步监督；低分辨率 latent 不代表原生 4K 恢复。
- **频域分工**：WCDM（论文列 10 NFE），将不同频率/结构信息安排至不同路径；相比纯训练加速，架构变化更明显。
- **直接一步传输**：GLOW-FM 在已发表 TVM 上增加 LLIE 端点条件运输；匹配 backbone 的 TVM vs MeanFlow/ConsistencyFM 才能部分隔离目标函数贡献。

### 2026-12-02｜少步之后的大画布瓶颈（历史综合）

[高分辨率恢复、生成与编辑主survey](high-resolution-restoration-generation-editing.md)承接本页的空间规模分支；本页继续维护训练目标与少步机制。OP4KSR的压缩表示整图、MagnifiQ的渐进全图、Kandinsky ImageSR 2.0的逐块一步是不同属性的常用组合，不能作为互斥类别或按NFE相同视为同成本。v0.2主survey前置现状与架构图，并以[系统证据附录](high-resolution-systems-evidence.md)区分主干参数、外部caption/AE、权重、显存、完整时延和发布checkpoint。

| 预算位置 | 新核验的历史证据 | 判断补充 |
|---|---|---|
| 一次主干空间规模 | OP4KSR F16与周期伪影处理；网络内部稀疏/局部计算 | 整图与全局稠密注意力不同，压缩也可能损失细节 |
| 前后处理 | MagnifiQ默认配置caption243s/总393s；SeedVR2一步后VAE可主导 | 少步后成本可能迁移到语义、VAE与I/O |
| 控制/候选 | DetailScale直接标量和双分支Detail-CFG；4KAgent候选工具 | 控制接口、完整调用数与被选中结果的真实性分别检查 |

这是旧→新证据边界的补充，未验证把这些组件组成一个系统。原“少步不是质量或产品效率充分条件”的判断保持；具体硬件、尺寸、来源及失败边界见主survey成本表，不把小图计时升级为4K。

## 路线地图

### 2026-12-03｜预测目标、少步训练、尺度外推是三个变量

[XSR](../papers/arxiv-2612.00983.md)（2026-12-01 v1，PROBE，Boundary refinement + Bridge）将预训练SD3.5的v-prediction逐步换为clean latent x-prediction，再以分布匹配和配对重建蒸馏为一步。源自 [JiT](https://arxiv.org/abs/2511.13720) 的直接预测思想，不是像素域模型。

| 竞争路线 | 训练目标/机制 | 边界 |
|---|---|---|
| OSEDiff（历史锚点） | LQ latent起点、配对重建+VSD | 分布正则与真实结构不等同 |
| OTTER（12-02锚点） | 图内残差非参数漂移、高频监督、无教师 | 仍需配对及辅助计算 |
| XSR（New） | 先转换输出head/LoRA，后一步蒸馏 | all-v对照有收益，但head/LoRA也变化 |
| PixRestore（历史摘要） | 无VAE、视觉特征可靠性、直接pixel flow | 不是同骨干的x/v纯变量比较 |
| ScaleSR（New，空间主专题） | 无VAE内部滑窗及训练尺度条件，频带步长 | 解决4K尺度外推而非验证x/v纯因果 |

XSR DRealSR同预算55k progressive vs abrupt PSNR27.00 vs26.66、LPIPS .2129 vs .2776；Stage2 50步27.63/.2047，直接1步25.37/.3051，Stage3 1步28.73/.1746。主张不能单归因x-prediction，Stage3也改变输入起点/损失；Appendix D all-v同训练计划但结构不同。512²计时.273s A100，不是4K。原文 [v1](https://arxiv.org/html/2612.00983v1) Table2/Appendix D。

在线LR→编码/条件→单步x头→VAE；离线配对适配→逐步换head→蒸馏。保持普通回归、v-head同容量/同训练预算与既有一步执行器对照；不自动切换当前系统。新增待验证项：同head容量与loss重参数化下，x目标是否仍独立改善真实细节。空间尺度竞争见[4K主专题](high-resolution-restoration-generation-editing.md)。


```text
低光观测（LQ）
  ├─ 判别式一步映射：Retinexformer / HVI-CIDNet / Multinex
  ├─ 生成式多步：Diff-Retinex / PyDiff / WCDM
  ├─ 教师蒸馏少步：ReDDiT
  └─ 潜空间直接迁移：ELIR / MeanFlow-like / TVM → GLOW-FM
                                                        ↓
                         PSNR / LPIPS / NIQE / MOS / source fidelity
                                                        ↓
                         设备时延、内存、能耗与预后处理成本
```

图示比较同一**低光增强目标**的竞争机制；并非这些方法都共享相同任务或训练源。


### 2026-11-22｜少步蒸馏还要区分“生成边缘分布”和“有观测条件后验”（历史补发现，非新论文提醒）

[PMD / Posterior Matching Distillation](../papers/arxiv-2611.26629.md)（首次 arXiv 2026-11-19 v1，本次 11-22 才补发现；**WATCH / Boundary refinement，未计新增名额**）为一般文本生图提出 tilted posterior mean matching。其与下列路线的主要区别是**约束不同**：

| 路线（历史锚点） | 训练约束的对象 | 在线输入 | 对真实恢复的证明 |
|---|---|---|---|
| Consistency/LCM | 教师采样轨迹或端点 | 文本/噪声（通用生成） | 不自动提供源图约束 |
| DMD/DMD2 | 学生与教师生成边缘分布 / score | 文本/噪声 | 不保证给定观测 y 的实例真值 |
| Moment Matching | 选定状态的条件均值 | 文本/噪声 | 条件均值相同不一定保持全部多模态 |
| **PMD** | 对固定噪声状态、多个指数倾斜方向匹配条件后验均值；训练还需 GAN | 文本/噪声+随机采样 | **没有**带真实 LQ/RAW、测量算子、PSNR/忠实度的恢复实验 |

**强反例/不可忽略消融（作者 Appendix E）**：仅 PMD 的 FLUX.2 [klein] 4B 四步模型虽多样性 Vendi 5.112，但 FID 56.13、ImageReward -1.232；只用 GAN 时 FID 34.19、Vendi 2.219。原文 Table 1 联合训练 FID 24.12。证据说明“覆盖完整分布”与“符合高质量/提示词目标”并非同一项成功条件。作者 SDXL 四步 FID 19.14 vs DMD2 19.20，增益很小，不应放大成超分恢复领先。

**旧判断→新边界**：少步蒸馏不只有轨迹模仿与最终生成分布两种选择；条件后验匹配是合理的离线训练候选。但它未引入实测观测 y、不检查虚构细节、没有手机 E2E 开销或实例保真，因此恢复方案、强判别式基线与 Judge 仍保持不变。**离线** teacher+stochastic student+GAN，多次学生采样；**在线** 1–N 次去噪调用。项目是否值得转向，需要独立的测量条件后验和相同预算的真实 IR 消融。

### 2026-11-18｜训练目标路线：改善训练效率不等于减少推理调用

[FDIR / Improved Fréchet Loss](../papers/arxiv-2611.20805.md)（2026-11-16 首传，**勿与 2026-08 同缩写 FDIR 混同**）是与 SinSR/OSEDiff 蒸馏、HYPIR/OMGSR 对抗训练并行的**冻结特征 Fréchet 分布损失**路线，而非一种新 NFE 调度。

| 一步恢复器如何训练 | 学习约束 | 必需额外模块 | 风险 |
|---|---|---|---|
| SinSR / OSEDiff（历史） | 教师轨迹、score/consistency | 教师网络及监督采样 | 训练算力，教师偏差 |
| HYPIR / OMGSR（历史） | 对抗+perceptual | 判别器/高质量目标 | adversarial instability |
| Representation Fréchet Loss（2026 方法前序）→ FDIR（新恢复适配） | 冻结多尺度特征的图像/patch distribution moments；历史 EMA 统计 | 冻结编码器及矩统计 | 可能奖励感知分布而忽略实例细节 |

作者在近 40 A100 GPU-hour 条件的 RealPhoto60 对照报告 MUSIQ 73.579（FDIR）、42.595（VSD）、52.089（GAN）；但 DIV2K-Val PSNR FDIR 19.414，OSEDiff 20.529 dB。**GO-E（训练与工程路线）**，支持无判别器/蒸馏教师的可行性，不足以支持真实细节更准确或真机更快。与 2026 Representation Fréchet Loss 属方法继承/适配，测试集内不同 backbone 的横向结果不构成无条件公平比较。

在线链仍为 LQ→一步恢复输出；离线 FD loss 训练的额外开销不可忽略。最小对照：固定同一 checkpoint、训练图像数、目标与训练 GPU budget，比较 FD / GAN / score 并报告真实内容/PSNR/MOS。**原有多步 vs 少步部署判断不变。**


### 在线复用训练退化模型的差值（2026-12-19）
[HazeCDG](../papers/arxiv-2612.28660.md)（PROBE / Bridge + Boundary refinement）直接复用LHD的HazeGen及DiffDehaze，50步采样不改；K=5锚点上同x_t/t的控制分支开关差g，eps_R-2g，缓存最近锚差。与FADIR回归方向/随机性控制并列：这里控制的是学习退化方向，而非改变随机性或蒸馏。Table3 RTTS FADE 1.135→.597但MUSIQ 64.609→64.589；Table7真实配对O-HAZE PSNR16.55→15.87、NH-HAZE14.27→13.98。只适配退化生成器（每集20训练pair）可部分挽回，非全量提升。RTX PRO 6000 3.378→3.954s/img、8.370→9.732GiB，不能称少步或加速。离线退化建模→在线差值引导是独立于数据生产的接口；需验证普通负向prompt、随机差值、等预算、配对GT及不同退化迁移；不自动推广RAW，不声称社区共识。

## 横向证据

GLOW-FM 原文 Tables 1, 3, 5 是本轮直接核验的主来源，详情见 [GLOW-FM card](../papers/arxiv-2610.31222.md)。

| 机制对照 | 作者报告（限定条件） | 不可推出 |
|---|---|---|
| TAESD + TVM vs TAESD + MeanFlow/ConsistencyFM | LSD-DLL、共同 48 GFLOPs / 124M 骨干：PSNR 20.3 vs 19.5 / 19.4 dB | TVM 对所有恢复任务和尺寸通用最优 |
| TAESD TVM vs SD-VAE TVM | LSD-DLL：TAESD 48 GFLOPs / PSNR 20.3；SD-VAE 471 GFLOPs / PSNR 19.6，但后者 MUSIQ 更高 | 小 VAE 在全部感知维度最好 |
| 判别式与生成式 | UHD-LOL4K 上 HVI-CIDNet PSNR 33.7 dB，GLOW-FM-S 30.3 dB | 一步生成已全面取代判别式恢复 |
| 数据规模 | GLOW-FM 将 LSD-DLL 对数增大时 PSNR 随之提升（论文 Fig.5） | 仅 TVM 解释跨域提升；仍有数据规模因素 |

表格中的 source fidelity 和实际手机部署是 **待验证问题**。作者对 DICM/LIME/MEF/NPE/VV 等无 GT 域主要报告 NR-IQA，不能当作内容准确性证据。

## 系统方案

**在线**：RGB 低光 → 观测/风险诊断 → 判别式 baseline 或少步生成增强 → 输出 → 事实保持与感知评价。除非额外设计 Router，否则两条是备选执行器而非必需联合链。

**离线**：真实配对或可审计的生成监督 → 匹配预算训练目标消融 → 可观察 GT 与无 GT 分层独立测试 → 同精度同输入尺寸比较完整设备延迟。生成器的 NFE 不等于完整时延，尤其 VAE 编解码不可忽略。

## 2026-11-11：暗光 SR 的修复方向与局部强度是不同控制轴（T03/T02/X01）

既有 GLOW-FM 等研究的主要问题是 LLIE 的一网络前向/紧凑潜空间与保真-计算权衡；暗光 **SR** 还要补丢失空间细节，尤其明亮可信区域、阴暗不可信区域需要不同动作。原有强基线包括 **RELLISUR** 配对低光 SR 任务、**Restormer / CATANet** 判别式方法、**DaLPSR** 的 degradation language prompt（2024，证明「语言描述退化」并非首次），**S3Diff** 的基于 diffusion prior 单步 SR（本文消融的 base）。

| 竞争机制 | 输入 / 控制 | 训练依赖与证据 | 核心边界 |
|---|---|---|---|
| 判别式 SR + 局部增益 | LQ RGB→one-pass restoration | 无 SD3 大先验；GT/paired 损失 | 极暗不可见细节无真实信息可恢复 |
| S3Diff / one-step generative SR | LQ/降质条件→统一 velocity | 预训练生成先验 + 任务数据 | 全局条件可能过度影响可靠明区 |
| **[DeLang-SR](../papers/arxiv-2611.10485.md)** | LQ 的统计→结构化 degradation language + visual tokens 控 velocity direction；spatial strength 控局部 Euler length | frozen SD3 + LoRA；作者 Table 4 在匹配 5K step：base 21.358→full 22.986 dB；无语言 22.433 | 无「纯数值 descriptor 而无文本」的同预算强对照；20,390.77 GFLOPs/0.448s，不是端侧轻量 |
| 多步 conservative / PnP 或 Grounded SR | 显式 observation constraints / ROI confidence | 额外 forward consistency 或可信参考 | 不能由生成分数直接保证纹理真实 |

**判断更新**：新增一个「**生成方向（降质类型/意图） vs 局部修复剂量（信号可靠性）**」的可控分解，但并不等于这一分解首创、也不证明语言是必须的。作者 RELLISUR x2 23.865 PSNR/0.2186 LPIPS，较 DOD 20.806/0.2557（各自训练和计算不同，不是同预算隔离）；真实 DarkFace NR-IQA 不代表真实性。**不变**：评估 NFE 必须结合完整 FLOPs、GPU memory、GT 真实性及输入可观察信息。

**系统**：离线 paired dark-SR + 低质统计→训练 token/strength predictor 和 SD3 LoRA→分层真实 GT、noise/lighting cross-camera 评估；在线低照低分辨图→统计语言/visual tokens→SD3 velocity→局部强度图→一次更新→高分辨输出并验证暗/亮保真。Agent 不必要。**行动**：PROBE，仅验证 numeric-only condition + deterministic spatial gain 是否可匹敌 language condition；不替换端侧 LLIE/TM。

## 已知物理算子的少步联合流：与低光增强并行的 inverse-problem 分支（2026-11-06）

**问题边界**：此前“一步”路线大多从 LQ RGB 学映射或潜空间运输，不显式接收当前拍摄的线性前向算子。本分支讨论已知 **y=Ax+n** 的反问题与 posterior 采样，任务条件不同，不能仅比较 NFE 就声称某方法优越。

| 竞争路线上下文 | 在线输入与状态 | 物理监督与训练 | 证据/失败边界 |
|---|---|---|---|
| 常规单步判别式/生成式 LLIE（GLOW-FM 等） | RGB LQ → RGB HQ | paired GT/潜空间目标；通常不显式要求 A | 强在快速特定任务；不自动满足相机 forward consistency |
| 已知算子条件化后验（[BAM](../papers/arxiv-2609.39660.md)） | y+A → posterior flow samples | operator-conditioned 生成训练 | 少步、主要已知 A；与下行工作为共同机制而非证实直接继承 |
| PnP-Flow / Flower / OT-ODE | y、A 与 learned prior → 多次逆求解 | 先验+后验/数据一致性更新 | 可显式约束物理，但 NFE、超参和假定 A 精确度重要 |
| **[Dual Flow](../papers/arxiv-2611.05843.md)** | y 初始化 measurement state；与 image state 同步 evolve | 联合 x/y flow、operator-dependent correlated Gaussian denoising sufficient statistic | 在已知线性 A/高斯噪声的 CelebA 模拟上作者有优势；无法推出未知 ISP、真实 shot noise、mobile latency |

**2026-11-04 v1 新证据**：Dual Flow 作者 Table I 的 100 张 CelebA/五种线性逆问题报告 Dual Flow-T 0.18s/image；与 PnP-Flow1 0.99s 的比较含具体作者实现及实验硬件，不是跨平台复杂度定理。它同时估计 clean image 和 noise-free measurement，强制结束时 y_hat=A x_hat；该物理一致性**不保证未知真实纹理被正确恢复**。Multi-trajectory mean 可改善 PSNR 同时牺牲部分 LPIPS，必须区分 distortion 与感知效果。

**判断更新**：从“少步生成是否够快”拓展出**先验运算预算 vs 可核验测量约束**两轴。对于已知 forward operator，优先尝试在相同 A/噪声假设下比较 Dual Flow/PnP/BAM，而不是把它作为低光 image enhancement 的即插即用模块。已有 GLOW-FM 的 RGB LLIE 1-NFE 性价比结论保持不变。

**完整方案**：离线已知 A+标定噪声/clean x 训练 joint-flow / 等预算 baseline；在线 y、A→image/measurement joint sampling→x_hat，再在 y 域检验观测拟合、在 x 域检验保真与 LPIPS，必要时报告不确定性。Agent 并非必需。真实 RAW 需另对 Poisson-Gaussian、CFA、AWB/CCM/TM 非线性与未知算子进行校准；该组合**尚未验证**。

**历史待核**：PnP-Flow、Flower、D-Flow 的原文和 matched compute；BAM 实验前向算子失配；真实相机设备端总时延。本节为新的相关但不等价任务分支，不改变原 survey 的低光优势/失败边界。

## 2026-11-26｜少步生成编辑器的任务适配与源图空间旁路（T03/X01）

[HazeFlux](../papers/arxiv-2611.32632.md)（2026-11-24 v1）把两个问题拆开：生成器是否会去雾、潜空间压缩后是否还能保持源图细节。既有 GLOW-FM 属紧凑潜空间与一步传输，HNDiff 属物理退化建模引导生成，DehazeXL 属高分辨率局部与全局上下文；HazeFlux 是预训练少步编辑器的任务适配与 decoder 空间信息旁路，不是 skip connection 首创。

| 路线 | 输入与控制 | 收益/边界 |
|---|---|---|
| DehazeXL / 判别式去雾 | 雾图 patch + 全局上下文 | 不必调用生成先验，强基线 |
| HNDiff / 物理建模 | 雾和噪声过程引导扩散 | 物理假设的适用性 |
| GLOW-FM / 少步传输 | LQ → 紧凑 latent → 一步端点 | 低光任务，非去雾直接比较 |
| HazeFlux | 雾图条件 + 噪声 → 4-step FLUX → gated decoder skip | 保留源空间细节，仍可能生成错误内容 |

Table 4（作者结果）Merge-HAZE PSNR base 11.94 → LoRA 20.61 → decoder adapter 20.98；I-HAZE 24.55→24.30 是反例。主收益来自任务适配，decoder增量小且依域。总参数7.98B，适配参数12.55M+33.4M；1024² RTX4090 报告3.44→3.75s，不是手机端到端时延。

离线：真实配对雾/清晰图→训练LoRA（latent+pixel监督）→冻结第一阶段并训练decoder adapter；在线：雾图编码与提示词作为条件，从噪声采样4步，同时源图空间特征送decoder→输出RGB；Agent非必需。比较相同checkpoint、相同decoder参数预算的普通decoder与gated skip及简单频率融合，按雾浓度/颜色/边缘/细节事实分层。**GO-E：有工程价值，不直接换现有恢复链。** 未决：真实手机夜景雾、全分辨率端到端、普通decoder同预算消融、训练数据域与原始权重可用性。

## 判断与缺口

**旧判断**：采样步数是生成式恢复的主要资源瓶颈；多步方法会持续降低 NFE。

**新证据**：GLOW-FM 在 TVM / TAESD / HDiT 条件下以 1 NFE 获得部分数据的竞争性成绩，独立目标消融提供局部支撑；但 LOL-v1 和 UHD-LOL4K 保真指标不全优。

**当前判断**：1 NFE 是可信**设计点**，不是共同最优点；评估应以真实保真、训练预算、表示损失与硬件 Pareto 为依据。

**待补**：逐篇核验 ELIR、TVM 原始论文、IllumFlow/Consist-Retinex、ReDDiT 的同设置训练；多次采样/零步判别式基线；4K实测、端云边界、人物文字真实感。

**记忆反例**：GFLOPs 最少的方案不必是恢复 PSNR 最好；NR-IQA 优势不等于真细节恢复。

## 2026-11-12：视频人脸 one-step 与表示侧控制

**DVFace v2**（arXiv:2604.14560）补充了实际效率对照：81 帧、512×512、单张 A6000、one-step 15.13 s，约 5.4 FPS；相对 SVFR 和 Upscale-A-Video 的作者测量分别约 15.2×、23.1×。这把“one-step 更快”从结构性推断推进到单卡实测，但仍不是 30 FPS 实时视频，长视频还需 chunk-wise 处理，chunk 边界一致性是明确风险。核心架构仍是 spatial/temporal dual-codebook + asymmetric fusion，不是新的一步生成理论。

该分支与 [DicFace](https://arxiv.org/abs/2506.13355) 的时序 codebook 思路竞争/互补；DVFace 的主要工程增量是把先验注入 one-step Wan2.1 backbone。真实视频缺少可靠 HR GT，NR-IQA 与 temporal metrics 不能替代身份/结构事实验证。

**相关新入口：**
- [DVFace v2 canonical card](../papers/arxiv-2604.14560.md)
- [LR-anchored Real-ISR preference optimization](lr-anchored-real-isr-preference-optimization.md)：离线 reward 优化与在线视频恢复是不同系统角色。
- [VAE-aware HDR representation](vae-aware-hdr-representation.md)：表示侧的 HDR/VAE 接口是另一条独立分支。

## References

- [HazeFlux v1](https://arxiv.org/abs/2611.32632v1) · [HNDiff](https://arxiv.org/abs/2608.10995) · [DehazeXL (CVPR 2025)](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_Tokenize_Image_Patches_Global_Context_Fusion_for_Effective_Haze_Removal_CVPR_2025_paper.html)


- [PMD / arXiv 2611.26629v1：文生图条件后验少步蒸馏（2026-11-22 historical backfill；非恢复直接证据）](https://arxiv.org/html/2611.26629v1)
- [DMD2 / NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/54dcf25318f9de5a7a01f0a4125c541e-Abstract-Conference.html)

- [GLOW-FM / arXiv 2610.31222v1](https://arxiv.org/abs/2610.31222v1)
- [该论文正文 Related Work 及 Tables 1–5](../papers/arxiv-2610.31222.md)
- [Dual Flow / arXiv 2611.05843v1](https://arxiv.org/abs/2611.05843v1)
- [DeLang-SR v1](https://arxiv.org/abs/2611.10485v1) · [canonical card](../papers/arxiv-2611.10485.md)
- [T03 总图](../LITERATURE_MAP.md)

## 2026-12-02｜训练期局部残差分布监督：OTTER
[OTTER](../papers/arxiv-2611.40957.md)（GO-E，New route + Boundary refinement）将 Drifting（2026-02，原摘要已核）应用到配对恢复，解决每个条件仅一个 HQ 样本时的样本不足：取单图内相近恢复残差的正负样本，构造非参数 drift target，只在解码高频回归，保留 L1/LPIPS。

| 路线 | 分布监督来自哪里 | 训练/在线分工 |
|---|---|---|
| DMD/VSD、教师轨迹 | 教师与辅助 score/trajectory | 训练昂贵、少步在线 |
| FDIR（已有卡） | 冻结特征全局与patch统计 | 训练匹配统计、在线一步 |
| OTTER | 单图 HQ 与学生相对 LQ 的局部残差 | 训练局部检索/漂移，在线一步 |
| 普通配对重建/高频损失 | HQ 像素、特征、高频 | 最强低成本必要对照 |

Table5 RealSR full25.94dB；去内部检索22.33、raw latent替代残差23.17、latent regression替代HPR21.74。最后一项同时改变回归空间与频段，不能归因到高频一项。作者33人×20+20案例人评支持但规模有限。一步训练 backbone forward不等于总成本，仍有冻结VAE、近邻、双解码和特征损失。**旧→新**：除教师、全局特征矩外，加入图内局部样本构造路线；不变：恢复真实性必须由配对与独立事实检验支持，不能由分布分数代替。离线 LQ/HQ/student→残差匹配→detach drift→HF/L1/LPIPS；在线 LQ→单次网络→RGB；无Agent。最小实验固定模型/训练预算，普通高频损失 vs 局部 drift，分重复纹理与独特结构。待验证同预算训练成本、原生4K和手机运行。原文 https://arxiv.org/html/2611.40957v1 ；Drifting https://arxiv.org/abs/2602.04770 。FDIR本轮仅复用原卡作为追索线索，未重读全文。



## 2026-12-16｜FADIR：把扩散恢复的保真—感知取舍拆成两个可控误差源

[ FADIR / Fidelity-Aware Diffusion for All-in-One Image Restoration ](../papers/arxiv-2612.19565.md)（2026-12-12 v1；GO-E；T03主，T05/X01连接；New route + Boundary refinement）将问题从“回归还是扩散”细化为：扩散反向轨迹中的估计误差与采样随机误差能否分别控制。其路线是冻结回归恢复器提供global/local参考上下文，扩散score网络同时保留原始LQ输入，再用小权重trajectory anchoring约束每步预测；推理噪声尺度gamma则调节随机性。

作者五任务报告deterministic平均31.12 dB PSNR / 0.924 SSIM，stochastic平均LPIPS 0.059；这是不同工作点，不是同一输出同时达到。gamma扫描呈现PSNR下降、LPIPS改善；去掉上下文的消融损失约0.90 dB。H100 512²、batch1计时100 NFE 1.92s，5 NFE约0.149s，仍非一步或移动端证据。paired training是明确边界；LPIPS不能替代内容真实性审计。

**关系与判断**：与IR-SDE为直接采样框架承接；与DA-CLIP/DiffRes是LQ条件扩散对照；与DiffBIR共享回归先验条件化思想，但FADIR仍把原始退化输入保留给扩散过程，避免将回归结果变成唯一信息通道。旧判断“保真/感知常由训练目标固定取舍”→新增“可在单模型推理时通过gamma/rho调节工作点”；不变的是生成自由度仍需源图证据约束，且推理成本/配对GT/真实性验证不能省略。

**系统方案**：离线 paired LQ/GT→训练回归参考器→冻结→训练LQ+global/local context条件扩散；在线 LQ→回归参考→上下文→扩散采样（gamma/rho）→输出→独立保真审计。Agent不是必要组件。保留为桌面恢复研究路线，不替换端侧确定性基线；当前地图不支持其直接迁移至RAW/ISP。
