---
canonical_id: "arxiv-2602.04814"
title: "X2HDR: HDR Image Generation in a Perceptually Uniform Space"
authors: "Ronghuan Wu; Wanchao Su; Kede Ma; Jing Liao; Rafał K. Mantiuk"
first_public: "2026-02-04"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "NeurIPS 2026 spotlight"
current_version: "v2 2026-10-28"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T02"
secondary_themes: ["T03", "X01"]
system_roles: ["执行", "训练"]
map_change: "Supporting evidence"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2602.04814v2"
legacy_coverage_note: "旧专题将X2HDR列为相邻生成路线，但未恢复首次出现日期；本轮纠正其逐图text/RAW接口，首次规范建卡。"
---

# X2HDR: HDR Image Generation in a Perceptually Uniform Space

## 一句话与裁决

**技术命题：** 以PU21/PQ把HDR/RAW映射到SDR VAE可用分布，冻结VAE，仅LoRA调整denoiser；同时支持text-to-HDR和RAW-to-HDR。

**GO-E：** 证明合适表示可保留冻结VAE并支持两类生成/恢复任务；在自己的RAW或显示目标上先检查编码round-trip，不直接从结果推断未知SDR恢复能力。

## 身份、时间与核验范围

作者：Ronghuan Wu; Wanchao Su; Kede Ma; Jing Liao; Rafał K. Mantiuk。最早公开：2026-02-04；发表/收录：NeurIPS 2026 spotlight；本轮查验版本：v2 2026-10-28。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。旧专题将X2HDR列为相邻生成路线，但未恢复首次出现日期；本轮纠正其逐图text/RAW接口，首次规范建卡。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 用感知均匀HDR编码适配既有SDR VAE，支持text-to-HDR和RAW-to-HDR；输出亮度标度必须遵守所用PU21/PQ与数据合同。

**输入/输出：** 文本或RAW图像，按原文分任务评估；输出HDR图像。RAW输入仍包含相机线性信号，不能当作任意未知ISP后的8bit SDR。

**离线数据与监督：** 将HDR/RAW转换到PU21/PQ等感知均匀表示，冻结VAE，仅LoRA适配denoiser；比较编码通过VAE后的round-trip可恢复性。

**在线执行与控制：** 条件输入→编码域/生成latent→denoising→冻结VAE解码→逆感知编码→HDR。结果是逐图方法，没有因文本/RAW双任务而自动获得视频一致性。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与LEDiff共同复用LDR生成先验，但选择冻结VAE与编码变换而非decoder适配；与LumiVid/DiffHDR/EquivFlow处于表示层竞争。此处是综合系统比较，不宣称文献已完成同主干公平横评。

## 原文证据及实际支持的结论

§2–4及补充选段：VAE round-trip比较、文本生成与RAW重建，HDR显示器主观评价；既有encoder不必为HDR全部重训。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

PU编码与数据亮度标度相关；RAW条件不能直接当未知ISP SDR条件；生成高光仍不可独立验证；per-image方法不能从单帧质量推出视频时序。

**最小判别实验：** 固定VAE/训练集与光度尺度比较PU21、PQ、ACEScct等编码的round-trip和端到端；单独报告RAW重建与无测量文本生成。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T02；次连接：T03 / X01。
- 系统角色：执行 / 训练。
- 地图变化：Supporting evidence；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/vae-aware-hdr-representation.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2602.04814v2)。
- 核验位置：§2–4及补充选段：VAE round-trip比较、文本生成与RAW重建，HDR显示器主观评价；既有encoder不必为HDR全部重训。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
