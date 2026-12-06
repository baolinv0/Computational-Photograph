---
id: "arxiv-2504.07667"
title: "S2R-HDR: A Large-Scale Rendered Dataset for HDR Fusion"
authors: "Yujin Wang; Jiarui Wu; Yichen Bian; Fan Zhang; Tianfan Xue"
affiliations: "Shanghai AI Laboratory / CUHK MMLab / CPII under InnoHK / Shanghai Jiao Tong University（论文首页）"
alias: "S2R-HDR / S2R-Adapter"
earliest_public_verified: "2025-04-10"
publication: "ICLR 2026"
source_version: "v2 (2026-02-14)"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "synthetic-hdr-data-and-sim-to-real"
verdict: "GO-E"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2504.07667"
---

# S2R-HDR: A Large-Scale Rendered Dataset for HDR Fusion

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**用渲染器扩展 HDR 与运动监督，再通过少量真实数据或无 GT 适配弥合合成域到实拍域的差距。

**旧方法→新增机制：**数据层提供大规模 scene-linear HDR 与精确辅助量，训练层增加 S2R-Adapter；增量重心是可扩展监督和域迁移，不是单个融合 backbone。

**记忆锚点：**精确的虚拟真值解决监督可控，真实适配解决相机域；这两个问题不能合成一个分数。

## 技术方案

**输入、输出与目标：**渲染母数据为 HDR、flow、depth、normal、albedo 等；由曝光与成像过程构造多曝光输入。训练后的融合器输入实际曝光图组/视频，输出 HDR。EXR 为渲染目标，不是实拍同步 GT。

**离线数据/训练：**UE5 渲染 1,000 段序列、每段 24 帧，共 24,000 张 1920×1080 HDR；官方数据 README 说明 linear HDR/EXR。先用合成配对训练，再以有 GT 或无 GT 的适配模式处理真实域。

**在线推理：**真实曝光输入 → 适配后的 HDR fusion 网络 → HDR；渲染器和训练 GT 不在线。具体网络、输入数量和适配方式必须随实验记录，不能把数据集当单一算法。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2504.07667)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| 主文 Tables 2–4 | 多方法、多数据集的 synthetic/real 和 adapter 对照支持训练数据价值 | 需区分额外数据、微调、adapter 机制三种变化 |
| Appendix Table 14，HDRFlow / DeepHDRVideo / PSNR-μ | Vimeo+Sintel 43.25；Real-HDRV 43.37；仅 S2R 43.13；S2R 后用 Real-HDRV 微调 43.51 | 渲染数据不是自动优于真实/既有数据；混合训练更有根据 |
| 官方项目与数据 README | 24,000 帧=1,000×24，1920×1080，linear HDR/EXR | 真值精确针对虚拟场景，不证明真实相机匹配 |

## 历史与关系

与 Real-HDRV 互补：前者扩规模并精确给出运动/几何，后者保留真实相机域；支持“渲染预训练＋真实适配”的条件化结论。HDRFlow 与本文有重复作者，并被作为视频实验对象；这属于明确实验复用，不等于所有机制直接继承。

## 证据边界

引擎材质、照明、运动、镜头和噪声与真实相机仍有域差；真实适配需要额外成本和数据。不能把训练规模带来的提升全归 S2R-Adapter，也不能以 HDRFlow 一个实验代表所有网络。v2/ICLR 2026 是当前核验版本，本轮没有完整逐项对比 v1，不能称实质 Update。

## 地图与判断

主 T05；次 T01/T03/X01；角色=数据、监督、训练。变化=Engineering maturity + Supporting evidence + Boundary refinement。

GO-E：作为可扩规模的 HDR 合成训练路线保留，并把真实适配列为完整方案一环。旧判断“合成必然差/合成必然更强”均收窄为数据分布与适配条件。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：主文 Tables 2–4、Appendix Tables 14–15、官方项目/README；未复现，未逐项审计 v1→v2。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：本轮为 2024—2026 HDR 历史调研建立卡片；无已核验精确旧覆盖日时 first_covered 留 null，first_canonical_card 单独记载。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2504.07667)
- [原始 PDF](https://arxiv.org/pdf/2504.07667)
- [官方项目](https://openimaginglab.github.io/S2R-HDR/)
- [官方代码/数据](https://github.com/OpenImagingLab/S2R-HDR)
