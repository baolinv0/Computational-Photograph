---
canonical_id: "arxiv-2405.14304"
title: "Bracket Diffusion: HDR Image Generation by Consistent LDR Denoising"
authors: "Mojtaba Bemana; Thomas Leimkühler; Karol Myszkowski; Hans-Peter Seidel; Tobias Ritschel"
first_public: "2024-05-23"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "Eurographics / Computer Graphics Forum 2025"
current_version: "v2 2025-03-18"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T03"
secondary_themes: ["T02", "T01", "X01"]
system_roles: ["执行", "训练"]
map_change: "Bridge"
verdict: "PROBE"
source_url: "https://arxiv.org/abs/2405.14304v2"
legacy_coverage_note: "本轮在registry未找到对应规范卡；精确首次主题覆盖日未确认，保留null。"
---

# Bracket Diffusion: HDR Image Generation by Consistent LDR Denoising

## 一句话与裁决

**技术命题：** 并行运行多个冻结LDR扩散过程，对共享曝光范围施加一致性项，再合成HDR；复用SDR先验而无需大规模HDR重训。

**PROBE：** 为复用SDR先验提供清楚的系统接口，但多链成本与未观测高光真实性仍需具体任务验证。不能将曝光自洽单独视为正确辐射的证据。

## 身份、时间与核验范围

作者：Mojtaba Bemana; Thomas Leimkühler; Karol Myszkowski; Hans-Peter Seidel; Tobias Ritschel。最早公开：2024-05-23；发表/收录：Eurographics / Computer Graphics Forum 2025；本轮查验版本：v2 2025-03-18。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。本轮在registry未找到对应规范卡；精确首次主题覆盖日未确认，保留null。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 复用既有LDR扩散模型生成相互一致的多曝光图像并组合成HDR；可用于无条件/有条件生成和LDR→HDR。目标是生成可重曝光内容，不是补拍真实测量。

**输入/输出：** 生成条件/文本或一个LDR观测，配合选定曝光档位；输出合成LDR曝光栈与融合HDR。

**离线数据与监督：** 核心复用已训练LDR扩散过程，通过跨曝光一致性耦合采样；不要求把整个生成器重新训练成HDR原生模型。具体基础生成器/条件设定沿原文实验保持，不将全部实验混为同一输入合同。

**在线执行与控制：** 为多个曝光运行并行去噪链，在共有可见曝光范围约束对应辐射一致性，再合成为HDR。曝光数量是预算与内容覆盖的控制量。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与摄影中的真实bracketing共享“多曝光对齐后融合”的表示结构，但生成栈不增加独立场景观测。与Tedla等2026视频生成曝光栈属于共同抽象机制；仅凭先后不作直接方法继承判断。

## 原文证据及实际支持的结论

原文方法、Table 2–5及§7：兼容有条件/无条件和LDR2HDR；比较曝光数与重曝光后一致性；增加曝光数并非总提升恢复。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

曝光栈由模型生成，不增加独立场景测量；多采样链的时间/显存随brackets增长；一致性不足以证明实际radiance正确。

**最小判别实验：** 固定总denoiser调用预算比较一条HDR生成链、多曝光链以及增加单链采样数；分别报告重曝光一致性、已有像素保真、未见高光结构和完整耗时。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T03；次连接：T02 / T01 / X01。
- 系统角色：执行 / 训练。
- 地图变化：Bridge；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/vae-aware-hdr-representation.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2405.14304v2)。
- 核验位置：原文方法、Table 2–5及§7：兼容有条件/无条件和LDR2HDR；比较曝光数与重曝光后一致性；增加曝光数并非总提升恢复。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
