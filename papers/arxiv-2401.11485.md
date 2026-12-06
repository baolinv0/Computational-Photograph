# ColorVideoVDP: A visual difference predictor for image, video and display distortions

## 元数据

| 字段 | 记录 |
|---|---|
| id | `arxiv-2401.11485` |
| authors | Rafał K. Mantiuk; Param Hanji; Maliha Ashraf; Yuta Asano; Alexandre Chapiro |
| topic / main_theme | HDR / T04 |
| secondary_themes | T01/T02/T04/T05/X01，按下述接口使用，不制造联合系统 |
| source | [原论文/官方项目](https://arxiv.org/abs/2401.11485) |
| earliest_public_verified | 2024-01-21 |
| date_note | 已核原始日期；更早非arXiv公开材料未穷尽。 |
| publication | SIGGRAPH 2024 |
| source_version | v2 (2024-07-02) |
| first_covered | null（旧HDR索引已有，确切首次日期未闭环） |
| first_canonical_card | 2026-12-06 |
| checked_on | 2026-12-06 |
| verification_scope | selected_sections_checked；方法/实验选节，非逐页全文审查 |
| independent_replication | not_performed |
| decision_key | display-conditioned-full-reference-quality |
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

参考与测试视频经显示几何/光度模型、亮度和色度的时空CSF与cross-channel masking，输出JOD、失真图和时频distogram。

## 问题、机制与系统接口

本工作位于 **display-conditioned-full-reference-quality**。输入、可用参考与目标定义决定它在HDR系统里的位置；不因都包含“HDR”就与其他输入合同直接排名。

参考与测试视频经显示几何/光度模型、亮度和色度的时空CSF与cross-channel masking，输出JOD、失真图和时频distogram。

离线监督/审计与在线输入分开：原文Fig1、§5/Table2及官方实现；XR-DAVID与UPIQ训练/测试，LIVE HDR等仅测试。按观看条件判断可见失真。

本轮重建的是论文接口；尚未将其接入用户设备或项目。详细的在线/离线比较见[HDR总图](../HDR/HDR_Papers_and_IQA.md#system-contracts)。Agent候选生成、重试或闭环控制若无单独实验，不从该评价/执行结果推导。

## 证据与最强替代解释

**原文局部证据：** 原文Fig1、§5/Table2及官方实现；XR-DAVID与UPIQ训练/测试，LIVE HDR等仅测试。按观看条件判断可见失真。

**成立条件与替代解释：** 需要可信参考和正确显示/视距配置；感知失真不等于场景radiance真实性，也不是创作型调色偏好的通用排序器。

对比须保留相同输入信息、数据划分、目标质量、backbone、训练/推理预算与显示条件。物理保真、感知可见差异、偏好与任务效用分开；论文作者的测试不是本次独立复现。

## 前序关系与判断

与HDR-VDP类显示感知方法属于同一长期问题；与HDRQA是竞争/互补接口。与无参考HDR偏好模型的差别首先在参考和目标，不按排行榜宣布替代。

**GO-E，价值类型为评价机制/数据及使用边界。** 本轮地图改变在于把输入合同、目标、离线标签与实际用途拆开，而不是宣称这篇论文证明了HDR评价或重建的一般最优解。当前项目状态未读取，不自动替换用户现有方案。

记忆锚点：需要可信参考和正确显示/视距配置。

## 核验边界与References

- [原始来源](https://arxiv.org/abs/2401.11485)；读取范围见元数据与证据段。
- [HDR文献地图](../HDR/HDR_Papers_and_IQA.md)。
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
- 2026-12-06：历史研究补卡，保留旧覆盖与最早日期缺口；未知日为null，不用较晚arXiv上传替代正式早期公开。
