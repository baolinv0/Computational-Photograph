# 任务导向 RAW ISP：重建保真与机器感知目标
2026-11-24｜T01 主，T03/T04/X01 次｜本页与[场景条件化照片 ISP](scene-conditioned-neural-isp.md)的目标不同，不复制照片渲染路线；与[选择性任务恢复](selective-task-aware-restoration.md)互补。
## 问题边界
给定 Bayer RAW、传感器元信息和已知检测/分割任务，怎样分配重建与 ISP 自适应能力？输出是任务可用 RGB 与预测，不假设机器任务最优等于人眼照片最优。不讨论新增物理观测；下文光子表征是相邻传感器机制的桥接，不将其等同Bayer ISP。
## 竞争路线
| 路线 | 输入/输出 | 控制变量 | 监督与边界 |
|---|---|---|---|
| 固定重建 + 任务网络 | RAW→RGB→任务 | 下游参数 | 重建和任务分别优化，强简单基线 |
| AdaptiveISP / TA-ISP | RAW或RGB→任务相关渲染→任务 | ISP动作、参数、区域 | task loss；任务相关渲染非人眼偏好；TA-ISP arXiv 2509.13762 |
| RAW-Adapter | RAW→感知模型 | 输入适配与任务表征 | 不必将可展示RGB作为唯一中介；本轮只核验路线摘要 |
| SegDem | Bayer→RGB | 语义相关重建特征 | 2608.07916，Dem2TA 明确使用前序预训练基础；其余历史消融待全文补齐 |
| Dem2TA | Bayer→demosaic→WB/CCM/gamma→局部tone/color/detail→任务 | 前端重建、表征对齐、后端参数 | 重建GT、DINO、任务表征与任务损失；两阶段训练 |
## HDR前端的两条任务路线（2026-12-06 backfill）

| 路线 | 输入→输出 | 控制/监督 | 证据与条件 |
|---|---|---|---|
| [Neural Exposure Fusion, CVPR2024](../papers/official-cvpr2024-neural-exposure-fusion.md) | 多曝光LDR→语义特征→检测 | local cross-attention，检测损失 | 真正增加了曝光观测；应与同输入信息的简单融合/特征融合比较，不输出摄影HDR |
| [Real-Time Scene-Adaptive TM, NeurIPS2025](../papers/arxiv-2608.30400.md) | HDR RAW→神经光度归一化→局部TM→检测 | scale-equivariant无bias网络、任务损失 | RoD/RhoVision为同sensor跨场景；Jetson AGX Orin FP16 Lite 4096×2160约22ms，不含完整采集/显示/编码 |

**旧判断→新证据→现在判断：** 任务相关前端不仅能改重建/ISP参数，也可选择保留多曝光特征作为中间表示。两条路线与Dem2TA共享任务目标，输入和优化位置不同，关系为竞争/互补（综合推断）。人眼保真、未知任务、跨传感器仍保留独立基线。NeurIPS2025公开早于其2026-08-31 arXiv上传；LEGACY已记录2026-09-03覆盖，不重新计新。

在线分别是“多曝光→任务特征”和“RAW→任务渲染”，离线均要匹配任务标签、backbone、数据量和优化预算。不自动添加Agent。跨采集与显示接口见[HDR总图](../HDR/HDR_Papers_and_IQA.md)，与[Capture Map](task-conditioned-capture-selection.md)连接Q5但不宣称已闭环控制曝光。

## 相邻传感表征：绕过强度重建（2026-12-07 backfill）
[PhotonJEPA](../papers/arxiv-2612.04983.md) 是 SPAD 而非 Bayer RAW，补足“任务前端不需要输出可观看RGB”的竞争路线。

| 路线 | 在线输入→输出 | 离线监督 | 边界 |
|---|---|---|---|
| 重建后感知 | 光子序列→强度视频→任务 | 重建与任务监督分离 | 同等信息预算，重建PSNR不保证任务最优 |
| Eulerian Single-Photon Vision ICCV23 | 光子时空滤波→边缘/运动 | 物理/滤波先验 | 低层任务，非通用语义 |
| QNN ICCV25 | 光子序列→可流式任务网络 | 任务标签 | 资源自适应，不是共享自监督目标 |
| PhotonJEPA | 光子统计/时序→共享encoder→task probe | 跨通量独立采样EMA特征＋可选预训练参考；下游有标签 | 模拟主训练、通量单独训练probe，真实伪标签；无移动端整链成本 |

旧判断→新判断：任务相关重建可以改善后端；在极低光且任务明确时，直接训练传感表征也值得与重建链竞争。主模型的模拟均值动作识别29.5 vs 11.6，检测AP50 21.3 vs 14.8；0.1 PPP跟踪39.0低于专用FT 40.2。2k消融表中随机初始化差距远大于移除JEPA损失，不能将全部收益归于新loss。前序机制由原文Related Work和原始摘要核验，未重审前序完整表格。在线不提供摄影输出；无自动采集控制。与NEF共享保留非显示中间表示的思想，不是方法继承。比较应固定观测、任务头、训练预算；加入简单时序统计及直接任务监督，独立审计真实标签和功耗。当前不改变摄影ISP路线。

## 证据与判断
[Dem2TA](../papers/arxiv-2611.27209.md) v1 Table4：下游仅适配77.262、联合无对齐77.379、表征对齐80.023、完整81.152 IoU；主要证据支持表征对齐，不是阶段划分本身（同步完整81.047）。Table3 S模型重建PSNR44.2218→42.7870、IoU77.064→80.495；下游也变化，不等于降低PSNR导致任务提升。Table2 100真实RAW、1112人工复核SAM3 masks、box prompts，TA-ISP同前端82.890→83.519 IoU；不是通用检测/人眼质量/部署证据。
旧判断：先得到最忠实RGB再适配任务。新证据：在目标已知、联合训练且有监督时，任务相关重建表征可产生增量；传统重建目标仍是照片、人眼保真、未知任务的重要基线。尚非跨团队共识。
## 系统回忆
离线：RAW/线性RGB GT/任务标注 → 固定色彩基础变换 → 联合重建与任务网络+表征监督 → 冻结重建 → 局部tone/color/detail与任务模型适配。在线：RAW→重建→基础ISP→局部参数→任务头；训练辅助分支移除。Agent层可选择目标/策略，但未由该论文验证。
验收：同数据/任务网络/训练预算比较固定重建、联合无对齐、表征对齐、局部渲染。独立测真实留出传感器、任务指标、RGB fidelity、端到端延迟功耗。复杂联合方法不能仅按FLOPs评价，当前未有手机部署实测。
## 覆盖缺口与 References
- https://arxiv.org/abs/2611.27209v1 （方法、Tables1–4已核验）
- https://arxiv.org/abs/2608.07916 （SegDem，前序身份与摘要）
- https://arxiv.org/abs/2509.13762 （TA-ISP，前序身份与摘要）
- AdaptiveISP / RAW-Adapter 历史原文消融、真实跨相机与任务目标转移待核验；不作为本轮新增。


- 2026-12-06 HDR backfill原始来源：CVF2024 Onzon NEF；NeurIPS2025 Li等task-oriented TM，方法与实验选节已核，链接及条件见两张canonical卡。
