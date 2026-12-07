# 任务条件化采集：可达上限、选择效用与采集成本
主 T01，关联 T04/T06/T05/X01。2026-12-04 初始化；这是机器视觉任务驱动采集分支，不替代摄影 HDR 采集—重建专题。
## 问题边界与路线
| 路线 | 控制及目标 | 代表证据 / 边界 |
|---|---|---|
| 传统 AE | 当前亮度统计→曝光/增益 | 简单强基线，不以机器视觉任务分数为直接目标 |
| 任务驱动联合学习 | 采集、ISP 或后端任务损失 | Onzon CVPR21，历史原摘要核验；训练域和后端依赖 |
| 在线候选探索 | 采集网格、预测置信度、统计量→选帧 | Lens ICLR25，历史原摘要核验；重复采集与模型执行有成本 |
| 匹配采集审计 | 固定场景、多设置、同任务标签→oracle ceiling 与 selector regret | [ES-Suite](../papers/arxiv-2612.03112.md)，同作者 ImageNet-ES CVPR24 延伸；新多任务标注、实景及成本证据，非新控制算法 |
摄影 HDR 的采集目标不同，复用 [CameraPaper 的采集—最终画质协同](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/capture-3a/capture-quality-co-design.md)；已有后端选择性恢复见 [selective-task-aware-restoration](selective-task-aware-restoration.md)，不重复正文。
## 证据与判断
ES-Suite v1: 66 模型六任务；36 个实景、15950 次采集；控制重拍数据的 220 万关联并非独立场景。定位/grounding 上，置信度预测当前正确性较强，但平均采集选择未胜像素熵；不同模型、任务的最优采集不完全共享。GT oracle 只表示候选可达上限。五场景 K=27 Jetson 实测相对 AE：Lens+YOLO11m 1.4x 时延/1.5x 能耗，Lens+MaskDINO 7.7x/10.8x。不能直接外推手机或主观影像目标。作者实测而非独立复现。同组延续不是独立共识。
旧判断：任务反馈可能改善采集。新判断：当前预测可靠性不等于下一动作的边际效用；必须把 selector regret、跨任务迁移与总成本分离。仍不变：观测物理约束及任务目标定义先于控制器。
## 完整方案回忆
离线：同场景受控曝光/增益/光圈网格+任务GT+元数据→固定执行器逐候选评价→oracle诊断/训练或校准策略→独立场景与设备检验。在线：预览与传感器状态→可执行候选及有限采集预算→轻量统计或任务效用预测→一次/多次采集→冻结后端→输出与反馈。Agent 可选的决策层负责停机和预算，不是此论文验证的实现。目标为机器任务表现，不是主观摄影偏好。对照 AE、等预算熵和置信度、oracle；记录真实采集+控制+推理延迟和能耗。失败边界：动态场景、跨相机、跨任务/模型及相机实际生效时延。
## 下一步与覆盖缺口
最小判别：固定候选池和预算、同一后端，比较 AE/entropy/confidence/oracle 并测每任务 regret；不自动扩张 AE–TM 或 3A 方案。Lens 和 Onzon 当前仅摘要级，后续补全文、控制变量公平性；ImageNet-ES、Lens、ES-Suite 同组，需独立研究、真实移动端和动态场景验证。PercepT 已补核原文正文，详见 C5；附录跨任务证据及真实部署待核。
## 研究趋势与竞争路线（2026-12-04 专项更新）
这是问题演进而非单线技术继承。传统AE、任务驱动训练、在线适配、多曝光特征融合均可并行存在；ES-Suite是审计而非控制算法。

```mermaid
flowchart TD
 A[传统AE：人工定义图像属性] --> B[任务驱动AE：离线学习采集策略]
 A --> C[Lens：冻结模型的在线采集选择]
 B --> D[多曝光任务特征融合：改变后端表示]
 C --> E[ES-Suite：选择效用、上限、迁移与成本审计]
 C --> F[PercepT：改进模型相关评分]
 E -. 未验证研究假设 .-> G[动作条件化效用预测与有限预算控制]
 F -. 评分仍需决策验证 .-> E
```

