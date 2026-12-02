---
topic: "T03"
first_covered: "2026-12-02"
coverage_type: "historical_backfill"
checked_on: "2026-12-02"
notification_eligible: false
coverage_note: "2026-12-02 按用户要求开展4K技术演进历史回填并核验原始材料；不据本次归档推断此前从未发现，不改变首次公开日期。"
publication_status: "public"
id: "arxiv-2608.14543"
title: "MagnifiQ: Patch-aware Text Guided Progressive Upscaling for High-Resolution Image Restoration"
authors: ["Mahesh Reddy","Yashesh Savani","Antoine Mercier","Hong Cai","Fatih Porikli","Guillaume Berger"]
teams: ["Qualcomm AI Research"]
secondary_themes: ["T02","T04","X01"]
system_roles: ["执行","目标","评价","部署"]
map_change: ["Bridge","Boundary refinement"]
arxiv_v1_date: "2026-08-14"
earliest_public_verified: "2026-08-14"
source_version: "arXiv 2608.14543v1"
current_version_observed: null
decision: "PROBE"
value_type: "渐进高分辨率恢复、局部语义条件与端到端成本边界"
verification_scope: "通过 alphaXiv 原始 PDF 页面读取 v1 第1–4、9–12、16、18–20、22–23、33页；重点核对方法、表1、附录C.2/D.3/D.6。arXiv网页受限，未确认是否存在更新版；未独立复现。"
canonical_path: "papers/arxiv-2608.14543.md"
sources: ["https://arxiv.org/abs/2608.14543","https://arxiv.org/pdf/2608.14543"]
---

# MagnifiQ：渐进放大、局部文本与整图高效恢复

> 历史回填；已核验 v1 原始 PDF 选段。网页访问受限不等于论文不存在，也不据此声明当前只有 v1。

## 目录

- [一句命题](#一句命题)
- [机制与系统位置](#机制与系统位置)
- [关键证据与条件](#关键证据与条件)
- [前序、竞争与替代解释](#前序竞争与替代解释)
- [判断与失败边界](#判断与失败边界)
- [系统证据补核](#2026-12-02-系统证据补核)
- [References](#references)

## 一句命题

逐级扩大恢复画布，以局部图像描述约束对应区域，并减少随整图尺寸快速增长的注意力计算。

## 机制与系统位置

作者基于 SDXL，采用类似 InstructPix2Pix 的输入 latent 拼接，将自注意力替换为 PADRe 卷积算子，使相关计算随像素数近似线性增长。PACA把每块 caption 路由到对应空间区域：局部化的是文本 cross-attention，其他部分仍处理完整 latent，不能称为全部网络的独立 tile 推理。[1，第3–4页]

默认经过1K、2K、3K、4K四个分辨率阶段，每阶段50个去噪步骤；用重叠局部块生成描述，再细化当前结果。离线训练采用1024²裁块和合成退化；在线 caption 是额外模型调用，不属于免费条件输入。没有独立候选搜索或择优 Agent。

## 关键证据与条件

高分辨率评价含 **256²→4096²，16×**，不可直接与1K→4K一步方案比较时延。附录表4在H100上报告全流程 **393秒**，拆分为caption **243秒**、去噪114秒、其他36秒；文字理解已经成为主要系统开销。[1，第9、22页]

附录C.2从2阶段增加至5阶段时，patch LPIPS由 **0.377变0.411**，DISTS由0.229变0.250，DINO由0.639变0.588。作者的人类偏好及无参考结果不能消除这些参考一致性下降。附录D.6还展示首阶段幻觉被后续放大的案例。[1，第23、33页]

## 前序、竞争与替代解释

**直接使用的前序**为SDXL生成先验与PADRe算子；不可把“渐进放大”视为首次出现。附录D.3比较了接在同一初始恢复后的DemoFusion/FreeScale；这说明通用高分辨率生成策略不自动保留恢复条件。

与DreamSR共同关注局部/全局文本失配，是**分析者建立的机制联系**，不是已核实的方法继承。最强替代解释是质量收益部分来自更多步骤、重复caption及强先验。控制模块消融具有局部证据，但与低成本方法的总排名没有等预算隔离。

## 判断与失败边界

**PROBE：有价值的高倍率渐进路线。** 它连接高分辨率生成与恢复，同时明确“更多细化”可能增加纹理和内容漂移。适合保留为全局结构、局部语义及系统成本的比较锚点；不据32×演示声称所有真实退化都能可靠恢复，也不将作者偏好研究称为独立复现。

## 2026-12-02 系统证据补核

本轮补读v1原始PDF附录与质量表。**3.61B参数与18.0GB峰值分配均不含外部captioner；393秒全链包含caption的243秒。** 默认另用LLaVA-v1.5-7B，不能把恢复模型参数和全链时间当成同一组件集合。

DIV8K全局LPIPS0.504，对照FaithDiff0.407；250个人类选择中161偏好MagnifiQ、50偏好FaithDiff、39平局。64.4%为含平局的全体占比，76.3%仅对非平局计算。更多阶段的参考距离退化保持原判断。来源：[v1 PDF，Appendix C/D、用户研究](https://arxiv.org/pdf/2608.14543v1)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为supporting_evidence，不改变首次公开、首次覆盖与既有阅读状态。

## References

1. [原始 PDF v1：方法与附录C.2、D.3、D.6](https://arxiv.org/pdf/2608.14543)。
2. [arXiv 论文入口](https://arxiv.org/abs/2608.14543)。


