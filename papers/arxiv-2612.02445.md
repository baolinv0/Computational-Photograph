# CoRest: Multi-View Image Restoration with Geometric Guidance

ID arxiv-2612.02445 | Yu-Ju Tsai, Lee Hsin-Ying, Ming-Hsuan Yang (UC Merced) | arXiv v1 submitted 2026-12-01 18:59 UTC, public cs.CV announcement 2026-12-02; first_covered 2026-12-03; no earlier public source found, not exhaustive. T03 / T01,T06,X01; execution/training/reference selection. GO-E / Bridge + Boundary refinement. Original v1 §§3–4, Tables1,3,4,6 and Appendix A/D selected; no independent replication.
目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [References](#references)
## 快速回忆
用同场景其他视图补目标图的细节；把VGGT几何对应放在训练期，推理只保留学过对应的生成器及参考条件。参考选择仍需OmniGlue，不是无几何计算或无外部模块。已生成视图可以作为后续条件，但不等于新增真实测量。
## 机制
Wan2.1 1.3B+VACE，rank16 LoRA适配attention/FFN。训练Hypersim/TartanGround四参考+一合成模糊目标，每参考25%概率退化；VGGT特征匹配取top4，检索VACE外观特征，置信门控残差+辅助特征损失和target flow matching；8 GPU, effective batch32, 1000 steps（GPU型号本轮未锁定）。推理480px短边，场景manifest给出退化视图；OmniGlue从全场景按匹配选择四参考、决定目标优先级；无需VGGT/adapter/gate；已恢复视图可进入后续参考池。GT目标和相机参数不用于推理。原论文§3、§4、Appendix A。
## 证据与边界
- Table1 50%视图合成运动模糊（50 DL3DV、49 ScanNet++、7 ETH3D scenes）：DL3DV LPIPS GARD .486→CoRest .369，ETH3D .436→.329；MUSIQ改善。基线视图选择策略不同，不能把全部收益归于几何训练。
- Table4 同DL3DV：attention-only PSNR18.37/LPIPS.391，attention+FFN18.87/.373，完整19.04/.369，推理重新加VGGT19.02/.368。适配范围贡献大，显式几何训练增量小但有；同checkpoint推理VGGT几乎无收益。
- Table6/10 同checkpoint：wrong-scene/random/matching no-reuse/full LPIPS .565/.429/.367/.369，PSNR17.08/18.39/18.93/19.04。复用使PSNR略升却使LPIPS略降质，跨三退化比例一致；不是生成历史越多越可靠。参考相关性比顺序重要。
- Table3 DL3DV 50% OmniGlue匹配数GARD184.9→262.2（clean282.1）；这是匹配支持，不是验证inliers，且同一OmniGlue负责选参考。深度比较以clean图的预测为参照，非物理深度GT。主要是合成退化、给定退化视图标识，真实运动/跨相机/延迟未证。
前序：SIR-Diff 2025-03-18（联合多视图扩散）；GARD 2026-05-25（几何特征域扩散，直接比较基线）；CompMVR 2026-10-23（压缩退化与跨视图对应，独立竞争路线）。均原始摘要核验，未重跑。与AnyStitch/华为多参考SR共享额外观测组织，输出任务不同，不是直接继承。
最小判别：固定同一参考数、backbone、训练预算与初始候选池，比较attention+FFN、+几何训练及只允许真实参考/允许生成参考；以配对GT局部事实、几何inlier而非只以选参考matcher分数验收。GO-E：值得比较训练期几何迁移，不把生成视图当新实测。
## References
- https://arxiv.org/abs/2612.02445 ; https://arxiv.org/html/2612.02445v1 ; https://liagm.github.io/CoRest/
- https://arxiv.org/abs/2503.14463 ; https://arxiv.org/abs/2605.26230 ; https://arxiv.org/abs/2610.32800
- [主专题](../surveys/unaligned-guided-restoration.md) · [多参考控制](../surveys/multi-reference-executable-scene-control.md)
