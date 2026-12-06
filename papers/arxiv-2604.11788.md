---
canonical_id: "arxiv-2604.11788"
title: "HDR Video Generation via Latent Alignment with Logarithmic Encoding (LumiVid)"
authors: "Naomi Ken Korem; Mohamed Oumoumad; Omer Hagage; Amir Gam; Matan Ben Yosef; Harel Cain; Urska Jelercic; Ofir Bibi; Yaron Inger; Or Patashnik; Daniel Cohen-Or"
first_public: "2026-04-13"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "arXiv preprint"
current_version: "v2 2026-10-07; v1 2026-04-13 also checked"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T02"
secondary_themes: ["T03", "T05", "X01"]
system_roles: ["数据", "执行", "训练"]
map_change: "Boundary refinement"
verdict: "GO-E"
source_url: "https://arxiv.org/abs/2604.11788v2"
legacy_coverage_note: "旧HDR总索引及至少2026-11-12表示专题已覆盖LumiVid；精确首覆盖日未恢复。旧记录“LumiVid=LogC3”仅对应v1。"
---

# HDR Video Generation via Latent Alignment with Logarithmic Encoding (LumiVid)

## 一句话与裁决

**技术命题：** 当前v2用ACEScct表示、冻结LTX-2.5 VAE/DiT、dual-canvas rank128 LoRA和camera-mimicking退化；只需SDR视频输入。v1才是LogC3。

**GO-E：** 完整纯视频转换系统、现实素材评价与清晰的VAE适配策略有工程价值。本轮主要是纠正既有地图版本状态，v2更新发生于10月，不能算12月新增研究。

## 身份、时间与核验范围

作者：Naomi Ken Korem; Mohamed Oumoumad; Omer Hagage; Amir Gam; Matan Ben Yosef; Harel Cain; Urska Jelercic; Ofir Bibi; Yaron Inger; Or Patashnik; Daniel Cohen-Or。最早公开：2026-04-13；发表/收录：arXiv preprint；本轮查验版本：v2 2026-10-07; v1 2026-04-13 also checked。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。旧HDR总索引及至少2026-11-12表示专题已覆盖LumiVid；精确首覆盖日未恢复。旧记录“LumiVid=LogC3”仅对应v1。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 以适合预训练视频latent的HDR表示，用轻量adapter把普通SDR视频转换为HDR；纯视频条件避免要求用户提供文字。

**输入/输出：** 单个SDR视频clip；输出HDR视频。目标HDR亮度/颜色来自合成HDRI及ARRI评价合同，不是唯一可测的真实场景radiance。

**离线数据与监督：** v2使用ACEScct，冻结LTX-2.5 VAE/DiT、dual-canvas rank128 LoRA；约300合成HDRI orbit clips，camera-mimicking退化，5000训练步。多项配方同时更新，不存在只改编码的版本因果实验。

**在线执行与控制：** SDR视频→输入/输出双canvas条件latent→LoRA视频生成→ACEScct解码与逆变换→HDR。ARRI50段有HDR GT但SDR由forward tone mapping合成；YouTube66段真实SDR无HDR GT。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与DiffHDR/X2HDR/EquivFlow是表示与条件合同的竞争关系。Dark Matters明确以LumiVid的LogC3为前序对照，但其结果没有检验当前ACEScct v2。不可将旧对照作为当前版本被击败的证据。

## 原文证据及实际支持的结论

v1§3/表1/表4与v2§3/4、官方项目方法逐项对照：表示、backbone/训练配方已变；v2约300合成HDRI orbit clips训练；ARRI50段有GT但SDR合成，YouTube66段无GT。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

不能拿v1 LogC3比较结果推出v2 ACEScct优劣；真实SDR无GT分数和偏好不等于实际radiance正确；未见整套手机E2E成本。

**最小判别实验：** 同LTX主干/adapter/训练数据分别用LogC3与ACEScct，并加PU21或Log-Gamma；同时报告VAE round-trip、视频时序和真实无GT显示偏好。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T02；次连接：T03 / T05 / X01。
- 系统角色：数据 / 执行 / 训练。
- 地图变化：Boundary refinement；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/vae-aware-hdr-representation.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。

## 版本纠错轨迹

- v1首次公开2026-04-13；本轮重读§3、Table 1/4，使用LogC3。
- v2于2026-10-07更新；本轮重读§3–4并交叉核官方项目，当前使用ACEScct及LTX-2.5/dual-canvas配方。
- 旧卡或专题若将LogC3无版本地描述为当前LumiVid，应保留历史备注后改正；并非删除原先正确的v1事实。
- 本轮核验覆盖编码、backbone与训练合同，未宣称逐项审完全部表格/数据变化。

补充原始来源：[v1](https://arxiv.org/abs/2604.11788v1) · [官方项目](https://hdr-lumivid.github.io/)

## 原始来源

- [论文原始材料](https://arxiv.org/abs/2604.11788v2)。
- 核验位置：v1§3/表1/表4与v2§3/4、官方项目方法逐项对照：表示、backbone/训练配方已变；v2约300合成HDRI orbit clips训练；ARRI50段有GT但SDR合成，YouTube66段无GT。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
