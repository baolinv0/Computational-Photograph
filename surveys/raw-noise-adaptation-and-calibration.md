# RAW 噪声标定与测试时适配：何时只需改变观测模型？
主主题 T03；连接 T01/T05/X01。2026-12-12 初建；非完整去噪综述。

## 问题边界
同场景单张 noisy Bayer RAW，跨 ISO、传感器、曝光和读出模式。目标是恢复可测的 clean RAW，不是改变摄影风格或学习完整生成分布。区别于[多视角 RAW 渲染](low-light-raw-neural-rendering.md)、[无干净 GT 的生成分布学习](noisy-measurements-to-clean-generators.md)及[低光与照明色彩](low-light-raw-awb-illumination.md)。

## 竞争路线
| 路线 | 输入/监督 | 在线控制 | 成立条件与代价 |
|---|---|---|---|
| 离线传感器噪声标定 | 暗帧/平场/多ISO；实测或合成配对 | 查表或条件去噪 | 每机型标定；温度、读出状态漂移 |
| 监督/合成训练适配 | noisy-clean或校准合成RAW | 已训练网络 | 域差/GT获取与重训成本 |
| Noise2VST（ICCV25） | 单张噪声图、冻结高斯去噪器 | 学习VST | 已有模型、噪声统计与变换可逆性 |
| [VISTA](../papers/arxiv-2612.16073.md) | Bayer同色采样、自监督 | 噪声参数初始化→测试时精化→全局/局部融合 | 物理噪声近似、局部结构污染、非实时 |

## 证据与判断
VISTA（v1 2026-12-10）Table5 测试时精化50.53→52.11 dB；Table6 S6 global48.47/local48.96/fixed48.20/adaptive49.04：局部自适应融合相对单局部仅0.08dB。DND RAW 48.33 vs Noise2VST47.94/DCDNet48.24。单RTX3090、512² patch适配13.5s（Lite 2.6s，DRUNet换成FFDNet），非手机E2E。均作者实验。Noise2VST已是单图适配冻结模型前序；离线暗帧标定是竞争路线，非继承。旧判断：跨设备适配必须训练或标定专用模型；新证据：在Poisson-Gaussian近似下，仅适配噪声参数可有收益；不变：噪声law与信号结构未必可识别，固定骨干仍需训练，不能推导所有RAW/RGB域泛化。

## 完整方案
离线：校准线性RAW、黑电平/增益、噪声统计→训练高斯去噪器/选取已有模型→保留跨机型ISO独立真值审计。
在线：noisy Bayer→同色采样统计及低纹理稳健拟合→α、σ²→自监督精化/全局局部选择→VST→冻结去噪器→逆变换→clean RAW→既有ISP。Agent非必要。评价：RAW PSNR、色偏、纹理保真、噪声残留和完整时延；无干净GT的训练不代表无GT的审计。最小判别：固定骨干与测试数据，离线标定、元数据参数、单图初估、测试时优化比较，按ISO及读出模式分层；固定计算预算。
## 覆盖缺口
进一步补充传统Poisson-Gaussian估计、Noise2Noise/Noise2Self、手机RAW噪声合成、真实跨设备测试；行噪、色彩相关噪声、温度、饱和、运动、元数据可靠性及端侧成本尚待核验。历史路线为问题级对照，非全部原文全文重读。
## References
- https://arxiv.org/html/2612.16073v1
- [Noise2VST](https://openaccess.thecvf.com/content/ICCV2025/html/Herbreteau_Self-Calibrated_Variance-Stabilizing_Transformations_for_Real-World_Image_Denoising_ICCV_2025_paper.html)
- [成像数据合成](imaging-training-data-synthesis.md)
