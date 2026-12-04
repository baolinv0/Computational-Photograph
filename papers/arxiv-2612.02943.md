# Trajectory Drift Guides Dynamic Inference for Image Restoration
ID arxiv-2612.02943 | Qi Yu, Hanlin Wu, Xiaohui Sun | earliest_public_verified 2026-12-03 (official public announcement; arXiv v1 submitted 2026-12-02; earlier disclosure not exhaustive); first_covered 2026-12-04; checked_on 2026-12-04; source_version v1; selected_sections_checked; no independent replication.
T03 main, T06/T04/X01 links | executor/policy | Boundary refinement + Bridge | PROBE | decision_key trajectory-stability-for-local-commit
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)
## 快速回忆
利用同一扩散proposal在不同去噪时刻预测clean latent的变化量，先提交稳定位置，暂不稳定位置重采样，不另训置信模型。不是独立质量Judge，也不是空间稀疏Transformer。
## 精读记录
§3：随机mask训练连续VAE latent的条件masked autoregression，内层diffusion token head预测噪声和方差；在线每轮在全grid重算Transformer，当前masked位置产生proposal，复用同次采样中clean estimates，按训练集通道变化尺度归一化后求相邻差平方均值。低分位置commit为下一轮上下文，高分仍mask；阈值逐轮放宽并设置最小commit数。无需额外head eval或策略专属训练，仍需离线校准。
Table2 CelebA-Test 同checkpoint/每轮提交数：oracle 22.696dB/.2556 LPIPS，drift 22.145/.2939，variance 21.789/.3148，random21.734/.3128，reverse21.040/.3658。Table4 DIV2K-val static18.63/.426→drift19.38/.425，OSEDiff19.95/.448。可改善同模型决策，不统治全部质量指标。
Table3 DiffBIR 100 UNet NFE，原13.102s→5.684s，PSNR22.588→22.617，DISTS/FID略差；避免decoder backward也是变化，不能将加速纯归因于drift。PGDiff改为autograd-free，内存4.243→1.025GiB，运行时6.117→6.034s，质量增量小。
## 证据边界
MaskGIT(CVPR2022)已用mask迭代生成，连续latent的MAR是机制前序；SGVD两个独立随机proposal差分控制区域混合（竞争/互补、旧卡线索）；LiveSeed同prompt seed早退是整候选预算控制，非本工作空间提交。低drift也可能是稳定错误，不能等于真实纹理或GT误差。无策略专训不等于无训练；全grid Transformer不稀疏，且不适用只有一步且无中间轨迹的执行器。无独立真实手机部署。最小实验固定checkpoint/每轮预算，drift vs random/variance，另按真实细节错误率对低drift分桶。
## References
- https://arxiv.org/html/2612.02943v1
- https://openaccess.thecvf.com/content/CVPR2022/html/Chang_MaskGIT_Masked_Generative_Image_Transformer_CVPR_2022_paper.html
- https://arxiv.org/abs/2611.16310v1
- https://arxiv.org/abs/2612.00114v1
