---
id: "arxiv-2407.16308"
title: "SAFNet: Selective Alignment Fusion Network for Efficient HDR Imaging"
authors: "Lingtong Kong; Bo Li; Yike Xiong; Hao Zhang; Hong Gu; Jinwei Chen"
affiliations: "vivo Mobile Communication Co., Ltd（论文首页；全体作者）"
alias: "SAFNet / Challenge123"
earliest_public_verified: "2024-07-23"
publication: "ECCV 2024"
source_version: "v1"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "selective-alignment-and-explicit-fusion"
verdict: "GO-E"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2407.16308"
---

# SAFNet: Selective Alignment Fusion Network for Efficient HDR Imaging

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**只在有可靠信息的区域精化跨曝光运动，并显式加权融合，减少为无效区域付出的对齐和恢复成本。

**旧方法→新增机制：**联合更新可用区域 mask 与 flow，将信息选择前移到对齐阶段；用轻量 refinement 处理显式融合残差，兼顾效率和大运动。

**记忆锚点：**对齐不必对每个像素一视同仁；有用区域选择本身就是计算分配。

## 技术方案

**输入、输出与目标：**输入为动态场景的多曝光 LDR 图像组，输出 HDR 图像；控制量为有用区域权重、跨曝光位移和细化残差。不是曝光调度器，也不是直接输出审美 SDR 的 MEF 模型。

**离线数据/训练：**以多曝光 HDR 配对数据训练共享解码器，window partition 训练在可控显存下保留大位移与局部细节的学习。Challenge123 增加复杂运动和大饱和的测试压力。

**在线推理：**曝光图组 → 特征金字塔 → mask/flow 联合更新 → warp 与显式融合 → 轻量 refinement → HDR。mask 错选和 flow 错位会联合作用。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2407.16308)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| §4–5 / Tables 1–3 | 同硬件多方法比较支持质量—效率折中 | NVIDIA A30、1500×1000，计时平均 100 次；非移动 SoC |
| Challenge123 数据说明 | 96 训练样本、27 测试样本，强调大运动/大饱和 | 专项压力集规模和来源仍限定代表性 |
| 结构/训练消融 | 有用区域选择、显式融合和 window partition 分工 | 要同时读数据协议，不能仅以参数量解释质量收益 |

## 历史与关系

与 HDRFlow 共享任务条件化对齐，但 SAFNet 将“哪些区域值得对齐”直接纳入联合估计。与 MELD 都有显式像素执行，但 MELD 是显示外观的局部仿射融合，目标和 GT 不同，不能把两个显式执行器当同一 HDR 任务。以上为分析者建立的机制关系。

## 证据边界

公司署名是产业研究事实，不能转写为产品采用或手机端测量。A30 的时间、参数和 GFLOPs 不足以推断缓存、内存访问或 ISP/NPU 表现。若所有曝光的同一区域失去信息，选择性 mask 也无法创造真实细节。

## 地图与判断

主 T01；次 X01/T05/T03；角色=执行、训练、数据。变化=Engineering maturity + Boundary refinement。

GO-E：保留为动态多曝光图像的强效率基线及“可靠观测优先”锚点。移动端采用状态未核验。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：§4–5、Tables 1–3、Challenge123 说明及硬件条件；无独立复现。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：本轮为 2024—2026 HDR 历史调研建立卡片；无已核验精确旧覆盖日时 first_covered 留 null，first_canonical_card 单独记载。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2407.16308)
- [原始 PDF](https://arxiv.org/pdf/2407.16308)

