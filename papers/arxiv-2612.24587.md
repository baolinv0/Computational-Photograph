# World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation

- ID: arxiv-2612.24587
- Authors: Xilai Li, Lei Zhu
- First public verified: 2026-12-15 (arXiv v1)
- Current version checked: v1
- Main theme: T06; secondary: T02, T03, X01
- System roles: execution, state estimation, transfer
- Verdict: PROBE
- Map change: New problem framing + Bridge
- Verification: original PDF, selected architecture/results pages and official arXiv metadata; no independent reproduction

## 快速回忆

问题：多传感器融合把瞬时退化、整路 blackout 与真实世界状态混在当前帧中，遇到持续故障容易漂移。

旧→新：OmniSpec-World 用 2.54B 参数的 3D block-causal world model、连续噪声桥 diffusion forcing、六块历史记忆和可靠性门控维护潜在场景；清洁流走 exact bypass，退化流按局部干扰→全局散射/照明→带限细节读出的非对称级联恢复。

记住：**“世界状态”是融合系统的新边界，但 2.54B 模型和作者自建故障协议离移动相机部署很远。**

下一步：先抽取 reliability gate + persistent latent 的小模型，在真实不同步、曝光变化和单传感器断流上测长期漂移。

## 精读记录

论文宣称单 checkpoint 覆盖静态/视频、可见光-红外、多曝光、多焦点和医学融合；首页报告 blackout world gain +5.00 dB、六块记忆相对 W=1 在 149 个完整视频上 +1.55 dB，以及跨任务分割 +8.45% mIoU，并以 bit-exact clean bypass 主张零漂移。

### 批判性判断
exact bypass 保护干净输入，但也把“何时认为干净”转成关键门控风险；错误 gate 会直接绕过修复或污染状态。2.54B、生成式 rollout 和论文自定义复合退化没有手机端时延/功耗/热证据；跨数据集统一 checkpoint 也不等于跨传感器标定、时钟和视差鲁棒。

## 方案回忆
值得迁移的是“故障≠世界”的状态分离、断流想象和可靠性门，而非整套大模型。

## 裁决与行动
PROBE：只做小型状态估计/断流实验，不进入端侧方案承诺。

## References
- https://arxiv.org/abs/2612.24587
- https://ixilai.github.io/OmniSpec-World
