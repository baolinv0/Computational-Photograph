---
canonical_id: "official-cvf2026-fastgamer"
title: "FastGaMer: Efficient GainMap Learning for Practical Inverse Tone Mapping"
authors: "Yuanshen Guan; Ruikang Xu; Chang Chen; Yinuo Liao; Dehua Song; Fenglong Song; Zhiwei Xiong"
first_public: null
first_public_note: "CVPR2026 official PDF checked. Similar anonymous 2025 OpenReview GMLUT manuscript found; identity/earliest date not conclusively merged."
publication: "CVPR 2026"
current_version: "CVF accepted paper"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T02"
secondary_themes: ["T01", "X01", "T05"]
system_roles: ["执行", "训练", "部署"]
map_change: "Engineering maturity"
verdict: "GO-E"
source_url: "https://openaccess.thecvf.com/content/CVPR2026/papers/Guan_FastGaMer_Efficient_GainMap_Learning_for_Practical_Inverse_Tone_Mapping_CVPR_2026_paper.pdf"
legacy_coverage_note: "本轮未确认旧首次覆盖日期。发现2025匿名GMLUT稿可能相关，但身份/公开时间尚未完成归并，不据此填写更早日。"
---

# FastGaMer: Efficient GainMap Learning for Practical Inverse Tone Mapping

## 一句话与裁决

**技术命题：** 低分辨率神经网络预测dynamic bilateral grids、3D LUT和轻量modulation，高分辨率仅算子执行；三通道color gain map同时处理亮度与色域。

**GO-E：** 算法结构和V100原生4K的6.20ms模型时间具有部署启发；这是GPU模型延迟，不是手机NPU、整条ISP或能耗实测。

## 身份、时间与核验范围

作者：Yuanshen Guan; Ruikang Xu; Chang Chen; Yinuo Liao; Dehua Song; Fenglong Song; Zhiwei Xiong。最早公开：具体日期未核定；仅确认会议/官方来源，禁止猜测首传日；发表/收录：CVPR 2026；本轮查验版本：CVF accepted paper。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。本轮未确认旧首次覆盖日期。发现2025匿名GMLUT稿可能相关，但身份/公开时间尚未完成归并，不据此填写更早日。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 面向实用ITM以紧凑算子生成颜色gain map；目标是摄影/显示HDR的亮度与色域转换。

**输入/输出：** SDR图及低分辨率thumbnail；网络预测动态双边网格、3D LUT与modulation，输出三通道颜色gain map及HDR。

**离线数据与监督：** 8150份4K合成SDR–GM来自ACR/RAISE；另有82份iPhone12ProMax经Adobe Indigo形成的实采目标。目标是指定摄影渲染管线输出，仍需与scene radiance测量区分。

**在线执行与控制：** 低分辨率网络预测global/local轻量算子→原分辨率执行→颜色GM→HDR。将昂贵预测放在thumbnail，4K执行成本与网络特征计算分离。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与GMNet共享gain map接口且有作者延续；本轮确认共同结构与比较，不将未核的内部模块直接标为继承。与GM-Diffusion用途不同：这里直接回归部署，后者生成SDR/GM资产。

## 原文证据及实际支持的结论

§3/4/Table3/4：8150 synthetic 4K SDR–GM(ACR/RAISE)和82 iPhone12ProMax/Adobe Indigo实采目标；V100原生4K模型6.20ms；移除GM和local grid恶化，modulation增量较小。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

V100速度不是手机NPU/E2E/能耗；Indigo目标是特定摄影渲染结果；GT色域/亮度目标未必等于可唯一恢复scene radiance；表2和表3个别real PQ小数有差异勿过度精确拼表。

**最小判别实验：** 同thumbnail分辨率与训练数据比较直接GM、GM+local grid、完整modulation；将预处理/颜色转换/内存搬移纳入目标硬件端到端测量。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T02；次连接：T01 / X01 / T05。
- 系统角色：执行 / 训练 / 部署。
- 地图变化：Engineering maturity；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题综合：[HDR确定性/单图恢复路线](../HDR/HDR_Papers_and_IQA.md)；相邻生成表示比较复用[VAE专题](../surveys/vae-aware-hdr-representation.md)。本工作不因被横向比较就改归VAE表示路线。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://openaccess.thecvf.com/content/CVPR2026/papers/Guan_FastGaMer_Efficient_GainMap_Learning_for_Practical_Inverse_Tone_Mapping_CVPR_2026_paper.pdf)。
- 核验位置：§3/4/Table3/4：8150 synthetic 4K SDR–GM(ACR/RAISE)和82 iPhone12ProMax/Adobe Indigo实采目标；V100原生4K模型6.20ms；移除GM和local grid恶化，modulation增量较小。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
