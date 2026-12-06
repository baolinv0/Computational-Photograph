---
id: "arxiv-2404.00849"
title: "Generating Content for HDR Deghosting from Frequency View"
authors: "Tao Hu; Qingsen Yan; Yuankai Qi; Yanning Zhang"
affiliations: "Northwestern Polytechnical University / Macquarie University（论文首页）"
alias: "LF-Diff"
earliest_public_verified: "2024-04-01"
publication: "CVPR 2024"
source_version: "v1"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "multi-exposure-generative-prior"
verdict: "PROBE"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2404.00849"
---

# Generating Content for HDR Deghosting from Frequency View

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**只让扩散模型生成紧凑的低频先验，再让回归网络完成多曝光 HDR 重建，以降低整图扩散的迭代成本。

**旧方法→新增机制：**改变生成先验的作用位置：从整幅 HDR 输出转为低频 latent，再由 Dynamic HDR Reconstruction Network 执行细节重建；这是混合执行方案。

**记忆锚点：**扩散只生成低频先验，最终 HDR 仍由回归网络生成；子模块快不等于整链快。

## 技术方案

**输入、输出与目标：**输入是存在饱和和运动的多张 LDR 曝光图；输出去鬼影 HDR。低频先验在训练中受 HDR 配对目标约束，在线从输入条件生成；它不是独立额外测量。

**离线数据/训练：**训练低频表示与条件扩散过程，并训练 DHRNet 使用该表示重建 HDR；方法的有效性依赖配对数据与先验的互补。

**在线推理：**多曝光 LDR → compact latent 的低频扩散采样 → DHRNet 回归 → HDR。生成过程多步，回归执行器另有成本；不能仅以 diffusion 模块时延代表系统。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2404.00849)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| 主文方法与 Table 1 | Kalantari/Hu 等基准及无 GT 实拍上的去鬼影结果 | 有 GT 与无 GT 视觉证据分开，后者不能计算真实恢复误差 |
| Table 4 | 10 至 100 步的变化较小，5 步质量明显下降 | 是本文模型/数据上的采样步数边界 |
| Table 4 的计时说明 | 报告 diffusion 子模块的采样时间 | 不包含 DHRNet 等完整执行，不可直接对比整链 FPS |

## 历史与关系

作者以整图 diffusion HDR 方法为效率对照。与 UltraFusion 共同使用生成先验，但 LF-Diff 输出 HDR 且先验位于紧凑低频空间，UltraFusion 直接生成 tone-mapped LDR。与 MELD 的“低分辨率外观控制→高分辨率执行”存在分析者建立的抽象联系，未发现直接继承证据。

## 证据边界

低频/紧凑表示减少计算，不保证生成内容完全来自观测；共同饱和区域仍需先验。与早期整图扩散相比的速度优势不能推出对最强回归基线的端侧优势。指标变化还可能受回归网络容量和训练协议影响。

## 地图与判断

主 T01；次 T03/X01；角色=执行、训练。变化=Bridge + Boundary refinement。

PROBE：作为生成先验与回归执行器分工的路线保留；效率结论收窄到实际计时模块，不升级为完整设备部署。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：方法、实验、Tables 1/4 与结论选段；无独立复现。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：本轮为 2024—2026 HDR 历史调研建立卡片；无已核验精确旧覆盖日时 first_covered 留 null，first_canonical_card 单独记载。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2404.00849)
- [原始 PDF](https://arxiv.org/pdf/2404.00849)

