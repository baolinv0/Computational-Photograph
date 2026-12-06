---
id: "arxiv-2405.00244"
title: "Towards Real-World HDR Video Reconstruction: A Large-Scale Benchmark Dataset and A Two-Stage Alignment Network"
authors: "Yong Shu; Liquan Shen; Xiangyu Hu; Mengyao Li; Zihao Zhou"
affiliations: "Shanghai University（论文首页）"
alias: "Real-HDRV / two-stage alignment network"
earliest_public_verified: "2024-04-30"
publication: "CVPR 2024"
source_version: "v1"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "hdr-video-data-and-domain-gap"
verdict: "GO-E"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2405.00244"
---

# Towards Real-World HDR Video Reconstruction: A Large-Scale Benchmark Dataset and A Two-Stage Alignment Network

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**通过真实相机逐状态曝光包围建立 HDR 标签，研究合成训练到真实曝光视频的域差，并提供全局后局部的对齐基线。

**旧方法→新增机制：**主要新增是可审计的数据采集协议与训练数据对照，其次是全局 basis 对齐加局部可分离卷积；真实相机数据并不自动意味着连续动态同步 HDR 真值。

**记忆锚点：**真实相机采集，不等于真实连续动态 GT；Real-HDRV 的每一个标签来自一个近静态曝光栈。

## 技术方案

**输入、输出与目标：**模型输入是交替曝光 LDR 序列，输出对应时刻 HDR；数据构建时先对每个近静态场景状态采集 7 张不同曝光，融合成该状态的 HDR 标签，再手动推进相机/物体状态。

**离线数据/训练：**Canon R6 Mark2 真实相机采集曝光栈；逐状态融合 HDR 标签，选取曝光帧构造交替序列。数据覆盖白天、夜晚、室内、室外；作者用同一模型更换训练数据评估域差。

**在线推理：**交替曝光窗口 → 根据估计 basis 的全局 8DoF 对齐 → coarse-to-fine adaptive separable convolution 局部对齐 → HDR 重建。采集标签时的 7 曝与线上输入帧数必须分开记录。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2405.00244)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| §3 采集方法 | 500 对序列，约 28,000 LDR 帧、4,000 HDR 标签；每状态 7 曝 | 状态间人工推进运动，非同时拍摄的动态 HDR |
| Tables 4–7 的训练数据/网络比较 | 真实训练数据可改善作者所测真实域结果 | 数据与架构各有影响，不能把总收益全归二阶段对齐 |
| 方法与可视化 | 全局先对齐再处理局部运动的分工 | 大遮挡、连续运动模糊和栈内不一致不由该协议完全覆盖 |

## 历史与关系

与 S2R-HDR 是互补数据路线：Real-HDRV 保留真实相机响应和噪声，S2R 可提供精确渲染运动/深度并扩大采样覆盖；两者不能简单用真实/合成标签决定强弱。RawHDRV 的顺序曝光标签也必须记录融合和时序假设，详见数据 taxonomy。

## 证据边界

“real-world benchmark”可支持真实设备域的数据价值，不能证明 GT 是连续动态同时真值。静态状态拍栈和人工推进可能低估曝光期间运动、闪烁和动态遮挡。训练/测试的构造协议相近也可能弱化部署域差。

## 地图与判断

主 T05；次 T01/T03；角色=数据、监督、执行。变化=Supporting evidence + Boundary refinement。

GO-E：保留为真实相机数据锚点，且在所有使用其结果的表中标记 staged capture 的 GT 条件。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：§3 采集、方法与 Tables 4–7 选段；无独立复现。
- 日期与版本：arXiv v1 时间为 2024-04-30 23:29:26 UTC，对应北京时间 2024-05-01 07:29:26；身份表按 arXiv UTC 日记载。
- 覆盖历史：旧 HDR 数据集/数据 taxonomy 已覆盖 Real-HDRV，确切首次覆盖日期未追溯；first_covered 保持 null。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2405.00244)
- [原始 PDF](https://arxiv.org/pdf/2405.00244)

