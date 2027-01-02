# AccIQA — Reconciling Comparability and Locality
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)
- ID: arxiv-2612.49799; Boyun Li, Zheyuan Li, Haiyu Zhao, Yuanbiao Gou, Xi Peng, Jiantao Zhou (University of Macau / Sichuan University).
- earliest_public_verified / arXiv v1: 2026-12-31; first_covered / checked_on: 2027-01-02; source_version v1; selected_sections_checked; GO-E; T04 Q2/H1/H2, T03/T05/T06/X01; Bridge + Boundary refinement; decision_key: localized_diagnostic_evidence_actionable_but_not_complete.
## 快速回忆
将比较判断绑定到具体缺陷类型和空间区域。价值在于区域监督、真实恢复输出的代表性筛选及受控下游行动验证；不是首次提出局部IQA或比较式IQA。
## 精读记录
离线 FGIQA-Syn 从140K源图（112K训练/28K留出）构建12大类35子类5严重度的区域退化及类型框标签，832K训练实例，57.2K评估实例；与旧IQA/描述数据混合（1.6M原始实例），Qwen3-VL-8B LoRA、自回归训练。在线单/双候选，可选clean reference；LDD另需对齐的退化输入用于restoration inertia，NR不意味着无源输入。重叠patch→类型/框及token置信度→阈值.95→PID=置信×局部熵×exp(-beta*输出与LQ区域L1)×(有GT时1-exp(-gamma*输出与GT区域L1)，否则1)→合并/NMS/top3→比较说明。FGIQA-Real 78,648输出、26,216案例、3类任务；真实指模型输出，不保证真实采集退化，非全量独立框GT。
- Table1/2 150图直接全图细粒度定位输出率FR 10.7%、NR .7%，NR空输出80%；6512 patches产生6787候选框，筛至446框，约43.4 patches/图（非延迟）。
- Table14 人工审计446框：99.1%确有缺陷、细类严格正确65.7%、含共存78.7%；粗4类严格74.4%。这是selected precision，不是召回率。Table15 PID对随机/仅置信度的人评胜率70.8/68.3%。
- Table5 六基准平均比较准确率FR92.6/NR90.9%，较DepictQA-Wild +1.3/+0.3pp；无同骨干、等数据规模的完整归因，FGIQA合成定位训练与测试任务同构。
- Table17 150张局部受控GoPro图（50×blur/noise/JPEG）：输入PSNR34.37，全图恢复33.39，随机ROI34.38，预测类型+区域37.41，GT指导39.71dB；改善120/150 vs 78/150全图、57/150随机、145/150 GT。非退化区域MAE .580 vs 全图3.069、GT0。固定工具可执行性得到局部证据，非真实复杂退化闭环。
## 证据边界
与DepictQA-Wild（直接复用其clean pool）、Q-Ground（局部mask、五类；比较须注意类别范围）、Pair-IQA（同位放大/亮色解耦）分别为继承数据、竞争局部表征、互补观察策略。PID惯性会偏向未改变区域，可能漏掉新引入伪影，熵权重可能低估平滑区域色偏/banding；须受控测试。框存在≠类型正确≠全图缺陷覆盖≠候选选择收益。全流程延迟未核验；不改当前私人方案。最小实验固定工具和候选、控制crop预算，比较固定格点/仅置信/PID，并独立测缺陷召回、误改与选优遗憾。
## References
- https://arxiv.org/html/2612.49799v1 §3–4 Tables 1,2,5,14,15,17
- https://arxiv.org/abs/2405.18842
- https://arxiv.org/abs/2407.17035
- https://arxiv.org/html/2612.44806v1
- 主 [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
