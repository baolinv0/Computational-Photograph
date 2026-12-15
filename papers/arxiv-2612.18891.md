# MOD-ISP: A Modular, Open, and Differentiable Image Signal Processor
- Karanpreet Raja, SaiKiran Tedla, Michael S. Brown (York University / University of Toronto). arXiv v1 2026-12-11 17:35 UTC; Dec14 official cs.CV announcement; first covered/checked 2026-12-15. Earliest verified dated source arXiv; earlier releases not exhaustive. Selected original HTML §§2–5, tables and official project checked, no independent reproduction.
- T01 main; T02/T03/T05/X01 connections; execution/training/data; GO-E; Engineering maturity + Bridge; decision_key: dng_reference_renderer_as_differentiable_training_infrastructure.
## 快速回忆
把公开 DNG 规范的渲染过程做成可替换、可微、可批量处理的 PyTorch 组件，而非用网络近似所有相机操作。DNG SDK是规范参考；ParamISP学习设备相关前/逆映射，DualDn已有可微ISP连接双域去噪。新增价值是完整规范实现、模块接口和训练吞吐的组合，不是首次可微ISP。
## 精读记录
在线 DNG+metadata→线性化/增益/去马赛克→WB与XYZ→ProPhoto工作空间→HueSatMap、ProfileGainTableMap、Exposure、Profile LUT、hue-preserving tone curve、RGBTables→输出色域/编码/方向，共17阶段；可查看、替换、删除阶段，支持mixed-camera batch、patch和soft-differentiable mode。硬裁切/平坦曲线梯度弱，软模式改变渲染行为。离线 RAW/restoration→可微renderer→display-space loss；或每步改变metadata重渲染数据，无需存所有RGB变体。无Agent或采集动作。
作者§4.1：31种DNG读取、23 metadata响应、7等价对，SDK/MOD均100%；RawPy 87/22/71%。897种相机各一DNG全部处理，和SDK 16-bit PSNR至少102.9 dB。并非手机JPEG GT。§4.2：500 FiveK DNG、48核CPU+4 Quadro RTX6000，最大吞吐182.4 img/s vs SDK CPU40.9、MOD CPU16.7；非单图latency/移动部署。
§5.1固定架构/数据/优化器，SIDD-CC ERIRNet sRGB PSNR 34.51→35.13；HDD ESUM 39.74→40.30，显示域优化可能损害RAW误差。§5.2 FiveK Expert C，替换颜色校正输入 ParamISP22.07→22.49 dB、ΔE2000 8.78→8.12；MNISP23.54→23.67 dB、7.39→7.07。§5.3表5：10场景 Restormer无增强33.21/离线33.98/在线34.23 dB；101场景35.42/35.51/35.62。在线相对离线收益有限但存储更低。作者数据不是独立复现。
## 证据边界
DNG公开规范不等于私有厂商photofinishing；不支持多帧融合；需要DNG输入。强基线是同metadata、相同工作空间、相同demosaic的SDK逐阶段及最终对齐；随后单独量化目标JPEG residual，不能把SDK一致当成厂商目标复现。安装/实际DNG验证尚未做。历史相关机制原始摘要/论文页面核验，未逐项复现。
## References
- https://arxiv.org/html/2612.18891v1
- https://modisp.github.io/ ; https://github.com/KaranpreetRaja/modisp
- https://arxiv.org/abs/2409.18783 (DualDn)
- https://openaccess.thecvf.com/content/CVPR2024/html/Kim_ParamISP_Learned_Forward_and_Inverse_ISPs_using_Camera_Parameters_CVPR_2024_paper.html
- [场景条件ISP](../surveys/scene-conditioned-neural-isp.md)