| 路线/历史锚点 | 输入与动作 | 目标/监督 | 在线执行 | 关键限制 |
|---|---|---|---|---|
| 传统AE | 预览统计、ROI、曝光/增益 | 亮度、饱和、运动及噪声约束等人工规则 | 闭环控制 | 代理目标与具体后端任务不一致；不可将成熟AE简化为纯均值 |
| [Neural AE CVPR21](https://light.princeton.edu/publication/neural_auto_exposure/) | 多尺度直方图+共享检测语义特征→下一帧曝光/增益 | HDR模拟LDR传感器、可微ISP、检测损失 | 学习策略预测动作 | 模拟到真实及后端耦合；作者原型不等于手机部署 |
| [Neural Exposure Fusion CVPR24](https://openaccess.thecvf.com/content/CVPR2024/html/Onzon_Neural_Exposure_Fusion_for_High-Dynamic_Range_Object_Detection_CVPR_2024_paper.html) | 多曝光观测→局部cross-attention融合特征 | 检测损失 | 在特征域融合而非先压缩成显示RGB | 属于多观测利用路线，不是单曝光AE策略；采集/带宽成本不同 |
| [ImageNet-ES CVPR24](https://openaccess.thecvf.com/content/CVPR2024/html/Baek_Unexplored_Faces_of_Robustness_and_Out-of-Distribution_Covariate_Shifts_in_Environment_CVPR_2024_paper.html) | 环境/传感器受控重拍 | 识别鲁棒性审计 | 数据与评测 | Lens/ES-Suite同组前序，非独立复现 |
| [Lens ICLR25](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ec14daa5c50745f83fb27f685f8dfc22-Abstract-Conference.html) | 冻结视觉模型、真实候选采集 | VisiT无标签置信度评分 | 在线自适应搜索 | 重复采集、评分有效性、场景变化 |
| [ES-Suite 2026](../papers/arxiv-2612.03112.md) | 同场景不同设置、多个模型与任务标签 | 实际任务性能与GT辅助oracle | 有限预算测量与选优审计 | 固定焦距/对焦；非联合3A或主观摄影评价 |
| [PercepT 2026](../papers/arxiv-2612.03111.md)（PROBE） | 冻结分类器中间特征、低通残差 | 干净源图标定的空间平坦性与温度校准 | 已采候选早筛/全评分 | 正文已核；跨任务效用、动态采集及端侧总成本待证 |

### 判断与趋势
1. 目标从人定义的亮度属性扩展到后端任务效用，但不是所有摄影任务都应改为机器视觉指标。
2. 优化位置分为采集策略、后端多曝光特征融合、在线输入适配；它们可互补，不能以不同硬件/观测预算的数字直接排名。
3. 评分从最终置信度向中间特征诊断扩展；预测正确性与采集动作排序是不同目标。ES-Suite的反证只在其协议下成立，PercepT并非已经解决多任务选择。
4. 研究正在显式衡量候选可达上限、选择遗憾与系统成本。这是上述文献的综合方向，非全领域共识；Onzon系列与Baek系列内部均有同源延续，独立近年研究覆盖待补。

### 完整方案与下一步（综合推断，不是已验证系统）
- 状态 s：当前/历史预览、传感器状态、任务条件；动作 a：曝光时间/增益/光圈等设备允许设置。
- 离线：同场景受控采集网格→同标签任务评价→估计oracle及任务冲突→可选学习动作条件化效用 Q(s,a,tau)。训练与独立验证按场景划分，避免同场景泄漏。
- 在线：状态→候选可执行动作→轻量统计或预测效用减成本→采集→后端→反馈；可选Agent处理预算、停止与回退。不要把离线oracle当可执行策略。
- 评价：固定场景、同候选与预算比较AE、像素熵、模型评分及动作价值预测；报告oracle ceiling、selector regret、任务收益、真实采集/切换/推理成本。AE基线也需计入自己的采集成本。
- 联合3A迁移假设：先固定场景及可行设置，改变AE观察AWB/AF性能曲线，区分同帧软件增益与下一帧物理观测；独立最优与联合最优在同可行域/同目标下比较。只有可达收益和可发现性缺口明确，才引入共享feature、显式动作依赖或时序模型。ES-Suite没有验证这些机制，不作为现有3A方案状态。
- 最小判别：同一候选池/后端/预算比较统计与任务评分；若接近oracle不增加模型，若差距大再区分观测不足、评分失准、搜索不足或目标冲突。

核验回执：本次读取Neural AE官方摘要及正文索引（§4/Fig.3）、Lens ICLR官方摘要、Neural Exposure Fusion CVPR24官方摘要、ES-Suite/PercepT公开摘要镜像；ES-Suite HTML访问失败，原卡片的既有选段/表格核验不撤销也不扩展。尚未逐篇全面核验全文、独立复现或穷尽近两年竞争路线。历史补齐非新论文通知。

## References
- [ES-Suite v1](https://arxiv.org/html/2612.03112v1)
- [ImageNet-ES CVPR24](https://openaccess.thecvf.com/content/CVPR2024/html/Baek_Unexplored_Faces_of_Robustness_and_Out-of-Distribution_Covariate_Shifts_in_Environment_CVPR_2024_paper.html)
- Lens ICLR25, Adaptive Camera Sensor for Vision Models (原摘要已核，稳定链接待补)
- Onzon et al., Neural Auto-Exposure for High-Dynamic Range Object Detection, CVPR 2021.

## Capture Map v0.2：长期知识分类与 Paper Watch 联动（2026-12-04）
本页继续作为 T01 下任务条件化采集的唯一主专题，不替代摄影3A/HDR主专题或IQA Map。分类以稳定问题为轴，论文可跨类链接但正文只维护一次。

| ID | 稳定问题 | 当前路线/锚点 | 持续积累 |
|---|---|---|---|
| C1 | 采集目标与任务定义 | 传统AE、Neural AE | 人眼成像/机器视觉目标、任务条件、多目标权衡 |
| C2 | 场景与观测状态表示 | 统计特征、共享语义特征、[多视角照明证据](low-light-raw-awb-illumination.md#多视角照明证据视野与光谱必须分开2026-12-05) | 光照、运动、深度、噪声、饱和、可观测性与时序 |
| C3 | 采集策略与动作优化 | Neural AE、Lens；[LuckyHDR摄影包围曝光桥接](../HDR/HDR_Papers_and_IQA.md) | 规则、监督、RL、在线搜索、动作价值预测、联合控制；摄影目标与机器任务分开 |
| C4 | 多次观测与后端协同 | Neural Exposure Fusion、[Multi-Camera MIWB](../papers/arxiv-2612.05766.md)、[LuckyHDR](../papers/arxiv-2604.19976.md) | 曝光/焦距/焦点等可行观测、融合、ISP与任务协同 |
| C5 | 采集评价与反馈 | VisiT、[PercepT](../papers/arxiv-2612.03111.md)、ES-Suite | 当前预测可靠性、动作效用、选择遗憾、oracle；评价机制链接[IQA Map Q5/H1/H2](artifact-grounded-reward-and-verification.md) |
| CH1 | 横向：数据与因果审计 | ImageNet-ES、ES-Suite、[Lights, Camera, Attack](../papers/arxiv-2609.37742.md) | 受控采集、同场景配对、真实标签、跨任务/设备、反证；跨曝光光照一致性 |
| CH2 | 横向：效率与部署 | ES-Suite、[LuckyHDR手机执行](mobile-isp-and-event-hdr-efficiency.md) | 真实采集/切换/推理成本、稳定性、动态场景、硬件限制；单次merge与整链分开 |

分类不是声称各路线已成熟；C2及联合控制、动作价值预测的独立证据覆盖不足，摄影联合3A仅在与本专题实质相关时交叉连接。已有七路线表及历史证据全部保留。

### C2/C4/CH1 增量：多摄补充观测，而非多图输出融合（2026-12-05）
[Multi-Camera MIWB](../papers/arxiv-2612.05766.md)以主摄AWB为目标、辅助视野与异光谱响应为额外观测，训练主视角WB监督、在线共享编码与跨视角attention，未学习启停或曝光/焦点动作，未验证生效时序与成本。S25U单光源元数据目标、固定主摄与缺失视图实验不能证明真实手机空间混合光收益；164K参数也不等于多摄端到端轻量。旧判断：扩大后端表征/优化控制；新增：状态本身可增加观测证据，先分离主摄视野与光谱差异，再考虑候选控制。主技术综合见[AWB专题](low-light-raw-awb-illumination.md)。无已验证联合3A接口。

### C5/CH2：模型特征早筛与真实动作效用（2026-12-06 历史补核）
[PercepT](../papers/arxiv-2612.03111.md)与Lens/ES-Suite同组互补：像素熵在采集前向之前可得，MSP需完整前向，ATS以中间激活校准logits，PercepT以局部高频残差的平坦区域比例做早筛或温度缩放。目标由冻结分类器的正确性定义；输入是已经采集的候选，无新动作、生效时序或采集策略学习。离线1000干净源图标定，GT只用于审计；在线早期block评分→固定池排序→保留候选完成分类，主动重拍/预算/停止策略尚未实现。正文§5：FE/Succeed等权65.95%，比ATS高2.23pp；自然比例前10% blocks 72.29% vs完整MSP 71.12%，batch32评分延迟-82.68%，非完整系统成本。旧判断：后验置信度不等于动作效用；新增：中间层可为已采候选提供廉价排序信号，不能预测未执行动作，也不能创造正确候选。保留熵和简单特征统计基线；残差中位数与flat area在验证AUROC仅差0.13pp，先检验复杂统计是否必要。真实多任务/相机与动态部署未证，非3A迁移证据。评价机制链接[IQA Q5/H1/H2](artifact-grounded-reward-and-verification.md)。
 
### C3/C4/CH2 桥接：摄影目标、真实观测与执行预算（2026-12-06 历史补齐）

[LuckyHDR](../papers/arxiv-2604.19976.md)（2026-04-21首传）由摄影噪声/裁剪权衡定义目标，状态为RAW预览、曝光与噪声标定；AE选择参考与默认5帧包围设置，随后按短至长观测对齐/凸组合融合。动作在后续物理采集生效，已有帧的软件曝光归一化不能代替重拍。离线合成采集训练位移/权重预测；在线没有后端机器任务reward，也未学习搜索/停止策略。多拍提供候选可达性，融合网络解决局部可发现/可选择性，两者必须分开审计。

旧判断“多观测后端需算总预算”保持；新增真实手机单次merge证据，但不能以该数字替代包围采集、RAW处理和TM总时间。完整技术与成本复用[HDR总图](../HDR/HDR_Papers_and_IQA.md)和[执行专题](mobile-isp-and-event-hdr-efficiency.md)。该桥接补摄影采集接口，不把本页机器任务目标改成主观摄影，也不据此扩张现有AE–TM方案。

### CH1 边界：跨曝光照明可变，不只场景几何可变（2026-12-06 补核）

[Lights, Camera, Attack](../papers/arxiv-2609.37742.md)在8个物理平台的作者受控实验中，显示时变照明能破坏部分时间HDR融合的跨曝光一致性。其作用是反证采集假设，不是新的AE策略；主技术关系见[HDR总图](../HDR/HDR_Papers_and_IQA.md)。旧审计重点是运动/遮挡/采集时延；新增应把真实辐射变化与错误对齐分开，在同照明和同观测预算下比较。不能外推为所有自然闪烁均会失败，也不等同传感器损坏。原文选节核验，非独立复现；不在地图列攻击操作参数。

### C2/C4/CH1：直接传感时序表征与观测分配（2026-12-07 backfill）
[PhotonJEPA](../papers/arxiv-2612.04983.md) 主证据见[任务导向RAW ISP的相邻传感表征路线](task-oriented-raw-isp.md#相邻传感表征绕过强度重建2026-12-07-backfill)。目标为机器动作识别/检测/跟踪；状态是二值光子序列和累积统计。离线较高通量EMA教师及可选参考；在线冻结encoder和任务/通量专用probe。Fig4相同32次曝光/像素，32帧对8帧动作识别高16.3pp，而检测偏向单帧信号。旧判断“采集预算越多越好”须细化为在总预算固定时，时间覆盖与每帧信号的分配影响不同任务。此为受控模拟输入分配结果，不是已验证的动作预测或主动控制策略；不改变C3，不将教师信息当在线状态。CH1：真实检测以参考图生成伪标签，训练理想灰度SPAD模拟；CH2：采集带宽、延迟、能耗和跨sensor未闭合。最小判别固定总曝光预算、比较任务与分配的交互项，仍保留真实相机受控采集审计。

### 联动规则
Paper Watch 广覆盖发现→批判评审→canonical card→本专题对应类别的路线、证据、判断与方案更新→LITERATURE_MAP/registry事件及读回回执。凡实质贡献涉及采集目标、状态表示、动作控制、任务相关反馈、多观测协同、数据审计或部署，均检查是否影响本专题；不以AE关键词或作者为唯一条件，也不收录仅把相机作为固定输入的论文。
每项记录：主类别/交叉类别、稳定子问题、任务目标及定义者、状态与可用信息、可控动作及生效时序、训练监督/在线反馈、策略与执行方式、候选及预算、强基线、实质增量、原文证据与核验级别、成立条件及失败边界、旧判断→新判断、canonical链接。区分可达性/可发现性/可选择性，oracle不等于部署策略，当前质量不等于动作价值，机器任务效用不等于摄影偏好。
按贡献插入对应路线和横向表，更新必要的系统接口、反例及覆盖缺口；非实质变化不制造突破。历史回填、纠错、支持证据、实质更新分别记账；无合格新作仍静默。跨IQA Map、CameraPaper及其他专题用链接复用正文。每轮保持全主题发现，不新增任务或改变原通知门槛。
本次为结构与流程维护，未新增论文、未重新核验历史数值；本分类为分析者提出的初始工作结构，随证据修订。

