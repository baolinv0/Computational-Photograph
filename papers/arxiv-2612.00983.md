# Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution

ID arxiv-2612.00983 | Luyang Xiao, Zijiu Yang, Yong Liu, Yanyin Guo, Junwei Li | 浙江大学、阿里达摩院、湖畔实验室（论文署名）| arXiv v1 2026-12-01, 12-02 cs.CV announcement, first_covered 2026-12-03; earlier public evidence not exhausted. T03 / X01,T04; training/execution; PROBE / Boundary refinement + Bridge. Original v1 §§3–4, Tables1/2, Appendix D; not independently replicated.
目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [References](#references)
## 快速回忆
把已训练速度预测的生成DiT逐步改造为直接预测clean latent，再蒸馏为一步SR。不是pixel diffusion，也不是把采样公式直接换成x即可。
## 机制
SD3.5预训练DiT→Stage1加入LR attention stream学习多步SR→Stage2先冻结特征只训练x-Predict head，再联合X-LoRA及LR stream，逐步从教师对齐切换至监督→Stage3使用LR latent作为输入，分布匹配蒸馏和配对重建。在线LR图→条件与latent编码→一次x预测→VAE解码。JiT是明确思想启发（2511.13720，2025-11-17，原摘要核验）；VOSR/OTTER/OSEDiff为并行竞争路线而非直接继承。
## 证据与边界
Table1 RealSR ×4：PSNR26.19, LPIPS.1788, DISTS.1516 vs SwinIR24.72/.2539/.1947；ASSANet25.87/.3962/.2429；MANIQA .5885低于DiT4SR .6621。Table2 DRealSR同55k渐进vs突变：27.00/.2129 vs 26.66/.2776（PSNR/LPIPS）；Stage2 50步27.63/.2047，直接1步25.37/.3051，Stage3 1步28.73/.1746。不能把Stage3收益全归于x-prediction，因为同时改变起点与损失；Appendix D同数据/迭代/优化的all-v对照有提升证据，但x head和X-LoRA也不同，参数化非单因素。作者20人GT参照二选一300票中228票选择XSR，对照三种多步模型，不能当独立或大规模人评。A100 80GB，128²→512²均值.273s，含prompt/latent编码解码和采样，不含外部caption、后处理、加载，非4K或端侧证据。真实未配对事实保真、同容量head的纯预测变量消融、训练全成本尚待证。
最小实验：相同backbone、容量与监督，将预测head设为v或x并匹配损失权重/训练预算，在同一配对验证集检查PSNR、LPIPS和小字/几何真实性；保留普通回归强基线。
## References
- https://arxiv.org/html/2612.00983v1
- https://arxiv.org/abs/2511.13720 ; https://arxiv.org/abs/2604.03225
- [OTTER](arxiv-2611.40957.md) · [高效生成恢复](../surveys/efficient-generative-restoration.md)
