# GoLoIR: A Global-to-Local Image Restoration Agent with Closed-Loop Mixture-of-Skills Evolution

canonical arxiv-2612.16716 | Qiyuan Guan, Xiang Chen, Jinshan Pan (Nanjing University of Science and Technology) | arXiv v1 2026-12-10; 2026-12-12 candidate already covered; 2026-12-13 backfill, no new alert. Main T06; secondary T03/T04/X01; roles strategy, execution, evaluation, experience. PROBE / Boundary refinement + Supporting evidence. Earlier public evidence not exhausted.

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

## 快速回忆
问题：全局恢复改变局部残余退化，技能应随阶段和当前状态组合，而非一次性规划。增量：带关系的外部技能图 + 全局后重新诊断局部；不是首次提出经验更新，SkillIR/SIR-Agent已有前序。最重要的反证：技能演化开关同时开启候选路径搜索，不能将全部收益归给跨任务学习。

## 精读记录
- 在线：混合退化图→全局技能路由与执行→残余退化检测→定位、扩框裁剪→局部候选→正质量增益筛选→feather融合→整图NR-IQA选融合顺序。少于6个保留patch穷举排列，否则按面积降序。无保留patch回退全局结果。预训练Qwen3-VL/LLaVA、DepictQA、Grounding DINO及八类退化工具；作者称使用公开权重不微调。15%扩框、16像素feather。
- 经验层：阶段相关技能存条件、动作、结果；关系包括依赖、组合、冲突等。按退化置信/严重程度匹配和历史能力选子图。开启演化同时执行备选完整工具链并按NR-Q选优；连续5次匹配比较同向才更新技能优先级、适用条件或能力，边仅有对应关系证据才修订。更新跨episode保留。关闭时直接执行首选链。非参数训练，不等于无探索成本。
- Table5 global-only 20.4368 dB、local-only 16.1326、local→global 19.8595、global→local 20.9169；最后一组LPIPS .2292，略差于local→global .2271。Table6同4KAgent工具池，PSNR 17.5805→18.8251，LPIPS .2508→.3221（变差）；换GoLoIR工具池后20.9169/.2292。Table7静态skill 22.6495→开启evolution 23.2896 dB (+0.64)，但搜索与更新未隔离。Fig7技能数8→16，19.27→18.35 dB（作者报告，非通用最优粒度）。
- Table4 service-based runtime：AgenticIR 94.4s、4KAgent 528.4s、GoLoIR 339.8s；4张A800 80GB为实验平台，非手机部署。RealMixDeg 43张自然图，无FR真实GT证据；Table3 MUSIQ 71.0003 vs JarvisIR 70.9693，不能据此宣称真实细节更准确。MiO100 Group B PSNR 20.2349 vs AgenticIR 20.5013 (Table1)，并非全面领先。

## 证据边界
核验 v1 方法3.1–3.3、实验表1/3–7、部分4.1；未独立复现，未验证项目可执行代码、训练/测试经验隔离细节、旧任务回归或长期计算摊销。SkillIR（2026-09-18）按单动作验证状态提交，SIR-Agent（2026-11-20）回放旧任务与修订规则；二者本轮原始摘要已核验，全文重新核验受限。GoLoIR原文引用SkillIR；与SIR-Agent的并列为综合比较，非继承。新增机制不等同于可靠因果归因。最小实验：固定工具池、候选链、NR搜索器、次数及预算；比较固定技能+搜索 vs 更新技能+同搜索，在后续不参与更新的场景、冻结搜索预算下评估FR/局部保护、旧任务回归、总成本。保持当前项目方案不改。

## References
- [arXiv v1](https://arxiv.org/html/2612.16716v1)
- [项目入口](https://github.com/guanqiyuan/GoLoIR)
- [SkillIR](https://arxiv.org/abs/2609.21468)
- [SIR-Agent](https://arxiv.org/abs/2611.27285)
- [AgenticIR 主专题](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)
