# Real-Time Scene-Adaptive Tone Mapping for High-Dynamic Range Object Detection

## 元数据

| 字段 | 记录 |
|---|---|
| id | `arxiv-2608.30400` |
| authors | Gongzhe Li; Linwei Qiu; Peibei Cao; Fengying Xie; Xiangyang Ji; Qilin Sun |
| topic / main_theme | HDR / T01 |
| secondary_themes | T01/T02/T04/T05/X01，按下述接口使用，不制造联合系统 |
| source | [原论文/官方项目](https://proceedings.neurips.cc/paper_files/paper/2025/hash/8c83381162f247df48f101b3aaa7c440-Abstract-Conference.html) |
| earliest_public_verified | null |
| date_note | 最迟NeurIPS2025已公开；arXiv首传2026-08-31是晚上传，不是首次研究公开 |
| publication | NeurIPS 2025 |
| source_version | NeurIPS2025 official paper; arXiv v1 metadata |
| first_covered | 2026-09-03 |
| first_canonical_card | 2026-12-06 |
| checked_on | 2026-12-06 |
| verification_scope | selected_sections_checked；方法/实验选节，非逐页全文审查 |
| independent_replication | not_performed |
| decision_key | task-oriented-hdr-rendering |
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

HDR RAW→神经光度归一化→无bias、尺度等变局部tone mapper→检测器；用检测损失学习，支持冻结大部分检测器迁移。

## 问题、机制与系统接口

本工作位于 **task-oriented-hdr-rendering**。输入、可用参考与目标定义决定它在HDR系统里的位置；不因都包含“HDR”就与其他输入合同直接排名。

HDR RAW→神经光度归一化→无bias、尺度等变局部tone mapper→检测器；用检测损失学习，支持冻结大部分检测器迁移。

离线监督/审计与在线输入分开：原NeurIPS2025全文§4、Tables1–6、§4.4；RoD及同sensor的RhoVision；Jetson AGX Orin FP16硬件原型，4096×2160 Lite报告22ms。

本轮重建的是论文接口；尚未将其接入用户设备或项目。详细的在线/离线比较见[HDR总图](../HDR/HDR_Papers_and_IQA.md#system-contracts)。Agent候选生成、重试或闭环控制若无单独实验，不从该评价/执行结果推导。

## 证据与最强替代解释

**原文局部证据：** 原NeurIPS2025全文§4、Tables1–6、§4.4；RoD及同sensor的RhoVision；Jetson AGX Orin FP16硬件原型，4096×2160 Lite报告22ms。

**成立条件与替代解释：** RhoVision为同传感器不同场景而非跨传感器验证；模型/处理链计时不能扩大为含采集、显示、编码的总产品时延；检测提升不是摄影偏好。

对比须保留相同输入信息、数据划分、目标质量、backbone、训练/推理预算与显示条件。物理保真、感知可见差异、偏好与任务效用分开；论文作者的测试不是本次独立复现。

## 前序关系与判断

与Neural Exposure Fusion是同一任务目标的竞争接口：前者输出任务友好渲染，后者融合任务特征。与Dem2TA互补，不把下游目标混同摄影偏好。

**GO-E，价值类型为任务与工程接口。** 本轮地图改变在于把输入合同、目标、离线标签与实际用途拆开，而不是宣称这篇论文证明了HDR评价或重建的一般最优解。当前项目状态未读取，不自动替换用户现有方案。

记忆锚点：RhoVision为同传感器不同场景而非跨传感器验证。

## 核验边界与References

- [原始来源](https://proceedings.neurips.cc/paper_files/paper/2025/hash/8c83381162f247df48f101b3aaa7c440-Abstract-Conference.html)；读取范围见元数据与证据段。
- [HDR文献地图](../HDR/HDR_Papers_and_IQA.md)。
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
- 2026-12-06：历史研究补卡，保留旧覆盖与最早日期缺口；未知日为null，不用较晚arXiv上传替代正式早期公开。
