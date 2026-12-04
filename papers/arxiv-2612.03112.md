# ES-Suite: A Multi-Task Benchmark and Measurement Study of Environment-Sensor Shifts
- ID: arxiv-2612.03112; v1 submitted 2026-12-02, arXiv new listing 2026-12-03; first covered/checked 2026-12-04. Earlier public evidence not exhaustive.
- Authors: Eunsu Baek, Hongjun Suh, Woojin Jang, Dayeon Woo, Jinmo Yang, Reeahn Kim, Taesik Gong, Hyung-Sin Kim.
- T01 main; T04/T06/T05/X01 secondary. Acquisition/evaluation/policy/deployment. GO-E: Counter-evidence + Engineering maturity. Selected sections and tables checked; no independent reproduction.

## Recall
同一场景改变曝光、增益、光圈，在相同任务标签下比较多个冻结模型的输出和真实采集成本。预测置信度能判断当前结果好坏，并不意味着能选到最佳下一次采集参数。

## Evidence
- ImageNet-ES Meta extends existing controlled recaptures with audited annotations, 2.2M annotation–capture associations, not independent captures. Real-ES Meta: 36 physical scenes, 55 illumination conditions, 15,950 captures (10,010 manual, 5,940 AE). Six tasks, 66 frozen models in controlled collection. Focus/zoom fixed; not a joint 3A benchmark.
- §5.1: confidence better separates success/failure in localization/grounding but pixel entropy matches or exceeds mean capture selection. GT-assisted Oracle-S measures headroom, not executable policy. Captures selected for one model transfer imperfectly; shared-camera multi-task compromises measurable.
- §5.2 live five physical scenes, K=27, Jetson AGX Orin and Allied Vision GT2000C: Lens vs AE with YOLO11m 1.4x latency, 1.5x energy; MaskDINO 7.7x/10.8x. Acquisition dominates lighter model, repeated inference dominates heavier model. These are bounded search costs, not single-model forward latency or smartphone results.
- Prior work: [ImageNet-ES CVPR24](https://openaccess.thecvf.com/content/CVPR2024/html/Baek_Unexplored_Faces_of_Robustness_and_Out-of-Distribution_Covariate_Shifts_in_Environment_CVPR_2024_paper.html), Lens ICLR25 (Adaptive Camera Sensor for Vision Models; same group), task-driven AE Onzon CVPR21. Related capture–HDR branch [AdaptiveAE/DeAltHDR](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/capture-3a/capture-quality-co-design.md), different human-photo objective. No inference that ES-Suite proves AE–AWB–AF or AE–TM benefit.

## Decision
Measure candidate oracle ceiling, executable selector regret and actual capture/inference cost separately. Equal K and same candidates compare AE/entropy/confidence, then test cross-model transfer. Offline matched capture grid and annotations; online limited candidate selection; no learned world model or joint 3A tested. Confidence is not action value; high headroom does not ensure discoverability. Scene and camera coverage limited, no independent validation. [Original v1](https://arxiv.org/html/2612.03112v1). [Survey](../surveys/task-conditioned-capture-selection.md).

## 2026-12-04 专项精读补记：采集决策的研究位置
本次复查 Neural AE 官方论文摘要与索引正文、Lens ICLR 官方摘要、ES-Suite 与 PercepT 的公开摘要镜像；ES-Suite HTML访问失败，既有全文数值保留原核验记录，不升级核验范围。
- Neural AE (CVPR21)：当前帧多尺度直方图与检测器共享语义特征→预测下一帧曝光/增益；用HDR场景模拟LDR成像，连接可微ISP与检测损失进行联合训练。不是人工曝光GT回归。原文报告相对传统AE的检测收益，但不外推跨任务或摄影审美。
- Lens (ICLR25)：冻结视觉模型，VisiT利用置信度对无标签采集样本评分，在线调整传感器参数；与离线策略学习不同。ES-Suite审计这种评分能否在同场景动作集合中正确选优。
- ES-Suite的反证是可靠性排序与采集选择排序不同；不是证明所有confidence都无用。候选oracle、选择遗憾和实际成本分别测量。
- 同期PercepT针对冻结分类器，以中间特征相对低通重建的空间平坦性估计质量，属于改进评分信号的候选路线；摘要级证据，尚未证明跨六任务或动态场景的效用。与ES-Suite同组，非独立验证。
- 研究拓展（非论文实现）：用当前状态与候选动作预测后续任务效用，再扣除采集/推理成本；先以真实受控采集测独立与联合策略的oracle差距，不默认需要世界模型。详见[专题](../surveys/task-conditioned-capture-selection.md)。
