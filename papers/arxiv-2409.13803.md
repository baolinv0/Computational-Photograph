---
canonical_id: "arxiv-2409.13803"
title: "Intrinsic Single-Image HDR Reconstruction"
authors: "Sebastian Dille; Chris Careaga; Yağız Aksoy"
first_public: "2024-09-20"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "ECCV 2024"
current_version: "v1"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T03"
secondary_themes: ["T01", "T02"]
system_roles: ["执行", "训练", "评价"]
map_change: "Supporting evidence"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2409.13803v1"
legacy_coverage_note: "本轮未查得可确定的旧首次覆盖日期；新建卡不等于论文在本轮首次公开。"
---

# Intrinsic Single-Image HDR Reconstruction

## 一句话与裁决

**技术命题：** 把单图HDR拆成shading动态范围扩张和albedo丢失颜色恢复，再组合输出；不把全部负担交给RGB端到端回归。

**GO-E：** 将结构先验带入HDR恢复且有多基准检验，适合作为高成本生成方法的确定性基线。测试中的GT增益/逐通道CRF校正必须与在线未经GT的结果分开。

## 身份、时间与核验范围

作者：Sebastian Dille; Chris Careaga; Yağız Aksoy。最早公开：2024-09-20；发表/收录：ECCV 2024；本轮查验版本：v1。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。本轮未查得可确定的旧首次覆盖日期；新建卡不等于论文在本轮首次公开。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 把单图HDR恢复的动态范围与颜色问题分开处理；目标来自HDR训练数据及评价光度合同，不是直接测得的反照率/照明分解。

**输入/输出：** 单张LDR图像；输出由扩张shading与恢复albedo组合的HDR图像。

**离线数据与监督：** 利用intrinsic decomposition中间表示，分别学习shading动态范围扩张和丢失颜色恢复，再组合输出。监督依赖学习得到的分解与HDR目标。

**在线执行与控制：** LDR→intrinsic components→shading扩张和albedo颜色恢复→重组合HDR。分解使网络针对不同误差分别建模，但分解本身仍可能误把纹理、反射与照明混淆。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与传统intrinsic image分解共享“材质×照明”的抽象；与普通RGB直接回归构成竞争路线。后续同组RDRE引用并比较IntrinsicHDR，但本轮只确认引用/同团队延续，不称RDRE直接继承本网络结构。

## 原文证据及实际支持的结论

§方法与§5/Table 1：SI-HDR、HDR-EYE、HDR-REAL、HDR-SYNTH、RAISE五集；SI-HDR优势，部分数据上竞争而非所有指标全胜；评价含GT增益与逐通道CRF校正。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

Intrinsic分解是学习推断并非可直接观测真值；GT拟合的光度/CRF对齐使指标不能直接等同在线绝对radiance精度。

**最小判别实验：** 在同数据/网络预算下比较直接RGB、intrinsic分解以及去掉GT光度校正后的结果；分解是否真正改善高光颜色而非只受益于对齐。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T03；次连接：T01 / T02。
- 系统角色：执行 / 训练 / 评价。
- 地图变化：Supporting evidence；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题综合：[HDR确定性/单图恢复路线](../HDR/HDR_Papers_and_IQA.md)；相邻生成表示比较复用[VAE专题](../surveys/vae-aware-hdr-representation.md)。本工作不因被横向比较就改归VAE表示路线。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2409.13803v1)。
- 核验位置：§方法与§5/Table 1：SI-HDR、HDR-EYE、HDR-REAL、HDR-SYNTH、RAISE五集；SI-HDR优势，部分数据上竞争而非所有指标全胜；评价含GT增益与逐通道CRF校正。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
