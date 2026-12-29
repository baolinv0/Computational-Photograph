# PercepTune: Human-Perception–Guided Code Search for Graphics Programming

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.40376；Ethan Chen、Frank Yang、Jiwon Chang、Alexandre Chapiro、Yuhao Zhu（University of Rochester / Meta）。
- arXiv v1 submitted 2026-12-24；官方 cs.GR 公告 2026-12-25；最早可核验日期为 v1 日期（更早独立公开材料未找到，非穷尽）；first candidate 2026-12-26；first archive / checked 2026-12-29。backfill，非新通知。
- 主 T04 Q2/H2/H1；连接 X01/T06；评价、研发策略、部署；GO-E（跨领域系统机制与工程对照），Bridge + Boundary refinement。非 ISP 实测。
- 核验：原文 HTML v1 §§3–6 选段，Table 1、Fig. 6–8 描述、Appendix A 选例；前序原摘要；非独立复现。decision_key: application_calibrated_perception_and_hierarchical_pareto_program_search.

## 快速回忆

将质量—成本联合优化拆为三个变量：LLM 提出程序结构和参数空间，概率模型选择值得真实执行的参数，人类配对偏好校准目标应用的感知距离。离线搜索后得到可直接运行的程序；不需要逐帧 LLM。重要边界：自定义评价器在两项 VR 应用有收益，但传统显示器上的 Quake 2 RTX 未见显著增益。

## 精读记录

目标由开发者指定的 seed renderer、参考画面、目标设备和观察任务共同定义；非任意审美或事实重建。HPS 维护长会话提出带参数范围的 hyperprogram；每轮 CPS 提议 30 个具体程序，实机计时和 FR 质量进入跨结构共享观测表 CPPT。每种结构从 Sobol 与当前前沿附近的扰动共抽 1024 候选，用性能分布的期望 hypervolume improvement（EHVI）决定试验优先级。Fig. 2：前 15 轮用 ColorVideoVDP，再拟合应用专用质量；非在线每帧重新搜。§4.3/5.3：参考与候选的亮色/空间频率/时间频率/视网膜偏心度对比度误差，11 个权重/标度参数，1000 个 2-IFC 配对选择最大似然拟合 JOD；1 JOD 差定义为 75% 偏好概率。FR 推理所需的原始参考与显示条件不能省略。

| 证据（作者） | Godot Mobile | 3DGS.cpp | Quake 2 RTX |
|---|---:|---:|---:|
| Table 1 设备、场景 | Quest Pro / 10 | Quest 3 / 10 | A10M / 5 clips |
| §6.3 full vs No-Human，N=8 | 82% | 68% | 51%，不显著 |
| §6.4 full vs blackbox，N=6 | 61% | 76% | 无显著优势 |
| §6.4 full vs LLaMEA-HPO，N=6 | 65% | 66% | 无显著优势 |

§6.2 Fig. 6：不加人评的版本相同 LLM 花费下优于两基线的若干区间；最终约 $16–32 前沿相对 $50 blackbox 未发现显著差别（不能推为统计等效）。评价场景数是作者的计算成本代理，非完整墙钟/耗电；1000 对另需约80分钟人力/次。§6.3/6.4 按近似时延配对进行人评，测试者少且多场景/重复观测，不能把每次选择当独立用户；需要 participant/scene 层级审计和跨场景独立验收。原参考渲染并非现实场景的物理 GT。

## 证据边界

结构/参数分离已有 LLaMEA-HPO (2024 arXiv/2025 journal)，PercepTune 直接采用其作为竞争基线；ColorVideoVDP 是固定显示感知指标强基线且共享作者 Chapiro。AutoIR 是独立任务上的共同抽象：离线科研控制器，优化退化/训练器 vs 现有渲染程序；不能从共同思想推断继承。现有 Observer Model 卡片仅作关联线索，本次原文重取失败，不继承数值。独立最强解释：可枚举结构+同预算多目标参数搜索、固定 CVVDP 已足够；Quake 2 反例支持按应用选择是否重新拟合指标。比较需固定设备、真实执行预算、LLM花费、人评预算、参考/留出内容，并独立测最终人评和保护目标；分别报告可达性、可发现性和可选择性。当前不声称手机 ISP 端侧、任意风格偏好或跨设备泛化验证。

最小行动：在新任务只建立固定程序的参数扫描与冻结 FR 指标基线，再比较结构搜索/评价校准的额外收益，保留不需 Agent 的部署执行链。主专题：[显示与观看条件](../surveys/display-viewing-conditioned-visual-quality.md)，交叉 [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。

## References

- https://arxiv.org/abs/2612.40376v1
- https://arxiv.org/html/2612.40376v1
- https://arxiv.org/abs/2401.11485 （ColorVideoVDP）
- https://arxiv.org/abs/2410.16309 （LLaMEA-HPO）
- https://arxiv.org/abs/2612.30322 （AutoIR，跨任务综合关联）
