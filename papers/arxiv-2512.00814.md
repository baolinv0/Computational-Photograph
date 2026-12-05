# IRPO: Boosting Image Restoration via Post-training GRPO
ID arxiv-2512.00814 | Haoxuan Xu, Yi Liu, Tianfu Li, Ruolin Shen, Boyuan Jiang, Jinlong Peng, Donghao Luo, Xiaobin Hu, Shuicheng Yan, Haoang Li | v1 submitted 2025-11-30, v3 2026-05-27, v4 2026-12-03; v4 on 2026-12-04 replacement listing; earliest v1 announcement not separately verified. First archived/checked 2026-12-05. Old base is backfill; **Update v4 only**. T03 main, T04/T05/X01; training/reward/executor; GO-E / Boundary refinement + Engineering maturity. Selected v3/v4 sections/tables compared; no independent reproduction.
## 回忆
不是扩散采样GRPO，也不是在线工具Agent。把冻结或保留已有恢复网络的内部调制/路由权重变成有界随机策略，用难样本、候选相对奖励优化；推理使用确定性策略输出，无需在线VLM。
## 原有机制（历史，不计新）
AdaIR原有频域mask/feature调制，Beta参数化策略；困难样本子集约30%，GT保真/质量与VLM专家/任务相关奖励，使用相对候选反馈。Table5原有AdaIR证据：OOD PSNR baseline20.30、hard FT20.22、supervised GDM22.16、reward distill22.89、GRPO23.73；不能把完整收益归为RL，路由/训练监督本身贡献明显。同论文候选与奖励蒸馏对照有价值，但未穷尽等成本训练。已有推理时延报告非手机部署。
## v4 实质变化
新增 Appendix A.5 / Table A.7，第二backbone PromptIR：将三个原生router替换成Dirichlet权重策略，固定prompt bases及encoder-decoder；与AdaIR的Beta mask/feature动作不同。对照匹配hard数据、30 epochs、crop、L1 consistency、deterministic推理。三任务与五个真实退化集（RRSHID、GT-Rain、SIDD、ReLoBlur、LoLi-Street）：
| 模型 | 三任务 PSNR | 五真实集 PSNR |
|---|---:|---:|
| PromptIR base | 32.06 | 21.71 |
| routing | 32.12 | 21.91 |
| GDM | 32.20 | 22.03 |
| full IRPO | 32.40 | 22.54 |
完整相对原模型+.34/+.83dB；SSIM .913→.917、.687→.702。第二种执行器支持训练机制的迁移，但仍是两种可显式调制backbone，不能外推任意恢复模型；同组结果，非独立确认。
## 竞争、边界与行动
PromptIR/AdaIR 为直接适配的既有backbone；层级MoE、静态路由、hard-example FT、reward distillation是竞争路线，生成SR的扩散RL及外部Harness属于不同动作层。旧判断：AdaIR内部策略后训练收益可能绑定频域结构；新判断：至少第二种prompt路由可获较小但正的提升，需继续隔离监督与RL。输入LQ→既有内部动作→候选RGB→离线奖励（GT、质量信号）→GRPO→确定性内部调制→RGB；不主张当前候选有独立真实性保证。最小实验固定数据、初始化、候选数、奖励和训练算力，比较监督GDM、reward distill和GRPO；独立真实域逐图验收，报告训练与完整推理成本。没有证据直接改动手机恢复/TM。
主survey [统一恢复与路由](../surveys/universal-restoration-degradation-routing.md)，IQA Map H2。
## References
- https://arxiv.org/html/2512.00814v3
- https://arxiv.org/html/2512.00814v4
- https://arxiv.org/abs/2512.00814
