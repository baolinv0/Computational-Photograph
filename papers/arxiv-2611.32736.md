---
id: arxiv-2611.32736
title: "Qwen-Image-HD: Autoregressive Diffusion for High Definition Image Generation"
aliases: [Qwen-Image-HD, Qwen-HD]
arxiv_first_submitted: 2026-11-24
earliest_public_verified: 2026-11-24
source_version: v1
version_date: 2026-11-24
first_covered: 2026-12-02
checked_on: 2026-12-02
record_type: backfill
primary_topic: T03
secondary_topics: [T02, X01, T05]
system_roles: [执行, 训练, 部署]
map_change: [Engineering maturity, Bridge]
verdict: GO-E
value_type: 分块生成的上下文组织与工程效率
evidence_scope: 原文方法、消融和训练/推理成本；未运行代码
source: https://arxiv.org/abs/2611.32736
---

# Qwen-Image-HD：分块扩散中的全局历史与局部边界

目录：[身份与裁决](#身份与裁决) · [一句话机制](#一句话机制) · [方法与完整链路](#方法与完整链路) · [证据与成本边界](#证据与成本边界) · [前序与接口](#前序替代解释与未验证接口) · [系统证据补核](#2026-12-02-系统证据补核) · [References](#references)

## 身份与裁决

作者：Zihao Liu、Zekai Zhang、Shengming Yin 等；末位作者 Chenfei Wu。完整作者名单以原文首页为准。2026-11-24 首传 v1，本次作为历史回填；不占新论文通知名额。**GO-E：值得纳入高分辨率生成/SR交叉路线，价值在上下文组织和成本控制；原文任务为文生图。**

## 一句话机制

每次只生成一块 1K 图像，把已生成画布的缩略图、相邻高清边界和统一画布坐标一起提供给模型，使局部生成兼顾整体历史与接缝。

## 方法与完整链路

离线：基于 Qwen-Image 2.0，冻结 VAE 和文本编码器，以局部 tile 及其历史条件训练 Transformer。在线：文本→1024²目标块噪声＋已生成画布缩略图＋上/左高清边界→坐标对齐的扩散去噪→写回画布→下一块。4096²画布含16个不重叠1024² tile；边界宽256。缩略图记录已经生成的历史，未来区域为空白，**并非预先完成的全图规划**。[1,2]

## 证据与成本边界

作者的同骨干全图4K微调对照中，Qwen-Image-Bench总体分数由58.27到59.44；去掉缩略图降至50.49，支持全局历史是关键组件。每次调用最多10240图像token，相对全图65536减少6.4倍，但16块均需采样，不能据此推断总推理成本下降6.4倍。[2，表2–4]

40步配置下，串行1卡520秒、4卡166秒；优化wavefront四卡139秒。计时含条件构造、采样、通信、历史更新及VAE解码，不含加载/预热/写PNG；已读材料未明确GPU型号。wavefront分数58.52低于串行59.44，速度与质量应使用各自配置。[2，表4]

## 前序、替代解释与未验证接口

原文引用NUWA-Infinity、ACDiT、MADFormer等自回归/扩散组合路线；引用不等于逐项直接继承。与MultiDiffusion、DemoFusion同属分块与全局协调的联系属于综合推断：前者融合局部扩散路径，DemoFusion逐级放大并补全局视图，本作强调历史缩略图和边界条件。[2，相关工作；3,4]

整体能力依赖预训练骨干；同骨干对照已控制更强 backbone 的解释，局部训练分布、更新次数和预算仍需分别考察。作者结果不是独立复现。块顺序、远距离一致性及历史错误传播仍需检查。迁入SR还必须加入LR观测约束，验证文字、身份和几何保真；现有T2I实验不能证明恢复了真实细节。当前最合适行动是保留为架构对照，不据此替换SR方案。

## 记忆锚点

缩略图告诉当前块“全图已画成什么样”，高清边界告诉它“接缝附近具体是什么”；两者都不是LR真实性约束。

## 2026-12-02 系统证据补核

底座为Qwen-Image-2.0，HD精确主干/全系统参数未披露，不能继承其他Qwen版本的20B。16个1024²tile、40步/tile；输入有已生成画布thumbnail、上/左256像素邻边及共享坐标。未来历史区域留白，不是先生成完整草图。

Table4全图SFT Overall58.27/NSE0.0316，HD串行59.44/0.0124；串行训练后的优化wavefront58.52/0.0123。时间串行单GPU520秒，四GPU优化139秒，硬件型号/显存未披露；包括条件准备、采样、通信与历史解码，不含加载/预热/PNG。它是文生图证据，接入SR的LR测量仍待验证。来源：[v1 §3–4/Table4](https://arxiv.org/html/2611.32736v1)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为supporting_evidence，不改变首次公开、首次覆盖与既有阅读状态。

## References

1. [arXiv身份与首传记录](https://arxiv.org/abs/2611.32736)
2. [原文v1](https://arxiv.org/html/2611.32736v1)：方法§3、消融与成本表2–4；本轮另读取PDF第1–7、14–16页。
3. [MultiDiffusion原始记录](https://arxiv.org/abs/2302.08113)：本轮仅摘要级。
4. [DemoFusion原文v2](https://arxiv.org/abs/2311.16973v2)：本轮方法、实验及局限段。

