# ScaleSR: Tiling-Free 4K Super-Resolution via Scale-Aligned One-Step Pixel Diffusion

ID arxiv-2612.01466 | Jiangang Wang, Wenqi Ren, Yuning Cui, Shangquan Sun, Xiaochun Cao | SYSU, TUM, NTU | arXiv v1 2026-12-01; 12-02 cs.CV announcement; first_covered 2026-12-03. Earlier public evidence not exhausted. T03 / X01,T05; execution/training/deployment; GO-E / New route + Boundary refinement. Original v1 §§3–4, Tables1/3/S1/S7/S10, Appendix H/I; not independently reproduced.
目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [References](#references)
## 快速回忆
不是通过压缩VAE或外部切图使4K可运行，而是在无VAE像素DiT内把每个token的感受野和分辨率相关噪声条件锁回512²训练尺度；整幅图一次执行。重叠视图训练约束低频一致，局部频带步长门控限制生成残差。
## 机制
输入LQ先放大到目标尺寸；SenseNova-U1.5 generation branch，32px/token，滑窗16×16 token，对边界窗口内移，固定窗口noise-scale而非整图token数。训练512²重叠views，Real-ESRGAN合成退化，低频L1/感知/对抗/重叠一致性/步长监督，gate以GT构造各频带局部目标，推理无GT。输出是各频带在上采样LQ与预测之间的局部步长插值；不是多次NFE。5000 steps，两A100 80GB；LoRA 203.7M+gate 2.1M；推理生成器8.17B，原完整backbone17.5B（Table S10）；固定文本条件，无额外运行时VAE或captioner。
## 证据与边界
Table S1/H：单A100 80GB PCIe，batch1 BF16，输入上采样到输出颜色对齐、不含加载及I/O，4096² 3.11s vs VOSR-s1 FP16 11.7s；同模型非重叠tile 4.96s且有接缝，重叠融合相对非重叠3.5倍FLOPs、5.3倍时延（§4.2 Fig5）。10,240² 21.2s、35.9GiB（nvidia-smi过程峰值），非消费卡实跑承诺。Syn4K-50 full PSNR24.57 / DISTS0.2346 vs OSEDiff24.44/.2242、ODTSR24.58/.1808；DRealSR full28.40/.3398 LPIPS vs ODTSR28.16/.2591。Table3 SLR→+IVPM+VES PSNR24.35→24.57、MUSIQ39.95→41.40，单加VES DISTS略变差。关键贡献是尺度外推而非全面画质SOTA。Fig3/7同一512区域置于不同尺寸画布的对照支持注意力和条件双对齐；窗口不是全局稠密注意力。真实4K无GT、配对4K主要合成，未证真实小字/身份；同backbone更换训练尺度与固定低频门控仍是替代解释。
前序：FreeSwim（2511.14712）原文摘要支持训练尺度内移滑窗，ScaleSR Appendix I 明确采用；OP4KSR是压缩latent整图竞争方案（原文此前选段，未重跑）；VOSR（2604.03225）视觉数据先验+少步，原摘要；PixRestore（2608.16793）无VAE小模型竞争方案，原摘要。不能归纳为首次像素扩散或首次整图4K。
最小实验：同一LQ patch置于512/1K/4K画布，固定模型只开关滑窗与noise-scale，比较中心crop保真/一致性、整图时延；无须先重训整套模型。
## References
- https://arxiv.org/html/2612.01466v1
- https://w-jg.github.io/ScaleSR/ （有代码/权重/数据链接，未执行）
- https://arxiv.org/abs/2511.14712 ; https://arxiv.org/abs/2604.03225 ; https://arxiv.org/abs/2608.16793
- [主专题](../surveys/high-resolution-restoration-generation-editing.md)
