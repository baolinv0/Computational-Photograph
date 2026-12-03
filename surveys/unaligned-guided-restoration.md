# 非配准跨模态导引恢复：外部观测何时真正补充信息？

版本 v0.1｜2026-11-06｜主主题 T01，次主题 T03/X01

目录：[问题边界](#问题边界) · [路线与前序](#路线与前序) · [可比较证据](#可比较证据) · [系统与判断](#系统与判断) · [积压与来源](#积压与来源)

## 问题边界

目标是利用**真实新增观测**（NIR、第二相机视角或另一谱段）支持严重低照 RGB 的纹理恢复；非目标是仅靠一张 RGB 幻觉出丢失的光子、或只预测 AWB/CCM。跨设备光谱不同、空间不对齐与严重噪声三个因素必须分别测试：新增硬件能提供哪些结构信息，与跨视差假匹配会伤害什么？

**记忆锚点**：第二张图像不是自动增益；只有能对应同一物体可见内容的引导才是新增有效信息。

## 路线与前序

| 竞争路线 | 观测与控制变量 | 在线机制 | 离线监督 | 适用/失败条件 |
|---|---|---|---|---|
| 单输入判别恢复 | noisy RGB；无辅助测量 | NAFNet/Restormer 单路去噪 | paired RGB HQ/LQ | 有效稳健基线；严重低光细节缺观测 |
| 对齐跨模态融合 | RGB+NIR，同视野近配准 | 对应特征/滤波、融合 | 配对 RGB/NIR；标准/物理标定 | 低视差可用；双谱纹理不同易错配 |
| 预先配准后去噪 | 几何配准参数，fixed guide | align→denoise | 参考对齐 GT 或一致性 | noisy RGB 使配准本身不稳，遮挡失效 |
| **联合对齐+迭代恢复** | noisy RGB 与未对齐 NIR | 随 1–2 stage flow 去噪，同时更新 sparse correspondence | 合成 Poisson-Gaussian RGB noise + 双路真实配对 | [UGD-FM](../papers/arxiv-2611.06422.md)；大视差/遮挡仍差 |
| 硬件低照采集强化 | 多帧/更长曝光/增益、NIR 辅助 | 改变曝光/SNR，而非只做后处理 | RAW radiometry/paired benchmark | 动态场景 motion，热与能耗是采集端成本 |

前序锚点：NAID、SANet、CUNet/DVN/RFFNet（按 UGD-FM 原文 Related Work 核对定位；其各自完整原文仍待补）；[CHROMA-MILL](../papers/arxiv-2611.04092.md) 是低照颜色与照明监督的**互补问题**，不代表本路线直接前作。

## 2026-11-19｜真实双摄 RGB–HSI 与错配可靠性：TANGO / DUET

**新证据**：[TANGO / DUET（2026-11-17 arXiv v1，GO-E）](../papers/arxiv-2611.22699.md) 不只是把两种模拟对齐图像拿来训练。作者使用真实 Sony α6100 RGB 与 Specim IQ HSI 组成 **403 个双物理相机场景**，原 HSI 204 bands 中选择 400–700nm 的 31 bands；RGB 与 HSI 机心分离约 15cm，粗 FOV 对齐后仍有真实视差/遮挡。训练使用 327/36/40 scene train/val/test，白卡反射率标定。**重要边界：高分辨率 HSI 真实拍摄，低分辨率 HSI 输入是从真实 HR HSI 合成 Gaussian downsample**，因此不是完全真实的双低/高谱传感器 LR/HR 对照。

| 方案与前序 | 输入/监督与控制 | 在线步骤与收益来源 | 核验边界 |
|---|---|---|---|
| 单 HSI-SR | LR-HSI → HR-HSI GT | 无跨谱引导 | 强简单基线 |
| 既有 simulated aligned RGB-guided HSI | LR-HSI + 合成同视角 RGB | 直接融合或轻量对应 | 无跨设备真实遮挡 |
| **TANGO (DUET)** | 真实高分辨率 HSI + 真实异机 RGB；合成 LR-HSI | global RAFT registration → residual local alignment → occlusion confidence gate → HR-HSI | 优势不能都归因 gate；真实 LR-HSI 与 RGB 双相机连续视频部署未测 |
| UGD-FM | noisy RGB + 另一谱段 NIR 实测 | sparse correspondence + stage-wise flow denoise | 恢复目标、谱段与额外硬件不同；**共同抽象，非继承** |

DUET x8 作者报告 PSNR 38.116 vs strongest comparator 36.403 dB（约 +1.71dB）；整体宣称最高 +2.29dB 只对应特定 scale。其 global registration 和 flow 调整已贡献大部分提升，local alignment/gate 的净增量更小；需固定同源训练、骨干、FLOPs 和同传感器输入，按 occlusion/parallax 分层评估。数据/代码 URL 在此次检查时尚未访问成功，暂不可称实际公开发布。

**旧→新→不变**：已有 RGB/NIR 非配准引导方法 → 出现真实双相机 HSI/RGB 的匹配与错配 benchmark；**不变**：新增有效传感观测与跨视角错配的价值必须分开测，几何失败会传播虚假纹理，非手机 ISP 落地。离线高质 HSI+RGB/场景标定→合成 LR HSI+训练；在线 HSI+RGB→对齐/置信→谱恢复；无 Agent 必需。行动 GO-E 基准方向，当前单相机方案保持，最小对照 global-only/global+local/+gate，并检查高视差失败区域。


## 2026-11-25｜双置信与区域动作：RMGNet / UWOT（Supporting evidence + Boundary refinement）

[新证据 RMGNet](../papers/arxiv-2611.30114.md)（v1 11-23，首覆盖11-25，GO-E）把几何可信和目标模态自身证据可用性分开。历史 RT-X Net 已做 RGB-T cross-attention（ICIP2025，[官方摘要](https://ieeexplore.ieee.org/abstract/document/11084466)）；与 UGD-FM、TANGO 是共同抽象，不是直接继承。

| 路线 | 额外观测/目标 | 主要控制 | 边界 |
|---|---|---|---|
| RT-X Net | RGB/T→增强RGB | cross-attention | 既有热引导 |
| TANGO | RGB/HSI→HR HSI | 几何置信与遮挡 | LR HSI 模拟 |
| RMGNet | 夜间或合成低光RGB/T→正常照明RGB | 空间对齐置信+可见证据可用性→保细节/relight/热补偿 | 5000 triplets 混合真实和合成；日夜参考不是真实夜景radiance |

UWOT Table2 ICLRNet24.31→直接四通道25.16→完整25.38dB；额外观测解释大部分增益。Table4 双先验/对齐/区域动作全开25.38 vs 仅对齐+路由24.89；Table5 最强双动作24.98。另一个重新训练的合成 DroneVehicle 测试只比 RT-X +0.10dB。SAM3 一致性是日间 pseudo-label，非人工GT。2.93M/30.89 GFLOPs 非无人机端到端时延。

判断更新：从对齐后融合扩展为“**正确对应且值得用**”的双条件路由；不变的是热信息不能推导可见色彩，日夜参考、视差、训练自由度是混杂变量。离线按实采/合成分别构建参考与噪声数据，训练双置信和三个候选；在线RGB/T→预清理→局部匹配及可见证据估计→空间混合→RGB；无Agent。固定两路输入与计算量，比较 RGB-only、concat、置信门控，按真实/合成与遮挡分层。未核验数据下载、实采比例、scene split，保留为 backlog；单传感器方案不改。

## 2026-12-03｜几何教师只在训练期使用：同场景RGB多视图恢复

[CoRest](../papers/arxiv-2612.02445.md)（GO-E，T03主/T01,T06,X01；Bridge + Boundary refinement；12-01 v1、12-02公告）使额外真实观测的问题延伸至同场景RGB。与跨谱错配共享对应可靠性，但不是同一光谱/任务。前序以原始摘要核验：2025 [SIR-Diff](https://arxiv.org/abs/2503.14463) 联合多视图扩散；2026 [GARD](https://arxiv.org/abs/2605.26230) 在3D重建几何特征域去噪；[CompMVR](https://arxiv.org/abs/2610.32800) 面向压缩破坏跨视图几何。前二是作者直接实验基线，不是方法继承；后者为独立竞争线索。

| 竞争路线 | 信息/执行位置 | 新边界 |
|---|---|---|
| 单图恢复 | LQ+先验→HR | 无其他观测；不能凭空得事实 |
| SIR-Diff / CompMVR | 多视图共同去噪 | 依赖输入组与几何一致性 |
| GARD | 3D重建特征域去噪→几何/RGB | 几何特征直接进入执行 |
| CoRest | 训练期VGGT检索真实参考特征→适配Wan/VACE；在线OmniGlue选四参考、无VGGT | 仍需外部匹配和退化视图标识；生成参考并非物理观测 |

**证据与判断**：DL3DV 50%合成模糊视图，GARD→CoRest LPIPS .486→.369（Table1），但组策略不同。Table4 attention+FFN→几何训练 PSNR18.87→19.04，LPIPS .373→.369；推理加VGGT几乎无益。Table6/10 同checkpoint wrong-scene/random/matched without reuse/full LPIPS .565/.429/.367/.369，复用PSNR18.93→19.04却LPIPS略差。相对参考相关性，生成历史复用并非稳定主收益。OmniGlue计数不是几何inliers，且该matcher负责选参考。**旧→新**：对齐与置信通常在线实施→部分几何能力可转移到训练期。**不变**：参考真实性/可见性与错误传播须分开；真实跨相机、运动、完整成本未证。
**系统回忆**：目标为同视角恢复；离线同场景配对与合成退化→VGGT教师对应→feature/flow loss适配；在线LQ+其他RGB观测→匹配排序→恢复→可选历史写回；Agent仅可选可信度/拒绝管理（设计假设）。保留真实参考池与生成候选池分别标注。最小实验同参考数、模型和预算，比较几何教师与无教师、真实参考only与生成复用，检查局部GT及独立inliers；现有单图或双摄方案不替换。原文 https://arxiv.org/html/2612.02445v1 。

## 可比较证据

**2026-11-04 新证据 UGD-FM**：其 FANVID/RGB-NIR Scene/MS2 测试包含单图、guided 和 diffusion/flow 的作者对照。其 FANVID Table 6 观察为：直接回归 30.27、标准 FM 2 step 30.34、stage-focused 30.42、加 inference-consistent states 30.58 dB；另外从 window guidance 30.03 到 sparse propagation 30.58。由此不能将全部增益归结为“用了 flow”；引导聚合和训练时刻匹配均有贡献。

其 1–2 steps 是网络求解步数，不等于双相机采集、ISP 预处理、配准和端到端手机时延。作者局限明确为 3D parallax/occlusion 和联合恢复成本；未独立复现或做真实手机双摄外场。

**最强替代解释**：PSNR 提升可能来自 NIR 额外观测、骨干容量、稀疏匹配结构或 flow-stage 设计，须在同输入/同网络大小下拆解。消融已经部分区分 sparse/flow，但尚非等手机成本的综合实验。

## 系统与判断

**在线**：可选 RGB-only fallback ← [RGB / NIR capture + 同步/外参] → photometric + geometric evidence → conservative correspondence confidence → sparse NIR fusion + stage-wise denoising → preserve region and color checks → RGB render。若遮挡/错误匹配，应退回 RGB-only，不应强行将 NIR 纹理覆盖到 RGB。

**离线**：记录双目光谱/几何、真实和合成噪声 → clean RGB GT/可信局部 GT → 训练单图与 guided 等预算版本 → 视差/遮挡/运动/光照分层评价 → 真机全链成本。**Agent 层**：默认不必有 VLM 或 Agent；仅可选确定性观测质量判断与 fallback routing；现有论文未证明这一步。

**旧→新判断**：传统 NIR guided 关注有对应区域的特征融合；UGD-FM 给出“恢复中提高对应关系可用性”的实验证据和少步机制。**不变**：无第二真实观测的信息极限、错配风险和硬件成本都存在。**决策 GO-E**：在真实可用 NIR/第二谱段才纳入候选；单传感器训练不改。

## 积压与来源

待独立核验 NAID/SANet 等真实成像和外参协议；UGD-FM appendix 的真实噪声与 3D 视差统计；手机 Sensor/RGB-NIR ISP 的端到端电耗和逐区域误匹配率。本轮精读核验范围限定 UGD-FM 原文 selected sections，不称该分支历史已穷尽。

- [UGD-FM 2026 原文](https://arxiv.org/html/2611.06422v1)
- [UGD-FM card](../papers/arxiv-2611.06422.md)
- [低光/照明/颜色互补 survey](low-light-raw-awb-illumination.md)

## 2026-12-02｜顺序多长焦参照的全视野 SR：参考收益而非几何置信
[Dual-Camera Multi-Reference Smartphone Super-Resolution](../papers/arxiv-2611.41664.md)（GO-E，Bridge + Engineering maturity）主 T01/次 T03/T05/X01。与跨谱辅助恢复共享“额外观测可用性”问题，但不同于 NIR 的光谱差和同步双摄的固定视野：顺序长焦扫描增加真实空间覆盖，同时增加场景变化。

| 竞争路线 | 输入与目标 | 控制 | 证据/边界 |
|---|---|---|---|
| 单图 SISR | 广角，输出同画面更高分辨率 | 生成先验 | 无新增测量；不能宣称真实细节 |
| KeDuSR（2023/24） | 同步广角+长焦 | 固定重叠区对齐与 kernel-free matching | 原始摘要已核；相邻非重叠区不增加直接观测 |
| 多图传统拼接 | 多长焦图 | warp+blend | 缺稳定全局广角锚点，视差/运动/色彩差异 |
| 2026多参考 RefSR | 广角 anchor+顺序长焦扫描 | 局部 retrieval、参考收益 mask、HYPIR 仅补缺、像素回填 | Table1 同步×2 CameraFusion-Real 28.21 vs KeDuSR27.53dB；完整300MP多视角没有配对定量；约850s消费GPU，非手机实时 |

**判断更新**：从“是否对得上”扩展到“参考是否使目标真实变好”。训练时同一网络有/无参考的 LPIPS 改善构造 mask（非纯几何置信），推理时不需 GT；已有可靠细节绕开生成 VAE，避免再次损坏。在线：采集扫描→匹配→RefSR及mask→生成补缺→像素blend；离线：配对数据+两路对照形成监督；无Agent必要。强简单基线是同参考数/同扫描的配准融合和无mask全图refinement。运动遮挡、anchor欠曝/饱和与扫描成本仍是瓶颈。新工作并非已有跨谱方案直接继承。KeDuSR 原摘要：https://arxiv.org/abs/2312.17050；新原文 https://arxiv.org/html/2611.41664v1 。仍需独立多视角实测及公平算力实验。
