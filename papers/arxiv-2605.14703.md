---
canonical_id: "arxiv-2605.14703"
title: "Generating HDR Video from SDR Video"
authors: "SaiKiran Tedla; Francesco Banterle; Trevor Canham; Karanpreet Raja; David B. Lindell; Kiriakos N. Kutulakos; Jiacheng Li; Feiran Li; Daisuke Iso"
first_public: "2026-05-14"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "SIGGRAPH Asia 2026"
current_version: "v2 2026-09-02"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T03"
secondary_themes: ["T02", "T05", "X01"]
system_roles: ["执行", "训练"]
map_change: "Bridge"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2605.14703v2"
legacy_coverage_note: "旧HDR/HDR_Papers_and_IQA.md已有Generating HDR Video from SDR Video条目；首次覆盖日期未恢复，本轮补规范卡与v2证据。"
---

# Generating HDR Video from SDR Video

## 一句话与裁决

**技术命题：** MEVM从一个非线性SDR视频生成−4/0/+4EV线性SDR序列，VMM逐像素学习融合成HDR；保持VAE原生SDR域。

**GO-E：** 原生SDR VAE+曝光栈分解具明确系统价值，失败范围也提供设计边界。固定−4EV可能仍饱和，极暗区域可能全无可用信号；更多生成曝光不是更多真实测量。

## 身份、时间与核验范围

作者：SaiKiran Tedla; Francesco Banterle; Trevor Canham; Karanpreet Raja; David B. Lindell; Kiriakos N. Kutulakos; Jiacheng Li; Feiran Li; Daisuke Iso。最早公开：2026-05-14；发表/收录：SIGGRAPH Asia 2026；本轮查验版本：v2 2026-09-02。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。旧HDR/HDR_Papers_and_IQA.md已有Generating HDR Video from SDR Video条目；首次覆盖日期未恢复，本轮补规范卡与v2证据。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 让视频生成器保留原生SDR表示，通过生成线性多曝光序列再融合获得HDR；避免要求VAE直接容纳完整HDR长尾。

**输入/输出：** 单个非线性SDR视频；输出−4/0/+4 EV三路线性SDR视频及融合HDR。输入并非三次真实曝光采集。

**离线数据与监督：** MEVM学习多曝光视频生成，VMM学习逐像素融合；在Stuttgart/UBC多输入曝光、用户研究和补充材料比较latent merge、普通DeepHDR及VMM。

**在线执行与控制：** 一个SDR clip→MEVM生成三路曝光clip→VMM像素融合→HDR。生成阶段约三倍tokens，不能只报告最后fusion的轻量成本。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与Bracket Diffusion共享“复用LDR先验生成曝光栈”抽象，与LumiVid/DiffHDR直接HDR编码是竞争系统接口；本次不从时间顺序推定直接继承。

## 原文证据及实际支持的结论

§3–5、补充S2.3/S2.6：Stuttgart/UBC多输入曝光、用户研究；latent merge/普通DeepHDR/VMM对照；明确呈现三曝光范围、快速运动/切镜和VAE细节损失。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

合成bracket不是实测bracket；3倍tokens/更多显存；固定−4EV仍可饱和、极暗处可能无可用生成信号；仅短clip不能代表长视频稳定。

**最小判别实验：** 固定总tokens与denoiser预算，对比三曝光生成、直接HDR编码、单曝光多样本；加入切镜、快速运动、长clip，分开评估时序稳定与细节保真。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T03；次连接：T02 / T05 / X01。
- 系统角色：执行 / 训练。
- 地图变化：Bridge；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/blind-video-inverse-tone-mapping.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2605.14703v2)。
- 核验位置：§3–5、补充S2.3/S2.6：Stuttgart/UBC多输入曝光、用户研究；latent merge/普通DeepHDR/VMM对照；明确呈现三曝光范围、快速运动/切镜和VAE细节损失。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
