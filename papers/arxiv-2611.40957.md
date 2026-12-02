# OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation
目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [References](#references)

ID arxiv-2611.40957；Seungho Choi, Sanglim Han, Victoria Vesna, Jihyong Oh。arXiv v1 2026-11-30，12-01官方公告，first_covered 2026-12-02；更早公开未穷尽。主 T03，次 X01/T05；训练、执行；GO-E / New route + Boundary refinement；选读方法、表4/5、Appendix C.5；无独立复现。

## 快速回忆
把单张训练图内重复的恢复残差当作局部正负样本，构造无需教师/判别器的分布匹配方向，只在解码高频上使用该监督，并保留配对重建。不是不需要 HQ 或预训练 VAE。

## 机制
离线：LQ/HQ/学生输出 → frozen VAE latent → 相对 LQ 的残差 RRS → 局部近邻 ISS 与有效性筛选 → HQ-guided attraction/repulsion 权重 → detached drift target → VAE 解码 → 高频回归 + L1/LPIPS。在线 LQ→单步恢复器→结果；ISS 与漂移目标仅训练使用，无 Agent。原文明确以 Drifting 为方法前序（2026-02 arXiv 2602.04770），困难是确定性配对每条件只有一个HQ。FDIR（已有卡，原文此次未重读）匹配全局+patch特征统计，与残差局部非参数监督是竞争机制，不断言继承。普通配对重建、高频损失/局部纹理检索是强简单替代解释。

## 证据与边界
Table5 RealSR：full PSNR 25.94 / LPIPS .2609；无 HPR（latent regression）21.74/.3849；无 ISS 22.33/.3684；raw latent 替代残差 23.17/.3551；无 validity filter 24.39/.3067；无 HQ weighting 25.16/.2838。HPR 变化同时含回归空间、频率因素，不得全归于高频。Table4 作者33人分别评价20 Real-ISR与20 CDD-11案例；Real-ISR fidelity/PQ OTTER 4.04/4.06 vs PiSA-SR 3.74/3.93。样本有限；RealSR PSNR SinSR仍高，MUSIQ也非全优。Appendix C.5 diffusion-scale forward仅一次/训练迭代，但 VAE、近邻、目标构造、perceptual loss 仍有成本，不能称总训练成本只需一次前向。
最小实验：固定 backbone、配对样本、训练预算与 L1/LPIPS，比较普通高频回归与 OTTER 局部漂移目标；按重复纹理/独特结构分层。真实4K/手机端、无GT泛化及总体资源收益未证。无需改变现有恢复链。

## References
- https://arxiv.org/html/2611.40957v1
- https://arxiv.org/abs/2602.04770
- [FDIR](arxiv-2611.20805.md)
- [高效生成恢复](../surveys/efficient-generative-restoration.md)
