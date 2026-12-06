# Perceptual Assessment and Optimization of HDR Image Rendering

## 元数据

| 字段 | 记录 |
|---|---|
| id | `arxiv-2310.12877` |
| authors | Peibei Cao; Rafał K. Mantiuk; Kede Ma |
| topic / main_theme | HDR / T04 |
| secondary_themes | T01/T02/T04/T05/X01，按下述接口使用，不制造联合系统 |
| source | [原论文/官方项目](https://arxiv.org/abs/2310.12877) |
| earliest_public_verified | 2023-10-19 |
| date_note | 已核原始日期；更早非arXiv公开材料未穷尽。 |
| publication | CVPR 2024（2023首传，历史锚点） |
| source_version | v6 (2024-09-10) |
| first_covered | null（旧HDR索引已有，确切首次日期未闭环） |
| first_canonical_card | 2026-12-06 |
| checked_on | 2026-12-06 |
| verification_scope | selected_sections_checked；方法/实验选节，非逐页全文审查 |
| independent_replication | not_performed |
| decision_key | exposure-sliced-full-reference-hdr-quality |
| system_roles | 评价 / 监督 / 审计 |
| map_change | Bridge / Boundary refinement / Supporting evidence |
| verdict | GO-E |
| canonical_survey | [surveys/display-viewing-conditioned-visual-quality.md](../surveys/display-viewing-conditioned-visual-quality.md) |
| event | backfill，用户指定2024–至今HDR调研；非当日New |

## 目录

- [一句话技术命题](#一句话技术命题)
- [问题、机制与系统接口](#问题机制与系统接口)
- [证据与最强替代解释](#证据与最强替代解释)
- [前序关系与判断](#前序关系与判断)
- [核验边界与References](#核验边界与references)

## 一句话技术命题

用inverse-display model把HDR分解为多个曝光切片，再复用LDR质量模型；可补偿整体亮度偏移。

## 问题、机制与系统接口

本工作位于 **exposure-sliced-full-reference-hdr-quality**。输入、可用参考与目标定义决定它在HDR系统里的位置；不因都包含“HDR”就与其他输入合同直接排名。

用inverse-display model把HDR分解为多个曝光切片，再复用LDR质量模型；可补偿整体亮度偏移。

离线监督/审计与在线输入分开：§§3–6、Tables1–2；四个HDR IQA数据集和HDR novel-view优化/用户研究；源论文明确不需HDR MOS重训练。

本轮重建的是论文接口；尚未将其接入用户设备或项目。详细的在线/离线比较见[HDR总图](../HDR/HDR_Papers_and_IQA.md#system-contracts)。Agent候选生成、重试或闭环控制若无单独实验，不从该评价/执行结果推导。

## 证据与最强替代解释

**原文局部证据：** §§3–6、Tables1–2；四个HDR IQA数据集和HDR novel-view优化/用户研究；源论文明确不需HDR MOS重训练。

**成立条件与替代解释：** 论文§6承认不描述暗显示器的低亮度敏感度变化；亮度对齐后的高质量分不证明绝对辐射准确。

对比须保留相同输入信息、数据划分、目标质量、backbone、训练/推理预算与显示条件。物理保真、感知可见差异、偏好与任务效用分开；论文作者的测试不是本次独立复现。

## 前序关系与判断

将已有LDR质量指标用于HDR的曝光切片是机制桥接；与原生显示感知模型不是相同条件的完全替代。2023已首传，2024发表不作为新论文。

**GO-E，价值类型为评价机制/数据及使用边界。** 本轮地图改变在于把输入合同、目标、离线标签与实际用途拆开，而不是宣称这篇论文证明了HDR评价或重建的一般最优解。当前项目状态未读取，不自动替换用户现有方案。

记忆锚点：论文§6承认不描述暗显示器的低亮度敏感度变化。

## 核验边界与References

- [原始来源](https://arxiv.org/abs/2310.12877)；读取范围见元数据与证据段。
- [HDR文献地图](../HDR/HDR_Papers_and_IQA.md)。
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
- 2026-12-06：历史研究补卡，保留旧覆盖与最早日期缺口；未知日为null，不用较晚arXiv上传替代正式早期公开。
