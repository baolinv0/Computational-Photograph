# 影像研究文献地图：从单篇论文到系统认识

## 2027-01-02｜空间诊断与参考动作（1 New + 1 Update）
- T04/T03/T05/T06 [AccIQA](papers/arxiv-2612.49799.md) GO-E / Bridge + Boundary refinement：类型框训练与LDD选代表证据；合成局部GT实验支持类型+ROI指导，真实输出框precision不是recall；主[IQA Map Q2/H1/H2](surveys/artifact-grounded-reward-and-verification.md)。
- T03/T06/T04/X01 [SparkVSR++](papers/arxiv-2603.16864.md) GO-E / material_update：同旧SparkVSR身份，扩展版加选锚/回滚、长窗口、AE蒸馏；同锚数非等预算，时序与感知分账；主[高分辨率恢复](surveys/high-resolution-restoration-generation-editing.md)，交叉IQA H2。
- 两项新公开版本12-31，历史SparkVSR 03-17。未独立复现；[审计](archive/PAPER_WATCH_2027-01-02_daily.md)。

## 2027-01-01｜T06策略摊销与T01多曝光协议
- T06主/T03/T04/T05/X01 [RestoreJev](papers/arxiv-2612.49100.md) GO-E / Engineering maturity + Boundary refinement：有限离线树的未来收益蒸馏为工具/停止联合概率，固定工具、同停止规则支持多步监督；同池在线时延明显下降，离线成本、未知退化和独立验收仍未证。主[AgenticIR](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)，交叉[IQA H2](surveys/artifact-grounded-reward-and-verification.md)。
- T01主/T02/T03/T05/X01 [AnyMEF](papers/arxiv-2612.48559.md) GO-E / Bridge + Boundary refinement：可变曝光anchor、参考覆盖与结构旁路，输出观看RGB非标定radiance。8帧稀疏计算下降不保证完整时延小于2帧；主[HDR地图](HDR/HDR_Papers_and_IQA.md)，交叉[Capture C4/CH2](surveys/task-conditioned-capture-selection.md)。非采集控制。
- 两篇12-30 v1、12-31公告，本轮首次覆盖；与当天周报三个canonical去重。[本轮日志](archive/PAPER_WATCH_2027-01-01_daily.md)。不改私人方案。


## 2026-12-31｜T02/T06：目标澄清与空间条件执行
- T02主/T06/T04/T05 [ClarA](papers/arxiv-2612.46362.md) GO-E / Bridge + Boundary refinement：多编辑器有效结果分歧构造询问，在线从用户补缺失目标而非盲目推断；模拟用户结果不等于真实交互收益。主[摄影属性目标](surveys/photo-attribute-targets-and-editor-control.md)，交叉[IQA Map](surveys/artifact-grounded-reward-and-verification.md) Q3/H1/H2。
- T06主/T02/T04/T05/X01 [PreciseGen](papers/arxiv-2612.47191.md) GO-E / Bridge + Boundary refinement：对象计划→区域硬路由→亚token边界RoPE；需生成塔适配，不是冻结harness，不证多参考身份或真实保真。主[可执行空间控制](surveys/multi-reference-executable-scene-control.md)。
- 两项12-29 v1、12-30官方公告、12-31首次覆盖；共同系统判断：目标获取、规划正确、执行跟随、独立验收分开。现有物理采集/恢复路线与私人课题不改。[本轮审计](archive/PAPER_WATCH_2026-12-31_daily.md)。

## 2026-12-30｜T04感知取证与T05可执行偏好监督
- T04 Q2/H1/H2 [Pair-IQA](papers/arxiv-2612.44806.md) GO-E / Bridge + Boundary refinement：同内容A/B不假定完美参考、按需同位放大和光度补充视图；等化可能遮蔽原始曝光错误，训练和工具增益分离。主[IQA Map](surveys/artifact-grounded-reward-and-verification.md)，连接T06控制/X01成本。二元排序不证真实细节保真或多候选选优。
- T04 Q3/H1/H2、T05/T06 [Code2Pref](papers/arxiv-2612.45136.md) GO-E / Bridge + Boundary refinement：可执行谓词构造并审计偏好差异，线上无需代码；不监督真实摄影光照与美学。主[IQA Map](surveys/artifact-grounded-reward-and-verification.md)，交叉[成像数据合成](surveys/imaging-training-data-synthesis.md)。旧RAW数据及真实GT路线保留。
- 两篇12-28 arXiv v1，12-30首次覆盖，局部作者证据；不自动改执行器或替换Judge。详见[日更](archive/PAPER_WATCH_2026-12-30_daily.md)。

## 2026-12-27｜T04 H1/Q2 历史补核（非通知）
[Quality Cue Transmission](papers/arxiv-2612.39597.md) PROBE / Counter-evidence + Boundary refinement：视觉骨干内的质量信号传递、局部更新在联合适配中的跨域反转；与语言最终read-out为不同故障位置。保留简单权重插值/中层probe强基线，源域选层保护子空间为候选，未证真实保真及选优。主[IQA Map](surveys/artifact-grounded-reward-and-verification.md)；[日更审计](archive/PAPER_WATCH_2026-12-27_daily.md)。

## 2026-12-26｜摄影建议证据与等时延加速审计
- T06/T02/T04/T05/T01 [ShotPath](papers/arxiv-2612.38876.md) GO-E / Bridge：专家 before/after 提供离线动作方向监督，在线仍仅输入待改善图+query，输出建议。不是实际采集闭环或唯一摄影GT；主[摄影指导](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/photography-intent-action-feedback.md)，交叉[IQA](surveys/artifact-grounded-reward-and-verification.md)、[Capture](surveys/task-conditioned-capture-selection.md)、[摄影目标](surveys/photo-attribute-targets-and-editor-control.md)。
- X01/T04/T02/T06 [EditPace](papers/arxiv-2612.39266.md) GO-E / Counter-evidence：复杂免训练加速首先应胜等真实时延减步；原完整输出一致性与真实保真、编辑成功分开。组合加速未测同速减步，不外推手机。主[缓存与预测](surveys/diffusion-inference-caching-forecasting.md)，交叉[IQA](surveys/artifact-grounded-reward-and-verification.md)。
- 两篇12-23 arXiv v1，12-26首次覆盖；不是独立复现。

版本：v1.0｜结构建立/最近实质修订：2026-11-27（RAW共享融合、参考可靠性与结构化评价）

