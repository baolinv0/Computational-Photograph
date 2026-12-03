# LiveSeed: Attention Entropy Knows Which Seeds to Keep

ID arxiv-2612.00114 | Alex J. McDermott, Silpa Vadakkeeveetil Sreelatha, Anjan Dutta, Yi-Zhe Song (University of Surrey) | v1 2026-11-30 18:16 UTC; cs.CV public announcement 2026-12-02; first_covered 2026-12-03. Official repo created 11-18 with substantive dated commits 11-18/21, exact first-public visibility unknown; conservatively backfill, no separate new alert. T04 / T06,X01; evaluation/strategy/deployment; PROBE / Bridge + Boundary refinement. Original v1 §§3–5, Table1, Appendix B/C/H selected; no independent replication.
目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [References](#references)
## 快速回忆
在多seed生成还未完成时，用去噪器self/joint attention归一化熵预测结构质量，只完成幸存候选；离线必须按同prompt种子池校准，在线无需外部评分网络。不是提高执行器能力，也不是最终保真验收。
## 机制
对image-query attention row计算归一化Shannon entropy，平均heads/queries，再在同prompt seed池标准化。Fast选择少量带符号读数，Max对多读数拟合ridge；以HPSv2.1或人工标注离线校准每个backbone；在线批量部分去噪→早退排序→剪枝→仅幸存者完整解码。与ABSS(2026-05-19，原始摘要)的core-token cross-attention直接竞争，原文明确引用并重跑同seed；不称首次attention early selection。
## 证据与边界
- §4.1/Appendix B：六backbone同seed 54个held-out pool×metric cells中Max高于ABSS 42项（8显著），相同退出点41项；不是42个独立数据集。A100，50步第5步Fast耗时为ABSS的.69–.84，包含后者LLM调用；不同尺寸/模型时间不拼排名。
- §4.3：跨模型N=10人评偏好+0.12 z（95% CI .03–.21），第一选择12.4% vs random10%；部分单模型不显著。跨prompt质量预测与同prompt ranking须分别校准。
- §5最关键反例：等计算完成两张并用PickScore选优，在未见指标上所有模型持平或优于本法；多预算reward best-of-k占优。无softmax的SANA不适用，四步Turbo收益有限，数量/细粒度属性弱。没有真实恢复或多参考身份保持证据。代码/数据官方repo存在（未运行）。
最小判别：固定真实恢复或多参考编辑的同一执行器、seed池、预算与独立事实判定，离线完成全池做oracle，再测试早退的hard-failure漏检和好候选误剪率、墙钟；对照同成本两完整候选+外部Judge。只用作低成本淘汰明显结构失败的候选，不替换最终验收。
## References
- https://arxiv.org/abs/2612.00114 ; https://arxiv.org/html/2612.00114v1
- https://github.com/alex-mcdermott/LiveSeed ; https://github.com/alex-mcdermott/LiveSeed/commit/0708df478f50c0401fae40f91bb434aeae384e66
- https://arxiv.org/abs/2605.19532 (ABSS)
- [主专题](../surveys/artifact-grounded-reward-and-verification.md)
