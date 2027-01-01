# HDR 文献地图：观测、重建、显示与评价（2024–至今）

更新与检索截止：**2026-12-06（Asia/Shanghai）**。主主题 T01，连接 T02/T03/T04/T05/T06/X01。本文沿用原 `HDR/HDR_Papers_and_IQA.md`，作为 HDR 全局入口；已有专题保留唯一正文，不另建同题 survey。

**核心判断：HDR 不能只按“回归、Transformer、扩散”分类。先分清增加了什么观测、输出是什么、目标由谁定义，再判断模型的增量。** 2024–2026 的有效进展同时发生在真实曝光利用、训练数据、生成表示、低成本算子和评价协议。以下五条路线并行，尚无一种方法全面替代其他路线。

本轮结构化核验 **64 项研究记录**：52 项重新阅读原论文的方法、实验、附录或实现选段，12 项限于原摘要、官方项目或代码说明。它们不是 64 篇“新发布论文”，也不是 64 篇逐页全文精读。两项 2023 首传、2024 发表的工作保留为历史锚点；其他较早前序与旧索引单列。所有结果均为作者证据，没有进行独立复现。详细范围和补查轨迹见[研究记录](../archive/RESEARCH_2026-12-06_HDR.md)。

## 目录

- [先分清五类问题合同](#target-contracts)
- [五条主路线与记忆锚点](#route-map)
- [2024–2026 的技术变化](#evolution)
- [路线比较与判断更新](#route-comparison)
- [数据与评价：什么可以作为真值](#truth-and-evaluation)
- [完整系统方案与成本](#system-contracts)
- [研究关系与阅读顺序](#relations-and-reading)
- [64 项可搜索文献索引](#paper-index)
- [覆盖缺口、版本修正与漏检核对](#coverage-and-corrections)
- [既有文献笔记与标准入口](#legacy-reading-notes)

<a id="target-contracts"></a>
## 先分清五类问题合同

| 问题合同（可交叉） | 输入与输出 | 谁定义正确性 | 不能混用的结论 |
|---|---|---|---|
| 场景辐射重建 | 曝光/响应已知的 RAW 或多帧 → scene-linear HDR | 真实测量、标定与成像模型 | 更亮、更悦目或更高 NR-IQA 不等于更准确 |
| 显示 HDR / SDR→HDR | 已处理 SDR → PQ/HLG、gain map 或显示参考 HDR | 指定峰值、色域、渲染意图及目标数据 | PQ 编码结果不是自动校准的场景辐射 |
| 多曝光融合 MEF / Tone Mapping | 多曝光或 HDR → 用于观看的 RGB | 对比、细节、颜色、偏好或教师目标 | MEF 可以不输出中间辐射图；不能与辐射 PSNR 打同一榜 |
| 生成式 HDR | 不完整测量或文本 → 可能的 HDR 内容 | 观测约束、先验与目标分布 | 生成的曝光栈不增加独立真实观测；一致性不等于真实性 |
| 任务 HDR | RAW/多曝光 → 检测特征、检测结果或任务友好图像 | 下游标签与任务效用 | mAP 提升不能直接证明摄影观感提升 |

生成式是跨目标的机制，既可输出场景线性HDR，也可输出显示参考内容；表中的合同可交叉，不是互斥任务分类。

早期锚点（不是新推荐）：[Mertens 等 Exposure Fusion, 2007](https://www.tommertens.com/old-academic/exposure_fusion/index.html) 已明确直接融合到观看图像；[HDR+, 2016](https://doi.org/10.1145/2980179.2980254) 以保高光的恒曝光 Bayer burst 降噪；Eilertsen 2017 / SingleHDR 2020 则讨论单图缺失信息的学习重建。前两项本轮重查原项目/原摘要；后两项保留旧文献入口，未升级全文核验范围。新方法与这些前序的关系，默认是问题或抽象机制联系，除非作者明确引用为继承。

<a id="route-map"></a>
## 五条主路线与记忆锚点

| 路线 | 稳定问题 | 3–5 个代表锚点 | 当前判断 |
|---|---|---|---|
| A 增加真实观测 | 有哪些光子/曝光/时间信息值得在采集时保留？ | 光学随机化单次 HDR、CodedHDR、EventHDR、event+SPAD、LuckyHDR 采集层 | 先比较输入信息与采集代价，再比较反演器；单次采集不保证无运动模糊 |
| B 利用已有观测 | 如何对齐、去噪、补齐时间点并保住可靠像素？ | HDRFlow、SAFNet、S2R-HDR、LuckyHDR、ApexHDR | 数据分布、可靠像素选择和中间候选质量与网络结构同样重要 |
| C 推断缺失信息 | 已被裁剪/噪声/ISP 丢失的信息怎样补全？ | IntrinsicHDR、GMNet、ExpoCM、LumiVid、UniHDR | 确定性分解、gain map 与生成方法并行；需分开可测区域与无证据区域 |
| D 定义渲染输出 | 怎样把辐射或曝光栈变成可控、低成本、符合目的的结果？ | UltraFusion、MELD、DPRNet、FastGaMer、task-oriented TM | 低分辨率决策＋高分辨率算子是重要工程路线；人眼目标与机器目标独立 |
| E 判断是否正确/好看/有用 | 保真、可见失真、偏好、任务效用如何分别量化？ | ColorVideoVDP、HDRQA、TM metric adaptation、HDR-VLM、Beyond8Bits | 显示条件、参考来源与标签定义决定分数含义；相关性不等于候选控制收益 |

```mermaid
flowchart TD
 S["场景与摄影或机器目标"] --> A["采集：曝光、传感器、帧数"]
 A --> O["真实可用观测"]
 O --> B["对齐、去噪、融合"]
 O --> C["缺失区推断与生成"]
 B --> H["辐射或显示 HDR 表示"]
 C --> H
 H --> D["Tone Mapping、Gain Map、显示输出"]
 O --> T["任务特征与检测"]
 D --> E["分开评价保真、质量、偏好"]
 T --> U["任务效用与成本"]
 E -. "可选反馈" .-> A
 U -. "可选反馈" .-> A
```

图为综合系统接口，不是几篇论文已联合验证的系统。训练数据与评价在各条路线共享，但真值合同不能跨路线直接迁移。物理基础复用CameraPaper的[HDR噪声/ZSL/LOFIC专题](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/hdr-tone-mapping/hdr_capture_noise_zsl_lofic.md)，渲染参数化复用[局部TM五范式](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/hdr-tone-mapping/local-tone-mapping-paradigms.md)。本轮不重新核验其中所有旧传感器规格。

相邻 [RAW 低光 3D 重建](../surveys/low-light-raw-neural-rendering.md) 需要多视角与每场景优化，保留独立正文。

<a id="evolution"></a>
## 2024–2026 的技术变化

**2024：把“重建一张图”拆成更明确的子问题。** HDRFlow、SAFNet 在大运动、跨曝光对齐和有用区域融合上推进；Real-HDRV 提供实采构造的数据，NECHDR 显式补缺失曝光。另一侧，VITM-TC 利用普通视频中的时间线索，IntrinsicHDR 拆反射与光照，Bracket Diffusion / LEDiff 将已有生成先验用于曝光扩张。ColorVideoVDP 与 HDRQA 给出两种不同的 HDR 感知评价接口。

**2025：数据、目标表示与任务条件开始成为主要变量。** S2R-HDR 研究可控渲染与真实域差距；GMNet、GM-Diffusion 将 HDR 拆成 SDR base 与 gain map，RealRep 显式建模未知退化。UltraFusion 用生成器改善大曝光差融合的外观，但其结果属于观看图像。DPRNet 与 task-oriented TM 展示渲染目标不只一种：前者面向图像再现，后者由检测损失定义目标。这里按最早已核公开材料归年，不按较晚会议年份重新计新。

**2026：可靠观测、生成表示和实际成本被更明确地放回系统中。** LuckyHDR 约束像素来源，RawHDRV 利用恒曝光 RAW 的时空互补，CodedHDR 把曝光编码和噪声 likelihood 放入反演；UniHDR 说明锚定也必须考虑噪声和响应曲线。X2HDR、DiffHDR、LumiVid、Dark Matters 针对 pretrained VAE 的 HDR 表示问题给出不同解法。FastGaMer、ExpoCM、MELD 分别探索结构化算子、一步生成、教师离线化。评价进一步区分跨显示再现、创作偏好和真实 UGC 质量。以上是多条证据支持的研究方向，不是已形成统一最优方案的共识。

<a id="route-comparison"></a>
## 路线比较与判断更新

### A / B：从增加观测到可靠融合

| 比较轴 | 代表路线 | 本轮核到的关键证据 | 判断更新 |
|---|---|---|---|
| 真实曝光多样性 | 光学随机化单次 HDR、CodedHDR | 商用快门/光学编码与空间长短曝光使输入信息增加；CodedHDR 实采没有配对 HDR GT | 与普通单曝光模型的差距包含测量优势，不能全归于扩散 |
| 对齐是否服务最终重建 | HDRFlow、F2HDR、SAFNet | HDR loss、flow adapter、可靠性 mask；更低 flow EPE 未必产生更好的 HDR warp | 以重建误差与遮挡/饱和区域表现评价对齐，不只看通用光流榜 |
| 数据是否足够真实 | Real-HDRV、S2R-HDR、RawHDRV | 实采目标存在顺序包围/分步运动；渲染可有精确动态 GT，但仍需域适配 | “真实拍摄”与“同时刻辐射真值”分别登记；synthetic scale 不能代替真实域验证 |
| 限定输出来源 | LuckyHDR | 预测位移与非负归一化权重，匹配数据重训强基线；实测手机单次合并 | 参数少与约束明确有工程价值；错误对齐仍能产生鬼影，凸组合不是保真定理 |
| 参考帧本身不可用 | NECHDR、ApexHDR | Apex 用相同曝光邻帧匹配补参考时刻缺失曝光，再去噪参考，最后融合 | 不只改融合头；先修复可供融合的候选。Apex 未提供完整运行耗时 |

Apex 对 NECHDR 的延续有原文依据；其同曝光匹配、参考锚定插值和导引去噪是具体机制增量。LuckyHDR 与 SAFNet 同属可靠像素利用，本文将其关联作为综合归类，不宣称直接继承。

事件分支按输入分开：EventHDR 是 event-only；Event-assisted 12-stop 用 RGB 包围曝光＋事件；HDRev-Diff 用 LDR＋事件；HIVE-Diff 用单张 LDR anchor＋整段事件。静态、饱和、无事件区域仍缺信息。事件采样频率、重建输出时间率和网络吞吐率必须分列。详见[手机 ISP 与事件 HDR 效率](../surveys/mobile-isp-and-event-hdr-efficiency.md)。

**2026-12-09 A/B 增量**：[EvECam](../papers/arxiv-2612.10375.md) 在2个已知交替曝光RGB端点+事件下直接重建HDR时序（区别单LDR anchor和稠密RGB融合）。HdM-9/DML-10 PSNR-mu 30.7/34.3，对应去事件27.9/30.8；真实仅两场景留出LDR重投影，无HDR真值，A40约15s/5帧。新增联合重建证据，不改变事件相对变化不能替代绝对辐射锚点的判断。完整路线比较见[事件HDR专题](../surveys/mobile-isp-and-event-hdr-efficiency.md)。下方64项索引为此前快照，本条为增量入口。

### C：确定性恢复、生成补全与表示接口

| 竞争路线 | 输入/监督/控制 | 真正增量与保留边界 |
|---|---|---|
| IntrinsicHDR、Recurrent Dynamic Range Extension | 单图/RAW 训练；反射-光照或单 EV 受限目标 | 使长尾 radiance 回归更有结构；分解与多轮扩张仍是推断，新增 EV 不是传感器实测范围 |
| GMNet、FastGaMer、RealRep | SDR、gain/显示目标或已知退化训练 | 局部/全局映射与退化状态分开，易连接高分辨率算子；显示目标不能冒充真实辐射 |
| Bracket Diffusion、LEDiff、MEVM/VMM | 生成曝光栈、latent 曝光分支或视频先验 | 用 SDR 先验扩展 HDR；生成的不同曝光不是额外证据，增加曝光数和 tokens 也增加成本 |
| X2HDR、DiffHDR、LumiVid、Dark Matters | HDR→VAE 适配表示，部分冻结 VAE/DiT | 编码会影响暗部颜色和 latent 可重建性；编码、输入条件、backbone 与训练数据需公平拆开 |
| ExpoCM、ExpandDiff | 区域条件轨迹、截断分布、有限步恢复 | 可靠/不可靠区域的拆分先于更细 exposure weighting；一步对比多步扩散不等于优于轻量回归 |
| ReITM、UniHDR | 未知 TMO 的后验训练，或估计响应曲线＋自适应观测锚 | 未知 ISP 是独立瓶颈；错误硬锚定可能更差，噪声区需释放约束 |

**关键版本修正：LumiVid v1（2026-04-13）使用 LogC3；v2（2026-10-07）改为 ACEScct、LTX-2.5 与 dual-canvas LoRA。** Dark Matters 的 LogC3 对照不能直接解释为击败当前 LumiVid v2。GM-Diffusion 的数据构造阶段确有 VAE LoRA 适配，不能写成整条 pipeline 冻结 VAE。详细比较保留在 [VAE-aware HDR representation](../surveys/vae-aware-hdr-representation.md)。

UniHDR 的负面证据值得优先记住：干净输入的 paste-back 很强，噪声输入需要择时解除锚定；错误 sRGB 响应假设在全景上能比不锚定更差。作者整体优势不能全部归因于锚定，因为 SI-HDR 中只有部分场景启用它。ReITM 与 Dark Matters 共享作者/体系，不是两个独立团队的共识证据。见[未知 TMO 视频逆影调](../surveys/blind-video-inverse-tone-mapping.md)。

### D：观看目标、伪目标与结构化执行

UltraFusion 和 MELD 属于多曝光观看图像；DPRNet 是 HDR→显示渲染；FastGaMer 是 SDR→显示 HDR。它们都可能利用低分辨率决策与原生分辨率执行，但输入、目标和监督不相同。

MELD 的重要结构是：**离线大模型选择外观 → 将教师结果投影到联合曝光网格 → 得到像素对齐伪目标；在线缩略图预测网格 → 原生分辨率局部仿射融合。** 教师只参与造数据，在线不必调用大模型。这降低了直接教师图像中的几何/细节漂移，但不能据此宣称伪目标是物理 HDR GT，或所有细节均已由独立标注证明真实。其主要评价包括感知、美学和融合分数；对自家伪目标的 PSNR 与外部真实 GT 应分开。数据机制连接 [成像训练数据与 Pseudo-GT](../surveys/imaging-training-data-synthesis.md)。

机器任务是另一条路线：Neural Exposure Fusion 直接融合多曝光语义特征；NeurIPS 2025 task-oriented TM 用检测损失训练 RAW 光度归一化与局部 TM。它们改变的是任务前端，不是摄影审美。仅使用 MLLM 条件的 [MLLM-ITM](https://ijcai.org/proceedings/2026/169) 不自动成为 Agent；其跨域与强生成基线尚需补审。

<a id="truth-and-evaluation"></a>
### B/D 交叉：任意曝光anchor与结构旁路（2027-01-01）
[AnyMEF](../papers/arxiv-2612.48559.md) GO-E；输出增强观看RGB而非线性辐射。与[UltraFusion](../papers/arxiv-2501.11515.md)的固定OE anchor生成inpainting、[FreeMEF](https://arxiv.org/abs/2606.27905)的可变帧递归融合竞争，非直接继承。离线随机anchor/区域遮挡+发光标牌合成→FLUX单步LoRA→冻结骨干训练结构decoder旁路（颜色统计匹配目标）；在线anchor+多曝光→RAFT配准与遮挡排除→最小覆盖参考token（保留全anchor）→生成外观→归一结构attention融合注入decoder。Table4 RealHDRV 2-OE TMQI_S 全0.8435/无refiner0.8215/均匀融合0.8412，强证据更偏向结构旁路非复杂attention。Table5 8帧含RAFT总323.60→126.97 TFLOPs；Table2另计RAFT，2-OE 约2.13s、8帧稀疏约4.05s（H20-3e，分项相加）；不能以1.66s宣称端到端或移动实时。旧判断固定协议生成融合有价值；新判断帧数/anchor/局部输入协议可灵活化，但更多观测不保证更低完整延迟，所有参考遮挡、颜色偏差及真实细节未解决。保持物理HDR路线，先比较同观测/同目标下结构旁路与均匀权重，分测量覆盖与生成补全；代码待批准。原文[§3–4](https://arxiv.org/html/2612.48559v1)，前序原摘要已查；无独立复现。交叉[Capture Map](../surveys/task-conditioned-capture-selection.md) C4/CH2；无传感器动作学习。

## 数据与评价：什么可以作为真值

| 数据/监督来源 | 可支持什么 | 典型反例或条件 | 对应文献 |
|---|---|---|---|
| 物理包围曝光/多相机 | 可恢复范围与观测一致性 | 运动、顺序采集、响应与曝光标定、融合算法误差 | Real-HDRV、RawHDRV、EventHDR |
| 3D渲染 HDR → 模拟相机 | 受控动态与精确合成对应 | 光学/噪声/ISP/运动分布与实机不同；HDRI相机运动不等于动态物体GT | S2R-HDR、DiffHDR HDRI |
| 已有HDR图像 → 二维采集退化 | 曝光、噪声、拼接、二维运动与模糊的受控训练 | 不等于动态三维场景与完整真实传感器成像 | LuckyHDR 主训练 |
| 真实 HDR → 合成 SDR | 指定退化下的逆问题 | 未知 local ISP、压缩、曝光变化未必被覆盖 | VITM-TC、RealRep、ReITM |
| 原生双版本/专业调色 | 内容交付与摄影意图 | 两个版本可能有独立艺术调整，不是像素级物理正解 | xDR / HDRMovieformer（本轮不升级旧全文结论） |
| 教师/生成结果及投影 | 可扩展的训练目标、外观偏好 | 同源教师偏好、被投影算子限制的可达目标；不能用自家伪目标证明真实保真 | GM-Diffusion、MELD |
| MOS / 配对偏好 | 受试者在指定显示条件下的质量/偏好 | 内容划分、显示适配、锚点与问题措辞影响标签 | HDRSDR-VQA、HDR-VLM、Beyond8Bits |

具体采集协议接入[既有 HDR 数据分类](HDR_Data_Taxonomy.md)，数据规模和入口仍复用 [HDR Datasets](HDR_Datasets.md)。不要把所有合成样本数或评分快照累计为独立场景数。

| 评价路线 | 推理时依据 | 离线监督/审计依据 | 输出与适合用途 | 不应推导 |
|---|---|---|---|---|
| ColorVideoVDP | FR 视频＋亮度/色域/视距等显示信息 | 心理物理数据和主观差异 | JOD、失真图、时频诊断；显示相关失真 | 无参考高光的真实性 |
| HDRQA | FR HDR pair，经曝光切片/inverse-display 适配 LDR 指标 | 原 LDR 模型与 HDR 人评验证 | HDR 再现比较/可微优化 | 自动涵盖所有暗显示/绝对亮度条件 |
| Adapting Quality Metrics to Tone Mapping | HDR reference＋SDR test＋两边显示模型 | TM 人评数据与参考再现任务 | 跨显示感知距离；ColorVideoVDP-tm | 无 GT 生成图的通用审美 |
| HDR-VLM | NR HDR 调色视频、HLG 适配 | 相对 SDR anchor 的配对偏好/JOD | 调色偏好质量分 | 场景辐射准确、闭环选优收益 |
| BrightRate / HDR-Q | NR HDR 视频 | UGC MOS、HDR/SDR 对比监督等 | 真实失真与内容质量预测 | 与 CHUG 等同源延续自动构成独立共识 |
| NEF / task-oriented TM | 观测与任务模型 | 检测标签、mAP、运行成本 | 机器任务效用 | 人类偏好与摄影真实性 |

这组分工接入 [IQA Map Q1/Q2/Q4/Q5/H1/H2](../surveys/artifact-grounded-reward-and-verification.md)，详细显示协议保留在[显示与观看条件专题](../surveys/display-viewing-conditioned-visual-quality.md)。**评价正确性与候选选择收益分开验证**：即使评分与 MOS 相关，也未证明固定候选池中能选得比简单基线更好。

<a id="system-contracts"></a>
## 完整系统方案与成本

### 方案一：真实采集到摄影 HDR

**目标/非目标：** 尽量保住真实高光、暗部信噪与运动细节；不把无观测区域的生成补全作为默认真值。输入为已标定 RAW/线性曝光栈，输出先为可审计线性 HDR，再由明确的显示目标渲染。

**在线：** 预览与噪声/饱和状态 → 选择曝光、增益、帧数与参考时刻 → 真实采集 → RAW 校正与必要的色彩变换 → 可靠性/运动估计 → 对齐、去噪、插值及融合 → 线性 HDR → 目标显示的 TM/gain map → 编码。LuckyHDR 输入在融合前已过 DNG 去马赛克、highlight recovery 和 CCM；不能直接视为 Bayer 域网络。Apex 等视频系统还涉及邻帧等待与参考时刻定义。

**离线：** 匹配曝光/噪声/模糊/运动的合成数据＋保留目标构造过程的真实数据 → 在同一训练预算下重训简单融合与学习基线 → 审计饱和区、遮挡、颜色、闪烁、跨相机及真实成本。只给最终 PSNR 不足以分出数据、对齐和融合各自的收益。

**反馈与 Agent：** 确有在线控制需要时，才增加曝光重试、候选拒绝或采集终止。可达性是曝光/执行器能否提供好观测；可发现性是预算内能否找到；可选择性是反馈能否选对。HDRAgent 的工具调用线索保留为 PROBE，等预算 best-of-N、完整 API 成本与真实拍摄闭环尚未证实，不把它和上述方案拼成已实测产品。

### 方案二：已有 SDR 视频升级为显示 HDR

**在线：** SDR＋可用元数据 → 估计退化/响应与可信区 → 确定性 gain-map/分解基线，或有观测约束的生成重建 → 时序稳定与颜色检查 → 指定峰值/色域的 HDR 编码。输入不含真实额外曝光时，VITM-TC 只能从邻帧已有信息中找线索；所有帧持续饱和仍需先验。

**离线：** 先定义输出是 scene-linear 还是显示参考；用 HDR 内容构造多种曝光、TMO、局部 ISP 与 codec 退化，独立留出真实 SDR → 训练与域适配 → 固定相同输入、目标、数据和预算对比确定性/生成路线。未知 local tone mapping 不能由一个全局 CRF 完整表示。

**评价与成本：** 有物理 GT 的区域测辐射误差；有可信显示 reference 的区域用显示条件化 FR；无 GT 的生成区单列内容真实性审核、时序缺陷与人评。默认不需要 Agent。用户私人项目与实验状态本轮未读取，本图只记录文献支持和设计接口，不声称项目已实现/已测。

### 方案三：原生高分辨率的目标渲染

**离线：** 明确摄影师/教师/任务标签所定义的目标 → 审计目标质量 → 训练低分辨率控制器及有限执行表示。**在线：** 原始像素＋缩略图 → 预测 bilateral grid/LUT/局部仿射参数 → 原生分辨率渲染 → 质量与边界检查。FastGaMer、DPRNet、MELD 支持不同输入合同的这种工程分解；论文间模块可组合属于设计假设，尚无联合验证。

### 运行时间必须带条件

| 工作 | 原文报告与边界 | 不得扩写为 |
|---|---|---|
| HDRFlow | RTX 3090，1280×720，flow 10ms＋fusion 15ms | 手机传感器到编码 25ms |
| LuckyHDR | iPhone17ProMax，单次两帧合并：512² NPU 8.33ms；2048² CPU＋GPU 328ms | 全分辨率、完整 burst 管线实时 |
| FastGaMer | V100，原生 4K 模型 6.20ms | 手机 NPU/整机能效已验证 |
| MELD | RTX3090，已解码 CPU RGB→CPU RGB：长边1024 9.80ms、2048 21.04ms、4096 67.70ms；不含载入/文件IO | 大模型在线推理或手机端同速 |
| CodedHDR | RTX4090，1920×1056约24s/帧，3870²约4min/帧 | single-shot 等于低时延 |
| UniHDR | 约20B模型，未知曲线处理约10s/B200 | 通用消费相机在线执行 |
| task-oriented TM | Jetson AGX Orin FP16，4096×2160 Lite约22ms | 包含传感器、显示与编码的产品时延 |
| ApexHDR | 提供 FLOPs，部分算子未计；无完整 runtime | 已验证实时部署 |

以上均为作者报告，原始表/条件见对应论文卡。不同设备、输入帧数和任务不能直接按毫秒排序。

<a id="relations-and-reading"></a>
## 研究关系与阅读顺序

| 关系 | 有依据的表达 | 不应写成 |
|---|---|---|
| 直接延续 | ApexHDR 引用并延续 NECHDR 曝光补齐；EventHDR 是作者 CVPR2021 工作的期刊扩展 | 年份较后就必然继承 |
| 明确引用/比较前序 | CodedHDR原文将Dai等光学随机化单次HDR列为相近前序并比较 | 引用与比较自动证明方法继承 |
| 共同机制（综合推断） | LuckyHDR/SAFNet 都重视可靠观测；MELD/FastGaMer/DPRNet 都把低分辨率决策与高分辨率执行分开 | 同一个方法换任务，或彼此必然直接派生 |
| 竞争 | 不同 HDR→VAE 表示、直接回归与生成先验、像素融合与任务特征融合 | 不同输入/目标的表格冠军互相推翻 |
| 互补 | S2R-HDR 供训练数据；显示模型定义评价；CodedHDR供额外测量 | 已验证可即插即用联合系统 |
| 反证/边界 | 错误曲线锚定、同源伪目标、时变照明、端侧大分辨率延迟 | 任一反例否定整个 HDR 方向 |

建议先读五个记忆锚点：**HDRFlow（对齐服务重建）→ LuckyHDR（输出来自观测）→ GMNet/FastGaMer（HDR 可用结构化表示）→ UniHDR（锚定也有条件）→ ColorVideoVDP/HDRQA（评价需要合同）**。其中 GMNet 目前是摘要/官方实现核验层，使用前仍需补完整消融。

若关注手机摄影，再接 SAFNet、S2R-HDR、RawHDRV、ApexHDR；若关注已有 SDR 升级，先接 VITM-TC、RealRep，再比较 ExpoCM 和 VAE 表示路线；若关注产品显示与观感，接 DPRNet、MELD、跨显示 TM 指标与 HDR-VLM。机器感知保留 NEF/task-oriented TM 的独立目标。不是所有方向都应立即并入同一项目。

**当前行动：** 保留测量驱动和结构化轻量基线；新增对数据/目标来源、可靠区和端到端成本的审计；把重型生成路线作为有明确失效域的可选分支。没有读取用户当前计划与实验记录，因此不据本轮综述扩张或重构其 AE–TM 课题。

<a id="paper-index"></a>
## 64 项可搜索文献索引

日期优先显示已核 arXiv v1 或正式公开记录；`待核精确日` 不代表没有论文。arXiv 时间沿其 UTC 日期，Real-HDRV 的 2024-04-30 UTC 对应北京时间 5 月 1 日。较早网站/匿名稿尚未闭环的条目显式保留缺口，不把会议接收日期当首次公开。**E2＝原文选节核验；E1＝原摘要/官方项目核验；不是全文阅读评级。** 作者全名、机制、证据与失败条件见 canonical 卡；无卡条目保留原始来源与下步。

### A 采集、RAW、事件与观测约束

| 论文 / 原始来源与卡片 | 作者（首位） | arXiv首传或正式公开记录 / 当前版本 | 问题与路线 | 核验 / 裁决 |
|---|---|---|---|---|
| <a id="paper-arxiv-2604.19976"></a>[Lucky High Dynamic Range Smartphone Imaging](../papers/arxiv-2604.19976.md)<br>[原文](https://arxiv.org/abs/2604.19976) | Baiang Li 等 | 2026-04-21<br>ACM TOG 45(4), SIGGRAPH 2026; DOI 10.1145/3811374<br>v1, 2026-04-21 | 真实手机曝光包围/观测约束对齐与融合/轻量部署 | E2 / GO-E |
| <a id="paper-arxiv-2506.22426"></a>[Single-shot HDR using conventional image sensor shutter functions and optical randomization](../papers/arxiv-2506.22426.md)<br>[原文](https://arxiv.org/abs/2506.22426) | Xiang Dai 等 | 2025-06-27<br>ACM TOG 44(5), 2025；SIGGRAPH 2026 presentation不是新首发<br>v2, 2025-09-12 | 空间编码单次采集/光学与反演联合系统 | E2 / GO-E |
| <a id="paper-arxiv-2612.00855"></a>[CodedHDR: Single-Shot HDR from Coded Frames](../papers/arxiv-2612.00855.md)<br>[原文](https://arxiv.org/abs/2612.00855) | Peiran Li 等 | arXiv首传2026-12-01／既有最早公开记录2026-12-02<br>arXiv 2026<br>v1 | 空间复用曝光RAW+测量一致生成反演 | E2 / GO-E |
| <a id="paper-arxiv-2609.27274"></a>[High Dynamic Range Video Reconstruction from Single-Exposure Raw Sequences](../papers/arxiv-2609.27274.md)<br>[原文](https://arxiv.org/abs/2609.27274) | Tao Zhang 等 | 2026-09-23<br>arXiv 2026<br>v1 | 恒曝光RAW视频的跨通道和跨帧互补 | E2 / GO-E |
| <a id="paper-arxiv-2610.18733"></a>[Neural Block-wise Auto-exposure for Single-Shot High Dynamic Range Imaging](../papers/arxiv-2610.18733.md)<br>[原文](https://arxiv.org/abs/2610.18733) | Zhengguo Li 等 | 2026-10-09<br>arXiv 2026<br>v2, 2026-10-16 | 采集前空间曝光控制 | E2 / PROBE |
| <a id="paper-arxiv-2409.17029"></a>[EventHDR: from Event to High-Speed HDR Videos and Beyond](../papers/arxiv-2409.17029.md)<br>[原文](https://arxiv.org/abs/2409.17029) | Yunhao Zou 等 | 2024-09-25<br>TPAMI 2024 online / 47(1), 2025 issue<br>v1 | event-only HDR视频与真实配对采集数据 | E2 / GO-E |
| <a id="paper-arxiv-2412.14705"></a>[Event-assisted 12-stop HDR Imaging of Dynamic Scene](../papers/arxiv-2412.14705.md)<br>[原文](https://arxiv.org/abs/2412.14705) | Shi Guo 等 | 2024-12-19<br>arXiv 2024<br>v1 | 事件辅助大曝光差多帧HDR对齐融合 | E2 / GO-E |
| <a id="paper-official-iccv-2025-hdrev-diff"></a>Event-guided HDR Reconstruction with Diffusion Priors<br>[原文](https://openaccess.thecvf.com/content/ICCV2025/html/Yang_Event-guided_HDR_Reconstruction_with_Diffusion_Priors_ICCV_2025_paper.html) | Yixin Yang 等 | 待核精确日<br>ICCV 2025, pp.11787–11796<br>CVF camera-ready | 每帧LDR+events的生成式HDR恢复 | E2 / PROBE |
| <a id="paper-arxiv-2611.03465"></a>[HIVE-Diff: High Frame Rate HDR Video Reconstruction from a Single LDR Frame and Events](../papers/arxiv-2611.03465.md)<br>[原文](https://arxiv.org/abs/2611.03465) | Caixin Wang 等 | 2026-11-02<br>arXiv 2026<br>v1 | 单参考LDR+event的HDR时间扩展 | E2 / PROBE |
| <a id="paper-arxiv-2611.07665"></a>[CoGenRec: A Unified Generative Framework for Complementary Vision Reconstruction](../papers/arxiv-2611.07665.md)<br>[原文](https://arxiv.org/abs/2611.07665) | Yapeng Meng 等 | 2026-11-05<br>arXiv 2026；扩展ICCV2025/CVPR2026前作<br>v1 | CVS互补采集+视频生成重建 | E2 / GO-E |
| <a id="paper-arxiv-2404.11511"></a>[Event Cameras Meet SPADs for High-Speed, Low-Bandwidth Imaging](../papers/arxiv-2404.11511.md)<br>[原文](https://arxiv.org/abs/2404.11511) | Manasi Muglikar 等 | 2024-04-17<br>TPAMI 2025<br>v2, 2025-06-20 | event+SPAD异质传感融合与带宽控制 | E2 / GO-E |
| <a id="paper-doi-10.3390-s25216563"></a>[Development of 3D-Stacked 1Megapixel Dual-Time-Gated SPAD Image Sensor with Simultaneous Dual Image Output Architecture for Efficient Sensor Fusion](../papers/doi-10.3390-s25216563.md)<br>[原文](https://www.mdpi.com/1424-8220/25/21/6563) | Kazuma Chida 等 | 待核精确日<br>IISW 2025-06前作；Sensors 2025-10-24扩展<br>Sensors 25(21),6563 | SPAD双时间门/像素存储与HDR读出 | E2 / GO-E |
| <a id="paper-arxiv-2609.37742"></a>[Lights, Camera, Attack: Exploiting Temporal HDR Fusion with Pulsed Light](../papers/arxiv-2609.37742.md)<br>[原文](https://arxiv.org/abs/2609.37742) | Alkim Domeke 等 | 2026-09-29<br>arXiv 2026<br>v1 | 跨曝光照明稳定性反证/融合可靠性审计 | E2 / GO-E |

### B 多帧 HDR、曝光补齐与 MEF

| 论文 / 原始来源与卡片 | 作者（首位） | arXiv首传或正式公开记录 / 当前版本 | 问题与路线 | 核验 / 裁决 |
|---|---|---|---|---|
| <a id="paper-arxiv-2401.00766"></a>[Exposure Bracketing Is All You Need For A High-Quality Image](../papers/arxiv-2401.00766.md)<br>[原文](https://arxiv.org/abs/2401.00766) | Zhilu Zhang 等 | 2024-01-01<br>ICLR 2025<br>v5 (2025-01-24) | degradation-aware-multi-exposure-restoration | E2 / GO-E |
| <a id="paper-arxiv-2403.03447"></a>[HDRFlow: Real-Time HDR Video Reconstruction with Large Motions](../papers/arxiv-2403.03447.md)<br>[原文](https://arxiv.org/abs/2403.03447) | Gangwei Xu 等 | 2024-03-06<br>CVPR 2024<br>v1 | alternating-exposure-task-oriented-alignment | E2 / GO-E |
| <a id="paper-arxiv-2404.00849"></a>[Generating Content for HDR Deghosting from Frequency View](../papers/arxiv-2404.00849.md)<br>[原文](https://arxiv.org/abs/2404.00849) | Tao Hu 等 | 2024-04-01<br>CVPR 2024<br>v1 | multi-exposure-generative-prior | E2 / PROBE |
| <a id="paper-arxiv-2405.00244"></a>[Towards Real-World HDR Video Reconstruction: A Large-Scale Benchmark Dataset and A Two-Stage Alignment Network](../papers/arxiv-2405.00244.md)<br>[原文](https://arxiv.org/abs/2405.00244) | Yong Shu 等 | 2024-04-30<br>CVPR 2024<br>v1 | hdr-video-data-and-domain-gap | E2 / GO-E |
| <a id="paper-arxiv-2407.13309"></a>[Exposure Completing for Temporally Consistent Neural High Dynamic Range Video Rendering](../papers/arxiv-2407.13309.md)<br>[原文](https://arxiv.org/abs/2407.13309) | Jiahao Cui 等 | 2024-07-18<br>ACM Multimedia 2024<br>v2 (2024-08-04) | temporal-exposure-completion | E2 / GO-E |
| <a id="paper-arxiv-2407.16308"></a>[SAFNet: Selective Alignment Fusion Network for Efficient HDR Imaging](../papers/arxiv-2407.16308.md)<br>[原文](https://arxiv.org/abs/2407.16308) | Lingtong Kong 等 | 2024-07-23<br>ECCV 2024<br>v1 | selective-alignment-and-explicit-fusion | E2 / GO-E |
| <a id="paper-arxiv-2501.11515"></a>[UltraFusion: Ultra High Dynamic Imaging using Exposure Fusion](../papers/arxiv-2501.11515.md)<br>[原文](https://arxiv.org/abs/2501.11515) | Zixuan Chen 等 | 2025-01-20<br>CVPR 2025<br>v4 (2025-04-23) | generative-exposure-fusion | E2 / PROBE |
| <a id="paper-arxiv-2503.07235"></a>Retinex-MEF: Retinex-based Glare Effects Aware Unsupervised Multi-Exposure Image Fusion<br>[原文](https://arxiv.org/abs/2503.07235) | Haowen Bai 等 | 2025-03-10<br>ICCV 2025<br>v2 (2025-08-01) | controllable-multi-exposure-rendering | E1 / PROBE |
| <a id="paper-arxiv-2504.07667"></a>[S2R-HDR: A Large-Scale Rendered Dataset for HDR Fusion](../papers/arxiv-2504.07667.md)<br>[原文](https://arxiv.org/abs/2504.07667) | Yujin Wang 等 | 2025-04-10<br>ICLR 2026<br>v2 (2026-02-14) | synthetic-hdr-data-and-sim-to-real | E2 / GO-E |
| <a id="paper-arxiv-2506.23537"></a>AFUNet: Cross-Iterative Alignment-Fusion Synergy for HDR Reconstruction via Deep Unfolding Paradigm<br>[原文](https://arxiv.org/abs/2506.23537) | Xinyue Li 等 | 2025-06-30<br>ICCV 2025<br>v2 (2025-07-05) | iterative-alignment-fusion | E1 / PROBE |
| <a id="paper-official-openreview-buzIPnGxA8"></a>DeAltHDR: Learning HDR Video Reconstruction from Degraded Alternating Exposure Sequences<br>[原文](https://openreview.net/forum?id=buzIPnGxA8) | Shuohao Zhang 等 | 待核精确日<br>ICLR 2026; 2025匿名稿已存在但精确首公开日未闭环<br>ICLR 2026 official project; anonymous PDF excerpt | degradation-aware-alternating-exposure-video | E1 / PROBE |
| <a id="paper-arxiv-2603.14920"></a>[F2HDR: Two-Stage HDR Video Reconstruction via Flow Adapter and Physical Motion Modeling](../papers/arxiv-2603.14920.md)<br>[原文](https://arxiv.org/abs/2603.14920) | Huanjing Yue 等 | 2026-03-16<br>CVPR 2026<br>v2 (2026-03-18) | hdr-task-adapted-motion | E2 / GO-E |
| <a id="paper-official-cvpr2026-lrhdr"></a>LRHDR: Learning Representation-enhanced HDR Video Reconstruction<br>[原文](https://github.com/C11en/LRHDR) | Chenzhuo Liao 等 | 待核精确日<br>CVPR 2026<br>official implementation README (2026-12-06 checked) | temporal-completion-and-cross-exposure-representation | E1 / PROBE |
| <a id="paper-arxiv-2606.09110"></a>HDRAgent: An Agentic Framework for Multi-Exposure HDR Imaging<br>[原文](https://arxiv.org/abs/2606.09110) | Weiyu Zhou 等 | 2026-06-08<br>arXiv 2026<br>v1 (PDF header) | agentic-hdr-strategy-selection | E2 / PROBE |
| <a id="paper-arxiv-2606.27905"></a>There and Back Again: A Flexible-Frame Transformer for Multi-Exposure Fusion<br>[原文](https://arxiv.org/abs/2606.27905) | Lishen Qu 等 | 2026-06-26<br>ECCV 2026<br>v2 (2026-06-29) | variable-frame-multi-exposure-fusion | E1 / PROBE |
| <a id="paper-arxiv-2612.00878"></a>[ApexHDR: Alternating-Pattern Exposure HDR Video Reconstruction via Cross-Exposure Guided Interpolation and Denoising](../papers/arxiv-2612.00878.md)<br>[原文](https://arxiv.org/abs/2612.00878) | Haowen Bai 等 | 2026-12-01<br>arXiv 2026<br>v1 | temporal-exposure-completion-and-guided-denoising | E2 / GO-E |
| <a id="paper-arxiv-2612.03783"></a>[MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation](../papers/arxiv-2612.03783.md)<br>[原文](https://arxiv.org/abs/2612.03783) | Jianfeng Ding 等 | 2026-12-02<br>arXiv 2026<br>v1 | teacher-projected-mef-and-native-affine-rendering | E2 / GO-E |

### C 单图、SDR→HDR 与生成表示

| 论文 / 原始来源与卡片 | 作者（首位） | arXiv首传或正式公开记录 / 当前版本 | 问题与路线 | 核验 / 裁决 |
|---|---|---|---|---|
| <a id="paper-official-cvf2024-vitmtc"></a>[Deep Video Inverse Tone Mapping Based on Temporal Clues](../papers/official-cvf2024-vitmtc.md)<br>[原文](https://openaccess.thecvf.com/content/CVPR2024/papers/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.pdf) | Yuyao Ye 等 | 待核精确日<br>CVPR 2024<br>CVF accepted paper | 普通SDR视频中的时间观测 | E2 / GO-E |
| <a id="paper-arxiv-2405.14304"></a>[Bracket Diffusion: HDR Image Generation by Consistent LDR Denoising](../papers/arxiv-2405.14304.md)<br>[原文](https://arxiv.org/abs/2405.14304v2) | Mojtaba Bemana 等 | 2024-05-23<br>Eurographics / Computer Graphics Forum 2025<br>v2 2025-03-18 | 生成曝光栈与跨曝光一致性 | E2 / PROBE |
| <a id="paper-arxiv-2409.13803"></a>[Intrinsic Single-Image HDR Reconstruction](../papers/arxiv-2409.13803.md)<br>[原文](https://arxiv.org/abs/2409.13803v1) | Sebastian Dille 等 | 2024-09-20<br>ECCV 2024<br>v1 | 可解释分解与回归 | E2 / GO-E |
| <a id="paper-official-openreview-GtHRhpgpzB"></a>Learning Gain Map for Inverse Tone Mapping<br>[原文](https://proceedings.iclr.cc/paper_files/paper/2025/hash/43d2b7fbee8431f7cef0d0afed51c691-Abstract-Conference.html) | Yinuo Liao 等 | 待核精确日<br>ICLR 2025<br>official accepted paper metadata and official repository | 结构化Gain Map与显示HDR | E1 / GO-E |
| <a id="paper-arxiv-2412.14456"></a>[LEDiff: Latent Exposure Diffusion for HDR Generation](../papers/arxiv-2412.14456.md)<br>[原文](https://arxiv.org/abs/2412.14456v2) | Chao Wang 等 | 2024-12-19<br>CVPR 2025<br>v2 2025-01-06 | 潜空间曝光分解与生成 | E2 / GO-E |
| <a id="paper-doi-10.1109-ICCV51701.2025.01629"></a>[HDR Image Generation via Gain Map Decomposed Diffusion](../papers/doi-10.1109-ICCV51701.2025.01629.md)<br>[原文](https://openaccess.thecvf.com/content/ICCV2025/papers/Guan_HDR_Image_Generation_via_Gain_Map_Decomposed_Diffusion_ICCV_2025_paper.pdf) | Yuanshen Guan 等 | 待核精确日<br>ICCV 2025<br>CVF accepted paper | Gain Map生成与伪目标 | E2 / PROBE |
| <a id="paper-arxiv-2505.07322"></a>[RealRep: Generalized SDR-to-HDR Conversion via Attribute-Disentangled Representation Learning](../papers/arxiv-2505.07322.md)<br>[原文](https://arxiv.org/abs/2505.07322v4) | Li Xu 等 | 2025-05-12<br>AAAI 2026<br>v4 2026-05-15; title changed from Style Disentangled Representation Learning | 未知退化/渲染风格的条件化回归 | E2 / GO-E |
| <a id="paper-arxiv-2602.04814"></a>[X2HDR: HDR Image Generation in a Perceptually Uniform Space](../papers/arxiv-2602.04814.md)<br>[原文](https://arxiv.org/abs/2602.04814v2) | Ronghuan Wu 等 | 2026-02-04<br>NeurIPS 2026 spotlight<br>v2 2026-10-28 | 冻结VAE的感知均匀表示 | E2 / GO-E |
| <a id="paper-arxiv-2604.06161"></a>[DiffHDR: Re-Exposing LDR Videos with Video Diffusion Models](../papers/arxiv-2604.06161.md)<br>[原文](https://arxiv.org/abs/2604.06161v3) | Zhengming Yu 等 | 2026-04-07<br>ECCV 2026<br>v3 2026-08-31 | 视频生成先验与radiance inpainting | E2 / GO-E |
| <a id="paper-arxiv-2604.11788"></a>[HDR Video Generation via Latent Alignment with Logarithmic Encoding (LumiVid)](../papers/arxiv-2604.11788.md)<br>[原文](https://arxiv.org/abs/2604.11788v2) | Naomi Ken Korem 等 | 2026-04-13<br>arXiv preprint<br>v2 2026-10-07; v1 2026-04-13 also checked | 冻结VAE的log表示与纯视频条件转换 | E2 / GO-E |
| <a id="paper-official-cvf2026-fastgamer"></a>[FastGaMer: Efficient GainMap Learning for Practical Inverse Tone Mapping](../papers/official-cvf2026-fastgamer.md)<br>[原文](https://openaccess.thecvf.com/content/CVPR2026/papers/Guan_FastGaMer_Efficient_GainMap_Learning_for_Practical_Inverse_Tone_Mapping_CVPR_2026_paper.pdf) | Yuanshen Guan 等 | 待核精确日<br>CVPR 2026<br>CVF accepted paper | 可部署的结构化颜色Gain Map | E2 / GO-E |
| <a id="paper-arxiv-2605.02464"></a>[ExpoCM: Exposure-Aware One-Step Generative Single-Image HDR Reconstruction](../papers/arxiv-2605.02464.md)<br>[原文](https://arxiv.org/abs/2605.02464v1) | Aoyu Liu 等 | 2026-05-04<br>CVPR 2026<br>v1 | 区域条件化的一步生成 | E2 / GO-E |
| <a id="paper-arxiv-2605.14703"></a>[Generating HDR Video from SDR Video](../papers/arxiv-2605.14703.md)<br>[原文](https://arxiv.org/abs/2605.14703v2) | SaiKiran Tedla 等 | 2026-05-14<br>SIGGRAPH Asia 2026<br>v2 2026-09-02 | 生成线性曝光视频栈再融合 | E2 / GO-E |
| <a id="paper-arxiv-2609.13135"></a>[Recurrent Dynamic Range Extension](../papers/arxiv-2609.13135.md)<br>[原文](https://arxiv.org/abs/2609.13135v1) | Sebastian Dille 等 | 2026-09-11<br>SIGGRAPH Asia 2026<br>v1 | 逐EV受限域预测 | E2 / GO-E |
| <a id="paper-arxiv-2609.39624"></a>[ExpandDiff: Dynamic Range Expanding Diffusion for Single-Image HDR Reconstruction](../papers/arxiv-2609.39624.md)<br>[原文](https://arxiv.org/abs/2609.39624v1) | Mehmet Emre Andıran 等 | 2026-09-30<br>arXiv; submitted to ICASSP 2027<br>v1 | 退化分布覆盖与双侧clipping恢复 | E2 / GO-E |
| <a id="paper-arxiv-2611.13504"></a>[Dark Matters: VAE-Aware HDR Encoding for SDR-to-HDR Video Reconstruction](../papers/arxiv-2611.13504.md)<br>[原文](https://arxiv.org/abs/2611.13504v1) | Donghoon Cha 等 | 2026-11-10<br>arXiv preprint<br>v1 | 曝光等变的VAE前表示 | E2 / PROBE |
| <a id="paper-arxiv-2611.15146"></a>[Reframing Video Inverse Tone Mapping as Blind Posterior Inference via Latent Luminance Supervision (ReITM)](../papers/arxiv-2611.15146.md)<br>[原文](https://arxiv.org/abs/2611.15146v2) | Hanwool Sul 等 | 2026-11-11<br>arXiv preprint<br>v2 2026-11-16 (raw PDF header); v1 earliest date from existing record and primary-indexed metadata, version diff not fully audited | 未知TMO下的后验偏差 | E2 / PROBE |
| <a id="paper-arxiv-2611.40149"></a>[UniHDR: Universal HDR Reconstruction from a Single Image](../papers/arxiv-2611.40149.md)<br>[原文](https://arxiv.org/abs/2611.40149v1) | Xiaopan Chu 等 | 2026-11-29<br>arXiv preprint; Northeastern University<br>v1 | 测量区域锚定与选择性生成 | E2 / PROBE |

### D / E Tone Mapping、任务渲染与评价

| 论文 / 原始来源与卡片 | 作者（首位） | arXiv首传或正式公开记录 / 当前版本 | 问题与路线 | 核验 / 裁决 |
|---|---|---|---|---|
| <a id="paper-arxiv-2401.11485"></a>[ColorVideoVDP: A visual difference predictor for image, video and display distortions](../papers/arxiv-2401.11485.md)<br>[原文](https://arxiv.org/abs/2401.11485) | Rafał K. Mantiuk 等 | 2024-01-21<br>SIGGRAPH 2024<br>v2 (2024-07-02) | display-conditioned-full-reference-quality | E2 / GO-E |
| <a id="paper-arxiv-2310.12877"></a>[Perceptual Assessment and Optimization of HDR Image Rendering](../papers/arxiv-2310.12877.md)<br>[原文](https://arxiv.org/abs/2310.12877) | Peibei Cao 等 | 2023-10-19<br>CVPR 2024（2023首传，历史锚点）<br>v6 (2024-09-10) | exposure-sliced-full-reference-hdr-quality | E2 / GO-E |
| <a id="paper-arxiv-2412.01463"></a>[Learning Differential Pyramid Representation for Tone Mapping](../papers/arxiv-2412.01463.md)<br>[原文](https://arxiv.org/abs/2412.01463) | Qirui Yang 等 | 2024-12-02<br>NeurIPS 2025<br>v2 (2025-10-22) | learned-local-tone-mapping | E2 / GO-E |
| <a id="paper-arxiv-2608.30400"></a>[Real-Time Scene-Adaptive Tone Mapping for High-Dynamic Range Object Detection](../papers/arxiv-2608.30400.md)<br>[原文](https://proceedings.neurips.cc/paper_files/paper/2025/hash/8c83381162f247df48f101b3aaa7c440-Abstract-Conference.html) | Gongzhe Li 等 | 待核精确日<br>NeurIPS 2025<br>NeurIPS2025 official paper; arXiv v1 metadata | task-oriented-hdr-rendering | E2 / GO-E |
| <a id="paper-official-cvpr2024-neural-exposure-fusion"></a>[Neural Exposure Fusion for High-Dynamic Range Object Detection](../papers/official-cvpr2024-neural-exposure-fusion.md)<br>[原文](https://openaccess.thecvf.com/content/CVPR2024/html/Onzon_Neural_Exposure_Fusion_for_High-Dynamic_Range_Object_Detection_CVPR_2024_paper.html) | Emmanuel Onzon 等 | 待核精确日<br>CVPR 2024<br>CVF camera-ready | task-oriented-multi-exposure-fusion | E2 / GO-E |
| <a id="paper-doi-10.1109-TVCG.2025.3566377"></a>A Perceptually Optimized and Self-Calibrated Tone Mapping Operator<br>[原文](https://doi.org/10.1109/TVCG.2025.3566377) | Peibei Cao 等 | 2025-05-02<br>IEEE TVCG 2025<br>published abstract | perceptual-local-tone-mapping | E1 / PROBE |
| <a id="paper-doi-10.1145-3799902.3811107"></a>[Adapting Quality Metrics to Tone Mapping](../papers/doi-10.1145-3799902.3811107.md)<br>[原文](https://kenchen10.github.io/projects/tmometric/index.html) | Kenneth Chen 等 | 待核精确日<br>SIGGRAPH 2026<br>author version + official code | cross-display-tone-mapping-quality | E2 / GO-E |
| <a id="paper-official-cvpr2026-hdr-vlm"></a>[HDR-VLM: HDR-Domain Adaptation of VLMs and Preference-Aligned Quality Assessment for HDR Video Color Grading](../papers/official-cvpr2026-hdr-vlm.md)<br>[原文](https://openaccess.thecvf.com/content/CVPR2026/html/Yuan_HDR-VLM_HDR-Domain_Adaptation_of_VLMs_and_Preference-Aligned_Quality_Assessment_for_CVPR_2026_paper.html) | Hao Yuan 等 | 待核精确日<br>CVPR 2026<br>CVF camera-ready | preference-based-hdr-grading-quality | E2 / PROBE |
| <a id="paper-arxiv-2603.00938"></a>[Seeing Beyond 8bits: Subjective and Objective Quality Assessment of HDR-UGC Videos](../papers/arxiv-2603.00938.md)<br>[原文](https://arxiv.org/abs/2603.00938) | Shreshth Saini 等 | 2026-03-01<br>CVPR 2026 project / arXiv<br>v1 | no-reference-hdr-ugc-quality | E2 / GO-E |
| <a id="paper-arxiv-2505.21831"></a>HDRSDR-VQA: A Subjective Video Quality Dataset for HDR and SDR Comparative Evaluation<br>[原文](https://arxiv.org/abs/2505.21831) | Bowen Chen 等 | 2025-05-27<br>arXiv 2025；正式版本需另核<br>v1 | cross-display-hdr-sdr-preference | E1 / GO-E |
| <a id="paper-arxiv-2304.13162"></a>HDR or SDR? A Subjective and Objective Study of Scaled and Compressed Videos<br>[原文](https://arxiv.org/abs/2304.13162) | Joshua P. Ebenezer 等 | 2023-04-25<br>IEEE TIP 2024（2023首传，历史锚点）<br>v1 | cross-display-hdr-sdr-preference | E1 / GO-E |
| <a id="paper-official-icip2025-chug"></a>CHUG: Crowdsourced User-Generated HDR Video Quality Dataset<br>[原文](https://github.com/shreshthsaini/CHUG) | Shreshth Saini 等 | 待核精确日<br>ICIP 2025<br>official repository | no-reference-hdr-ugc-quality | E1 / PROBE |
| <a id="paper-official-wacv2026-brightrate"></a>BrightRate: Quality Assessment for User-Generated HDR Videos<br>[原文](https://shreshthsaini.github.io/BrightVQ/) | Shreshth Saini 等 | 待核精确日<br>WACV 2026<br>official project | no-reference-hdr-ugc-quality | E1 / PROBE |
| <a id="paper-doi-10.1109-TMM.2025.3535338"></a>Dataset and Metric for Quality Assessment of HDR Tone Mapping: Detail Visibility, Color Naturalness, and Overall Quality<br>[原文](https://doi.org/10.1109/TMM.2025.3535338) | Q. Jiang 等 | 2025-01-27<br>IEEE TMM 2025<br>published abstract | multidimensional-tone-mapped-image-quality | E1 / PROBE |

### F 相邻 RAW 多视角与 HDR 场景表示

| 论文 / 原始来源与卡片 | 作者（首位） | arXiv首传或正式公开记录 / 当前版本 | 问题与路线 | 核验 / 裁决 |
|---|---|---|---|---|
| <a id="paper-arxiv-2406.06216"></a>Lighting Every Darkness with 3DGS: Fast Training and Real-Time Rendering for HDR View Synthesis<br>[原文](https://arxiv.org/abs/2406.06216) | Xin Jin 等 | 2024-06-10<br>NeurIPS 2024<br>v1 | 多视角RAW→HDR 3DGS | E2 / GO-E |
| <a id="paper-arxiv-2407.16503"></a>HDRSplat: Gaussian Splatting for High Dynamic Range 3D Scene Reconstruction from Raw Images<br>[原文](https://arxiv.org/abs/2407.16503) | Shreyas Singh 等 | 2024-07-23<br>BMVC 2024<br>v1 | 多视图RAW 3DGS的预去噪/损失/栅格化 | E2 / GO-E |

<a id="coverage-and-corrections"></a>
## 覆盖缺口、版本修正与漏检核对

### 这轮改变了什么

旧入口偏重 SDR→HDR、生成表示与 IQA；现在补上真实采集、RAW/多帧重建、MEF、机器任务、GT 协议和部署成本，保持已有专门综述。主地图变化为 **Bridge / Boundary refinement / Engineering maturity / Supporting evidence**；这是用户指定的历史调研与补审，不把整批论文记作当日 New。

| 项目 | 旧记录与本轮核对 | 登记方式 |
|---|---|---|
| UniHDR | 2026-12-02 日志已有候选，实质/日期待核；此前缺 canonical 与地图闭环 | backfill / review；first_covered 保留12-02 |
| ApexHDR | 2026-12-04 简报已有 watchlist；本轮补原文证据和路线位置 | backfill；first_covered 保留12-04 |
| CodedHDR | 12-04 已有卡、registry、地图及 HDR 收藏 | 已覆盖证据整合，不能称漏检或重复收藏 |
| MELD | 本轮双仓库名称/ID搜索与registry中未见此前覆盖 | 本轮首次可核覆盖；本次仍按指定调研归档，不伪造此前通知 |
| RawHDRV | LEGACY 明列2026-09-25已覆盖 | 旧文转 canonical，不称本轮首次发现 |
| task-oriented TM | LEGACY明列2026-09-03；NeurIPS2025已发表，arXiv2026晚上传 | 保留日期纠错与历史基线 |
| LumiVid | 原v1 LogC3描述有历史依据；当前v2已变 | 历史 material update＋纠错，非12月新版本通知 |
| Dark Matters | 主表色度指标是 ΔC_TC_P，不能笼统称全部 ΔE_ITP | 纠错；同时限制相对LumiVid当前版本的结论 |

这说明此前问题至少包含“候选到正文的跟进缺口”和“地图路由缺口”，不能将所有未在聊天出现的论文归因为检索未命中。没有回读到的历史记录不据此断言不存在。

### 待核清单

- **身份/最早日期：** FastGaMer 与2025匿名 GMLUT稿关系；GMNet、VITM-TC、NEF、HDR-VLM、TM metric等精确最早日。保留官方版本身份，不猜日期。
- **全文/公平性：** GMNet PDF访问与体积限制；HDRMovieformer访问；Retinex-MEF、AFUNet、FreeMEF目前E1；DeAltHDR/LRHDR的完整版本与实验；MLLM-ITM跨域/强生成基线。
- **相邻补查：** DOME-HDR（2608.05626）、SAMHDR（2403.04228）、DeepDuoHDR、Double-stream registration（2609.31108）、NTIRE2024 bracket与AIM2025 ITM challenge、TextMEF/GIFNet/Diff-MEF、Zero-shot structure-preserving diffusion TM。已有身份/官方入口者是backlog，不因列名升为已核。
- **物理/3D分支：** PE-HDR目前publisher摘要；2×2 spatially varying exposure为2023先传锚点；GaussHDR、InstantHDR、HDR-NSFF、depth-guided multi-view bracketing、See-NeRF/From Chaos to Clarity保留到各自专题补审。LE3D/HDRSplat本轮选节核验但不重建第二套3D survey。
- **版本：** ReITM v2与ExposureInterpolation v4尚未逐项对照前版；S2R-HDR等后续发表不自动记实质更新。LumiVid已核主要方法变化，尚非全部实验逐项diff。
- **外部验证：** 本轮未运行独立复现、未测试用户私有设备、未证明任何论文组合为联合系统；真实跨相机、LED/动态光照、局部ISP、长期时序和全链能耗仍是主要证据缺口。

### 检索与维护

本轮先恢复 Computational-Photograph 的协议、registry、总图、HDR既有入口、surveys以及 CameraPaper README/knowledge索引，再沿原论文相关工作、官方CVF/NeurIPS/IJCAI/ICLR/TOG资料、作者项目、arXiv身份/版本和独立关键词检索展开。覆盖组包括多曝光/交替曝光/恒曝光RAW、MEF、单图与视频ITM、gain map、生成与VAE表示、事件/SPAD/编码采集、TM、任务HDR、IQA/VQA/显示协议。也回查已有学者线索；未逐一穷尽全部作者主页或所有期刊论文。

未来继续沿这些稳定问题插入证据，新增方法先核输入/输出/目标/最早公开与旧候选；不按日期在主视图堆名称。具体技术证据留在 canonical 卡与已有专题；本页维护跨路线比较。原有每日schedule、时区、condition_watch、启用状态与客户端设置均不在本轮变更范围。

<a id="legacy-reading-notes"></a>
## 既有文献笔记与标准入口

以下保留旧阅读条目及锚点，便于已有链接继续使用。本轮重新核验范围以上表为准；未进入本轮E1/E2表的旧数字、版本和标准版次不自动升级为当前结论。LumiVid与HDRSDR-VQA的已知版本问题已在原条目内标注。

<details>
<summary>展开既有阅读笔记、标准与项目导向阅读顺序</summary>

# 历史阅读笔记（保留原链接）

> Last checked: 2026-09-09  
> Focus: SDR→HDR / inverse tone mapping, HDR video reconstruction, gain-map HDR, generative HDR, HDR IQA/VQA, subjective datasets and evaluation protocols.

Legend: **[P]** peer-reviewed paper · **[Preprint]** arXiv/preprint · **[D]** dataset/benchmark · **[M]** metric · **[S]** standard.

## 目录

- [1. SDR → HDR / Single-Image Inverse Tone Mapping](#single-image-itm)
  - [Foundational](#single-image-foundational)
  - [Recent structured / gain-map routes](#gain-map-routes)
- [2. SDR → HDR, Real-World Generalization and Cinematic Grading](#real-world-generalization)
- [3. HDR Video Reconstruction / Temporal Information](#hdr-video-temporal)
  - [Alternating / multi-exposure capture](#alternating-exposure)
  - [Same-video / inverse-tone-mapping temporal clues](#same-video-temporal-clues)
- [4. Generative HDR / Foundation-Model Direction](#generative-hdr)
- [5. HDR IQA / VQA / Perceptual Metrics](#hdr-iqa-vqa)
  - [Full-reference perceptual metrics](#full-reference-metrics)
  - [No-reference / learned HDR VQA](#no-reference-vqa)
- [6. Standards and HDR Evaluation References](#standards)
- [7. Recommended Reading Order for Mobile Same-EV SDR Video → HDR](#reading-order)
  - [First priority](#first-priority)
  - [Evaluation priority](#evaluation-priority)
  - [Exploratory generative direction](#exploratory-generative)
- [8. Key Research Questions to Keep Separate](#key-research-questions)

---

<a id="single-image-itm"></a>
# 1. SDR → HDR / Single-Image Inverse Tone Mapping

<a id="single-image-foundational"></a>
## Foundational

### 1. HDR Image Reconstruction from a Single Exposure Using Deep CNNs — Eilertsen et al., ACM TOG / SIGGRAPH Asia 2017 **[P]**
- Authors: Gabriel Eilertsen, Joel Kronander, Gyorgy Denes, Rafał K. Mantiuk, Jonas Unger
- Key idea: learn to reconstruct saturated regions from a single exposure.
- Importance: foundational deep single-image HDR reconstruction / highlight hallucination work.
- Paper/code: https://github.com/gabrieleilertsen/hdrcnn

### 2. Single-Image HDR Reconstruction by Learning to Reverse the Camera Pipeline — Liu et al., CVPR 2020 **[P]**
- Authors: Yu-Lun Liu, Wei-Sheng Lai, Yu-Sheng Chen, Yi-Lung Kao, Ming-Hsuan Yang, Yung-Yu Chuang, Jia-Bin Huang
- Key idea: explicitly reverse clipping, camera response nonlinearity, and quantization with dedicated subnetworks.
- Why important: canonical physics-informed SDR/LDR→HDR formulation.
- Paper: https://openaccess.thecvf.com/content_CVPR_2020/html/Liu_Single-Image_HDR_Reconstruction_by_Learning_to_Reverse_the_Camera_Pipeline_CVPR_2020_paper.html
- Code: https://github.com/alex04072000/SingleHDR

<a id="gain-map-routes"></a>
## Recent structured / gain-map routes

### 3. Learning Gain Map for Inverse Tone Mapping — Liao et al., ICLR 2025 **[P]**
- Authors: Yinuo Liao, Yuanshen Guan, Ruikang Xu, Jiacheng Li, Shida Sun, Zhiwei Xiong
- Model: **GMNet**.
- Key idea: predict a Gain Map rather than directly predict HDR RGB; combines local contrast restoration and global luminance estimation.
- Data: synthetic SDR-GM pairs + real-world mobile-captured SDR-GM pairs.
- Relevance: strong evidence that structured HDR control representations remain competitive.
- Paper: https://proceedings.iclr.cc/paper_files/paper/2025/hash/43d2b7fbee8431f7cef0d0afed51c691-Abstract-Conference.html
- Code: https://github.com/qtlark/GMNet

### 4. HDR Image Generation via Gain Map Decomposed Diffusion — Guan et al., ICCV 2025 **[P]**
- Authors: Yuanshen Guan, Ruikang Xu, Yinuo Liao, Mingde Yao, Lizhi Wang, Zhiwei Xiong
- Key idea: represent HDR as SDR base + Gain Map and adapt diffusion around that decomposition.
- Relevance: useful middle path between deterministic gain-map mapping and unconstrained pixel-space HDR generation.
- Paper: https://openaccess.thecvf.com/content/ICCV2025/html/Guan_HDR_Image_Generation_via_Gain_Map_Decomposed_Diffusion_ICCV_2025_paper.html
- Code: https://github.com/Guanys-dar/GM-Diffusion

### 5. Gain-MLP: Improving HDR Gain Map Encoding via a Lightweight MLP — Canham et al., ICCV 2025 **[P]**
- Authors: Trevor D. Canham, SaiKiran Tedla, Michael J. Murdoch, Michael S. Brown
- Key idea: lightweight MLP encoding of HDR gain maps; fixed ~10 KB representation reported in the paper.
- Relevance: product-side HDR representation/encoding rather than SDR→HDR reconstruction itself.
- Paper: https://openaccess.thecvf.com/content/ICCV2025/html/Canham_Gain-MLP_Improving_HDR_Gain_Map_Encoding_via_a_Lightweight_MLP_ICCV_2025_paper.html

### 6. AIM 2025 Challenge on Inverse Tone Mapping: Report, Methods and Results — Wang et al., ICCV Workshops 2025 **[P][D]**
- Organizers/authors include Chao Wang, Francesco Banterle, Radu Timofte et al.
- Importance: one of the clearest recent public ITM benchmark snapshots.
- Evaluation uses HDR-aware/perceptually-uniform metrics such as PU21-domain measures.
- Paper: https://openaccess.thecvf.com/content/ICCV2025W/AIM/html/Wang_AIM_2025_challenge_on_Inverse_Tone_Mapping_Report_Methods_and_ICCVW_2025_paper.html

### 7. Boosting Inverse Tone Mapping via Diffusion Regularization — Lu et al., ICCV Workshops 2025 **[P]**
- Key idea: add diffusion regularization to ITM for saturated/missing regions.
- Paper: https://openaccess.thecvf.com/content/ICCV2025W/AIM/html/Lu_Boosting_Inverse_Tone_Mapping_via_Diffusion_Regularization_ICCVW_2025_paper.html

---

<a id="real-world-generalization"></a>
# 2. SDR → HDR, Real-World Generalization and Cinematic Grading

### 8. HDRMovieformer: A Transformer Framework and Benchmark for Cinematic SDR-to-HDR Conversion — Li et al., AAAI 2026 **[P][D]**
- Authors: Xianwei Li, Huiyuan Fu, Chuanming Wang, Huadong Ma
- Datasets: **HDRMovie7K** (professional DCDM SDR/HDR pairs) and HDRMovie1K.
- Key idea: luminance-guided attention + chroma refinement + wide-color-gamut loss.
- Importance: attacks a major weakness of synthetic HDR→TMO→SDR training by using professional SDR/HDR grading pairs.
- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/37578

### 9. RealRep: Generalized SDR-to-HDR Conversion via Attribute-Disentangled Representation Learning — Xu et al., AAAI 2026 Oral **[P]**
- Authors: Li Xu, Siqi Wang, Kepeng Xu, Lin Zhang, Gang He, Weiran Wang, Yu-Wing Tai
- Key idea: disentangle luminance/chrominance degradation attributes and condition HDR mapping on degradation representation.
- Relevance: directly addresses the failure of assuming one fixed SDR generation/tone-mapping operator.
- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/38111
- Code: https://github.com/kepengxu/RealRep

### 10. The xDR Dataset: A Cinematic Natively Graded HDR & SDR Dataset for Evaluation of Inverse Tone Mapping Methods — Luzardo et al., SPIC 2026 **[P][D]**
- Authors: Gonzalo Luzardo, Jan Aelterman, Hiep Luong, Wilfried Philips, Daniel Ochoa
- Data: 10 ~40 s FHD cinematic sequences, professionally graded independently in SDR and HDR while preserving artistic intent.
- Importance: strong warning against evaluating ITM only on synthetic TMO pairs.
- Paper: https://www.sciencedirect.com/science/article/pii/S0923596526000536

---

<a id="hdr-video-temporal"></a>
# 3. HDR Video Reconstruction / Temporal Information

<a id="alternating-exposure"></a>
## Alternating / multi-exposure capture

### 11. HDR Video Reconstruction: A Coarse-to-Fine Network and a Real-World Benchmark Dataset — Chen et al., ICCV 2021 **[P][D]**
- Authors: Guanying Chen, Chaofeng Chen, Shi Guo, Zhetong Liang, Kwan-Yee K. Wong, Lei Zhang
- Input: alternating-exposure LDR sequences.
- Key idea: coarse image-space alignment/merge followed by feature-space temporal fusion.
- Benchmark: real-world static/dynamic sequences + synthetic data.
- Paper: https://openaccess.thecvf.com/content/ICCV2021/html/Chen_HDR_Video_Reconstruction_A_Coarse-To-Fine_Network_and_a_Real-World_Benchmark_ICCV_2021_paper.html
- Code: https://github.com/guanyingc/DeepHDRVideo
- Dataset: https://github.com/guanyingc/DeepHDRVideo-Dataset

### 12. HDRFlow: Real-Time HDR Video Reconstruction with Large Motions — Xu et al., CVPR 2024 **[P]**
- Authors: Gangwei Xu, Yujin Wang, Jinwei Gu, Tianfan Xue, Xin Yang
- Input: alternating exposures.
- Key idea: HDR-oriented flow, HDR alignment loss, efficient large-motion flow estimation.
- Reported runtime: 720p at ~25 ms.
- Paper: https://openaccess.thecvf.com/content/CVPR2024/html/Xu_HDRFlow_Real-Time_HDR_Video_Reconstruction_with_Large_Motions_CVPR_2024_paper.html
- Code: https://github.com/OpenImagingLab/HDRFlow

> Note: these two papers receive **physically complementary exposures** and should not be directly compared with same-EV compressed SDR→HDR video.

<a id="same-video-temporal-clues"></a>
## Same-video / inverse-tone-mapping temporal clues

### 13. Deep Video Inverse Tone Mapping Based on Temporal Clues — Ye et al., CVPR 2024 **[P]**
- Authors: Yuyao Ye, Ning Zhang, Yang Zhao, Hongbin Cao, Ronggang Wang
- Key idea: Global Sample + Local Propagate; search and propagate useful temporal clues for over-exposed areas.
- Relevance to same-EV video: much closer than alternating-exposure HDR, because temporal information is mined from ordinary video rather than an exposure bracket sequence.
- Paper: https://openaccess.thecvf.com/content/CVPR2024/html/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.html
- Code: https://github.com/ye3why/VITM-TC

---

<a id="generative-hdr"></a>
### Adjacent branch: RAW-domain low-light neural rendering / 3DGS

This is multi-view scene reconstruction, not single-image ISP enhancement.

- **RawNeRF** — Mildenhall et al., 2021: direct linear RAW NeRF; 25–200 noisy views exploit multi-view noise averaging.
- **LE3D** — Jin et al., 2024: RAW 3DGS with Cone Scatter Initialization, Color MLP and depth regularization.
- **From Chaos to Clarity: 3DGS in the Dark** — Li et al., 2024: noise extractor plus noise-distribution prior to prevent 3DGS fitting sensor noise.
- **HDRSplat** — Singh et al., 2024: 14-bit linear RAW, HDR loss and rasterization tuning.
- **RetinexGS** — Fei et al., 2026: Retinex appearance factorization, DNG noise-metadata weighting and depth-guided initialization. [Canonical card](../papers/arxiv-2611.13280.md) · [Living survey](../surveys/low-light-raw-neural-rendering.md)

# 4. Generative HDR / Foundation-Model Direction

### 14. LumaFlux: Lifting 8-Bit Worlds to HDR Reality with Physically-Guided Diffusion Transformers — Saini et al., 2026 **[Preprint]**
- Authors: Shreshth Saini, Hakan Gedik, Neil Birkbeck, Yilin Wang, Balu Adsumilli, Alan C. Bovik
- Input/output: 8-bit BT.709 SDR → 10-bit PQ/BT.2020 HDR.
- Key idea: frozen FLUX backbone + physical cues + perceptual features + monotone tone-field decoder.
- Video: uses inference-time stabilization rather than a dedicated temporal network; project reports reduced excess flicker.
- Important engineering note: training pipeline itself still uses a large synthetic SDR degradation corpus (multiple TMOs + codec round trips), so it does not eliminate synthetic-domain concerns.
- Paper/project/code: https://shreshthsaini.github.io/LumaFlux/ · https://github.com/shreshthsaini/LumaFlux

### 15. Generating HDR Video from SDR Video — Tedla et al., 2026 **[Preprint]**
- Authors: SaiKiran Tedla, Francesco Banterle, Trevor Canham, Karanpreet Raja, David B. Lindell, Kiriakos N. Kutulakos, Jiacheng Li, Feiran Li, Daisuke Iso
- Key idea: **MEVM** predicts exposure-bracketed linear SDR video from one nonlinear SDR video; **VMM** merges generated brackets into HDR.
- Interpretation: generated ±EV brackets are priors/inference, not physically captured exposure measurements.
- Relevance: represents the strongest “missing information should be plausibly generated” position.
- Paper: https://arxiv.org/abs/2605.14703
- Project: https://sdr2hdrvideo.github.io/

### 16. LumaGuide: Distribution Shaping for Training-Free HDR Generation in Diffusion Models — Chen et al., 2026 **[Preprint]**
- Authors: Bowen Chen, Shreshth Saini, Balu Adsumilli, Alan C. Bovik
- Key idea: training-free sampling guidance that matches target luminance distributions in perceptually uniform PQ space.
- Relevance: HDR generation as controllable distribution shaping rather than a fixed trained mapping.
- Paper: https://arxiv.org/abs/2607.26237

---

<a id="hdr-iqa-vqa"></a>
### VAE-aware SDR-to-HDR video representation

- **LumiVid** — Korem et al., 2026: v1 used LogC3; v2 (2026-10-07) uses ACEScct and LTX-2.5. See the corrected current-version comparison above and the canonical representation survey.
- **DiffHDR** — Yu et al., ECCV 2026: Log-Gamma latent radiance inpainting with video diffusion.
- **Dark Matters** — Cha et al., 2026: 13-parameter exposure-equivariant EquivFlow preserves deep-dark chroma before a frozen VAE. [Canonical card](../papers/arxiv-2611.13504.md) · [Living survey](../surveys/vae-aware-hdr-representation.md)

The three works are competing representation choices, not an established single pipeline. The key comparison is exposure behavior and chroma transport through the actual VAE, not whether an encoding is merely logarithmic.

# 5. HDR IQA / VQA / Perceptual Metrics

<a id="full-reference-metrics"></a>
## Full-reference perceptual metrics

### 17. HDR-VDP-3: A Multi-Metric for Predicting Image Differences, Quality and Contrast Distortions in HDR and Regular Content — Mantiuk et al., 2023 **[Preprint][M]**
- Authors: Rafał K. Mantiuk, Dounia Hammou, Param Hanji
- Type: full-reference perceptual metric.
- Outputs: visual differences, quality and contrast distortion prediction across SDR/HDR luminance ranges.
- Paper: https://arxiv.org/abs/2304.13625

### 18. ColorVideoVDP: A Visual Difference Predictor for Image, Video and Display Distortions — Mantiuk et al., SIGGRAPH 2024 **[P][M]**
- Authors: Rafał K. Mantiuk, Param Hanji, Maliha Ashraf, Yuta Asano, Alexandre Chapiro
- Type: full-reference image/video metric.
- Key features: luminance + chroma, spatial + temporal vision, explicit display model, SDR/PQ/HLG support.
- Strong recommendation for HDR-video evaluation when a trustworthy HDR reference exists.
- Paper: https://arxiv.org/abs/2401.11485
- Code: https://github.com/gfxdisp/ColorVideoVDP

### 19. Perceptual Assessment and Optimization of HDR Image Rendering — Cao et al., CVPR 2024 **[P][M]**
- Authors: Peibei Cao, Rafał K. Mantiuk, Kede Ma
- Key idea: inverse-display decomposition of HDR into multiple LDR exposure slices, then reuse modern LDR quality metrics.
- Reported to outperform existing metrics across four HDR IQA datasets.
- Paper: https://openaccess.thecvf.com/content/CVPR2024/html/Cao_Perceptual_Assessment_and_Optimization_of_HDR_Image_Rendering_CVPR_2024_paper.html
- Code: https://github.com/cpb68/HDRQA

### 20. Adapting Quality Metrics to Tone Mapping — Chen et al., SIGGRAPH 2026 **[P][M][D]**
- Authors: Kenneth Chen, Dongyeon Kim, Yuta Asano, Alexandre Chapiro, Qi Sun, Rafał K. Mantiuk
- Key idea: properly model HDR/SDR display photometry and map both into a perceptually uniform representation before applying general-purpose metrics.
- Introduces/adapts **ColorVideoVDP-tm** for tone-mapping evaluation.
- Important conclusion: well-adapted general metrics can outperform older tone-mapping-specific metrics.
- DOI/project/code: https://doi.org/10.1145/3799902.3811107 · https://github.com/NYU-ICL/TM-metric-adaptation

<a id="no-reference-vqa"></a>
## No-reference / learned HDR VQA

### 21. HIDRO-VQA: High Dynamic Range Oracle for Video Quality Assessment — Saini et al., WACV Workshops 2024 **[P][M]**
- Authors: Shreshth Saini, Avinab Saha, Alan C. Bovik
- Type: no-reference HDR VQA representation.
- Key idea: self-supervised contrastive fine-tuning transfers SDR quality-aware representations into HDR.
- Paper: https://openaccess.thecvf.com/content/WACV2024W/VAQ/html/Saini_HIDRO-VQA_High_Dynamic_Range_Oracle_for_Video_Quality_Assessment_WACVW_2024_paper.html
- Code: https://github.com/avinabsaha/HIDRO-VQA

### 22. HDR or SDR? A Subjective and Objective Study of Scaled and Compressed Videos — Ebenezer et al., IEEE TIP 2024 **[P][D][M]**
- Key result: HDR is not automatically preferred; preference depends on display, bitrate and scaling.
- Data: 356 videos, >23k ratings, 67 viewers, multiple TV technologies.
- Introduces HDRPatchMAX NR model.
- Dataset/info: https://www.colorado.edu/lab/live/live-hdr-vs-sdr-video-quality-assessment-database

### 23. CHUG: Crowdsourced User-Generated HDR Video Quality Dataset — Saini et al., ICIP 2025 **[P][D]**
- 856 UGC-HDR sources → 5,992 videos.
- 211,848 subjective ratings.
- Focus: realistic UGC compression/resolution distortions.
- Data/code: https://github.com/shreshthsaini/CHUG

### 24. HDRSDR-VQA: A Subjective Video Quality Dataset for HDR and SDR Comparative Evaluation — Chen et al., 2025 **[Preprint/Dataset; formal-version identity pending verification]**
- Authors: Bowen Chen, Cheng-han Lee, Yixu Chen, Zaixi Shang, Hai Wei, Alan C. Bovik
- 960 videos from 54 sources, HDR and SDR, nine distortion levels.
- 145 participants, six consumer HDR-capable TVs, >22,000 pairwise comparisons, JOD scaling.
- Important for **display-aware HDR-vs-SDR preference**, not only absolute HDR MOS.
- Paper: https://arxiv.org/abs/2505.21831
- Dataset: https://www.colorado.edu/lab/live/live-paired-comparison-hdr-vs-sdr-database

### 25. BrightRate: Quality Assessment for User-Generated HDR Videos — Saini et al., WACV 2026 **[P][D][M]**
- Authors: Shreshth Saini, Bowen Chen, Yilin Wang, Neil Birkbeck, Balu Adsumilli, Alan C. Bovik
- Dataset: BrightVQ, 2,100 videos, 73,794 perceptual ratings.
- Model targets both UGC distortions and HDR-specific artifacts.
- Paper: https://openaccess.thecvf.com/content/WACV2026/html/Saini_BrightRate_Quality_Assessment_for_User-Generated_HDR_Videos_WACV_2026_paper.html

### 26. Seeing Beyond 8bits: Subjective and Objective Quality Assessment of HDR-UGC Videos — Saini et al., 2026 **[Preprint / CVPR 2026 project][D][M]**
- Authors: Shreshth Saini, Bowen Chen, Neil Birkbeck, Yilin Wang, Balu Adsumilli, Alan C. Bovik
- Dataset: ~44K HDR-UGC videos from ~6.5K sources, >1.5M crowd ratings reported in paper.
- Model: **HDR-Q**, an HDR-aware multimodal large language model for HDR-UGC VQA.
- HAPO: HDR-aware policy optimization intended to force reasoning to rely on HDR cues rather than SDR-only priors.
- Paper: https://arxiv.org/abs/2603.00938
- Data/project: https://github.com/shreshthsaini/Beyond8Bits

---

<a id="standards"></a>
# 6. Standards and HDR Evaluation References

### 27. ITU-R BT.2100-3 — Image parameter values for HDR television **[S]**
- Defines HDR-TV system parameters including PQ and HLG.
- Official: https://www.itu.int/rec/R-REC-BT.2100

### 28. ITU-R BT.2408-9 — Operational practices in HDR television production **[S]**
- Useful for HDR/SDR conversion, reference white and operational workflows.
- Official: https://www.itu.int/pub/R-REP-BT.2408

### 29. ITU-R BT.2124 — Objective metric for HDR/WCG color difference (ΔE_ITP) **[S]**
- Important color-difference metric for HDR/WCG evaluation.
- Official: https://www.itu.int/rec/R-REC-BT.2124

---

<a id="reading-order"></a>
# 7. Recommended Reading Order for Mobile Same-EV SDR Video → HDR

<a id="first-priority"></a>
## First priority
1. **Single-Image HDR Reconstruction by Learning to Reverse the Camera Pipeline** — understand information loss / physical inverse formulation.
2. **Deep Video Inverse Tone Mapping Based on Temporal Clues** — understand what temporal evidence can contribute in ordinary video.
3. **GMNet** — structured Gain Map output instead of unconstrained HDR RGB.
4. **RealRep** — real-SDR degradation/domain generalization.
5. **HDRMovieformer + xDR dataset** — why real/professional SDR/HDR pairs matter.

<a id="evaluation-priority"></a>
## Evaluation priority
6. **ColorVideoVDP** — reference video HDR perceptual metric.
7. **HDRQA CVPR 2024** — HDR luminance-range-aware IQA.
8. **HDR or SDR? + HDRSDR-VQA** — display dependence and whether HDR is actually perceived as better.
9. **BrightRate / Beyond8Bits** — HDR-native no-reference VQA and HDR quality reasoning.

<a id="exploratory-generative"></a>
## Exploratory generative direction
10. **LumaFlux**.
11. **Generating HDR Video from SDR Video**.
12. **LumaGuide**.

---

<a id="key-research-questions"></a>
# 8. Key Research Questions to Keep Separate

1. **True reconstruction vs plausible HDR rendering** — clipped 8-bit SDR does not uniquely determine original scene radiance.
2. **Same-EV temporal evidence vs exposure-bracket information** — ordinary adjacent frames are not equivalent to multi-exposure capture.
3. **Temporal stabilization vs temporal information recovery** — EMA of gain/tone maps solves flicker; it does not recover missing texture from neighbor frames.
4. **Synthetic SDR generation vs real camera domain** — synthetic TMO pairs are useful but do not prove target-device generalization.
5. **HDR signal compliance vs HDR quality** — PQ/BT.2020/HDR10 encoding correctness does not prove perceptual or reconstruction quality.
6. **Reference evaluation vs no-reference deployment evaluation** — HDR-VDP-3/ColorVideoVDP require an appropriate reference; HDR-Q/BrightRate/HIDRO-VQA address different use cases.


</details>
