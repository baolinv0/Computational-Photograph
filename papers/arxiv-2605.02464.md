---
canonical_id: "arxiv-2605.02464"
title: "ExpoCM: Exposure-Aware One-Step Generative Single-Image HDR Reconstruction"
authors: "Aoyu Liu; Zhen Liu; Ziyi Wang; Dian Chen; Bing Zeng; Shuaicheng Liu"
first_public: "2026-05-04"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "CVPR 2026"
current_version: "v1"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T03"
secondary_themes: ["T02", "X01"]
system_roles: ["执行", "训练", "部署"]
map_change: "Engineering maturity"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2605.02464v1"
legacy_coverage_note: "本轮没有恢复确切旧首次覆盖日；新建canonical卡是历史回填，不计为本轮新论文。"
---

# ExpoCM: Exposure-Aware One-Step Generative Single-Image HDR Reconstruction

## 一句话与裁决

**技术命题：** 按过曝/欠曝/可靠区域构造不同consistency trajectory，一步同时补饱和、抑暗噪、保结构，并用亮度/色度分离损失。

**GO-E：** 区域分配和一步生成的工程组合值得纳入，但关键增量主要是uniform到two-mask，third mask及loss权重是较小增量。三mask并非所有指标最优。

## 身份、时间与核验范围

作者：Aoyu Liu; Zhen Liu; Ziyi Wang; Dian Chen; Bing Zeng; Shuaicheng Liu。最早公开：2026-05-04；发表/收录：CVPR 2026；本轮查验版本：v1。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。本轮没有恢复确切旧首次覆盖日；新建canonical卡是历史回填，不计为本轮新论文。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 将单图生成式HDR恢复压到一步，同时按不同曝光区域分配恢复行为；目标来自HDR配对监督。

**输入/输出：** 单张LDR和从输入得到的过曝/欠曝/可靠区域mask；输出HDR。mask不是新增观测。

**离线数据与监督：** 以exposure-aware consistency trajectories区分区域，配合亮度/色度分离与曝光权重损失；主要证据来自HDR-REAL、HDR-EYE、AIM2025及trajectory/loss消融。

**在线执行与控制：** 从输入得到区域条件→一步consistency网络同时补高光、处理暗部并保持可靠结构→HDR。一步指模型采样结构，不抹去预处理、颜色恢复与其他系统成本。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与普通consistency model共享轨迹蒸馏/一步生成思路；曝光mask是任务化约束。与轻量确定性GM/LUT回归构成效率竞争，不能只与1000-step DDPM比较便断言最实用。

## 原文证据及实际支持的结论

§方法/§4及Table2/3：HDR-REAL/HDR-EYE/AIM2025；uniform→two-mask是主要收益，three-mask额外提高部分指标，曝光加权颜色loss增量较小。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

相对1000-step DDPM/50-step DDIM的巨大加速不能等同胜过强轻量回归；PSNR-μ与L*a*b*指标不是HDR显示全协议；原文三mask并非每个指标均最好。

**最小判别实验：** 相同训练集下与轻量回归、one-step无mask及two-mask对照，匹配推理预算；同时量化保真、色差、主观HDR显示与完整延迟。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T03；次连接：T02 / X01。
- 系统角色：执行 / 训练 / 部署。
- 地图变化：Engineering maturity；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题综合：[HDR确定性/单图恢复路线](../HDR/HDR_Papers_and_IQA.md)；相邻生成表示比较复用[VAE专题](../surveys/vae-aware-hdr-representation.md)。本工作不因被横向比较就改归VAE表示路线。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2605.02464v1)。
- 核验位置：§方法/§4及Table2/3：HDR-REAL/HDR-EYE/AIM2025；uniform→two-mask是主要收益，three-mask额外提高部分指标，曝光加权颜色loss增量较小。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
