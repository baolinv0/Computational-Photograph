# Adapting Quality Metrics to Tone Mapping

## 元数据

| 字段 | 记录 |
|---|---|
| id | `doi-10.1145-3799902.3811107` |
| authors | Kenneth Chen; Dongyeon Kim; Yuta Asano; Alexandre Chapiro; Qi Sun; Rafał K. Mantiuk |
| topic / main_theme | HDR / T04 |
| secondary_themes | T01/T02/T04/T05/X01，按下述接口使用，不制造联合系统 |
| source | [原论文/官方项目](https://kenchen10.github.io/projects/tmometric/index.html) |
| earliest_public_verified | null |
| date_note | SIGGRAPH2026官方版已公开，精确最早预印本日期未闭环 |
| publication | SIGGRAPH 2026 |
| source_version | author version + official code |
| first_covered | null（旧HDR索引已有，确切首次日期未闭环） |
| first_canonical_card | 2026-12-06 |
| checked_on | 2026-12-06 |
| verification_scope | selected_sections_and_official_code_checked；方法/实验选节，非逐页全文审查 |
| independent_replication | not_performed |
| decision_key | cross-display-tone-mapping-quality |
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

HDR reference与SDR test各自经display model变为光度值，再统一感知编码；另修改ColorVideoVDP对绝对亮度的敏感性形成ColorVideoVDP-tm。

## 问题、机制与系统接口

本工作位于 **cross-display-tone-mapping-quality**。输入、可用参考与目标定义决定它在HDR系统里的位置；不因都包含“HDR”就与其他输入合同直接排名。

HDR reference与SDR test各自经display model变为光度值，再统一感知编码；另修改ColorVideoVDP对绝对亮度的敏感性形成ColorVideoVDP-tm。

离线监督/审计与在线输入分开：原文§§3–5、官方项目/代码；五个tone-mapping评价集、多种编码和通用/专用指标，原始主观实验要求细节/颜色接近HDR reference。

本轮重建的是论文接口；尚未将其接入用户设备或项目。详细的在线/离线比较见[HDR总图](../HDR/HDR_Papers_and_IQA.md#system-contracts)。Agent候选生成、重试或闭环控制若无单独实验，不从该评价/执行结果推导。

## 证据与最强替代解释

**原文局部证据：** 原文§§3–5、官方项目/代码；五个tone-mapping评价集、多种编码和通用/专用指标，原始主观实验要求细节/颜色接近HDR reference。

**成立条件与替代解释：** 这是有HDR参考和显示规格的感知再现评价，不能直接验证无GT生成高光，也不替代无参考审美偏好。

对比须保留相同输入信息、数据划分、目标质量、backbone、训练/推理预算与显示条件。物理保真、感知可见差异、偏好与任务效用分开；论文作者的测试不是本次独立复现。

## 前序关系与判断

明确适配既有感知质量指标，并扩展ColorVideoVDP为TM场景；与纯NR审美偏好模型评价合同不同。

**GO-E，价值类型为评价机制/数据及使用边界。** 本轮地图改变在于把输入合同、目标、离线标签与实际用途拆开，而不是宣称这篇论文证明了HDR评价或重建的一般最优解。当前项目状态未读取，不自动替换用户现有方案。

记忆锚点：这是有HDR参考和显示规格的感知再现评价，不能直接验证无GT生成高光，也不替代无参考审美偏好。。

## 核验边界与References

- [原始来源](https://kenchen10.github.io/projects/tmometric/index.html)；读取范围见元数据与证据段。
- [HDR文献地图](../HDR/HDR_Papers_and_IQA.md)。
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
- 2026-12-06：历史研究补卡，保留旧覆盖与最早日期缺口；未知日为null，不用较晚arXiv上传替代正式早期公开。
