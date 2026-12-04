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
最小判别：固定候选池和预算、同一后端，比较 AE/entropy/confidence/oracle 并测每任务 regret；不自动扩张 AE–TM 或 3A 方案。Lens 和 Onzon 当前仅摘要级，后续补全文、控制变量公平性；ImageNet-ES、Lens、ES-Suite 同组，需独立研究、真实移动端和动态场景验证。PercepT 同批相关候选未深审。
## References
- [ES-Suite v1](https://arxiv.org/html/2612.03112v1)
- [ImageNet-ES CVPR24](https://openaccess.thecvf.com/content/CVPR2024/html/Baek_Unexplored_Faces_of_Robustness_and_Out-of-Distribution_Covariate_Shifts_in_Environment_CVPR_2024_paper.html)
- Lens ICLR25, Adaptive Camera Sensor for Vision Models (原摘要已核，稳定链接待补)
- Onzon et al., Neural Auto-Exposure for High-Dynamic Range Object Detection, CVPR 2021.
