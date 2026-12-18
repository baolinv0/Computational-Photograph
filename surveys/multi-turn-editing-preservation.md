# 多轮编辑的未编辑区保真：避免误差随交互累积

版本 v0.3｜2026-11-24（CRIE 单请求内部依赖与跨轮状态分离）｜主主题 T06，连接 T02/T05/T04

目录：[问题边界](#问题边界) · [竞争路线](#竞争路线) · [证据与裁决](#证据与裁决) · [在线与离线方案](#在线与离线方案) · [回溯与缺口](#回溯与缺口)

### 2026-12-14｜显式可复用对象状态（PhotoPeel 历史回填）
[PhotoPeel](../papers/arxiv-2612.11925.md)（12-07 v1，12-10已覆盖，非新提醒）与像素级跨轮保持/原图回退路线互补：RGB VAE分别编码对象RGB及alpha、联合生成RGBA和干净背景，另设融合adapter。Table3合成218场景BG PSNR29.00 vs RevealLayer24.03；Table5遮挡区mIoU .204→.734。首次分层误差、隐藏内容生成和融合改动会传播，不能由单次分解指标推出长期编辑保真。调节型修图无需移物时，锁定原图+确定性调节层是强基线；尚无多轮/手机证据。[场景合成](object-scene-composition-and-relighting.md) 是独立融合问题。

## 问题边界

同一照片连续多次文本编辑时，输出被反复作为下一轮输入。需要同时测：当轮意图是否满足、保护区域是否变动、文字/人脸/几何是否失真、每轮累计误差和完整成本。本专题关心**模型执行过程的多轮稳定性**，不是 Agent 自动选动作的正确率；与 [CameraPaper AgenticIR 综述](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md) 的 control/judge/rollback 属互补，保留该 canonical survey 不复制正文。

记忆锚点：**同一个模型单轮优秀，不意味着连续 10 次仍保持原有背景；单轮未编辑区少量泄漏可以在后续轮次累积。**

## 竞争路线

| 路线 | 在线输入/动作 | 离线监督及主要机制 | 能解决 / 不能解决 |
|---|---|---|---|
| 原样串行模型 | 每轮输入上一轮 RGB/指令 | 常规单步编辑训练 | 低集成成本，误差逐步叠加 |
| 每轮回原图/状态回滚 | 原图+累计意图 | LLM/Agent 保留原始观测、重写意图 | 降低累积污染；完整累计意图可能难以表达 |
| ROI mask/硬 compositing | 原图/保护区域 mask | 推理期分割/ROI 保护 | 可显式锁像素，边界融合/阴影不连续 |
| **跨轮有效属性与当前载体分离** | 当前proposal + 活跃目标 + 历史颜色证据 + 当前/旧ROI mask → 定点Oklab编辑；缺材质时生成新载体 | [TRACE](../papers/arxiv-2611.25648.md)：冻结编辑器，active goal retirement、carrier acquisition、tonal calibration、complete-request check | 同一目标区域内保留颜色但更换材质；有窄任务增益，通用多轮几乎与Core持平，额外VLM/生成成本未消除 |
| 跨回合 rollout / distill | 连续编辑历史和 teacher | [MT Forcing](../papers/arxiv-2610.25404.md)：对 student 自己历史和一次完成累计意图 teacher 对齐 | 训练较重；不能自动保证任意操作/区域条件 |
| **生成轨迹尾端保真训练** | 常规编辑器+已有指令 | [TailSteer](../papers/arxiv-2611.06741.md)：自生成局部训练数据/保护区 endpoint，前段模仿 base，末段纠偏 | 同步降低长期泄漏但可能轻伤单轮能力；不解决指令理解 |
| 执行前后选择/验证 | 动作、候选与 ROI 检查 | Judge/Router 可拒绝或原图重试 | 提升可发现/可选性，不扩大生成器能做到的候选集合 |

**关系说明**：MT Forcing 与 TailSteer 同目标而训练机制不同；不能由发布时间判定继承。TailSteer 对原图硬 compositing 是训练期替代/互补；对 Judge 是不同系统层。若无同条件对照，不称路线 A 全面胜过路线 B。

## 单请求内部修订与跨交互状态：2026-11-24

[CRIE-Agent](../papers/arxiv-2611.27388.md) 增加独立控制问题：复杂单次指令可包含撤销、对象引用、空间依赖；先还原最终有效意图，再按参考对象优先拓扑分块、执行并验证。与 TRACE 的多轮属性持久化、AUTOREF 的外部多图参考绑定只有共同抽象机制，不是直接继承，也非同一任务。

| 路线 | 输入/控制 | 可验证增量及边界 |
|---|---|---|
| 单步整理最终意图 | 原图+冗长指令→有效目标→一次编辑 | CRIE Table2 VLM重组5.5% vs trained intent 11.0%；只改目标表述 |
| 依赖拓扑执行（CRIE） | 有效对象目标+DAG→reference-first block→编辑→验收/回原图重试 | Table4同K=2 random23.2±1.4、reference-first39.3±4.3；自动VLM全部条件通过率；总体未匹配调用预算 |
| 跨轮属性/载体（TRACE） | 真实多轮状态、历史证据、当前候选→活动属性应用 | 历史状态正确性及内容保持；窄任务收益不能外推完整多轮编辑 |
| 外部多图参考（AUTOREF） | 多参考图+目标→harness组织→模型执行 | 图像参考绑定，不是单指令对象依赖；独立复现仍欠缺 |

判断：任务状态正确、执行排序合理、像素结果保真应独立评估。离线 CRIE-S 10k 合成请求用于意图解析；在线原图+指令→有效目标→依赖图→候选→独立验收，失败回原图。外部 CompBench 某后端 foreground alignment 略降。固定模型、候选预算和 verifier，比较仅解析、随机顺序、依赖顺序；人工评价目标完成与非目标泄漏。PROBE；不改变已有连续多轮保真结论。

### 2026-12-09 增量：原图身份锚定与类型化回退（MorEdit）
[MorEdit / ORIE-Bench](../papers/arxiv-2612.08699.md)（T06，GO-E，Boundary refinement + Bridge）把原图中的序数对象身份与当前画布上的编辑状态分离。与 R-SIE 的区域独立编辑、MIRAGE 的多实例并行生成竞争；与 CRIE/TRACE 的跨轮约束维护、AUTOREF 的外部参考绑定互补（综合推断，不称继承）。

| 路线 | 目标/执行合同 | 证据与边界 |
|---|---|---|
| R-SIE / MIRAGE | 区域独立控制或并行实例条件 | 已能定向编辑；不等同跨步原始身份锁定 |
| MorEdit | 原图固定对象ID→当前画布候选定位/分割→局部编辑→规则+VLM验收→按错误类型重定位/重分割/重编辑或保留 | Compound 47基场景 all-goals 54.6%，MIRAGE 38.3%；去mask验证29.1%，去retry28.6%；非人类对象子集strict 58% vs 56%，优势收窄 |
| 待验强简单基线 | 原图ID+确定性排序+相同mask候选和编辑器，等调用预算best-of-K | 尚无充分同预算归因，不能把差距单独归于Judge或Supervisor |

离线：ORIE-25K（25,652源记录）构建解析、定位、区域验收、QA监督；在线：I0固定身份、Ii可编辑状态、历史合同保留，确定性controller执行有界提交/回退，Supervisor只建议。旧判断“逐轮保存历史约束”→新增“身份基准和执行画布应分离，失败类型可能决定修复动作”；保真约束不变。当前不证明细边界/肤色等真实修图保真，不替换现有执行器。待核：完整成本、同预算确定性回退、跨域及排除样本敏感性。评价接口见[IQA Map](artifact-grounded-reward-and-verification.md)。

### 2026-12-18｜MIRAGE v2：单次多实例编辑的区域生成与全局协调
[MIRAGE](../papers/arxiv-2604.05180.md) 是4月6日v1已有的区域并行去噪路线；12月16日v2用200真实源图替代100合成图，增加盲评及成本/强基线，不冒充新身份。与 MorEdit 的外部对象定位/类型化回退互补而竞争，非直接继承；不同于多参考输入。
| 执行接口 | 主要边界 |
|---|---|
| 整图生成/顺序修改 | 目标串扰；顺序可能积累漂移 |
| 同VLM区域 crop-edit-paste | 局部正确但拼接与照明不连续 |
| MIRAGE | VLM拆指令+定位→早期区域并行→latent注入→后期全局细化；背景参考轨迹约束 |
| MorEdit | 验证、定位与定向恢复；不能自动修复内部注意力串扰 |
v2 Table4同FLUX.2 Klein：整图Overall6.938/PQ7.113/68.79s；顺序5.107/344.41s；crop-paste6.551/PQ5.710/55.82s；full7.268/PQ6.670/65.40s（含VLM），所以协调收益相对crop-paste明确，但整体PQ仍低于整图。Table5 12人、32张，三骨干跨实例泄漏24.9→5.6%，目标执行70.8→93.1%，偏好win74.3%；Qwen major artifacts 6.2→16.7%。作者组织盲评非独立复现。自动PQ与人工伪影rho=-.012；交叉[IQA Map H1](artifact-grounded-reward-and-verification.md)。
旧判断：分区局部执行可减少非授权改变；新证据：分区与全局协调需要不同阶段，裁剪强基线已提供部分收益，定位oracle仍能提升PF；不变：单次多实例结果不是跨轮保持证据，图层、源图锁定和确定性调整对非破坏性修图仍为强基线。最小判别固定骨干、框、预算比较整图/顺序/裁剪/分段生成，按目标执行、泄漏、全图伪影、完整成本分账。原文 https://arxiv.org/html/2604.05180v1 与 https://arxiv.org/html/2604.05180v2。

## 证据与裁决

[MT Forcing](../papers/arxiv-2610.25404.md) 在 100 个八轮 session 报告多轮 IF/CC 提升；其既有卡片是历史追索入口，今天没有重新核验全文，旧数值不升级为独立证据。

**2026-11-04 新证据 TailSteer**：四个大编辑器家族、同论文 100 图十轮保护区客观指标；SenseNova onset 42，第十轮 PSNR 11.23→18.22 dB，completion 94.93→94.78%；20轮是可视化案例不是 20 轮数据集的量化论证。Qwen-Image-2.1 的单轮 RISE acc 从 20.56 降至 18.06（onset 30）；明确**保真—编辑能力 trade-off**。八 H100/2,000 updates 是额外训练成本；推理无额外外部模型并非训练廉价。

**最强替代解释**：训练图源、监督 mask 的可靠性、回合 prompt 类型和生成模型选择影响指标；在不改变底座下做 ROI-protected compositor/从原图重试或等预算 best-of-K，可能得到部分保真收益。需独立对比受用户意图保护的 ROI 与真实编辑区过渡。

### 2026-11-23 历史补齐：活跃属性 ≠ 旧表面（TRACE；非新论文通知）

**新增的稳定子问题**：先前“保护未编辑区/控制误差累积”的视角，仍缺少“同一个区域持续收到不同属性指令时，如何保留未被新指令否决的属性？”例如蓝色玻璃→蓝色金属：不能复制历史蓝色玻璃像素；应在当前金属载体上执行历史蓝色色彩目标。这与退化恢复或单纯 mask 保护是不同的 T06↔T02 桥接问题。

**作者原文证据**：TRACE arXiv:2611.25648 v1 于 2026-11-19 首传（11-20 已成功覆盖的公告范围内），故 11-23 记 backfill。Section 4 Table 1 的 56 条两轮颜色/材质任务×2 seeds：完整请求 Native Both TRACE 96/108、All history 83/108；无目标提示的外观双属性 8B 41/112 vs 28/112。Table 4 固定同一 proposal 的受控比较：historical pixels 双属性 21/112 vs historical chroma 26/112 vs TRACE 41/112 (8B)，显示“属性执行”确实与“历史像素复制”不同。然而 Table 2 完整 EdiVal Klein 第三轮 IF 仅 30.77% (Core)→31.12% (TRACE)，O 66.87→66.93；Supplement S2 source-disjoint Klein 完整请求 60/125 (TRACE) 反而低于 Core 63/125、ReSpec 64/125。**窄场景成功不等于通用多轮压倒性改善**；MagicBrush 历史保真 All-history 也有反例。

**与已有路线的机制关系**：MT Forcing/TailSteer 在训练时改变编辑器以减少 drift；ReSpec/SEAM 的历史引用/状态服务于目标持续；TRACE 在冻结编辑器之外用规则化 active-goal、Oklab 局部算子、必要时生成新 carrier 和 complete-request admission 执行冲突属性。相关引用为前序/并行，不能由时间推断直接继承。其强简单对照必须是**同一初始生成 proposal、mask、全部有效目标、相同额外图像生成预算与 Judge**，否则无法识别是 chroma 参数化还是更多修正机会导致改善。

**完整方案与决策**：在线原图/当前图+新指令/历史有效属性→冻结编辑器候选→检测当前区域是否有正确材质→Oklab 在当前 carrier 上匹配历史目标颜色，或仅缺载体时生成局部修正→验证当前及历史 complete requests → 接受或停止。离线只做参数与规则评测，不声明该方法微调了执行器或拥有物理 GT。新增接口是“**目标属性—可用载体—可执行区域**”的显式绑定，不替代恢复真实性评估。**PROBE/Bridge + Boundary refinement**，现有单轮低层图像恢复执行方案不因本项改变。

**剩余缺口**：独立人工观察者/真实摄影图、颜色卡与肤色/白衣及保真约束、跨模型成本和各 VLM 判断可靠性；作者选定局部实验不能替代无 GT 真实恢复验收。

## 2026-11-27 交叉证据：消失的对象再出现
[LayoutRecall](../papers/arxiv-2611.33885.md) 与 TRACE 的“活动属性/当前载体”不同，保存的是曾观察到的空间对象外观，按已知三维框和相机检索历史 latent；不是同一区域属性延续。原文 Table5 full vs last2 vs no memory 在 synthetic ten-round Back=23.75/19.18/15.71 dB。训练GT历史而推理写入生成历史；真实集仅10条十轮，且未验证未知视角事实。详细竞争路线、系统与边界统一维护于[多参考可执行空间控制](multi-reference-executable-scene-control.md)，不重复正文。
## 在线与离线方案

**离线训练**：原图与局部/identity prompt → base editor 自生成候选和轨迹 → 通过 mask/局部性检查 → 保留区复制原像素、编辑区保留 base 结果作为 endpoint → early prior matching + on-policy tail steering → 多轮/单轮平衡验证。

**在线推理**：真实用户原图与当前指令 → 单编辑器采样 → 检查目标 edit ROI 与保护区 → 接受/原图重试/拒绝 → 后续指令。Judge/Agent 并非 TailSteer 原论文的必需部件；此处外部检查是**系统设计假设**，未被多论文联合验证。

**决策**：对多轮模型训练 GO；对当前单轮 semantic region editing，维持原执行器基线不变，除非明确测出连续回合 drift 是主要瓶颈。若需最小判别实验，固定候选数、编辑类型和相同的保护区 mask，比较 base、base+原图 compositing 和 TailSteer，报告 turn-wise leakage 与 instruction completion 两条曲线。

## 2026-12-12 交叉证据：授权保真需要请求反事实审计
[ReSwap](../papers/arxiv-2612.16052.md) 主归[IQA Map Q3/H1/H2](artifact-grounded-reward-and-verification.md)。同一输出在A/AB请求下应有不同未授权变化分数；像素相似、目标完成与授权并非同一变量。12项受控测试的组合方法改善不证明多轮稳定性；用固定候选池与指令交换验证，再接入回退。原始内容身份/有效属性仍需维护。
## 回溯与缺口

新增：CRIE-S 真实用户分布外泛化、完整端到端成本及等调用预算人评待查。[CRIE v1](https://arxiv.org/abs/2611.27388v1)。

待补：ConsLoRA/FreqEdit 原文与单轮副作用、MT Forcing v1/v2 的同数据条件比较；更长真实用户操作/不同指令是否使 mask 失效；保护区和阴影连续性/人像色彩失真；训练预算和推理端时延独立基准。

- [TailSteer arXiv v1](https://arxiv.org/html/2611.06741v1)
- [MT Forcing arXiv v2](https://arxiv.org/abs/2610.25404)
- [TailSteer card](../papers/arxiv-2611.06741.md)
- [TRACE arXiv v1，历史 backfill](https://arxiv.org/html/2611.25648v1)
- [TRACE canonical](../papers/arxiv-2611.25648.md)
- [跨仓库已有 AgenticIR survey](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)
