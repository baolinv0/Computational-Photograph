# Choosing What to Adapt to: Camera Control for Test-Time Adaptation (CAPTA)

ID arxiv-2612.06741 | Hongjun Suh, Young D. Kwon, Hyung-Sin Kim (SNU / Samsung AI Center-Cambridge / Cambridge) | T01 main; T04/T06/X01 secondary | capture, policy, online adaptation, evaluation | GO-E / New route + Counter-evidence.
arXiv v1 2026-12-04, official new listing 2026-12-07, first covered 2026-12-08; earlier public disclosure not exhaustive. Official listing and v1 extracted original PDF pp.1–3 checked; official abs/html/pdf direct access failed, mirrored submission history checked. Not independently replicated.

## 快速回忆
采集设置不只改变当前预测，还决定后端在线学习的数据分布；冻结模型最优的曝光未必是适配后最优。不是联合摄影3A，也不是新的TTA算法。

## 精读记录
离线匹配重拍测每设置的 frozen accuracy、TTA stream accuracy 与后验固定设置参考。在线已知稳定光照下做亮度校准；前192场景用冻结模型置信度+强度直方图熵探索 ISO/快门/光圈27格，默认提交第一名设置，再用 TENT 或 SPA 每64图更新一次；每场景仅一采集（搜索阶段预测计入总分）。可选 BatchNorm statistics repair probe 不更新权重，依据归一化后预测熵重新排候选。历史对照：Lens ICLR25 每场景选采集；ES-Suite 2026 匹配采集审计；CAPTA 是同团队、引用Lens的数据/问题延续，不是独立复现。
作者 pp.1–3：720个模型/腐蚀/光照组合中126个（18%）的适配后最佳设置超过frozen-best至少1pp，平均4pp；其余在1pp内。四模型平均相对AE+16.7pp、相对每场景27图Lens+6.6pp。BN probe约减半固定设置选择遗憾，但10,000预测的整体准确率立即提交在R18/R50分别高0.5/0.7pp。R50 top5含适配最佳86%，top1 59%。说明选择精度与总在线效用不能混为一谈。

## 证据边界
ImageNet-ES Diverse为1000张打印图重拍，10次pass，稳定光照；ImageNet-C腐蚀在采集后加，非全实景动态流。后验固定设置最佳不是所有动态策略上限。搜索/训练/推理计算与真实传感器切换功耗尚未独立核验；缺少动态照明、持续新场景、摄影目标、AF/AWB和手机端E2E验证。最小判别：固定候选与在线更新预算，对比AE、冻结模型选setting、熵/置信度固定提交与oracle；报告当前效果、未来学习收益、搜索损失。当前摄影方案不因该文改变。
## References
- https://arxiv.org/abs/2612.06741
- https://borowiecki.dev/abs/2612.06741
- https://proceedings.iclr.cc/paper_files/paper/2025/hash/ec14daa5c50745f83fb27f685f8dfc22-Abstract-Conference.html
- https://arxiv.org/abs/2612.03112
- [Capture Map](../surveys/task-conditioned-capture-selection.md)
