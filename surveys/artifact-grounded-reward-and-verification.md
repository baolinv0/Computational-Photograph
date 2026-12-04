# 基于可观察伪影的 Reward 与候选验证：解释能否帮助选对？

版本 v0.4｜2026-12-04｜主主题 T04，连接 T06/T05/X01｜按稳定问题重组，非新增研究证据。

目录：[稳定问题](#稳定问题) · [路线地图](#路线地图) · [A 感知质量](#a-感知质量与偏好建模) · [B 专项伪影](#b-专项伪影检测与物理保真) · [C 编辑事实](#c-编辑事实正确性与授权保持) · [D 评价校准](#d-评价器可靠性与训练校准) · [E 候选控制](#e-候选选择与生成过程控制) · [完整方案](#完整方案) · [决策与缺口](#决策与缺口) · [维护规则](#维护规则) · [References](#references)

## 稳定问题
当图像/视频候选同时存在运动伪影、结构扭曲、时序闪烁、主观美感和指令完成度差异时，是直接输出一个scalar，还是把**可见事实错误**先写成可校验列表，再判断候选谁更好？伪影发现的准确性、偏好排序的可靠性、作为训练奖励后的优化安全性应分开评价。

记忆锚点：**会列出缺陷不等于能选对；能选对现有候选不等于能提升执行器可达性。**

## 路线地图

分类依据是评价合同与系统角色，而非发表日期或模型架构。A–C 是评价目标，D 是横向可靠性层，E 是下游决策层；同一论文可以交叉连接，但详细证据只放一个主类别。

| 类别 | 输入 → 输出 | 代表工作 | 核心边界 |
|---|---|---|---|
| [A 感知质量与偏好](#a-感知质量与偏好建模) | 单图/视频或参考三元组 → MOS、距离或偏好概率 | VideoScore、VideoAlign、Observer Model | 喜好不等于真实 |
| [B 专项伪影与保真](#b-专项伪影检测与物理保真) | 图像/视频及可选HQ、ROI → 缺陷位置、程度、清单 | CloserFace RCD、VGIQA、ArtiVidRM | 检出缺陷不等于可靠排序 |
| [C 编辑事实与授权保持](#c-编辑事实正确性与授权保持) | 源图+指令+候选 → 目标达成、非目标变化 | EditJudge-Bench、PreserveReward、CheckDistill | 指令正确不等于审美最优 |
| [D 评价器校准](#d-评价器可靠性与训练校准) | 表征/标签/反例 → 读出、监督或可靠性校准 | Lost in Read-out、R²LR、TrustUIQA、EditJudgeBias | 校准不能恢复不可见证据 |
| [E 候选控制](#e-候选选择与生成过程控制) | 候选池/中间轨迹+评价信号 → 早退、选优、拒绝或重试 | LiveSeed、ABSS、独立Judge | 选择性不能替代可达性 |

```mermaid
flowchart TD
    I["源图 / 候选 / 指令 / 可选HQ"] --> A["A 感知质量与偏好"]
    I --> B["B 专项伪影与物理保真"]
    I --> C["C 编辑事实与授权保持"]
    D["D 评价可靠性：读出 / 标签 / 偏差 / 压力测试"] -.-> A
    D -.-> B
    D -.-> C
    A --> E["E 决策：接受 / 拒绝 / 选优 / 重试"]
    B --> E
    C --> E
    E --> F["执行器与预算控制"]
```

图为综合设计视图，不是已验证的统一系统。

### 原始路线与机制对照
| 路线 | 输入、表示、监督 | 可以回答与典型失效 |
|---|---|---|
| 单分数视频IQA/Reward | 视频或视频+prompt→scalar；MOS/偏好/训练 | 快速排序，但质量轴混合、不可定位；VideoScore / VideoAlign |
| 自由语言推理的评分器 | 影片→自然语言理由→分数 | 可能解释但理由不一定与误差有因果关系；VisionReward / VideoScore2 |
| **结构化artifact-as-rubric + reward联合优化** | 视频对→伪影列表→分数/偏好；SFT + artifact recall/length + preference GRPO | [ArtiVidRM](../papers/arxiv-2611.07301.md)，可输出纠错描述；漏检/误检、同源LLM标注和reward hacking |
| **可控反事实编辑真值审计** | 源图+已知操作参数/负例→instruction-correctness；[EditJudge-Bench](../papers/arxiv-2611.12524.md) | 操作是否真正完成；合成二元 GT 非真人偏好 | 
| 物理/ROI/事实保持的外部验证 | 源图和候选+颜色/边界/时序/结构观测→多维证据 | 对真实成像保真必要，不可无条件压缩为一个偏好分数 |
| 原图重试+独立Judge | 原始任务+候选池→接受、回滚、停 | 能提高选择性，无法在候选池完全失败时创造成功 |


## A 感知质量与偏好建模
图像看起来有多好，或者人更喜欢哪张？参考距离、MOS与pairwise偏好是不同测量合同。

### 参考三元组感知比较：Observer Model

> 原记录：评价路线边界：感知子空间与候选决策（2026-11-30 历史补齐）。

[Multidimensional Observer Model](../papers/arxiv-2609.38487.md)（9-29 v1、11-25 v2、10-01 已覆盖）是**参考三元组感知比较**的路线，不是指令事实验收。其冻结 CORnet-S → 学习均值/协方差 → 随机采样距离 → 选择概率，与直接标量、结构化 rubric、物理事实检测互补。作者同编码器拟合 BAPPS/PieAPP/NIGHTS 的饱和维数分别 3/9/96；v2 Appendix D 新增 Deep-Ranking 为 96，IT 单层 accuracy .821，与 NIGHTS 一致的趋势，但仍为同作者拟合证据。v2 §6 限定协方差为模型噪声，不是直接的人类不确定性。对比 LPIPS/PieAPP 的参考距离、DreamSim 的语义距离、Bradley–Terry 的偏好概率；主表 NIGHTS 上 DreamSim .957 高于 observer .859。强简单对照应同 encoder/标注预算下固定距离、BT 与 observer；未独立重核这些前序全文。

**方案区别**：离线三元组人类选择拟合感知比较器；在线有真实参考时比较两候选，输出选择概率。Agent 还需独立验收指令、源事实保持以及候选可达性；无真实参考时不能直接套用本模型。既有 Judge 与多维验证合同不变，不将协方差当拒绝置信度。Supporting evidence，非新论文或实质改判。

## B 专项伪影检测与物理保真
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

## C 编辑事实正确性与授权保持
是否完成目标操作，且未修改不该修改的区域？与审美偏好分离。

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

## D 评价器可靠性与训练校准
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

## E 候选选择与生成过程控制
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

## 完整方案
**离线数据/训练**：真实视频候选+人类偏好/MOS+多来源伪影标注 → 筛选/验证证据 → SFT artifact list → reward GRPO → held-out split上的伪影recall、pairwise winner、排序和鲁棒性。
**在线**：视频/原始prompt → artifact list→score→候选选择或提示修正；可训练生成器，但论文图像/视频推理与训练费用需分别统计。
**Agent层（假设）**：原始用户目标→固定K候选→artifact judgement与物理检查→拒绝/选择/回原图重做，不是原论文在手机影像中已验证的闭环。


### 跨类别系统接口（综合建议）
- 离线：分别定义 A/B/C 真值与评价协议，D 层校准并进行跨域、假纹理、顺序偏差和奖励优化压力测试。
- 在线：按任务选择 A/B/C 指标，不默认加权成总分；硬事实失败先拒绝，再在合格候选中比较偏好。无HQ不直接使用配对指标。
- Agent：E 层在固定预算下选优、早退或重试；独立测可达性、可发现性、可选择性与完整成本。

## 决策与缺口
目前作为奖励证据表示的**PROBE**，不直接更换照片IQA或手机真实RAW评价方案。若最小测试：**固定同一候选池、标注预算、模型和调用预算**，比较“直接scalar”“free-form reasoning”“artifact rubric”的人类winner准确率及互相矛盾的故障检测，并核验是否提升实际任务/真实性而不仅是模型自身打分。
缺口：公开伪影标注的第三方一致性、不同tie阈值统一重估、生成视频→真实camera video跨域、真实物理GT下的内容保持、优化后的reward hacking；与其他归档结论同源的证据不视为独立共识。


## 维护规则
- 后续论文插入对应 A–E 类别，更新该类问题、竞争路线、证据及边界；日期只用于来源和变更记录，不再新增日期型一级章节。
- 保留单篇 canonical card，交叉类别只链接，不复制正文；新方向先检查是否为现有评价合同或横向机制。
- 本次为结构重排，保留原有技术段落、实验数值和证据限制，未重新核验原论文，不改变裁决或通知状态。

### 变更记录
- 2026-12-04 v0.4：按 A–E 重组原有全部证据，新增分类导航、系统关系图和维护规则；非新研究通知。

## References
- [ArtiVidRM v1](https://arxiv.org/html/2611.07301v1)
- [VideoScore (2024)](https://arxiv.org/abs/2406.15252)
- [NightIQA + CIE/GT 既有综合](low-light-iqa-and-gt-validity.md)
- [CameraPaper AgenticIR已有survey](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)
