# Demand-Aware Mixed Resolution Diffusion for Scene Text Image Restoration
ID arxiv-2612.25817 | Hanxing Chi, Zhenyao Wu, Xinyi Wu, Yu Wang, Song Wang, Congchao Zhu | T03主/X01,T04次；执行、训练、部署；GO-E；Bridge + Boundary refinement.
arXiv v1 2026-12-16，12-17官方新公告，first_covered/checked_on 2026-12-18；更早公开证据未穷尽。原文HTML §2–4/Tables1,3–5；非独立复现。decision_key: spatial-demand-token-density-and-cross-resolution-fidelity.
目录：[回忆](#回忆) · [机制](#机制) · [证据](#证据) · [边界](#边界) · [References](#references)
## 回忆
问题：文字等高需求区域需要更多空间表示，如何不让全图承担同样计算且避免边界伪影？直接引用Foveated Diffusion（生成的高低密度token）并对恢复任务比较；ReasonText的上下文词串推断是互补非继承。
## 机制
离线 LSDIR/FFHQ+Real-ESRGAN合成退化、随机需求mask，适配OMGSR/ODTSR原训练损失，CDD LoRA。在线：LQ→PPOCR文本检测mask→共享VAE分别编码 S 与 S/2→高低密度token和窄重叠（k=2）→OMA跨分辨率注意力与位置编码→CDD解码过程联合特征融合→512²评估输出。Agent不是必要组件；不新增真实光学信息或显式语言文字推理。
## 证据
Table1 RealCE comparable compute: OMGSR OCR-A 68.68→79.51%，小字65.77→78.39%，PSNR20.05→20.11，FID45.11→49.19（变差）；ODTSR OCR-A61.78→77.75%，PSNR18.37→19.52，但MUSIQ70.38→69.61。Table3 S1024时OMGSR 113022→78333 GFLOPs，OCR-A68.68→75.22%；FLOPs不是实际端到端延迟。Table4 原基线68.68%→Foveated Diff77.72→adapter78.32→OMA+pixel comp78.80→OMA+CDD79.51；PSNR OMA+pixel20.36高于full20.11。多数OCR增量来自密度分配前序，边界贡献需局部验收。Table5 ScreenSR saliency mask上PSNR20.52→22.47、LPIPS .2118→.1767，作者局部跨任务证据。
## 边界
PPOCR漏检、低分辨率下采样错误、跨ROI全局耦合、背景重要细节；OCR-A定义是基于编辑距离的软指标，不是整串完全正确率。真实文字不可辨识时仍可能幻觉，保真需要字符真值与物理证据。固定token或GFLOPs比较全图均匀、简单ROI、Foveated、OMA/CDD；按漏检/小字/边界/背景分层，单列完整时延。不改现有执行器。
## References
- https://arxiv.org/html/2612.25817v1
- https://arxiv.org/abs/2603.23491 (Foveated Diffusion)
- [文字事实保真专题](../surveys/scene-text-faithfulness-and-reasoning.md)
