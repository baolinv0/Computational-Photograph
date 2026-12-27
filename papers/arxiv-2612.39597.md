# On the Transmission of Image Quality Cues in Vision Encoders

- ID: arxiv-2612.39597 | v1 | authors: Jiangcan Jia, Zihan Gu, Anran Ding, Lulu Zhao, Hua Zhang, Haichuan Song
- arXiv first submitted: 2026-12-23; earliest public evidence verified: 2026-12-24 preprint date (earlier distinct public artifact not established); checked: 2026-12-27; first archived: 2026-12-27; backfill, not a new alert.
- T04 H1/Q2; secondary X01/T06; evaluation/training. PROBE, Counter-evidence + Boundary refinement. verification_scope: original v1 HTML selected Sec.3, Tables 1–2, Sec.5 limitations; no independent reproduction.

## 快速回忆
IQA微调的局部收益依赖其余网络的状态；在固定输出头的条件下，单独有益的权重更新叠加后可能损害跨域质量排序。保护已有质量子空间是可检验的替代机制。

## 精读记录
- Sec.3.1固定RALI的输出归一化、投影、PCA和prototype scorer；21个重叠四层窗口分别从CLIP加到冻结骨干、从完整RALI撤去。六外部数据集平均SRCC的边际效应21/21反转，KonIQ仅1/21；外部排名Spearman -0.804。窗口重叠、同一模型，不是21次独立复现。
- Sec.3.2 权重插值alpha=.6→1，外部SRCC .7745→.7549，KonIQ .8957→.9174。简单插值是强基线；Table 1 scalar更新Head-8外部 .770 vs Full-2D .757，CIFAR-100 zero-shot 45.1% vs 33.1%。选择参数必须使用独立开发域而非目标测试集。
- Sec.4–5：冻结视觉编码器，源域选择参考层与rank-8质量子空间，约束后续残差沿该子空间的写入，ridge评分；另一分支在Qwen2.5-VL-7B patch merger采用spatial/token relay。训练KonIQ MOS（7,046训练图）；推理单图NR，输出质量标量，非源图事实审计。源域选层block14七数据集mean SRCC .770，距公开RALI .009；CIFAR-100 zero-shot 75.85%。探索性block18按七数据集结果选gain，排除正式排名（Table 2）。空间relay的跨域优势主要由CSIQ贡献，token relay与matched-budget LoRA外部平均接近、PIPAL更好且视觉接口probe损失较少（结论段）。
- 竞争/互补：RALI是直接被审计的模型，原始摘要支持其蒸馏质量文本表示路径；Lost in Read-out（2026-11-17）原始摘要指出语言最终读出问题；此处视觉骨干内信号传递，非同一故障位置。SightLine仅作为已有地图的待复核关系线索：可读性、任务使用及选优仍须分开。

## 证据边界与行动
局部反事实不证明跨所有模型的普遍负交互；MOS跨域相关性不是事实保真或控制收益。单MLLM骨干、单源监督；未证移动成本。固定候选与离线人工标签，比较冻结中层ridge、最终层ridge、简单权重插值、源域选择的保护子空间及同预算LoRA，分域报告排序和识别保留；若使用作Judge，另测候选选择收益。原有项目不变。

## References
- https://arxiv.org/html/2612.39597v1
- https://arxiv.org/abs/2510.11369 (RALI)
- https://arxiv.org/abs/2611.22564 (Lost in Read-out)
