# Clarify Before You Edit: Resolving Ambiguity in Intent-Aligned Image Editing

- ID: arxiv-2612.46362; ClarA / ClearEdit.
- Authors: Anya Ji, Akshit Bhalla, Fabian Caba Heilbron, Alane Suhr, Zhihong Ding, Luis Figueroa (UC Berkeley / Adobe Research).
- Earliest verified public source: arXiv v1, submitted 2026-12-29 10:38 UTC; first covered / checked 2026-12-31. Earlier distinct public source not established by exact-title search; not exhaustive.
- T02 main; T06/T04/T05 secondary; roles target, strategy, data, training, evaluation. GO-E / Bridge + Boundary refinement.
- Verification: original HTML v1 selected §§2–7, Tables 1–3, Appendix A/G; no independent reproduction.
- Canonical survey: [摄影属性目标与编辑器控制](../surveys/photo-attribute-targets-and-editor-control.md).

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

## 快速回忆
目标未确定时，增加生成器能力或搜索预算不能保证用户真正喜欢结果。利用多个合法编辑结果之间的属性分歧，离线挖掘需要澄清的目标；在线只从源图和指令预测问题，收集用户信息后再编辑。并非首次主动澄清：Hahn 等 ICML 2025 已提出主动 T2I 对话及 belief graph；新作明确引用该路线，增量在编辑结果分歧驱动数据和何时不问。

## 精读记录
离线：五源编辑数据抽样→缩短原指令→五种生成器执行→保留至少两个有效结果→属性级差异→过滤伪影、已指定属性及无关问题→ClearEdit 9,846任务 / 31,869问题（85/5/10划分）。用完整/部分补足指令的增强学习选择性提问。Qwen3-VL-8B LoRA SFT后GRPO，问句匹配F1奖励，视觉塔与投影器冻结。在线：源图+请求→ClarA问题集（可为空）→用户答案→改写指令→现有编辑器→图像；实验中回答者和改写器为GPT-5.4，未部署真实用户对话闭环。
Table 1: Qwen3-VL-8B LoRA未增强对clear请求100%提问，增强后13%，ambiguous 96%；增强LoRA+GRPO为14%/96%，问句F1 .74（增强LoRA .70）；Claude-Opus-5 F1 .66且clear 93%提问。clear原始仅1.2%，增广定义并非天然真实用户分布。
Table 3: 973个原始含歧义测试任务，三种编辑器，参考目标供GPT-5.4模拟用户并判定意图。未澄清56.8%，zero-shot Qwen 62.9%，Claude 78.4%，增强LoRA 81.8%，ClarA 82.7%，gold问题92.6%。EditScore 7.55→8.12。GRPO相对增强SFT仅+.9pp，非全收益来源。Table 2 人工验证300对、928票，judge与多数人判断一致79%；仅差1个意图时60%。作者证据，不是独立人类用户端到端试验。
Appendix A: SFT 4 A100 ×约1.5h；GRPO 8 GPU ×约9.4h（6策略+2judge）；不含五编辑器、数据生成/评价API、交互成本。

## 证据边界
模拟用户从目标图得到的信息是oracle式额外目标信息；不能把提升全部归为Agent推理或认为真实用户都会回答同样问题。训练和验收题目来自同源构造；同一种模型参与模拟与判定，人工仅验证部分排序，不是实际交互收益。多个编辑器可能共享默认偏差；分歧不等于用户在乎，用户可能没有固定偏好；没有比较真实提问摩擦、总时间与直接候选预览的同预算收益。与ATune的属性目标和AutoRef的外部执行组织互补，不代表直接继承。建议最小实验：固定真实用户目标、编辑器、生成预算，比默认渲染、固定短属性询问、分歧驱动询问或候选预览；独立用户满意度、改动范围、问题数及总成本，保持执行器可达性独立。
记忆锚点：先确定目标是否缺失，再决定是否需要搜索或执行。

## References
- https://arxiv.org/abs/2612.46362 ; https://arxiv.org/html/2612.46362v1
- Hahn et al., Proactive Agents for Multi-Turn Text-to-Image Generation Under Uncertainty, ICML 2025, https://proceedings.mlr.press/v267/hahn25a.html （官方摘要重新核验）
- [ATune](arxiv-2611.16236.md)（旧卡线索；本轮原文重取失败，不继承数值）
- [AutoRef](arxiv-2609.35530.md)（本轮官方摘要重核）
