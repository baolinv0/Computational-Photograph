# Learning Differential Pyramid Representation for Tone Mapping

## 元数据

| 字段 | 记录 |
|---|---|
| id | `arxiv-2412.01463` |
| authors | Qirui Yang; Yinbo Li; Yihao Liu; Peng-Tao Jiang; Fangpu Zhang; Qihua Cheng; Huanjing Yue; Jingyu Yang |
| topic / main_theme | HDR / T02 |
| secondary_themes | T01/T02/T04/T05/X01，按下述接口使用，不制造联合系统 |
| source | [原论文/官方项目](https://arxiv.org/abs/2412.01463) |
| earliest_public_verified | 2024-12-02 |
| date_note | 已核原始日期；更早非arXiv公开材料未穷尽。 |
| publication | NeurIPS 2025 |
| source_version | v2 (2025-10-22) |
| first_covered | 2026-12-06 |
| first_canonical_card | 2026-12-06 |
| checked_on | 2026-12-06 |
| verification_scope | selected_sections_checked；方法/实验选节，非逐页全文审查 |
| independent_replication | not_performed |
| decision_key | learned-local-tone-mapping |
| system_roles | 执行 / 评价 / 训练 / 部署 |
| map_change | Bridge / Boundary refinement / Supporting evidence |
| verdict | GO-E |
| canonical_survey | [HDR/HDR_Papers_and_IQA.md](../HDR/HDR_Papers_and_IQA.md) |
| event | backfill，用户指定2024–至今HDR调研；非当日New |

## 目录

- [一句话技术命题](#一句话技术命题)
- [问题、机制与系统接口](#问题机制与系统接口)
- [证据与最强替代解释](#证据与最强替代解释)
- [前序关系与判断](#前序关系与判断)
- [核验边界与References](#核验边界与references)

## 一句话技术命题

DPRNet在低分辨率预测全局tone与局部LUT，学习差分金字塔并逐级恢复高分辨率细节。

## 问题、机制与系统接口

本工作位于 **learned-local-tone-mapping**。输入、可用参考与目标定义决定它在HDR系统里的位置；不因都包含“HDR”就与其他输入合同直接排名。

DPRNet在低分辨率预测全局tone与局部LUT，学习差分金字塔并逐级恢复高分辨率细节。

离线监督/审计与在线输入分开：§3、§4.3/Table3、§4.4–4.5；全局/局部、learned pyramid、detail enhancement分别消融；跨集及用户研究。

本轮重建的是论文接口；尚未将其接入用户设备或项目。详细的在线/离线比较见[HDR总图](../HDR/HDR_Papers_and_IQA.md#system-contracts)。Agent候选生成、重试或闭环控制若无单独实验，不从该评价/执行结果推导。

## 证据与最强替代解释

**原文局部证据：** §3、§4.3/Table3、§4.4–4.5；全局/局部、learned pyramid、detail enhancement分别消融；跨集及用户研究。

**成立条件与替代解释：** PSNR针对特定渲染目标，不能等同辐射重建；本轮未取得完整训练数据GT制作和全部端到端计时段，不继承摘要增益作为可部署结论。

对比须保留相同输入信息、数据划分、目标质量、backbone、训练/推理预算与显示条件。物理保真、感知可见差异、偏好与任务效用分开；论文作者的测试不是本次独立复现。

## 前序关系与判断

与双边网格、LUT和base/detail路线共享低分辨率决策与高分辨率执行思想（综合推断）；learned differential pyramid才是本论文需归因的具体模块。

**GO-E，价值类型为任务与工程接口。** 本轮地图改变在于把输入合同、目标、离线标签与实际用途拆开，而不是宣称这篇论文证明了HDR评价或重建的一般最优解。当前项目状态未读取，不自动替换用户现有方案。

记忆锚点：PSNR针对特定渲染目标，不能等同辐射重建。

## 核验边界与References

- [原始来源](https://arxiv.org/abs/2412.01463)；读取范围见元数据与证据段。
- [HDR文献地图](../HDR/HDR_Papers_and_IQA.md)。
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
- 2026-12-06：历史研究补卡，保留旧覆盖与最早日期缺口；未知日为null，不用较晚arXiv上传替代正式早期公开。
