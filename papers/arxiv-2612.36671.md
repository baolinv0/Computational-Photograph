# Co-Optimizing Watermarking and RAWtoRGB Rendering

- ID: arxiv-2612.36671
- Authors: Pierre Helas, William Guicquero, William Puech
- First public verified: 2026-12-22 (arXiv v1)
- Current version checked: v1
- Main theme: T01; secondary: T02, T04, X01
- System roles: rendering, security, evaluation
- Verdict: PROBE
- Map change: Boundary refinement + industry/patent adjacency
- Verification: original PDF pages 1–3 and abstract; no independent reproduction

## 快速回忆

问题：图像水印通常在 RAW→RGB 之后叠加，容易与渲染质量和鲁棒性互相牵制。

旧→新：论文把 compact ISP（SYENet/GRENet）和 StegaStamp/InvisMark 组合，探索在 RAWtoRGB 渲染自由度中共同优化 watermark 与图像质量；评估 JPEG、crop、rotation、combined 攻击。

记住：**它打开了“渲染本身是安全载体”的问题边界，但论文实验仍是模型串联与仿真，不是手机 ISP 量产方案。**

## 精读记录

作者摘要报告最高可达 +1.82 dB PSNR、+9.3 MUSIQ、−0.95 CIEDE2000，同时保持 message bit accuracy。论文使用预训练 compact ISP、水印模型和多种训练配置比较，Ground Truth 通过预训练 ISPDiffuser 生成对齐目标。

### 批判性判断

“co-optimizing”与实验中的 sequential pipeline 并不完全等价；目标依赖生成式 ISP 产生的 pseudo ground truth，水印攻击集合有限，未报告 sensor noise、曝光变化、色温变化、社交平台重编码、视频或端侧功耗/时延。MUSIQ/PSNR 改善也不能证明视觉无感或安全性在真实相机链路成立。

## 方案回忆

把水印视作 RAW→RGB→display 的一项系统约束，先做噪声、曝光、WB、JPEG 和裁剪联合攻击，再评价可见伪影与 bit recovery，而不是只在清洁模拟图上看 PSNR。

## 裁决与行动

PROBE：作为 RAW/ISP 安全和专利检索入口，不进入手机产品承诺。

## References

- https://arxiv.org/abs/2612.36671
