---
canonical_id: "official-cvf2024-vitmtc"
title: "Deep Video Inverse Tone Mapping Based on Temporal Clues"
authors: "Yuyao Ye; Ning Zhang; Yang Zhao; Hongbin Cao; Ronggang Wang"
first_public: null
first_public_note: "CVPR 2024 proceedings primary checked; earliest public day not resolved."
publication: "CVPR 2024"
current_version: "CVF accepted paper"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T01"
secondary_themes: ["T02", "T03", "T05"]
system_roles: ["采集", "执行", "训练"]
map_change: "Supporting evidence"
verdict: "GO-E"
source_url: "https://openaccess.thecvf.com/content/CVPR2024/papers/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.pdf"
legacy_coverage_note: "旧HDR/HDR_Papers_and_IQA.md已有VITM-TC条目，确切首次覆盖日未恢复；本轮为首次建立规范卡。"
---

# Deep Video Inverse Tone Mapping Based on Temporal Clues

## 一句话与裁决

**技术命题：** Global Sample + Local Propagate：远时域关键帧查找可用曝光线索，再用亮度鲁棒对齐与局部特征传播将线索传到全视频。

**GO-E：** 保留为生成视频系统必须面对的强简单路线：先检查邻帧是否已有真实细节，再决定补生成。实采视频只有定性展示，裁决GO-E来自时间信息的系统价值及受控基准，不来自手机HDR实测精度。

## 身份、时间与核验范围

作者：Yuyao Ye; Ning Zhang; Yang Zhao; Hongbin Cao; Ronggang Wang。最早公开：具体日期未核定；仅确认会议/官方来源，禁止猜测首传日；发表/收录：CVPR 2024；本轮查验版本：CVF accepted paper。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。旧HDR/HDR_Papers_and_IQA.md已有VITM-TC条目，确切首次覆盖日未恢复；本轮为首次建立规范卡。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 利用普通SDR视频中不同时间已经存在的曝光线索恢复HDR；目标由配对HDR训练母数据定义，不控制相机主动重拍。

**输入/输出：** 单路普通SDR视频；推理可见本视频的远近帧，不要求输入真实曝光包围。输出HDR视频。

**离线数据与监督：** 用SICE静态HDR及REDS视频构造训练输入；全局关键帧与局部传播网络联合学习。在HDM、LiU、MPI的HDR视频上合成LDR进行量化，另有真实iPhone13视频定性检查。

**在线执行与控制：** Global Sample寻找远时域有用曝光/内容线索，Local Propagate通过亮度鲁棒对齐与局部传播将信息送入目标帧，重建连续HDR。时间维提供的增益要求相应位置至少某一帧仍有可用信号。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

与单帧HDR回归是共同目标下的竞争接口；与后来的DiffHDR/LumiVid属于“利用已有观测”与“利用生成先验”的互补关系，这是本次综合推断。不能把普通视频线索写成多曝光相机采集或假定每个clip都增加可观测信息。

## 原文证据及实际支持的结论

原文§3、§4.1/4.2/Table 1：SICE静态HDR及REDS视频合成训练；HDM/LiU/MPI HDR视频的LDR输入仍由模拟成像生成；512×512测试；另有iPhone13真实LDR定性展示。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

邻帧可能提供当前帧没有的观测，但不是主动曝光包围；若全程同一区域饱和仍不可辨识；真实LDR视频缺配对HDR GT。

**最小判别实验：** 在相同clip中分“目标帧clip但邻帧未clip”与“全时域clip”两组，对比单帧、对齐传播及生成器；才能分出实际新增观测与先验填补的收益。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T01；次连接：T02 / T03 / T05。
- 系统角色：采集 / 执行 / 训练。
- 地图变化：Supporting evidence；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/blind-video-inverse-tone-mapping.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。


## 原始来源

- [论文原始材料](https://openaccess.thecvf.com/content/CVPR2024/papers/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.pdf)。
- 核验位置：原文§3、§4.1/4.2/Table 1：SICE静态HDR及REDS视频合成训练；HDM/LiU/MPI HDR视频的LDR输入仍由模拟成像生成；512×512测试；另有iPhone13真实LDR定性展示。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
