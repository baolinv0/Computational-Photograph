# IQA Map：Image Quality, Fidelity & Reward

版本 v0.5｜2026-12-04｜T04，连接T01/T02/T03/T05/T06/X01；分类重构，非新增研究证据。

目录：[稳定问题](#稳定问题) · [路线地图](#路线地图) · [Q1 保真](#q1-保真性) · [Q2 感知](#q2-感知质量) · [Q3 目标](#q3-目标一致性) · [Q4 偏好](#q4-美学与偏好) · [Q5 效用](#q5-任务效用) · [H1 可靠性](#h1-评价可靠性与校准) · [H2 决策](#h2-评价使用与候选控制) · [完整方案](#完整方案) · [维护规则](#维护规则) · [References](#references)

## 稳定问题
当图像/视频候选同时存在运动伪影、结构扭曲、时序闪烁、主观美感和指令完成度差异时，是直接输出一个scalar，还是把**可见事实错误**先写成可校验列表，再判断候选谁更好？伪影发现的准确性、偏好排序的可靠性、作为训练奖励后的优化安全性应分开评价。

记忆锚点：**会列出缺陷不等于能选对；能选对现有候选不等于能提升执行器可达性。**

## 路线地图

主轴按评价合同分类，而非发表时间、模型结构或用途。Q1–Q5 允许交叉，主位置按实际研究贡献决定；可靠性与决策是横向层，不强行归入五个目标。

| ID | 评价目标 | 判定依据 | 代表工作与边界 |
|---|---|---|---|
| Q1 | 保真性 | 真实场景、源观测或可信参考 | PSNR、测量一致性、身份距离；观测一致不保证唯一真值 |
| Q2 | 感知质量 | 可见缺陷、自然度与感知差异 | CloserFace RCD、ArtiVidRM、Observer Model；感知好不保证保真 |
| Q3 | 目标一致性 | 指令、参考目标与授权约束 | EditJudge-Bench、PreserveReward；目标达成不等于偏好 |
| Q4 | 美学与偏好 | 群体或个人审美选择 | [个人审美与摄影渲染评价](personalized-aesthetic-preference-and-rendering.md)；偏好标签也可能用于其他目标 |
| Q5 | 任务效用 | 下游任务表现与成本 | [任务条件化采集选择](task-conditioned-capture-selection.md)；任务最优不等于照片最优 |
| H1 | 横向：评价可靠性 | 标签、读出、偏差、泛化、反例 | Lost in Read-out、R²LR、TrustUIQA |
| H2 | 横向：评价使用与控制 | 候选池、中间状态、预算 | LiveSeed、ABSS、独立Judge |

### 属性索引（与主轴独立）

| 工作 | 主目标/角色 | 推理时信息依据 | 机制 | 用途 |
|---|---|---|---|---|
| [AccIQA](../papers/arxiv-2612.49799.md) | Q2/H1/H2；区域诊断/指导 | 单/双候选；LDD用对齐LQ，FR可选HQ；离线受控类型框、人审及局部恢复GT | GCP类型/框监督、PID重叠crop筛选；框/比较 | 诊断与局部工具指导，非全图召回或真实保真证明 |
| [SparkVSR++](../papers/arxiv-2603.16864.md) | H2/Q2/H1；参考控制 | LR/初稿/候选视频及NR分数；离线人评校准与有GT基准 | 镜头级critic、补锚与回滚 | 候选控制；同锚预算非等总成本 |
| [RestoreJev](../papers/arxiv-2612.49100.md) | H2/Q1/Q2；动作/停止 | 在线当前图+目标；离线clean GT、FR/NR与搜索树 | 未来分支收益软标签，24项概率 | 策略蒸馏，非独立Judge |
| [ClarA](../papers/arxiv-2612.46362.md) | Q3/H1/H2；目标获取与审计 | 在线源图+指令+用户补充；离线多编辑器差异问题、目标参考与模拟用户，人评审计 | 选择性问句/逐意图达成率 | 目标确认，非真实用户闭环或独立候选选优 |
| [PreciseGen](../papers/arxiv-2612.47191.md) | Q3/H1；空间目标审计 | 指令/框/源图与候选；离线实例框和合成数据 | 检测匹配框IoU/MAE、实例成功率 | 执行跟随；匹配子集误差不覆盖漏检、非目标保真 |
| [Pair-IQA](../papers/arxiv-2612.44806.md) | Q2/H1/H2；两候选相对感知 | 同内容对齐A/B，无独立干净GT；离线MOS排序、DiffIQA人评 | 同位放大、亮色归一补充视图、GRPO；二元偏好 | 按不确定性取证，不是事实保真或已证多候选选优 |
| [Code2Pref](../papers/arxiv-2612.45136.md) | Q3/H1/H2；训练数据/Reward | 在线指令+A/B；离线SVG谓词、受控差异记录、视觉审计 | 程序反事实+GRPO判决/理由监督 | 构造偏好与训练生成器，不是自然照片美学GT |
| ShotPath | Q3/H1；摄影建议评价 | 在线before+query；离线before/after+建议、专家审计 | 方向/具体/动作性评分；DPO | 指导训练/评价，未执行重拍 |
| EditPace | H1/Q3/Q1；加速审计 | 源图+指令+输出；离线full-step参考/自动Judge | 配对等时延，保护区和参考模型一致性 | 加速评估，非真实GT |
| Calibrated spectral rendering | Q1/H1；benchmark | 真实色卡FR局部；RGBD可选；离线光谱模拟与独立色卡审计 | 归一化rg色度、Holm校正、WB对照 | 物理颜色校准，非NR或偏好 |
| Agentic Verification | Q3/H1/H2；合同生成/过滤/选择 | 源图+指令先冻结recipe；候选+工具；离线人工可接受标签 | 区域/属性专项工具、VLM、门控聚合 | 固定候选池选优、数据筛选、训练；不是单一通用IQA |
| FaceRoute | Q3/H1；参考身份审计 | refs+candidate+prompt；离线未输入同身份照片、位置/匹配审计 | sim_ref / sim_GT / CP与逐人统计；等sim_ref强度扫描 | 路由评估，非新Reward；无GT线上选择未验 |
| AffectEdit | Q3/H1/H2；评价审计 | 源图+候选+目标；离线人评与swap/identity探针 | 情感变化×DINO全局场景软门；标量 | 批量筛选；无闭环训练证据 |
| Zero-Shot DIQA | Q5/H1；任务效用 | 单图NR、转录token和白盒内部信号；离线人工文字GT+三独立现代OCR | 低置信分位、attention/logit-lens/DoLa，标量 | 当前读者可读性，非通用质量 |
| DIGS | Q2/H1；NR评价 | 单张RGB、无源参考；离线MOS/合成severity与KonIQ-Dev选步 | 冻结SDXL反演latent统计；标量/patch探针 | 感知评价，候选选优未验 |
| CloserFace RCD | Q2；连接Q1 | FR：校准HQ及共享mask | 梯度与区域统计 | Benchmark/专项诊断 |
| Observer Model | Q2 | 参考三元组 | 概率式感知距离 | 感知比较 |
| ArtiVidRM | Q2 | 视频候选；具体条件依协议 | 结构化伪影rubric | Reward |
| C2C | H2/Q3/Q2/H1；训练credit | 源图、指令、候选、judge内部attention；无密集定位GT，离线benchmark/Gemini反序评审 | defect token跨图attention热图、负优势零均值校正 | 局部RL训练反馈，非独立IQA/因果定位 |
| MIRAGE v2 | Q3/H1/Q2；编辑执行的评价审计 | 源图/请求/候选/GT目标mask；离线12人盲评泄漏/伪影 | 自动VLM分维+人工逐目标/整图/成对比较 | 诊断benchmark，非新Reward训练；PQ人评低相关 |
| ReSwap | Q3/H1/H2；授权保真审计 | 源图、候选、请求；离线 A/B/AB 请求交换与独立人类排序 | 位置约束、逐变化授权判定与区域外像素差异；标量/逐项 | 反事实审计；非通用保真或候选收益证明 |
| EditJudge-Bench | Q3 | 源图、指令、候选；离线反事实GT | 事实审计 | Benchmark |
| PreserveReward | Q3/Q1 | 源图、指令、候选 | 双视野教师蒸馏 | Reward |
| Lost in Read-out | H1，Q2 | 图像 | 中间表征、语言读出；离线MOS | 校准 |
| [Quality Cue Transmission](../papers/arxiv-2612.39597.md) | H1/Q2；视觉编码器迁移 | NR单图；离线KonIQ MOS及六外部数据集、识别GT | 固定头反事实权重交换、残差子空间保护、relay | 感知排序/识别保留；非事实保真或选优验证 |
| SightLine | H1/Q5/H2；因果与误差审计 | NR单图+问题、pre-answer/connector或输出可观察证据；离线受控图例标签、低通等级、VQA/程序真值 | 分组probe、certified activation intervention、同容量verifier比较 | 可读性≠使用/纠错收益；非MOS或通用Judge |
| R²LR | H1 | 编辑评价输入；离线人工锚点与自动标签 | EM校准 | Reward训练 |
| TrustUIQA | H1，Q2/Q4 | 依受测指标；离线多来源人评 | 跨来源与刷分审计 | Benchmark |
| LiveSeed | H2 | 生成中间状态 | attention entropy | 剪枝 |
| RulerBench | Q3/H1；空间目标 | FR/源图、指令、参考尺、候选；离线尺测/真实配对 | 单目3D度量与成功审计 | 编辑目标验收 |
| 4Sight | Q5；反证 | RGB序列；离线真实pose及合成深度/轨迹GT | 下游任务指标 | 评价增强是否有用 |
| CAPTA | Q5/H2（采集与在线学习，不是新IQA模型） | NR：无标签图/冻结模型置信度及像素熵；离线匹配重拍标签和全流准确率 | 探索→提交→TTA；可选BN统计探测 | 动作选择、搜索成本与学习效用；参见[Capture Map](task-conditioned-capture-selection.md) |
| ReViseSR | Q1/H2；局部修订 | RR式：LQ源观测、实际初稿及中间状态；离线配对HQ及可靠区审计 | 梯度/RTV/语义差异风险图 + 同状态候选反馈，空间时间强度 | 诊断及动作控制；非通用独立IQA模型 |
| ES-Suite | Q5，跨专题 | 同场景采集候选；离线任务真值 | 任务性能及成本测量 | 采集决策 |
| PhotonJEPA | Q5（下游任务审计；非IQA模型） | 光子序列；离线任务标签、真实参考图伪标签 | 冻结表征＋任务probe；AP50/top-1/AUC | 直接感知与重建链比较，非照片保真 |
| PercepT | Q5/H1/H2 | NR模型相关：已采图及冻结分类器中间特征/可选logits；离线干净参考统计与任务标签审计 | 低通残差平坦比例、秩聚合/温度校准；标量 | 同场景候选排序/提前筛选 |
| ColorVideoVDP / HDRQA | Q2，连接Q1/H1 | FR HDR pair；前者另需显示/观看参数 | CSF/masking或曝光切片；离线心理物理/人评审计 | 再现失真、优化；不是无GT真实性 |
| TM metric adaptation | Q2/H1，跨显示 | HDR reference＋SDR test＋两边显示模型 | 光度/感知域适配；离线参考再现人评 | TM再现评价、scalar；非通用审美 |
| HDR-VLM | Q4/Q2 | NR HDR视频，HLG域 | 域适配＋偏好RL；离线相对SDR anchor配对/JOD | 调色偏好分；无候选控制证明 |
| HDR-Q / Beyond8Bits | Q2/H1 | NR HDR视频 | HDR-aware encoder/HAPO；离线UGC MOS与对比监督 | UGC质量分；非radiance GT |
| NEF / task-oriented TM | Q5 | 多曝光特征或HDR RAW及任务模型 | 任务损失；离线检测标签 | 任务前端/检测效果，不是摄影偏好 |
| [PercepTune](../papers/arxiv-2612.40376.md) | Q2/H1/H2；程序研发质量/成本 | FR 完整参考渲染、显示条件；离线 2-IFC 人类选择与目标设备真实计时 | 亮色时空及偏心度对比误差、11 参数 JOD、EHVI 搜索；分数及 Pareto | 应用适配非通用 NR/事实保真；两 VR 应用有收益、常规显示器任务未证收益 |

信息依据须分开记录推理输入和离线监督/审计真值；FR/RR/NR仅用于适合的IQA协议，不把指令、参考风格、人类标签和GT混为一谈。另记录输出粒度（scalar/pairwise/listwise/ROI/map/checklist）、训练与推理成本、证据等级、失败边界。上述索引是综合分类而非新增论文核验。

```mermaid
flowchart TD
 I["观测 / 候选 / 指令 / 可选GT"] --> Q1["Q1 保真"]
 I --> Q2["Q2 感知质量"]
 I --> Q3["Q3 目标一致"]
 I --> Q4["Q4 美学偏好"]
 I --> Q5["Q5 任务效用"]
 H1["H1 可靠性 / 数据与校准"] -.-> Q1 & Q2 & Q3 & Q4 & Q5
 Q1 & Q2 & Q3 & Q4 & Q5 --> H2["H2 Benchmark / Reward / 选优 / 闭环"]
```
综合接口图，非已验证统一系统。

## Q1 保真性

**颜色保真反例（2026-12-10）**：[校准光谱渲染](../papers/arxiv-2612.12895.md)（Q1主、H1关联）真实色卡而非主观标签；12网络在14个WB/来源组合中11显著优、140显著差，17不显著。推理依据为原图（Sea-thru另用实测range），离线参考是实测局部色卡或模拟物理量，非无GT通用Judge。RGBD信息优势、训练目标不同与域差须区分；PSNR与色度排序不互换，不能把WB校准当成照片风格。主综合见[GT有效性](low-light-iqa-and-gt-validity.md)。
评价是否保持真实观测、结构、身份、颜色或物理测量，不等同视觉自然度。参见[测量一致性](measurement-consistent-generative-inverse-problems.md)、[物理光度保持](photometric-fidelity-and-cross-filter-super-resolution.md)以及下文Q3 PreserveReward。当前为跨专题入口，独立保真路线证据待增量补齐；不将RCD或身份距离当作真实细节证明。

### HDR观测与显示参考的边界（2026-12-06 backfill）

HDR必须区分场景线性radiance、已融合/调色参考及无GT生成区。CodedHDR增加测量，LuckyHDR约束像素来源，UniHDR约束可信区域，但这些约束均不自动形成独立真实性评价。Real-HDRV/RawHDRV的顺序包围融合目标、MELD教师投影目标不是同一种GT；详见[HDR数据协议](../HDR/HDR_Data_Taxonomy.md)与[HDR总图](../HDR/HDR_Papers_and_IQA.md)。

### ReViseSR：区域风险与动作效用的分离（2026-12-10，Q1/H2）

[Canonical card](../papers/arxiv-2612.12336.md)；技术综合见[选择性恢复](selective-task-aware-restoration.md)。推理无HQ：LQ与实际初稿差异输出risk map，之后用候选速度残差和观测一致性反馈控制幅度；离线才用配对HQ和误差区监督/审计。Table3 LQ-only IoU .17、AUPRC .50，加入初稿 .38/.70；语义单cue IoU .02。Table2/4 固定强度在ScreenSR PSNR 25.25 vs full25.20 dB；rollout改善PSNR却扩大非目标漂移，保留损失降低漂移并牺牲部分PSNR。DP是相对初稿的保留程度，不能证明初稿为真；VHA+是学习型FR幻觉评价。**H2更新：定位错误不是动作收益估计，动作收益不是最终验收**。固定候选/计算预算下必须比较固定幅度、仅risk门控和动作条件控制，不把训练期HQ当部署可见信息。无需将此项升格为独立IQA模型或改变Q2/Q4。

## Q2 感知质量

### 2027-01-02｜从可比较到可定位、可行动
[AccIQA](../papers/arxiv-2612.49799.md) GO-E。DepictQA-Wild已有FR/NR比较描述，Q-Ground已有局部质量mask，Pair-IQA已有同位观察；本次新增组合是GCP显式类型/框监督与LDD代表区域排序。离线FGIQA-Syn受控类型/区域/程度，在线overlap crop→类型/框→置信×熵×LQ残差惯性×可选GT偏差→合并/NMS/top3；FGIQA-Real是恢复器输出而非完整真实退化GT。Table1直接NR定位输出率仅.7%，80%为空；Table14筛选446框99.1%有缺陷但细类严格65.7%，不能作召回。Table5相对DepictQA-Wild NR平均排序仅+.3pp；收益核心是诊断及行动，非通用排序跃升。PID会弱化大改动区域，可能漏新伪影；低熵光度错误需单独审计。全图评价与局部证据并行，不以top3代替全图。

### 2026-12-30｜不完美参考与按需取证
[Pair-IQA](../papers/arxiv-2612.44806.md) GO-E（T04 Q2/H1/H2）。区分三条路线：传统FR以干净参考度量距离；[A-FINE](https://arxiv.org/abs/2503.11221) 自适应保真/自然度而放松完美参考；[Tool-IQA](https://arxiv.org/abs/2606.16082) 单图工具视察；Pair-IQA直接比较同内容A/B并按需请求两图同位局部或共同亮度分布视图。前两篇相关同组研究，不能作为独立共识。[Zoom-IQA](https://ethanliang99.github.io/ZOOMIQA-Projectpage/) 为相邻局部取证路线。
| 证据与条件 | 判断 |
|---|---|
| DiffIQA 30514严格偏好对，Pair-IQA加权83.6 vs A-FINE79.9 | 相对感知优劣，不是测量真值 |
| KADID ACC-only84.7→完整91.6；88.1%不调用工具的子集也改善7.1pp | 训练/提示/策略共同收益，不全归因工具 |
| 1650实际调用对，FT56.38/FT+证据58.35/完整62.24 | 证据和使用方式均有作用，但选择条件和训练未隔离 |
| 附录E最佳固定视图90.6 vs adaptive91.6，GPU h少53.1%；相对直接推理P95 3.13→6.45s | 固定强基线接近，动态检查是质量/成本折中 |
旧判断→新判断：静态参考距离不足以覆盖相对感知；新增“原图判决→明确疑问→补充观察→复判”接口，仍需保护原始曝光、色彩差异；亮色等化只能帮助观察纹理，不能替代原图目标。训练仅49源内容、42875有序对，16 A800×36h；不外推真实跨相机、个人偏好或高分辨率手机性能。候选可达性、发现性不变，二元判别改善不等同固定多候选池独立选优。Backlog：匹配训练、prompt、GPU预算的固定工具/动态对照，位置反序与曝光合法变化专项真值。

### 应用感知校准与研发搜索分离（2026-12-29 backfill，Q2/H1/H2）
[PercepTune](../papers/arxiv-2612.40376.md) 的 FR 指标由参考渲染与显示条件定义，离线用 1000 对人类偏好拟合 11 个参数，而非通用审美/NR 评分。两 VR 应用相对固定 CVVDP 有人评增益，Quake 2 RTX 常规显示条件无显著优势。指标适配并非必需；冻结评价器的等预算搜索与固定候选池的独立人评分别审计可发现性和可选择性。真实设备延迟是第二目标，不等同完整研发成本。主综合见[显示与观看条件](display-viewing-conditioned-visual-quality.md)。

图像看起来有多好，或者人更喜欢哪张？参考距离、MOS与pairwise偏好是不同测量合同。

### 冻结生成先验的反演统计读出：DIGS（2026-12-11）
[Canonical](../papers/arxiv-2612.14590.md)，Q2主、H1交叉，PROBE / New route + Boundary refinement。与NSS、[CLIP-IQA](https://arxiv.org/abs/2207.12396)的固定语义读出、[DP-IQA](https://arxiv.org/abs/2405.19996)的有质量监督扩散特征路线竞争。在线单图→冻结SDXL空prompt 20步DDIM反演→terminal latent三/四阶矩及通道/空间统计→scalar；离线无质量训练但KonIQ-Dev选步，MOS/KADID severity为审计真值。Table2 CLIP-IQA→DIGS* SROCC KonIQ .685→.696，HRIQ .725→.729，SPAQ .666→.713；基本DIGS前两集更弱。Table9同模型负重建误差-.416、ELBO-.141；不是所有扩散读出均有效。Appendix7同内容severity pair 78.77%，Appendix11有非单调/逆MOS。Table13基本全链1.359s/9.284GB vs CLIP-IQA推理12.841ms，缓存latent后DIGS* CPU 21.6ms。**更新判断：**生成先验可提供独立于语言prompt的无参考感知信号，但读出与反演路径决定可靠性；不能作为Q1真实性、Q3意图一致或H2选优的直接证据。强基线同源候选CLIP-IQA+FR/人评，验证排序、错误拒绝及预算；不直接训练Reward。

### HDR显示条件与质量目标

[显示条件主专题](display-viewing-conditioned-visual-quality.md)现比较ColorVideoVDP、HDRQA、TM metric adaptation与HDR原生NR质量。前两者关注参考失真，TM适配关注跨显示再现，HDR-Q关注UGC MOS；输入参考和监督标签各不相同。HDRQA的亮度补偿可减少对再现意图的惩罚，也使高分不能直接证明绝对光度正确。主位置Q2，连接Q1/H1；不重复canonical正文。

### 参考三元组感知比较：Observer Model

> 原记录：评价路线边界：感知子空间与候选决策（2026-11-30 历史补齐）。

[Multidimensional Observer Model](../papers/arxiv-2609.38487.md)（9-29 v1、11-25 v2、10-01 已覆盖）是**参考三元组感知比较**的路线，不是指令事实验收。其冻结 CORnet-S → 学习均值/协方差 → 随机采样距离 → 选择概率，与直接标量、结构化 rubric、物理事实检测互补。作者同编码器拟合 BAPPS/PieAPP/NIGHTS 的饱和维数分别 3/9/96；v2 Appendix D 新增 Deep-Ranking 为 96，IT 单层 accuracy .821，与 NIGHTS 一致的趋势，但仍为同作者拟合证据。v2 §6 限定协方差为模型噪声，不是直接的人类不确定性。对比 LPIPS/PieAPP 的参考距离、DreamSim 的语义距离、Bradley–Terry 的偏好概率；主表 NIGHTS 上 DreamSim .957 高于 observer .859。强简单对照应同 encoder/标注预算下固定距离、BT 与 observer；未独立重核这些前序全文。

**方案区别**：离线三元组人类选择拟合感知比较器；在线有真实参考时比较两候选，输出选择概率。Agent 还需独立验收指令、源事实保持以及候选可达性；无真实参考时不能直接套用本模型。既有 Judge 与多维验证合同不变，不将协方差当拒绝置信度。Supporting evidence，非新论文或实质改判。

具体缺陷在哪里、程度如何？区分可计算的局部指标与学习式伪影描述；有GT与无GT不能混用。

### 皮肤纹理涂抹专项 FR-IQA：CloserFace RCD

> 原记录：2026-12-04｜皮肤纹理涂抹专项 FR-IQA：CloserFace RCD。

[原论文卡片与标定/指标详细协议](../papers/arxiv-2612.04102.md#专项方法记录配对标定与皮肤纹理-iqa2026-12-04)，原文 §3.3 / Fig.5。此处为既有论文的方法索引补充，不构成新论文或实质版本更新。

| 评价轴 | 输入与机制 | 不能推出什么 |
|---|---|---|
| RCD（Region-Count Deficit） | 配准校准HQ及候选；共享HQ皮肤mask；RGB六维梯度→规则64×64 marker watershed→区域合并；以HQ初始相邻区域合并代价第15百分位固定阈值；max(0,1-N_pred/N_HQ) | 仅衡量区域数量亏损，不能证明真实纹理；无HQ不能直接使用 |
| LPIPS / DISTS | 配对感知距离 | 不专门度量皮肤涂抹 |
| ArcFace身份距离 | 人脸表征距离 | 不证明毛孔或局部细节真实性 |
| 人工局部验收（建议） | 同尺度皮肤crop，区分涂抹、噪声、假纹理、过锐化 | 需独立标注与一致性验证 |

作者Table2 AfarFace无ref/有ref RCD 2.6219%/4.0389%，LPIPS .1975/.1916：增加参考改善感知距离但恶化区域缺失指标。不能把低RCD等同更好恢复。GT标定应保留手机LQ，校准HQ的几何、颜色和低频曝光；如果目标是评价肤色、AWB或TM，不能消除待测差异。详见[成像数据专题](imaging-training-data-synthesis.md)。

**复用建议**：离线固定HQ、皮肤mask、阈值与尺度，用逐级平滑作为正向灵敏度对照，用噪声、过锐化、假纹理作为误判压力测试；同时记录区域数比、配对保真指标与人工crop判断。在线有配对HQ时作为专项诊断，不作为独立Reward或最终选优依据；无GT代理须另命名和校准。梯度算子、区域合并顺序、mask边界计数等实现细节仍待核验；未独立复现。原文：https://arxiv.org/html/2612.04102v1

### 学习式结构化伪影描述：ArtiVidRM

> 原记录：新旧证据。

VideoScore (2024)、VideoAlign/VideoScore2 (2025) 与 VisionReward (2026) 是该任务对照基线；[ArtiVidRM](../papers/arxiv-2611.07301.md)（2026-11-05 v1，PROBE，Boundary refinement / Supporting evidence）增加“从多个inspector收集伪影，经视频证据核查，训练时对缺陷召回和分数偏好共同监督”的具体可实施链。结构化checklist思想已在图像编辑/评测工作出现，本次不能称其第一次提出“解释后评分”。

作者 Table 1 out-of-domain：GenAI-Bench 去除ties后0.753 vs VisionReward 0.744；MonetBench 0.697 < VisionReward 0.721。T2VQA-DB 的10候选排序最优部分指标，但VideoAlign Hit@1/Spearman更优，且基线比较有从其他论文直接引数、tie阈值不同。Table 2 移除SFT不总比未训模型好，这意味着结构学习是关键，而不能把所有贡献归因到GRPO。

NightIQA 的夜景失真定位、[CIE颜色评价](low-light-iqa-and-gt-validity.md)、CheckDistill 的结构清单是**不同任务的共同抽象机制**。它们对视频偏好和对真实修图的结论条件不同，不是假定已能无缝迁移的成熟系统。

## Q3 目标一致性

### 2026-12-30｜用可执行程序构造偏好真值
[Code2Pref](../papers/arxiv-2612.45136.md) GO-E，T04 Q3/H1/H2、连接T05/T06。与 [Auto-Rubric as Reward](https://openenvision.github.io/AutoRubric-as-Reward/) 的文本评价标准不同：将可表达的目标写为SVG谓词，构造受控违规(Edit)或独立程序违规数排序(Resample)，代码及视觉筛查后记录差异，辅助理由监督；线上只看指令和A/B。与EditJudge-Bench的受控合成审计属于共同抽象机制（后者原文此次重取失败，未继承旧数字）。Table3 8B五组macro Edit71.8/Resample73.3，去代码69.1/70.3，去辅助reward各−0.6pp；Table1 9B Edit MMRB2 69.2 vs base66.2、HPDv3训练65.4，但HPDv3测试65.6低于同骨干人评训练67.8。Table2 GenEval 78.6 vs同骨干直接Reward74.4，其他指标非全面占优。旧判断→新判断：除构造验收合同、人工偏好外，可通过程序干预提供可审计的目标违例监督；代码构造亦改变图像分布，不能视为严格单因素因果。SVG不提供真实摄影光照、材质、自然度、审美监督；对称自然化需再做视觉核验。H1分别审计程序真值/渲染可见性/跨真实域；H2独立评价固定池选择、训练收益及完整成本。不将程序控制标签冒充自然图像真实GT。交叉[成像数据合成](imaging-training-data-synthesis.md)。

**参考身份与复制的反证（2026-12-22）**：[FaceRoute](../papers/arxiv-2612.30379.md) 在两冻结editor中增强参考权重改善跨照片身份，同时增加CP、轻降美学。按sim_ref匹配简单强度扫描后，37个in-range身份和36个CP比较校正后均无可分辨额外收益（非等效）。推理可观察ref，留出同身份照片仅作离线审计；应分别测身份位置、逐人最差值、复制倾向和目标语义。主综合见[多参考控制](multi-reference-executable-scene-control.md)。H1：同参考指标可能偏向复制，不把FR参照误作新场景真实GT；H2候选选择独立收益未验。

是否完成目标操作，且未修改不该修改的区域？与审美偏好分离。

### 定量空间目标与测量下限：RulerBench
[RulerEdit](../papers/arxiv-2612.06292.md)以相对长度/方向/端点误差检验指令，而非审美分。真实105对以卷尺和固定视点采集建立监督审计；在线评价由代理点选、单目深度和背景配准估算。成功率与成功子集误差分开，GT ruler是oracle控制条件，Agent ruler仍得到参考尺与GT比例。Table2 RulerEdit成功93/105、GPT-Image-2 98/105；成功子集长度误差2.41%/15.51%，测量自身median 1.50%。不能把自动测量当独立绝对真值。与EditJudge-Bench互补：事实是否发生→变化量是否准确；主survey见[空间控制](multi-reference-executable-scene-control.md)。

### 可控反事实编辑审计：EditJudge-Bench

> 原记录：2026-11-13｜EditJudge-Bench：已归档论文的事实正确性审计接入（backfill）。

**主主题 T04，连接 T02/T06；系统角色 evaluation；GO-E；地图类型 Boundary refinement + Supporting evidence。** [EditJudge-Bench](../papers/arxiv-2611.12524.md)（Jens Parslov 等，arXiv v1 2026-11-09）已在 11-13 周报与 alphaXiv 收录，本次只补充专题路线，不作为新论文通知。

**去术语的技术命题：** 用已知三维编辑参数构造事实/反事实图像对，让模型判断编辑是否真的按照指令发生；不要把喜好哪个候选当作是否完成操作的真值。

| 竞争/互补路线与历史锚点 | 输入→控制/监督→输出 | 适用判断 | 失败边界 |
|---|---|---|---|
| [EditJudgeBias](../papers/arxiv-2610.01670.md)（10-01） | 真实编辑候选+交换顺序/线索→偏好稳定性 | 评委会不会因排序或 cue 反转 | 不直接知道编辑操作真值 |
| [CheckDistill](../papers/arxiv-2610.26740.md)（10-19） | teacher checklist+agreement→低 token reward | 结构证据是否可被高效蒸馏 | teacher 共享偏差 |
| [VGIQA](../papers/arxiv-2610.37186.md)（10-27） | SR 图像+缺陷 bbox→伪影定位 | 哪个局部出了问题 | bbox F1 不是指令完成或偏好排序 |
| **EditJudge-Bench**（11-09） | Blender 场景+真实/反事实指令→binary AUROC | 方向、对象、细微动作是否被看到 | 合成室内与二元验证不等于真实照片偏好 |
| [ArtiVidRM](../papers/arxiv-2611.07301.md)（11-05） | 视频伪影列表/偏好→reward | 描述缺陷能否帮助选择 | 视频偏好不验证物理真值 |

各路线关系为本 survey 的综合判断，不暗示作者直接方法继承。作者在 **1,382 组可控 Blender 前后图、九类编辑、25 种 judge 配置** 上报告：VIEScore+GPT-4o 仅 69.0% AUROC，部分微调评委为 51.7%–66.3%；图像/文本输入顺序让 AUROC 最多变化 14.1 个百分点。作者称 judge 在两个真实编辑人工偏好 benchmark 的**模型排名**相关为 0.95/0.71，不能当作真实照片上的同等绝对正确率或保真证明。均未独立复现。

**判断更新：** 此前问“artifact rubric 能不能让评委更会选图”；现在增加必要前置测试“评委能否看到已知操作是否发生”。二元编辑正确性、候选偏好、真实结构保持是不同目标。既有结论不变：好的 judge 不能创造 executor 生成不了的候选。

**系统方案回忆：**
- 离线：已知操作/ROI/magnitude→事实与反事实编辑→按动作类别、轻微变化、no-edit 和 prompt 顺序评估 judge→真实手机样本人工复核。
- 在线（建议组合，未在论文验证）：A/目标/B参考+固定候选→Code 核实显式 ROI/颜色/结构→审计过的 VLM 判断参考匹配与自然度→PASS/拒绝/保留原图。
- Agent 控制层可选：依据失败类型选重试或停止；可达性、可发现性、可选择性独立计算。
- 最小实验：固定 3–5 张候选与同调用预算，测试已知肤色 ΔL、色相方向、非目标区无改动，比较直接 Listwise 与 Code-evidence Listwise 的人工 winner 一致率。
- 待核验：真实人像肤色/阴影、文字、mask 边界、跨执行器、reward hacking。

**记忆锚点：**看出改了什么 ≠ 能判断哪张最好 ≠ 执行器能够达到目标。

原始依据：[EditJudge-Bench v1，方法/实验/附录](https://arxiv.org/html/2611.12524v1)。

### 局部保真与授权判断：PreserveReward

> 原记录：2026-11-28｜保真评分的视觉证据与训练监督分离（已归档周报 backfill）。

[PreserveReward](../papers/arxiv-2611.34446.md)（11-25 v1，11-27 已覆盖，GO-E；T04 主/T02,T05,T06；evaluation/training；Bridge + Boundary refinement）接入本专题。旧路线：CheckDistill 将指令相关检查表蒸馏进评分器；EditJudge-Bench 检验操作事实；新的增量是训练时让教师看见局部变化并依据全局指令判断变化是否被授权，而非单靠更长推理。
| 竞争/互补路线 | 控制/监督→输出 | 验收与边界 |
|---|---|---|
| [CheckDistill](../papers/arxiv-2610.26740.md) | privileged checklist、项目判断与四维分数→on-policy distillation→分数分布 | 约束覆盖与效率；teacher共享偏差，非定位像素真值 |
| PreserveReward | 匹配局部 crop / 局部+全局双视野→分数校准+梯度路由→保真分数 | 细微改动与是否授权；不保证所需编辑真的完成 |
| [EditJudge-Bench](../papers/arxiv-2611.12524.md) | 已知反事实编辑操作→事实判别 | 检验目标完成，不直接度量未改区域的人类偏好 |
| [EditReward-Compass](https://arxiv.org/abs/2605.13062) | 2,251 preference pairs，模拟 RL 评价条件 | 真实候选分布的偏好测试；不能代替物理真值 |
原文 v1 Table3：9B base/Score-MSE/local-only/joint-only/full 的 EditReward-Bench 保真偏好准确率依次39.80/67.30/72.40/73.50/80.60%；去校准74.20%、去路由75.90%。主要初始收益来自直接分数监督，教师仍有增量；单教师联合视野/相同标注预算 crop+rubric 对照待核。Table1三保真子集27B为84.70/84.60/80.73%；Table2 RL后 KRIS consistency 3.67→4.07 为 GPT-6.1-Sol 评分，非人类盲评。均为作者实验；CheckDistill不同维度汇总数值不可直接比。
**判断更新**：保真评估需区分视觉变化的可见性、变化是否被授权、标签/教师监督可信度。保持目标完成、保真、主观质量、可达/可发现/可选择独立；不构成共识或模型直接继承。
**系统回忆**：离线源图+候选+指令+保真标签→匹配crop/双视野teacher→校准与梯度选择→学生reward；在线源图+候选+指令→保真评分，同时独立检验目标完成；Agent固定候选池→验收/拒绝/回滚（设计假设）。成本需区分教师训练/学生推理/RL editor训练；未核手机部署。行动：不替换既有Judge；最小实验固定候选池和模型，比较直接评分与crop+指令rubric，以真实人工偏好和局部事实标注作独立验收，同时记录 no-op 假阳性。
原始依据：https://arxiv.org/html/2611.34446v1 (§3–4, Tables1–3)；CheckDistill、EditReward-Compass 本次原摘要核验，未重新核全文。

### 2026-12-09：对象正确性与编辑联合验收（MorEdit，Q3/H1/H2）
[MorEdit](../papers/arxiv-2612.08699.md)将对象身份、执行效果、保护约束与感知质量共同验收。推理依据为源图、当前候选、指令、目标区域（RR/源条件，不是理想HQ FR）；离线依据为ORIE原图对象/区域标注、人工QC及独立于运行QA的benchmark judge。区域与操作级输出驱动类型化回退。Compound all-goals 54.6%，非人类子集strict 58% vs MIRAGE56%；不能用编辑完成率替代联合成功率，也不能把系统增益单归Judge。等候选/预算的独立评价与排除敏感性仍待核。主专题见[多轮编辑](multi-turn-editing-preservation.md)。

### ReSwap：固定图像对，交换授权请求（2026-12-12）
[Canonical](../papers/arxiv-2612.16052.md)，GO-E，Counter-evidence + Boundary refinement。源图和输出不变时，A与AB请求对额外变化的授权不同；保持度应随授权改变。43个合成场景、153张COCO；12个测试。VCReward-Bench中像素差异专家排序75.6%但仅3/12，SpatialReward 68.1%但12/12，说明人评相关性不能替代构念效度。相同8B直接prompt 4/12，位置方式10/12，位置+逐变化授权12/12（专家排序76.2%，2+n次调用；自然同对象2/3）。位置依据监督学生12/12 vs 模型评分9/12。旧评价路线为编辑偏好/保真联合监督；新增请求反事实审计，不等同直接方法继承。H1：固定图像对控制内容难度，审计授权敏感性；H2：固定候选池独立人评授权与目标达成、等预算才测选优收益。调色全局授权、必要阴影变化、阈值和配准仍是边界。在线源/请求/候选→定位、变化检测、授权判断→分项验收；离线构造交换控制及训练标签；Agent回退是待验接口。原文 https://arxiv.org/html/2612.16052v1 。

### 情感目标的方向与场景保留门：AffectEdit（2026-12-19，Q3/H1/H2）
[AffectEdit](../papers/arxiv-2612.28798.md) 把情绪达成与场景保留的可补偿加和改为软乘法门：源图/编辑图/目标情绪→DA方向、ES类别概率变化及DINO CLS场景相似C→PAEF=(DA+ES)/2*C。离线1,406编辑人评、62 swap与200 identity控制；Table2无门接受34% swap，乘门0%，top fifth失败4.3→2.1%，全体tau-b .203→.219。Table4滤镜100例PAEF .248 vs Qwen3-VL-32B .050，但总体VLM更强。门并非精细保真或硬否决，情感模型可能被加火/颜色捷径欺骗；留出后CLIP变体不得冒充预先固定。EmoEditor/ESMI是直接审计对象；ReSwap授权交换是互补反事实。旧判断“提高总体排序相关性”→先检查两个极端失败、再排序，必要时独立局部保护/伪影检查。未证候选决策或RL收益。

### 2026-12-23｜预先定义验收合同：Agentic Verification（Q3/H1/H2）
[原文卡](../papers/arxiv-2612.32764.md)。ReSwap固定图像对交换授权，AffectEdit审计保护门；本次把这些评价问题桥接到可执行工具合同（综合关系，非直接继承）。输入源图+指令先冻结recipe，再对每个候选调用几何/颜色/OCR/身份等专项检查及VLM；离线人工审计真值，输出逐项与聚合得分、门控。1000人审对，同保留437对，直接VLM .71/.49、EditReward .75/.52、合同 .84/.58 precision/recall；Table5无工具precision .702、固定检查 .817、完整 .838；主要增量是工具，任务适配并非处处必要。全局影调合法变化可能被拒，必须独立审计。

### 摄影建议的离线证据：ShotPath（2026-12-26，Q3/H1/H2）

[ShotPath](../papers/arxiv-2612.38876.md)：评估对象是动作建议而不是生成图像。推理模型只看 before+query；离线评审见专家 before/after+建议，三个维度方向/具体性/可执行性。Table E10 Stage1 Direction 1.06，before-only DPO 0.68，pair DPO 1.38。专家审计只覆盖选定100对；after不是所有合法目标或真实执行因果证据。增加同候选文字参照/图像对参照/多解真实重拍对照；不要当作 NR-IQA 或在线选优已经成立。主[摄影指导专题](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/photography-intent-action-feedback.md)。

### 2026-12-31｜Q3/H1/H2：目标是否已知与目标是否实现是不同验收
[ClarA主卡](../papers/arxiv-2612.46362.md)，主[摄影目标](photo-attribute-targets-and-editor-control.md)：在线询问依据源图+请求（source/instruction conditioned，无目标HQ）；离线问句监督来自多编辑器分歧，模拟用户及judge用参考目标/具体意图，输出问句集与逐意图达成率；Table3增强LoRA81.8% vs ClarA82.7%，未澄清56.8%，gold92.6%（973含歧义任务），人工排序一致79%、单意图差仅60%（Table2）。不把问题F1当真实人偏好/选优，不把参考目标图直接当唯一正确像素；先明确授权与目标，再固定用户目标审计执行和评价。
[PreciseGen主卡](../papers/arxiv-2612.47191.md)，主[可执行空间控制](multi-reference-executable-scene-control.md)：在线框+描述条件，离线标注/合成框，自动检测匹配框输出几何误差（Q3，非Q1真实保真）。匹配框MAE排除漏检/额外实例，必须和完整实例成功率及保护区联合报告。两项均非通用IQA训练；交叉作为目标/评价接口边界证据。

## Q4 美学与偏好
复用[个人审美与摄影渲染评价](personalized-aesthetic-preference-and-rendering.md)作为详细专题。区分无缺陷、自然度、群体审美与个人偏好；本页仅维护跨专题索引，不重复正文。

**HDR调色偏好：** [HDR-VLM](../papers/official-cvpr2026-hdr-vlm.md)的离线真值是相对SDR anchor的成对偏好/JOD；在线仅见HDR候选。HLG域适配和偏好训练是机制增量，但并未证明真实高光保真或固定候选池选择收益。与HDR-Q的UGC MOS不同；两者都不能直接替换Q1。

## Q5 任务效用
复用[任务条件化采集选择](task-conditioned-capture-selection.md)及[任务导向RAW ISP](task-oriented-raw-isp.md)。任务反馈与动作价值、采集成本分离；不同任务的最优采集条件未必一致。当前仅为索引，不重新核验上述证据。

[4Sight](../papers/arxiv-2612.04715.md)提供低光4D任务反例：Dark3R真实sRGB上ATE .097（原4RC）→.125（CID-Net预增强）→.059（4Sight），简单LoRA .055。指标是相机轨迹而非照片质量；不认为专用特征模块在真实ATE全面优于LoRA。增强图与任务特征为竞争路线；见[选择性恢复](selective-task-aware-restoration.md)。新增证据支持保留原始输入和简单适配基线；不升级主观IQA判断。

**模型相关质量与提前选择：** [PercepT](../papers/arxiv-2612.03111.md)（PROBE，12-06历史补核）将特定分类器正确性作为目标，既非人类MOS、也非参考图保真。正文§5：13分类器同场景受控捕获，FE/Succeed等权选择65.95%，较ATS高2.23pp；自然比例前10% blocks 72.29% vs MSP 71.12%。评分延迟在batch32下降82.68%，但所选输入的最终分类仍需剩余网络。H1：比较中间特征空间信息与激活/最终置信度，非语言读出；H2：早筛已获得候选，不扩大候选可达性、不预测新动作。与ES-Suite互补且同组，不构成独立共识；需对照熵、简单特征统计、固定池oracle与完整成本，跨任务/摄影质量未证。主系统比较在[Capture C5](task-conditioned-capture-selection.md)。
 
**HDR机器目标：** [NEF](../papers/official-cvpr2024-neural-exposure-fusion.md)输出多曝光任务特征，[task-oriented TM](../papers/arxiv-2608.30400.md)输出任务友好渲染。共同目标是检测效用，非摄影观感；两者按输入信息/训练/采集成本比较。task-oriented TM已是NeurIPS2025工作，2026arXiv晚上传不算新公开。详细系统保留[任务导向RAW ISP](task-oriented-raw-isp.md)。

**Q5直接传感前端（2026-12-07 backfill）：** [PhotonJEPA](../papers/arxiv-2612.04983.md) 以任务准确率评价非重建式光子表示，真实检测/跟踪标签由干净参考生成。模拟检测类别合并，任务与通量单独拟合probe。它支持重建PSNR不应是机器任务唯一目标，但不证明新IQA或Reward可靠，也不证明候选选择收益；详细比较及预算条件见[任务导向前端](task-oriented-raw-isp.md#相邻传感表征绕过强度重建2026-12-07-backfill)。

### 文档任务执行读出：当前读者定义Q5而不是静态像素分数（2026-12-19）
[Zero-Shot DIQA](../papers/arxiv-2612.27669.md) 输入单张手机文档，直接转录而非评分，读取前128 token置信尾部等。SmartDoc-QA 30文档，按6/24文档切分；人工文字GT不变，label为三独立现代OCR字符准确率中位。旧OCR为零的910图中67.8%新标签≥50%。同4B直接评级SRCC .446、连续期望 .399、全页转录置信 .775、四信号 .857（CI与单项重叠），长度 .681，控制长度后置信 .693。首行读出仅 .378，说明任务和读出均须设计。Q-Doc（2511.11410）是直接协议前序；不是所有IQA问题都应变成OCR。旧→新：静态标签与文字评分不足→读者/版本条件效用、白盒任务读出、按源分组；不变：置信并非真实正确性、非人类MOS、无动作价值/重拍实验。与Capture Map Q5/C5相关但此处无新采集策略。

## H1 评价可靠性与校准

### 视觉编码器内部传递与适配的非加性（2026-12-27 backfill）
[Quality Cue Transmission](../papers/arxiv-2612.39597.md)（12-23 v1提交，PROBE）补充H1中不同于语言read-out的故障位置。RALI是直接被审计模型；固定头下21个重叠四层更新的外部平均SRCC边际效应均随骨干上下文反转，KonIQ仅1个；非独立证据。权重插值.6→1外部.7745→.7549，源域.8957→.9174，故先检验简单插值、冻结中层ridge，再评估源域选层rank-8残差保护；Qwen relay对同预算LoRA增益依数据集，未证通用收益。旧判断→新判断：不仅检查信息有无与最终读出，还应检查骨干内部传递和联合更新的跨域交互。离线MOS和识别标签独立审计；在线NR单图→冻结/受限适配编码→质量标量。若用作Judge须固定候选池另测选择收益；不改变Q1/Q5/H2结论。与Lost in Read-out为互补故障位置，非方法继承。原文 https://arxiv.org/html/2612.39597v1；更广骨干、跨相机及端侧成本待核验。非新增通知。

评价失败来自视觉表征、读出、监督标签还是奖励可刷分？这是横向校准层，不是新的质量维度。

### 视觉表征与语言读出：Lost in Read-out

> 原记录：2026-11-19｜IQA 失败可能发生在最终读出，不是视觉感知：Lost in Read-out。

[Lost in Read-out（2026-11-17 v1，GO-E）](../papers/arxiv-2611.22564.md) 新增 **hidden quality representation → language read-out** 这条评价校准路线。旧地图以“是否看对质量 / 指令是否真的执行 / 可否学到稳定偏好”划分；新证据显示还须区分**中间表征是否有信息**与**语言回答是否正确读出**。

| 评价阶段 | 输入→机制→输出 | 失败/简单对照 |
|---|---|---|
| 冻结视觉表示 / 中间层线性探针 | 图像→各层 embeddings + MOS 拟合→预测质量 | 如果表征本身缺失质量，改读出无效 |
| **语言层 closed-form read-out 编辑** | 冻结 VLM 的特定 LLM 激活+MOS/多 prompt→编辑单 neuron→good-vs-poor 答案 | 必须对照同预算 linear head、适配 prompt；输出格式受限，可能有文字语义副作用 |
| 独立编辑事实审计 | 原图/编辑指令/候选→可控变化真值 | 单图主观质量分数不等于编辑完成 |
| 多候选人类 winner 与结构验证 | 固定候选池→人工/ROI 保真和 pairwise correctness | 准确输出单图 MOS 不证明排序可信或不幻觉 |

作者在五个 VLM 上通过 layer-wise probe 发现 quality 在视觉与后期语言状态中可读但回答不完全利用。例：KonIQ Qwen3.5-0.8B Spearman 0.642→0.800，为作者测试条件；其他模型/域收益不一致，部分反向。约百量级 MOS 标注足以校准部分信号，并非零监督。作者也报告 good/poor read-out 的情感文本语义副作用，yes/no 或 1-5 评分格式不继承效果。它和 Q-Align 训练式 IQA、EditJudge-Bench 指令事实、TrustUIQA metric hacking 是**不同指标合同的互补证据**，非方法继承或领域共识。

**新判断**：诊断“Judge 不会判断”时应先测 hidden representation probe 的容量上界，再决定是否改读出、增加标注、换模型；**保持**既有可达性/可发现性/可选择性分离，不以此推断所有修图 VLM 打分都可被单 neuron 修好。**系统**离线 MOS+heldout prompts→probe→closed-form calibration→跨域、人评及副作用；在线源图/候选→评分读出→独立保真证据→选择（Agent 控制非本文结果）。**行动**：暂不替换任何 Judge，等预算固定候选集比较 answer/probe/readout 与人工 winner/ROI 泄漏/跨场景稳定性。

### 可读、可迁移、可使用、可决策是四个不同层次：SightLine（2026-12-21 历史补核）

[SightLine](../papers/arxiv-2612.28565.md)（12-17 v1，12-20候选；PROBE/Counter-evidence）不是通用IQA新模型。受控图例中替代标签写入后被独立probe确认，但答案路径仍读取打印值；自然图像中仅有预测证据而无合法质量轴干预。Appendix F.3/Table27 四模型五任务的低通等级R² .76–.98，blur↔downscale 37/40迁移胜匹配像素probe；Gaussian noise跨算子失败。去除条件均值后逐样本任务损失最佳connector R²=.031、CI跨零。F.4等容量与视觉访问对照中自然路径latent verifier grounding AUROC差-.1011，BoN近似，typed repair无显著增量且效能不足。**修正判断：**先检查表征信息有无与读出，再用同源条件内任务真值审计是否能预测错误、可干预时做独立写入检查、最后做固定候选/预算控制；不可用等级或MOS相关性替代单样本任务可靠性。Lost in Read-out是MOS读出校准，DIQA是当前读者文字效用，此处是VQA错误；标签不同，不构成直接反驳。H2强基线：图像、问题、输出与概率特征相同，额外hidden states是否改善实际选优/修复；离线分组配对，在线独立校准，Agent动作价值仍未证。相邻[resolution escalation](https://arxiv.org/abs/2612.25938)仅摘要，待补错误与可修复性分离。无独立复现。原文 https://arxiv.org/html/2612.28565v1 。

### 监督标签可靠性：R²LR

> 原记录：2026-12-01｜标注噪声修复与证据获取是两条独立路径。

[R²LR](../papers/arxiv-2611.35658.md)（11-26 v1、11-30公告，GO-E）将自动标签分为信息通道和猜测通道，以人工锚点/EM区分可靠性和指令条件评分偏差。Dawid–Skene 1979是共同抽象的历史统计机制；EditReward 2025/ICLR26人工pair监督为原文明确引用的ranking loss前序。SpatialReward/PreserveReward/CheckDistill补充空间证据或结构监督，不解决同一全部问题。
| 路线 | 主要控制 | 对应缺口 |
|---|---|---|
| EditReward | 人工偏好对直接训练 | 人力成本与覆盖 |
| CheckDistill / PreserveReward | 清单/局部全局教师蒸馏 | 评分时可见证据和授权保持 |
| R²LR | 20k人工锚点+300k自动评分，EM修复/有选择重标，250k pair训练8B | 标签偏差与猜测；无法恢复不可见事实 |
同骨干Table2 tie-aware mean .544→.585(EM)→.587(无ICL)→.594(完整)，all-four .213，strict non-tie .772；普通two-shot反而降低8B strict .131→.061。新的判断：先校准训练标签，再决定是否改Judge视觉结构；不能将confidence当普适正确概率。离线监督修复→单次四维reward→可选下游RL；在线固定候选评分→独立硬失败验收。AutoRef修订可达性仍需固定池/预算实验。Backlog：等人工预算直接训练、单调校准及简单过滤，跨任务/多参考数量、人工评委一致性；20人各10案例研究非独立复现。原文 https://arxiv.org/html/2611.35658v1；前序 https://doi.org/10.2307/2346806 、https://arxiv.org/abs/2509.26346 、https://arxiv.org/abs/2602.07458 。

### 跨来源偏好与奖励可刷分：TrustUIQA

> 原记录：2026-11-17｜评价目标的第三条必要审计（跨专题 Bridge）。

[TrustUIQA 水下增强 NR-IQA 审计](low-light-iqa-and-gt-validity.md#2026-11-17trustuiqa跨来源主观偏好与评价器的可刷分性new) 在已知编辑正确性的 [EditJudge-Bench](../papers/arxiv-2611.12524.md) 之外补充 **同场景人类 winner 的跨来源一致性与 metric hacking**。它表明：可控编辑指令是否达成、用户偏好哪张、候选纹理是否真实，是三种不同验收合同。73 个 metric 配置在五个人类参照中的最佳 worst-source κ 0.23，为水下域作者证据，非通用图像真理。新结果落在 T04 的**测量误差与奖励优化风险**路线，不意味着应直接换用一个新评委，也不影响执行器可达性。旧视频 artifact-as-rubric 路线和其成本判断不变。

### 2026-12-14｜Q3/H1：选择性恢复的请求反事实审计（交叉）
[Blind One-to-Any](../papers/arxiv-2612.17964.md) 的 IER 是执行器受控审计而非泛用IQ A/独立Reward。信息依据：源图与请求bit；离线合成部分恢复GT（FR）和存在/缺失/空请求条件；输出聚合请求遵循率及PSNR。三任务1dB IER0.848（no-exposure0.383），五任务partial0.401；空请求并非严格无改动。用于验证授权目标/保持非目标，不证明候选选择收益。主路线见[统一恢复](universal-restoration-degradation-routing.md)。

### 多实例泄漏与全图伪影必须分别验收（2026-12-18，H1/Q3/Q2）
[MIRAGE v2](../papers/arxiv-2604.05180.md) 主贡献是执行，IQA Map仅交叉收录实际新增审计：源图、指令、候选及GT目标mask用于自动评价；离线12人盲评额外记录跨实例泄漏和图像级伪影。v2 Table5三骨干人工执行70.8→93.1%、泄漏24.9→5.6%，但Qwen major artifacts 6.2→16.7%；§5.5自动PQ与人工伪影rho=-.012，pairwise agreement39.6%，而执行rho=.552/AUROC=.874。同一评测中各维度可靠性不同；不能以综合偏好或目标执行成功替代画质验收。属性：Q3/H1主交叉、Q2；FR/RR源图和mask+请求条件的自动评分，人审不依赖唯一目标图；输出实例/整图及pairwise，诊断性benchmark非新Reward训练。与ReSwap授权反事实、MorEdit端点联合成功互补，不是相同试验或独立重复。行动：保留独立伪影验收，新增跨实例泄漏审计；没有固定候选池的选优收益证据。原文 https://arxiv.org/html/2604.05180v2。

### 等时延编辑加速的评价反例（2026-12-26，H1/Q3/Q1）
[EditPace](../papers/arxiv-2612.39266.md)将 edit judge、full-step output 一致性、源图保护与真实延迟分离；两种自动Judge漏掉个别明显失败，full-step PSNR只是参考模型复现（非场景真值）。主[推理缓存与预测](diffusion-inference-caching-forecasting.md)。候选同seed同wall-time，并单报保护区域色差、指令达成和人工评价，不将总体等效理解为逐图等效。

## H2 评价使用与候选控制

### 2027-01-02｜区域诊断与参考修订的行动审计
AccIQA Table17 固定受控GoPro局部退化150例，输入34.37、全图33.39、随机ROI34.38、预测类型+区域37.41、GT39.71 dB；预测指导120/150改善，尚非真实复合退化或固定候选池选优证据。SparkVSR++（[主综述](high-resolution-restoration-generation-editing.md)）将人评校准的NR critic用于补锚和回滚；同9锚感知提高但warp变差，17→10.3保留锚同时传播帧297→980，不称等预算收益。系统接口更新：输出类型+ROI供可控工具；另行估计动作收益和独立验收，记录候选生成、诊断、重跑成本。最小测试固定工具/预算，比较确定性ROI和学习诊断，测真实缺陷召回、保护区变化、选择遗憾；不默认增加Agent复杂度。
何时判断、是否继续生成、是否接受输出？这是评价信号的使用层，不等于评价本身。

### 生成过程早期筛选：LiveSeed

> 原记录：2026-12-03｜把候选判断提前到去噪过程（LiveSeed；首次公开边界待定，backfill）。

[LiveSeed](../papers/arxiv-2612.00114.md)（PROBE，T04主/T06,X01；Bridge + Boundary refinement）把选择位置由最终RGB移到生成内部。历史前序[ABSS](https://arxiv.org/abs/2605.19532)（2026-05-19，原始摘要）已用核心词cross-attention筛seed；LiveSeed改用self/joint attention entropy与同prompt候选池校准。与Lost in Read-out共享“已有表示中读出信号”抽象，不是继承；AutoRef等完整候选验收仍必要。

| 路线 | 可用证据与动作 | 成本/风险 |
|---|---|---|
| 完整生成后Judge | 源图/指令/候选RGB→验收 | 成本高但可以检查局部事实 |
| ABSS早退 | prompt核心token注意力→筛seed | 需词提取；非保真判断 |
| LiveSeed | early self/joint attention entropy→同prompt排序→剪枝 | 各backbone离线校准，不需线上外部judge；计数/细属性失效 |
| 级联（设计假设） | 早退筛结构失败→幸存完整输出→独立事实Judge | 必须测好候选误剪，不能假定省算即提升质量 |

原文§4.1：同seed 54个held-out单元42个超ABSS（8显著）；§4.3 N=10人评偏好+0.12 z（CI .03–.21），首选12.4% vs random10%。§5明确反例：等预算生成2张完整图再用PickScore，未见指标全部持平或优于本法；无softmax SANA不适用，四步Turbo收益有限。**旧→新**：评价器不一定等到完整图像；但早期结构分数不能替代事实、属性、身份或保真检查。选择性≠可达性，缩减候选完成数也可能降低可发现性。离线同prompt全池+偏好拟合；在线候选并行部分去噪→剪枝→完成；Agent可选用作预算路由，最终独立验收。最小实验同seed/墙钟固定真IR候选全集，测试好候选误剪率、硬失败召回率和同预算完整两图+Judge对照。不改变现有评价或执行方案。v1原文 https://arxiv.org/html/2612.00114v1 ；官方repo有11-18/21历史提交，未确认当时是否公开，因此本次不把它当确定新作推送。

**HDR候选控制边界（2026-12-06）：** 上述质量/偏好模型主要证明评分相关性或再现损失用途，尚未证明在固定候选预算下的选择遗憾、拒绝收益或曝光动作价值。HDRAgent等控制研究需另测同工具best-of-N与完整调用成本。先分可达性、可发现性、可选择性，不因新增HDR评分器而认定当前瓶颈在Judge。

### H2 增量：验收应决定回退接口而非只输出排序
MorEdit中定位、mask、执行三类失败分别触发ReGround/ReMask/ReEdit，确定性controller掌握提交。评价正确性、搜索发现率、执行可达性仍须分离；同执行器同候选预算下与简单best-of-K比较是必要验证。

### H2 历史补核：质量反馈与跨任务技能更新（2026-12-13）
[GoLoIR](../papers/arxiv-2612.16716.md) 不是新IQA指标，作为控制应用边界证据：在线局部及整图NR-Q参与路径/融合顺序选优，并用匹配比较的质量增益更新技能。离线/审计：MiO100配对FR、FoundIR/43张RealMixDeg NR，无独立真实标签证明局部保护或跨任务更新可靠性。演化开关同时打开路径搜索（Table7 +0.64dB），不能用同一反馈选择和更新后再宣称学习增量；独立留出、同候选预算、旧任务回归为必要对照。[主专题](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)。H2交叉连接，不新增Q2指标路线。

### H2｜缺陷空间证据如何进入训练更新（2026-12-15）
[Critique-to-Credit](../papers/arxiv-2612.18134.md) 连接Q3/Q2与H1：评价器指出局部问题，执行器仍需决定哪些latent位置承担训练惩罚。与SpatialReward（显式空间推理/全局评分）、SpatialFlow-GRPO（区域监督、区域advantage）、RC-GRPO（区域探索）是有原文引用的竞争/互补机制，不是首次空间credit。C2C通过源图+候选+指令的缺陷描述token attention热图、只对负优势样本做零均值校正，保留全局目标，省去密集标签/外部定位器。
| 路线 | 空间依据 | 输出/作用 | 成立条件 |
|---|---|---|---|
| SpatialReward | 预测目标框及源输出比较 | 图像级reward | 授权/定位正确 |
| SpatialFlow-GRPO | 有监督区域评价 | 区域advantage→latent | 区域标签与作用对应 |
| RC-GRPO | 编辑mask与区域噪声 | 限制探索 | 目标区域可预定义 |
| C2C | 缺陷token对两张图attention | patch负credit | 注意力确实定位缺陷；空间credit与动作因果相关性待验 |
作者表1同骨干Flow-GRPO→C2C ImgEdit FLUX 4.01→4.05、Qwen4.37→4.38；表2中文两骨干均下降，Qwen EN也下降；表3固定ρ0/0.25/0.5/1为4.37/4.33/4.35/4.28，后40%启用0.5为4.38；反序Gemini pairwise多数平局（66.2–76.9%）。不是人评。**旧→新**：空间定位可能提供低标注训练信号，但更强局部惩罚可能恶化整体编辑；须独立审计定位、授权、训练收益。注意力不等于因果归因，未有密集定位GT及同预算随机/显式框/oracle对比。PROBE，不替换judge或现有Agent。在线候选选择与训练credit不同；部署时不需要训练judge。最小判别：固定候选、评分与预算，比随机热图、框、attention和人工oracle，分别测定位正确率、独立人评及训练结果。训练额外成本待核验。
- [SpatialReward](https://arxiv.org/abs/2602.07458) · [SpatialFlow-GRPO](https://arxiv.org/abs/2606.26872) · [RC-GRPO-Editing](https://arxiv.org/abs/2604.09386) · [C2C v1](https://arxiv.org/html/2612.18134v1)

### 2026-12-23｜H2：选择收益不能由过滤precision替代
Agentic Verification的同池32候选专项PICA保留收益不等于通用编辑收益；K16对随机人评胜率约.52。区分可达/发现/选择；离线筛数据、在线排序与RL奖励三种用途各自验收。全部候选失败时输出最高分仍不代表合同通过。固定候选、预算、人工授权真值，比较直接VLM/固定工具/任务合同；报告选择regret、合法全局调色误拒及成本。
[AutoRef v2](../papers/arxiv-2609.35530.md)跨评价器复评为H1支持：GPT-5与Gemini整体分数改善，但DINO人物/HPSv3无可靠改善；不是独立人评复现，具体目标仍分账。

### 2027-01-01｜H2：把后续质量收益蒸馏为动作/停止概率
[RestoreJev](../papers/arxiv-2612.49100.md) 主[AgenticIR综述](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)。在线仅当前图+目标（无GT、无独立候选Judge），离线paired clean GT与FR/NR混合目标评估有限树，学习下一动作的最佳分支收益；输出24项概率非校准画质分数。固定工具的单步→多步监督21.42 vs 20.92dB；同一测试集停止阈值回放低于输入比例12.8→7.6%，并非独立阈值验证。H2可发现性改善不代表可达性提升；没有独立选优/验收，低置信风险仍需测试。旧判断质量判断≠动作效用；增加证据：离线未来效用可监督在线策略，勿将NR好看称真实保真。适用固定工具与训练域；未知退化/工具增删/真实无GT留出待核。

## 完整方案

**2026-12-31 接口增量（综合设计）**：不完整用户目标→必要澄清→固定目标/授权合同→独立执行与验收。未知目标不得作为确定性Reward；已有目标下布局匹配、漏检/重复、源内容保真和审美分别验收，不把匹配子集误差当总体成功。真实用户同预算实验待验。

**2026-12-30 接口增量（综合设计，非已验证联合系统）**：离线：显式目标/受控参数→构造正负对→程序与视觉独立审计→训练偏好及理由；在线：原始候选与目标→初判→按疑问获取匹配局部或变换视图→原始+补充证据复判；Agent仅决定检查/预算/回退，固定池独立审计最终regret。Q2相对感知与Q3授权目标不可合成一个未校准分数；Q1真实保真另需源测量。强简单基线分别为同位固定crop与同规模人工/规则标签。保持原执行器，未证好候选可达性改善。
**离线数据/训练**：真实视频候选+人类偏好/MOS+多来源伪影标注 → 筛选/验证证据 → SFT artifact list → reward GRPO → held-out split上的伪影recall、pairwise winner、排序和鲁棒性。
**在线**：视频/原始prompt → artifact list→score→候选选择或提示修正；可训练生成器，但论文图像/视频推理与训练费用需分别统计。
**Agent层（假设）**：原始用户目标→固定K候选→artifact judgement与物理检查→拒绝/选择/回原图重做，不是原论文在手机影像中已验证的闭环。


### 跨类别系统接口（综合建议）
- 离线：分别定义 A/B/C 真值与评价协议，D 层校准并进行跨域、假纹理、顺序偏差和奖励优化压力测试。
- 在线：按任务选择 A/B/C 指标，不默认加权成总分；硬事实失败先拒绝，再在合格候选中比较偏好。无HQ不直接使用配对指标。
- Agent：E 层在固定预算下选优、早退或重试；独立测可达性、可发现性、可选择性与完整成本。

**新增验收接口（ReSwap）**：在控制层区分目标达成与未授权改动，先以固定输出/交换请求检查评价器是否真的利用授权；不能用更高相关性直接证明更安全的RL或更强的执行器。LOB-SR 的宽视场上下文不是独立HR真值，Q1事实细节与Q2感知分应分开，参见[高分辨率恢复](high-resolution-restoration-generation-editing.md)。

### 2026-12-19 接口补充
对语义/情感编辑：先对授权及场景完整性建立非补偿约束，再对目标变化和偏好排序；软乘法只是一种已测试实现，不代替细粒度验收。对机器任务：明确 reader/version、参考文字和任务执行信号；评分、真实正确性、动作效用分别审计。固定候选池与等预算的决策增益待验证。对HazeCDG的FR/NR反例见[主卡](../papers/arxiv-2612.28660.md)，不将其作为独立IQA方法。

## 决策与缺口
目前作为奖励证据表示的**PROBE**，不直接更换照片IQA或手机真实RAW评价方案。若最小测试：**固定同一候选池、标注预算、模型和调用预算**，比较“直接scalar”“free-form reasoning”“artifact rubric”的人类winner准确率及互相矛盾的故障检测，并核验是否提升实际任务/真实性而不仅是模型自身打分。
缺口：公开伪影标注的第三方一致性、不同tie阈值统一重估、生成视频→真实camera video跨域、真实物理GT下的内容保持、优化后的reward hacking；与其他归档结论同源的证据不视为独立共识。


## 数据与评价协议
配对GT及设备色亮标定参见[CloserFace专项记录](../papers/arxiv-2612.04102.md)与[成像数据合成](imaging-training-data-synthesis.md)。区分物理真值、任务校准HQ、人工MOS/偏好、可控反事实标签和教师伪标签；评价待测属性不能被预先标定消除。协议按目标维护，不新增重复正文。

## 维护规则
每轮 Paper Watch 遇到与评价、Reward、GT有效性、偏好、任务效用或候选控制直接相关的合格新论文/实质更新/反证，先读取本Map及相关canonical survey，再按Q1–Q5/H1–H2定位；注明主目标和交叉链接、推理信息与离线监督、机制、输出粒度、用途、证据与边界。更新对应类别的竞争路线、比较表、判断、系统接口或反例，不按日期追加论文堆；仅支持旧判断则追加证据并注明条件。保留唯一canonical card/主survey，跨主题链接，不将全部图像论文强塞进Map。新机制确实无法归类时先说明分类缺口。遵循ARCHIVE_PROTOCOL与Paper Watch v3.2，使用当前SHA写入后读回；失败记pending，不改变原通知门槛或全主题覆盖。

### 变更记录
- 2026-12-31：Q3/H1/H2交叉链接ClarA目标获取与PreciseGen空间验收，分离目标缺失、执行与自动检测误差；主专题各自维护。
- 2026-12-30：新增Pair-IQA的相对感知按需取证与Code2Pref可执行偏好构造；补Q2/Q3/H1/H2属性、竞争条件、成本及完整接口；主技术卡各一，非独立复现。
- 2026-12-15：H2加入C2C空间负credit与固定权重反证；属性索引加入信息依据与无密集GT边界。
- 2026-12-10：Q1/H1新增校准光谱渲染与强WB基线反例，补属性索引和离线真值/在线信息区分。
- 2026-12-06：HDR历史调研补齐Q1/Q2/Q4/Q5及H1/H2接口；推理信息与离线真值分列，显示条件主survey保留技术综合，非新增论文通知。
- 2026-12-06：PercepT 已有卡片正文补核，Q5/H1/H2 与属性索引补入；保留PROBE，非新通知。
- 2026-12-05：Q3 RulerBench相对尺寸测量与成功率/测量误差分离；Q5 4Sight RGB预增强的真实任务反例。均复用主专题与canonical卡片。
- 2026-12-04 v0.4：A–E分类重排。
- 2026-12-04 v0.5：Q1–Q5评价目标主轴，H1/H2横向层，增加多轴属性索引和Paper Watch维护规则；原九个证据小节保留，Q1/Q4/Q5当前以跨专题入口为主，非完整文献覆盖；未重新核验原文。

### 2026-12-11 变更
新增DIGS Q2/H1及属性索引；原有光谱条目保留。

## References

- AccIQA: https://arxiv.org/html/2612.49799v1 ; DepictQA-Wild: https://arxiv.org/abs/2405.18842 ; Q-Ground: https://arxiv.org/abs/2407.17035 ; SparkVSR++: https://arxiv.org/html/2612.49794v1 (2027-01-02 selected sections).
- [ClarA](https://arxiv.org/html/2612.46362v1) · [PreciseGen](https://arxiv.org/html/2612.47191v1)
- [Pair-IQA v1](https://arxiv.org/html/2612.44806v1) · [A-FINE](https://arxiv.org/abs/2503.11221) · [Tool-IQA](https://arxiv.org/abs/2606.16082) · [Zoom-IQA](https://ethanliang99.github.io/ZOOMIQA-Projectpage/)
- [Code2Pref v1](https://arxiv.org/html/2612.45136v1) · [Auto-Rubric as Reward](https://openenvision.github.io/AutoRubric-as-Reward/)

- [SightLine v1（历史补核）](https://arxiv.org/abs/2612.28565)
- [ArtiVidRM v1](https://arxiv.org/html/2611.07301v1)
- [VideoScore (2024)](https://arxiv.org/abs/2406.15252)
- [NightIQA + CIE/GT 既有综合](low-light-iqa-and-gt-validity.md)
- [CameraPaper AgenticIR已有survey](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)

