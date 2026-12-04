# Not All Noise Is Harmful: Towards Perception-Aware and Controllable Joint RAW Image Denoising and Demosaicing

ID arxiv-2612.01004 | Qianjun Huang, Qingguo Liu, Hui Zeng, Kai Zhang, Jian Yang | Nanjing University; OPPO Research Institute（论文署名）| NeurIPS 2026；OpenReview页面的可访问摘要记录至少于2026-11-26更新，arXiv v1 2026-12-01；本周新增为arXiv全文、公开代码/测试脚本与四机型数据入口，非首次公开研究。T01/T03/T04；采集后早期ISP、训练、部署。GO-E / Material accessibility update + Boundary refinement。原文全文与关键表/附录、官方代码README已核；未独立复现。

目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [下一步](#下一步) · [references](#references)

## 快速回忆

把“去掉多少噪声”从固定训练结果改成连续控制量：训练时显式制造噪声水平与去噪强度不一致，同时只保留亮度噪声、压制色度噪声。真正的决策增量不是更高PSNR，而是把RAW联合去噪/去马赛克从单点最优改成可交互的感知—保真曲线。

## 机制

双向可微ISP将sRGB变为带Poisson-Gaussian噪声与模糊的Bayer RAW；噪声图乘以 `1-ω` 输入NAFNet骨干。半数训练样本把原噪声残差按ω注入Bayer采样位作为目标，另一半维持干净线性RGB监督以保留去马赛克知识。第二阶段冻结骨干，以YUV目标只替换干净UV，训练裁剪encoder/middle-block的轻量adapter；DAConv以噪声先验生成空间可变卷积权重。

## 证据与边界

- DND：ω=0时sRGB 39.986 dB / 0.9606 SSIM，略高于TENet++ 39.733 / 0.9559；不同ω在失真与无参考感知分数之间移动，不能用单一分数宣称全局最优。
- 四台手机实拍包括OPPO Find X7 Ultra、Huawei Mate 30、iPhone 13 Pro、Xiaomi 12；无GT，只报告MUSIQ/HyperIQA/MANIQA与视觉比较。30名高校研究者/摄影爱好者、10图单选中本方法四个ω结果合计69%，样本小且参与者并非普通用户总体。
- 6.569M参数；论文表3在未明确端侧的平台上报告2048² 0.235s、4096² 1.084s、1.214T MAC。它不是手机端到端相机时延、功耗或热稳定证据。
- 附录清单称投稿时未公开代码/数据；当前官方仓库已提供测试脚本、四机型数据下载与DND流程，故本周属于“可复现实验入口新增”，不是新研究。模型权重、许可与训练全流程仍需实查。
- 控制量ω是“保留噪声百分比”而非绝对噪声标尺，重噪与轻噪的合适值不同；当前需人工选择。跨CFA、跨传感器噪声建模与自动控制未证明。

## 下一步

固定同一RAW和显示管线，按ISO/照度/纹理区分层扫描ω；用区域噪声色度、边缘保真、伪色和真实用户偏好联合拟合自动控制器。端侧验证必须报告sensor输入到显示输出的墙钟、峰值内存、功耗和热降频，不能拿MAC替代。

## References

- https://arxiv.org/abs/2612.01004
- https://openreview.net/forum?id=65RYxUOsF9
- https://github.com/hqj9994ever/JDD-PRO
