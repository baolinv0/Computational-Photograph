# HDR-VLM: HDR-Domain Adaptation of VLMs and Preference-Aligned Quality Assessment for HDR Video Color Grading

## 元数据

| 字段 | 记录 |
|---|---|
| id | `official-cvpr2026-hdr-vlm` |
| authors | Hao Yuan; Jiabin Zhang; Yajing Wu; Ruixuan Pang; Jing Li |
| topic / main_theme | HDR / T04 |
| secondary_themes | T01/T02/T04/T05/X01，按下述接口使用，不制造联合系统 |
| source | [原论文/官方项目](https://openaccess.thecvf.com/content/CVPR2026/html/Yuan_HDR-VLM_HDR-Domain_Adaptation_of_VLMs_and_Preference-Aligned_Quality_Assessment_for_CVPR_2026_paper.html) |
| earliest_public_verified | null |
| date_note | CVPR2026官方原文；最早预印本日期未解析 |
| publication | CVPR 2026 |
| source_version | CVF camera-ready |
| first_covered | 2026-12-06 |
| first_canonical_card | 2026-12-06 |
| checked_on | 2026-12-06 |
| verification_scope | selected_sections_checked；方法/实验选节，非逐页全文审查 |
| independent_replication | not_performed |
| decision_key | preference-based-hdr-grading-quality |
| system_roles | 评价 / 监督 / 审计 |
| map_change | Bridge / Boundary refinement / Supporting evidence |
| verdict | PROBE |
| canonical_survey | [surveys/display-viewing-conditioned-visual-quality.md](../surveys/display-viewing-conditioned-visual-quality.md) |
| event | backfill，用户指定2024–至今HDR调研；非当日New |

## 目录

- [一句话技术命题](#一句话技术命题)
- [问题、机制与系统接口](#问题机制与系统接口)
- [证据与最强替代解释](#证据与最强替代解释)
- [前序关系与判断](#前序关系与判断)
- [核验边界与References](#核验边界与references)

## 一句话技术命题

统一HLG输入，渐进适配视觉编码器/投影/LLM，再以由粗到细的偏好reward对齐调色JOD。

## 问题、机制与系统接口

本工作位于 **preference-based-hdr-grading-quality**。输入、可用参考与目标定义决定它在HDR系统里的位置；不因都包含“HDR”就与其他输入合同直接排名。

统一HLG输入，渐进适配视觉编码器/投影/LLM，再以由粗到细的偏好reward对齐调色JOD。

离线监督/审计与在线输入分开：§3.2、§§4–6/Tables1–3；50个源内容的700视频，48观察者9750配对判断；按SRC划分，HLG适配及RL分开消融。

本轮重建的是论文接口；尚未将其接入用户设备或项目。详细的在线/离线比较见[HDR总图](../HDR/HDR_Papers_and_IQA.md#system-contracts)。Agent候选生成、重试或闭环控制若无单独实验，不从该评价/执行结果推导。

## 证据与最强替代解释

**原文局部证据：** §3.2、§§4–6/Tables1–3；50个源内容的700视频，48观察者9750配对判断；按SRC划分，HLG适配及RL分开消融。

**成立条件与替代解释：** 标签是相对SDR anchor的调色偏好，不是场景radiance GT；论文NR/偏好模型对FR指标的胜出不推翻后者在可信参考失真检测的用途；没有候选控制收益证明。

对比须保留相同输入信息、数据划分、目标质量、backbone、训练/推理预算与显示条件。物理保真、感知可见差异、偏好与任务效用分开；论文作者的测试不是本次独立复现。

## 前序关系与判断

在HDR调色偏好目标上适配VLM，与HDR-Q同属HDR原生质量学习但标签、失真和数据不同；同类模型不等于共识。

**PROBE，价值类型为评价机制/数据及使用边界。** 本轮地图改变在于把输入合同、目标、离线标签与实际用途拆开，而不是宣称这篇论文证明了HDR评价或重建的一般最优解。当前项目状态未读取，不自动替换用户现有方案。

记忆锚点：标签是相对SDR anchor的调色偏好，不是场景radiance GT。

## 核验边界与References

- [原始来源](https://openaccess.thecvf.com/content/CVPR2026/html/Yuan_HDR-VLM_HDR-Domain_Adaptation_of_VLMs_and_Preference-Aligned_Quality_Assessment_for_CVPR_2026_paper.html)；读取范围见元数据与证据段。
- [HDR文献地图](../HDR/HDR_Papers_and_IQA.md)。
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
- 2026-12-06：历史研究补卡，保留旧覆盖与最早日期缺口；未知日为null，不用较晚arXiv上传替代正式早期公开。
