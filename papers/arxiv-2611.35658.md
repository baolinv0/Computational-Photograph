# R²LR: Reliable Reward Learning for High-Fidelity Reference-Based Image Editing
ID: arxiv-2611.35658 | Xijie Huang, Donghao Luo, Chao Wen, Chengming Xu, Peng Tang, Caoshuo Li, Xu Peng, Yongqi Yang, Xuyi Hu, Junyi He, Chengjie Wang, Yanwei Fu (Fudan, Tencent YouTu, Cambridge, Shanghai Innovation Institute)
T04 / T05,T06,T02 | data, evaluation, training | GO-E (supervision engineering) | Boundary refinement / Counter-evidence
Earliest verified arXiv v1 2026-11-26; announcement 2026-11-30; first covered/checked 2026-12-01. §3–5, Tables1–4 and Appendix D/E selected sections checked; no independent replication. Earlier public sources not exhausted.
Decision key: separate noisy label informativeness from systematic score bias; recover difficult supervision before filtering.

## 快速回忆
评分错误分两种：能看出差异但标尺偏移、根本没看出而猜测。用少量相对人工锚点拟合两通道，再只对高风险标签重评分、筛选并校准；用修复标签训练四维reward。
## 精读记录
离线：50k源/参考/指令条件→300k编辑候选→Qwen3-VL-235B-A22B四维0–5评分（参考、指令、源保留、画质）+20k人工锚点→EM拟合每维可靠性门与指令条件混淆矩阵、猜测分布→低可靠项检索人类示例ICL重评分→过滤与后验校准→250k同条件pair训练Qwen3-VL-8B一轮，可靠性加权同分约束。在线单次对候选评分；下游Edit-R1/DiffusionNFT用四维均值优化Qwen-Image和FLUX.2 klein base 4B。Agent选择/修订不是本文验证对象。
Table2 同8B同250k pair：tie-aware mean 原自动 .544 / Direct EM .585 / 无ICL .587 / 完整 .594；strict non-tie .716/.756/.763/.772；all-four tie-aware .160/.189/.197/.213。大头来自EM校准。Table1 人类留出1000对；完整 .594 tie-aware，.772 strict；Gemini-3.1-pro .549/.533，后者Pres tie-aware .700高于本文 .672。普通测试时two-shot令Qwen3-VL-8B strict .131→.061，支持“提供示例≠更好判断”。Table4 20参与者各评10案例、整体分无ICL2.992→完整3.775；作者小样本用户研究非独立复现。附录D 20k人工锚点40–50人日，自动评分/ICL/EM 5GPU约6.5天。
## 证据边界
校准可改变监督而非补充缺失像素证据；混合模型的可靠度不是真值概率的普适保证。留出pair同任务域，跨相机/多参考数量外推未证明；All4仅.213。RL主表GPT评分，人工研究规模有限。保持原始硬失败验收；同骨干同预算人类直接训练、单调校准和置信过滤为强对照。最小实验：固定候选池，按四维人工标注，分层比较直接评分/单调校准/两通道修复的错误分类与winner一致率，而不先更换executor。
前序：Dawid–Skene 1979（EM标注误差，共同机制，非声称直接继承）；EditReward 2025/ICLR26（人工偏好，原文明确沿用ranking loss）；SpatialReward 2026（空间证据）、CheckDistill 2026（清单蒸馏）、PreserveReward（局部/全局教师）。与AutoRef互补，不能由reward改善推断其修订成功。
## References
- https://arxiv.org/html/2611.35658v1
- https://doi.org/10.2307/2346806
- https://arxiv.org/abs/2509.26346
- https://arxiv.org/abs/2602.07458
- https://arxiv.org/abs/2610.26740
- https://arxiv.org/abs/2611.34446
- https://arxiv.org/abs/2609.35530
