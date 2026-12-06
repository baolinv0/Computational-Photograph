---
id: "arxiv-2403.03447"
title: "HDRFlow: Real-Time HDR Video Reconstruction with Large Motions"
authors: "Gangwei Xu; Yujin Wang; Jinwei Gu; Tianfan Xue; Xin Yang"
affiliations: "Huazhong University of Science and Technology / Shanghai AI Laboratory / The Chinese University of Hong Kong（论文首页）"
alias: "HDRFlow"
earliest_public_verified: "2024-03-06"
publication: "CVPR 2024"
source_version: "v1"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "alternating-exposure-task-oriented-alignment"
verdict: "GO-E"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2403.03447"
---

# HDRFlow: Real-Time HDR Video Reconstruction with Large Motions

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**按 HDR 重建所需的有效亮度和遮挡关系来训练轻量光流，再显式对齐、融合交替曝光邻帧。

**旧方法→新增机制：**从直接使用通用光流转向 HDR-domain alignment loss、多尺度大核光流及包含大运动的训练数据；方法和训练协议共同构成收益。

**记忆锚点：**光流是为 HDR 对齐服务；720p 的 25 ms 不能直接换算成手机实时摄像能力。

## 技术方案

**输入、输出与目标：**输入为双曝光或三曝光交替采集的 LDR 视频窗口和曝光关系；输出参考时刻的 HDR，逐窗口形成视频。相机曝光序列是给定输入，本工作不学习 AE 动作。

**离线数据/训练：**使用 Vimeo 构造 HDR 训练样本，并引入 Sintel 及前向/补充反向光流监督。HDR-domain alignment loss 约束饱和与暗部区域的任务对齐；多尺度大核设计在有限成本下覆盖较大位移。

**在线推理：**交替曝光邻帧 → HDRFlow 估计对应 → warp → fusion → HDR 帧。训练用 GT 和光流监督不出现在在线链；连续流处理仍依赖窗口缓存和曝光切换时序。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2403.03447)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| §4、Tables 1–3 | Cinematic/DeepHDRVideo 上的大运动重建与消融 | 数据变化、loss 与结构需分别解释，不能把 Sintel 贡献吞入网络增量 |
| 补充 §6.2 / Table 5 | 双曝光 1280×720，在 RTX 3090 上 flow 10 ms + fusion 15 ms | 25 ms 为该桌面模型链，非手机端或完整拍摄链 |
| 同一计时表 | 1536×813 时 flow 15 ms + fusion 20 ms | 不能跨分辨率比较 FPS 而忽略输入与窗口 |

## 历史与关系

与 SAFNet 同属任务条件化对齐，但 HDRFlow 针对交替曝光视频，SAFNet 更强调多曝光图像的有用区域选择与显式融合。F2HDR 进一步显示几何 flow EPE 与最终 warp 质量可能反向变化，构成该路线的边界补充。NECHDR/ApexHDR 将缺失曝光候选显式补齐，是可比较的另一结构，不是单凭时间先后就成立的继承。

## 证据边界

作者 real-time 证据限定于 RTX 3090 与给定尺寸；sensor readout、曝光等待、缓存、ISP、编码和功耗不在数字内。饱和参考本身缺纹理，运动范围和噪声仍受训练数据覆盖约束。论文对照为作者实验，不是独立部署复现。

## 地图与判断

主 T01；次 X01/T03；角色=执行、训练、部署边界。变化=Engineering maturity + Supporting evidence。

GO-E：保留为交替曝光 HDR 的强效率基线。后续更复杂方法必须同时报告质量、相同硬件/尺寸和包含冻结模块的完整执行成本。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：§4、Tables 1–3、补充 §6.2 / Table 5；未独立运行代码。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：旧 HDR/HDR_Papers_and_IQA.md 已覆盖 HDRFlow，确切首次覆盖日未追溯；first_covered 保持 null。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2403.03447)
- [原始 PDF](https://arxiv.org/pdf/2403.03447)