目录：[使用方法](#使用方法) · [系统总图](#系统总图) · [长期主题](#长期主题) · [三个连接示例](#三个连接示例) · [主题更新卡](#主题更新卡) · [回忆与维护](#回忆与维护) · [变更记录](#变更记录) · [来源与覆盖](#来源与覆盖)

> 本页是持续修订的问题地图，不是按时间堆叠的论文列表，也不是一套已经验证有效的完整算法。论文正文继续保留在各自 canonical card；本页只保存问题、路线关系、系统位置、判断及未决问题。
>
> 本版建立六个长期主题和一个横向约束层，演示三个已归档案例的连接。它不代表所有历史推荐已重新核验或全部接入。公开地图不记录私人项目实验、个人阅读状态和未公开研发信息。


### 2026-12-14｜专题增量（公开索引及原文当日核验）
- X01/T03 [DILUT](papers/arxiv-2612.17971.md)：低维查表增加差值交互，表1真实小尺寸手机CPU收益；不等于全分辨率实时。主：[端侧部署](surveys/mobile-isp-and-event-hdr-efficiency.md)。
- T05/T01/T03 [HBS/HFANet](papers/arxiv-2612.17838.md)：联合条件合成的独立增益0.15dB；不是AE策略。主：[成像训练数据](surveys/imaging-training-data-synthesis.md)。
- T03/T06/T04 [Blind One-to-Any](papers/arxiv-2612.17964.md)：存在与授权分离，三任务有效、五任务显著下降。主：[统一恢复](surveys/universal-restoration-degradation-routing.md)，交叉[IQA](surveys/artifact-grounded-reward-and-verification.md)。
- T02/T06 历史回填 [PhotoPeel](papers/arxiv-2612.11925.md)：显式图层状态，不重复通知；[多轮编辑](surveys/multi-turn-editing-preservation.md)。三篇新线索的v1文稿/索引日期12-11，12-14公开全文核验，官方提交历史未确认。

### 2026-12-15｜Topic Update
- T01/T02/T03/T05/X01 [MOD-ISP](papers/arxiv-2612.18891.md) GO-E：DNG规范基线与可微模块化渲染，SDK一致不等于私有JPEG；[场景条件ISP](surveys/scene-conditioned-neural-isp.md)主，交叉[训练数据](surveys/imaging-training-data-synthesis.md)。已知规范与未知渲染残差分别建模。
- T04/H2/T06 [C2C](papers/arxiv-2612.18134.md) PROBE：利用缺陷token attention给负优势空间校正；收益小且固定权重/跨语言有负例，非因果定位。[IQA Map](surveys/artifact-grounded-reward-and-verification.md)。
- 两篇arXiv v1首传12-11，12-14官方公告，12-15首次覆盖；不等于独立复现。[当日审计](archive/PAPER_WATCH_2026-12-15_daily.md)。


### 2026-12-16｜T03：扩散恢复的双误差控制与推理期保真—感知旋钮
[FADIR](papers/arxiv-2612.19565.md)（2026-12-12 v1，GO-E）把反向采样误差拆成score估计项与随机噪声项：回归参考的global/local上下文及trajectory anchoring约束前者，采样噪声尺度gamma控制后者。五任务作者结果显示同一模型可切换PSNR/LPIPS工作点；100 NFE H100计时1.92s，5 NFE约0.149s，仍非一步/手机部署。地图变化：T03 New route + Boundary refinement；连接X01成本、T05 paired监督。保留“感知改善不等于真实细节恢复”边界，不迁移为RAW/ISP证据。主survey：[高效生成式恢复](surveys/efficient-generative-restoration.md)。

### 2026-12-17｜T03/X01：PixRestore v2 单步像素域统一恢复（Update）
[PixRestore](papers/arxiv-2608.16793.md)（v1首传2026-08-17，v2 2026-12-15）GO-E / Engineering maturity + Boundary refinement：pixel-space flow matching、DINO层可靠性路由与单步微调，作者报告约53.70M总参数、A800 512² batch-1约44ms；2.83M训练图、八类任务。它将像素域恢复与多步推理成本解绑，但真实无GT集的NR分数不证明事实保真，手机/4K端到端部署未证。T03主：[统一恢复](surveys/universal-restoration-degradation-routing.md)，连接[高分辨率恢复](surveys/high-resolution-restoration-generation-editing.md)及X01。不是RAW/ISP实测，不改变现有采集/TM方案。


### 2026-12-18｜T01/T03：RAPID 以物理先验缩短真实 RAW 噪声生成路径
[RAPID](papers/arxiv-2612.25853.md)（arXiv v1，2026-12-16；GO-E）从 Poisson–Gaussian 先验经条件 flow matching 运到真实传感器噪声，支持有/无校准帧和 pseudo-online 噪声池。作者在 H100、24×512² patch 上报告约 8s/batch，相对 NoiseDiff 约270s，33.5×；这是训练数据合成吞吐，不是移动 denoiser E2E。Samsung Research America 论文署名不证明 Galaxy 采用。连接 T01 RAW、T03 恢复数据和 X01 部署账本。

### 2026-12-18｜T04：Unified IQA Benchmark 将相关性拆成上限与局部排序
[UIB](papers/arxiv-2612.26873.md)（arXiv v1，2026-12-16；GO-E）把 14 套主观数据置于统一框架，Tier A 17,446 张图/79 失真/430 cells；21 指标最佳 pooled 0.83–0.84（上限0.92），未见 cell 内最佳0.57（上限0.89）。地图变化：Benchmark upgrade + Boundary refinement；要求 grouped-reference split、跨实验上限与 cell 内泛化同时报告。

### 2026-12-18｜T04/T03：VSR 指标跨数据集失效成为直接负面证据
[VSR quality benchmark](papers/arxiv-2612.25423.md)（arXiv v1，2026-12-15；GO-E）发布两套主观集并联合另外四套数据评估35个质量模型；没有 FR/NR 模型的 sequence 内平均 Spearman 超过0.79，且对 upscaler 存在一致偏差。指标应只做筛选/抽样，方法选型仍需人评。

### 2026-12-18｜T06/T02：世界状态与全景原生输入扩展相机系统边界
[OmniSpec-World](papers/arxiv-2612.24587.md) 将传感器故障与持久场景状态分离，但2.54B参数且无移动E2E；[Lorikeet](papers/arxiv-2612.26249.md) 把双鱼眼原生输入、ERP摄影、感知与编辑统一为13任务模型，代码/数据仍待公开。两者均为 PROBE：迁移状态/输入边界，不移植整套大模型。


### 2026-12-18｜独立日更：预算分配与局部执行（不重复 W51 周报）
- X01/T03 [AKQ+UWE](papers/arxiv-2612.26217.md)：固定ShiftLUT，非均匀节点+访问分布压缩磁盘，Table2 107.52→33.38 KiB；真机并未变快。主[端侧部署](surveys/mobile-isp-and-event-hdr-efficiency.md)。GO-E / Engineering maturity + Boundary refinement。
- T03/X01/T04 [DMRD](papers/arxiv-2612.25817.md)：需求区域token密度与跨尺度融合；Foveated前序贡献大，OCR提升不能证明真实文字恢复。主[文字事实保真](surveys/scene-text-faithfulness-and-reasoning.md)。GO-E / Bridge + Boundary refinement。
- T06/T02/T04/X01 [MIRAGE v2](papers/arxiv-2604.05180.md)：v1机制已有，v2真实图与人审新增，目标隔离与全图伪影分账；主[多轮编辑](surveys/multi-turn-editing-preservation.md)、交叉[IQA Map](surveys/artifact-grounded-reward-and-verification.md)和[多参考](surveys/multi-reference-executable-scene-control.md)。GO-E / material_update。
- 判断：分配资源和分离执行可以改善局部任务；必须审计稀有输入、全局质量及完整开销。不修改Capture Map/私有方案。详见[本轮](archive/PAPER_WATCH_2026-12-18_daily.md)。

### 2026-12-19｜T04/T02/T06 与 T03/T05/X01
- [AffectEdit](papers/arxiv-2612.28798.md) GO-E / Counter-evidence + Boundary refinement：情感变化与场景保护软乘门，swap/identity受控审计；滤镜人评相关与通用VLM不同。主[IQA Map Q3/H1/H2](surveys/artifact-grounded-reward-and-verification.md)，连接[摄影属性](surveys/photo-attribute-targets-and-editor-control.md)。
- [Zero-Shot DIQA](papers/arxiv-2612.27669.md) GO-E / Boundary refinement + Counter-evidence：以真实执行转录的内部置信估计当前读者效用，旧OCR标签失效；主[IQA Q5/H1](surveys/artifact-grounded-reward-and-verification.md)，交叉[文字事实](surveys/scene-text-faithfulness-and-reasoning.md)；不是采集动作价值。
- [HazeCDG](papers/arxiv-2612.28660.md) PROBE / Bridge + Boundary refinement：复用退化生成器在同扩散状态的分支差，保持restorer冻结；真实配对PSNR下降，额外推理开销。主[高效生成恢复](surveys/efficient-generative-restoration.md)，连接[数据合成](surveys/imaging-training-data-synthesis.md)。
- 旧→新：目标/保护验收、任务效用标签和模型内部控制信号均须独立核验；不替换现有采集/ISP。三篇12-17 arXiv v1，12-18公告，12-19首覆盖；[当日审计](archive/PAPER_WATCH_2026-12-19_daily.md)。

### 2026-12-20｜T03：DAIR v4 实质更新（非新论文）
- [DAIR](papers/arxiv-2509.17792.md) GO-E / Boundary refinement：同骨干重训的条件粒度梯级与2×2先验交换，表2 aligned26.90/global23.52/shuffled22.10；表3退化和场景交换均伤害PSNR。旧机制及六任务28.15在v3已有，v4新增归因对照及R2R强基线。空间条件非纯退化场，等容量普通空间特征与真实跨设备验证待补；主[统一恢复](surveys/universal-restoration-degradation-routing.md)。连接T05/X01；不改变IQA/Capture/私人方案。[审计](archive/PAPER_WATCH_2026-12-20_daily.md)。


### 2027-01-01｜T03/T04/T01：恢复控制、评测抗偏与 RAWtoRGB 安全边界

[RestoreSteer](papers/arxiv-2612.30822.md)（arXiv v2 / ICLR 2027；GO-E）把 observation consistency 按采样阶段分为早期 RouteCal、中期 StructAlign、后期 ObsRefine；300 对、六任务、冻结 Qwen-Image-Edit 与 FLUX.2，作者报告各任务—backbone 组合均优于 native sampling。仍是 RGB paired benchmark，无手机 RAW/端侧成本。

[Judge the Image, Not the Words](papers/arxiv-2612.49023.md)（arXiv v1，2026-12-30；GO-E）发现五个 VLM 质量裁判会被 prompt、图内文字和错配描述显著改分；CSD 用无文字视觉评分和 pixel teacher 分离 score、claim verification 与 alignment。地图变化：Negative evidence + evaluator hardening；不能把去偏等同于人评一致。

[Co-Optimizing Watermarking and RAWtoRGB Rendering](papers/arxiv-2612.36671.md)（arXiv v1，2026-12-22；PROBE）把 compact ISP 与 watermark 模型组合，报告最高 +1.82dB PSNR、+9.3 MUSIQ、−0.95 CIEDE2000；但实验仍为仿真/串联 pipeline，pseudo-GT、攻击集合和端侧成本限制了产业结论。

## 使用方法

遇到新论文，先问：它回答哪个长期问题、改变哪项假设、在系统中改了哪一个接口？再阅读标题和模块名称。

同一篇论文可以支持多个主题，但只有一个稳定身份和一份技术正文。主题中的路线是并列备选，不按“年份越新越先进”排列。没有改变原判断的论文可作为支持证据，不必新增路线或重写整体方案。

记忆单位：**问题 → 路线选择 → 代表机制 → 证据边界 → 当前判断**。不要以记住论文简称的数量衡量理解。

## 系统总图

### 在线成像与编辑

```text
场景 / 用户意图 / 设备与显示条件
                 ↓
采集控制：曝光时间、模拟增益、帧数、传感器模式              [T01]
                 ↓
RAW / 多帧观测 / 元数据 → 对齐、可靠性与可恢复信息分析
                 ↓
恢复与融合：确定性恢复 / 生成辅助 / 保守保留                [T03]
                 ↓
影调色彩：目标定义 → 参数化或直接图像渲染                  [T02]
                 ↓
输出 → 质量、事实保持、任务目标与成本的独立评价             [T04]

决策层 [T06]：选择动作、安排证据、决定重试/回滚/停止；
             控制上面的处理环节，不要求它们全部由 Agent 执行。
```

RAW 成像与已有照片编辑的入口不同。只有 RGB 的编辑系统不能假设仍有 RAW、真实曝光元数据或丢失的高光观测。

### 离线训练与数据闭环

```text
真实配对 / 物理合成 / 生成退化 / 生成目标 / 偏好反馈        [T05]
                           ↓
来源可信度、配对关系、分布覆盖与标签校准                   [T04/T05]
                           ↓
训练 / 蒸馏 / 偏好优化                                    [X01]
                           ↓
独立真实测试与失败分析 → 决定补哪些数据、修改哪些机制
```

离线数据生成器、在线执行器、评价器和训练期教师可以是不同模型。把几篇论文放在不同模块里，不等于已经证明它们能直接拼成有效系统；未验证接口必须标明。

## 2026-12-09 Topic Update
- **T06/T02/T04/T05**：[MorEdit](papers/arxiv-2612.08699.md)，GO-E，Boundary refinement + Bridge。单图同类实例序数身份与当前画布分离；定位、分割、执行失败采用不同回退。非人对象子集优势显著收窄，同预算归因待验。[多轮编辑主专题](surveys/multi-turn-editing-preservation.md)，连接[IQA Map](surveys/artifact-grounded-reward-and-verification.md)和[多参考控制](surveys/multi-reference-executable-scene-control.md)。不等同AUTOREF多外部参考。
- **T01/T03/T05/X01**：[EvECam](papers/arxiv-2612.10375.md)，GO-E，Bridge + Boundary refinement。稀疏交替曝光RGB端点与事件联合HDR时序重建，合成协议内事件消融有收益；真实HDR GT与同预算基线欠缺，非实时。[事件HDR主专题](surveys/mobile-isp-and-event-hdr-efficiency.md)，连接[Capture Map](surveys/task-conditioned-capture-selection.md)和[HDR总图](HDR/HDR_Papers_and_IQA.md)。不改变常规手机采集策略。

### 2026-12-13｜T06 历史补核（非New）
[GoLoIR](papers/arxiv-2612.16716.md)，PROBE / Boundary refinement + Supporting evidence：全局恢复后重诊断局部、阶段技能子图和匹配证据更新；开启演化同时开启候选搜索，不能将+0.64dB全部归因学习。保留同预算静态搜索、旧任务回归与独立验收缺口。[AgenticIR主专题](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)，交叉[选择性恢复](surveys/selective-task-aware-restoration.md)、[IQA Map H2](surveys/artifact-grounded-reward-and-verification.md)。

## 长期主题

### 2026-12-12｜T04/T06、T03/T01/X01：授权反事实、同传感器上下文、RAW噪声适配
- [ReSwap](papers/arxiv-2612.16052.md) GO-E / Counter-evidence + Boundary refinement：固定图像对交换请求，分离授权保真与像素差异、人评排序；[IQA Map](surveys/artifact-grounded-reward-and-verification.md)，连接[多轮保真](surveys/multi-turn-editing-preservation.md)。候选控制收益未证。
- [LOB-SR](papers/arxiv-2612.15991.md) PROBE / Bridge：裁剪外同传感器上下文提供真实语义条件，非额外局部HR测量；[高分辨率恢复](surveys/high-resolution-restoration-generation-editing.md)，连接[Capture Map](surveys/task-conditioned-capture-selection.md)。NR质量证据与事实保真、设备成本分离。
- [VISTA](papers/arxiv-2612.16073.md) GO-E / Engineering maturity：跨相机RAW噪声模型测试时适配，保留冻结去噪器；[RAW噪声标定与适配](surveys/raw-noise-adaptation-and-calibration.md)。已有Noise2VST前序，局部融合净增量小、非实时。
三项为12-10 v1、12-11公告，作者选段实验证据，非独立复现；无依据改变现有ISP/编辑执行器。详见[日更](archive/PAPER_WATCH_2026-12-12_daily.md)。

### 2026-12-11｜T04/T03/X01：评价读出与流式时间重建（独立于当日周报八项）
- [DIGS](papers/arxiv-2612.14590.md) PROBE / New route + Boundary refinement；[IQA Map Q2/H1](surveys/artifact-grounded-reward-and-verification.md)。冻结扩散反演latent统计可作NR感知探针；同模型其他读出不可靠、CLIP-IQA增量有限且成本更高。不视为事实保真或候选控制。
- [StreamST](papers/arxiv-2612.14373.md) GO-E / Engineering maturity + Boundary refinement；[高分辨率恢复](surveys/high-resolution-restoration-generation-editing.md)。空间一步+插帧流水，近期KV与增强参考分离；48输出FPS不等于低逐帧时延，双GPU、质量和计时倍率不同。不替换普通手机ISP或现有SR路线。
- [本轮记录](archive/PAPER_WATCH_2026-12-11_daily.md)；首次arXiv v1均12-09、公告12-10；无独立复现。


### 2026-12-03 补充｜T03/T01：几何对应的训练期迁移与参考池真实性
[CoRest](papers/arxiv-2612.02445.md)（GO-E，Bridge + Boundary refinement）在训练期以VGGT指导跨视角特征检索，推理仍依赖OmniGlue选参考但不运行VGGT。Table4 DL3DV 50%合成模糊 attention+FFN→几何训练18.87→19.04 dB，显式在线VGGT几乎无增益；Table6生成参考复用PSNR略升、LPIPS略差。对应能力可部分转入训练期，参考相关性与观测真实性仍是独立控制变量。与AnyStitch、华为多参考SR互补，不是直接继承。参见[非配准导引恢复](surveys/unaligned-guided-restoration.md)；真实跨相机/运动及成本待验，单图方案不改。

### T04/T06/X01｜早退筛选与最终验收分离（2026-12-03 backfill）
[LiveSeed](papers/arxiv-2612.00114.md) 将同prompt的seed排序移至扩散早期注意力，和ABSS竞争。等成本完成两候选再用PickScore仍不弱；不适用于所有attention或少步架构，不证明真实恢复事实保真。作为[评价与候选验证](surveys/artifact-grounded-reward-and-verification.md)的可选预算层，不改变最终独立验收。官方11-18代码提交存在、首次公开时间待核，非确定新通知。


| ID | 长期问题，而不是方法名称 | 要持续区分的竞争路线 | 快速回忆句 |
|---|---|---|---|
| T01 采集与成像物理 | 什么信息应在采集时保住，哪些损失无法靠渲染补回？ | 固定/自适应采集；单帧/多帧；人眼渲染与机器任务；独立与后端条件化控制 | 先问测到了什么，再问能把图调成什么 |
| T02 影调、颜色、意图与参考 | 这张照片应该怎样呈现，目标如何变成可执行控制？ | 显式曲线/LUT/局部算子；神经映射；生成式编辑；全局/语义局部；群体/个人偏好 | 目标定义、表达能力和执行正确性是三件事 |
| T03 可信恢复、生成式 SR 与高分辨率 | 哪些细节由观测支持，哪些只是合理补全？ | 确定性恢复；后验生成；外部参考；局部选择与拒绝；原生高分辨率/分块/参考传播 | 清晰、自然、真实不是同一个轴 |
| T04 IQA、Reward 与偏好决策 | 分数测量了什么，能否选对当前候选，并承受被优化？ | 全参考/无参考；全局/局部；标量/多维；rubric/工具证据；静态/在线评价 | 会打分，不等于会选优，更不等于适合当训练奖励 |
| T05 数据与 Pseudo-GT | 监督从哪里来，哪部分可信，如何覆盖真实退化和目标？ | 真实配对；物理正向合成；生成退化输入；生成增强目标；区域可信监督 | 目标真实性、退化真实性、配对一致性分别审查 |
| T06 Agent、动作与闭环控制 | 在既定执行器下，如何找到有效动作并控制失败与成本？ | 固定链；单步直接模型；等预算候选选择；自适应工具；原图重试/就地编辑；学习动作后果 | 执行器能做到、搜索找得到、评价选得对须分开 |
| X01 效率与训练部署（横向层） | 哪些能力在训练期获取，哪些计算必须在部署期保留？ | 蒸馏/量化；低分辨率控制+高分辨率执行；少步/多阶段；缓存；端云分工 | 训练成本、模型时延、完整产品成本分别算 |

### 2026-12-10｜T03/T06/T04 与 X01/T02：修订动作效用和多参考执行成本

- [ReViseSR](papers/arxiv-2612.12336.md) GO-E / Boundary refinement + Bridge；[选择性恢复](surveys/selective-task-aware-restoration.md)主专题，[IQA Map Q1/H2](surveys/artifact-grounded-reward-and-verification.md)连接。区域风险→同状态残差候选→动作条件强度，不是仅mask或最终Judge；同模型固定幅度在ScreenSR仍略优于完整PSNR，可靠区漂移和PSNR有权衡。增加动作控制的独立验证轴，不改变执行/发现/选择分离。
- [DreamLite2](papers/arxiv-2612.12225.md) GO-E / Engineering maturity + Boundary refinement；[端侧部署](surveys/mobile-isp-and-event-hdr-efficiency.md)主专题，[多参考/AUTOREF](surveys/multi-reference-executable-scene-control.md)交叉。真实设备作者结果显示4步1024²单参考编辑iPhone 2.782s、Xiaomi 6.866s，4参考5.333s/44.975s。参考数成为成本控制变量；0.39B为DiT非完整模型；不证明手机ISP、4K、热稳态或Agent联合部署。
- 其余AGPOSR、NAGDiff、CLEMENS、HalluciText（NeurIPS已接收，早期公开待核）、PhotoPeel、SARCache为候选/backlog，未升格新推荐。见[本轮日志](archive/PAPER_WATCH_2026-12-10_daily.md)。

### T02↔T06｜视觉示范中哪些变化应被迁移？（2026-11-29 历史 backfill）
[选择性视觉类比迁移专题](surveys/selective-visual-analogy-transfer.md)：既有 RelationAdapter、VisualCloze、LoRWeB 用示范表达关系或动态适配；[SIA](papers/arxiv-2611.33894.md) 把完整示范与用户选定目标拆开，用 token 门控 ExLoRA 抑制禁用编辑。固定 AnaLoRA，Table2 Supp 1.93→7.81→7.85（无抑制/ExLoRA/再加CSV），保留准确率9.07→7.95→8.01；文本基线召回更高但视觉形式准确度较低（Appendix C）。判断：用户选择正确不等于执行器能忽略冲突参考；数据/适配收益仍需等预算隔离。GO-E / Boundary refinement，旧文非新增；与 AutoRef 的外层参考组织和 MAGPIE 的空间控制互补而非继承。在线示范三图+选择mask→适配执行；离线完整/子集监督。真实恢复、连续摄影属性及自动差异分解仍未验证，不替换既有路线。

### T06↔T02｜多轮属性需要新载体：2026-11-23 历史 backfill，非新增通知

**补全旧地图的一处缺口**：多轮稳定不只是“防止未编辑区漂移”（[MT Forcing](papers/arxiv-2610.25404.md)、[TailSteer](papers/arxiv-2611.06741.md)）和“回忆旧图片/历史指令”（ReSpec/SEAM）；当同一个物体先要蓝色、后要金属材质时，**旧蓝色是应保留的目标，而旧玻璃像素是已作废的载体**。已于 2026-11-19 首传的 [TRACE](papers/arxiv-2611.25648.md) 用活跃目标绑定→当前 carrier 资格检查→历史 Oklab 颜色参数在当前 ROI 执行→必要时重新取得材质 carrier→完整请求验收，将 T06 的可执行目标状态与 T02 的局部颜色算子建立 Bridge。原文窄任务相对历史图片复制有效：target-blind pair 8B 21/112（历史像素）→26/112（历史chroma）→41/112（完整 TRACE），但通用 EdiVal 的 Core→TRACE 第三轮 IF 30.77%→31.12%，新来源子集 Klein complete-request 60/125 低于 Core 63/125。故 **PROBE / Boundary refinement**：只支持某些颜色+材质同区冲突，不推导普适编辑与真实 IR 保真。强基线是相同 proposal、相同 mask、相同额外生成/Judge 预算下的直接历史色彩参数/像素恢复；不能把控制器、额外图像生成和操作算子总收益混算。在线冻结编辑器+属性局部算子/需要时的修正生成；离线没有新训练。现有恢复执行路线暂不替换；详见 [多轮编辑 living survey](surveys/multi-turn-editing-preservation.md)。

### 2026-11-21｜三处独立研究问题变化（5 New，非一条已验证系统）
**T03/T06：错误发生在哪、凭什么修、是否应继续修？**
旧路线是 AgenticIR/MAIR 的整图工具决策、SGVD/ExplicitIR 的网络内部空间控制与 RecurIR 条件经验反例。新增 [FAIR](papers/arxiv-2611.26456.md) 把 **区域R与外部事实参考v** 绑定到单次修复执行（GO-E），[RegionAgent](papers/arxiv-2611.26179.md) 把 **一步收益 vs 整条轨迹收益** 拆成组件级和轨迹级偏好 DPO（PROBE）。前者的 synthetic headline 受 clean GT 引导 reference retrieval，完全LQ-driven FID 从63.28退至67.97；后者在Group C fixed action pool SFT20.01→step20.47→both20.90dB、18.60s/图。共同抽象是区域控制，不代表方法继承。现有判断不变：**执行器候选可达、搜索可发现、评价可选择必须分别检查**。[专题选择性控制](surveys/selective-task-aware-restoration.md)；[Agent策略主survey](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)。在线前者LQ+ROI+参考→单次恢复；后者Base→区域动作/专家→最多8次局部尝试；离线前者失败区域+GT建训练数据、后者GT派生步骤/轨迹偏好，均非无需GT的自进化。

**T02/T05：目标是谁定义？**
旧路线包含专家FiveK/PPR10K单对目标、PREEN参考色调到预设、ATune显式属性、真实/合成 RAW 监督。新增 [AesDistill](papers/arxiv-2611.25635.md)（GO-E）用四生成教师造64,644颜色目标、3360 H100 GPU小时训练1.13M颜色学生；16个自动指标联合JS学生74.75 vs DeepLPF67.50，**非独立人类偏好**。新增 [ApexFuse](papers/arxiv-2611.25453.md)（PROBE）在真实VIS+IR缺唯一融合GT时，改由LMM+人筛选生成式目标指导FLUX融合（FMB segmentation mIoU59.05 vs Text-IF58.54；LLVIP detection mAP50:95 65.353 vs Mask-DiFuser63.872，作者独立训练下游模型）。两项共有分析者抽象“生成目标→训练学生”，**目标一项是颜色美学，另一项是多物理模态融合**，不能合并一个模型GT；生成目标仍不等于源场景证据。在线均不需每张图调用目标生成器。见 [摄影目标](surveys/photo-attribute-targets-and-editor-control.md)、[数据/PGT](surveys/imaging-training-data-synthesis.md)。

**T01：场景条件化不一定需要多专家。**
旧路线 AWNet/RMFA-Net的共享RAW ISP、MetaISP的场景条件和LC-ISP的高质量教师监督；新增 [LG-FiLM](papers/arxiv-2611.25639.md)（PROBE）实测 Fujifilm RAW GT 24.998 vs同作者RMFA-Net24.377dB，但同框架global-only24.857 vs full24.998，local-only23.387与无条件23.366近似；MoE主要收益解释尚不充分。在线 Bayer→global/local调制→共享decoder→RGB；离线真实配对学习。暂无手机 SoC E2E 验证，不扩张现有采集/AE–TM课题。新 [场景条件 Neural ISP survey](surveys/scene-conditioned-neural-isp.md)系统比较 global-only FiLM、local-only、MoE、ISP中间监督。

**综合判断与不变部分**：这些新工作分处“采集观测—训练目标—执行控制—评价”，不是已验证端到端集成。强简单对照分别是同容量 global-FiLM、仅专家GT的轻量调色学生、源相似度约束融合器、同参考ROI条件及SFT/step-DPO；ROI真实保真与作者自动NR-IQA应分开。没有任何新论文要求当前手机 ISP/TM 或私有恢复框架自动重构。五篇 v1 均2026-11-19首次上传，2026-11-20新公告；当前证据来自原文选段、非独立复现；更早作者公开材料尚未穷尽。

### 2026-11-20｜周度系统边界：传输、工具箱、偏好轴与标注预算

- **T01/T03/X01**：[Joint RAW compression-restoration](papers/arxiv-2611.24805.md) 把 noisy RAW 传输表示直接优化到 clean linear RGB，首次在本图中闭合 wearable sender NPU/I-O/CPU coding/50Mbps transmission 拆账。它支持端云分工新路线，但342.98ms/12MP（Xiaomi 13）和1290.8ms（Rokid）尚非实时视频。
- **T06/T03**：[PrismRestore](papers/arxiv-2611.24915.md) 用单冻结骨干+channel priors构成8个动作，连接“执行器参数化”与“策略学习”；真实集只有NR-IQA、5s/图，不能当移动Agent已成熟。
- **T03/T02/T04**：[DetailScale-SR](papers/arxiv-2611.24212.md) 把detail偏好从SR LoRA中分离；s增大时感知分数上升而fidelity下降，故恢复/创作增强必须分合同。
- **T04/T05**：[GRAM IQA coreset](papers/arxiv-2611.24233.md) 将latent quality、内容敏感度、失真阈值引入选样；KADID跨阶段共享reference/distorted sample风险使其保持PROBE。
- **T01/X01**：[ALIVE](papers/arxiv-2611.24579.md) 用events刷新VFM features，为高频感知提供不同于图像重建的接口；GH200时延与合成训练不能外推手机。

**本周判断**：先把完整系统成本与评价合同写清，再讨论“更轻”“更细”“更智能”；这些论文没有共同验证成一套系统。

### 2026-11-05 缺口补查：三个受影响的系统决策

**T01/T02/T05：低光亮度与颜色不应默认串行独立**。补入 [CHROMA-MILL](papers/arxiv-2611.04092.md)、[3L-D](papers/arxiv-2611.02695.md)、[Beyond CCT](papers/arxiv-2610.40175.md)；照度、illumination SPD/chromaticity、AWB gain、CCM 和 Tone Mapping 是不同变量。新增的受控 RAW 与多通道环境光证据支持联合评价，但真实非均匀多光源和手机部署仍待证。详见 [联合恢复专题](surveys/low-light-raw-awb-illumination.md)。

**T04：先验证 GT 和评价器是否测对目标**。补入 [LOL benchmark 审计](papers/arxiv-2610.38121.md)、[CIE color judgment](papers/arxiv-2610.40212.md)、[NightIQA](papers/arxiv-2611.04811.md)。旧认识是 PSNR 与 VLM 可作为有效信号；本轮修正为必须分别检验 GT 风格漂移、评价器物理色差误差，以及夜景失真识别能否转化为候选偏好选择。见 [评价可信度专题](surveys/low-light-iqa-and-gt-validity.md)。

**T05/T03/X01：无 clean GT 与真实代价不能只靠主观样图判断**。[Learning Clean Generative Processes](papers/arxiv-2610.42036.md) 将 noisy-only generative learning 扩展到非高斯测量过程（满足 noise law/独立性条件）；[Mobile AI 2026 Learned ISP](papers/arxiv-2611.05008.md) 提供移动 GPU 真实运行对照；[HIVE-Diff](papers/arxiv-2611.03465.md) 用单张 LDR+events 扩展 N 帧 HDR，但非实时和饱和静态区域观测仍受限。见 [无 GT 理论](surveys/noisy-measurements-to-clean-generators.md) 与 [真机/Event-HDR](surveys/mobile-isp-and-event-hdr-efficiency.md)。

上述均为停用窗口历史补查，不把 2026-10-30 已归档的八篇重复计为新发现。此次不宣称所有 arXiv 日列表已穷尽。

### 2026-11-07｜T01/T03：传感补充测量和生成先验，贡献不得混算

**旧路线**：单RAW/多曝光帧融合、event+一帧锚点HDR（HIVE-Diff）、同步RGB/NIR辅助恢复（UGD-FM）。**新证据**：[CoGenRec](papers/arxiv-2611.07665.md) 把CVS长曝光RGB+短曝光高速稀疏差分融合为去模糊/插帧/HDR序列，采用多尺度测量约束+video diffusion+细节VAE；作者有真实CVS样例和同测量基线，但约1M训练clips、曝光增强和额外硬件都是强替代解释。**变化 Bridge / Engineering maturity**，这并非先验凭空创造HDR事实。**判断**：观测信息的增益与生成重建改进单独分摊，不变的是单手机RGB/TM无CVS不能继承此结果。在线CVS观测→传感约束→diffusion→RGB；离线仿真+真实配对→分阶段训练；Agent不是必需。详见[多模态sensor与Event-HDR survey](surveys/mobile-isp-and-event-hdr-efficiency.md)。

### 2026-11-10｜三个长期问题的增量：测量先验、控制型编辑、评价执行分离

**T03 / T01，已知物理观测与生成先验**。此前 BAM/Dual Flow 是已知算子的生成式路线，DAPS/SITCOM 等分层反演还存在优化目标与先验分布的张力。新 [FANO](papers/arxiv-2611.08923.md)（PROBE，Boundary refinement）解释 SITCOM 的 late-layer radial drift：residual 持续降低而 PSNR 变坏，锚定前向噪声 e 而不是任意 x_t；FFHQ 模拟 HDR PSNR 28.13→29.88 dB，e-search 是主要贡献、radius 在 HDR 上有净效益。**未变**：已知 A/高斯模拟、约1500次需反传 denoiser 不等于已解决真实手机 HDR 或部署。新增[完整反演路线图](surveys/measurement-consistent-generative-inverse-problems.md)，离线需物理算子/噪声/GT，在线已知 y、A→分层约束搜索→x，Agent 非必需。

**T02 / T05 / X01，执行器内部的源图锁定有两条并行途径**。[Paste2Place](papers/arxiv-2611.09387.md)（GO-E，Bridge / Engineering maturity）以固定位置的拼接物体+mask 为输入，离线对齐 Blender 物理成像三态训练前景光照和背景影响，在线 1-step source-anchored bridge；作者消融 bridge-only PSNR 29.68→加物理引导30.83，不能把全收益算成物理分解。[AR-Edit](papers/arxiv-2611.09795.md)（GO-E，New route）在已蒸馏 causal video 模型用 t=0 V-cache 实施免反演串流编辑；Reward Forcing 同 4步对照6 NFE/10.5FPS，运行于 H100。它们分别控制**空间物理目标**和**attention/时间流的源保持**，不是一条直接继承路径，均无手机 RAW 色彩证明。见[合成专题](surveys/object-scene-composition-and-relighting.md)和[免反演编辑](surveys/one-step-inversion-free-editing.md)。

**T04 / T03 / T06，先识别失真≠具备恢复动作**。[水下 UAV 五模型 zero-shot benchmark](papers/arxiv-2611.09740.md)（GO-E，Counter-evidence）报告诊断性能与直接 restoration 之间明显落差：最佳 balanced acc 约0.654，但100图直接恢复 PSNR 最高只增0.255dB、pool LPIPS 没有改善，还会幻觉内容。它与[选择性恢复](surveys/selective-task-aware-restoration.md)的 KEEP/RESTORE 失败证据互补但不是直接方法继承。**未变**：评估、执行器候选可达性和 selector 需要三项独立证据；特殊水下域不代表全部真实照片恢复失败。

**行动**：上述结果暂无需扩张当前 Tone Mapping / AWB / RAW 恢复执行链；优先复用强简单对照，只有出现对应真实失败条件再安排最小判别实验。所有技术指标均为作者报告，并非独立复现。

### 2026-11-25｜两种边界：新增观测的必要性与训练期参数化的成本
- T01/T03/T05/T04：[RMGNet/UWOT](papers/arxiv-2611.30114.md)（GO-E / Supporting evidence + Boundary refinement）把跨模态空间可靠性和可见局部证据可用性分开，按区域保细节、relight与热补偿。5000 triplets混合真实日夜与合成，日间非夜景物理GT。UWOT ICLRNet24.31→直接concat25.16→完整25.38dB，新增测量与算法净收益须分开；[跨模态 survey](surveys/unaligned-guided-restoration.md)。单相机不改。
- X01/T03/T01：[DSRC](papers/arxiv-2611.28736.md)（GO-E / Engineering maturity + Boundary refinement）训练卷积频带与高低通gain后线性融合成静态卷积；相同MobileIE部署拓扑 LOL23.01→23.74 dB，CSSC23.29。与 MobileIE 已有 rep 相关，并非在线动态滤波；训练开销和真实SoC量化待测。[端侧效率 survey](surveys/mobile-isp-and-event-hdr-efficiency.md)。保留既有ISP，作为训练期原型候选。

### T01｜采集与成像物理

**2026-12-08｜[CAPTA](papers/arxiv-2612.06741.md) GO-E / New route + Counter-evidence。** 采集不只改变当前预测，也改变在线后端学习分布。固定设置的冻结模型优劣在适配后可能逆转（作者720组合18%），探测更精确仍可能降低全流准确率。Lens/ES-Suite同组延续；非真实动态手机部署，摄影目标不变。主[Capture Map C3/C5/CH1/CH2](surveys/task-conditioned-capture-selection.md)，连接IQA Q5/H2。

**2026-12-07 历史补核：** [PhotonJEPA](papers/arxiv-2612.04983.md)（PROBE，Bridge/Boundary refinement）将高通量独立采样的特征监督转入训练期，在线稀疏SPAD直接编码；与早期Eulerian滤波/QNN监督感知竞争。固定光子曝光预算，动作识别与检测对时间覆盖/单帧信号的需求不同；不等于已学会曝光控制。预训练贡献显著，真实伪标签、任务/通量专用probe和端侧成本限制外推。详见[任务前端主专题](surveys/task-oriented-raw-isp.md)、[Capture C2/C4/CH1](surveys/task-conditioned-capture-selection.md)、[IQA Q5](surveys/artifact-grounded-reward-and-verification.md)。12-05已发现候选，12-07恢复原文核验，非新增提醒。

**HDR 路线补齐（2026-12-06，backfill）：** [HDR全局图](HDR/HDR_Papers_and_IQA.md)补足光学/空间曝光编码、事件/SPAD、真实RAW、包围曝光及交替曝光。LuckyHDR将输出约束为实际曝光像素组合，CodedHDR将测量likelihood引入生成反演，ApexHDR先构造可融合候选；这些分别改变观测、执行和中间状态，不合并为一种算法收益。RawHDRV顺序包围GT、S2R渲染域差距和真实端侧成本同步进入数据/部署边界。与[Capture Map](surveys/task-conditioned-capture-selection.md)及CameraPaper物理采集专题互联。


**2026-12-05｜多摄照明证据（Bridge + Boundary refinement）**：[Multi-Camera MIWB](papers/arxiv-2612.05766.md)把额外视野和异光谱响应作为主摄局部AWB的上下文；164K参数，不做像素级配准/输出融合。真实LSMI跨设备混合光与S25U单光源元数据实验不能互换；主[照明专题](surveys/low-light-raw-awb-illumination.md)，连接[Capture C2/C4/CH1](surveys/task-conditioned-capture-selection.md)。

**2026-12-04｜任务条件化采集选择（Boundary/Counter-evidence）**：[ES-Suite](papers/arxiv-2612.03112.md) 将同场景多设置、冻结后端、GT oracle、实际采集成本纳入统一测量。当前预测可靠性≠下一次采集的选择效用；在定位/grounding，confidence 的正确性判别优于像素熵却未改善平均选帧。保留传统 AE 基线，分开 oracle ceiling、selector regret 和完整成本。[专题](surveys/task-conditioned-capture-selection.md)；不将机器视觉结论外推人类摄影或联合3A。
研究路线补齐（2026-12-04，历史整理）：传统AE／Neural AE CVPR21（离线任务监督）／Neural Exposure Fusion CVPR24（多曝光特征利用）／ImageNet-ES CVPR24（受控采集基准）／Lens ICLR25（冻结模型在线适配）／PercepT 2026（中间特征评分，12-06正文补核）与ES-Suite（效用和成本审计）。这些是并行路线与部分同组延续，不构成线性继承或独立共识。动作条件化价值预测是待验证方向；完整路线图、比较及最小实验见上述专题。


**2026-11-24：目标相关重建。** [Dem2TA](papers/arxiv-2611.27209.md) 在 SegDem 预训练基础上，用 reconstruction+语义/任务表征对齐适配 Demosaic，再冻结前端优化局部渲染。Table4 IoU 联合无对齐77.379→对齐80.023；两阶段与同时训练仅0.105差。小模型PSNR下降、任务IoU增加，说明指标不等价，不说明下降PSNR导致提升。新增独立[任务导向 RAW ISP](surveys/task-oriented-raw-isp.md) 路线，与人眼照片目标分离；保留固定重建强基线。
**2026-11-21 状态：**场景条件神经ISP可从[AWNet/RMFA-Net→MetaISP→LG-FiLM](surveys/scene-conditioned-neural-isp.md)比较；关键判别是带全局上下文的轻量FiLM是否已解释大部分收益。LG-FiLM更大软MoE并未证明手机真实部署，不与LC-ISP的数据监督和AE/曝光采集混为一个机制。


**2026-11-19｜真实跨设备双传感器观测：TANGO/DUET（GO-E，New route + Boundary refinement）**。[TANGO](papers/arxiv-2611.22699.md) 实拍 403 个独立 RGB–HSI 双摄场景，RGB 额外提供空间纹理观测却引入视差/遮挡。区别于 [LC-ISP](papers/arxiv-2611.19284.md) 同手机两条 ISP 成像链的教师监督，TANGO 的 RGB 是另一台**真实相机**的不同模态观测，故“新增测量”和“错误匹配”须同时计入。**重要边界**：真实 HR HSI+RGB，LR HSI 来自 HR HSI 模拟退化；不是端到端真实 LR HSI 采集或手机真机部署。离线双摄光谱/几何标定与受控 LR 生成→训练对齐+融合；在线 LR-HSI+RGB→全局/局部匹配与 gate→HR-HSI。主调查入口：[跨模态不对齐引导 survey](surveys/unaligned-guided-restoration.md)。当前单手机 AE/ISP 方案不变。


**2026-11-18｜新观察：同机 live/capture 监督是数据来源的新接口。** [LC-ISP](papers/arxiv-2611.19284.md) 用同一 iPhone live 单帧 RAW/预览与多帧 capture quality/最终 sRGB 组成恢复+渲染双监督，归入 [T05 训练数据路线比较](surveys/imaging-training-data-synthesis.md)，连接 X01 轻量 ISP。不同于 SID 长曝光 RAW 真观测和 DPED/ZRR 跨设备 reference；capture 是多帧+ISP 目标，不是物理 radiance GT。GO-E / New route + Engineering maturity；不替换现有采集/AE–TM 路线。


系统位置：进入恢复之前的观测生成与控制。保留曝光时间、模拟增益、数字增益、帧数与渲染亮度的区别。

已有入口：[RIECR](papers/arxiv-2610.28191.md)、[RawVLA](papers/arxiv-2609.37530.md)、[Neural Block-wise AE](papers/arxiv-2610.18733.md)、[HDR 专题](HDR/)。这些是已有卡片导航，不表示本次重审了各篇方法。

需要维护的争议：联合采集–渲染的收益来自更好采集、目标外观变化、额外预算，还是耦合机制本身？何时一条共享渲染流足够，何时需要任务专用表示？

方案回忆：输入观测/元数据 → 候选采集配置 → 固定或条件化后端 → 同目标外观评价。没有同预算、同目标的对照，不能归因为联合控制。

**2026-11-12 T01/T03 backfill：** [RetinexGS](papers/arxiv-2611.13280.md) 将 DNG noise metadata、Retinex appearance factorization 和 depth-guided initialization 接入低照 RAW 3DGS。它属于多视图 scene reconstruction，不是单帧 ISP；与 RawNeRF/LE3D 竞争，证据目前只有 5 个场景。详见 [Low-Light RAW Neural Rendering survey](surveys/low-light-raw-neural-rendering.md)。

### 2026-11-07｜T02：理解—生成训练与深度先验迁移是两条不同能力路径

**旧路线**：Qwen-Image类通用编辑器+专门空间mask与外部动作系统；多轮编辑保真另有TailSteer/MT Forcing。**新证据**：[WeLM-Image](papers/arxiv-2611.07392.md)（GO-E，Engineering maturity）通过大型MoT–MoE分离理解/生成路径、不同生成/编辑奖励与蒸馏扩展一体执行器；[StitchEdit](papers/arxiv-2611.07922.md)（PROBE，New route/Boundary refinement）用逐层depth/edit梯度兼容性微调深度LoRA，解决特定几何编辑中的遗忘。StitchEdit同depth-init baseline DCS 0.80→0.92，但固定cosine已0.90、目标depth是真实感知模型proxy。

**判断**：模型表示、已有知识迁移和按指令命中区域是不同能力，不能把榜单或3D深度基准迁移成光度区域编辑的证据。**不变**：保持目标区域成功与未编辑区泄漏双独立指标。**系统**：离线大规模多任务数据/奖励训练或深度先验+逐层探针训练；在线源图+指令/参考→编辑器→独立空间保护检验；外部Agent仅负责动作/候选，不被上述研究证明已集成。详见[编辑执行器训练与几何专题](surveys/editor-understanding-and-geometry-training.md)。

### T02｜影调、颜色、意图与参考

**目标获取分支（2026-12-31）：** [ClarA](papers/arxiv-2612.46362.md) 将目标本身的缺失与属性预测、渲染执行区分，允许向用户询问而非默认所有缺失值可推断。主[摄影属性目标](surveys/photo-attribute-targets-and-editor-control.md)，真实用户价值与交互成本待验。

**HDR 目标与表示（2026-12-06，backfill/correction）：** [HDR图C/D路线](HDR/HDR_Papers_and_IQA.md#route-comparison)区分场景辐射、显示HDR、MEF观看图和任务渲染；MELD的生成教师→网格投影目标不是辐射GT。FastGaMer/DPRNet/MELD提供低分辨率决策与原生像素执行的不同实例。LumiVid当前v2为ACEScct/LTX-2.5，LogC3只对应v1；旧Dark Matters比较不外推到当前v2。具体表示保留[原canonical survey](surveys/vae-aware-hdr-representation.md)。

**2026-11-21 新增**[AesDistill生成审美教师蒸馏](papers/arxiv-2611.25635.md)连接[摄影目标/属性/编辑器survey](surveys/photo-attribute-targets-and-editor-control.md)：目标来源由专家单一参考扩展到多教师外观分布；自动审美高分不能当真实偏好共识，需单独人评和结构保持。


系统位置：目标定义与可控渲染。区分摄影修图、恢复和改变内容的创作编辑。

已有入口：[FlowTool](papers/arxiv-2609.35673.md)、[UniSlider](papers/arxiv-2610.06831.md)、[Face Contrast](papers/arxiv-2610.26517.md)、[BluePixel](papers/arxiv-2610.19882.md)。

路线不是线性替代：参数化算子的可控性、神经映射的表达能力、生成式编辑的开放性可以互补，也有不能兼得的边界。参考图可以提供风格目标，但不自动成为当前源图的结构 GT。

需要维护的争议：目标定义不足、算子容量不足、参数预测失误和评价器偏好错误，哪一个限制最终结果？增加分割或 VLM，不自动补足其余缺口。

方案回忆：源图+意图/参考 → 目标描述 → 全局/区域控制量 → renderer → 未编辑区域与期望改变的分别验收。

**2026-10-24 增量（T02）**：[ECT](papers/arxiv-2610.30827.md) 用单时刻 angular transport + endpoint calibration 把 ChordEdit 的多时刻估计改成一次 temporal support；范围仅 ε-prediction VP 一步编辑，非任意 Qwen/FLUX。与 ER-Chord 的空间能量重新分配是**不同优化轴**，没有互相取代的实测证据。详见 [一步免反演编辑 survey](surveys/one-step-inversion-free-editing.md)。**保留判断**：指令完成度与未编辑区保真需要独立衡量。

**2026-11-11 光照可控性分支**：[DynOLAT](papers/arxiv-2611.11210.md) 不直接由单个目标环境图生成整段人像视频，而是在 LightStage 动态 OLAT paired data 上训练同一视频多入射方向的响应基，再按目标 HDR 环境图在线**线性光域重组**；与 [Lux Post Facto](https://openaccess.thecvf.com/) / HumanOLAT / UniRelight 属于相邻/竞争的动态重照明路线，与 [Paste2Place](papers/arxiv-2611.09387.md) 只有 source-anchored bridge 的共同抽象，**非经证实直接继承**。**旧→新**：只比较新光照外观是否合理→增加控制方向/相对强度的可测接口。**不变**：准确光谱、局部曝光量、实时手机部署尚未验证；101 基、57帧1088p在 8×A100 下生成约26.89分钟，不能等同实时编辑。路线、采集和对照：[动态人像 OLAT relighting 专题](surveys/lighting-conditioned-portrait-video-relighting.md)。

**2026-11-12 T02 增量：** [Dark Matters](papers/arxiv-2611.13504.md) 把 HDR 视频生成的表示接口前移到 frozen VAE 之前，使用 exposure-equivariant EquivFlow 保留 deep-dark chroma。与 LumiVid v1 的 LogC3、DiffHDR 的 Log-Gamma 是竞争表示路线（2026-12-06校正：LumiVid v2已改ACEScct，不外推该比较）；尚不能据此改写确定性 TM。详见 [VAE-Aware HDR Representation survey](surveys/vae-aware-hdr-representation.md)。


**2026-11-14｜T02/T03 三个不同控制对象（2 New + 1 substantive Update）：**
- **目标控制**：[ATune](papers/arxiv-2611.16236.md)（11-12 v1，GO-E）由10M优质图的自退化监督学习13维全局摄影目标，并通过RawTherapee/darktable数值搜索实现。与 [PREEN](papers/arxiv-2610.36896.md) 的「参考B→预设」是互补目标，不是已确认直接继承。旧“参数化可控但需专家配对”→新“可无专家配对训练目标且可更换编辑器”，但无法区域独立，median42s且没有手机E2E。见 [摄影属性目标survey](surveys/photo-attribute-targets-and-editor-control.md)。
- **观测不确定性控制**：[Blind Video ITM](papers/arxiv-2611.15146.md)（11-11 v1，GO）通过五种TMO训练边缘化和clip-gated非对称潜空间亮度监督，缓解未知TMO造成的有符号亮度偏差；不替代 [Dark Matters](papers/arxiv-2611.13504.md) 的VAE前色度编码。旧“编解码/生成prior主要约束”→新“未知TMO和clip位置本身必须作为可辨识性问题”；仍无法恢复丢失的唯一辐射，族外Severe可能失效。见 [盲逆影调survey](surveys/blind-video-inverse-tone-mapping.md)。
- **空间修改控制**：[FreeDeshadow](papers/arxiv-2611.14608.md)（2026-11-10 v1，2025 [PACSRNet](https://arxiv.org/abs/2501.15043)的**实质扩展**，GO-E/Update），新增文本object指定与1024² PCSRD+，分离投影定位与非目标保留。此任务**2025已有**、不是2026首创；它与 [Paste2Place](papers/arxiv-2611.09387.md) 的增加投影是互补逆任务。见 [物体场景光影survey](surveys/object-scene-composition-and-relighting.md)。

**系统边界（推断组合，非论文已验证系统）**：离线优质图自退化、HDR/TMO合成、object-shadow prompt数据为三类不同监督；在线依次区分目标属性预测/未知算子下HDR估计/对象阴影局部移除；T06可选择动作与验收，但三篇均未证明端到端Agent路由或手机部署。**不变**：可达性、可发现性、可选择性分测，物理真值/人评/空间保持独立。

### 2026-11-06｜T01/T03：在输入侧补充真实观测，而非让恢复器猜得更好

**旧路线**：单 RGB 去噪、对齐 NIR/RGB 引导和光源/RAW 条件化恢复。**新证据** [UGD-FM](papers/arxiv-2611.06422.md) 在 noisy RGB+unaligned NIR 上融合跨谱 sparse matching 与 1–2 step flow；在 FANVID 作者消融中 sparse window→adaptive propagation，2-step 30.03→30.58 dB；但 3D 遮挡与额外 sensor 是未解约束。**地图变化 Bridge / Engineering maturity**：新增可用**物理第二观测**的跨谱引导路线，与 [CHROMA-MILL](papers/arxiv-2611.04092.md) 的曝光/颜色训练监督是互补而非继承。**不变**：恢复方法不能创造未测到的真实光线信息，也不能跳过相机双路同步/端到端成本。详见 [非配准导引恢复 survey](surveys/unaligned-guided-restoration.md)。

### 2026-11-07｜T03/X01：恢复专家并不一定要用MoE路由才能统一

**旧路线**：独立任务专家、统一多任务backbone、UniRestorer++的退化层级MoE。**新证据**：[OptIMerge](papers/arxiv-2611.07543.md)（Google，GO-E，New route/Boundary refinement）把相同基础U-Net上独立微调的恢复专家，经小规模校准优化attention+convolution空间对齐合并成一份多任务checkpoint；不是免训练的均值，也不是在线按输入选择专家。作者OID+DPDD任务上优于简单均值/部分joint对照，但DPDD LPIPS较独立专家更差，DPDD+SR上SR PSNR未赢joint。

**判断**：把“训练期共享”“在线专家路由”“后验权重合并”列为三种竞争路线；同样需要共享底座及跨相机迁移检验。**不变**：不能把低秩融合训练费用或32 DDIM steps当作手机端低成本。**系统**：离线各任务专家→冻结→联合校准权重→单合并checkpoint；在线LQ→合并扩散恢复器→RGB；无额外Agent，仍需外部GT fidelity与成本。见[统一恢复survey](surveys/universal-restoration-degradation-routing.md)。

### 2026-11-20｜T03/T05：复合退化状态交互与天文光度一致性（增量日更）

- **T03/T05｜复合退化的状态条件交互**：[PROBE / 2611.23889](papers/arxiv-2611.23889.md)（2026-11-18 arXiv v1，首覆盖11-20，**PROBE / New route + Boundary refinement**）把雨/雪/雾/低光不再仅看成静态标签或MoE路由，提出局部退化强度τ、特征空间正负扰动的cross-response与对单因子参考的偏差ΔD来条件化NAFNet。作者 CDD-11 30.77 dB vs CART 29.95，但同骨干τ+ΔD为30.63，额外cross-response的净增益仅0.14dB。与 OneRestore/DPL/CART 的静态组合、UniRestorer++ 的层级专家是**竞争机制/综合比较**而非直接继承。没有真实RAW或手机端部署；[主survey](surveys/universal-restoration-degradation-routing.md)记录等算力/同数据反证。
- **T03/T01/T05｜物理光度约束的跨光谱SR**：[STAR++ / 2611.24023](papers/arxiv-2611.24023.md)（2026-11-18 v1，**GO-E / substantive Update + Engineering maturity**）是2025 STAR 的同团队**明确扩展**，从单滤镜54,738扩为36滤镜1,697,816个HST-derived LR/HR配对，新增滤镜条件化FAA与位置不确定性SADL；7个未见滤镜×2作者35.42dB/FE0.4341，比在同扩展数据上训练的FISR34.32dB/FE0.5304好。**旧flux守恒与FE不是新概念**；LR仍为HR经PSF+保光通量下采样模拟，不能推出真实另一望远镜采集或手机SR表现。[独立稳定问题survey](surveys/photometric-fidelity-and-cross-filter-super-resolution.md)对照点源测量与自然照片真实性。
- **判断与方案**：此前知道“一个恢复器不必泛化所有退化”和“SR需要超越视觉分数的保真约束”；现在增加两条可检验边界：(1)退化间响应是否有独立于强度τ的增量？(2)跨滤镜泛化需有仪器元数据和物理量合同。离线分别为合成复合退化+单因子参考和HST HR→PSF合成LR；在线分别为RGB→状态探测→恢复与LR+滤镜元数据→光度SR。**没有经过验证的组合接口**，不因此改写已有AE–TM/ISP/Agent系统。历史 STAR 2025 仅作前序，不是2026新作；文献结果均作者报告。

### T03｜可信恢复、生成式 SR 与高分辨率

**2026-12-28 历史补核：因果视频记忆写入（非新增通知）。** [DeCache](papers/arxiv-2612.40488.md) PROBE / Boundary refinement + Counter-evidence，主[高分辨率恢复](surveys/high-resolution-restoration-generation-editing.md)，连接X01。FlashVSR原始LR同时用于输出/写缓存；DeCache拆成真实LR渲染、固定draft伪干净条件写历史并混合V。仅一次修订，收敛不是目标；更多轮次FR下降。TAPE与BSCV的PSNR未普遍改善，真实老影片NR不能证明真细节；相同incremental FlashVSR吞吐约0.44倍，非移动加速。保留原始观测、优先受控损坏后恢复及等预算对照。属于缓存内容/状态可靠性而非多步去噪特征跳算；与[缓存/预测](surveys/diffusion-inference-caching-forecasting.md)有接口区别。

**2026-12-05｜任务表征而非先恢复RGB（Counter-evidence）**：[4Sight](papers/arxiv-2612.04715.md)的真实低光4D pose中RGB预增强不如原输入，任务特征适配有效，但简单LoRA的ATE优于完整方案。不是照片恢复结果。主[选择性任务恢复](surveys/selective-task-aware-restoration.md)，连接T04 Q5。

#### 2026-12-04｜T03/T06/T04：空间提交信号与事后验收分离
[DriftIR](papers/arxiv-2612.02943.md)（PROBE，Bridge + Boundary refinement）复用同次扩散clean预测轨迹，低漂移token先commit、高漂移重采样；全grid Transformer每轮仍执行。Table2同提交数random21.734→drift22.145dB，oracle22.696，稳定不等于正确。与SGVD区域混合、LiveSeed整候选早退、最终Judge是四个不同位置的控制。见[选择性恢复](surveys/selective-task-aware-restoration.md)，不将其宣称为手机端稀疏计算。



#### 2026-12-03｜T03/X01：像素整图尺度外推与预测变量

[ScaleSR](papers/arxiv-2612.01466.md)（GO-E）补充压缩整图/独立tile的竞争组合：无VAE像素patchified DiT，内移滑窗和noise-scale一起匹配512²训练尺度，一次整图恢复；同文A100 4096² 3.11s，非手机或全面保真SOTA。[XSR](papers/arxiv-2612.00983.md)（PROBE）将速度预测逐步转clean latent再蒸馏一步，配对保真改善；all-v对照仍同时改变head/LoRA。两个工作分别改变空间执行与训练目标，不合并成已验证系统。参见[高分辨率专题](surveys/high-resolution-restoration-generation-editing.md)与[少步专题](surveys/efficient-generative-restoration.md)。保持真实观测优先、生成保真与自然度分开的旧判断。


**2026-12-02｜4K技术演进历史综合（backfill，非新通知）。** 新建稳定问题页[高分辨率恢复、生成与编辑](surveys/high-resolution-restoration-generation-editing.md)，并接入既有高效恢复与CameraPaper编辑专题。旧判断“高分辨率主要靠分块跑起来”→OP4KSR压缩整图、MagnifiQ渐进全图、Kandinsky逐块一步与Qwen-HD历史上下文→v0.1先归纳五种空间组合；v0.2纠正其混轴，改为**四种非互斥架构＋八维属性**（任务/数据目标/表示/空间执行/信息交互/尺度/调用/控制部署）。压缩、分块、渐进、少步可以共同出现。DetailScale已有11-20卡片，本轮补细节控制边界；FLASH沿用11-06身份纠正题名/代码入口。**不变**：生成细节、偏好与事实真实度分开；编辑有高清源图不代表盲SR有同等信息。少量记忆锚点与完整[证据索引](surveys/high-resolution-evidence-index.md)分别维护，既有专题不被替代。 新版前置现状/模型规模/带条件时延与同协议效果，增加架构及并行历史图；[六篇综述审计](surveys/high-resolution-survey-audit.md)支撑分类修订，[系统附录](surveys/high-resolution-systems-evidence.md)记录参数、辅助模块、权重/显存与checkpoint口径。AnyStitch补几何与历史状态Bridge，仍复用其T01主survey；本次均为supporting evidence/correction。

#### 2026-12-02｜T01/T03/X01：真实多参照覆盖与单步局部残差监督
- [Dual-Camera Multi-Reference Smartphone SR](papers/arxiv-2611.41664.md)（GO-E，Bridge+Engineering maturity）：广角锚定几何/外观，顺序多长焦补实际观测；参考贡献mask与生成补缺分开，可靠像素绕开VAE。同步双摄定量不等于300MP全链保真，300MP约850s消费GPU。见[非配准导引](surveys/unaligned-guided-restoration.md)。旧“真实新增观测≠生成补全”判断保持，新增加局部参考收益监督及扫描成本。
- [OTTER](papers/arxiv-2611.40957.md)（GO-E，New route+Boundary refinement）：局部恢复残差构造非参数 drift，在解码高频匹配并保留配对重建；无教师不等于无HQ或无冻结VAE。与FDIR统计监督并列，不是同一机制。见[高效恢复](surveys/efficient-generative-restoration.md)。训练成本、真实4K/手机端仍缺证。
- 覆盖纠错：Mobile AI 4K SR [已有卡](papers/arxiv-2611.00963.md) 与 [TailSteer](papers/arxiv-2611.06741.md) 的 registry 首覆盖均为11-06，不能称从未发现；AnyStitch作者主页存在、作者索引却返回无11-19后论文，存在可证实的索引漏召回。见[本次台账](archive/PAPER_WATCH_2026-12-02_daily.md)。


**2026-11-26：少步生成恢复的任务适配 vs 源图旁路。** [HazeFlux](papers/arxiv-2611.32632.md) 在4步FLUX上先用LoRA学去雾，再用decoder结构adapter传递源空间信息；作者Merge-HAZE PSNR 11.94→20.61→20.98；I-HAZE后阶段24.55→24.30。主要增益是任务适配，旁路的独立价值尚需同参数普通decoder和频率融合对照。连接 X01/T05；[高效生成恢复](surveys/efficient-generative-restoration.md)。无端侧部署证据，不改既有恢复方案。


**2026-11-19｜单模型内部可解释的空间恢复策略（PROBE，Bridge）**。[ExplicitIR](papers/arxiv-2611.22222.md) 通过每像素 update Budget 与 context Style field 控制 decoder 的局部响应。不同于整图 KEEP/RESTORE routing、SGVD 的 LQ/生成潜变量混合和候选后 Judge；网络内 Budget≈小并不能推断输出逐像素严格保真。作者三任务均值 PSNR 32.78（Restormer 31.98；外部退化标注 DFPIR 32.88），价值主要是控制接口与局部恢复，不是已证明全任务最好。离线 clean/LQ→训练 Policy field；在线输入→spatial field→decoder→RGB，外部 Agent 非必需。原路线与最小实验见[选择性恢复 living survey](surveys/selective-task-aware-restoration.md)。保持原恢复方案，不因机制相似直接引入新 Agent。


**2026-11-18｜两条竞争机制，不等于单一新模型趋势。** [MrLIE](papers/arxiv-2611.19285.md) 在输入不足时**生成 daylight reference**并用置信配准/原图锚点控制 diffusion（PROBE / Bridge），与 [UGD-FM](papers/arxiv-2611.06422.md) 的 **独立实测 NIR** 不同；见 [生成参考专题](surveys/generated-reference-guided-low-light-restoration.md)。[FDIR-2611.20805](papers/arxiv-2611.20805.md) 把 Fréchet feature distribution loss 用于**离线一步恢复训练**，与 teacher/score distillation 和 GAN 竞争（GO-E / New route），其高 NR-IQA 与较低 PSNR 是真实性边界；见 [高效生成式恢复](surveys/efficient-generative-restoration.md)。不因新参考或损失假定文字/皮肤真实细节可恢复，或现有 Judge 已选对。


系统位置：保留/重建观测信息，并界定可接受的生成自由度。

已有入口：[BAM](papers/arxiv-2609.39660.md)、[WorldSR](papers/arxiv-2610.28423.md)、[RelayVSR](papers/arxiv-2609.37850.md)、[VHA](papers/arxiv-2610.25770.md)。

新结果需定位到具体轴：输入是否有 GT/RAW/多帧/外部参考；生成先验在训练还是推理；高分辨率是原生处理、分块还是低分辨率生成后上采样；保持结构、文字、身份与颜色用了什么独立证据。

需要维护的争议：输出看似真实是否属于当前输入？外部参考减少内部幻觉时，是否引入参考迁移错误？方法复杂度下降是否兑现为端到端成本下降？

方案回忆：可靠观测 → 恢复/融合 → 仅在授权范围引入先验 → 独立事实保持与感知评价。该分解是分析坐标，不是假设必须实施每个模块。

**2026-10-24 增量（T03/X01）**：[GLOW-FM](papers/arxiv-2610.31222.md) 把已有 Terminal Velocity Matching 迁移到 Tiny-VAE 潜空间低光增强，1 NFE 的结果在部分真实配对数据有竞争力；但 UHD-LOL4K 和 LOL-v1 PSNR 并非最佳，跨域 NR-IQA 也不证明文字/身份/原生高分辨率保真。详见 [高效生成式恢复 survey](surveys/efficient-generative-restoration.md)。**不变**：需要同时报告可观察结构、生成自由度与端到端设备代价。

**2026-11-06 增量（T03/T05/X01）**：并列两类**不同问题**。其一，[UniRestorer++](papers/arxiv-2611.06042.md) 明确接续 ICLR 2026 UniRestorer 的粗细层次路由，本次主要新增可扩 LoRA 层级、区域 dense routing 和 CDD-50 五重组合退化；作者报告七任务均值 31.81→32.24 dB，但 2.9B 不等于移动部署，SIDD 仍有专项模型优势。地图变化 Engineering maturity/Boundary refinement，综述见 [退化专家扩容](surveys/universal-restoration-degradation-routing.md)。其二，[Dual Flow](papers/arxiv-2611.05843.md) 在**已知线性 A/高斯**条件下让 image/measurement joint flow 末态满足 y_hat=A x_hat；这是与 [BAM](papers/arxiv-2609.39660.md) 的物理条件生成路线不同的求解机制，New route/Bridge，详见 [高效生成式恢复 survey 的并行 inverse 分支](surveys/efficient-generative-restoration.md)。**判断更新**：恢复能力的规模收益、退化识别置信度、已知测量约束是三个分离控制轴。**不变**：真实 GT fidelity、端到端设备成本、专项简单 baseline 必须独立对照。

**2026-11-11 暗光 SR 可控恢复分支**：[DeLang-SR](papers/arxiv-2611.10485.md) 将 LQ 推导的退化意图/视觉 token 对应生成 velocity **direction**，将区域可靠性对应 step-size **magnitude**，在 SD3 先验上实现一网络 update。它承接 DaLPSR/S3Diff 的任务抽象，新增的是方向与局部剂量的显式分工而非首次使用语言。作者 RELLISUR x2 PSNR23.865dB；同 5K steps base→full 21.358→22.986dB，但没有纯数值描述对语言的足额反证，完整模型 20,390.77 GFLOPs、0.448s/图。**旧→新**：从只压 NFE，加入局部修复风险与语义方向的独立条件；**不变**：可信明区保护、GT 真实性和全链真实成本缺一不可。详见 [高效生成恢复 survey](surveys/efficient-generative-restoration.md)。

**2026-11-12 T03 增量：** [DVFace v2](papers/arxiv-2604.14560.md) 增加 one-step 视频人脸恢复的单卡效率实测；81 帧 512×512 在 A6000 上 15.13 s，约 5.4 FPS，属于工程成熟度而非实时部署。RetinexGS 属 RAW 多视图重建邻接分支；Dark Matters 属 HDR VAE 表示邻接分支。三者不应合并成一个通用恢复器。

**2026-11-15 T03 历史 backfill（不通知）**：[SGVD](papers/arxiv-2611.16310.md) 首传2026-11-12，已处于上一轮成功检查的11-13公告窗口。新增**空间级连续混合**的机制证据：两个生成 probe 的 disagreement → ROI uncertainty M → 潜空间按 M 选择 LQ保真与生成预测；训练期 ATC 减小视频漂移。它与整图 KEEP/RESTORE Router、结果后 Judge 和 DeLang-SR 的 step-size control 均非同一控制接口。作者 NTURain-Syn 消融 USG/ATC 对 fidelity/warping 的贡献可分离，但 2 probes 使单步端到端 133→296ms/frame（RTX4090 48GB、640×480），真实 GT 保真和移动部署缺证。**PROBE / Supporting evidence + Boundary refinement**；选择性恢复 [survey](surveys/selective-task-aware-restoration.md) 新增路线表，不把作者结果混为共识，现有系统不变。

### 2026-11-16｜T03/T04：自然场景文字恢复的推断与真实保真（backfill）

**历史回填，不构成新增论文通知。** [ReasonText-SR](papers/arxiv-2611.15449.md) arXiv v1 首传于 2026-11-11，已处于 11-13 成功覆盖的公开公告；11-14 本库已记录候选，11-16 补读原文并接入 [场景文字真实性专题](surveys/scene-text-faithfulness-and-reasoning.md)。其作者公开 HF 实验输出在 10-28 的第三方历史快照中已有记录，但仍需查最早**完整论文**公开日期；不能把数据工件创建日当稿件首发日。

**旧路线**：通用 SR、OCR/text-aware SR、生成式 hallucination 审计。**本次边界修正**：把（1）原始像素是否支持字符、（2）场景与语言上下文能否推断、（3）SR renderer 能否画对、（4）系统是否能宣称恢复了原始真实文字分开。作者在 Level 2（需推理）上报告 DiT4SR GTTCA 从 24.54% 增至 45.84%，但提供 GT transcript 的 oracle 仍仅 47.70%，说明渲染执行器的能力与推断正确性互相独立。GTTCA 使用 GT polygon，不是可直接部署的无 GT 事实性 Judge；无手机端成本证据。**GO-E / Boundary refinement + Bridge；旧结论（可读≠真实）保持不变，当前系统不改，仅保留分层实验建议。**

### 2026-11-07｜T04：可解释的故障列表是否真的提高候选选优？

**旧路线**：VideoScore/VideoAlign等标量排序、VisionReward等自然语言推理、NightIQA/CheckDistill结构化视觉证据。**新证据**：[ArtiVidRM](papers/arxiv-2611.07301.md)（PROBE，Boundary refinement / Supporting evidence）在视频生成中先列artifact，再用semantic recall/列表长度/偏好同时优化Qwen3-VL。GenAI-Bench的无ties作者准确率0.753，较VisionReward 0.744略高；MonetBench 0.697低于VisionReward 0.721；T2VQA-DB的Hit@1不是最优。

**判断**：结构化缺陷可成为训练奖励的可检查中间表示，但不能从“写得出故障”推断Judge会在真实RAW恢复候选中选得准。**不变**：可达性/发现性/可选性三者分离。**系统**：离线人类偏好+独立伪影标注→SFT+多Reward→独立排名与下游验证；在线视频→故障列表→得分/决策；Agent若用该分数进行重试，属于未验证接口。详见[artifact-rubric survey](surveys/artifact-grounded-reward-and-verification.md)。

### 2026-11-09｜T04/T02 历史回填：个体审美与同场景渲染选择不是同一个评价目标

**旧路线**：统一 MOS/NR-IQA、场景条件化 IQA（ScenePercept）、结构化缺陷评价；个人化美学已有 [PARA (CVPR 2022)](https://arxiv.org/abs/2203.16754) 的用户属性/评分监督与其他个体探针方法。**历史补录**：[Undertone-P](papers/arxiv-2609.27110.md) 最早 v1 2026-09-22 研究 rubric judge panel；2026-11-05 的 v2 实质重写为 frozen VLM 特征 + 非测试用户权重协方差先验 + 新用户少量评分的贝叶斯线性回归。这是一次实质的**同 ID 版本转向**，但 v2 在上轮成功覆盖的 11-06 日列表内，本轮只记 `backfill`，不触发新作通知。

**证据/替代解释**：Ryu–Yanaka PARA 同一 200 人协议，作者报告群体先验 ρ=.640，10 条个人评分 .648，100 条 .676；首 10 条评分增量只有 +.008，不能把跨论文击败弱冷启动基线完全解释为「只用十个评分学会个人口味」，人群其他评分者标签和多 VLM 特征是重要优势。与 [DEAR](https://arxiv.org/abs/2512.05209) 的同一 RAW 五种修图渲染两两偏好是**并行任务**，不是同一 GT；两者不可直接比较准确率。

**判断变化（New route / Boundary refinement）**：从「更好群体美学分数」细分为 crowd MOS / 单图个人美学 / 同场景编辑候选偏好。**不变**：物理色差、结构事实、编辑任务完成必须单独验收；Judge 的准确分数不自动意味着用户候选池可选择性提高。**离线**：冻结特征 + 非测试用户群监督 → 人群先验 → 独立同场景渲染偏好采集；**在线**：个人 K 条评分 → 后验权重 → 候选排序/保留原图；Agent 只调用评价接口，非已经验证的联合修图框架。详见[个人偏好与渲染评价 living survey](surveys/personalized-aesthetic-preference-and-rendering.md)。

### T04｜IQA、Reward 与偏好决策

**HDR评价接口（2026-12-06，历史补齐）：** [显示条件专题](surveys/display-viewing-conditioned-visual-quality.md)横比ColorVideoVDP、HDRQA与跨显示TM适配；[IQA Map](surveys/artifact-grounded-reward-and-verification.md)将HDR-VLM/HDR-Q分到偏好/感知质量，并区分推理信息、离线标签与Q1保真。HDR主图保留评价与候选控制的边界，不因新评分器默认改变用户瓶颈。


#### 2026-12-03｜T04/T01/T03：无GT邻帧保真评价的物理可辨识性

[ACE-D](papers/arxiv-2612.02192.md)（PROBE）以相对频带传递率校正目标帧SURE、邻帧相干证据与coverage区别于直接warp比较；作者测试的主收益来自传递校正，复杂融合贡献小。模拟手术视频确认排序改善，真实无GT不等同独立真实性验证，要求可重跑恢复器、近似等曝光及可用邻帧。连接[无GT IQA专题](surveys/low-light-iqa-and-gt-validity.md)；不以新评价研究推断任一Agent瓶颈。


**2026-11-30｜历史证据补齐（非新通知）**：[Multidimensional Observer Model](papers/arxiv-2609.38487.md) v1/v2 原文对比：冻结 CORnet-S Multi 下 BAPPS/PieAPP/NIGHTS 饱和维数分别 3/9/96；v2 新增 Deep-Ranking 同为 96（Appendix D），支持旧有任务相关感知空间假设；同作者证据非独立复现。v2 §6 明确协方差是模型噪声，不能直接当人类不确定性。该参考比较路线与 LPIPS/PieAPP、DreamSim、BT 并列；评价接口仍须分感知距离、指令事实和候选选择，不从二维 BAPPS demo 推出普适两轴。在线有参考→分布距离→选择概率；离线三元组人类偏好拟合；不替换无参考 IQA / Judge。见[评价专题](surveys/artifact-grounded-reward-and-verification.md)。GO-E / Supporting evidence，不改变原结论。

**2026-11-19｜判断失败的层次：质量表示 vs 输出读出（GO-E，New route + Boundary refinement）**。[Lost in Read-out](papers/arxiv-2611.22564.md) 用冻结 VLM 的多层 linear probe 检查单图质量信息是否存在，发现部分模型虽然 hidden states 含有 MOS 信息，最终 good-vs-poor 文本回答仍与人评不一致；对最后语言层单 neuron closed-form read-out 校准在部分数据改善相关性，但有 prompt/输出格式与文本语义副作用。与 Q-Align 训练式 IQA、EditJudge-Bench 指令事实审计、TrustUIQA metric hacking 是不同评价合同，**不是已证通用好 Judge**。离线 MOS→probe/readout 拟合与跨域审计；在线图像→VLM→已校准答案→独立图像事实与人类偏好验证，Agent 仅潜在使用者。**不变**：可达性、搜索发现性、可选择性独立，不能仅凭此论文改用某个 judge。详见[评价证据与可靠性 living survey](surveys/artifact-grounded-reward-and-verification.md)。

**2026-12-21｜T04 H1/Q5/H2 历史补核**：[SightLine](papers/arxiv-2612.28565.md)（12-17 v1，非今日新作）将表示可读性进一步分离为迁移、因果使用和任务决策收益。低通等级可读与跨模糊/降采样迁移，不代表逐样本错误可预测；自然VQA latent verifier未展示等预算修复增益。图例因果干预不外推为自然图像质量轴的因果结论。旧MOS读出及文档效用路线继续保留，增加同条件内错误、输出证据强基线与选择/修复审计。主[IQA Map](surveys/artifact-grounded-reward-and-verification.md)，PROBE / Counter-evidence + Boundary refinement；不改变采集策略或编辑执行器。



**2026-11-18｜2024→2026实质扩展而非新数据。** [HDR-VDC观看条件评价](papers/arxiv-2611.20226.md) 的 QoMEX 2024 原作已经公开 HDR/AV1 两视距两亮度人评，2026 arXiv 扩展 35 指标、显示光度模型+PU21+PPS 适配及跨条件消融，标 **material_update** / GO-E / Supporting evidence，不能冒充 2026 首创 HDR-VDC。与 TrustUIQA 的 *是否刷分/跨偏好一致* 是不同评价维度；见 [显示观看条件专题](surveys/display-viewing-conditioned-visual-quality.md)。同像素失真在不同观看条件下的**可见度**不同，但物理内容真实度不由亮度改善。


系统位置：候选测量、选择、验收和训练反馈。必须分别说明这些角色，不能因同用 IQA 名称就合并。

已有入口：[VHA](papers/arxiv-2610.25770.md)、[EditJudgeBias](papers/arxiv-2610.01670.md)、[CheckDistill](papers/arxiv-2610.26740.md)、[Multidimensional Observer Model](papers/arxiv-2609.38487.md)。

需要维护的轴：感知质量、事实保持、指令执行、个人偏好、任务效用、排序稳定性。最终决策可以是选优、接受、拒绝或保持当前结果，不要求所有轴可相互补偿。

当前连接示例：VHA 既有卡片把它定位为 GT 支持的事实差异评价，而不是无参考部署检测器。它扩展评价轴，不替代所有感知评分器。[S3]

方案回忆：先定义该评什么 → 取得可用证据 → 校准评分/排序 → 检查稳定性 → 根据场景约束做决定 → 独立审核被优化后的结果。

**2026-11-12 T04 增量：** [LucidNFT v4](papers/arxiv-2603.05947.md) 增加 40 个 LR 输入、5 位专家、200 次 binary judgments 的 reward-independent human study（72.5% vs 27.5%，不允许 tie，Fleiss’ κ=0.415）。它是离线 RL reward 证据，不是在线 Agent judge；详细路线见 [LR-Anchored Real-ISR Preference Optimization](surveys/lr-anchored-real-isr-preference-optimization.md)。

**2026-11-13 T04 历史地图接入补齐（backfill，非新通知）：** [EditJudge-Bench](papers/arxiv-2611.12524.md)（2026-11-09 首次 arXiv 公开，11-13 周报已覆盖）以 1,382 组已知 Blender 操作真值审计 25 个 judge 配置；作者报告 VIEScore+GPT-4o 的 correctness AUROC 69.0%，图文顺序可令 AUROC 变化最多 14.1 个百分点。与 [EditJudgeBias](papers/arxiv-2610.01670.md)（顺序/线索偏差）、[CheckDistill](papers/arxiv-2610.26740.md)（checklist 蒸馏）和 ArtiVidRM（视频伪影 reward）属于相互补充的评价问题，**不是已核实的直接继承链**。**旧判断→新判断：** 先检验评委是否看到了可证伪的编辑操作，再问它能否按人类偏好选图；binary correctness 不等于真实风格保真，评价器改善不提高 executor 可达性。[T04 canonical survey](surveys/artifact-grounded-reward-and-verification.md) 已接入，原 T02 编辑器训练 survey 仅保留交叉索引。

### 2026-11-17｜T04：评价器的偏好一致性、可刷分性与可部署性

**旧判断**：LOL 的 GT 风格偏移、CIE 色差、NightIQA 失真问答和 EditJudge-Bench 的编辑操作审计分别衡量不同错误，不能靠单个 NR-IQA 提供所有答案。历史锚点：UIQM/UCIQE、gMAD/BAPPS、Banana100，以及本库已有 EditJudge-Bench（均非本轮新推荐）。

**本次证据**：[TrustUIQA/Do Underwater Image Quality Metrics Agree with Human Perception?](papers/arxiv-2611.18429.md)，2026-11-13 arXiv v1、11-16 新公告；GO-E，Counter-evidence/Boundary refinement；主 T04，次 T03/T05，评价角色。73 个指标配置与 5 套人类参考的最优 worst-source κ 仅 0.23；20 人/32 场景独立二选一的人-人 median κ 0.41；同源训练较好但跨实验室显著退化；简单调色、锐化及生成自复制漂移可刷高或蒙蔽评分。作者实验，不是独立复现；五个人类参照源不是五个完全独立实验室。

**判断更新**：从“审计操作是否做对”扩展到“同图多候选的人工偏好是否被正确排序、指标是否被优化诱导误判”。保持不变：主观偏好、事实保真、部署成本是不同轴；评价器更可靠也不能创造 executor 没有生成的真实候选。新的 **主 survey** 是 [低光、颜色与水下无 GT IQA 可靠性](surveys/low-light-iqa-and-gt-validity.md)，[伪影与反事实评委](surveys/artifact-grounded-reward-and-verification.md) 作为互补，不重复卡片全文。

**系统回忆**：离线真实样本/多个增强候选 + human pairwise → 分层抽样/一致性 → 简单编辑+梯度/生成漂移 stress test → 校准分数和适用边界；在线（跨论文设计假设）：LQ + 候选集 → 独立显式保真证据与经审计偏好评分 → 选/拒；Agent 层不得把 score 上升当真实恢复。**行动**：先审计候选排序/刷分，不直接替换现有 ISP 或 Judge。最小实验：等候选池的人工 winner + 过锐化、过饱和错误提升反例。

**记忆**：可靠奖励首先要经得住被优化，稳定的分数并不代表稳定的真实图像质量。

#### T04→T05/T06：标注可靠性不等于评分校准（2026-12-01）
[R²LR](papers/arxiv-2611.35658.md) / GO-E / Boundary refinement + Counter-evidence：20k人工锚点校准自动评分；同8B、同pair数 EM贡献主要初始提升，普通few-shot可能降低区分度。与局部证据教师互补，不能证明多参考执行器可达性或修订成功。保留独立事实验收。[专题](surveys/artifact-grounded-reward-and-verification.md)。

### T05｜数据与 Pseudo-GT

**2026-12-08｜[PairFlow](papers/arxiv-2612.07327.md) PROBE / New route + Boundary refinement。** 已有真实配对→像素域联合生成浓缩对→双域JMMD→下游恢复训练，与真实coreset/显式退化/学习进展驱动合成并列。1% LOL收益，但D-HAZE极低比例随机胜出；前置生成器训练约14h，不能直接称节省总成本，不改善原GT真实性上限。见[成像训练数据](surveys/imaging-training-data-synthesis.md)。

#### 2026-12-04｜T05/T03：已处理照片的恢复增强退化
[CloserFace](papers/arxiv-2612.04102.md)（GO-E，Boundary refinement + Engineering maturity）在合成模糊噪声后加入已有恢复器，修正LQ而非改HQ；AfarFace 200源×5手机显示器重拍、HQ色亮校准，非现场真人配对。Table3同提示LPIPS .2493→.1975，固定数据去提示 .1976，主要增量来自数据。与RawMoment的物理时序和Dark-Zero的采样策略互补。保留源真实性与独立评价，见[成像数据合成](surveys/imaging-training-data-synthesis.md)。



**2026-12-02｜高分辨率图源补齐（Supporting evidence / Bridge，历史回填）。** [4KLSDB](papers/arxiv-2605.24762.md)新增的是规模、源分辨率与清洗组合；与DIV2K/DIV8K及2021 UHD benchmark比较，不能称首次4K数据。原生HQ、放大目标、合成LR、真实LR/HR配对及训练crop分开记录；VINS数据同样区分原生与放大来源。正文插入[高分辨率survey的数据/评价部分](surveys/high-resolution-restoration-generation-editing.md#数据与评价)，不重建PGT总综述。
**2026-11-21 新增**[ApexFuse无唯一融合GT的生成目标路线](papers/arxiv-2611.25453.md)：真实多模态源→人机筛选生成Pseudo-GT→融合模型；源像素相似约束可能冲突，但不能随意放弃真实热目标/文字结构；[长线survey](surveys/imaging-training-data-synthesis.md)与AesDistill的生成审美目标并列，不宣称共同系统。


系统位置：离线监督构造。至少分成四条并列路线：

```text
真实采集：                 measured LQ  ↔ measured/validated HQ
物理正向合成：             known HQ → physical degradation → synthetic LQ
学习型退化合成：           curated HQ → learned degradation → synthetic LQ
增强目标生成：             real LQ → editor/restorer → pseudo HQ
```

已有入口：[MESS](papers/arxiv-2610.24680.md)、[Dense Illuminant](papers/arxiv-2610.06508.md)、[OLiVES](papers/arxiv-2610.20501.md)。

当前连接示例：MESS 属于“生成退化输入、保留原始 RGB 目标”的路线。它与“保留真实 LQ、生成目标”的路线互补，而不是后者的天然升级。v0.1 依据已归档机制定位；v0.2 已重新核对原文方法与选定实验，详见专题核验记录。[S1]

需要维护的争议：同规模下收益来自退化建模、目标质量还是场景覆盖？合成输出更像照片，不等于成像信息损失更准确。生成目标更漂亮，不等于结构真实。

方案回忆：确定 target 来源 → 选择退化/目标生产方式 → 检查配对与区域可靠性 → 训练同一 student → 在独立真实数据上验收。

**2026-11-12 T05 更新：** [UWNature v2](papers/arxiv-2511.14521.md) 在 v1 已有的两个 10K-pair 数据集、6 个架构和 3 个测试集基础上，增加更深入的 appearance/structure/depth reliability、人类感知、degradation–restoration reciprocity 与 real-world validation，并明确指出更高 spatial plausibility 不必然改善 restoration performance。该版本是 2025-11-18 首发论文的实质更新，不作为新论文计数；source-preserving pseudo-pair 仍是有效路线，但需同时测 intrinsic realism 与 downstream utility。

专题深化：[成像训练数据合成 survey](surveys/imaging-training-data-synthesis.md)。覆盖逆 ISP、RAW/XYZ 生成和曝光监督的历史路线；MESS 与 RawGen 是综合建立的并行关联，不是已核实的直接继承。阅读时同时区分 UNICE 的融合目标与 MESS 保留原始 RGB 目标。

#### T05→T03/T01：真实视频运动与合成RAW配对（2026-12-01）
[RawMoment](papers/arxiv-2611.35700.md) / GO-E / Bridge：中心帧定义锐利GT、视频积分和显式传感模拟；实拍跨相机LPIPS改善但PSNR非全胜，Magic8 Pro无GT，不能称真实纹理恢复或部署。数据跨骨干收益与Qwen先验贡献应分离。[专题](surveys/imaging-training-data-synthesis.md)。

### T06｜Agent、动作与闭环控制

**空间控制接口（2026-12-31）：** [PreciseGen](papers/arxiv-2612.47191.md) 进一步分离对象计划、token级区域控制和边界亚token精度；与AutoRef的harness、MAGPIE的3D代理互补/竞争，需适配。主[可执行空间控制](surveys/multi-reference-executable-scene-control.md)。

**2026-12-22：控制对象的两种扩展。** [AutoIR](papers/arxiv-2612.30322.md) 将离线退化模拟器和专用执行器纳入研发闭环（5对目标域support；固定Swin诊断增益占主，非盲自主发现）；[主AgenticIR survey](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)。[FaceRoute](papers/arxiv-2612.30379.md) 在冻结编辑器内部强化参考key访问，匹配简单强度后复杂路由无可靠增量（不证明等效）；[多参考survey](surveys/multi-reference-executable-scene-control.md)、[IQA Q3/H1](surveys/artifact-grounded-reward-and-verification.md) 分开跨照片身份、复制、位置绑定。两者均 GO-E，非联合系统；固定简单基线/完整预算，不改当前项目。T05标定合成与X01开发成本交叉。

**2026-12-05｜相对空间目标可度量（Bridge）**：[RulerEdit](papers/arxiv-2612.06292.md)将相对长度和方向转为3D可渲染控制，区分Agent构造、执行器跟随、测量误差；强2D条件已贡献大部分收益。主[可执行空间控制](surveys/multi-reference-executable-scene-control.md)，连接T04 Q3；非AUTOREF多参考身份绑定突破。

**2026-11-27：几何作为历史证据地址，而非仅目标布局。** [LayoutRecall](papers/arxiv-2611.33885.md) 为 T06/T02/T05/X01 的 Bridge + Boundary refinement，给定框与相机，以object-local表面记忆检索此前可见的appearance token。Table5 synthetic十轮 Back=23.75/19.18/15.71 dB (full/last2/no memory)，支持历史可用性；训练GT历史、推理生成历史；真实序列仅10条，原始历史同预算检索尚欠。与MAGPIE几何目标验证、[AutoRef](papers/arxiv-2609.35530.md)冻结harness搜索互补，非直接继承或同任务。详见[主专题](surveys/multi-reference-executable-scene-control.md)。AutoRef v1 Table4/Appendix I 本轮历史回填：等采样数去定向修订7.37→6.99；Qwen五参考1.89→1.87，不把作者hard-failure判定等同绝对不可达。无独立复现。

**2026-11-26：多参考几何控制独立分支。** [MAGPIE](papers/arxiv-2611.32462.md) 将对象与空间关系转成可执行Blender代理场景，几何验证后渲染作为生成条件。与 AutoRef 的离线 harness 搜索、Scone 的模型理解/生成训练竞争互补，不是直接继承 AutoRef。Qwen冻结生成器仅增加proxy时DreamOmni2 overall 42.01→29.47，适配后64.26；故中间控制表示和执行器兼容性是两个变量，代理通过不保证像素事实。适用于复杂空间组合，不外推纯风格/纹理。主专题：[多参考可执行空间控制](surveys/multi-reference-executable-scene-control.md)。


**2026-11-24：三层策略与依赖。** [SIR-Agent](papers/arxiv-2611.27285.md) 在 SkillIR 初始技能基础上把修订规则本身作为搜索对象；相对固定规则，新任务15.62→16.00dB、旧24.51→24.55、19.6→13.4次工具调用/修订，不是单图速度。与 RecurIR 条件证伪、RegionAgent DPO 权重学习为竞争/互补。[CRIE](papers/arxiv-2611.27388.md) 则先解析单请求最终有效目标，再依对象引用顺序分块；不是TRACE跨实际轮次，也不是AUTOREF外部多图绑定。任务可达、搜索发现、独立选择继续分开。见[AgenticIR主综述](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)、[编辑保真](surveys/multi-turn-editing-preservation.md)。

系统位置：控制器，组织已有能力；不是默认替代恢复网络本身。

已有入口：[HarnessIR](papers/arxiv-2610.10133.md)、[PreActIR](papers/arxiv-2610.20384.md)、[FlowTool](papers/arxiv-2609.35673.md)、[AgenticIR 专题](AgenticIR/)。

当前连接示例：HarnessIR 的既有卡片记录了证据工具与 MFM 执行器的角色分离，以及验证失败后从原图重新尝试；这影响执行器接口和状态更新方式，不能直接证明换成任意弱执行器也有效。[S2]

需要维护的三种瓶颈：候选可达性（执行器有没有好结果）、可发现性（搜索能否找到）、可选择性（评价能否识别）。三者中的哪一个受限，需要实验区分，不能看到新 verifier 就认定评价器是瓶颈。

方案回忆：原始输入+目标 → 状态诊断 → 有界动作/候选 → 执行 → 独立验收 → 接受/回滚/从原图重试/停止。必须保留强单步与等预算 best-of-K 对照。

**2026-10-24 增量（T06 / T03 / T04）**：[Gate3DGen](papers/arxiv-2610.31649.md) 在图像到 3D 任务中引入整图 KEEP/PURIFY 路由与下游几何目标；合成 benchmark 净化显著有效，但真实照片 proxy 路由 accuracy 与 Always-PURIFY 同为 58.33%。应将**净化器收益**、**路由收益**和**任务指标真实性**独立验证。关联 [选择性恢复与任务效用 survey](surveys/selective-task-aware-restoration.md)。**不变**：非 GT 可观察输入不能被 VLM 评价变成真实 GT。

**2026-11-08 历史 backfill（T06/T04/X01，不触发新作通知）**：[Adaptive Low-Light Enhancement for Road Anomaly Detection](papers/arxiv-2611.08393.md) 首发为 **2026-11-05 v1**，属于 11-07 已成功检查过的 arXiv 日列表窗口。它在合成低光道路检测中展示 uniform SCI 可损害 mAP，而亮度三分支有时部分恢复 dusk；但 YOLOv8n 严重低光 mAP always-KEEP 0.268 > router 0.218，且 router 切换 SCI 强度的贡献未单独隔离。**地图变化 Supporting evidence / Boundary refinement**：对前述 [Gate3DGen](papers/arxiv-2610.31649.md) 真实域路由未胜过 trivial baseline 的判断，新增不同任务负例。两个论文属于分析者归纳的共同机制而非经核验的直接继承。**不变**：必须同时比较 always-KEEP/always-EXECUTE/route，真实域收益、完整设备成本和模型兼容性未被证明；单路手机 ISP/TM 不改。系统位置：在线图像→亮度或其他任务证据→KEEP/选择增强强度→下游 detector；离线数据/检测监督与路由校准独立核验，本文无 Agent。详见 [选择性恢复与任务效用专题](surveys/selective-task-aware-restoration.md)。

**2026-11-06 增量（T06/T02）**：[TailSteer](papers/arxiv-2611.06741.md) 在多轮编辑器训练期，以原图保护区构造自监督 endpoint，并让 early trajectory 学 base、late trajectory 学 preservation。与 [MT Forcing](papers/arxiv-2610.25404.md) 的跨回合 rollout distillation 属竞争/互补机制（分析者综合，非断言直接继承），与推理时原图回退/ROI compositor 也是不同选项。作者的十轮保真优势伴随某些 Qwen/FLUX 单轮编辑准确率下降，不能称无损。**地图变化 New route/Boundary refinement**：将“多轮执行器本身的保真能力”从 Agent 的可发现性、可选择性明确分开；单轮目标区域操作失败不能由此文直接解决。综述见 [多轮编辑保真](surveys/multi-turn-editing-preservation.md)。

**2026-11-11 同执行器轨迹内闭环选择**：[V2C-Edit](papers/arxiv-2611.10066.md) 基于 FlowEdit 的 coupled/decoupled 等多 velocity 备选，逐时刻使用 VLM Instruction-Level Similarity 选择和可选 mask；改变的是**可发现性**，不是训练新 executor 或完全解决 Judge **可选择性**。同骨干消融 IA 5.69→6.07、保护区 PSNR 17.78→17.44；高预算 brute-force IA6.22但更破坏背景；H100 26.44s/图远慢于固定 FlowEdit 4.00s。**地图变化 Bridge/Boundary refinement**：Agent 思路能下沉到模型生成轨迹，且闭环成本/偏差必须评价。**不变**：可达/可发现/可选及 ROI 真实保持独立，现有确定性局部 photofinishing 不是直接被替代。详见 [免反演编辑竞争路线](surveys/one-step-inversion-free-editing.md)。

### 2026-11-17｜T06：从储存成功经验到主动寻找策略失效条件

**旧地图**：AgenticIR/MAIR 的诊断与工具调度；EvoIR-Agent、SEAR 的经验/轨迹检索；SkillIR 的条件技能；HarnessIR 的 MFM 证据编排；V2C-Edit 的同次编辑轨迹内动作选择。均为历史锚点，不能画成同一单向进化链。

**新证据**：[RecurIR](papers/arxiv-2611.18006.md)，Hu Gao 等，2026-11-13 arXiv v1、11-16 新公告；GO-E，New route/Boundary refinement；主 T06，次 T03/T05，策略/训练角色。它在**离线 GT + 配对恢复工具执行**下形成条件收益规则，主动构造针对退化严重度/区域/交互的反例，再学习工具、顺序、强度和 Mask 的修订；由迁移与旧任务保留测试验收。作者内部消融平均 PSNR 34.88→35.58dB，未独立复现，额外离线预算和 GT oracle 尚未做严格同预算归因。

**旧→新→不变**：经验不仅是“以前怎么做”，还应保留“什么条件下它会失效”；现有经验复用与条件技能本来已存在，本次增量是**显式假说证伪 + 条件修订 + 双域验收**，非 RSI 概念首创。仍须分别检查像素可达、动作搜索可发现和 Judge 可选择；真实 RAW/跨相机策略与冻结 MFM 执行器的迁移尚未验证。与 2026-09-28 已公开的 [AUTOREF](https://arxiv.org/abs/2609.35530) 是 harness/策略优化的分析层共同问题，不是经核实的直接方法继承或新论文。

**系统回忆**：离线 GT/退化生成 → 同图不同计划 → 条件性收益 → 反例任务 → 规则修订 → transfer/retention；在线 LQ/估计退化 → 已学规则 → 专用工具计划执行 → 拒绝/接受。**Agent控制**负责决策，**执行器能力**及 Judge 的真实性单独测。**行动**：保留现有系统不重构；用固定 GT、工具、难例样本数和总前向预算比较主动规则证伪 vs 随机 hard-example mining，优先测分布外条件和旧任务退化。

**记忆**：学会一条策略不难，难的是知道何时它不再有效、应该改哪一部分。

[主 canonical survey：CameraPaper Agentic Image Restoration](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md) 的经验/条件规则路线已增补本轮证据，未新建冗余 survey。

### 2026-12-29｜T04 Q2/H1/H2 × X01/T06（历史补核，非New）

[PercepTune](papers/arxiv-2612.40376.md) 将固定感知评价、应用人评校准、结构/参数搜索和真机计时分开。旧判断是显示条件评价需要正确校准；增量是离线程序质量—成本前沿的实际应用证据与反例：两个 VR 渲染任务的人评有收益，而传统显示器 Quake 2 RTX 未见显著额外收益。固定 CVVDP 与同预算简单 HPO 是必要对照，不能把人评校准收益与搜索效率混为一谈；非手机 ISP 质量或实时部署证明。主 [显示观看条件](surveys/display-viewing-conditioned-visual-quality.md)，交叉 [IQA Map](surveys/artifact-grounded-reward-and-verification.md)。保持现有在线/离线边界，未改变私人项目。

### X01｜效率与训练部署

流式视频KV写入的质量–代价边界：[DeCache](papers/arxiv-2612.40488.md) 的一次修订增加三次总前向及两次解码（对照一次各自），历史状态有界不等于更快或整链内存恒定；见T03[主专题](surveys/high-resolution-restoration-generation-editing.md)。

**2026-12-02｜4K完整成本的边界补充（backfill / Engineering maturity）。** [主survey成本表](surveys/high-resolution-restoration-generation-editing.md#成果与成本)并列Mobile AI 720p→UHD的NPU模型测量、OP4KSR 1024²→4096²、Kandinsky编译与分块、FlashVSR+的CPU KV搬运和移动编辑全链。旧“少步即高效”的简化进一步收窄：caption、VAE、传输、候选和质量约束可能成为主项；不同硬件、4K画幅与计时范围不作统一速度排名。v0.2进一步把主干/全系统/可训练参数、文件、显存、时间分列：MagnifiQ 3.61B/18GB不含captioner但393秒含caption；BluePixel论文质量与Turbo/INT8发布包不混配；OP4KSR显存回到原表G单位；SANA 1.6B计时图表冲突留空。继续链接[高效生成恢复](surveys/efficient-generative-restoration.md)，无私人项目或未公开实测写入。

**2026-11-22 历史补发现（非通知事件，No material map change）**：[Posterior Matching Distillation / 2611.26629](papers/arxiv-2611.26629.md) 在一般 text-to-image 领域以一组倾斜后验均值约束训练 1–N 步 stochastic student，与 DMD2 的生成分布匹配、LCM 的轨迹/端点蒸馏竞争；它没有图像退化观测 y 或 RAW 真实恢复的实例保真证据。作者 PMD-only 消融出现高多样性但严重 FID/对齐下降（FID 56.13），需联合 GAN 才平衡目标。**旧判断不变**：可在训练时更好覆盖模式 ≠ 在恢复中更真实；少 NFE ≠ 训练或端侧总成本下降。已进入 [高效生成恢复专题](surveys/efficient-generative-restoration.md)，WATCH，不占 11-22 新论文名额，不替代现有高效恢复路线。

**2026-11-18｜移动 DiT 稀疏算子与产品部署口径。** [dit.xpu](papers/arxiv-2611.19261.md) 用静态 tile sparse attention + dense anchors + NPU/GPU shared dataflow，在两款 Snapdragon 手机上作者报告 kernel 最高 11.5×、**denoising stage E2E** 最高 1.56×。不等于相机 RAW→ISP 或完整 UI/持续功耗 1.56×；与此前 Edge NPU Benchmark 的 model-call vs full E2E 边界相互支持，归 [部署 survey](surveys/mobile-isp-and-event-hdr-efficiency.md)。GO-E / Engineering maturity；现有传统 ISP 方案不变。


它是贯穿六个主题的比较维度，不再把每个高效模块当成新的孤立研究方向。

已有入口：[RelayVSR](papers/arxiv-2609.37850.md)、[LoopMoEVR](papers/arxiv-2610.05109.md)、[BluePixel](papers/arxiv-2610.19882.md)。

**2026-11-12 X01 增量：** RetinexGS 报告 RTX 4090 91–145 FPS novel-view rendering，但训练迭代与 baseline 不同；DVFace v2 报告约 5.4 FPS 的 81-frame batch，不是实时视频。训练成本、模型推理时延和完整端到端吞吐继续分开记录。

**2026-11-13 X01 历史地图接入补齐（backfill，非新通知）：** [Edge NPU Benchmark](papers/arxiv-2611.13563.md)（2026-11-10 arXiv 首发、11-13 周报已覆盖）将共同 host I/O 下的 VG-NPU 模型转换与 vendor-native VG-E2E 整链部署分成不同的实验合同。作者在四款边缘 NPU×三任务中报告 VG-E2E 较 VG-NPU 再降低 10.4%–70.7% system latency，只有 4/12 组相对 baseline 提高精度。与 [Mobile AI 2026 Learned Smartphone ISP](papers/arxiv-2611.05008.md) 是**不同任务/平台下的工程测量互补**，不能拿来证明手机 RAW→RGB 性能。**旧→新：**“MAC/NFE/模型调用≠产品完整成本”不变，新增 common-I/O model conversion 与 native E2E 的分层归因要求；功耗、P95、热与相机质量仍待核验。[X01 canonical survey](surveys/mobile-isp-and-event-hdr-efficiency.md) 已接入。

统一记录：训练 GPU-hours/teacher 调用、推理 NFE、总时延、显存/内存带宽、设备与分辨率、质量约束、是否含预处理/数据搬运/重试。没有设备实测就不标手机部署成功。

### X01｜多步推理：缓存还是预测？（2026-10-24 历史补录）\n\n[SpecKCast](papers/arxiv-2610.26837.md) 于 2026-10-19 首次公开、2026-10-21 已推荐；本次仅修复未接入知识地图的问题。**旧地图**只把少步蒸馏、缓存等概括为加速路线；**新地图**明确分出 training-free reuse（TeaCache 等）、uniform forecasting（TaylorSeer/Spectrum）与 band-specific schedule-aligned forecasting（SpecKCast）。作者报告最高 6× 但非手机端恢复实测；生成轨迹一致性不等于 GT fidelity。当前项目方案不因该文自动改变。详见 [Diffusion 推理缓存与预测 survey](surveys/diffusion-inference-caching-forecasting.md)。\n\n## 三个连接示例

以下是已有论文的地图组织示例，不是新发现。v0.2 重核了 MESS 的方法与选定证据；VHA、HarnessIR 沿用既有卡片的核验范围。

| 论文 | 应放的位置 | 与已有路线的关系 | 改变哪项认识 | 不改变什么 |
|---|---|---|---|---|
| MESS [S1] | T05 数据生产；桥接 T01 曝光与 ISP | 与生成增强目标互补；将生成模型用于退化输入构造 | PGT 设计要分别选择输入来源和目标来源 | 生成曝光 RGB 不自动成为真实 RAW/CRF 测量 |
| VHA [S3] | T04 事实保持评价；桥接 T03 生成式 SR | 与感知质量分数互补 | 应单列内容遗漏与无依据新增的评价需求 | 有 GT 评价能力不等于真实无 GT 场景可部署 |
| HarnessIR [S2] | T06 执行器接口与状态更新 | 与串联专用工具竞争；与独立验证互补 | Agent 的改进可能在执行单元/重试策略，而非更长规划 | 好候选能否产生仍受执行器能力限制 |

三个模块可以形成一个**待验证**的系统草图：离线数据生产 → 训练执行器 → 在线候选与重试 → 独立评价。它们的输入域、目标和证据条件不同，不能直接声称已经形成可运行组合；尤其 VHA 的 GT 要求限制了其在线使用。

## 主题更新卡

每次以主题而非论文标题开头：

```text
Topic ID / 稳定问题：
之前的路线与判断：
本次新证据：paper ID、版本、章节/表、适用条件
地图变化：新增路线 / 支持已有 / 修正边界 / 反证 / 跨主题连接 / 工程成熟 / 无变化
与 2–3 个锚点的关系：继承、竞争、互补或限制；未证实关系标推断
更新后的判断：
仍未改变的判断：
系统位置：输入 → 控制变量 → 机制 → 输出；训练与推理分开
当前方案：保留 / 替换 / 新增 / 暂不采用；是否有已运行证据
下一决定性实验或待获取证据：
快速回忆：一个机制句、一个关键反例
```

### 2026-11-12｜三个受影响主题的 Topic Update

#### 1. T01/T02/T03：输入表示决定可恢复信息的边界

**旧地图：** RAW 多视图重建已有 RawNeRF、LE3D、From Chaos to Clarity、HDRSplat；HDR 视频生成已有 LumiVid（LogC3）和 DiffHDR（Log-Gamma）。这些是历史锚点，不是本轮新推荐。

**本次变化：**
- [RetinexGS](papers/arxiv-2611.13280.md)：在已有 RAW 3DGS 路线上增加 DNG 噪声元数据加权与 Retinex 外观分解，地图变化为 Engineering maturity / Boundary refinement。
- [Dark Matters](papers/arxiv-2611.13504.md)：提出 exposure-equivariant、scale-independent chroma 的 VAE 前编码，地图变化为 New route。

两篇只共享“输入表示决定可恢复信息”这一抽象机制；不是直接继承，也不是同一系统。

**判断更新：** 过去把 RAW/HDR 表示主要看作输入预处理；现在应把它视为模型内部可恢复信息的关键接口。保持不变的是：RetinexGS 只证明小规模多视图 RAW 场景，Dark Matters 只证明特定冻结 VAE/视频扩散设置，均不等于移动 ISP 已可部署。

**系统方案：**
- RAW 3DGS：多视图 RAW + DNG metadata → 几何/深度初始化 → Retinex 颜色分解与噪声加权优化 → novel-view rendering。
- HDR video diffusion：SDR → scene-linear proxy → LogC3/Log-Gamma/EquivFlow → frozen VAE → video diffusion → HDR video。
- 两条路线均无 Agent 控制层。

**行动：** 保留两条研究分支，不改动现有确定性 ISP/TM 方案。若验证 HDR 表示，先做同输入合同、同 backbone 的三编码 matched comparison；若验证 RAW 噪声先验，固定 3DGS appearance capacity 后只切换噪声权重。

**记忆锚点：** 线性 RAW 的多视图噪声平均，与 VAE 前的 HDR 色度传输，是两个不同层级的表示问题。

#### 2. T03/T04/X01：生成恢复的保真奖励与真实推理成本

**旧地图：** DSPO（2025）将人类偏好引入 Real-ISR；DiffusionNFT 提供 policy update；DicFace（2025）使用时序 codebook 处理视频人脸；多步 diffusion 视频恢复强调时序先验但推理成本高。

**本次变化：**
- [LucidNFT v4](papers/arxiv-2603.05947.md) 增加独立 human study，支持 LR-faithfulness reward；地图变化 Supporting evidence / Boundary refinement。
- [DVFace v2](papers/arxiv-2604.14560.md) 增加单卡效率测量与更多对比；地图变化 Engineering maturity。

**判断更新：** LR-faithfulness 已有比 NR-IQA 更直接的训练/人评接口，但 LucidNFT 仍是离线 reward optimization，不是在线 judge；DVFace 的 one-step 有实际速度收益，但约 5.4 FPS 不能称为实时。保持不变的是：候选可达性、可发现性、可选择性仍须分开验证。

**系统方案：**
- LucidNFT 在线：LR → flow-based SR generator → SR；离线：LucidConsistency + LucidLR → 多候选 rollout → per-reward group normalization → DiffusionNFT update。Agent 层为空。
- DVFace 在线：LQ video → spatial/temporal codebooks → asymmetric fusion → one-step Wan2.1 diffusion；离线：codebook、LQ refinement、diffusion adaptation。长视频 chunk boundary 是未验证接口。

**行动：** 将 perceptual quality 与 LR-faithfulness 保持为两个独立目标；视频恢复报告真实吞吐、显存和 chunk 边界质量。不要把两篇工作合并成通用图像 Agent。

**记忆锚点：** Reward model 训练期可用，不代表它已成为可靠的在线候选选择器；one-step 也不等于 real-time。

#### 3. T05：Pseudo-GT 的内在真实性不等于训练效用

**旧地图：** WaterGAN（2017）用 in-air RGB + depth 生成 underwater pseudo-pairs；Sea-Thru（CVPR 2019）用 RGBD/range 与分离的 attenuation/backscatter 模型做物理恢复；UIEB（2019）提供 950 张真实水下图，其中 890 张有 pairwise-consensus reference、60 张没有满意参考；UWNature 则保留 clean source 作为 target 做 unpaired synthesis。

**本次变化：** [UWNature v2](papers/arxiv-2511.14521.md) 对 6 个 restoration architectures、3 个 test sets 增加外观、结构、深度和人类感知分析，指出空间上更合理的合成退化不一定提升下游恢复。地图变化 Counter-evidence / Boundary refinement。

**判断更新：** 不能只根据合成图像是否“像真实水下”选择数据引擎；必须同时评价 source/target 一致性与 student 的 downstream learning utility。保持不变的是：该证据仍限于 underwater domain，不直接外推手机相机。

**系统方案：** clean source + unpaired underwater references → I2I degradation synthesis / depth modulation → source-preserving pseudo-pair → 多个 restoration students → 三个测试集与 human evaluation。Agent 层为空。

**行动：** 将 intrinsic realism 与 downstream utility 分开记录；当前其他数据管线不因这一水下更新自动改变。

**记忆锚点：** 更真实的退化图，不一定产生更好的恢复模型。


### T04/T05｜真实颜色评价的强基线与可识别性（2026-12-10）

[校准光谱渲染](papers/arxiv-2612.12895.md)（GO-E）在六种真实水域拟合/验证物理模拟，12网络×14个WB/来源组合仅11显著优、140显著差；并非独立图像试验，亦非摄影审美评价。新增的判断是先定义可识别物理量、排除曝光尺度，再与无需GT的简单WB比较；光谱模拟必须在真实数据外推审计，不能将模拟真值等同实测全图。主专题[GT有效性](surveys/low-light-iqa-and-gt-validity.md)，交叉[IQA Q1/H1](surveys/artifact-grounded-reward-and-verification.md)、[成像训练数据](surveys/imaging-training-data-synthesis.md)。

## 回忆与维护

专题层按 [survey 索引](surveys/README.md) 维护。先检索两仓库的同问题综述：有则插入，无且存在独立分支才新建；沿引用与机制关系补齐历史工作。总图保留少量锚点，完整 survey 不受锚点数量限制。

每个主题主视图只保留约 3–5 条核心路线和 3–5 篇记忆锚点；完整论文索引留在 registry 与卡片层。路线数量按实际问题复杂度调整，不为凑数创建分支。

每次新证据先用几句话重建旧地图，再高亮变化。每次只展开受影响最大的 1–3 个主题，不把整库重讲一遍。重大突破可以触发主题重写；一般支持证据只增加引用，不改变结论措辞。

完整方案另以一页回忆卡呈现：目标与非目标、输入输出、运行链、训练链、关键约束、已有证据和未验证接口。关联私人项目时应先读取实际计划/实验记录；不要把该信息写入本公共文献地图。

重访一个主题时，可用一个简短问题帮助主动回忆，例如“同样提高 IQA，哪些情况不意味着保真提高？”不因用户看过报告或收藏论文就记为已掌握。

### 2026-11-12 Paper Watch v3.2 source coverage

- arXiv latest available daily listing at scan time: Wednesday 2026-11-11. Checked cs.CV/new, cs.LG/new, cs.AI/new, cs.MM/new, eess.IV/new and eess.SP/new; the 2026-11-12 listing had not yet appeared at scan time.
- alphaXiv followed-researcher roster: 15 researchers queried for recent papers; no additional qualifying paper from the followed roster beyond already covered items.
- Open discovery: alphaXiv discovery plus title/keyword search across HDR/RAW, generative restoration, IQA/reward, preference optimization, benchmarks and efficiency.
- GitHub recovery: Computational-Photograph default branch, archive protocol, Paper Watch v3.2, literature map, legacy record, registry, relevant cards and surveys; CameraPaper README/knowledge indexes and matching title search. No CameraPaper record was changed.
- Current run first-coverage date: 2026-11-12. Version/listing dates and original arXiv v1 dates are stored separately in canonical cards and registry.
- Private project implementation/experiment status was not asserted; this run updated public literature only.

## 变更记录

- 2026-12-21：T04 SightLine 历史补核；[当日审计](archive/PAPER_WATCH_2026-12-21_daily.md)，非新研究通知。

- 2026-12-08：CAPTA/PairFlow 两个 v1 新公告证据；更新 T01/T05 与相关专题/IQA 属性索引。详见 [daily log](archive/PAPER_WATCH_2026-12-08_daily.md)。

- 2026-12-06：指定HDR 2024–至今调研，64项分级记录、40项canonical卡补齐，补A/B采集融合与D/E渲染评价；纠正LumiVid版本、Dark指标与候选跟进归因。见[HDR主图](HDR/HDR_Papers_and_IQA.md)和[研究/归档记录](archive/RESEARCH_2026-12-06_HDR.md)。非每日64项New。

- 2026-11-29：SIA 历史补齐，T02/T06 选择性视觉类比新增专题；非新通知。

- 2026-11-26：新增 MAGPIE、HazeFlux 两项v1原文证据；新增多参考可执行空间控制独立专题并更新高效生成恢复专题。详见 [当日日更记录](archive/PAPER_WATCH_2026-11-26_daily.md)。


- 2026-11-24：3项新公开（11-20 v1、11-23公告）；T01 新稳定问题页，T06 修订既有两份主综述。无旧文冒充新论文。详见 [日更记录](archive/PAPER_WATCH_2026-11-24_daily.md)。
- **2026-11-23：历史 backfill，非新论文。** TRACE（arXiv 2611.25648，2026-11-19 v1）把跨轮有效属性状态与当前材质载体分离，补进 T06↔T02 局部执行路线；一般 EdiVal 增益很小且存在更简单 Core 更优子集，故不触发研究通知、未更改真实 IR 执行决策。见 [专题](surveys/multi-turn-editing-preservation.md) 和 [卡片](papers/arxiv-2611.25648.md)。
- **2026-11-21** Paper Watch v3.2：5篇2026-11-19 v1 新研究，T01补场景条件化ISP的强global-only反解释；T02/T05补生成式目标是非物理GT的双路线；T03/T06补局部事实引导和轨迹级偏好策略边界。新增[scene-conditioned survey](surveys/scene-conditioned-neural-isp.md)，其他已存在survey就地更新，详情见[日更快照](archive/PAPER_WATCH_2026-11-21_daily.md)。


- **2026-11-18：4 New + 1 Material Update。** 2026-11-17 官方 cs.CV/LG/AI/MM、eess.IV/SP 新公告继承 11-16 上次成功覆盖水位；LC-ISP(T01/T05)、MrLIE(T03/T06)、improved Fréchet FDIR(T03)、dit.xpu(X01) 为 arXiv 11-14 至 11-16 首传新作。[HDR-VDC 2026](papers/arxiv-2611.20226.md) 正文自述扩展 **2024 QoMEX**，因此仅 35 metrics 实质更新而非新数据/新首创；独立复现、所有 OpenReview 与全部提前公开仍欠缺。对各主题的路线、方案、限制参见 [2026-11-18 Topic Update](Recent_Papers_2026-11-18.md)。


- **2026-11-17 Paper Watch 新证据：** cs.CV 2026-11-16 新公告覆盖，补 2026-11-13 首传 RecurIR（T06 离线规则证伪/条件修订）与 TrustUIQA（T04 水下 NR-IQA 人偏好/刷分审计）。原文重点章节和旧 survey 已核，非独立复现；Core author alphaXiv 10 人 11-09 后索引检索，未得本轮额外合格新增；AUTOREF 2609.35530 为历史 seed，非当期新作。更早作者提前公开来源和所有 OpenReview 不宣称穷尽。

- **2026-11-16 执行回执：** 官方 arXiv cs.CV、cs.LG、cs.AI、cs.MM、eess.IV、eess.SP 的 /new 在本次读取时仍显示 2026-11-13 公开公告（未见更晚已完成公告）；对 11 名已关注研究者做近 11-09 条目级检索，并跨 T01–T06/X01 开放关键词检索，未核验出可触发的新论文。ReasonText-SR 补读并建 T03/T04 正文与 survey，标历史 backfill，不推进新论文成功覆盖日期；HIFC-IQA 首次 OpenReview 公开时间仍 pending。此次 alphaXiv 只同步 ReasonText-SR Restoration 收藏。11-16 全量新公告、所有 OpenReview 与所有作者主页未宣称成功覆盖。


| 日期 | 类型 | 变化 | 研究结论影响 |
|---|---|---|---|
| 2026-11-15 | 历史 backfill / T03、T06、X01 | SGVD(2611.16310，v1首传11-12，11-13已覆盖公告)补入区域不确定性门控与视频一致性路线；新增单篇卡片并明确与整图路由/候选后选择的接口区别 | 两次额外 probe 有可观时延；一阶段扩散不代表一次网络调用；无新作通知，既有 ISP/TM 路线不变 |
| 2026-11-14 | 2篇新作 + 1项实质衍生扩展 / T02、T03、T05、T06 | ATune无专家pair全局摄影属性目标；视频Blind ITM联合TMO族与clip非对称监督；FreeDeshadow在2025 PACSRNet基础上扩展文本提示/多样数据并纠正首创归属 | 增目标/算子/空间三控制接口，分别标GO-E/GO/GO-E；传统全局/局部ISP及用户项目状态不自动改变，后者为material Update非新问题 |
| 2026-11-13 | 已归档论文 living survey 接入 / T04、X01 | EditJudge-Bench（Judge事实操作审计）与 Edge NPU Benchmark（统一 I/O→厂商原生 E2E）的既有卡片归位；校正前者的主 survey；不重算论文首发 | 区分指令正确性/偏好、模型调用/E2E。仅 backfill，无新论文通知 |
| 2026-11-11 | 新论文 / T02、T03、T06、X01、T05 | V2C-Edit（逐时刻编辑动作选择）、DeLang-SR（暗光 SR 方向/局部剂量）、DynOLAT（动态人像物理光照响应基） | T06 加强可发现性与评审成本边界；T03 增控制分工但不改变手机计算预算结论；T02 新增可测方向/光强控制路线；均不宣称多论文共识 |
| 2026-11-10 | 新论文 / T02、T03、T04、T05、X01 | FANO、Paste2Place、AR-Edit、水下 UAV 五模型基准（均11-06 arXiv v1、11-09 新公告）归位；新增两专题、修订两专题 | 分离真实测量一致性/优化先验、源图条件化编辑、失真诊断/真实恢复能力；原 ISP/TM 方案保持 |
| 2026-11-09 | 历史实质版本回填 / T04、T02 | Undertone v1（09-22）→ v2（11-05）技术命题改变；补审 PARA、DEAR 与同场景渲染偏好边界；11-06 已覆盖，不作为新通知 | crowd-only 强先验与 K 个用户标签净收益分开；新个人化 survey，但不直接改变 ISP/TM 或 Agent 实验 |
| 2026-11-08 | 历史回填 / T06、T04、X01 | 11-05 v1 的道路低光检测任务路由补归档，新增跨模型/亮度的 always-KEEP 负例与 Jetson 分支代价；非新论文通知 | 加强“能减少 always-on 损害 ≠ 比不增强更好”的边界；保留原有控制与 TM 方案 |
| 2026-11-06 | 新证据 / T01、T03、T06 | UGD-FM、UniRestorer++、Dual Flow、TailSteer 四项 arXiv 11-04 v1，3 个新 survey、1 个旧 survey 增补 | 明确真实新增跨谱观测与恢复先验分开；模型扩容须结合误识别与成本；已知算子联合流是并行解法；多轮保真训练不解决工具规划 |
| 2026-11-05 | 停用缺口补查 / 多主题 | 9 篇首次公开 10-28—11-03 的论文接入四个 living survey；10-30 已归档 8 篇不重复计数 | T04 加强 benchmark/色彩评价审计；T01/T02 补联合低光/AWB 和谱 CCM；T05 补 non-Gaussian noisy-only 生成，X01 补实机 ISP 与 Event-HDR 限制 |
| 2026-10-24 | 历史覆盖纠错 / X01 | SpecKCast 10-21 已推荐但未进入 canonical card/X01 survey；补卡片和路线，纠正误称全局漏检 | 不是新论文通知；X01 分清缓存与预测，恢复迁移仍待实测 |\n| 2026-10-24 | 新证据 / 三主题更新 | 单步生成式 LLIE（TVM）；ε-VP 一步编辑的单时刻控制；任务级净化与真实域路由反例 | T03 增加质量–成本实证；T02 修正“多时刻必要性”；T06 添加 router 必须胜过 Always-PURIFY 的边界，以上均不声称社区共识 |
| 2026-10-23 | 历史回填 / survey 建立 | 新建 T05 成像训练数据合成分支，接入 RawGen、UNICE 和逆 ISP 等前序 | 从单篇 MESS 定位扩展为输入来源、生成域、目标来源与真实验证的路线比较；不将并行工作画为继承 |
| 2026-10-23 | 结构基线 / historical organization | 建立 T01–T06 与 X01，关联已有 canonical cards，加入 MESS/VHA/HarnessIR 三个示例 | 改变组织与回忆方式；不宣称新增论文、独立复现或新共识 |

后续条目必须写旧判断、新证据、新判断及不变部分。误判使用 correction，不删除历史判断；新增支持不等于范式突破。

## 来源与覆盖

- [S1：MESS 卡片](papers/arxiv-2610.24680.md)。v0.2 重新核对方法、附录数据构造与选定实验；历史路线比较见 survey，未独立复现。
- [S2：HarnessIR 既有卡片](papers/arxiv-2610.10133.md)。本次复核档案内容；档案记载过去 selected sections/author repository 核验，v2 差异未完整核实。
- [S3：VHA 既有卡片](papers/arxiv-2610.25770.md)。本次复核档案内容；档案记载过去 full paper/repository 核验，未独立复现。
- [现有主题入口](README.md)、[身份与核验范围](archive/registry.json)、[历史接入边界](archive/LEGACY.md)。
- [归档协议](ARCHIVE_PROTOCOL.md)、[Paper Watch v3 执行规则](archive/PAPER_WATCH_V3.md)。

v0.1 建立时直接访问上述几篇 arXiv 页面未取得内容，当时没有把档案重读升级为新的原文核验。其他已列入口是导航，不代表本次已逐篇复审。未来任何新技术结论、数值、版本变化均需重新核对一手来源。


### v0.2 核验增量

2026-10-23 本轮通过原论文全文文本重新核对 MESS 与 RawGen 的方法及选定证据，并在专题中记录各前序的核验范围。上文 v0.1 的“本次未重审/访问失败”描述保留为当时状态，不代表 v0.2 未取得这些原文；VHA、HarnessIR 等未在本轮重审。完整范围与缺口见 survey 的核验记录。


### 2026-11-14｜Paper Watch 本轮真实覆盖与未核验边界

- 读取默认分支现有protocol/v3.2/registry/legacy/主题入口，核对11-13周报已报道6项不同ID；公开arXiv cs.CV、eess.IV、cs.LG、cs.MM 2026-11-13 new listing，另按标题/机制查同行历史及独立前序，重点复核ATune、Blind ITM、FreeDeshadow的arXiv v1 HTML原文方法、消融及限制；未做独立复现。
- 新的 arXiv v1 首发/首次本库覆盖分别为 ATune 2026-11-12/11-14、Blind ITM 2026-11-11/11-14；FreeDeshadow虽然2026-11-10首次上传expanded稿，但其核心任务在2025-01-25已由PACSRNet公开，本轮仅对文本+局部refiner+PCSRD+的实质变化标Update。
- 同轮以alphaXiv已关注研究者列表为入口核对15位稳定研究者slug近2026-11-04后的文章（Brown、PolyU Lei Zhang、Radu Timofte、Wangmeng Zuo、Tianfan Xue等）；该来源没有引出更高优先级且此前尚未覆盖的相关新作。跨主题alphaXiv发现另外标记ReasonText-SR与HIFC-IQA的最早公开日期待查，不以其arXiv上传自动触发。作者索引不等于独立成功覆盖全部主页/会议。
- 2026-11-13 public listing的当前检索成功范围不等于今天已完成全站OpenReview、所有团队和最新周末公告；11-14的其他新公告、完整作者逐人水位和独立重复训练仍待补；旧11-13覆盖陈述保留为当时情况，不再当当前水位。

### 2026-11-13｜Paper Watch v3.2 本轮检索与覆盖边界

- 官方 arXiv `cs.CV`、`cs.LG`、`cs.AI`、`cs.MM`、`eess.IV`、`eess.SP` 的 `/new` 本轮仍均显示 **2026-11-11（Wednesday）**，与此前已成功覆盖的 public listing 相同；**不将 11-12 listing 冒充已核验，也不以 last_run_time 代替源水位**。
- alphaXiv 15 位已关注研究者名单按研究者独立检索，姓名重合的 PolyU Lei Zhang、Kai Zhang、Xiaowei Zhou 与 Zhilu Zhang 用准确 slug 补查。另对 T01–T06/X01 做开放发现；当前实际覆盖内未核实晚于上次已覆盖 source window 的合格新公开。作者检索及开放检索不代表穷尽所有会议、团队或个人主页。
- 本轮读回 11-13 周报与 registry 100 个身份记录，原文复核 EditJudge-Bench、Edge NPU Benchmark 的选定方法、结果及失败边界，两篇的技术正文已经存在，只补 survey、总图与身份映射。原作者结果没有独立复现。
- **待核验：** 11-12 的新公告页尚未出现在所读官方源中；OpenReview/作者提前公开材料未穷尽；真实手机相机照片的 Judge 跨域审计与移动 ISP 原生 NPU 完整成本尚欠数据。下次应从最后成功 public listing 前至少 7 天重叠检索，未覆盖源不推进水位。



## 2026-11-28｜T04 保真评价监督归因（历史整理，非新增通知）
[PreserveReward](papers/arxiv-2611.34446.md) 已于11-27周报归档，本次接入[伪影与Reward主专题](surveys/artifact-grounded-reward-and-verification.md)。区分局部变化可见性、指令授权和教师/标签可靠性。Table3同9B base→Score-MSE→full 的保真偏好准确率39.80→67.30→80.60%，直接监督贡献显著，双视野蒸馏仍有增量；RL后结果用GPT评分而非独立人评。旧结论不变：保真偏好不能代替目标完成或真实结构验收，评价改进不能创造可达候选。无新版本、无新通知。

## 2026-11-27 周度主题更新

- **RAW系统边界：** [RAWPrism](papers/arxiv-2611.34359.md)把MEF/MFF/IVIF放入一个CFA-aware checkpoint，但IVIF是逆ISP重建RAW且协议敏感；共享表示与传感器真实性必须分开判断。
- **参考可靠性：** [PreciseRef](papers/arxiv-2611.33455.md)把精确解码、身份恢复和错参考泄露纳入RefSR；[JarvisAura](papers/arxiv-2611.32299.md)转向可重放编辑参数。两者共同把“参考像不像”改成可执行验证。
- **评价闭环：** [PreserveReward](papers/arxiv-2611.34446.md)用局部/联合教师区分必要修改与意外漂移；进入RL时仍需独立人评防止reward hacking。
- **效率边界：** [SPGSR](papers/arxiv-2611.34418.md)披露全GPU pipeline，[SPIRE](papers/arxiv-2611.34828.md)披露MAC/时延；两者均不能外推为手机功耗或端到端部署。

**2026-12-02 T05：学习进展驱动数据合成。** [Dark-Zero](papers/arxiv-2611.41583.md) 固定物理退化算子池、动态学习顺序与强度；同DarkIR三seed LOL 22.84 vs uniform21.76、冻结策略22.05dB，训练同对收益≠真实域泛化，PPO必要性未证。与RawMoment的数据物理真实性路线互补。见[数据合成专题](surveys/imaging-training-data-synthesis.md)。历史补录 [AnyStitch](papers/arxiv-2611.37898.md)（非新通知）：2025生成拼接与PIS3R已有前序，GT几何消融13.71→20.72→21.39dB，HPRoPE净增量仅+0.67，2K约5min、动态仍错。见[多参考专题](surveys/multi-reference-executable-scene-control.md)。



#### 2026-12-04｜T01/T03/T04/T06：测量约束、开放集安全与连接误差

- [CodedHDR](papers/arxiv-2612.00855.md)（GO-E）把双曝光SME RAW、噪声/饱和likelihood与冻结扩散先验组合；真实IMX378数据可跑，但4090仍需24秒至4分钟/帧。技术决策是优先设计测量，再压缩求解器。
- [JDD-PRO](papers/arxiv-2612.01004.md)（Update/GO-E）把JDD从固定去噪点改为亮度噪声保留、色度噪声压制的连续控制；本周新增公开代码/数据，不重标为新研究。端侧sensor-to-display成本和自动ω仍缺。
- [Manufactured Matches](papers/arxiv-2612.01644.md)（GO-E/Counter-evidence）证明参考引导修复会在开放集识别制造候选身份；恢复前端必须用陌生人FPIR验收，多帧真实观测与单图生成细节分开。
- [PercepT](papers/arxiv-2612.03111.md)（PROBE）把IQA定义成目标模型在物理capture shift下的可识别性；早期特征有门控信号；12-06经原文提取文本复核，前10% blocks在自然场景比例下选择72.29% vs MSP 71.12%，评分延迟不等于完整系统成本。RAW/ISP、跨任务与端侧收益尚未证。见[Capture C5](surveys/task-conditioned-capture-selection.md)及[IQA Q5/H1/H2](surveys/artifact-grounded-reward-and-verification.md)；历史补核非新作。
- [CALICO](papers/arxiv-2612.03945.md)（GO-E/Bridge）校准异构世界模型连接残差，解释搜索为何放大局部小误差；对影像Agent是可迁移机制，不是直接相机证据。
- [ScaleSR](papers/arxiv-2612.01466.md)既有正文与专题已于12-03建立，本轮仅补registry与周快照，不重复正文。

周度入口：[Recent_Papers_2026-12-04.md](Recent_Papers_2026-12-04.md)。

## 2026-12-11 weekly delta

- **T01 / ISP control** — [SAKI](papers/arxiv-2612.09671.md): zero-reference quality prior drives interpretable renderer parameters; cross-domain evidence is promising, but differentiability and IQA bias remain hard boundaries.
- **T01 / 3A & color** — [Beyond Achromatic Pixels](papers/arxiv-2612.14336.md): cross-camera AWB failure is concentrated in chromatic-surface evidence; camera augmentation plus progressive white balancing is a testable countermeasure.
- **T05 / HDR evaluation** — [HDRVQD](papers/arxiv-2612.07663.md): VQA coverage expands from distribution artifacts to acquisition log/format and SDR-to-HDR reconstruction.
- **T03 + T04 / factual restoration** — [HalluciText](papers/arxiv-2612.12446.md): text fidelity needs OCR-level evaluation because perceptual IQA can accept sharp but wrong glyphs.
- **T06 / tool-using retouch agents** — [SpyCraft](papers/arxiv-2612.11545.md): trajectory-informed asymmetric self-play attacks shared under-editing failures.
- **T03 / compound restoration** — [Mapping Conflicts](papers/arxiv-2612.14707.md): explicit structure and illumination conditioning separates noise/blur and multi-target brightness conflicts.
- **T06 / edit-aware reconstruction** — [ReCAST](papers/arxiv-2612.14085.md): sequential resampling exposes the model to history drift while anchoring it to the original image.
- **T03 / controllability** — [CLEMENS](papers/arxiv-2612.12441.md): selective degradation removal and continuous strength control replace the single clean-target assumption.

See [weekly snapshot](Recent_Papers_2026-12-11.md).


### 2026-12-23｜Topic Update
- T04/T06/T05： [Agentic Verification](papers/arxiv-2612.32764.md) GO-E，先定义合同再执行专项测量；工具贡献大于复杂合同，过滤precision≠候选选择收益。[IQA Map](surveys/artifact-grounded-reward-and-verification.md) Q3/H1/H2。
- T06/T04：[AutoRef v2](papers/arxiv-2609.35530.md) material update：跨评价器综合分数改善，人物/审美未证增量；[多参考控制](surveys/multi-reference-executable-scene-control.md)。
- T03/T01/T02/T05/X01：[LiveMoRe](papers/arxiv-2612.35101.md) GO-E，真实多录制参考与局部几何/光度分离；[Live主专题](https://github.com/baolinv0/CameraPaper/blob/main/trend_analysis/Reframe_3D_Live_Research_2026-09-20.md)，[Capture Map](surveys/task-conditioned-capture-selection.md) C4/CH1交叉；最接近封面GT不等于任意时刻真值。
- [发现与回执](archive/PAPER_WATCH_2026-12-23_daily.md)；均未独立复现；不推进全局覆盖水位。
