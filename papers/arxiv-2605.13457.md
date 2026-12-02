---
topic: "T03"
first_covered: "2026-12-02"
coverage_type: "historical_backfill"
checked_on: "2026-12-02"
notification_eligible: false
coverage_note: "2026-12-02 按用户要求开展4K技术演进历史回填并核验原始材料；不据本次归档推断此前从未发现，不改变首次公开日期。"
publication_status: "public"
id: "arxiv-2605.13457"
title: "OP4KSR: One-Step Patch-Free 4K Super-Resolution with Periodic Artifact Suppression"
authors: ["Chengyan Deng","Pengbin Yu","Zhentao Chen","Wei Shen","Kai Zhang","Meng Li","Lunxi Yuan","Xue Zhou","Li Yu"]
teams: ["UESTC","OPPO AI Center","Nanjing University"]
secondary_themes: ["X01","T05"]
system_roles: ["执行","训练","部署"]
map_change: ["Engineering maturity","Boundary refinement"]
arxiv_v1_date: "2026-05-13"
arxiv_v1_timestamp: "2026-05-13T12:49:40Z"
earliest_public_verified: "2026-05-13"
source_version: "arXiv 2605.13457v1"
current_version_observed: "v1"
decision: "GO-E"
value_type: "整图一步 4K 的工程方案与高压缩周期伪影边界"
verification_scope: "已读 v1 HTML §3.1–3.3、§4、§6，核对表3–5及 arXiv 身份/版本；未独立运行代码，未核实后续代码发布。"
canonical_path: "papers/arxiv-2605.13457.md"
sources: ["https://arxiv.org/abs/2605.13457","https://arxiv.org/html/2605.13457v1"]
---

# OP4KSR：高压缩整图一步 4K 超分及周期伪影抑制

> 历史回填；本卡记录原文选段补核，不触发新论文通知。作者实验与本卡综合判断分别标识。

## 目录

- [一句命题](#一句命题)
- [机制与系统位置](#机制与系统位置)
- [关键证据与条件](#关键证据与条件)
- [前序、竞争与替代解释](#前序竞争与替代解释)
- [判断与失败边界](#判断与失败边界)
- [系统证据补核](#2026-12-02-系统证据补核)
- [References](#references)

## 一句命题

把目标图像压缩到较少 latent token 后，一次处理完整 4K 画布，再针对压缩和单步预测暴露出的周期格纹增加约束。

## 机制与系统位置

作者以 Flux 为主干，采用 UltraFlux 的 F16 VAE，并沿用 OMGSR 的中间时刻 latent 对齐思路。F16 压缩再结合 2×2 token packing，使 4096×4096 图像对应 128×128 个图像 token；恢复主干因此不必把图像切成独立 patch。[1，§3.1]

新问题是平坦区域出现周期性格纹。作者将其归因于 RoPE 相位区分度与 token 内空间展开歧义，通过调整 RoPE 基数及自相关周期性损失抑制。该归因有本文消融支撑，但不能推广为所有扩散格纹的唯一原因。[1，§3.2、§4.3]

在线链为低清输入→VAE/latent 对齐→一次整图 DiT→解码。离线链含专门筛选的训练图、退化合成及 LoRA/编码器优化；没有额外 Agent 搜索层。

## 关键证据与条件

表5的实测任务为 **1024²→4096²**：单张 NVIDIA H20，作者报告 **5.75秒、32.88 G 显存（原表单位）**。这不是 3840×2160 的 UHD 像素预算。表3中感知指标有优势，但 PSNR 并非最优，不能把感知收益改写成像素保真全面领先。[1，表3、表5]

其三个测试集分别包括合成退化、真实方形输入和真实变比例输入；真实输入没有配对的真实高分辨率 GT。对这些集合的 NR-IQA 改善不构成不可见细节已被准确恢复的证据。[1，§3.3、§4.2]

## 前序、竞争与替代解释

**直接继承**：F16 VAE 与中间时刻对齐均有明确引用；一步扩散本身已有前序。**竞争路线，综合推断**：Kandinsky 的独立 tile 融合以低显存换取局部处理；本作以高压缩保留整图上下文，两者预算与失败模式不同。

最强替代解释是收益部分来自 Flux 先验、压缩率和专门训练数据，而非全部来自新伪影损失。现有消融支持损失对格纹的局部作用，跨方法总排名不能单独隔离每个模块贡献。

## 判断与失败边界

**GO-E：明确的整图 4K 工程价值。** 主题地图增加“高压缩换全局处理”的实现证据，同时修正其边界：压缩会丢失细纹理，§6也承认这一点。不要把局部消融解释成真实细节恢复证明。v1写代码、模型、数据将在接收后公开；本轮未核验实际 release，不标可直接复现。

## 2026-12-02 系统证据补核

本轮读取v1方法与Tables3/5/6。精确主干/全系统参数未披露，VAE encoder/DiT的rank64不能当总参数。表5显存原写**32.88 G**，本卡旧稿直接写GB，现保留原单位；1024²→4096²/H20/5.75秒的条件不变，精度及完整计时边界未进一步披露。

4KSR-Syn：本作PSNR24.31/LPIPS0.3297/DISTS0.1496，OSEDiff为25.79/0.3478/0.1678。Table6 base→完整PSNR25.32→24.31、LPIPS0.2976→0.3297、MUSIQ52.94→56.51：格纹与无参考质量的收益不是配对指标全面提高。代码/模型发布状态未由本轮运行验证。来源：[v1 Tables3/5/6](https://arxiv.org/html/2605.13457v1)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为supporting_evidence，不改变首次公开、首次覆盖与既有阅读状态。

## References

1. [原论文 v1：方法、数据、表3–5、限制](https://arxiv.org/html/2605.13457v1)。
2. [arXiv 身份与首次上传记录](https://arxiv.org/abs/2605.13457)。


