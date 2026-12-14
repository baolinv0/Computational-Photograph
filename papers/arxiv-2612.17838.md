# Robust Multi-Exposure HDR Reconstruction via Hierarchical Bracket Synthesis and Feature Adaptation

- 作者：Xiyuan Yuan, Wanjie Sun（Wuhan University）
- [alphaXiv 原文](https://www.alphaxiv.org/abs/2612.17838)；[arXiv](https://arxiv.org/abs/2612.17838)。文稿标记 v1 / 2026-12-11；2026-12-14 首次核验公开索引及全文，索引 Published Dec 11；官方提交历史、最新版本及更早公开日期待核。
- 首次覆盖/核验：2026-12-14；原论文正文、表2–10；非独立复现。
- 主 T05；次 T01/T03/X01；数据/训练/执行；GO-E；Boundary refinement + Supporting evidence；decision_key: hdr-bracket-conditional-synthesis-data-vs-network.

## 回忆卡
**命题**：合成多曝光训练数据不仅需要增加退化种类，还需要保持曝光、增益、运动、噪声等条件之间的统计关系。目标是参考时刻线性 HDR 重建，并非显示影调。S2R-HDR 通过渲染与适配扩大数据；本研究主要改造已有 bracket/GT 的生成分布，非采集策略。Kalantari 三曝光是典型历史锚点。
离线 HBS：共享 WB/gamma、曝光运动 regime → 帧级 shutter/gain/轨迹/模糊噪声 → 局部前景遮挡、光照与噪声；A 原始、B bracket重渲染、C HDR-to-bracket，尽量保持中曝光参考 GT 合同；合成不是新独立物理观测。在线 HFANet：3帧输入 → 亮度条件字典及空间/帧/整组上下文 → 局部与全局注意力融合 → HDR；无需显式 metadata/在线合成/Agent。

## 作者证据
Kalantari 表5 PSNR μ-law (μ=5000)：仅A 45.03、独立采样同因素45.26、完整层次45.41 dB；线性42.84/43.43/43.47。层次依赖本身 +0.15 μ dB，不能把总0.38都归于依赖；空间消融线性43.48略好于完整。B和前景组合是重要增量。表2–4 多骨干收益0.13–0.69dB（部分旧基线来自原论文，非全量严格重训）。表7 Tel SCTNet HBS仅Tel 43.19μ/47.75线性 vs S2R-HDR预训练+Tel微调43.22/47.28（跨论文非等预算）。表8 bracket max亮度低60% +0.01，最高15% +0.61；不是所有高光已裁切的证据。表10 56训练场景HBS 45.05 vs 74场景无HBS45.03。表9 0.889M、128 patch 15.929G、RTX3090 1000×1500 1.742s，SAFNet 0.112s。
**限制**：未证明真实手机跨sensor、未知 ISP 或极端运动上的增益；合成质量、训练预算、数据量与架构仍需分别控制，未证明 AE policy。建议最小实验：固定骨干、样本数、退化边缘分布和训练步数，只打乱/保留联合条件，测试真实 bracket 的运动重影、高光/暗区及线性辐射误差。不改变已收窄 AE–TM 课题。
主 survey：[成像训练数据](../surveys/imaging-training-data-synthesis.md)；[HDR 数据分类](../HDR/HDR_Data_Taxonomy.md)；前序 [S2R-HDR](https://arxiv.org/abs/2504.07667)，[Kalantari 2017](https://cseweb.ucsd.edu/~viscomp/projects/SIG17HDR/)。
