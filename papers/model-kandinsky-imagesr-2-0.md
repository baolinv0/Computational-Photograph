---
topic: "T03"
first_covered: "2026-12-02"
coverage_type: "historical_backfill"
checked_on: "2026-12-02"
notification_eligible: false
coverage_note: "2026-12-02 按用户要求开展4K技术演进历史回填并核验原始材料；不据本次归档推断此前从未发现，不改变首次公开日期。"
publication_status: "public"
id: "model-kandinsky-imagesr-2-0"
title: "Kandinsky Image Super Resolution 2.0"
authors: ["Kandinsky Lab"]
teams: ["Kandinsky Lab"]
secondary_themes: ["X01","T02","T05"]
system_roles: ["执行","训练","部署"]
map_change: ["Engineering maturity","Supporting evidence"]
arxiv_v1_date: null
earliest_public_verified: null
source_version: "官方技术页及2026-12-02模型卡/README；HF BF16 revision 44f95143faaac940723baba66e82ad01e8f0cba7"
current_version_observed: "ImageSR 2.0；已包含x1及baked modulation的BF16 release"
decision: "GO-E"
value_type: "开放模型、逐块一步恢复、完整推理链编译和显存优化"
verification_scope: "已读官方技术页、HF模型卡、GitHub README及docs/optimizations.md；未确认独立论文ID或最早公开日期；未运行权重，未进行独立画质比较。"
canonical_path: "papers/model-kandinsky-imagesr-2-0.md"
sources: ["https://kandinskylab.ai/en/models/image-super-resolution-2/","https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0","https://github.com/kandinskylab/kandinsky-image-sr","https://github.com/kandinskylab/kandinsky-image-sr/blob/main/docs/optimizations.md"]
---

# Kandinsky ImageSR 2.0：逐块一步恢复与完整推理链优化

> 历史回填的公开模型记录，不虚构独立论文ID。最早可核验公开日期尚缺一手日期记录，metadata保留null；二手发布日期不代替核验。

## 目录

- [一句命题](#一句命题)
- [机制与系统位置](#机制与系统位置)
- [关键证据与条件](#关键证据与条件)
- [前序、竞争与替代解释](#前序竞争与替代解释)
- [判断与失败边界](#判断与失败边界)
- [系统证据补核](#2026-12-02-系统证据补核)
- [References](#references)

## 一句命题

用固定生成先验对每个输出图块执行一次恢复，并通过条件预计算、编译和重叠融合完成实用高分辨率放大。

## 机制与系统位置

模型由Kandinsky 5.0 T2I Lite微调，使用冻结VAE。输入先bicubic放至目标尺寸，编码后预测速度，按z_SR=z_LQ−t·v更新并解码。同一checkpoint支持×2/×4，默认t分别为0.15/0.244；当前release亦支持×1增强。[1–3]

每个 **1024²输出tile独立处理**，25%重叠并用Hann权重融合。因此“一步”指每块一次Transformer，不是整张4096²图一次调用。无需运行时文字编码器，零文本条件及modulation预计算成表。[1、3]

离线训练结合Real-ESRGAN式、保边及生成模型退化，损失为L1、DISTS、GAN及频域格纹约束。在线控制creativity通过校准t改变新增细节力度；没有候选搜索/评价闭环。[1]

## 关键证据与条件

2026-12-02读回配置：**H100 80GB、1024²→4096²、BF16、25%重叠、tile batch=1**。原生执行 **7.96秒**；编译DiT与VAE decoder并用FlashAttention-3后为 **4.04秒、峰值PyTorch显存9.35GiB**。计时取三次热运行中位数，包含输出回传CPU，排除warmup、编译及PNG导出。[4，Native-resolution release]

官网旧配置约7.8秒，不能与当前配置交叉拼接。优化表中PSNR用于比较量化/编译输出与BF16参考的一致性，不是对真实HR的恢复精度。[4]

## 前序、竞争与替代解释

**明确继承**Kandinsky生成主干和FLUX.1-schnell VAE。与OP4KSR是不同工程取舍：独立tile控制显存，高压缩整图保留全局交互；这是综合比较，非作者声明的继承。

最强替代解释是视觉效果来自较强生成先验及训练数据，而部分时延来自编译、静态条件和分块调度。当前官方材料主要报告自身配置比较，尚不足以宣布优于其他SR的画质或保真。

## 判断与失败边界

**GO-E：开源权重与推理系统具有直接工程价值。** 记录模型release同样属于有效领域覆盖。边界包括tile上下文限制、高creativity可能改写细节，以及跨设备时延不同。代码/权重公开不等于本卡完成复现；最早发布日期与独立标准画质评测仍待核验。

## 2026-12-02 系统证据补核

精确参数未由官方材料披露；native BF16 transformer文件9.55GiB，baked7.39GiB，GGUF Q8为3.95GiB，均不是全系统参数或峰值显存。H10080GB/BF16/1024²→4096²/25%tile overlap/batch1，eager7.96秒与11.22GiB；compiled DiT+decoder+FA3为4.04秒与9.35GiB。三次warm测量中位数，包括输出回CPU，不含加载、编译、预热与PNG。

优化表PSNR50.79是与自身BF16基线输出比较，不是真实HR GT恢复分。后续encoder编译组合改变细节，不能全部称无损。最早正式公开日与独立论文ID仍未核实。来源：[冻结代码优化记录](https://github.com/kandinskylab/kandinsky-image-sr/blob/f09333ebc068dc95ce40e315b87899269d17b6f0/docs/optimizations.md)、[官方模型](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为supporting_evidence，不改变首次公开、首次覆盖与既有阅读状态。

## References

1. [官方技术说明：架构与训练](https://kandinskylab.ai/en/models/image-super-resolution-2/)。
2. [官方模型卡](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)。
3. [官方推理代码与README](https://github.com/kandinskylab/kandinsky-image-sr)。
4. [完整优化及计时边界](https://github.com/kandinskylab/kandinsky-image-sr/blob/main/docs/optimizations.md)。


