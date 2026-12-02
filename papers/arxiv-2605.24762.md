---
topic: "T05"
first_covered: "2026-12-02"
coverage_type: "historical_backfill"
checked_on: "2026-12-02"
notification_eligible: false
coverage_note: "2026-12-02 按用户要求开展4K技术演进历史回填并核验原始材料；不据本次归档推断此前从未发现，不改变首次公开日期。"
publication_status: "public"
id: "arxiv-2605.24762"
title: "4KLSDB: A Large-Scale Dataset for 4K Image Restoration and Generation"
authors: ["Zihao Zhu","Kuan-Ru Huang","Zhaoming Xu","Renjie Li","Bo Wu","Ruizheng Bai","Mingyang Wu","Sayak Paul","Zhengzhong Tu"]
teams: ["Texas A&M University","Hugging Face"]
secondary_themes: ["T03","T04","X01"]
system_roles: ["数据","训练","评价"]
map_change: ["Supporting evidence","Bridge"]
arxiv_v1_date: "2026-05-23"
arxiv_v1_timestamp: "2026-05-23T22:49:04Z"
earliest_public_verified: "2026-05-23"
source_version: "arXiv 2605.24762v1"
current_version_observed: "v1"
decision: "GO-E"
value_type: "高分辨率源数据及跨恢复/生成任务的数据工程价值"
verification_scope: "已读 v1 数据构建、实验设置、相关结果及arXiv身份版本；未逐图审计原生分辨率、授权或真实退化，未独立训练复现。"
canonical_path: "papers/arxiv-2605.24762.md"
sources: ["https://arxiv.org/abs/2605.24762","https://arxiv.org/html/2605.24762v1","https://4klsdb.github.io"]
---

# 4KLSDB：高分辨率源数据对恢复与生成的共同支撑

> 历史回填；主题主位置为T05，恢复和评价连接T03/T04。数据集规模不等于真实拍摄配对GT规模。

## 目录

- [一句命题](#一句命题)
- [数据机制与系统位置](#数据机制与系统位置)
- [关键证据与条件](#关键证据与条件)
- [前序、竞争与替代解释](#前序竞争与替代解释)
- [判断与失败边界](#判断与失败边界)
- [References](#references)

## 一句命题

增加经过清理的原生高分辨率训练图，可以补足小尺寸数据缺失的局部细节统计，并服务恢复与生成两类模型。

## 数据机制与系统位置

来源包括Photo Concept Bucket、LAION2B和PD12M，经过分辨率、纹理、质量及多模态模型筛选，再进行人工检查。作者以原生4K为目标，并过滤明显插值放大、低质量和不合适内容；公开数据仍包含照片、绘画和CGI，不能把全部样本描述成未经处理的相机观测。[1，数据构建]

它进入离线链：高分辨率源图→筛选/划分→裁块或适配模型训练。在线推理结构由被训练的SR/生成模型决定；这不是新的超分执行器，也不是Agent策略。原图4K、训练裁块尺寸和推理整图4K是三个不同属性。

## 关键证据与条件

数据划分为 **129,484张训练图、2,000张验证图、1,984张测试图**，129,484不是总数。论文测试HiT-SR、SwinIR、MambaIR等经典SR，以及OSEDiff/SeeSR和Sana生成模型；分别验证高分辨率源图对不同任务的影响。[1，摘要、数据与实验部分]

经典SR使用双三次退化并涵盖×4/×8/×16；真实SR实验仍含生成的退化输入。源图在4K以上不意味着取得了真实跨相机、跨曝光的LR/HR配对。作者的同架构训练/微调结果支持数据价值，但不等于独立复现或普遍的因果定律。

## 前序、竞争与替代解释

DIV2K、DIV8K、LSDIR等属于需要回溯的数据路线。4KLSDB补的是规模、源分辨率与筛选组合，不应宣称首次使用高分辨率图像。与OP4KSR专门训练集是**互补而非已验证可互换**；这里的关联属于综合推断。

最强替代解释是收益可能同时来自更大样本量、审美/纹理筛选和内容分布，而非仅由分辨率决定。Sobel/Laplacian等过滤倾向保留细节丰富样本，可能改变测试偏好；未逐图核实所有“原生4K”的成像来源。

## 判断与失败边界

**GO-E：高价值数据工程资源。** 主题判断从“换模型即可提高4K表现”补充为“源图细节统计也是独立限制”。不据数据集名称声称有真实4K保真GT，不将所有训练设定称整图4K训练。后续覆盖缺口是内容/相机域代表性、近重复与污染、低纹理场景，以及与真实退化的距离；这些缺口不会取消已验证的数据资源价值。

## References

1. [原论文 v1：数据构建与实验](https://arxiv.org/html/2605.24762v1)。
2. [arXiv 身份、划分及首次上传](https://arxiv.org/abs/2605.24762)。
3. [官方项目与资源入口](https://4klsdb.github.io)。

