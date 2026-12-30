# 成像训练数据合成：逆 ISP、RAW 生成与曝光退化

版本：v0.1｜更新：2026-11-21｜主主题：T05；连接 T01、T02、T03、T04

目录：[一分钟回忆](#一分钟回忆) · [问题与范围](#问题与范围) · [路线地图](#路线地图) · [历史工作矩阵](#历史工作矩阵) · [MESS与RawGen](#mess与rawgen) · [系统方案回忆](#系统方案回忆) · [证据与瓶颈](#证据与瓶颈) · [最小判别实验](#最小判别实验) · [维护与核验](#维护与核验) · [References](#references)

> 本页是持续维护的专题 survey，首版纳入 13 项代表工作；不是穷尽检索或独立复现。以问题和机制组织前序，不把新旧论文排成单一进步链。单篇细节保存在唯一论文卡片；本页维护路线关系、比较、系统认识和判断变化。

## 一分钟回忆

**共同问题：真实配对训练数据难以规模化，怎样利用已有 RAW、RGB 和生成先验，构造对真实相机有效的监督？**

记住三个问题，就能恢复这张地图：**什么是可信来源？在哪个域生成或退化？什么是最终训练目标？**

| 路线 | 记忆锚点 | 保留的优势 | 必须支付的代价 |
|---|---|---|---|
| 真实 RAW 正向渲染 | MSEC、UEC/RCD | 源数据有线性观测基础，曝光与部分 ISP 变量可以受控 | RAW 场景规模受限；目标还可能包含人工风格 |
| RGB 逆 ISP，再显式造退化 | Unprocessing、CycleISP、ParamISP | 可用大规模 RGB；噪声、曝光、WB 等变量可单独控制 | 逆 ISP 不唯一，未知处理与信息丢失带来错配 |
| 学习线性表示/RAW 生成 | CIE XYZ Net、RAW-Diffusion、RawGen | 学习复杂逆映射；RAW/XYZ 可服务多个下游任务 | 对训练域、相机标定或适配有要求；生成细节不等于真实观测 |
| **人/生成器选定的融合目标（ApexFuse 2026）** | 多模态真实输入→人工校验的生成融合目标→FLUX LoRA训练 | 可将多个模态互斥的源相似度换成显式美学/语义目标 | 生成目标可能虚构热目标、身份与纹理；NR-IQA不等于测量一致性 |
| RAW 监督迁移到 RGB 曝光合成 | UNICE → MESS 的相关问题脉络 | 将曝光先验用于更大场景覆盖；MESS 保留原始高质 RGB 作为目标 | 生成的输入可能结构漂移；目标“高质”仍需筛选和定义 |

最后一行是**有引用和作者重叠支持的研究脉络**，不表示两个系统目标相同。UNICE 在增强时生成 MES 再融合；MESS 将生成器放在离线数据生产阶段，部署时可以只保留下游学生。

### 2026-11-21｜无唯一融合 GT：从源相似度代理转向人工审核生成目标
本专题需要把**输入观测真实性 / 训练目标是否可满足 / GT内容真实性**分别记录。新增 [ApexFuse](../papers/arxiv-2611.25453.md)（arXiv v1 2026-11-19，PROBE / New route）：输入配准可见光+红外图，先以多模态大模型+人工筛选产生 fused pseudo-GT，再把它作为训练目标适配FLUX。问题核心不是发明另一张物理融合GT，而是让“目标应是什么”从互相冲突的多源像素相似约束变为**明确的输出分布**；保留热目标、可见纹理是额外必须验证的事实约束。
**竞争比较**：
| 任务路线 | 源测量与目标生成 | 主要控制 | 支持/不支持的证据 |
|---|---|---|---|
| 传统 DDFM / SegMiF / ControlFusion 等 | 真VIS+IR，不存在唯一融合GT→多源相似度/梯度保留约束 | 保持源可测量信息 | 避免乱造热目标但可能在不同模态强制相似上有冲突 |
| [ApexFuse](../papers/arxiv-2611.25453.md) | 真VIS+IR→GPT-Image生成+LMM审计+人工选择融合候选作为Pseudo-GT | 目标分布+生成式FLUX条件化 | LLVIP/FMB/MFNet的MUSIQ等高；FMB segmentation mIoU59.05 vs Text-IF58.54、LLVIP mAP50:95 65.353 vs Mask-DiFuser63.872是作者任务训练设置报告；未能单独证明新视觉目标的物理正确性 |
| [AesDistill](../papers/arxiv-2611.25635.md)（T02主） | 单RGB真实原图+四生成器审美目标 | 颜色/影调、结构保持 | 学生自动评分高，非生成融合物理GT；与ApexFuse共同抽象是生成目标→学生，并非直接学术继承 |
| [LC-ISP](../papers/arxiv-2611.19284.md)（T01主） | 单帧真实Bayer+同手机Capture多帧真实处理教师 | 中间恢复+最终渲染监督 | 教师含真实额外光子/多帧信息，不能类比生成式融合目标 |

**旧判断→新判断**：原先强调伪RAW输入是否逼真；本轮补充在无唯一GT任务中**目标函数本身也可能与物理输入源相似约束冲突**。不变的是生成目标、预处理外观、独立测量、人体美学和客观真实不可混同；训练更强FLUX与更高教师预算是强替代解释。
完整链：离线真实VIS/IR→候选/人工校验目标→pseudo-GT→LoRA训练；在线双模态输入+固定目标指令→融合图，Agent只是可能的审查层不是论文在线行为。最小判别：同FLUX/数据/预算对比源约束GT、生成目标、严格结构审核生成目标，独立标识热目标虚构/丢失和跨数据域评估。
**Backlog**：核验生成目标人工审核一致性与失败例、将绝对物理量/红外测量保持约束的独立对照、未见相机和不同光谱的真域泛化。

### 2026-12-01｜真实运动、合成传感器与清晰GT分别建模（New / T05→T03）
[RawMoment](../papers/arxiv-2611.35700.md)（11-26 v1、11-30公告，GO-E）把天然视频运动作为可规模化来源，中心帧定义清晰目标，积分+校准传感噪声合成RAW。和 Unprocessing 的 RGB逆ISP、RealBlur/RSBlur 的真实配对/模糊建模、RawGen 的学习式逆映射为竞争或互补路线，并非直接继承；和 LC-ISP 的实拍多帧教师不同，源视频为已处理RGB，不含真实RAW信息。
| 路线 | 输入与GT | 控制与局限 |
|---|---|---|
| RealBlur真实配对 | 实拍模糊/锐利图 | 真实光学/运动，采集规模及相机受限 |
| Unprocessing/RSBlur | RGB或模糊数据→显式ISP/噪声模拟 | 可控传感退化；缺失真实色彩/饱和不可逆 |
| RawMoment | 10k视频对→积分+RAW模拟；中心帧GT | 独立运动覆盖与传感参数；真实视频不等于真实测量 |
Table2 Magic8 Pro固定LoFormer训练数据改换，MUSIQ 38.87→43.03；完整生成器自身48.20→49.09。真实Sony RealBlur LPIPS .2394 vs .2932，PSNR22.82 vs23.17；证据支持感知质量，不是事实细节全胜。
离线视频筛选→模糊合成→RAW/GT→encoder与LoRA训练；在线RAW+物理元数据→条件生成→RGB。无Agent。当前判断：模拟运动的真实性与相机响应真实性要分开；训练数据跨模型收益值得保留，但同样本数/预算和独立事实保真尚不足。强简单基线固定骨干，用标准逆ISP+视频积分替换该数据链。Backlog：RSBlur全文、真实色彩/滚快门、等样本数与运动ROI真实性、代码/数据实际运行。原文 https://arxiv.org/html/2611.35700v1 ；RealBlur https://github.com/rimchang/RealBlur 。

### 2026-12-08｜数据浓缩：联合合成配对，不是无GT生成
[PairFlow](../papers/arxiv-2612.07327.md)（PROBE / New route + Boundary refinement）改变的是已有配对数据的训练效率，而不是目标真实性。比较三条竞争路线：
| 路线 | 来源/控制 | 监督及主要边界 |
|---|---|---|
| 随机/coreset真实对 | 固定真实配对，按代表性选样 | 保留真实对应，不能生成新组合 |
| Dark-Zero | 正常RGB+在线学习收益调节合成退化 | 学习进展不等于真实域泛化；不是数据浓缩 |
| PairFlow | 已有对齐LQ/HQ→像素域联合flow→双域核JMMD选样 | 生成两边同时保持对应；原始GT有偏时无法纠正 |
1% ConvIR LOL 随机18.63→19.73dB，AGAN28.21→28.41，D-HAZE15.99→16.11；同generator Minimax基线为19.15/28.32/14.96；0.5% D-HAZE随机胜出。联合引导Table3对LOL+1dB、其余仅+0.28/+0.24；Table4潜空间与像素比较混入架构差异。作者A100生成器约14h、3s/对；同epoch不是同steps，不能称全链训练加速。离线真实配对→联合生成浓缩集→普通恢复器训练；在线LQ→恢复器→输出，无Agent。旧→新：目标/退化分布真实性之外，配对联合分布与小样本学习效用可作为独立设计轴；原GT真实性上限不变。最小实验同样本量同训练steps比较随机真实对、双域特征分层coreset、合成对；用独立真实测试集并计14h前置成本的摊销。待核跨相机RAW、全量数据等算力、非分布匹配选样、真实配对一致性。原文 https://arxiv.org/html/2612.07327v1 ；Minimax CVPR24 https://openaccess.thecvf.com/content/CVPR2024/html/Gu_Efficient_Dataset_Distillation_via_Minimax_Diffusion_CVPR_2024_paper.html 。
## 问题与范围

数据稀缺至少有四个来源：真实场景不够多、同场景退化覆盖不足、高质量目标定义困难、精确配对难以取得。增加图像数量只能直接缓解其中一部分。

本专题覆盖用于低光/曝光/对比度增强，以及相关 RAW 低层任务的训练数据构造；对比生成域、监督来源、相机条件和真实下游证据。它不替代 [HDR 数据分类](../HDR/HDR_Data_Taxonomy.md)，也不替代 [HDR PGT 专题](../HDR/HDR_Dataset_References_and_PGT.md)。后两者还涉及显示 HDR、视频、真实交付版本等不同数据条件。

以下关系应分开：

- **真实 RAW 派生的渲染**：源头有观测，但新的曝光通常是仿真，不是重新拍摄。
- **近似或生成 RAW**：可以有用，仍需要验证与目标传感器的分布差异。
- **原始高质 RGB 目标**：目标像素未由退化生成器改写，但高质筛选和源图风格仍有偏差。
- **人工修图/融合/模型目标**：是期望呈现，不自动成为场景辐射真值。


### 2026-11-18｜同设备 Live/Capture 成对监督：不是跨相机 GT，也不是物理真值

**新路线 GO-E / Engineering maturity：** [LC-ISP](../papers/arxiv-2611.19284.md) 同时记录单帧 live RAW/sRGB 与同一 iPhone 16 Pro 的多帧融合 capture / photograph sRGB，构成恢复中间监督及最终显示渲染目标。1000 独立场景裁剪成 53,892 组样本；采用场景级 split。该路线对真实采集/训练目标的作用与逆 ISP 生成或 MESS 离线曝光合成不同。

| 数据路线 | 输入来源 | 目标是如何形成的 | 可信度与独立风险 | 在线是否需要多帧 |
|---|---|---|---|---|
| DPED/ZRR 式外部高质设备参考（历史） | 手机 LQ + 其他设备 | 另一 ISP/镜头渲染 | 视差/颜色科学/风格偏差 | 否 |
| SID 式长短曝光真配对（历史） | 短/长 RAW | 实测长曝光 | 运动/饱和/动态物体 | 否 |
| **LC-ISP 同机双流** | live single RAW/sRGB；capture burst/fused RGB | 同机多帧融合后的质量与目标显示风格 | 目标包含降噪/融合/色调映射，**不是辐射 GT**；运动配准风险 | 否（只在离线做监督） |
| MESS 式 RAW→RGB 合成曝光（现有路线） | RAW 模拟 / RGB 扩域 | 仿真多曝光 + 原始高质量 RGB | 逆推/生成分布偏差 | 否 |

**判断变化：** 真实配对并不只有跨设备高质参考；可把 live 与 photo mode 的实际画质差用作学习监督。判断不变：GT 的物理意义需单独验证。作者报告 Lite 约 2.5 GFLOPs、PSNR 消融 22.78→23.36 dB（加入中间监督），是作者数据上的局部证据而非单一因素因果确认。未验证跨手机和稳定功耗。最小对照应冻结训练数据规模/ISP backbone，分别去掉同机质量目标和中间监督。


### 2026-12-04｜恢复操作也属于输入退化：已处理手机长焦
[CloserFace](../papers/arxiv-2612.04102.md)（GO-E，T05/T03/T04/T01；数据与评价价值）把训练输入从 HQ→物理/传统退化 扩展为 HQ→模糊/噪声/降采样→已有轻量恢复器→可选二次退化；与RawMoment的真实运动及Dark-Zero的自适应采样是三个独立轴。OSDFace CVPR25 的一步模型与冻结VQ视觉提示为明确前序，DR2 CVPR23是未知退化失配的竞争路线。当前不是学习新的HQ，而是修正LQ分布。
| 路线 | 输入合同 | 失效边界 |
|---|---|---|
| 物理合成/逆ISP | 噪声、曝光、光学模糊、采样 | 未知已有ISP与AI恢复 |
| 真实手机重拍/配对 | 真实设备处理、经校准HQ | 显示器重拍非3D动态真人；对齐/色调依赖标定 |
| 恢复增强退化 | 物理退化后通过Real-ESRGAN/SCUNet/LIR/SwinIR，再可选二次压缩等 | 模拟恢复器不必等价每台手机商用链 |
| 自适应退化采样 | 根据学习进展改分布 | 不能补缺失算子本身 |
Table3 AfarFace同提示，无恢复算子→有：LPIPS .2493→.1975，ArcFace角28.6155→25.6402；固定数据去双提示 .1976→完整 .1975，收益主要来自数据。200源×5手机的显示屏重拍测试，校准HQ并保留手机LQ；非真实人物现场配对。无ref/有ref RCD 2.62%/4.04%，LPIPS .1975/.1916，提醒指标与身份真实性不同。离线：已知HQ→复合退化与已有恢复→LQ/HQ配对训练；在线：LQ与可选同身份参考→SD2.1 latent一步→RGB；无在线Agent，错参考验收未证。最小实验固定网络和训练预算仅切换restore算子，真实长焦留出设备验证。**判断**：先修数据合同，再评估新执行器；不替换其他RAW或AE目标。

**可复用配对标定协议（AfarFace，§3.3 / Eq.5–7）**：显示器源图+定位标记+色卡 → 手机长焦重拍 → 几何配准至统一512网格 → 固定LQ，拟合HQ的sRGB仿射与逐通道五阶单调曲线（色卡/低频人像等权）→ 线性RGB平滑局部曝光场（±0.25EV、高光增益限制）→ 校准HQ。适用于固定设备渲染风格下的细节恢复评价，不用于消除待测的AWB/TM/肤色误差；显示器重拍不等于真人辐射GT。参数与复现缺口见[专项方法记录](../papers/arxiv-2612.04102.md#专项方法记录配对标定与皮肤纹理-iqa2026-12-04)。皮肤纹理RCD是配对区域缺失率，不是无参考质量分或真实性指标；评价接口见[伪影与Reward专题](artifact-grounded-reward-and-verification.md)。

原文 https://arxiv.org/html/2612.04102v1 ，OSDFace https://openaccess.thecvf.com/content/CVPR2025/html/Wang_OSDFace_One-Step_Diffusion_Model_for_Face_Restoration_CVPR_2025_paper.html 。DR2前序本轮摘要核验；真实现场、错参考和不同手机处理类型留待补查。

## 路线地图

下图表示**设计选择，不表示论文引用链**。

```mermaid
flowchart TD
    Q["如何构造可扩展训练监督"] --> A["真实 RAW 正向渲染"]
    Q --> B["RGB 逆 ISP 后显式退化"]
    Q --> C["学习线性表示或 RAW"]
    Q --> D["学习 RGB 曝光变化"]
    A --> A1["MSEC / UEC-RCD：曝光输入与目标分开定义"]
    A --> A2["UNICE：RAW 序列与融合伪目标"]
    B --> B1["UPI / CycleISP / ParamISP：反处理接口"]
    B --> B2["SynLLIE / ISP-driven：退化与重渲染"]
    C --> C1["CIE XYZ Net / RAW-Diffusion / RawGen"]
    D --> D1["MESS：RAW 监督转移到海量 RGB"]
```

InvISP 是需要额外条件的分支：它共同设计前向和逆向 ISP。把它当作任意未知 JPEG 的无条件逆 ISP，会删掉其最关键成立条件。

### 哪些关系经过原文确认？

| 关系 | 可确认的证据 | 本综述采用的表述 |
|---|---|---|
| MESS 引用 Unprocessing、CycleISP、InvISP、ParamISP | MESS §2 / references [5][77][73][31] | 已引用前序；是否逐模块继承要另看方法 |
| MESS 引用 MSEC、UEC、UNICE | MESS [1][12][11]，并讨论 RAW-derived 曝光数据 | 直接相关的数据/曝光路线 |
| MESS 引用 SynLLIE、ISP-driven LLIE | MESS [46][69] | 显式 ISP 合成的竞争方案 |
| RawGen 引用 UPI、CIE XYZ Net、InvISP、RAW-Diffusion | RawGen §2、§4.2–4.4 | 逆 ISP 与线性生成的已引用前序/对照 |
| RawGen ↔ MESS | 本次查阅的 MESS v1 无 RawGen 引用 | **本综述建立的并行关联**：问题相关、生成对象不同，可设计共同对照 |

有引用不等于实现继承；发表更早也不等于直接前作。SynLLIE 与 ISP-driven LLIE 作者和机制重叠，其正式扩展关系未核实，不能按两份独立证据重复计票。

### HDR的教师目标与物理目标分开（2026-12-06 backfill）

[MELD](../papers/arxiv-2612.03783.md)让大模型先给外观，再投影到联合曝光网格，从实际源像素重新渲染原生分辨率伪目标，在线只需缩略图控制器与局部仿射执行。与此前“直接生成候选再审核”相比，增加的是受限执行表示对目标的约束；这是综合机制比较，不据此宣称直接继承。投影减少几何漂移，但目标仍带教师偏好及算子表示偏置；自家PGT上的PSNR不能充当独立物理保真证据。输出为观看MEF图，不是scene-radiance HDR。

HDR数据路线同时保留[Real-HDRV](../papers/arxiv-2405.00244.md)的分步运动/包围实采、[S2R-HDR](../papers/arxiv-2504.07667.md)的动态渲染与域适配、[RawHDRV](../papers/arxiv-2609.27274.md)的顺序七曝光融合目标。[GM-Diffusion](../papers/doi-10.1109-ICCV51701.2025.01629.md)的数据阶段先LoRA适配VAE预测gain map，经亮度/色域退化返回SDR自监督，再生成训练三元组；这也是伪目标构造，不能写成真实HDR GT或全流程冻结VAE。详细来源/成立条件插入[既有HDR数据分类](../HDR/HDR_Data_Taxonomy.md)，跨路线判断见[HDR主图](../HDR/HDR_Papers_and_IQA.md)。

**判断更新：** 更强教师和更可控投影都能提高训练目标可用性，但物理观测真实性、目标偏好和模型训练效用必须分别审计。原有数据合成路线保持，新增受约束教师投影这一具体接口；与现有用户方案是否相容尚未实测。

## 历史工作矩阵

这里的“目标”优先指用于该阶段学习的监督；必须结合阶段理解，不能把生成器监督和最终学生目标混成一个 GT。

| 工作 | 输入、生成域与控制 | 监督/最终目标 | 与当前问题的关键区别 | 核验 |
|---|---|---|---|---|
| [Unprocessing，CVPR 2019](../papers/arxiv-1811.11127.md) | 网络 RGB → 近似逆 tone/gamma/CCM/WB/gain → RAW，再加噪 | 合成干净 RAW；前向 ISP 可进入损失 | 参数化基础方案，成本低且变量可控；逆处理近似 | 原文方法/实验选段 |
| [CycleISP，CVPR 2020](../papers/arxiv-2003.07761.md) | 学习 RGB2RAW/RAW2RGB，在 RAW 中加噪再渲染 | 成对 RAW/RGB 学习 ISP；合成 clean/noisy pairs | 核心是噪声传播与去噪；循环一致性不是唯一真实 RAW 证明 | 原文 §3–4 |
| [CIE XYZ Net，TPAMI 2021 online/2022卷期](../papers/arxiv-2006.12709.md) | RGB ↔ 设备无关 XYZ，分离全局颜色与局部残差 | FiveK RAW 软件渲染的配对监督 | 先决定线性中间表示，再做下游处理 | 原文选段 |
| [InvISP，CVPR 2021](../papers/arxiv-2103.15061.md) | 可逆网络共同设计 RAW↔RGB；包含 JPEG 模拟 | 前向与逆向重建 | 需要控制前向管线，不能泛化为任意照片可逆 | 原文选段 |
| [MSEC，CVPR 2021](../papers/arxiv-2003.11596.md) | FiveK RAW 经 ACR SDK 渲染五档 EV | **Expert C 人工修图** | 0 EV 输入不等于目标；曝光与目标风格同时存在 | 原文数据章节 |
| [ParamISP，CVPR 2024](../papers/arxiv-2312.13313.md) | 前向/逆向 ISP；曝光时间、ISO、光圈、焦距条件 | paired RAW/sRGB，多相机预训练和目标机微调 | 摄影参数是模型输入，不能视为 metadata-free | 原文 §3–4 |
| [UEC/RCD，ECCV 2024](../papers/arxiv-2507.17252.md) | 曝光与颜色分离；RCD 固定风格变曝光 | UEC 的模拟曝光监督；RCD 仍有 Expert C 风格参考 | RCD 数据与 UEC-based 合成是两种对象；2025 arXiv 非首次提出 | 原文 §3–4 |
| [RAW-Diffusion，WACV 2025](../papers/arxiv-2411.13150.md) | RGB guidance → 相机专属 RAW | paired RAW/RawPy RGB | 直接生成 RAW，原文要求按传感器训练 | 原文 §3–5 |
| [SynLLIE，AAAI 2025](../papers/doi-10.1609-aaai.v39i6.32617.md) | RGB 逆 ISP、低光/噪声等退化、前向渲染 | 高质 RGB 对应合成低光输入 | 显式合成是强简单对照；不需学习扩散数据生成器 | **官方摘要；全文待核** |
| [ISP-driven LLIE，2025预印本](../papers/arxiv-2504.12204.md) | 曝光、噪声、WB、CCM、tone、gamma 显式采样 | 原高质 RGB | 可控退化范围不等于 MESS 的曝光范围；与 SynLLIE 不重复计票 | 原文 §3.1–3.6 |
| [UNICE，2025预印本](../papers/arxiv-2507.17157.md) | RAW → MES；单 RGB → MES-Net → MEF-Net | 多 MEF/组合/NR-IQA 选优的**伪目标** | 曝光序列生成参与在线增强；目标依赖融合与评价偏好 | 原文 §3.1–3.3 |
| [RawGen，ECCV 2026](../papers/arxiv-2604.00093.md) | RGB或文本 → 规范 XYZ → 目标相机 RAW | 同 RAW 多种 photo-finishing 共用 XYZ anchor | 两级生成和确定性标定映射；真实下游验证与物理等价是不同命题 | 原文方法/选定实验；作者页 |
| [MESS，NeurIPS 2026 accepted](../papers/arxiv-2610.24680.md) | RAW 监督下学会 RGB → 曝光 RGB；再扩展 RGB 来源 | 生成器用 RAW render；**学生用原始高质 RGB** | 离线生产曝光输入，学生无需携带生成器 | 原文方法/附录/选定实验 |

年份为发表/会议年份，预印本首次时间和读到的版本见各卡片。不同任务、设备、数据和目标下的 PSNR/NR-IQA 不放进一张“统一排行榜”。

## MESS与RawGen

这两篇值得放在一起，是因为它们都面对**成品 RGB 含有复杂后处理、线性数据稀缺**的问题；采用的输出表示和系统职责不同。

| 比较维度 | RawGen | MESS |
|---|---|---|
| 直接产出 | 规范线性 XYZ，再映射 camera RAW | 给定曝光条件的 RGB 图像 |
| 核心监督 | 多种同场景 sRGB → 同一 XYZ anchor | 多种风格渲染的一致表示 + 固定 ISP 下的曝光 render |
| 原始 RGB 的角色 | 作为逆映射条件；文本路径先获得 sRGB latent | 数据扩展时，既是生成器输入，又保留为学生的高质目标 |
| 显式控制 | 相机标定、光源；可选噪声/CFA | 归一化目标曝光；源头监督对应 EV render |
| 成像假设 | XYZ 到相机空间的标定近似及数据先验 | RAW 派生曝光变化可迁移到未知 RGB 内容 |
| 适合的下游接口 | RAW 去噪、照明估计、neural ISP 等 | 低光、曝光、逆光等 RGB 增强训练 |
| 生成风险 | XYZ/RAW 中有合理但未观测的内容；设备模型不足 | 合成退化输入可能与保留的 RGB 目标结构不一致 |
| 可共同检验的问题 | 在相同来源/规模/控制范围下，哪条数据生产路径更有利于真实测试？ | 同左；不能从各自论文表格直接选出普适赢家 |

**机制上的共同点是“减少不希望保留的后处理差异，再施加所需成像变化”**。这是本综述的抽象归纳；两个网络、损失和输出域并不相同。

MESS 中的 diffusion 明确用于补充 plausible 结构和纹理。将生成不确定性放在输入侧，可以保留目标图像像素，却**不能保证训练对仍严格对应**：输入中新增或位移的结构，可能使学生学到错误的逆映射。因此“目标未生成”是风险位置的变化，不是保真问题已经消失。

RawGen 的 many-to-one 训练试图去除 photo-finishing 差异；其 XYZ→RAW 映射是依赖相机标定的确定性步骤。不能写成“网络端到端学出了所有相机传感器”或“仅有 RGB 就精确恢复真实 RAW”。

### 为什么 UNICE 必须在图上？

如果跳过 UNICE，容易把“RAW 生成多曝光序列”和“从单图学习 MES”误认为从 MESS 才出现。UNICE 已将 RAW→MES→融合伪目标用于训练，并在推理时执行 MES-Net→MEF-Net。MESS 的重要定位变化是：**把学得的曝光变化用作离线数据生产能力，扩大到普通 RGB 内容，并让原始高质 RGB 定义最终目标**。这改变了生成器的位置、目标可信度问题和部署成本结构，而不只是换一个 backbone。

## 系统方案回忆

### 方案A：显式反处理与退化

高质 RGB → 近似/学习型逆 ISP → 线性域曝光和噪声 → 前向 ISP → 合成 LQ；与原 RGB 配对 → 训练增强学生 → 独立真实测试。

可选接口分别是 UPI、CycleISP 或条件满足时的 ParamISP；不能把它们直接当同一个算子。InvISP 需要先拥有其共同设计的前向管线。显式路径适合做强简单基线，也便于逐项检查噪声、WB、clipping 和 tone 采样。

### 方案B：MESS式两阶段离线数据生产

1. **训练生成器：**真实 RAW → 两种 style render 和固定 ISP 的曝光 reference → 学习风格稳健表示、生成细节、条件曝光渲染。
2. **扩展场景：**高质普通 RGB → 合成曝光输入；原 RGB 保留为 target → 配对检查与过滤。
3. **训练/部署：**训练固定学生；线上只运行学生，生成器成本单独计入离线成本。

论文中的约 39,642 RAW groups 与 500K RGB pairs 属于不同阶段。数据量比较必须统一单位：独立场景数、派生曝光数、最终训练 pair 数和学生看到的总样本次数。

### 方案C：RawGen接退化与渲染

高质 RGB → RawGen XYZ → 目标相机 RAW → 受控曝光/噪声/ISP → LQ；再选择训练目标并训练学生。

**这是本综述提出的待验证组合，不是 RawGen 或 MESS 已证明的完整增强数据方案。** 除标准曝光渲染外，还要解决目标选择：

- 若目标使用原始 RGB，保持来源图的外观，但生成 RAW 再渲染的几何/色彩漂移可能破坏配对。
- 若目标使用同一生成 RAW 的无退化 render，配对可以在所选仿真管线下受控，却把生成偏差和渲染风格放到目标侧。

这两个版本应分开评价，不能把 A 版本的目标真实性与 B 版本的配对一致性当作同一个系统同时拥有的优势。

### 方案D：UNICE式增强执行

RAW → 曝光序列 → MEF/NR-IQA 选优得到目标；训练 MES-Net、MEF-Net；线上单 RGB → 预测 MES → 融合增强。

这里“曝光生成”是在线增强的中间操作。与 MESS 比部署成本时，应分别计入两网推理与轻量学生推理；与 MESS 比目标质量时，则需独立审查融合/IQA 偏好和来源 RGB 的质量。

## 2026-12-14｜从退化边缘分布到成像变量联合分布
[HBS/HFANet](../papers/arxiv-2612.17838.md)（T05/T01/T03/X01，GO-E）与渲染+域适配 [S2R-HDR](https://arxiv.org/abs/2504.07667) 属竞争/互补数据路线。离线共享 WB/gamma 与运动曝光 regime→帧级快门/增益/轨迹/噪声→局部遮挡/光照；原始、重渲染及HDR-to-bracket配对；在线三曝光+特征字典和上下文融合→参考时刻线性HDR，无在线合成/采集控制。Kalantari表5固定因素对照：原始45.03、独立采样45.26、完整45.41 μ-law PSNR；依赖独立增益0.15dB。高亮15% +0.61dB、低60% +0.01；不证明饱和区域真实恢复。56场景HBS45.05 vs 74场景无HBS45.03。旧判断“增加合成覆盖并验证域差异”→增加“固定边缘分布，检验联合采样是否有增益”；不变的是合成不是独立实拍GT。真实跨sensor、同预算及极端运动未验证。最小对照：固定样本/边缘分布/训练预算，仅打乱联合条件。交叉 [HDR 数据分类](../HDR/HDR_Data_Taxonomy.md)。

### 方案E：规范可微正向渲染与在线metadata增强（2026-12-15）
[MOD-ISP](../papers/arxiv-2612.18891.md) 补充“真实RAW正向渲染”路线：保存真实RAW及metadata→每训练step采样可控WB/渲染参数→DNG规范GPU渲染→配对监督；可替代离线存储大量RGB变体，并使恢复网络对显示域反传。SIDD-CC 10场景Restormer none/offline/online 33.21/33.98/34.23 dB；101场景35.42/35.51/35.62；说明小数据下增强价值更显著，但在线较离线新增收益有限。NUS WB ΔE2000 4.04/3.31/2.97，Cube+ 5.70/5.24/5.14（表6）；仍是作者数据。与逆ISP相比保留源RAW真实测量，但渲染目标不等于厂商私有JPEG；与HBS互补，metadata的条件联合分布仍需审计。保持相同训练步数、采样次数和数据源，区分在线多样性与算力收益；成本需计渲染GPU及训练吞吐。主专题[场景条件ISP](scene-conditioned-neural-isp.md)，不复制正文。

### 退化模型的生命周期（2026-12-19）
[HazeCDG](../papers/arxiv-2612.28660.md) 主归属[高效生成恢复](efficient-generative-restoration.md)：LHD离线学习的HazeGen不再只是数据生产工具，推理时读分支差得到退化方向；原restorer冻结。真实配对PSNR下降是直接边界，适配HazeGen需新paired监督，不能宣称数据生成模型已成为物理可逆观测算子。数据阶段学到的退化知识是否可复用，需单独评估同扩散状态可比性与执行成本。

### 2026-12-22｜少量配对标定闭环：AutoIR（交叉连接）
[Canonical](../papers/arxiv-2612.30322.md)，[主AgenticIR综述](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)。5对目标域HQ/LQ标定可执行退化链→对其他clean合成配对→训练专用restorer→验证反馈修订。固定Swin的DC贡献大于换架构（Table3 27.16→27.20 dB）；合成库内证据，SIDD不胜强基线；不是无配对PGT。需等预算比较程序化退化拟合和LLM，以及跨相机数据分布/真实GT，不更换已有合成协议。

### 2026-12-30｜可控参数反事实与偏好监督（T04主、T05交叉）
[Code2Pref](../papers/arxiv-2612.45136.md) 将SVG谓词用于正负偏好对构造而非恢复器pixel GT。与真实RAW正向渲染的共同抽象机制是用可执行变量产生已知干预；不同的是标签为指令/属性相对正确性，不是物理清晰图或偏好唯一真值。主[IQA Map Q3/H1/H2](artifact-grounded-reward-and-verification.md) 维护监督比较与证据。迁移假设：真实照片+固定ISP参数扰动→局部影调/颜色等受控对→独立视觉审计→专项Judge训练；需要真实跨场景人评，不能将参数大小预设为审美优劣。旧数据路线保留，程序化偏好是旁路，不替换RAW/PGT。
 
## 证据与瓶颈

### 当前可以维持的判断

- **有多项工作支持：数据生产机制值得作为独立研究对象。** 但这些工作使用不同任务和监督，不能累计成“某一种生成范式已经胜出”的共识。
- **低成本显式合成仍是必要对照。** 在可控退化范围内，变量可解释与易消融本身有价值；生成模型不自动覆盖其所有噪声/WB 控制。
- **RAW/XYZ 中间态与 RGB 曝光变体服务不同接口。** 先根据下游任务决定生成域，再选择网络，而不是因为都用了 diffusion 就放进同一替代关系。
- **数据扩展和真实泛化是两个命题。** 源场景增加、目标质量筛选、退化范围扩大、生成机制变化必须分别归因。

### 尚未解决、最值得跟踪的瓶颈

| 瓶颈 | 容易出现的误判 | 能区分解释的证据 |
|---|---|---|
| 线性/物理真实性 | 输出存为 16-bit 或看起来像 RAW，就认为与传感器等价 | 跨设备真实 RAW 分布、曝光响应、颜色与噪声检查；明确标定条件 |
| 配对内容一致性 | 原 RGB 作目标就认为不存在 hallucination 风险 | 文字/结构/人脸/边界保持、局部残差及生成前后可靠对齐 |
| 目标外观可信度 | 把 Expert C、MEF、原图、物理 GT 都写成 HQ | 目标来源标签，匹配产品意图的独立偏好与保真评估 |
| 收益归因 | 同一 backbone 就足以证明生成机制优越 | 同源场景、同规模、同退化覆盖、同训练预算和独立重复 |
| 相机泛化 | 有 XYZ 或一个相机例子就认为支持所有手机 | 留出相机、未知 ISP、混合光、饱和/低光分层测试 |
| 评价自证 | 用筛选合成数据的 IQA 再证明它质量更好 | 未用于筛选的评价、真实 GT 子集及独立人工比较 |

RawGen 的重建对照中，其他 baseline 以默认 ISP 的 one-to-one 配对训练；需补同样 many-to-one 数据的强基线才能更干净地区分训练设计和网络贡献。MESS 固定学生和训练设置的数据比较支持其数据方案的效果，但不自动排除场景数量、质量筛选、退化范围等混杂。

## 最小判别实验

这是研究建议，未声称已经执行。

先固定一批高质 RGB 场景、一个训练/验证切分和同一个学生，比较三条路径：显式 ISP 合成、MESS 直接曝光合成、RawGen→RAW/ISP 合成。保持相同独立场景数和 pair 数，首先取三者共同支持的**曝光变化范围**；噪声/WB 作为第二轮独立因素，不能让某条路径拥有更多退化覆盖后仍声称只比较生成机制。

实验拆两组：

| 对照 | 固定什么 | 允许变化 | 回答什么 |
|---|---|---|---|
| 目标固定 | 原始 RGB target、源场景、学生、预算 | 合成 LQ 的方式 | 哪种输入构造更有用，结构错配代价多大？ |
| 生成源内配对 | 同一生成/仿真源的 clean render 和 degraded render | 生成域与渲染 | 一致配对能否抵消目标偏差？不能与上一组混报 |

先测合成对的内容一致性，再训练学生；最终在未参与生成训练、筛选和调参的真实跨相机数据上评价。至少分开报告画质、结构/文字/肤色保持、最差场景和离线生成成本。没有可信 GT 的区域不做无意义的像素排名；有配准参考的子集才计算全参考误差。

若收益只在同分布合成测试上出现，应记录“规模化成立，真实迁移未成立”；若质量筛选而非生成机制解释主要收益，应更新地图判断，不再把 diffusion 作为唯一原因。

## 维护与核验

### 为什么本次创建新专题

2026-10-23 检查了 Computational-Photograph 的完整文件树、registry、总图、HDR 数据分类和 PGT 文档，以及 CameraPaper 的文件树、论文元数据和 AgenticIR survey。已有 HDR 文档聚焦 SDR/HDR 数据及目标，AgenticIR survey 聚焦执行/控制；没有找到覆盖本问题的独立综述。因此在本仓库建立本页，复用既有文档作父主题链接，不复制它们的全文。

今后：**同问题 survey 已有就插入对应路线、对比表、证据与判断；只有出现具有独立问题边界的新分支且材料足够时才建页。** 新工作必须带回必要历史，不受新论文扫描时间窗限制。更新总图和 README 的入口，同时保留唯一技术卡片和 backfill/correction 事件。

### 本次核验范围

- 主体 13 项：MESS 与 12 项前序/并行工作。除 SynLLIE 为官方摘要核验，其余为原论文相关方法、数据或实验章节核验；**均未独立复现**，也未声称全文所有结果已审计。
- 来源：arXiv/会议官方元数据与论文正文，alphaXiv 的原文提取（明确使用 fullText，而非 AI 中间摘要），作者项目页/仓库。旧档案仅作为发现入口。
- 未发现可用的本地 PDF 集合；本轮没有读取用户个人 PDF 批注。未穷尽全部 citation graph，也未将未核实候选自动升级为已纳入结论的证据。
- 保留既有 alphaXiv/Notion 状态；本次范围是 GitHub survey 回填，没有声称重新收藏或同步私人长笔记。

### 下一批覆盖缺口

| 候选/问题 | 当前状态 | 后续进入条件 |
|---|---|---|
| Graphics2RAW | 官方标题/作者/ICCV 2023 摘要已核；正文抓取受限 | 核实 CG→RAW 的方法与下游协议后，补“场景源为 CG”的旁支；当前不支撑细节或数字结论 |
| SynLLIE 全文及其与 ISP-driven LLIE 的版本关系 | 前者仅摘要；两者有作者/机制重叠 | 核对全文与作者版本声明，决定独立论文或扩展关系，保留别名 |
| LLNet、CSNorm、LCDP 与传统曝光合成 | MESS 已引用；此次未逐篇方法核验 | 补足简单 gamma/频域/局部曝光路线的代表与反例 |
| 文本条件退化生成、真实噪声模型 | 本页暂未系统覆盖 | 与现有数据方向按同源/同规模对照后加入相应分支，避免跨任务直接排名 |

### 判断变更

| 日期 | 旧认识/覆盖 | 新证据与修订 | 不变部分 |
|---|---|---|---|
| 2026-10-23 | 总图只用 MESS 示范“生成输入/保留目标” | 补入 RAW 正向渲染、逆 ISP、XYZ/RAW 生成、UNICE 等 13 项骨架；分别说明目标与系统角色 | 合成不能自动等于真实物理；作者实验不是复现 |
| 2026-10-23 | 用户提出 RawGen 为相关历史工作 | 核实生成域和条件；与 MESS 建立综合对照，未发现 MESS v1 直接引用 | 不把时间顺序或关键词相同当继承 |
| 2026-10-23 | 少量锚点可能漏掉必要前序 | 3–5 个锚点仅限制主视图，完整 survey 继续扩展；已制定有则插入、无则建分支规则 | 旧论文回填不冒充新论文推送 |

## Historical anchors: underwater pseudo-pairs, physics and real benchmark

The underwater literature provides three distinct supervision/evidence routes that should not be collapsed into one "paired data" category.

| Route | Anchor | Input → output | What is treated as target/evidence | Key boundary |
|---|---|---|---|---|
| Generative synthetic pairs | WaterGAN (2017) | In-air RGB + depth → synthetic underwater RGB | Original in-air image is the color target for the generated underwater observation | The pair is generated, not a simultaneously captured underwater/air physical pair; quality depends on the simulator and depth conditioning |
| Physics-based RGBD restoration | Sea-Thru (CVPR 2019) | Underwater RGBD + range-dependent water model → color-restored RGB | RGBD range and revised attenuation/backscatter model constrain reconstruction | Requires range/depth and model assumptions; not a scalable paired training corpus |
| Real-world perceptual benchmark | UIEB (2019) | 950 real underwater images → 890 reference images + 60 challenging no-reference cases | References are produced through a designed pairwise-comparison process, not physical in-air ground truth | Useful real-world benchmark, but references are perceptual consensus and the 60 challenge cases explicitly lack satisfactory references |
| Source-preserving unpaired synthesis | UWNature (2025; v2 update 2026) | Clean natural image + unpaired underwater appearance → synthetic underwater input | Original clean source remains the target | Avoids enhancement-algorithm pseudo-GT, but does not reproduce a real underwater radiance measurement |

**Relationship:** WaterGAN is a learned simulator, Sea-Thru is a physics/range-conditioned inverse model, UIEB is a real-world perceptual benchmark, and UWNature is source-preserving unpaired synthesis. They answer different questions: data coverage, physical plausibility, perceptual evaluation, and downstream training utility.

## 2026-11-12 backfill：UWNature v2 的 supervision reliability

[UWNature v2](../papers/arxiv-2511.14521.md) 是 2025-11-18 首发论文的实质版本更新，v2 于 2026-11-10 提交并在 2026-11-11 的新版本列表中出现。本次作为 **Update/backfill** 处理，不作为新论文。

其基本路线是 source-preserving pseudo-pair：保留清晰自然照片作为 target，通过 unpaired image-to-image translation 合成 underwater input。v1 已构建 UWNature 与 UWImgNetSD 两个各 10,000 pairs 的 source-preserving datasets，并报告 6 个 restoration architectures 与 3 个 test sets。v2 的新增内容是更深入的 appearance/structure/depth reliability 分析、depth-aware modulation、人类感知评价、degradation–restoration reciprocity 和 real-world validation。

最重要的判断变化：**更高的 synthetic degradation spatial plausibility 不必然带来更好的 restoration performance。** 因此数据质量至少要分成 intrinsic realism、target/source consistency 和 downstream learning utility 三层；不能只用 VLM 或视觉观感挑选数据生成器。UWNature 仍是 underwater 专项证据，不能直接外推到移动 ISP。

- [ApexFuse arXiv v1](https://arxiv.org/abs/2611.25453v1) · [canonical](../papers/arxiv-2611.25453.md)
- [AesDistill arXiv v1](https://arxiv.org/abs/2611.25635v1) · [canonical](../papers/arxiv-2611.25635.md)

## References

各条目的作者、版本、证据位置和限制见对应卡片；以下为原始论文入口。

1. Brooks et al. **Unprocessing Images for Learned Raw Denoising.** CVPR 2019. [论文](https://arxiv.org/abs/1811.11127)
2. Zamir et al. **CycleISP: Real Image Restoration via Improved Data Synthesis.** CVPR 2020. [论文](https://arxiv.org/abs/2003.07761)
3. Afifi et al. **CIE XYZ Net: Unprocessing Images for Low-Level Computer Vision Tasks.** TPAMI, online 2021 / 2022. [论文](https://arxiv.org/abs/2006.12709)
4. Xing et al. **Invertible Image Signal Processing.** CVPR 2021. [论文](https://arxiv.org/abs/2103.15061)
5. Afifi et al. **Learning Multi-Scale Photo Exposure Correction.** CVPR 2021. [论文](https://arxiv.org/abs/2003.11596)
6. Kim et al. **ParamISP: Learned Forward and Inverse ISPs using Camera Parameters.** CVPR 2024. [论文](https://arxiv.org/abs/2312.13313)
7. Cui, Niu, Hu. **Unsupervised Exposure Correction.** ECCV 2024. [会议原文入口](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/986_ECCV_2024_paper.php)；[后上传 arXiv](https://arxiv.org/abs/2507.17252)
8. Reinders et al. **RAW-Diffusion: RGB-Guided Diffusion Models for High-Fidelity RAW Image Generation.** WACV 2025. [论文](https://arxiv.org/abs/2411.13150)
9. Long et al. **Enhancing Low-Light Images: A Synthetic Data Perspective on Practical and Generalizable Solutions.** AAAI 2025. [官方论文页](https://ojs.aaai.org/index.php/AAAI/article/view/32617)
10. Wang et al. **Towards Realistic Low-Light Image Enhancement via ISP Driven Data Modeling.** 2025 preprint. [论文](https://arxiv.org/abs/2504.12204)
11. Cui, Zhang. **UNICE: Training A Universal Image Contrast Enhancer.** 2025 preprint. [论文](https://arxiv.org/abs/2507.17157)
12. Kim et al. **RawGen: Learning Camera Raw Image Generation.** ECCV 2026（作者页标注）. [论文](https://arxiv.org/abs/2604.00093)；[项目](https://dy112.github.io/rawgen-page/)
13. Cui et al. **MESS: Multi-Exposure Sequence Synthesis for Generalizable Image Enhancement.** NeurIPS 2026 accepted（论文/作者标注）. [论文](https://arxiv.org/abs/2610.24680)；[代码](https://github.com/PolyU-VCLab/MESS)

关联入口：[总图 T05](../LITERATURE_MAP.md#t05数据与-pseudo-gt) · [survey 索引](README.md) · [维护规则](../archive/PAPER_WATCH_V3.md#持续专题综述)

## 2026-12-02｜按学习进展自适应合成监督：Dark-Zero
[Dark-Zero](../papers/arxiv-2611.41583.md)（GO-E / Bridge+Boundary refinement；主T05，次T03/T01/X01/T06）。旧路线：固定物理参数分布随机退化、以真实视频/RAW拟合真实退化（RawMoment，互补而非同任务）、冻结生成先验（MR. Illuminate CVPR26，不需训练低照恢复器）。新路线根据当前恢复器的短期学习收益更新退化策略；直接改造 AdaptiveISP 2024 的顺序控制器，原摘要核验，作者明确引用。Learning to Simulate / learning-progress curriculum 亦是机制前序，尚需深读。

离线：正常COCO RGB→逆sRGB→曝光/噪声/gamma/色增益四算子与顺序→合成低照→固定次数Solver更新→同对相对PSNR增益→PPO调策略。在线仅均值预处理+固定Solver一步；无在线Agent。Table3 DarkIR 三seed LOL full22.8392 vs uniform21.7617、frozen pretrained22.0461、absolute reward22.1020 dB；fixed与full LPIPS .1604/.1602几乎相同。**判断**：动态合成有条件增量，但PPO并非已证必要；同对训练后PSNR非独立真实验证收益，易奖励记忆/可学样本；逆sRGB非RAW、共享噪声随机变量不等价独立shot/read。400×600 FLOPs估计非端到端实测。强简单对照固定算子/预算，均匀 vs 分桶学习进展重采样，并用冻结真实验证集检查泛化。保留原物理数据合同和真实域评估，不自动扩张已有项目。原文 https://arxiv.org/html/2611.41583v1 ；前序 https://arxiv.org/abs/2410.22939 ；竞争 https://openaccess.thecvf.com/content/CVPR2026/html/Cho_MR._Illuminate_Zero-Shot_Low-Light_Image_Enhancement_with_Diffusion_Prior_CVPR_2026_paper.html 。


### 2026-12-10｜真实色卡校准的光谱正向合成（交叉证据）
[校准光谱渲染](../papers/arxiv-2612.12895.md)（T04主，T05次）：近距离色卡拟合→远距离实测验证→光谱渲染→同U-Net比较逐通道退化合成；真实色卡结果支持部分迁移，近距离简单模型反而更优，模拟-真实排序τ=.32–.68。监督可信须区分模型内部真值、实测局部GT与域外全图真实性；同数据规模比较物理合成与简化合成，并保留真实验证。主技术综合在[GT有效性](low-light-iqa-and-gt-validity.md)，不复制正文。
