---
canonical_id: "arxiv-2412.14456"
title: "LEDiff: Latent Exposure Diffusion for HDR Generation"
authors: "Chao Wang; Zhihao Xia; Thomas Leimkühler; Karol Myszkowski; Xuaner Zhang"
first_public: "2024-12-19"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "CVPR 2025"
current_version: "v2 2025-01-06"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T03"
secondary_themes: ["T02", "T04", "X01"]
system_roles: ["执行", "训练", "评价"]
map_change: "New route"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2412.14456v2"
legacy_coverage_note: "本轮未恢复确切旧首次覆盖日；2024年首传、2025年会议，均作为历史回填。"
---

# LEDiff: Latent Exposure Diffusion for HDR Generation

## 一句话与裁决

**技术命题：** 在既有LDR latent内分开学习高光和暗部曝光扩张，融合latent并微调VAE decoder输出HDR，保留预训练encoder坐标。

**GO-E：** 表示与decoder适配的系统贡献和HDR显示偏好实验有价值；不能因用户更偏好或patch-FID更好就认为真实消失细节被恢复。

## 身份、时间与核验范围

作者：Chao Wang; Zhihao Xia; Thomas Leimkühler; Karol Myszkowski; Xuaner Zhang。最早公开：2024-12-19；发表/收录：CVPR 2025；本轮查验版本：v2 2025-01-06。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。本轮未恢复确切旧首次覆盖日；2024年首传、2025年会议，均作为历史回填。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 借助LDR生成模型的latent先验，分别解决暗部和高光曝光范围，再生成HDR；本卡的New route指历史地图补齐的路线，不是本轮新研究通知。

**输入/输出：** 单张LDR图像；latent中的曝光分支及融合控制；输出HDR图像。

**离线数据与监督：** 保持预训练encoder坐标，训练/适配高光和暗部denoising分支，融合曝光latent后微调VAE decoder以输出HDR。不能概括成全VAE冻结。

**在线执行与控制：** 编码LDR→分别生成曝光latent→融合→HDR decoder→按论文方案与可靠输入融合。后处理blend提供输入保持，但不是采样每一步的测量锚定。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与Bracket Diffusion共享曝光分解思想，区别在latent分支学习和decoder适配；当前核验不足以据时间先后声称直接继承。UniHDR原文明确把LEDiff后验输入融合列为前序，并将采样中线性化测量锚定与它区分。

## 原文证据及实际支持的结论

原文§3–6/Table 1–3：SI-HDR、HDR-VDP3、经多种TMO后的patch-FID；20人HDR屏幕1200次成对偏好；decoder和denoiser微调消融。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

偏好/FID是生成自然度证据，不是丢失细节真实性；作者明确未模拟输入噪声和压缩伪影；后验融合输入和生成结果的合同与强测量一致性不同。

**最小判别实验：** 同denoiser/data下比较冻结与微调decoder，再单独比较最终blend与每步约束；把视觉自然度、可靠区像素误差和裁剪高光误差分开。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T03；次连接：T02 / T04 / X01。
- 系统角色：执行 / 训练 / 评价。
- 地图变化：New route；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/vae-aware-hdr-representation.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2412.14456v2)。
- 核验位置：原文§3–6/Table 1–3：SI-HDR、HDR-VDP3、经多种TMO后的patch-FID；20人HDR屏幕1200次成对偏好；decoder和denoiser微调消融。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
