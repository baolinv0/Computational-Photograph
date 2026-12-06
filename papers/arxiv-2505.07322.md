---
canonical_id: "arxiv-2505.07322"
title: "RealRep: Generalized SDR-to-HDR Conversion via Attribute-Disentangled Representation Learning"
authors: "Li Xu; Siqi Wang; Kepeng Xu; Gang He; Lin Zhang; Weiran Wang; Yu-Wing Tai"
first_public: "2025-05-12"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "AAAI 2026"
current_version: "v4 2026-05-15; title changed from Style Disentangled Representation Learning"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T02"
secondary_themes: ["T03", "T05"]
system_roles: ["执行", "训练"]
map_change: "Boundary refinement"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2505.07322v4"
legacy_coverage_note: "旧HDR/HDR_Papers_and_IQA.md已有RealRep条目，首次覆盖日未恢复。v1标题Style Disentangled、当前v4为Attribute-Disentangled，归并为同论文。"
---

# RealRep: Generalized SDR-to-HDR Conversion via Attribute-Disentangled Representation Learning

## 一句话与裁决

**技术命题：** 将亮度/色度退化属性分开表征，用对比负样本学习退化，再以控制归一化调节全局/局部HDR映射。

**GO-E：** 有明确的domain-generalization接口与HDRTV基准支持，作为昂贵视频生成的回归竞争项保留。不能把attribute disentanglement等同真实TMO可辨识性或跨相机标定。

## 身份、时间与核验范围

作者：Li Xu; Siqi Wang; Kepeng Xu; Gang He; Lin Zhang; Weiran Wang; Yu-Wing Tai。最早公开：2025-05-12；发表/收录：AAAI 2026；本轮查验版本：v4 2026-05-15; title changed from Style Disentangled Representation Learning。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。旧HDR/HDR_Papers_and_IQA.md已有RealRep条目，首次覆盖日未恢复。v1标题Style Disentangled、当前v4为Attribute-Disentangled，归并为同论文。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 从不同退化/渲染风格的SDR转换到目标显示HDR，提高未见SDR退化下的泛化；目标主要为HDRTV的PQ/BT.2020合同。

**输入/输出：** SDR图/视频帧；不提供真实TMO标识；输出目标HDR。学习的属性表征是映射条件，并非物理相机曲线的唯一估计。

**离线数据与监督：** 分离亮度与色度退化属性，借助对比式正负样本学习表征，以条件归一化调节global/local映射。原文对照多视图特征、ResNet分类+LSNet及模块去除。

**在线执行与控制：** SDR→属性特征→条件化全局/局部映射→HDR。无需把所有SDR都假设成固定反gamma，但仍受训练退化族与HDR显示数据分布约束。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与固定退化回归竞争；与ReITM同样处理未知成像/渲染差异，但一个显式表征输入属性、另一个通过多TMO训练边缘化。该关系为综合推断，不作后者继承前者的主张。

## 原文证据及实际支持的结论

原文实验/Table1–6：HDRTV4K已知退化、HDRTV1K未见退化；对比多视图表征和global/local mapping、简单ResNet分类+LSNet。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

未知退化泛化局限于所测HDRTV基准；显示参考PQ/BT.2020目标与scene-linear辐射恢复有不同合同；跨相机物理校准/在线时序尚非论文证明。

**最小判别实验：** 固定训练退化与样本量，对比无属性条件、简单退化分类条件、解耦表征；将未见曲线、未见源视频与未见设备分别留出。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T02；次连接：T03 / T05。
- 系统角色：执行 / 训练。
- 地图变化：Boundary refinement；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/blind-video-inverse-tone-mapping.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2505.07322v4)。
- 核验位置：原文实验/Table1–6：HDRTV4K已知退化、HDRTV1K未见退化；对比多视图表征和global/local mapping、简单ResNet分类+LSNet。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
