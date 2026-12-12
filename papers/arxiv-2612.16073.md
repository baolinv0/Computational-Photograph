# VISTA: Variance-Stabilized Test-Time Adaptation for Real-World Raw Image Denoising
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.16073；Mila Xu, Xiaotong Luo, Yuan Gao, Xin Jin, Wenjun Zeng；earliest_public_verified 2026-12-10 arXiv v1，12-11公告；AAAI 2027接收信息不是新论文证据；first_covered/checked_on 2026-12-12；selected_sections_checked；更早公开材料未穷尽；非独立复现。
- T03，连接T01/X01/T05；执行/噪声状态估计；GO-E / Engineering maturity + Boundary refinement；decision_key: test-time-raw-noise-calibration-frozen-denoiser.

## 快速回忆
问题：跨相机RAW噪声水平变化时，能否保持已训练去噪器不变，而只在测试时适配物理噪声参数？
旧→新：离线相机噪声标定或重训去噪器、Noise2VST的单图VST自适应 → 利用Bayer同色采样估计噪声，进一步按当前观测精化全局/局部参数。
记住：适配观测模型不等于适配整个神经网络；局部参数也不是越多越好。

## 精读记录
假设Var(n|μ)=αμ+σ²；利用相邻绿色Bayer采样差异、低纹理区域鲁棒拟合初始化参数（结构差异会污染估计）。VST将信号依赖噪声近似为单位高斯；冻结DRUNet Gaussian denoiser处理（Lite为FFDNet）。通过blind-spot自监督测试时优化参数，含VST域及RAW/row约束；Bayesian/BIC选择或融合全局与局部估计。非从零训练、非无需先验。
Table5 去VTA 50.53→52.11dB，R² .678→.704；Table6 S6 global48.47、local48.96、固定融合48.20、自适应49.04，较local仅+.08。Table7 DND RAW 48.33 vs DCDNet48.24/Noise2VST47.94；sRGB39.52 vs39.10/39.01。Table2 单RTX 3090、512² patch测试时适配耗时：Neighbor2Neighbor6.2s、Noise2VST28s、VISTA13.5s、Lite2.6s；非手机端到端时延；Lite更换骨干，不能把全部加速归参数适配。SIDD五设备GP/S6/IP/G4/N6 VISTA50.15/49.04/56.44/50.53/47.93dB，Noise2VST46.16/48.61/54.11/48.42/46.44；GP PAP+HB49.97是强简单对照。
历史Noise2VST（ICCV 2025）已用冻结去噪器和单图VST自适应；Noise Modeling in One Hour（CVPR2025）通过短时间相机暗帧采集建模，是离线标定竞争路线，不把本作称为首次无GT噪声适配。

## 证据边界
相机噪声不是普适独立Poisson-Gaussian；严重非高斯、纹理、行相关、饱和及复杂ISP后RGB均需单独审计。冻结去噪器已有训练成本；适配13.5s/patch非实时。需要固定骨干/同预算，真实跨ISO跨相机校准和独立clean reference对照。无手机实机或3A策略证据。

## References
- [原文 v1](https://arxiv.org/html/2612.16073v1)
- [Noise2VST（CVF）](https://openaccess.thecvf.com/content/ICCV2025/html/Herbreteau_Self-Calibrated_Variance-Stabilizing_Transformations_for_Real-World_Image_Denoising_ICCV_2025_paper.html)
- [RAW噪声参数适配专题](../surveys/raw-noise-adaptation-and-calibration.md)
