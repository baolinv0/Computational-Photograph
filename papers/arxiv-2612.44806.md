# Pair-IQA: Reference-based Image Quality Assessment via Guided Inspection

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID: arxiv-2612.44806; Guanyi Qin, Bohan Fu, Wenjie Liao, Fazhan Zhang, Runze Hu, Lei Zhang. NUS/OPPO/BIT/Nankai/PolyU.
- earliest_public_verified: 2026-12-28 (arXiv v1 submission/full text; earlier exact-title sources not established); first_covered/checked_on: 2026-12-30; source_version: v1. GO-E. T04 Q2/H1/H2; T06/X01; evaluation/strategy. Bridge + Boundary refinement. Selected original HTML §§3–4, Appendix E; not independent replication.
- decision_key: symmetric_pairwise_quality_and_adaptive_evidence_acquisition.

## 快速回忆
同内容两候选不必假设任何一个是完美参考。先比较原始图像，必要时同步局部放大或将两图亮度向共同分布调整，再更新选择。与 A-FINE 不完美参考感知评价、同组 Tool-IQA 单图工具检查相比，增量在于双图证据接口和条件化检查；不是发明放大/调亮，也不是事实保真。

## 精读记录
在线 A/B→初步判断+检查问题→可选 Zoom（匹配位置，边缘/差异统计辅助选择）或 Equalizer（五个亮度分位中点、gamma 0.65–1.55 搜索、色度缩至0.35）→原图及补充视图→二元偏好。工具本身CPU、无参数；不改变实际交付图。离线 KADID-10K 49训练源内容/6125失真候选/42875有序配对，以MOS顺序为标签，Qwen3-VL-8B全参GRPO，准确+格式奖励，无工具轨迹真值；16 A800×约36h，10 epochs。§4 Table1 DiffIQA 30514严格偏好对，A-FINE两方向78.5/82.3，Pair-IQA82.6/85.3，按63:37加权83.6 vs79.9。传统保真指标在参考更好方向常>89%，反向<39%，这不构成对真实保真指标的反驳。
Table2 KADID: 原模型直接79.9、工具81.1；ACC-only FT84.7、完整91.6；未调用工具的88.1%子集88.5→95.6，整体差不能全部归因工具。Table6同1650 tool-selected对，FT56.38、FT+取得的证据58.35、完整62.24。Appendix E最强固定视图90.6 vs adaptive91.6；4 GPU/48并发、不计初始化预热，GPU h减少53.1%；相对直接Qwen3 Table5 8.33→4.87 pairs/s、P95 3.13→6.45s、1.85→3.16 GPU h。等预算/同提示/同训练策略尚未完全隔离。

## 证据边界
Tone equalization可能隐藏曝光/颜色缺陷，附录还报告仅Equalizer引入A/B选择偏差；原图必须参与最终判断。数据是同内容、已对齐的候选，未证跨设备非配准、个性审美或真实细节保真。判别实验：固定候选、训练与预算，比较原图直接/固定同位crop/自适应，分别统计MOS排序、曝光方向、真实保真、延迟、选择遗憾；当前执行器和IQA不因论文直接替换。历史关系：A-FINE为同参考问题直接引用，Tool-IQA同作者前序；Zoom-IQA为独立互补路线，非继承。作者结果为局部证据，不是共识。
## References
- https://arxiv.org/html/2612.44806v1
- https://arxiv.org/abs/2503.11221 (A-FINE)
- https://arxiv.org/abs/2606.16082 (Tool-IQA)
- https://ethanliang99.github.io/ZOOMIQA-Projectpage/
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
