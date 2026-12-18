# RAPID: Efficient RAW Noise Synthesis via Physics-Initialized Dynamics for Low-Light Denoising

- ID: arxiv-2612.25853
- Authors: Kaifeng Pang, Soumendu Majee, Seok-Jun Lee, Hamid Rahim Sheikh
- First public verified: 2026-12-16 (arXiv v1)
- Current version checked: v1
- Main theme: T01; secondary: T03, T05, X01
- System roles: data, training, execution
- Verdict: GO-E
- Map change: New route + Engineering maturity
- Verification: original PDF, selected method/experiment pages and official arXiv metadata; no independent reproduction

## 快速回忆

问题：真实 RAW 噪声成对采集贵，物理噪声快但失配，扩散噪声更逼真但批量生成慢。

旧→新：不是从高斯噪声直接扩散，而是从 Poisson–Gaussian 物理先验出发，用条件 flow matching 学到真实传感器噪声分布的短程运输；以干净 RAW、ISO、曝光比和空间坐标为条件，并用伪在线 FIFO 池逐步刷新合成样本。

记住：**物理先验缩短的是训练数据生成路径，不是手机端 denoiser 的端到端时延。**

下一步：固定同一 denoiser 和训练预算，做跨传感器 few-shot 曲线、热像素/行列噪声/黑电平漂移分层误差及最终 JPEG 盲评。

## 精读记录

### 输入、输出与机制
输入干净 RAW 与采集条件，输出合成噪声 RAW；显式中点法少步积分。作者提供有/无校准帧两种设置，并在 denoiser 训练期间以 pseudo-online 方式刷新噪声池，避免一次性离线数据快速耗尽多样性。

### 证据
论文首页示例在 SID ×300 上报告：Poisson–Gaussian、NoiseDiff、RAPID 训练出的 denoiser RAW PSNR 分别为 28.65、33.20、33.92 dB；合成批次为 24 张 512×512 patch、单张 H100，NoiseDiff 约 270 s、RAPID 约 8 s，即作者所称 33.5× sampling speedup。论文还报告有限配对数据和 few-shot 新传感器适配，但这些仍是作者实验，不是量产相机验证。

### 批判性判断
33.5× 是服务器 GPU 上噪声样本生成，不是端侧 ISP 延迟、功耗或热。训练数据来自有限相机/曝光域，跨 CFA、HDR readout、温度、长曝光固定图样噪声与移动堆栈闭环仍需验证。Samsung Research America 署名只证明论文期参与，不证明 Galaxy 采用。

## 方案回忆
可把 RAPID 作为“物理噪声基座 + 小样本残差生成器”，与纯物理模型、NoiseFlow/NoiseDiff做相同数据量和相同 denoiser 对照。

## 裁决与行动
GO-E：先复现噪声统计和跨传感器样本效率，再决定是否进入 RAW denoiser 数据管线；不要以采样加速替代移动 E2E 测量。

## References
- https://arxiv.org/abs/2612.25853
