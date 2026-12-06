---
canonical_id: "doi-10.1109-ICCV51701.2025.01629"
title: "HDR Image Generation via Gain Map Decomposed Diffusion"
authors: "Yuanshen Guan; Ruikang Xu; Yinuo Liao; Mingde Yao; Lizhi Wang; Zhiwei Xiong"
first_public: null
first_public_note: "ICCV2025 official accepted proceedings checked; earlier project/preprint date not resolved."
publication: "ICCV 2025"
current_version: "CVF accepted paper"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T02"
secondary_themes: ["T03", "T05", "X01"]
system_roles: ["目标", "数据", "执行", "训练"]
map_change: "Bridge"
verdict: "PROBE"
source_url: "https://openaccess.thecvf.com/content/ICCV2025/papers/Guan_HDR_Image_Generation_via_Gain_Map_Decomposed_Diffusion_ICCV_2025_paper.pdf"
legacy_coverage_note: "旧HDR/HDR_Papers_and_IQA.md已有GM-Diffusion阅读条目；首次覆盖日期未恢复，本轮仅首次规范建卡。"
---

# HDR Image Generation via Gain Map Decomposed Diffusion

## 一句话与裁决

**技术命题：** 将HDR生成拆成SDR base和像素对齐gain map；先LoRA适配VAE作SDR→GM预测器，经亮度/色域退化回到SDR作无HDR-GT监督，构造Text–SDR–GM伪三元组，再训练条件GM diffusion并与原SD生成器联合输出。

**PROBE：** 伪目标与表示兼容性值得保留；无真实HDR标签降低数据门槛，同时把评价重点转移到所构造目标是否符合显示/任务需求。不能写成“整条pipeline冻结VAE”。

## 身份、时间与核验范围

作者：Yuanshen Guan; Ruikang Xu; Yinuo Liao; Mingde Yao; Lizhi Wang; Zhiwei Xiong。最早公开：具体日期未核定；仅确认会议/官方来源，禁止猜测首传日；发表/收录：ICCV 2025；本轮查验版本：CVF accepted paper。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。旧HDR/HDR_Papers_and_IQA.md已有GM-Diffusion阅读条目；首次覆盖日期未恢复，本轮仅首次规范建卡。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 让HDR生成与SDR生态兼容，将高动态范围资产分成SDR base及像素对齐gain map；HDR目标由逆向退化/重建约束构造，而非实测HDR监督。

**输入/输出：** 文本条件或SDR基础图；输出SDR图与GM，再组合得到HDR。两层表示需保留相同空间对应及色彩合同。

**离线数据与监督：** 第一阶段LoRA微调VAE为SDR→GM预测器；SDR+预测GM→HDR→亮度压缩/色域缩减→重建SDR，形成不依赖HDR GT的训练。随后从MSCOCO生成Text–SDR–GM伪三元组，训练以SDR图拼接为条件的GM扩散器。

**在线执行与控制：** 文本先驱动原SDR生成器，conditional GM denoiser按同一SDR生成对齐gain map，组合形成HDR；也评估SDR上转换。数据生成器、SDR generator和GM generator的训练状态应分别记录。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与GMNet/FastGaMer共享SDR+gain map的双层表示，GMNet侧重有监督转换、本文侧重生成与伪目标；共同机制不自动等于彼此直接继承。与HDR母数据驱动的方法竞争时须独立看目标质量。

## 原文证据及实际支持的结论

原文Fig3/§3.2–3.3、§实验/Table1–3：构造数据时VAE确有LoRA微调；生成用SDR+GM分解、concatenation保持空间对应；SD生成质量、人类评价与HDRTV1K上转换；brightness-aware/gamut-constrained消融。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

没有真实HDR监督的数据构造是设计的HDR目标，不是实测scene-radiance GT；HDRTV1K数值不证明一般摄影高光真实性。

**最小判别实验：** 在固定SDR base和denoiser预算下，用实测/显示参考GM、论文伪GM、简单解析GM分别训练；看收益来自表示、目标分布还是生成器容量。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T02；次连接：T03 / T05 / X01。
- 系统角色：目标 / 数据 / 执行 / 训练。
- 地图变化：Bridge；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/vae-aware-hdr-representation.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://openaccess.thecvf.com/content/ICCV2025/papers/Guan_HDR_Image_Generation_via_Gain_Map_Decomposed_Diffusion_ICCV_2025_paper.pdf)。
- 核验位置：原文Fig3/§3.2–3.3、§实验/Table1–3：构造数据时VAE确有LoRA微调；生成用SDR+GM分解、concatenation保持空间对应；SD生成质量、人类评价与HDRTV1K上转换；brightness-aware/gamut-constrained消融。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
