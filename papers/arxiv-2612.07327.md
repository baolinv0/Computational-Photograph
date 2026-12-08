# PairFlow: Joint Distribution-Guided Dataset Distillation for Image Restoration

ID arxiv-2612.07327 | Hwalmin Lee, Minkyung Kim, Jae-Young Yim, Jae-Young Sim | T05 main; T03/X01 secondary | data, training | PROBE / New route + Boundary refinement.
arXiv v1 2026-12-04, official announcement 2026-12-07, first covered 2026-12-08; earlier public evidence not exhaustive. HTML v1 methods, Tables 1–4, Appendix C memory/time checked; no independent replication.

## 快速回忆
有大量对齐LQ/HQ时，不必仅抽真实样本，也可以联合生成少量具有代表性的成对训练样本；目标是数据浓缩而非凭空获取真实GT。

## 精读记录
离线在像素域拼接 LQ/HQ，训练 rectified flow，再用 VGG16 block mean/std 特征的联合MMD（两个域Gaussian kernel乘积）对采样引导，greedy逐对生成以降低集合内存；用浓缩集从零训练普通恢复器，在线无PairFlow/Agent。与分类 Minimax Diffusion CVPR24 有引用、同generator改造基线；与Dark-Zero训练收益驱动退化、RawMoment物理退化、随机/coreset真实选样为竞争或互补，不是直接继承。输入有原始配对，输出合成配对，并非无GT。
LOL/AGAN/D-HAZE原训练图切成256² patch，5820/12915/5400对；压至0.5/1/2%；同100 epoch、batch4、五次run。在1% ConvIR下 Table1 Random→PairFlow: LOL 18.63→19.73 dB、AGAN 28.21→28.41、D-HAZE 15.99→16.11；同generator Minimax*=19.15/28.32/14.96。0.5% D-HAZE随机15.93优于15.53；2% D-HAZE DC15.96 vs PairFlow16.01，差异小。Table2跨4骨干24项17项最好。Table3无引导→JMMD 18.73→19.73/28.13→28.41/15.87→16.11；Table4 pixel vs latent AGAN 28.13 vs26.41，LOL 18.73 vs18.72，且架构不同。作者数据支持部分任务浓缩，不证明配对物理真实性。
Appendix C：单A100 80GB生成器10万迭代约14h，JMMD采样约3s/对，Minimax约1s/对，后续浓缩构建峰值2.2–2.3GiB（不含初始训练）。未证明单次下游训练总成本节省。等epoch不等更新数；需要等总预算、全量真实数据和同generator无引导对照。

## 证据边界
三任务、RGB patch、原测试split；未见手机RAW/复杂传感退化/跨相机、绝对物理GT或独立人审。最小实验：固定真实验证集、网络和训练steps，在同样本数比较随机真实对、简单双域特征分层coreset与合成对；记录源/目标空间一致性、PSNR/结构/颜色与总训练成本，先证明低成本浓缩需求再训练生成器。生成器不能提高原始GT真实性上限。
## References
- https://arxiv.org/html/2612.07327v1
- https://openaccess.thecvf.com/content/CVPR2024/html/Gu_Efficient_Dataset_Distillation_via_Minimax_Diffusion_CVPR_2024_paper.html
- [Dark-Zero](arxiv-2611.41583.md)
- [成像训练数据](../surveys/imaging-training-data-synthesis.md)
