---
id: "arxiv-2603.14920"
title: "F2HDR: Two-Stage HDR Video Reconstruction via Flow Adapter and Physical Motion Modeling"
authors: "Huanjing Yue; Dawei Li; Shaoxiong Tu; Jingyu Yang"
affiliations: "Tianjin University / Huawei Technologies Co., Ltd.（Shaoxiong Tu；论文首页）"
alias: "F2HDR / F²HDR"
earliest_public_verified: "2026-03-16"
publication: "CVPR 2026"
source_version: "v2 (2026-03-18)"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "hdr-task-adapted-motion"
verdict: "GO-E"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2603.14920"
---

# F2HDR: Two-Stage HDR Video Reconstruction via Flow Adapter and Physical Motion Modeling

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**对通用光流作 HDR 任务适配，再用运动区域建模和细化改善交替曝光视频的重建，而不是只追求几何位移误差最小。

**旧方法→新增机制：**增加 flow adapter 与 motion-aware HDR refinement，明确承认对融合有效的采样偏移不必等于几何真实 flow。

**记忆锚点：**更像几何真值的 flow，不一定给出更好的融合采样位置。

## 技术方案

**输入、输出与目标：**输入为交替曝光 LDR 视频的参考帧及邻帧；输出 HDR。运动/遮挡 mask 组织有效重建区域，不是摄像头动作策略。

**离线数据/训练：**训练 adapter 与 HDR 重建模块；原文 flow 评估以 MemFlow 在 HDR GT 上估计的结果作为伪标签，避免由自身 flow 定义标签，但仍不是直接实测几何真值。

**在线推理：**LDR 窗口 → 通用光流及适配 → 物理运动区域建模 → motion-aware refinement → HDR。冻结光流若在线执行，仍是完整参数与时延的一部分。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2603.14920)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| Table 3 / Real-HDRV | 无 FA：flow EPE 1.81、warping PSNR 30.39；有 FA：EPE 2.08、warping PSNR 30.84 | 几何伪标签误差变差但任务 warp 改善，是对齐目标差异的具体反例 |
| Tables 1–2 | DeepHDRVideo/Real-HDRV 的 HDR 指标与视觉比较 | 部分竞争方法数字引用已发表结果，非全部统一重训 |
| Table 4 / RTX 3090 | 1920×1080：0.290 s；1536×813：0.190 s；同表 HDRFlow 为 0.076/0.050 s | 更高质量不等于更快，不能称统一优胜 |

## 历史与关系

HDRFlow 代表轻量任务光流，F2HDR 代表利用强通用 flow 再做任务适配，两者构成质量—效率竞争；NECHDR/ApexHDR 另以补缺曝光改善候选。该横向关系是综合推断；机构有 Huawei 作者不等于 Huawei 手机产品采用。

## 证据边界

EPE 的“真值”其实是第三方模型对 HDR GT 的估计，不能视作独立实测 flow。部分指标配置固定显示尺寸/距离，跨论文绝对 HDR-VDP 排名须统一配置。推理比 HDRFlow 慢，硬件只测桌面 GPU，不能将感知质量结论扩成部署结论。

## 地图与判断

主 T01；次 T03/T04/X01；角色=执行、训练、评价边界。变化=Boundary refinement + Supporting evidence。

GO-E：保留为任务对齐与几何对齐不等价的强例证，同时记录与轻量路线的成本差。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：§4、Tables 1–4、flow 伪标签与硬件说明；未独立运行。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：本轮为 2024—2026 HDR 历史调研建立卡片；无已核验精确旧覆盖日时 first_covered 留 null，first_canonical_card 单独记载。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2603.14920)
- [原始 PDF](https://arxiv.org/pdf/2603.14920)

