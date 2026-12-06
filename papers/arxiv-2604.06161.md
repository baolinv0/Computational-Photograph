---
canonical_id: "arxiv-2604.06161"
title: "DiffHDR: Re-Exposing LDR Videos with Video Diffusion Models"
authors: "Zhengming Yu; Li Ma; Mingming He; Leo Isikdogan; Yuancheng Xu; Dmitriy Smirnov; Pablo Salamanca; Dao Mi; Pablo Delgado; Ning Yu; Julien Philip; Xin Li; Wenping Wang; Paul Debevec"
first_public: "2026-04-07"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "ECCV 2026"
current_version: "v3 2026-08-31"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T03"
secondary_themes: ["T02", "T05", "X01"]
system_roles: ["数据", "执行", "训练"]
map_change: "Bridge"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2604.06161v3"
legacy_coverage_note: "旧HDR总索引及至少2026-11-12的表示专题已覆盖DiffHDR；精确首次覆盖日期未恢复，保留null，本轮更新v3原文核验。"
---

# DiffHDR: Re-Exposing LDR Videos with Video Diffusion Models

## 一句话与裁决

**技术命题：** Log-Gamma编码HDR后在Wan视频latent中做高光/暗部radiance inpainting，支持文本/参考条件；HDRI渲染相机运动视频补训练数据。

**GO-E：** 为视频恢复与可控生成给出完整接口和数据制作方法；收益依赖14B主干、合成数据与训练，不应全部归因于Log-Gamma。真实无GT案例支持可用性展示，不确证真实radiance。

## 身份、时间与核验范围

作者：Zhengming Yu; Li Ma; Mingming He; Leo Isikdogan; Yuancheng Xu; Dmitriy Smirnov; Pablo Salamanca; Dao Mi; Pablo Delgado; Ning Yu; Julien Philip; Xin Li; Wenping Wang; Paul Debevec。最早公开：2026-04-07；发表/收录：ECCV 2026；本轮查验版本：v3 2026-08-31。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。旧HDR总索引及至少2026-11-12的表示专题已覆盖DiffHDR；精确首次覆盖日期未恢复，保留null，本轮更新v3原文核验。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 将LDR视频的高光/暗部缺失视作radiance inpainting，以预训练视频生成先验补全；支持文本、mask及参考条件。

**输入/输出：** LDR视频及可选文本/参考/区域条件；输出可重曝光HDR视频。控制接口包含生成条件，并非只改固定曲线。

**离线数据与监督：** 约800 HDRI渲染为5400段81帧相机运动视频，结合相应退化构造监督。Log-Gamma编码后用冻结Wan2.1-VACE-14B主干/视频VAE、rank32 LoRA适配；DiT BF16而VAE FP32以减banding。

**在线执行与控制：** 输入视频与条件→Log-Gamma latent条件化radiance inpainting→解码/逆编码→HDR视频。模型采样、VAE、颜色变换和视频读写成本分别计算。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与LumiVid同属复用视频latent先验的竞争路线；DiffHDR强调radiance inpainting及多条件接口，LumiVid当前v2为ACEScct与纯视频转换。不要据相近公开时间判定继承。与HDRI视频合成的数据构建有关联。

## 原文证据及实际支持的结论

§3.1、§4.1/4.2及颜色编码消融：约800 HDRI→5400段81帧训练序列；Wan2.1-VACE-14B冻结+rank32 LoRA；synthetic/cinema/真实无GT视频评估；BF16 DiT、FP32 VAE避免banding。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

HDRI相机运动不是完整动态物体GT；真实无GT视频的MUSIQ/CLIPIQA等不证明保真；14B模型和多步采样无手机部署证明。

**最小判别实验：** 相同HDRI母图与motion split上，对比无生成回归、不同编码、相同LoRA预算；再在真实物体运动/遮挡上检验时序，因为相机绕静态环境图不能提供这类GT。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T03；次连接：T02 / T05 / X01。
- 系统角色：数据 / 执行 / 训练。
- 地图变化：Bridge；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/vae-aware-hdr-representation.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://arxiv.org/abs/2604.06161v3)。
- 核验位置：§3.1、§4.1/4.2及颜色编码消融：约800 HDRI→5400段81帧训练序列；Wan2.1-VACE-14B冻结+rank32 LoRA；synthetic/cinema/真实无GT视频评估；BF16 DiT、FP32 VAE避免banding。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
