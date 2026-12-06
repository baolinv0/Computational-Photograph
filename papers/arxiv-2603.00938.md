# Seeing Beyond 8bits: Subjective and Objective Quality Assessment of HDR-UGC Videos

## 元数据

| 字段 | 记录 |
|---|---|
| id | `arxiv-2603.00938` |
| authors | Shreshth Saini; Bowen Chen; Neil Birkbeck; Yilin Wang; Balu Adsumilli; Alan C. Bovik |
| topic / main_theme | HDR / T04 |
| secondary_themes | T01/T02/T04/T05/X01，按下述接口使用，不制造联合系统 |
| source | [原论文/官方项目](https://arxiv.org/abs/2603.00938) |
| earliest_public_verified | 2026-03-01 |
| date_note | 已核原始日期；更早非arXiv公开材料未穷尽。 |
| publication | CVPR 2026 project / arXiv |
| source_version | v1 |
| first_covered | null（旧HDR索引已有，确切首次日期未闭环） |
| first_canonical_card | 2026-12-06 |
| checked_on | 2026-12-06 |
| verification_scope | selected_sections_checked；方法/实验选节，非逐页全文审查 |
| independent_replication | not_performed |
| decision_key | no-reference-hdr-ugc-quality |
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

Beyond8Bits主观UGC数据；HDR-Q用HDR-aware编码器与HAPO，HDR/SDR对比约束和MOS reward让推理依赖HDR特征。

## 问题、机制与系统接口

本工作位于 **no-reference-hdr-ugc-quality**。输入、可用参考与目标定义决定它在HDR系统里的位置；不因都包含“HDR”就与其他输入合同直接排名。

Beyond8Bits主观UGC数据；HDR-Q用HDR-aware编码器与HAPO，HDR/SDR对比约束和MOS reward让推理依赖HDR特征。

离线监督/审计与在线输入分开：§§5–6、Tables1–2；按source identity划分70/20/10，跨LIVE-HDR和SFV+HDR评估；作者报告约44K视频及150万以上评分。

本轮重建的是论文接口；尚未将其接入用户设备或项目。详细的在线/离线比较见[HDR总图](../HDR/HDR_Papers_and_IQA.md#system-contracts)。Agent候选生成、重试或闭环控制若无单独实验，不从该评价/执行结果推导。

## 证据与最强替代解释

**原文局部证据：** §§5–6、Tables1–2；按source identity划分70/20/10，跨LIVE-HDR和SFV+HDR评估；作者报告约44K视频及150万以上评分。

**成立条件与替代解释：** MOS相关性与生成内容真实保真不同；CHUG/BrightRate/Beyond8Bits为重复作者/数据研究延续，不能算三条独立共识；未证明最优HDR候选可选择或可实时部署。

对比须保留相同输入信息、数据划分、目标质量、backbone、训练/推理预算与显示条件。物理保真、感知可见差异、偏好与任务效用分开；论文作者的测试不是本次独立复现。

## 前序关系与判断

延续CHUG/BrightRate所在HDR-UGC研究线，重复作者与相关数据来源不能累计为独立团队证据；BrightRate是应保留的轻量强基线。

**GO-E，价值类型为评价机制/数据及使用边界。** 本轮地图改变在于把输入合同、目标、离线标签与实际用途拆开，而不是宣称这篇论文证明了HDR评价或重建的一般最优解。当前项目状态未读取，不自动替换用户现有方案。

记忆锚点：MOS相关性与生成内容真实保真不同。

## 核验边界与References

- [原始来源](https://arxiv.org/abs/2603.00938)；读取范围见元数据与证据段。
- [HDR文献地图](../HDR/HDR_Papers_and_IQA.md)。
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
- 2026-12-06：历史研究补卡，保留旧覆盖与最早日期缺口；未知日为null，不用较晚arXiv上传替代正式早期公开。
