# 显示与观看条件下的画质：从测量空间到观看者可见失真
版本 v0.2｜2026-12-06（HDR历史调研补齐）｜主 T04；连接 T02、X01、Display
目录：[长期问题](#长期问题) · [竞争路线](#竞争路线) · [2026实质扩展](#2026实质扩展) · [完整方案](#完整方案) · [判断与缺口](#判断与缺口) · [References](#references)

## 长期问题
同样的像素/压缩码流，在不同的亮度、显示器、观看距离和环境光下会产生不同的可感知失真；固定 SDR pixel-domain PSNR/LPIPS 不必预测该变化。**物理保真不随观察环境改变，失真可见度会改变**。

## 竞争路线
| 路线 | 输入/观测条件 | 评价机制 | 成立与失败条件 |
|---|---|---|---|
| 传统 FR-IQA/VQA PSNR/SSIM/LPIPS | 参考与失真视频 | 像素或 learned features 对比 | 未编码观看条件 |
| 视距感知 CSF/HDR-VDP / ColorVideoVDP | HDR 亮度与观看几何 | CSF/视觉阈值 | 标定、视距和亮度信任度；不同失真类型 |
| HDR 编码 + 可视距离的经验模型 (Hammou et al. MMSP 2023; QoMEX 2024) | HDR 视频、压缩伪影、不同观看条件 | 主观排序、CSF / PPS | 2024 已发布 HDR-VDC 与两距离/亮度人评 |
| **2026 Journal Extension** (arxiv 2611.20226) | 同一 HDR-VDC 数据，35 个 VQA/IQA | 显示 model → PU21 → PPS 适配，跨条件分离分析 | 两距离/亮度，一种 OLED、AV1 和 Lanczos；仅流媒体伪影 |
| 真实手机画质感知（待补） | 手持距离/环境亮度/周边光 | 多条件主观测试 | 不能由大屏暗室结果直接外推手机 |

## 2026实质扩展
[论文卡](../papers/arxiv-2611.20226.md)｜**Update**：2024 年已由 [QoMEX 2024](https://ieeexplore.ieee.org/document/10598289) 公开同一数据集/主结果，2026-11-15 arXiv v1 新增 35 metrics、显示模型适配/统计分析与 failures。**新在评价机制横向验证，不在新建数据集。**
- 12 4K + 4 FHD 源，AV1+Lanczos，共 132 distortion videos；视距 1.1m/2.2m=60/120ppd，内容均值 51/5.6 cd/m²；两 LG OLED 与暗室条件。
- 统一指标适配链：已标定 display response → photometric domain/PU21 → perspective projection scaling (PPS) → FR-VQA score；一些 VMAF/HaarPSI/ColorVideoVDP 表现好，PSNR/SSIM/LPIPS 在该 4K HDR 失真任务差。
- 作者报告视距变化为中等 effect size eta²=0.101，亮度更小 eta²=0.015；不能把 8× 平均亮度缩小误读成 peak HDR capability 8×降低（峰值 700/600cd/m²）。
- 与作者 2024 QoMEX 的关联属于**作者明确自述的扩展**；与其他显示感知评价路线是竞争/互补，不把年份排序当直接继承。

## HDR / Tone Mapping 的四类评价接口

本轮重新阅读下列原论文方法、实验或实现选节；不重写HDR-VDC既有2026扩展的历史记录。其旧段中的具体显示亮度数字保留原核验日期，本轮未重新完成2024项目与2026论文的逐配置比对，使用前以对应协议为准。

| 路线 | 在线信息 | 离线监督/审计真值 | 机制与输出 | 强基线与失败边界 |
|---|---|---|---|---|
| [ColorVideoVDP](../papers/arxiv-2401.11485.md) | FR HDR/SDR视频、显示光度/几何与观看距离 | 心理物理数据、JOD质量差异 | 亮色时空CSF与masking；JOD/失真图/distogram | 与HDR-VDP及通用FR比较；依赖标定，不判断无参考高光真实性 |
| [HDRQA](../papers/arxiv-2310.12877.md) | FR HDR pair | 原LDR指标、HDR数据与人评验证 | inverse-display与曝光切片复用LDR评价，可补偿亮度偏移 | §6不涵盖暗显示器低亮度敏感度；对齐后的分数不是绝对radiance准确 |
| [Adapting Quality Metrics to Tone Mapping](../papers/doi-10.1145-3799902.3811107.md) | HDR reference、SDR test及各自display model | 五个TM评价集的参考再现判断 | 光度域统一感知编码；ColorVideoVDP-tm改变绝对亮度敏感性 | 与TM专用/通用指标比较；适合参考再现，不等于无GT审美 |
| [HDR-VLM](../papers/official-cvpr2026-hdr-vlm.md)、[HDR-Q](../papers/arxiv-2603.00938.md) | NR HDR视频 | 前者为调色偏好/JOD；后者为UGC MOS及HDR/SDR对比约束 | HDR域适配VLM / HDR-aware质量学习；scalar质量/偏好 | BrightRate等轻量基线仍必要；偏好标签不是radiance GT，未验证候选控制收益 |

**判断更新：** 从“为HDR选择一个分数”改为先选择评价合同。物理正确性、显示条件下的失真可见度和调色偏好并行；HDR-VLM在创作调色数据优于某些FR指标，不足以否定FR在可信参考失真检测中的用途。HDR-Q/CHUG/BrightRate有作者与数据路线延续，不累计成多团队共识。主实验结果是作者证据，尚非独立复现。

**系统接口：** 离线先定义参考、光度/显示条件与人评问题，按源内容划分训练/测试并留出设备；在线只提供模型实际可见信息。未知参考的生成HDR不能使用“FR准确”作为验收承诺。用于候选选择时还需固定候选池、预算和独立标签，单独测可选择性与regret；不从相关系数推导最优选择收益。见[IQA Map](artifact-grounded-reward-and-verification.md)与[HDR全局地图](../HDR/HDR_Papers_and_IQA.md#truth-and-evaluation)。

## 感知指标参与程序研发：PercepTune（2026-12-29 历史补核）

| 竞争路线 | 在线/离线接口 | 成立条件与反例 |
|---|---|---|
| 固定 CVVDP + 传统参数扫描 | 参考渲染、显示/观看参数、实际设备时延；固定指标 | 目标失真与原校准数据相符；Quake 2 RTX 显示器视频中重新校准未见显著人评增益 |
| LLM 结构 + 独立 HPO | 程序结构/声明参数、真实性能反馈 | [LLaMEA-HPO](https://arxiv.org/abs/2410.16309) 已分离结构与参数；并非 PercepTune 首创 |
| [PercepTune](../papers/arxiv-2612.40376.md) | FR 参考渲染、亮色时空/偏心度误差；离线 1000 对偏好拟合 11 参数 JOD、EHVI 筛选实际运行 | 适配指标与设备上的程序搜索共同改变前沿；Godot/3DGS VR 人评支持，传统显示器案例无显著增益；不能外推 NR、手机 ISP 或跨设备 |

作者 §6.3 的 full vs No-Human 人类选择率分别为 Godot 82%、3DGS 68%、Quake 2 RTX 51%（N=8）；后者无显著差异。§6.2 固定 CVVDP 时相同 LLM 花费的若干区间也有搜索优势，最终较高预算黑盒结果却未发现显著差异。因而应分开评估 **搜索效率** 与 **评价适配收益**，不能把两者都归因于 Agent。参考是完整渲染程序输出而非物理场景 GT。人评参与者少、重复场景及比较；跨内容和设备独立验收仍需补齐。

**系统接口增量：** 原有显示感知评价链保留。在需要代码/渲染优化时，离线增加（seed/参考/设备/预算 → 结构与参数候选 → 真机计时/FR 测量 → Pareto → 人评独立审计），仅在固定指标不足时拟合应用评价器；线上仍执行选定的程序，不需要评价 Agent 或高质参考逐帧在线运行。验收需固定候选池评估可选择性、固定预算评估可发现性、保留原程序评估可达性及回退；另记人力、LLM 和真机成本。直接相关显示前序 ColorVideoVDP 有共享作者；与 AutoIR 是分析性共同抽象（离线研发控制），非继承。当前无 ISP/TM 改动依据。详细数值与证据限制见 canonical 卡，非新通知。

## 完整方案
**离线：** 标定真实显示 photometry + 观看距离 → 多内容多码率/尺寸 → 主观配对 JOD → 对比物理观看条件模型与感知映射指标 → 跨设备与明亮环境验证。
**在线：** 参考视频 + 压缩/重采样输出 + display setting/估计视距 → 显示 model + PU21 + PPS 或原生 CSF-VQA → 输出条件相关质量分 → （可选）编码码率/分辨率选择。这是设计接口，不是论文已经验证的真实移动产品。
**Agent：** 一般情况下无关，不因属于 IQA 自动添加 Agent Judge。

## 判断与缺口
旧判断：固定观看条件指标可用于 HDR 压缩质量比较。新研究支持**指标必须对部署观看条件校准**，但原 2024 论文已证明部分现象，2026 提供横向可适配性证据。**GO-E（2026 material update）**。
最强未证实接口：用户实际视距测量、环境光、移动端动态高光、肤色/全局 Tone Mapping 失真非作者测试范围。当前 ISP/TM 方案无需改动。
记忆锚点：**物理上的压缩误差不变，距离与亮度改变的是观察者能看见多少。**

## References
- [2026 扩展全文](https://arxiv.org/abs/2611.20226v1)
- [2024 QoMEX 原始工作](https://ieeexplore.ieee.org/document/10598289)
- [HDR-VDC 项目/数据](https://www.cl.cam.ac.uk/research/rainbow/projects/hdr-vdc/)
- [HDR-VDC 代码](https://github.com/gfxdisp/HDR-VDC)


### 2026-12-06 历史补齐与来源

- ColorVideoVDP：https://arxiv.org/abs/2401.11485 （Fig1/§5/Table2、官方实现）。
- HDRQA：https://arxiv.org/abs/2310.12877 （2023首传、CVPR2024；§§3–6）。
- TM metric：https://kenchen10.github.io/projects/tmometric/index.html （原文§§3–5和官方代码）。
- HDR-VLM：CVPR2026原文§§3–6，见canonical卡。
- Beyond8Bits：https://arxiv.org/abs/2603.00938 （§§5–6）。
- 事件：backfill/Boundary refinement；没有把旧论文包装为本轮新公开。
