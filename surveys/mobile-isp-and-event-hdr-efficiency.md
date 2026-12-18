# 端侧 ISP 与 Event-HDR：采集接口和硬件成本如何改变方案？

版本 v0.3｜2026-12-06｜X01/T01/T03

目录：[一分钟回忆](#一分钟回忆) · [竞争方案](#竞争方案) · [观测与成本](#观测合同与完整成本2026-12-06-历史补齐) · [方案回忆](#方案回忆) · [判断](#判断) · [References](#references)

## 一分钟回忆

**先区分输入与执行合同**：现有 RAW→RGB 网络能否部署到真手机 GPU；多曝光手机采集能否用受约束的轻量融合保留真实观测；LDR+事件或其他传感器能否提供更密集的 HDR 信息。它们不能按单项 PSNR 比出统一赢家，因为观测、监督和成本不同。HDR跨路线主图复用 [HDR Papers and IQA](../HDR/HDR_Papers_and_IQA.md)，本页维护采集接口与完整执行成本。


### 2026-11-18｜移动端 DiT 推理必须按“算子—denoising—完整产品链”三层验收

[dit.xpu](../papers/arxiv-2611.19261.md)（PKU 等，2026-11-14 v1；**X01 Engineering maturity / GO-E**）探索静态 tile halo sparse attention+periodic dense anchor residual correction，以及 NPU+GPU 异构并发/共享 buffer，将不规则稀疏计算转成 SoC 可执行数据流。

| 成本口径 | 作者能支持什么 | **不能**推出什么 |
|---|---|---|
| attention kernel | 最快相对替代 kernel 报 11.5× | 全网络/手机拍照 11.5× |
| DiT **end-to-end denoising** | 五种 DiT、两款 Snapdragon 机型，对 Hexagon NPU backend 最高 1.56× | VAE decoding、RAW/ISP、保存/显示、长期功耗同幅提升 |
| 手机成像真实闭环 | 无独立真机场景/长时 ISP 管线测试 | 不能由桌面 GPU FLOPs 推断热稳态 |

此前已有 Edge NPU Benchmark 的 common-I/O 与 vendor-native E2E 差异，是相同部署抽象要求的独立支持；新文提供具体异构优化工程案例，并不直接验证摄像头 ISP。数据流与 kernel 适配为可用的工程机制，**不改变现有传统 ISP 执行链**；条件满足的 DiT 编辑/生成部署可列入设计选项。待测功耗、VAE、反复调用的长期温升和实际手机画质。


## 2026-11-25｜训练期频域重参数化，不增加在线算子

[DSRC](../papers/arxiv-2611.28736.md)（v1 11-21，首覆盖11-25，X01/T03/T01，GO-E / Engineering maturity + Boundary refinement）与 MobileIE ICCV2025 已有重参数化直接相关。[MobileIE 官方摘要](https://openaccess.thecvf.com/content/ICCV2025/html/Yan_MobileIE_An_Extremely_Lightweight_and_Effective_ConvNet_for_Real-Time_Image_ICCV_2025_paper.html)；DSRC 原文引用并以其为骨干。不同于推理时动态卷积/专家，DSRC 训练时学习 kernel 频带及高低通增益与线性残差，部署前合并为静态卷积，不增加 FFT 或分支。

| 路线 | 训练和部署控制 | 成本与证据 |
|---|---|---|
| MobileIE / CSSC | 重参数化、部署普通卷积 | 强同部署成本基线 |
| DSRC | 频域 kernel 参数化+线性支路→固定卷积 | LOL MobileIE23.01→23.74 dB；CSSC23.29；作者 RTX3090 latency同为1.82，4.05K/0.92G |
| DyConv / FreqFusion | 输入自适应或频域特征处理 | 同骨干23.31/23.72 dB，但增加部署复杂度 |
| NPU编译/异构优化 | 同模型映射到硬件 | 不同优化层，不能把模型提升当硬件实测 |

更新判断：固定部署拓扑仍有训练参数化优化空间，非运行时适应；12个作者 backbone-task 正PSNR，但 Set5仅0.03–0.17dB，缺多seed、等训练自由度普通rep及真实移动SoC量化后的证据。离线paired GT→训练频域gain/线性支路→融合+数值等价测试→真机profile；在线固定普通Conv→RGB，Agent非必需。保留现有ISP，最小判别实验固定训练数据/预算/部署拓扑，对比 vanilla、等自由度线性rep、CSSC、DSRC；记录训练额外开销/真机时延和热功耗。没有证据证明 RAW/TM 或跨设备迁移。

### 2026-12-10｜DreamLite2：多参考数目与手机端实际执行成本

[DreamLite2](../papers/arxiv-2612.12225.md)（ByteDance/NJU/UCL；X01主、T02/T06/T03次，GO-E / Engineering maturity + Boundary refinement）补足dit.xpu的denoising口径和Edge NPU基准之外的**实际多参考编辑链**。前作DreamLite为单参考；SnapGen/SnapGen++为T2I；本作4步、0.39B DiT + Qwen3.5-0.8B text + 2.68M TAEF2。离线多任务预训/SFT→分别OPD和reward训练生成/编辑专家→多teacher OPD合并→20→4步蒸馏+DMD2。在线文本/参考编码→32x空间token压缩、混合attention、来源RoPE→4步→解码/内存PNG。

| 1024², 四步 | T2I | 1 ref | 2 refs | 3 refs | 4 refs |
|---|---:|---:|---:|---:|---:|
| iPhone17 Pro E2E s | 1.926 | 2.782 | 3.685 | 4.771 | 5.333 |
| Xiaomi15 Pro E2E s | 2.069 | 6.866 | 10.659 | 31.695 | 44.975 |

Table6作者实机；不含模型加载、编译、warmup、写盘；memory口径physical footprint/PSS不同。Xiaomi 4ref DiT43.048s，约占96%；不能据相同架构或参数量预测跨设备多参延迟。Table5 Apple M2相对全FP32同seed/prompt：DiT全FP16 nMAE12.95%，linear attention core保FP32→1.75%（时延1.964→2.416s），W8A8部署失败；不是人评或GT。长文字仍弱，非4K、RAW/ISP、持续热负载或独立产品验证。

旧判断：少步/高效算子需实际硬件和完整成本验证。新证据：参考数也是**部署控制变量**，跨平台成本曲线不同；不能只用T2I benchmark决定多参Agent预算。保持完整成本分层。固定质量目标逐个增参考，测边际成功率与延迟/热稳态/峰值；不据此改传统ISP或宣布消费产品已上市。多参考Agent接口见[主专题](multi-reference-executable-scene-control.md)，原论文 https://arxiv.org/abs/2612.12225v1 。

## 竞争方案

| 输入与任务 | 执行方式 | 测试关键 |
|---|---|---|
| 手机 Bayer RAW→目标 RGB | 轻量 Learned ISP / 传统 ISP / 显式参数化 TM | 真实 GPU 时延、质量、内存、设备与分辨率 |
| 通用 edge NPU（非手机 ISP） → 视觉任务输出 | [Edge NPU 三层基准](../papers/arxiv-2611.13563.md) | model-call 与 full E2E 的速度/精度/排名可能不同，不外推手机 |
| 手机多曝光 RAW 派生线性RGB → 单帧 HDR | [LuckyHDR](../papers/arxiv-2604.19976.md)：AE包围+位移/凸组合权重预测 | 真实手机单次merge实测；运动、采集等待、RAW预处理、TM另计 |
| 单次空间曝光编码 RAW → HDR | [CodedHDR](../papers/arxiv-2612.00855.md)：SME物理likelihood+冻结生成先验 | 测量多样性、空间欠采样、运动与桌面反演成本；真实视频无HDR GT |
| Event-only → HDR video | [EventHDR](../papers/arxiv-2409.17029.md)：时间对比度轨迹与循环特征 | 全局亮度/颜色漂移，缺绝对 anchor；数据采集fps不是推理fps |
| 多曝光 RGB + events → HDR | [Event-assisted 12-stop](../papers/arxiv-2412.14705.md)：跨曝光运动对齐与融合 | 多曝光提供强度、事件帮助运动；12stop是曝光跨度，长曝光模糊仍是边界 |
| 每帧 LDR + events → HDR | [HDRev-Diff](https://openaccess.thecvf.com/content/ICCV2025/html/Yang_Event-guided_HDR_Reconstruction_with_Diffusion_Priors_ICCV_2025_paper.html)：事件图像条件生成 | 不能与只给一个LDR anchor的协议直接排名 |
| **1 帧 LDR + events → N 帧 HDR** | [HIVE-Diff](../papers/arxiv-2611.03465.md) | 高时间率但生成先验不可观察性与成本 |
| **长曝光RGB + 短曝光高时率差分 CVS → 视频/去模糊/HDR** | [CoGenRec](../papers/arxiv-2611.07665.md)，稀疏时空指导+video diffusion+detail VAE | 多观测硬件、时间同步、真实遮挡和完整端到端开销 |
| 聚合 SPAD + events → 高时间率强度序列 | [Event Cameras Meet SPADs](../papers/arxiv-2404.11511.md)：光子强度anchor、事件变化、非线性去模糊与融合 | 异质传感标定、读出带宽、物理时间率与算法吞吐分别计量 |

## 新证据

**Mobile AI 2026 Learned Smartphone ISP Challenge（2026-11-03）**：用 Sony IMX586 Quad Bayer RAW→Fuji GFX100 reference，1920×2560，Snapdragon 8 Elite Gen 5 与 Dimensity 9500 的 Adreno/Mali GPU 实测；该报告对比算子选择、画质、实际推理时延。是移动 GPU 部署证据，不是完整拍摄管线持续功耗。

**HIVE-Diff（2026-11-02）**：单 LDR anchor + events 分解时间生成和 HDR 内容补偿。作者报告 512²、L40S、25 step 约 1.79 秒/帧；对比一些 feed-forward 基线 ~0.037 秒/帧，尚非实时。事件缺失的静态饱和区仍由先验补全而非观测。

## 2026-11-07｜新增 CVS 多模态重建（Bridge / Engineering maturity）

**旧判断**：多曝光HDR/event路线的改进通常必须区分物理新观测和算法先验。**新证据**：[CoGenRec](../papers/arxiv-2611.07665.md) 让CVS（稠密长曝光RGB endpoint + 高时间率稀疏短曝光差分）约束扩散视频；同一输入做deblur、插帧、HDR。其SportsSloMo-CVS作者对相同传感输入baseline的去模糊/插帧/HDR PSNR领先4.40/3.89/5.04dB；采用~1M训练clips与曝光增强。确定性仅extractor模型在作者IV-E可有高PSNR，扩散首先改善感知FID却令PSNR下降，再由细节VAE恢复结构保真，因此不能把完整提升全部归因diffusion。

**判断更新**：这里新增的是**有用的高速差分观测 + 统一重建机制**，而不是无新增测量的单幅逆Tone Mapping。与HIVE-Diff是传感互补输入的并行路线（综合推断），不是方法继承。**不变**：要在相同传感器测量/训练数据/运行时预算比较真实结果；CVS传感成本、极端遮挡和实时硬件部署没有完全证实。

**离线/在线**：CVS真实/模拟配对+曝光噪声标签→extractor / video diffusion / 细节VAE分段训练→真实硬件验证；在线长曝光RGB+短曝光差分→时空对齐/置信提取→conditioned diffusion→RGB序列。控制层是采集/曝光条件，不是Agent必需；任何HDR高光内容须分开标可观测与生成先验。

**行动**：保留GO-E的多模态sensor-aware HDR研究分支；不改变现有单RAW/单RGB手机TM方案。最小判别实验固定CVS输入和采集，比较deterministic extractor、+video diffusion、+细节VAE，并监测PSNR、时序与真实设备时延。


## 2026-11-13｜端侧模型调用与完整部署合同分离（历史地图补齐）

[Benchmarking Vendor-Guided Optimizations on Edge NPUs](../papers/arxiv-2611.13563.md)（Youngjin Jo 等；arXiv v1 2026-11-10）已在 2026-11-13 周报和 alphaXiv 收录，本次为 **missing_map_integration**，并非新论文。主主题 X01，次主题 T01；角色 deployment / evaluation；GO-E；Engineering maturity / Boundary refinement。

**一句技术命题：**固定统一输入输出的模型转换优化，与采用厂商原生输入、预后处理和运行时的完整部署优化，是两种不同的实验合同。

| 配置 | 改变哪一层 | 有效比较和风险 |
|---|---|---|
| Baseline | 标准转换、通用 host 处理 | 基线，不代表硬件上限 |
| VG-NPU | **保持 host I/O 和 pre/post 不变**，优化模型转换 | 较可控地归因 NPU-side 加速；不等于产品总时延 |
| VG-E2E | vendor-native I/O、pre/post、runtime、转换一起改变 | 测实际部署组合；不能把所有改善归因到 kernel |

作者测试 Hailo-8、Hailo-10H、DeepX DX-M1、Mobilint Regulus 四款 **edge NPU**，ResNet-50 / YOLOv5m / YOLOv8s-pose 三任务共 12 组。VG-NPU 在 10/12 组同时降低 runtime-call latency 并改善精度；VG-E2E 相比 VG-NPU 在全部 12 组降低 **system latency 10.4%–70.7%**，但只有 4/12 组相较 baseline 改善精度；设备排名可能改变。**这是原作者的 edge vision 测试，不是手机 SoC ISP 部署证据**。Regulus 的 host 不同，且没有统一功耗、热稳态、camera RAW/TM 或手机端 P95。

**历史竞争关系：**[Mobile AI 2026 Learned Smartphone ISP](../papers/arxiv-2611.05008.md) 报告在实际 Snapdragon/Dimensity GPU 的 RAW→RGB 任务；两者的**实验合同**互补，但模型、硬件和输入不同，不能直接形成快慢排名。HIVE-Diff 的 event+LDR 与 CoGenRec 的 CVS 改变的是物理观测，属于 T01 额外信息路线，不应与三层 edge-NPU 评测混为同一对照。

**判断更新：**过去“要看端到端实测而非 NFE/GFLOPs”仍成立；现在明确再拆两种真实部署结果：common-I/O 模型转换的能力与 vendor-native 整链的能力。两者需要一起报告画质/精度。不能将端侧执行器性能等同 sensor→display 成像流程的完整成本。

**系统回忆：**
- 在线：RAW 或图像数据 → 转换/数据搬运 → GPU/NPU 模型 → 色彩/影调后处理 → 输出；分层记录 runtime-call、system-level latency、峰值内存、最终画质及功耗/热。
- 离线：冻结设备/模型/数据与画质目标 → Baseline/VG-NPU/VG-E2E 三合同编译 → 端到端 profiling 和 P50/P95 → 质量–时延/能耗 Pareto；注意 CPU fallback。
- Agent 控制层：**无**，该研究不涉及 image agent 的动作选择。
- 行动：保留真实手机 GPU 的 Learned ISP 基线；在可用手机上对一条 RAW→RGB 子链做统一 I/O 与原生 E2E 的 matched 画质实验，不直接修改现有 ISP/TM 执行器。

**记忆锚点：**“NPU kernel 更快”不等于“完整拍照链更快”；系统加速可能伴随精度损失。

一手证据：[原文 §3–4](https://arxiv.org/html/2611.13563v1)。

## 观测合同与完整成本（2026-12-06 历史补齐）

本次是2024至今HDR专题回填与证据边界补齐，不是新论文通知。CodedHDR已于2026-12-04覆盖；HIVE-Diff/CoGenRec保留原事件和裁决。

### 受约束融合进入真实手机执行，但参数与全链路时延仍要分开

[LuckyHDR](../papers/arxiv-2604.19976.md)（Princeton/Adobe，2026-04-21 v1，TOG/SIGGRAPH2026，GO-E）只预测位移和非负归一化融合权重，输出为实际观测像素的凸组合。历史锚点是HDR+的观测融合与曝光包围；作者同时用HDRFlow/SAFNet等重训基线对照。真正的系统增量是可变帧数迭代、66K参数、覆盖曝光/噪声/运动的合成训练和手机执行。原文§4–5显示，强基线在同一训练数据上重训也消除许多伪影，因此收益不能全部归因新网络。

其输入已由DNG去马赛克、highlight recovery及CCM转为线性sRGB，不能等同直接Bayer处理。在线是AE参考→包围曝光→短至长对齐/融合→HDR→显示TM；离线是SI-HDR→采集仿真→shift/weight训练。没有Agent控制层。凸组合限制输出来源，但错误对应关系、上游显影与全曝光裁剪仍可导致不真实结果；原文§6限定持稳、近静态/小运动条件，大局部运动仍有ghosting。

**旧判断→新判断**：轻量模型若只有GFLOPs/桌面数字，不能推断手机可用→LuckyHDR补上真机单次merge证据→可列工程候选，但采集、RAW处理、TM、能耗与热稳态仍须完整profile。传统ISP/TM方案不因该论文自动替换。

### 同一行数字必须属于同一测量模式

| 论文/系统 | 这次重新核验的测量条件 | 支持的判断 | 尚不能推出 |
|---|---|---|---|
| LuckyHDR，原文§5.3 | iPhone17ProMax，合并2帧的一次迭代：512²/NPU 8.33ms；2048²/CPU+GPU 328ms | 两种分辨率/运行时的真实手机模型执行 | 全分辨率手机HDR实时；整burst采集、RAW和TM已计入 |
| LuckyHDR，Table1–2 | A6000，3输入、1888×1280为62ms；4096²为430ms，HDRFlow为424ms | 小参数模型与高分辨率可执行性 | 参数少50倍等于快50倍；桌面数字等于手机表现 |
| HIVE-Diff，Table5 | 512²，L40S，25 Euler，FP16，5×生成约1.79秒/输出帧 | 单anchor事件HDR生成的作者运行条件 | 事件高时间率等于网络实时；远离anchor不漂移 |
| CodedHDR，原文§4–5 | RTX4090，1920×1056约24秒/帧，3870²约4分钟/帧；真实27视频无HDR GT | 商用SME RAW的物理约束反演原型 | 实时手机部署；NR分数证实真实高光/光度 |
| Canon双时间门SPAD，Table1–2 | 119.5dB对应10bit聚合/20.54fps；1314.7fps属于另一4bit×2模式 | 实测芯片的不同读出折中 | 将最高DR、最高fps拼成一个共同运行点 |

Canon芯片§3.5的1053mW又属于饱和照明dual-recharge条件，不能当119.5dB模式整机功耗。详见[硬件卡](../papers/doi-10.3390-s25216563.md)。Event-SPAD融合降低读出需求的研究也不自动证明整机等比例节能。原有Mobile AI/edge-NPU数字为原有核验记录，本次未重新扩大其核验范围。

### 事件与编码路线：强度anchor、动态信息和生成补全分账

EventHDR的key-frame机制在事件网络内部，并没有给在线输入添加外部HDR参考；其共轴双高速相机是采集训练/审计GT的设备。Event-assisted 12-stop用多曝光RGB锚定强度；HIVE-Diff只给一个LDR anchor，原文§6承认静态饱和且无事件区域靠prior，以及远离anchor的色亮漂移。CoGenRec的CVS是长曝光RGB与稀疏多bit时空差分，不能当成同一种event传感器；其diffusion消融对保真与感知统计的分离仍成立。

CodedHDR的短曝光像素确实增加高光测量；饱和likelihood只给下界，双方都裁剪处仍靠prior。因而与single-LDR方法的优势首先包含观测条件变化，不能全部归功扩散。Dai等[GRR+光学随机化](../papers/arxiv-2506.22426.md)是其原文直接引用的2025前序，证明测量编码配简单TV也构成竞争路线；2026会议展示不改首次公开日期。

**行动与覆盖缺口**：保留同输入、同曝光预算的传统/确定性融合强基线；先确认存在可用像素，再测对齐与选择是否找到它，最后测完整成本。不可观测区域要另报，真实无GT视频保留局部证据等级。LuckyHDR变化ISO/大运动/全链路功耗，事件跨相机标定与长序列漂移，SME真实HDRGT与快速反演仍待核。只在真实瓶颈明确后测试对应模块，不把这些论文组合成已验证系统。

### 2026-12-09 增量：稀疏交替曝光 + 事件直接合成HDR视频
[EvECam](../papers/arxiv-2612.10375.md)（T01，GO-E，Bridge + Boundary refinement）用2个已知曝光RGB端点与中间事件直接生成HDR时序；区别于Event-assisted 12-stop的事件对齐、HIVE-Diff单LDR锚点、HDRFlow稠密交替曝光。作者引用相关路线，比较不等同方法继承。

| 观测/机制 | 证据（作者） | 边界 |
|---|---|---|
| 2/5 RGB帧EV−3/+2 + events | HdM-9/DML-10中间3帧 PSNR-mu 30.7/34.3 vs去events 27.9/30.8 | 合成事件、固定端点合同 |
| 同模型去多模态RoPE | 23.4/26.0；拟合尺度后Q*-PSNR差距缩小 | 组合编码消融非单独曝光标签归因 |
| 稠密HDRFlow（5帧RGB） | 41.6/45.9 | 输入信息不同，不能作为公平模型排名 |
| 真实RGB+event分光器 | 两场景各4窗，留出曝光有效像素重投影 | 无完整HDR GT；12FPS RGB非算法实时 |

离线：23训练场景、随机曝光、模拟事件、log-gamma HDR VAE、Wan DiT LoRA flow matching。在线：LDR端点+事件+曝光/时序/模态编码→30步重建→跨窗口重叠latent共享→HDR，约15秒/5帧窗（A40），不含真实完整传感链。旧判断“事件补时间信息，强度仍需anchor”保持；新增联合曝光融合与时间合成的可行性局部证据。双端等待、噪声/带宽、饱和静态区、同传感预算确定性基线待验。不是AE控制策略，常规无event手机暂不改方案。交叉见[Capture Map](task-conditioned-capture-selection.md)。

## 方案回忆

移动 ISP：传感器 RAW/metadata → 色彩/曝光/恢复网络 → GPU LiteRT/runtime → RGB output → GT fidelity、MOS、真实 end-to-end latency、带宽和热功耗。

事件 HDR：LDR reference + event stream → 对齐/时间约束 → HDR N frame 生成 → Scale/absolute luminance、时序一致性、运动/饱和区真实性和完整延迟。

## 2026-12-14｜低维 LUT 的交互能力与真实 CPU 成本
[DILUT](../papers/arxiv-2612.17971.md)（GO-E，X01/T03）将差值作为额外一维索引：相比 TinyLUT/ShiftLUT 的分离表，增加同层交互；相比二维表减少容量。不能外推任意2D/3D映射。在线查表→halving adder tree；离线训练+灵敏度裁剪，存储与运行展开内存分开。表1 S23 Ultra CPU、320×180 ×4 bicubic，五基准Y-PSNR：ShiftLUT-L 119KB/72ms四核/28.19dB，DILUT-S5 49.9KB/65.7ms/28.35dB；S0 比ShiftLUT-S质量高但稍慢。表4差值项独立增益0.07–0.15dB。旧判断“表维数与表达能力/内存权衡”→增加中间路线“显式交互坐标+低维表”；真实RAW、全分辨率、能耗和热稳定未验，不替代已有ISP。前序 [ShiftLUT](https://arxiv.org/abs/2603.00906)、[TinyLUT](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9b01c4a7d3fc49875dad3c13848bcd9e-Abstract-Conference.html)。

## 2026-12-18｜离线 LUT 节点压缩：存储、访存、运行时内存分账
[AKQ+UWE](../papers/arxiv-2612.26217.md) 是 ShiftLUT EAS 的直接改进，而非新恢复骨干。与前述 DILUT 的差值交互表示是互补维度；DILUT 自身的灵敏度节点删除是压缩竞争路线。
| 路线 | 改变的对象 | 证据与成立条件 |
|---|---|---|
| ShiftLUT EAS | 每张表均匀步长、误差阈值 | 位置隐式，曲率局部变化时浪费节点 |
| DILUT | 差值交互的一维表示+灵敏度裁剪 | 改变模型表示；端侧实验口径不同 |
| AKQ | 非均匀节点、共享位置、动态规划 | 固定ShiftLUT-L，107.52→43.48 KiB（Table2） |
| AKQ+UWE | 进一步按校准访问频率加权插值误差 | 33.38 KiB，Set5 31.31dB不变；Manga109 29.16→29.11；UWE单独仅节省0.89% |
离线：训练骨干→记录量化索引访问频率→区间插值误差/DP→共享节点+值导出。在线：加载展开为密集表→原查表执行，无Agent；运行内存不降。Table1 OnePlus9 320×180 ×4、排除加载，ShiftLUT-L 91.6→110.4ms。新判断：磁盘减约69%不能推出手机推理加速；校准访问概率也不是下游损失灵敏度。保持既有质量/完整成本双审计，增加加载、内存和高光/低光等少见输入域误差测试。固定字节预算对照均匀、非均匀、频率、灵敏度裁剪。暂不替换已有效的ISP。
原文：https://arxiv.org/html/2612.26217v1；前序 https://arxiv.org/abs/2603.00906；https://arxiv.org/abs/2612.17971。

## 判断

即使网络 GFLOPs 很低，也必须实机测 GPU 端到端性能；即使 HDR 生成很逼真，单参考与事件物理信息不足时也不能断言真实细节恢复。HIVE-Diff 是 sensor-aware HDR video 的 **PROBE**，Mobile AI 报告是部署技术成熟度 **GO-E**；CoGenRec属于CVS专用物理新观测+生成恢复的 **GO-E（研究/硬件条件）**，不是手机部署确认。

## References

- [Edge NPU Benchmark v1](https://arxiv.org/html/2611.13563v1)
- [Mobile ISP 2026](https://arxiv.org/abs/2611.05008v1)
- [HIVE-Diff](https://arxiv.org/abs/2611.03465v1)
- [CoGenRec](https://arxiv.org/html/2611.07665v1)
- [LuckyHDR v1：§3.2–6、Table1–2](https://arxiv.org/abs/2604.19976v1)；[官方项目](https://lucky-hdr.github.io/)
- [CodedHDR v1：§4–5、真实视频与运行成本](https://arxiv.org/html/2612.00855v1)
- [GRR/光学随机化 v2：§3–6及Appendix C](https://arxiv.org/html/2506.22426v2)
- [EventHDR v1：§3–4](https://arxiv.org/abs/2409.17029v1)；[官方代码与历史关系](https://github.com/yunhao-zou/EventHDR)
- [Event-assisted 12-stop v1：方法、实验及limitations](https://arxiv.org/abs/2412.14705v1)
- [Event Cameras Meet SPADs v2](https://arxiv.org/abs/2404.11511v2)
- [Canon双时间门SPAD：§2–3、Table1–2](https://www.mdpi.com/1424-8220/25/21/6563)
- [既有 HDR data 入口](../HDR/HDR_Data_Taxonomy.md)

核验记录：2026-12-06按上述原文选节回填，`selected_sections_checked`；数值均为作者报告，没有独立复现。最初v0.2及11月历史记录保留。新建卡、registry事件与远端同步由统一归档流程另行登记。
