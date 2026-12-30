# Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID: arxiv-2612.45136; Tianyi Xiong, Chenxi Liu, Chunyuan Deng, Jinfa Huang, Kaiyu Zhang, Xiaofang Wang, Ramani Duraiswami, Xiaoyu Sun, Shuyan Dong (Meta Superintelligence Labs/UMD/Rice/Rochester).
- earliest_public_verified: 2026-12-28 (arXiv v1 submission/full text; earlier exact-title sources not established); first_covered/checked_on: 2026-12-30; source_version: v1. GO-E. T04 Q3/H1/H2; T05/T06; data/evaluation/training; Bridge + Boundary refinement. Original HTML §§3–5 tables selected; not independent replication.
- decision_key: executable_counterfactual_preference_construction.

## 快速回忆
把目标属性写成程序约束，用程序构造正负图像、记录可验证差别，再训练只看像素及指令的Reward。不是用生成器自由造图再让Judge猜哪个更好。与文本rubric互补：前者定义验收条件，后者在可表达范围内构造差异证据。

## 精读记录
离线 HPDv3随机10k prompts+每对一张参考图（丢弃原人类偏好标签）→GPT-5.6-sol产生SVG及可执行predicates→Edit受控违规或Resample独立程序按违规数排序→代码+视觉筛查→Edit可选Qwen-Image-Edit对称自然化→保留差异元数据。GRPO Qwen3-VL-8B/Qwen3.5-9B，5 rollouts、200 steps，verdict reward+0.2×由模型语言骨干判别解释是否匹配已知差异的辅助reward。线上prompt+图像A/B→解释+偏好；无需SVG。离线构造真值仅限程序表达属性，不是照片真实质量。
Table3 8B五组macro：untuned69.4, Edit71.8, Resample73.3; 去代码分别69.1/70.3（−2.7/−3.0pp），Resample去predicate71.1，去辅助reward各−0.6pp；编辑自然化移除−1.0pp。不同构造方式也改变图像分布，非单因素严格因果。Table1 9B Edit MMRB2总体69.2 vs base66.2、HPDv3-trained65.4；GenAI-Pairs90.0 vs87.0/86.9；HPDv3测试65.6低于人类标签训练67.8。Table2 SD3.5-Medium GenEval base67.7、9B原始Reward74.4、Code2Pref Edit78.6；UniGenBench++ short/long 62.4/66.2 vs原始9B Reward63.3/66.3，不能声称所有维度均胜同骨干对照。

## 证据边界
SVG对计数、属性、位置、颜色、文字可检查；真实摄影光照、材质、风格、自然度与美学无明确监督。自然化可破坏原设计差异，必须检查渲染后证据；代码正确也不等于图像可感知差异。强教师、图像源和额外reasoning监督/完整构造成本可能解释部分增益，未证相同总预算最优。与Auto-Rubric-as-Reward明确标准为互补；EditJudge-Bench受控合成审计为相邻思想（旧卡仅线索，原文重取失败，未继承数字）。不等同真实RAW PGT。最小判别：固定真实照片及渲染候选，显式控制曝光/局部色偏/锐化，使用已知参数构造专项配对；对比同规模人工标签、VLM标签、程序+视觉审计标签训练同骨干，独立真实照片盲评及真实候选选择遗憾。避免用预设方向替代审美。作者结果为局部证据，非共识。
## References
- https://arxiv.org/html/2612.45136v1
- https://openenvision.github.io/AutoRubric-as-Reward/
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
- [成像数据合成](../surveys/imaging-training-data-synthesis.md)
