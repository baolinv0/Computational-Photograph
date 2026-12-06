---
canonical_id: "arxiv-2609.13135"
title: "Recurrent Dynamic Range Extension"
authors: "Sebastian Dille; Keru Fu; S. Mahdi H. Miangoleh; Yağız Aksoy"
first_public: "2026-09-11"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "SIGGRAPH Asia 2026"
current_version: "v1"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T03"
secondary_themes: ["T01", "T02", "X01"]
system_roles: ["执行", "训练"]
map_change: "New route"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2609.13135v1"
legacy_coverage_note: "未恢复旧首次覆盖日期；本轮读原文选段并首次规范建卡。"
---

# Recurrent Dynamic Range Extension

## 一句话与裁决

**技术命题：** 学习线性输入[0,1]→[0,2]的单EV扩张，重归一后循环推理；用RAW训练数据和Memory Replay稳定多轮扩张。

**GO-E：** 任务分解降低线性radiance长尾优化难度，适合作为大生成器竞争基线。错误会递归积累，超出已有信息的EV仍由先验产生。

## 身份、时间与核验范围

作者：Sebastian Dille; Keru Fu; S. Mahdi H. Miangoleh; Yağız Aksoy。最早公开：2026-09-11；发表/收录：SIGGRAPH Asia 2026；本轮查验版本：v1。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。未恢复旧首次覆盖日期；本轮读原文选段并首次规范建卡。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 把无界HDR回归拆成有界单EV扩张，反复执行得到更大数值范围；New route指本次历史地图补齐，非12月首发通知。

**输入/输出：** 线性化、归一到[0,1]的单图；单步预测[0,2]，归一化后可继续循环；最终输出HDR估计。

**离线数据与监督：** 用RAW数据学习有界单步任务，并将Memory Replay用于纠正前步预测误差，提高多步递归稳定性；原文明确借用NLP中的Memory Replay思想。

**在线执行与控制：** 线性输入→一EV扩张→重归一化→重复扩张→拼回HDR尺度。循环次数是计算与扩张幅度控制，并不能解释为传感器实际增加同等动态范围。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

原文引用并比较同团队IntrinsicHDR；两者从可解释分解到可重复执行的有界表示，是团队研究延续，未确认网络结构直接继承。Memory Replay有明确跨领域前序，不能作为从零原创记忆机制。

## 原文证据及实际支持的结论

原文Introduction/Method、实验选段：有界单步目标使线性训练可行，减少长尾radiance直接回归困难；同一SFU团队从IntrinsicHDR转向可重复执行表示。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

新增EV依旧来自先验，重复扩张也会累积颜色/高光错误；不应把循环次数直接视为真实新增传感器动态范围。

**最小判别实验：** 同RAW/网络预算比较直接全范围回归、逐EV无Replay、逐EV带Replay；按循环数报告误差增长而非只报最终最优点。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T03；次连接：T01 / T02 / X01。
- 系统角色：执行 / 训练。
- 地图变化：New route；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题综合：[HDR确定性/单图恢复路线](../HDR/HDR_Papers_and_IQA.md)；相邻生成表示比较复用[VAE专题](../surveys/vae-aware-hdr-representation.md)。本工作不因被横向比较就改归VAE表示路线。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2609.13135v1)。
- 核验位置：原文Introduction/Method、实验选段：有界单步目标使线性训练可行，减少长尾radiance直接回归困难；同一SFU团队从IntrinsicHDR转向可重复执行表示。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
