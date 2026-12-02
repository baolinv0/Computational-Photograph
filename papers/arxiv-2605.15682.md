---
topic: "T03"
first_covered: "2026-12-02"
coverage_type: "historical_backfill"
checked_on: "2026-12-02"
notification_eligible: false
coverage_note: "2026-12-02 按用户要求开展4K技术演进历史回填并核验原始材料；不据本次归档推断此前从未发现，不改变首次公开日期。"
publication_status: "public"
id: "arxiv-2605.15682"
title: "DreamSR: Towards Ultra-High-Resolution Image Super-Resolution via a Receptive-Field Enhanced Diffusion Transformer"
authors: ["Qingji Dong","Hang Dong","Mingqin Chen","Rui Zhang","Yitong Wang"]
teams: ["ByteDance"]
secondary_themes: ["T02","T05","X01"]
system_roles: ["执行","目标","数据","训练"]
map_change: ["Supporting evidence","Boundary refinement"]
arxiv_v1_date: "2026-05-15"
arxiv_v1_timestamp: "2026-05-15T07:08:01Z"
earliest_public_verified: "2026-05-15"
source_version: "arXiv 2605.15682v1"
current_version_observed: "v1"
decision: "PROBE"
value_type: "高分辨率分块时的局部/全局语义对齐与训练尺度匹配"
verification_scope: "已读 v1 HTML §3.1–3.3、§4.1–4.3、表1–5及身份版本页；未独立复现，未核验补充材料全部内容。"
canonical_path: "papers/arxiv-2605.15682.md"
sources: ["https://arxiv.org/abs/2605.15682","https://arxiv.org/html/2605.15682v1","https://github.com/jerrydong0219/DreamSR"]
---

# DreamSR：协调高分辨率分块恢复的局部与全局语义

> 历史回填；本卡补核原文方法和实验，不将旧论文重新计入新增推荐。

## 目录

- [一句命题](#一句命题)
- [机制与系统位置](#机制与系统位置)
- [关键证据与条件](#关键证据与条件)
- [前序、竞争与替代解释](#前序竞争与替代解释)
- [判断与失败边界](#判断与失败边界)
- [系统证据补核](#2026-12-02-系统证据补核)
- [References](#references)

## 一句命题

让处理局部图块的恢复模块接收对应局部文字，同时保留整图语义，减少全局描述在局部画面中诱发的错误细节。

## 机制与系统位置

作者固定FLUX.1-dev主干，并用部分MM-DiT层构造MM-ControlNet。主干接收全局prompt，ControlNet读取局部图像与局部prompt；Context Cross-Attention融合文本信息，预测按MultiDiffusion方式聚合。[1，§3.1]

推理由 **1步去退化LoRA+16步纹理生成**构成。前者清理输入latent并初始化后续生成，后者细化纹理。离线同时采用Real-ESRGAN退化与FLUX图生图去纹理退化。“Receptive-Field Enhancement”主要是从约2K原图裁512²，使局部与全局描述有差别；不能仅解释成扩大注意力感受野。[1，§3.2–3.3]

## 关键证据与条件

训练数据为58万通用图与12万人脸。表2的 **H20、86秒**仅测 **2560×1440图像的diffusion过程**，没有给出可直接使用的4K端到端时延或显存结论。[1，§4.1、表2]

表1中RealSR结果为 **PSNR 20.93、LPIPS 0.4079**；例如StableSR同表为25.51、0.2604。本文在若干NR-IQA上领先，但不能由此推出参考保真也领先。表3–5支持双分支、训练退化及前置LoRA在作者设定下的作用；其消融评价主要依赖NR-IQA。[1，§4.2–4.3]

## 前序、竞争与替代解释

**明确继承/引用**包括FLUX、ControlNet、MultiDiffusion、已有一步SR及分离去退化/生成的思路。与MagnifiQ的局部caption路线存在共同问题，是**综合推断的联系**，未核实直接继承。

新价值在局部文字、全局文字和图像条件的接口设计。最强替代解释是强FLUX先验、70万训练图及生成式退化共同贡献了纹理效果；跨方法总结果没有独立隔离数据规模。作者称参考指标不足，不意味着可以忽略对应的内容偏离。

## 判断与失败边界

**PROBE：局部语义对齐值得保留，保真收益需要收窄。** 此作补充了“分块问题不只有接缝，还包括条件语义错位”的证据。训练裁块策略和双分支是可借鉴机制，但不能据视觉细节或NR得分声称解决忠实4K恢复。未验证接口包括caption错误传播、超长文字、小图案身份和跨相机退化。主方案尚不能据此默认替换为更大生成模型。

## 2026-12-02 系统证据补核

冻结FLUX.1-dev，增加9个MMControlNet block及语义条件；粗恢复1步＋16步纹理细化，rank256加速LoRA。总参数与包含caption的全链显存未披露。**H20上86秒对应2560×1440去噪，不是4K端到端。** RealSR裁块LPIPS0.4079，FaithDiff0.2949；本作MUSIQ70.5560，对照68.7046，自然度与配对一致性分开。

官方仓库`jerrydong0219/DreamSR`在commit `6b1c3c497caf51b2d98420105045fd6b78283bd0`仅核到README，未核到可运行实现、config或权重。仓库存在不等于已具备复现包。来源：[论文v1](https://arxiv.org/html/2605.15682v1)、[官方仓库](https://github.com/jerrydong0219/DreamSR)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为supporting_evidence，不改变首次公开、首次覆盖与既有阅读状态。

## References

1. [原论文 v1：§3–4及表1–5](https://arxiv.org/html/2605.15682v1)。
2. [身份与首次上传记录](https://arxiv.org/abs/2605.15682)。
3. [作者代码仓库](https://github.com/jerrydong0219/DreamSR)。


