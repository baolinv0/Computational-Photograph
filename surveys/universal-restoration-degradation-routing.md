# 统一恢复的退化建模与专家扩容：更大模型何时更稳健？

版本 v0.1｜2026-11-06｜主主题 T03，连接 T05/X01

目录：[问题](#问题) · [竞争路线](#竞争路线) · [前序与本轮增量](#前序与本轮增量) · [证据与反例](#证据与反例) · [完整方案](#完整方案) · [覆盖缺口](#覆盖缺口)

## 问题

一个 restoration network 在噪声、模糊、雨雪、压缩和多项叠加下，能否以有限可执行预算恢复原场景，而不因退化识别错误选错专家？这与“用 Agent 选择多少个工具调用”不同：这里训练期就将不同恢复子能力嵌入同一个执行器。

记忆锚点：**识别越细、专家越专，错误路由的损害也越大；通用性取决于识别不确定性下能否退回粗粒度。**

## 竞争路线

| 路线 | 输入与条件控制 | 训练监督/执行表达 | 主利益 | 失败边界 |
|---|---|---|---|---|
| 单任务专家 | 专门数据/明确退化类别 | 每退化训练独立模型 | 高专项 PSNR，基线可控 | 部署多模型、未知退化 |
| 单 backbone 混合恢复 | RGB LQ，隐式识别 | PromptIR/InstructIR/Restormer 类统一模型 | 参数共享、简洁 | 任务冲突、极端复合退化 |
| 固定粒度专家路由 | 图像退化表示 → expert | MoCE-IR 类 MoE | 用专家减少冲突 | 细粒度 OOD 误识别、像素非均匀 |
| **层级 + 退化置信/区域路由** | 图像/局部 degradation map → 路由层级和 expert | ICLR2026 UniRestorer → [UniRestorer++](../papers/arxiv-2611.06042.md) 扩至多层 LoRA 和局部 top-1 | 可扩容且按不确定性回退 | 标签/路由 OOD、权重存储和训练成本 |
| **已训练恢复专家的后验参数合并（非MoE）** | 共享底座的数个task-tuned U-Net → 融合权重 | [OptIMerge](../papers/arxiv-2611.07543.md)：冻结专家，用少量配对数据优化attention/conv通道和空间对齐 | 一份网络覆盖多退化，消除路由模型权重池 | 需要额外校准训练；不能消除任务冲突或推理步数 |
| 内部动作后训练 | LQ、已有router/mask → 有界随机调制 | [IRPO v4](../papers/arxiv-2512.00814.md) GT/专家/任务奖励GRPO，确定性推理 | 强化已训内部路由，不扩充外部工具 | 训练成本、奖励偏差、可调制backbone依赖 |
| **密集空间先验条件化（非MoE）** | 同一LQ → 多尺度SDP及空间μ | [DAIR v4](../papers/arxiv-2509.17792.md)：冻结VAE先验、空间路由/门控/仿射 | 条件粒度与配准可直接审计 | 场景与退化耦合、额外空间信息量、严重退化 |
| 外部 Agent 工具池 | 状态/目标 → 工具、顺序、重试 | [HarnessIR](../papers/arxiv-2610.10133.md) 或专用工具系统 | 动作动态组合、可验证 | 搜索/评估成本与不可观察真值；**不等于网络 MoE** |

数据路线分别是单项合成、组合合成 CDD-11/50、真实配对和无真值的 OOD 使用；不得用同一 GT 假设对所有路线归因。

## 前序与本轮增量

[UniRestorer (ICLR 2026)](https://proceedings.iclr.cc/paper_files/paper/2026/hash/04fb0ea2010694af12735724a601a3b4-Abstract-Conference.html) 已有 hierarchical clustering、granularity estimation、multi-granularity mixture experts；这是**直接前作**而非“2026-11 首次提出层级路由”。

2026-11-04 arXiv 首发 [UniRestorer++](../papers/arxiv-2611.06042.md) 的可证增量：hierarchy LoRA 大规模扩容、dense degradation representation、local/region-aware routing、CDD-50 从单项到五重组合退化 benchmark。与 MoCE-IR、PromptIR 等是部分可比较的**竞争路线**；与外部恢复 Agent 是分层互补（综合推断），不是直接继承。

## 证据与反例

作者在七单项测试报告：UniRestorer 31.81→UniRestorer++ 32.24 dB，CDD-50 OOD 23.09→23.46 dB；这是论文内部特定权重和数据条件，不是独立复现。

对于 512×512 输入，同量级模型 UniRestorer++ 为 176M / 1255 GFLOPs / 0.515s (A6000)，UniRestorer 为 171M / 1156G / 0.484s：局部路由增加实际成本。其 2.9B 总参数 scaling 改善 OOD PSNR，但**总权重/内存/训练预算极大**，不能从 active-expert FLOPs 近似固定推出手机可部署。单任务 SIDD NAFNet 40.30 vs 新模型 2.9B zero-shot 38.72 dB 是明确反例。

挑战可信性：CDD-50 在作者构造的合成复合退化条件下有优势；能否泛化真实 ISP 域、RAW/视频/新硬件噪声/几何运动仍未定。更大模型与更多合成数据是重要替代解释；作者做了 dense/vanilla MoE 对照但并非完整等总成本匹配。

## 2026-11-07｜参数后验合并：不是多专家在线路由

**新证据**：[OptIMerge](../papers/arxiv-2611.07543.md)（Google，2026-11-05 v1，GO-E）基于 Model Soups (2022)、Task Arithmetic (2023)、TIES/DARE 的已有合并问题，新增在**dense I2I restoration diffusion**网络中对attention语义通道与convolution空间滤波器分开对齐。冻结两个或三个同底座已微调恢复专家，100–500校准图训练约3.2M融合参数，不是无需训练的简单平均，更不是按图像退化在线切换专家。

**作者同设置对照（Table1/4）**：motion OID+defocus DPDD组合，OID PSNR naive soup 20.88、joint 22.59、Opt 22.72、single expert 22.92；DPDD Opt 23.91高于joint23.37和single23.39，但DPDD LPIPS Opt 0.2191不及single0.2023；DPDD+SR上Opt SR21.12低于joint21.24。卷积Cayley变换加益有消融证据，attention对齐是主要增益基础。

**判断更新**：统一恢复存在至少三条独立可选控制：训练期共享网络、动态层级MoE、**多个已训专家的后验权重合并**。Opt合并可节省在线存储多模型成本，却要付出离线优化和32-step DDIM推理；没有实机吞吐/显存的等价对照时不能称端侧更快。与UniRestorer++是竞争部署表示（综合推断），不是直接继承。**不变**：专用小模型仍是强质量/设备基线。

**行动**：GO-E 给“已有同底座专家、离线允许校准”的情形，不强制替换独立TM/ISP。最小判别：同expert checkpoints、校准数据、算力预算比较simple soup、LoRA joint refresh、Opt和独立任务专用模型，配套保存质量—推理成本Pareto。

## 2026-11-20｜退化组合的“当前状态交互”与静态任务路由不同

**新增研究**：[Beyond Additive Composition / PROBE（2026-11-18 arXiv v1）](../papers/arxiv-2611.23889.md)，裁决 **PROBE / New route + Boundary refinement**。先前问题主要是分类/描述单个退化因子、选择专家或组合预先定义的退化标签；这篇将问题改成：**当低光程度变化时，雪、雾、雨等退化表观敏感度是否随之变化？** 这与下方 UniRestorer++ 层级 MoE、OptIMerge 训练后模型融合竞争的是不同的控制变量，非继承链。

| 路线 | 测量/条件变量 | 在线机制 | 最强替代解释 |
|---|---|---|---|
| OneRestore / DPL / CART（引用前序） | 退化类别、原型、静态关系/组合 | 特征条件或专家路由 | 合成组合覆盖质量 |
| UniRestorer++（既有） | 退化层级、不确定性、局部路由 | 多专家选择 | 总参数/训练数据规模 |
| OptIMerge（既有） | 一组已训任务专用模型 | 离线合并，在线无路由 | 更多校准训练和专家起点 |
| **PROBE（新）** | 每窗退化状态τ、有限差分交叉响应、对单退化参考的相对偏差ΔD | 状态/响应调制小型NAFNet | 静态坐标τ和参考差已解释多数增益 |

作者在 CDD-11 的均值 PSNR 30.77dB vs CART 29.95（作者各自报告，同一基准但不是严格同预算对照）；同骨干消融28.98→坐标τ 30.17→坐标τ+ΔD 30.63→完整30.77 dB。**仅在τ+ΔD上加入额外响应D，增量是0.14dB**；不能把总体收益归给“发现物理退化耦合”。SCD-15 是四个因子15种非空组合/三级严重度的合成测试；真实世界只做定性，端侧未测，跨域性能不能从其中推出。

**地图判断**：从“复合退化分类与路由”增加“状态条件交互”的连续表示；之前“更多专家不等于端侧更优”、“单任务专用模型仍是强对照”的判断保持。相互关联属于**综合推断**，直接引用/基础方法依原文§2.2/§4。**完整方案**：离线clean/单因子多强度/组合合成→语义轴和severity校准→冻结测量器→训练状态/响应条件化NAFNet；在线输入RGB→K维局部τ及响应R/ΔD→恢复→独立检查；Agent非必需。行动仅新增可证伪对照，**不改当前手机 ISP、TM 或恢复执行器**。最小实验固定训练预算与NAFNet，比较τ、τ+ΔD、完整、等算力随机probe，对独立实际混合退化和非目标结构保持分层评价。原文v1 §2/§4/表1–5已选段核验，未独立复现。

## IRPO v4：内部动作的后训练跨骨干边界（2026-12-05 Update）
[IRPO](../papers/arxiv-2512.00814.md) v1 2025-11-30；仅v4新增A.5/A.7计本轮实质更新。AdaIR Beta频域调制为旧机制；v4 PromptIR三路router Dirichlet策略，prompt bases和主encoder-decoder固定。同hard数据/30epochs/crop/L1 consistency，三任务/五真实域PSNR：base 32.06/21.71，routing 32.12/21.91，GDM 32.20/22.03，full 32.40/22.54。旧AdaIR Table5监督GDM22.16、奖励蒸馏22.89、GRPO23.73，说明路由和监督也是贡献，不能把全增益归RL。
旧判断：内部RL收益可能绑定频域mask。新：在另一种显式路由backbone上有较小正收益；不是任意网络可迁移。与MoE训练、静态路由及监督hard FT竞争；与外部Agent、生成扩散RL不是同一执行层。
离线：预训练恢复器→难样本→随机内部动作候选→GT保真/质量与VLM专家、任务信号奖励→GRPO。在线：LQ→确定性调制→RGB，不在线调用VLM。最小判别固定backbone、难样本、预算、候选与奖励，对照监督GDM、reward distill、GRPO，独立真实测试；训练成本不等于推理成本。不自动更换当前手机执行器。IQA Map H2 [训练反馈](artifact-grounded-reward-and-verification.md)。
原文 [v3](https://arxiv.org/html/2512.00814v3) / [v4](https://arxiv.org/html/2512.00814v4)；选段差分非独立复现。

## 2026-12-14｜盲恢复的“存在”与“授权去除”分离
[Blind One-to-Any](../papers/arxiv-2612.17964.md)（T03/T06/T05/T04，GO-E）对比 OneRestore/CURE 组合可控路线：RGB+K-bit目标请求→浅层特征固定正交块投影及请求门控→单次前向；训练全部子集的部分恢复GT和对齐损失。未授权退化应保留、缺失退化请求应近似no-op。表1三任务IER（1dB）0.848 vs no-exposure 0.383，1/2/3重退化0.983/0.900/0.724；附录五任务 partial 0.401，扩展困难。表2 CCDD11 remove-all30.99 vs CURE28.28，但 low+haze只dehaze33.21 vs35.50；空请求49.99 vs57.05，不是逐像素恒等。旧判断“盲路由识别退化再选择恢复”→增加显式授权空间；无需外部Agent搜索/评价，真实多退化待测。不把正交表征解释成物理独立。最小对照固定输入与预算交换请求bit，测目标恢复、非授权变化、空请求和不存在退化。交叉 [选择性恢复](selective-task-aware-restoration.md) 与 [IQA Map](artifact-grounded-reward-and-verification.md)。


## 2026-12-20｜DAIR v4：空间先验的信息内容与空间对齐分别审计（Update）

[DAIR canonical card](../papers/arxiv-2509.17792.md)；v1 2025-09-22，v4 2026-12-17/12-18替换公告。GO-E / Boundary refinement + Supporting evidence；旧2025架构并非新增。与PromptIR/DFPIR竞争的是条件表达；与UniRestorer++空间专家和ExplicitIR内部策略场互补/竞争（综合推断，不声称继承）。

### 条件空间路线比较的增量
| 条件表达 | 信息/执行位置 | DAIR v4 同骨干四任务对照（PSNR） | 边界 |
|---|---|---|---|
| GT类别、类别+严重度 | 空间常数、任务信息 | 25.53 / 22.59 | 真标签不等于空间恢复上限 |
| Global 1×1 / coarse 4×4 SDP | learned prior池化后插值 | 23.52 / 24.11 | 也改变信息量 |
| Full-resolution shuffled SDP | 保留密集值、破坏空间配准，各变体重新训练 | 22.10 | 不同训练条件，不是单纯在线干预 |
| Full-resolution aligned SDP | 场景对齐的先验，value路由、空间gate、scale/shift | 26.90 | 先验含场景，不是独立物理退化场 |

Table2 同prior encoder/恢复骨干，1900图四任务；clean输入 global20.60/shuffled32.93/aligned37.79。Table3另一配对场景子集：正常25.58、仅场景交换20.41、仅退化交换17.88、均交换15.75；附录C.1 normal27.76与主表数值/子集口径待核。六任务总体28.15 dB早在v3出现，v4新增强基线R2R26.81且去模糊更强；低光+雪也有OneRestore反例。16.39M/43.76G（256²，含冻结编码器）非手机时延。

**旧→新：** 从“局部专家/空间条件能改善恢复”具体化为“应独立检验条件的粒度、配准与内容”；不把 dense prior 等同纯退化，也不以单篇证明通用局部网络优于全局。强替代解释是额外场景信息或普通spatial skip，仍需等容量对照。历史前序 PromptIR（全局条件）、MPerceiver（多尺度视觉提示）、DFPIR（条件特征扰动）均已有空间/条件化研究，不是首次空间恢复。

**系统接口：** 离线退化RGB自重建VAE+分类对比→冻结先验编码器→paired clean监督恢复器；在线LQ→dense SDP与μ→luma/chroma feature modulation、频域gate、空间仿射→RGB；无Agent、外部任务标签或采集动作。行动：新增审计方法，不换现有执行器；固定输入/骨干/训练预算，比较global/coarse/aligned/shuffled+同容量普通spatial feature，并做2×2场景/退化交换，独立真实配对、clean identity、完整成本。尚缺真实跨相机、极端退化、训练种子与端侧证据。原文[提交记录](https://arxiv.org/abs/2509.17792)、[v3 HTML](https://arxiv.org/html/2509.17792v3)及v4 versioned全文提取；未独立复现。

## 完整方案

**离线（层级MoE）**：真实退化/标注可信 GT + 合成单/复合退化及独立 held-out compositions → 学习 degradation representations 和 hierarchy → train shared trunk+experts → train granularity uncertainty/local routing → 外场 OOD 验证、成本曲线和 specialist 比较。

**离线（后验merge替代路线）**：共同预训底座→分别task FT→冻结专家，收集各任务小校准集→仅优化融合/通道对齐系数→独立多任务测试与成本核算。在线只执行一份合并网络，**无MoE路由**。

**在线**：RGB LQ → degradation identification and confidence → spatial hierarchy expert routing → one selected expert per location / shared trunk → restored RGB → fidelity/perceptual evaluation；可有独立的任务级 Agent，但 UniRestorer++ 本身不需要 Agent。

**旧→新**：之前仅有在多任务下粗/细专家能互补的机制论证；新加入同一扩容族、CDD-50 和真实集的性能/成本曲线，说明专家容量扩展必须与退化不确定性适配。**不变**：单任务轻量模型依旧是强基线，当前端侧 photofinishing/TM 方案不能用此论文直接替换。裁决 GO-E（研究与 benchmark / non-mobile executor）。

## 覆盖缺口

待核验 PromptIR / MoCE-IR 原文训练预算、复合退化数据与新增 2.9B 的同活跃参数匹配；公开 checkpoint 是否和论文 v1 一致；手机 GPU/DDR 和 4K 运行成本；真实几何和色彩 GT 可信性。只核验 UniRestorer++ 选定原文章节与 UniRestorer 官方 ICLR 摘要。

- [OptIMerge 原文 v1](https://arxiv.org/html/2611.07543v1)
- [Model Soups 2022 前序](https://arxiv.org/abs/2203.05482)
- [UniRestorer++ 2026 原文](https://arxiv.org/html/2611.06042v1)
- [ICLR 2026 原始前作](https://proceedings.iclr.cc/paper_files/paper/2026/hash/04fb0ea2010694af12735724a601a3b4-Abstract-Conference.html)
- [UniRestorer++ canonical card](../papers/arxiv-2611.06042.md)


## 2026-12-17｜PixRestore v2：恢复原生像素扩散的单步工程化

[PixRestore](../papers/arxiv-2608.16793.md)（arXiv v1 2026-08-17，v2 2026-12-15；GO-E，Engineering maturity + Boundary refinement）将统一恢复从T2I latent适配路线拉回恢复原生pixel-space：patchified RGB flow matching + 冻结DINO多层条件 + LQ-only adaptive router，训练期LQ/HQ层相似度构造可靠性q/r监督，最后DINO特征对抗微调为单步生成。v2原文报告2.83M训练图、8任务；约53.70M总参数，A800 batch-1 512²约44ms。单步微调相对多步模型PSNR 28.07→28.49、LPIPS .1202→.1120、MUSIQ 53.34→55.52；相同350k迭代下flow预训练+单步相对直接回归PSNR 27.00→28.49。作者还提供600张无GT真实图，但其NR指标不构成真实保真证明。与PromptIR/DINO-IR回归、DiffUIR恢复原生扩散、FoundIR-v2/Flux-IR latent适配是竞争路线；与ScaleSR的无VAE像素DiT是共同方向而非推断继承。旧判断“像素空间保留细节但扩散成本高”→新增单步蒸馏的作者证据，仍须保留真实GT、手机/4K完整成本缺口。在线不含HQ分支；离线HQ只构造可靠性目标。主卡已建立，未独立复现。
