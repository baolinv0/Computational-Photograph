---
id: "arxiv-2501.11515"
title: "UltraFusion: Ultra High Dynamic Imaging using Exposure Fusion"
authors: "Zixuan Chen; Yujin Wang; Xin Cai; Zhiyuan You; Zheming Lu; Fan Zhang; Shi Guo; Tianfan Xue"
affiliations: "Shanghai AI Laboratory / The Chinese University of Hong Kong / Zhejiang University（论文首页）"
alias: "UltraFusion"
earliest_public_verified: "2025-01-20"
publication: "CVPR 2025"
source_version: "v4 (2025-04-23)"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "generative-exposure-fusion"
verdict: "PROBE"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2501.11515"
---

# UltraFusion: Ultra High Dynamic Imaging using Exposure Fusion

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**把短曝光图作为软参考，对较亮曝光图的饱和区域做生成式补绘，直接获得可观看的融合结果。

**旧方法→新增机制：**把极大曝光差的融合改写为有参考的 inpainting：保留基准图内容/亮度布局，允许短曝光提供柔性信息，减少硬配准错误向输出传播。

**记忆锚点：**UltraFusion 的超高动态来自输入场景难度；输出仍是 tone-mapped LDR。

## 技术方案

**输入、输出与目标：**输入为两张具有较大曝光差的 LDR 图像；正常/高曝光图作基底，低曝光图粗对齐后作 guidance。Introduction 明确输出 tone-mapped LDR，而不是 linear HDR；已读原文未建立具体 gamut、sRGB/Rec.709 编码或 PQ/HLG 交付保证，因此不补写这些属性。

**离线数据/训练：**基于生成式 inpainting 模型学习融合；任务构建、参考组织和大曝光差场景共同影响效果，不能把全部增量归于 diffusion 本身。

**在线推理：**曝光图对 → 粗配准与饱和/需修补区域组织 → 短曝光软参考引导的 diffusion inpainting → tone-mapped LDR 融合图。模型先验是内容补全来源之一，不是额外相机测量。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2501.11515)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| Introduction / 方法 | 作者明确区分直接输出 LDR 与先重建 linear HDR 再 tone-map | “Ultra High Dynamic Imaging”标题不决定输出辐射域 |
| §4 数据/比较 | 新采集 100 对图像，曝光差最高 9 stops；MEFB、Real-HDRV 与用户研究 | 大曝光差视觉效果及偏好，不等于绝对 radiance 误差 |
| 实现/限制 | RTX 4090、512×512 约 3.3 s | 生成式计算明显；不能称移动实时 HDR |

## 历史与关系

与 LF-Diff 共同使用生成先验，但输出目标不同：LF-Diff 把先验嵌入 HDR 回归，UltraFusion 直接定义观看外观。与 MELD 都可连接 T02 外观目标，MELD 把大模型移到离线教师并受限渲染；这里是综合比较，不宣称 MELD 直接蒸馏了 UltraFusion。

## 证据边界

作者指出低曝光没有可用细节时仍难可靠恢复；软参考允许几何/内容偏移。更强生成 backbone、新数据、大曝光差的任务设定和人工偏好均可能解释优势。NR 质量、美学、TMQI 及用户偏好不能替代线性辐射/色度真值。

## 地图与判断

主 T02；次 T01/T03/T04/X01；角色=目标、执行、训练。变化=Bridge + Boundary refinement。

PROBE：作为大曝光差的生成式显示融合路线保留。主地图应与 radiance HDR 重建分栏，不能把观看偏好改善写成物理恢复突破。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：Introduction、§3–4、数据与 Limitations 选段；色域/传递函数未完整核验。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：本轮为 2024—2026 HDR 历史调研建立卡片；无已核验精确旧覆盖日时 first_covered 留 null，first_canonical_card 单独记载。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2501.11515)
- [原始 PDF](https://arxiv.org/pdf/2501.11515)

