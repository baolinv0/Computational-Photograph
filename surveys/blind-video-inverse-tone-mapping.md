# 未知 Tone Operator 下的视频逆影调：可辨识性、算子分布与亮度偏差

更新：2026-12-06｜主 T02，连接 T01/T03/T04/T05/X01；历史补核与边界修正，非新论文通知；未独立复现。上级：[2024–至今 HDR 文献地图](../HDR/HDR_Papers_and_IQA.md)。与[预训练VAE的HDR表示](vae-aware-hdr-representation.md)维护互补系统接口。

目录：[问题](#问题) · [竞争路线](#竞争路线不同系统接口不画继承箭头) · [历史记录](#2026-11-14-历史判断保留) · [补核与判断](#2026-12-06-补核与判断更新) · [可恢复系统方案](#可恢复系统方案) · [最小实验与缺口](#最小实验与缺口) · [References](#references)

## 问题
输入只有已经经历未知 Tone Mapping Operator (TMO) 与裁剪的8-bit SDR视频。**TMO未知**时，未裁剪信号可能部分约束其反变换，**饱和像素**对应一整段可能HDR辐射，无法仅凭输入辨识真实值。问题不是单纯“采用LogC3还是Log-Gamma”，而是观测模型的不确定性、归一化和潜空间亮度估计如何造成系统性过亮/过暗偏差。
目标是给出合理的 HDR 视频与明确的估计条件；非目标是宣称消失信息有唯一GT或手机camera端已实装。

## 竞争路线（不同系统接口，不画继承箭头）

| 路线/历史锚点 | 在线输入/控制/输出 | 离线训练与成立条件 | 失败/边界 |
|---|---|---|---|
| 手工反曲线（Banterle et al., 2006） | SDR + 选定扩张曲线→HDR | 人工经验/显示假设 | 在clip处无法还原真值 |
| 可利用的多帧观测与确定性回归（Eilertsen et al. 2017；HDRTVNet++；[VITM-TC, 2024](../papers/official-cvf2024-vitmtc.md)） | SDR序列→对齐/远帧线索/局部传播→HDR | 配对或合成HDR监督；邻帧确实含当前帧丢失的曝光信息 | 没有可用邻帧信号时仍不可辨识；普通视频不等于主动多曝光采集 |
| 生成先验（[LumiVid](../papers/arxiv-2604.11788.md)、[DiffHDR](../papers/arxiv-2604.06161.md)、[生成曝光栈后融合](../papers/arxiv-2605.14703.md)） | SDR视频→直接HDR latent或生成多EV视频→HDR | 预训练视频先验、HDR母数据及合成退化 | 生成的其他曝光不是新增测量；合理内容可能有亮度偏差 |
| 输入退化属性条件化（[RealRep](../papers/arxiv-2505.07322.md)）；单图测量锚相邻接口（[UniHDR](../papers/arxiv-2611.40149.md)） | 退化属性调节映射；或估iCRF→未饱和区域锚定 | RealRep为亮度/色度属性表征；UniHDR为全局单调iCRF近似与噪声估计 | 属性embedding不等于准确识别物理TMO；错误锚定可损害重建；UniHDR没有视频时序验证 |
| 多TMO训练边缘化+clipping-gated expectile（[ReITM](../papers/arxiv-2611.15146.md)） | SDR→无需测试时operator ID的video flow→HDR | 五TMO及HDR训练母数据、固定latent log-luminance readout | 超出训练TMO族仍失败；非对称损失需与同数据对称损失比较 |

历史锚点Banterle/Eilertsen等由ReITM Related Work确认，未在本轮重读完整原文，留backlog；VITM-TC、RealRep、LumiVid、DiffHDR、Tedla等、UniHDR和ReITM已核原文选段。与Dark Matters的VAE表示联系是综合推断，ReITM/Dark Matters共享作者与体系，不能计为独立重复证据。原页将X2HDR与LumaFlux统称“视频latent generator”过宽：X2HDR是逐图text/RAW生成；LumaFlux的逐帧生成与时序稳定器需另核，均不直接替代原生视频模型证据。

## 2026-11-14 历史判断（保留）

当时新增 [Reframing Video Inverse Tone Mapping...](../papers/arxiv-2611.15146.md)，v1首次公开 2026-11-11。下面保留旧记录和v1数值以维持判断轨迹；本轮未完成v1/v2所有表格逐项差异审计，这些数值不升级为v2核验结果：

- 作者先量化clipping区域有符号luminance error，并分析它随未知TMO变化；用冻结视频latent的固定affine log-luminance readout监督局部估计。
- 训练时把HDR母数据用5个TMO合成SDR，使模型对训练operator分布进行边缘化；对于不可观测的clipped tokens，仅在这些位置对上下偏差使用非对称expectile类权重。
- 同一主干与部分预算控制下，作者报告mean luminance RMSE 0.141相对其他公开方法0.179–0.341；within-paper单TMO对照的between-operator variance分量从2.7%/8.0%压到0.2%，但operator变化也增加了数据多样性。
- Filmic增益明显小于Hard-Clip/Severe，一种soft Grading operator上并非最优；out-of-family Severe仍失败，作者只训练一次独立run，且评价依赖光度对齐与HDR视频数据。
- 不能把三组测试或一篇论文称为通用operator不变性共识；这是新问题诊断+局部实证。

**旧→新：** 原地图关注如何在VAE前编码HDR或提升image fidelity；现在新开一条“未知成像算子与不可辨识区域”的T02路线，要求单独报告operator-generalization、signed bias、clipped-region fidelity；仍保留表示/超分/真实采集分离的旧判断。

## 2026-12-06 补核与判断更新

### 观测、生成与退化条件需要分开

[VITM-TC](../papers/official-cvf2024-vitmtc.md)（CVPR2024，历史补齐）用Global Sample与Local Propagate查找远帧曝光线索，再通过亮度鲁棒对齐和特征传播利用这些线索。原文§3–4、Table 1支持“普通SDR视频里可能存在可利用观测”，并不保证一段全程过曝的视频可恢复真值。其HDM/LiU/MPI量化测试的SDR由HDR模拟，另有iPhone13实拍定性结果，真实SDR结果不能冒充配对实拍HDR测量。

[RealRep](../papers/arxiv-2505.07322.md)（首传2025-05-12，当前v4）把亮度/色度退化属性分开学习，以条件归一化控制全局/局部转换。原文HDRTV4K/HDRTV1K实验支持所测未见退化泛化；这种属性表征没有证明能够唯一识别成像算子，显示参考PQ/BT.2020目标也不能直接替换scene-linear radiance合同。

[Generating HDR Video from SDR Video](../papers/arxiv-2605.14703.md)（2026-05-14首传；已核v2）让视频扩散模型生成−4/0/+4 EV的线性SDR序列，再用VMM融合，保持VAE在原生SDR域。这为直接HDR编码提供竞争接口；三组由模型生成的brackets共用同一输入，不是三次实测。固定曝光范围、快速运动/切镜及VAE细节损失仍是失败条件。LumiVid的当前v2采用ACEScct，v1才是LogC3；详细版本纠错复用[表示专题](vae-aware-hdr-representation.md#9-2026-12-06-核验与纠错)。

### ReITM v2：将“可边缘化”收窄到已覆盖的算子族

本轮原文PDF页眉为 **v2，2026-11-16**；重新核了主文及附录G/H/J，未声称完成全部版本差异核验。最有判断价值的边界是：

- 域外Severe仍保留失败；Filmic的优势较窄，并非稳定支配所有指标。HDRTVNet++在个别传统指标上仍可更强。
- 以GT中位亮度做全局对齐会重新分配阴影/中间调/高光误差，论文量化主要是相对光度合同，不是绝对scene radiance标定。
- 每种stack只有单次训练；clip bootstrap反映测试clip变异，不能当作跨训练seed的可靠性。
- 附录中的测试时operator自估尝试没有奏效；这支持继续保留多TMO训练基线，不能推出“所有输入估曲线都不可行”。

**判断变化：** “多算子训练可能降低未知TMO的亮度偏差”保留；收窄为“在训练族支持及所测数据内的局部证据”。暂不将其作为跨相机、局部ISP或任何TMO不变性的通用方案。

### UniHDR：测量锚定的价值取决于线性化与噪声

[UniHDR](../papers/arxiv-2611.40149.md)（v1 2026-11-29；2026-12-02已入候选，本轮补审）是单图相邻路线。两个无锚DiT步骤先估HDR与单调iCRF，把未饱和输入线性化成latent锚；十步主采样按噪声估计在最后K步解除锚定，干净输入可做像素paste-back。这里的“single pass”是一个canvas，不是一次网络forward；通常有十二次transformer评估。

原文Table 4全景消融的PU21-PSNR依次为：无锚29.65、错误sRGB锚23.75、自估iCRF锚32.57、oracle曲线35.90。条件相同的这一组反证说明**错误硬约束可比不约束更差**，不是“保留输入越多越好”。SI-HDR测试因噪声仅29%场景启用锚；全景约98%，总榜提升不能统一归因于锚定。20B主干/数据/decoder及训练配方也需分开归因。输出是相对于输入饱和阈值的scene-linear HDR，仍需GT标量对齐；全局单调CRF不能表示所有局部tone mapping或色彩ISP，且本轮没有视频时序证据。

**系统判断：** 真实可用邻帧优先提供额外观测；没有观测的饱和区只能输出受条件约束的估计。对于生成系统，可靠测量保持、域外退化与噪声容错应独立审计。上述论文形成竞争和互补关系，本页没有宣称它们组合后已实现或验证。

## 可恢复系统方案
**目标/非目标：** 未知TMO下SDR视频升级HDR，降低有符号偏差；不是恢复场景唯一radiance truth。
**训练离线：** HDR源数据→物理/感知TMO族合成SDR视频→冻结VAE潜坐标log-luminance readout→以已知HDR supervision训练视频latent流LoRA→损失基于是否饱和选择对称或非对称权重→独立未见operator与素材评价。
**在线：** SDR流→检查可用时域线索及输入成像合同→选择多帧回归、属性条件回归或视频生成执行器→HDR radiance proxy/显示HDR→颜色编码与显示交付。ReITM无需测试时operator oracle；UniHDR自估iCRF只是单图分支的已发表接口，并非本视频链已验证模块。视频模型及编码的真实E2E成本未有手机实测。
**Agent层：** 原论文没有；外部代理选定保守/生成强度是尚未验证的组合。
**强简单baseline：** 同样五TMO训练的对称损失、one-TMO训练的非对称损失、固定曲线/轻量Gain Map回归、可用邻帧融合；测量锚额外比较不锚、输入paste-back、估曲线、已知曲线。operator estimator失败也应保留，不能只报告更复杂成功版本。控制数据量、VAE/网络及预算。
**评测：** CVVDP/PU21-PSNR之外记录operator分层、clipped/unclipped、signed L error、跨TMO偏差、时间稳定与GT亮度/CRF对齐依赖；推理是否需要GT单列。渲染球体等任务验证与一般感知分数分开，NR-IQA不代替保真。相邻[IQA Map](artifact-grounded-reward-and-verification.md)定位于Q1/H1，只有实际任务效用实验才连Q5。
**成本：** frozen video backbone + LoRA及潜VAE和视频解码；不能用训练步数代替部署时延。

## 最小实验与缺口

固定相同HDR clip总数、不同曲线所产生的图像总数、冻结VAE与backbone；2×2比较 single/multi TMO × symmetric/expectile loss，在训练族内和族外各分clipped/unclipped报告signed bias及真实内容评价。

**Backlog：** HDRTVNet++、LumaFlux的独立原文重审；跨数据源/相机分割；非单调局部TMO与色彩ISP的联合影响；长视频/切镜/快速运动；UniHDR锚定迁移到视频时的曲线漂移与时间噪声。首先判断瓶颈是执行器缺好候选、采样找不到，还是选择器选错，不因新评价指标默认瓶颈属于judge。

**记录范围：** 本轮是selected_sections_checked、历史回填/纠错，无独立复现。未读取用户私有计划/实验，故不声称项目已实现/实测，亦不据此扩大已有AE–TM课题。

## References

- [arXiv v1 full HTML](https://arxiv.org/html/2611.15146v1) · [card](../papers/arxiv-2611.15146.md)
- [ReITM v2原文](https://arxiv.org/pdf/2611.15146v2)
- [VITM-TC, CVPR2024原文](https://openaccess.thecvf.com/content/CVPR2024/papers/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.pdf)
- [RealRep v4](https://arxiv.org/abs/2505.07322v4)
- [Generating HDR Video from SDR Video v2](https://arxiv.org/abs/2605.14703v2)
- [UniHDR v1](https://arxiv.org/abs/2611.40149v1)
- [LumiVid](https://arxiv.org/abs/2604.11788)
- [DiffHDR](https://arxiv.org/abs/2604.06161)
- [Dark Matters card](../papers/arxiv-2611.13504.md)
- [VAE-aware HDR survey](vae-aware-hdr-representation.md)
- [HDR数据与Pseudo-GT专题](../HDR/HDR_Dataset_References_and_PGT.md)
- [2024–至今HDR总图](../HDR/HDR_Papers_and_IQA.md)

