---
id: "arxiv-2612.00878"
title: "ApexHDR: Alternating-Pattern Exposure HDR Video Reconstruction via Cross-Exposure Guided Interpolation and Denoising"
authors: "Haowen Bai; Lilun Deng; Yukun Cui; Rui Gong; Qihao Zhao; Konrad Schindler; Kim-Hui Yap; Zixiang Zhao"
affiliations: "Nanyang Technological University / Xi’an Jiaotong University / ETH Zurich（论文首页）"
alias: "ApexHDR"
earliest_public_verified: "2026-12-01"
publication: "arXiv 2026"
source_version: "v1"
first_covered: "2026-12-04"
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "temporal-exposure-completion-and-guided-denoising"
verdict: "GO-E"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2612.00878"
---

# ApexHDR: Alternating-Pattern Exposure HDR Video Reconstruction via Cross-Exposure Guided Interpolation and Denoising

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**让同曝光邻帧互相匹配来补参考时刻的缺失曝光，再用另一曝光清理参考噪声，最后对显式候选加权融合。

**旧方法→新增机制：**沿用 NECHDR 编码器/解码器，新增参考锚定的跨帧 cost-volume 引导、曝光专属插值/去噪监督与候选融合。价值来自候选形成、清理和选择共同改进。

**记忆锚点：**先保证有可用的候选，再谈融合如何选择；候选加权的消融比模块名称更能解释收益。

## 技术方案

**输入、输出与目标：**输入为双/三曝光交替视频窗口及曝光值；输出参考时刻 HDR。参考帧重曝光只统一表征亮度，不恢复已经截断的信息；缺曝候选来自邻帧匹配与插值。

**离线数据/训练：**在 Vimeo-90K 构造训练样本，分别监督中间插值和参考去噪结果，另有重建/结构/flow 等约束。部分比较采用已发表 PSNR/SSIM，其他用已发布模型输出评分；不是全模型同条件重训。

**在线推理：**同曝光邻帧 cost volumes＋参考锚定 → 缺曝光插值 → 跨曝光引导参考去噪 → 原始/warped/插值/去噪候选的逐像素融合 → HDR。训练 GT 不在线；没有 AE 策略、Agent 或实际手机链。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2612.00878)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| §§3–4 / Tables 1–2 | CinematicVideo、DeepHDRVideo、Real-HDRV 双曝及部分三曝结果 | 同时核对数据和指标设置，不能独立重排跨论文总榜 |
| Table 3，Cinematic 双曝 PSNR-μ | full 41.69；去邻帧互比 41.17；去 denoiser 41.26；去 guides 41.13；直接回归 40.17 | 最大差来自替换候选加权结构；不能只归功 attention |
| §4.5 / Table 5 | 1280×720 969 GFLOPs，8.6M 参数；明确继承 NECHDR 编解码器 | GFLOPs 排除 bilinear warp 和 deformable convolution；未给实测时延 |

## 历史与关系

对 NECHDR 的 encoder/decoder 继承有 §4.5 明确作者表述。与 HDRFlow/F2HDR 比较的是任务对齐及候选构造；与 LRHDR 的时间补齐有共同机制，但不等于直接继承。与 Retinex-MEF 重复作者/有引用，也不能据此称使用其 Retinex 方法。

## 证据边界

中间监督使用 GT 重渲染目标，训练信息更丰富可解释部分收益；需要与结构增量分开。真实持续运动、曝光时序变化、闪烁、rolling shutter、移动设备延迟尚未闭环。969 GFLOPs 是不含部分算子的统计，不是 FPS。

## 地图与判断

主 T01；次 T03/T05/X01；角色=执行、训练。变化=Supporting evidence + Boundary refinement。

GO-E：本轮选段补审后保留为曝光补齐＋去噪协同的工程证据。2026-12-04 周报已以 WATCH 覆盖，因此本次是历史补审/backfill；同一 v1 的深入阅读不计新论文或实质版本 Update。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：§§3–4、Tables 1–5；原始全文已取，选段核验；无独立复现。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：首次覆盖按已知记录记为 2026-12-04；本轮事件为 backfill，不生成日常新增通知。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2612.00878)
- [原始 PDF](https://arxiv.org/pdf/2612.00878)

