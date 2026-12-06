# Neural Exposure Fusion for High-Dynamic Range Object Detection

## 元数据

| 字段 | 记录 |
|---|---|
| id | `official-cvpr2024-neural-exposure-fusion` |
| authors | Emmanuel Onzon; Maximilian Bömer; Fahim Mannan; Felix Heide |
| topic / main_theme | HDR / T01 |
| secondary_themes | T01/T02/T04/T05/X01，按下述接口使用，不制造联合系统 |
| source | [原论文/官方项目](https://openaccess.thecvf.com/content/CVPR2024/html/Onzon_Neural_Exposure_Fusion_for_High-Dynamic_Range_Object_Detection_CVPR_2024_paper.html) |
| earliest_public_verified | null |
| date_note | CVPR2024官方原文；更早可公开材料未闭环 |
| publication | CVPR 2024 |
| source_version | CVF camera-ready |
| first_covered | 2026-12-06 |
| first_canonical_card | 2026-12-06 |
| checked_on | 2026-12-06 |
| verification_scope | selected_sections_checked；方法/实验选节，非逐页全文审查 |
| independent_replication | not_performed |
| decision_key | task-oriented-multi-exposure-fusion |
| system_roles | 执行 / 评价 / 训练 / 部署 |
| map_change | Bridge / Boundary refinement / Supporting evidence |
| verdict | GO-E |
| canonical_survey | [surveys/task-oriented-raw-isp.md](../surveys/task-oriented-raw-isp.md) |
| event | backfill，用户指定2024–至今HDR调研；非当日New |

## 目录

- [一句话技术命题](#一句话技术命题)
- [问题、机制与系统接口](#问题机制与系统接口)
- [证据与最强替代解释](#证据与最强替代解释)
- [前序关系与判断](#前序关系与判断)
- [核验边界与References](#核验边界与references)

## 一句话技术命题

多曝光LDR分别提语义特征，以local cross-attention在特征域融合，直接用目标检测损失训练。

## 问题、机制与系统接口

本工作位于 **task-oriented-multi-exposure-fusion**。输入、可用参考与目标定义决定它在HDR系统里的位置；不因都包含“HDR”就与其他输入合同直接排名。

多曝光LDR分别提语义特征，以local cross-attention在特征域融合，直接用目标检测损失训练。

离线监督/审计与在线输入分开：官方原文摘要、方法与实验选段；汽车HDR场景比较曝光融合和AE基线，目标输出为检测结果。

本轮重建的是论文接口；尚未将其接入用户设备或项目。详细的在线/离线比较见[HDR总图](../HDR/HDR_Papers_and_IQA.md#system-contracts)。Agent候选生成、重试或闭环控制若无单独实验，不从该评价/执行结果推导。

## 证据与最强替代解释

**原文局部证据：** 官方原文摘要、方法与实验选段；汽车HDR场景比较曝光融合和AE基线，目标输出为检测结果。

**成立条件与替代解释：** 更多曝光提供的信息与融合机制需分开；任务专用表征不能直接代替给人观看的HDR/SDR图像。

对比须保留相同输入信息、数据划分、目标质量、backbone、训练/推理预算与显示条件。物理保真、感知可见差异、偏好与任务效用分开；论文作者的测试不是本次独立复现。

## 前序关系与判断

与单曝光AE和先重建HDR再检测构成不同信息/执行预算的比较；与task-oriented TM共享任务目标，是综合归类，不能仅按发表顺序断言继承。

**GO-E，价值类型为任务与工程接口。** 本轮地图改变在于把输入合同、目标、离线标签与实际用途拆开，而不是宣称这篇论文证明了HDR评价或重建的一般最优解。当前项目状态未读取，不自动替换用户现有方案。

记忆锚点：更多曝光提供的信息与融合机制需分开。

## 核验边界与References

- [原始来源](https://openaccess.thecvf.com/content/CVPR2024/html/Onzon_Neural_Exposure_Fusion_for_High-Dynamic_Range_Object_Detection_CVPR_2024_paper.html)；读取范围见元数据与证据段。
- [HDR文献地图](../HDR/HDR_Papers_and_IQA.md)。
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
- 2026-12-06：历史研究补卡，保留旧覆盖与最早日期缺口；未知日为null，不用较晚arXiv上传替代正式早期公开。
