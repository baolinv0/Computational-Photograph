# PhotonJEPA: Self-Supervised Learning in Low Light with Single-Photon Cameras
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID: arxiv-2612.04983；作者：Tzofi Klinghoffer, Siddharth Somasundaram, Paul Pu Liang, Ramesh Raskar（MIT）。
- v1 首传 2026-12-03 04:55 UTC；12-04公告批；12-05 daily 首次记录候选，12-07首次正文归档；更早公开材料未穷尽。非当日新增。
- 核验：2026-12-07，v1 §2–6、Table1/2、Fig4 选段；非独立复现。
- 主 T01；次 T04/T05/X01；系统角色：观测表示、训练、任务前端；PROBE（共享感知表征的机制证据）；Bridge / Boundary refinement。
- decision_key: task_conditioned_photon_representation_without_intensity_reconstruction.

## 快速回忆
问题：极低照度下，先恢复可观看图像是否是机器感知的必要步骤？
旧→新：重建后检测、直接光子滤波和任务监督QNN已有先例；本作的增量是以较高光子预算教师指导预训练视频模型适配，形成可冻结复用的低光时序表示。
记住：同等总光子预算不等于同等任务信息；动作识别偏向时间覆盖，检测偏向单帧信号。
下一步：固定观测预算和任务后端，比较重建后感知、直接任务监督、跨质量表征蒸馏；不以机器任务收益证明摄影画质或联合3A控制。

## 精读记录
离线：理想二值SPAD模拟、同一视频的独立低/高通量采样→学生光子统计与因果3D CNN适配、mask prediction→EMA教师特征；可选冻结原V-JEPA 2.1高质量参考特征监督。训练后冻结适配器/encoder，每个任务和通量单独拟合有标签的probe。参考与教师为训练期信息，并非在线可用观测。
在线：二值光子序列→累积统计与适配器→视频编码器→动作识别/检测/已知初始框的跟踪。没有主动曝光或Agent策略。

| 核验位置 | 作者报告与条件 | 判断 |
|---|---|---|
| Table1，模拟，K=1，0.01/0.03/0.1 PPP | 平均动作识别29.5 vs 最强基线11.6；检测AP50 21.3 vs 同适配器监督式V-JEPA 14.8 | 已适配表示有效，任务预算匹配不等于全部预训练成本匹配 |
| Table1，跟踪0.1 PPP | AUC 39.0 vs specialist FT 40.2 | 非全面胜出，任务与通量影响路线 |
| §5.2 真实SwissSPAD2 | 922伪标框 AP50 19.5 vs reconstruction-first 8.8；2445伪标帧 AUC 48.6 vs 46.4 | 标签依赖干净参考和既有模型，非独立人工真值 |
| Table2，2k更新，非主模型16k | full / 随机初始化ViT-B：动作识别23.11 / 5.48，检测16.24 / 3.10；去JEPA loss分别20.93 / 14.92 | 最大可见差异来自预训练；JEPA损失仍有增量 |
| Fig4/§6 | 总32 exposures/pixel，32帧比8帧动作识别高16.3pp；检测倾向更多单帧光子 | 观测时间分配与任务目标耦合，非自动控制收益 |

历史路线：Eulerian Single-Photon Vision ICCV23（直接时空滤波，低层运动/边缘）；QNN ICCV25（监督式时序网络及流式资源分配）；两者在本作Related Work中被引用，非本作直接继承的证明。与 RAW-Adapter/Neural Exposure Fusion 共享绕开显示RGB的抽象，传感器不同，不横比数值。V-JEPA 2.1 是直接使用的预训练模型。前序原摘要与正文开头核验，完整消融未重审。

## 证据边界
模拟为线性化灰度视频的理想SPAD采样，真实采样存在光子thinning；检测30类合成五组，真实动作增加四类并重新拟合probe。不能解释成无标签下游、未知通量泛化、通用摄影ISP或手机部署；无匹配硬件端到端能耗证据。同样需要强时序滤波/任务适配、等总训练预算与跨sensor审计。最低光子信息不足仍是物理约束。
主专题：[任务导向RAW ISP及传感表征](../surveys/task-oriented-raw-isp.md)（相邻非Bayer路线）；[Capture Map](../surveys/task-conditioned-capture-selection.md) C2/C4/CH1；[IQA Map](../surveys/artifact-grounded-reward-and-verification.md) Q5。

## References
- https://arxiv.org/abs/2612.04983v1
- https://arxiv.org/html/2612.04983v1
- https://openaccess.thecvf.com/content/ICCV2023/html/Gupta_Eulerian_Single-Photon_Vision_ICCV_2023_paper.html
- https://wisionlab.com/project/quanta-neural-networks/
