# VAE-Aware HDR Representation for Image and Video Generation

- Last updated: 2026-12-06
- Main themes: T02
- Secondary themes: T03, X01
- Status: living survey；2026-12-06 历史补核与版本纠错，非新论文通知；无独立复现
- Scope: how HDR radiance is represented around a pretrained VAE or image/video diffusion model. Deterministic display conversion is compared only where its representation supplies a competing interface.

目录：[问题](#1-stable-problem-definition) · [竞争路线](#2-competing-representation-routes) · [前序与关系](#3-historical-anchors-and-relationships) · [Dark Matters证据](#4-dark-matters-evidence-and-critical-boundary) · [系统接口](#5-full-system-reconstruction) · [成立范围](#6-what-is-supported-assumed-and-not-established) · [缺口](#7-open-bottlenecks-and-minimal-discriminating-experiment) · [当前判断](#8-current-judgment) · [修订轨迹](#9-2026-12-06-核验与纠错) · [References](#references)

上级：[2024–至今 HDR 文献地图](../HDR/HDR_Papers_and_IQA.md)。本页仍是预训练 latent 中 HDR 表示的唯一技术综合；[未知 TMO 与可辨识性](blind-video-inverse-tone-mapping.md)维护相邻观测模型问题。

## 1. Stable problem definition

Pretrained image/video VAEs are usually trained on bounded, perceptually compressed SDR-like distributions. HDR radiance has a much wider dynamic range and different chromatic statistics. A poor input encoding can collapse shadow chroma or distort highlight/shadow structure before the generative model has any opportunity to recover it.

The central question is:

**Which invertible or near-invertible representation maps HDR radiance into a pretrained VAE's effective latent domain while preserving exposure behavior, chroma and recoverable scene information?**

## 2. Competing representation routes

| Route | Representative work | HDR representation | VAE/model adaptation | Main evidence | Main boundary |
|---|---|---|---|---|---|
| 潜空间曝光分支与decoder适配 | [LEDiff v2](../papers/arxiv-2412.14456.md)；首传2024、CVPR2025 | highlight/shadow exposure latents融合→linear HDR | 微调denoisers和VAE decoder，保留encoder坐标 | 原文§3–6有decoder/denoiser消融与HDR显示偏好实验 | 生成自然度不等于真实高光；原文未模拟输入噪声/codec |
| SDR base + color gain map | [GM-Diffusion, ICCV2025](../papers/doi-10.1109-ICCV51701.2025.01629.md) | 两个有界低bit组件组合HDR | 数据阶段VAE LoRA预测伪GM；再训练conditional GM denoiser并配合原SDR生成器 | 原文Fig.3/§3.2–3.3说明双层表示和无HDR-GT目标构造 | 整条pipeline并非全程冻结VAE；伪目标不提供独立radiance真值 |
| 感知均匀域直接HDR | [X2HDR v2](../papers/arxiv-2602.04814.md), 2026-10-28 | PU21/PQ↔HDR/RAW | 冻结VAE，仅denoiser LoRA | 原文§2–4比较VAE round-trip，并展示text-to-HDR与RAW重建 | RAW与未知ISP的SDR输入不互换；光度标度、文本生成和保真分别评估 |
| Cinematic log视频转换 | [LumiVid v1→v2](../papers/arxiv-2604.11788.md) | LogC3（2026-04-13 v1）→ACEScct（2026-10-07 v2） | 当前v2冻结LTX-2.5 VAE/DiT，dual-canvas LoRA | v2§3–4及官网：约300合成HDRI orbit clips；ARRI有GT、真实YouTube无GT | v1/v2同时改变系统配方，不可把提升全部归因于换曲线；旧LogC3对照不代表当前v2 |
| Log-Gamma radiance inpainting | [DiffHDR v3](../papers/arxiv-2604.06161.md), 2026-08-31 | Log-Gamma color space | 冻结Wan VAE/DiT，LoRA；支持mask/text/reference | §3.1/§4及编码消融；HDRI渲染视频补监督 | 静态HDRI的相机运动不等于完整动态场景GT；可生成合理radiance仍不唯一 |
| Exposure-equivariant encoding | [Dark Matters v1](../papers/arxiv-2611.13504.md) | 13参数可逆EquivFlow；曝光加法、尺度无关色度 | 冻结VAE；拟合前端encoding并训练视频adapter | 多冻结VAE的深暗色度与102clip端到端子集 | proxy/raw-SDR条件合同不同；未见ACES-like上LogC3 aggregate PSNR更高 |

**相邻接口：[UniHDR](../papers/arxiv-2611.40149.md)** 的分段HDR编码与decoder微调服务于噪声自适应测量锚定；它不是本表各encoding的受控横评。线性化锚的可辨识条件和失效放在[盲逆影调专题](blind-video-inverse-tone-mapping.md)。

## 3. Historical anchors and relationships

- **LumiVid (2026):** argues that a cinematic logarithmic encoding can align HDR imagery with pretrained generative-model latents and enable lightweight fine-tuning. The original LogC3 statement describes v1; the checked v2 uses ACEScct.
- **DiffHDR (2026):** formulates LDR-to-HDR as generative radiance inpainting in a video diffusion latent, using Log-Gamma and a synthetic HDR video data pipeline.
- **Dark Matters (2026):** shares the same representation-level problem, but explicitly models exposure equivariance and scale-independent chroma.

这些是共同表示问题下的竞争选择，不按时间先后画继承箭头。LEDiff改decoder、GM-Diffusion分解目标、X2HDR冻结VAE用PU21/PQ，与LumiVid/DiffHDR的log路线分别比较。Dark Matters原文明确将LumiVid/LogC3列为最近架构前序；这不表示它测试了LumiVid v2。Dark Matters与ReITM共享作者与技术体系，不计为两次独立复现。

## 4. Dark Matters: evidence and critical boundary

Dark Matters introduces EquivFlow, a compact invertible encoding that places exposure changes into additive shifts while retaining scale-independent chroma. The encoding is evaluated with pretrained image/video VAEs and integrated into an SDR-to-HDR video diffusion system using LTX-2.3 22B and IC-LoRA.

Reported setup:

- 5,780 training crops from 1,015 parent sequences;
- 102 end-to-end clips across ARRI, HDRTV4K and UPIQ;
- chroma-preserving objective is load-bearing in ablations;
- chromatic-fidelity gains are reported across tested settings.

At the VAE round-trip level, LogC3/Log-Gamma can match or slightly exceed EquivFlow on reconstruction R², yet their linearly recoverable chroma degrades sharply at −8/−10 EV; EquivFlow preserves more deep-shadow chroma. **2026-12-06指标纠正：**原文Table 2主要报告ΔC_TC_P（ΔE_ITP的色度成分），Table 3另给chroma L1、Δu′v′与ΔC_TC_P分解；旧页“六列ΔEITP”不够准确，不能把色度改善直接写成完整亮度—色差全面改善。Under matched Reinhard, EquivFlow has higher aggregate-fidelity point estimates; under the unseen ACES-like curve, the aggregate PSNR lead passes to LogC3. Because the conditioning reference differs, the authors attribute the result to the complete conditioning system rather than the encoding alone.

Important limits:

1. The EquivFlow and LogC3 end-to-end paths do not share an identical input contract: EquivFlow uses an inverse-tone-mapped scene-linear proxy, while the LogC3 comparison uses raw SDR input.
2. The encoding-selection panel has limited overlap with the ARRI test subset; the selection and test sets are not fully image-disjoint.
3. LogC3 remains stronger on aggregate PSNR for the unseen ACES-like curve. EquivFlow's strongest evidence is deep-dark chroma transport, not universal superiority across every metric.
4. EquivFlow fitting uses 15,000 steps; the IC-LoRA adapter uses 6,500 steps on 4×H100 80GB with effective batch 4; inference uses 30 diffusion steps. The 22B video diffusion system has no reported wall-clock training time, mobile or real-time deployment cost.
5. These LogC3 comparisons cannot establish superiority over the current LumiVid v2 ACEScct system. A matched ACEScct / PU21 / Log-Gamma / EquivFlow comparison has not been established here.

## 5. Full system reconstruction

以下是接口族，不是把上述论文组合后已实测的一套系统。目标先区分scene-linear可重曝光资产与display-referred HDR交付；两者的目标亮度/色域由数据生成或显示合同定义。

### Online inference

SDR video → scene-linear proxy / inverse tone mapping → selected HDR encoding → pretrained VAE → video diffusion prior → decode and inverse encoding → HDR video.

### Offline data and training

Paired SDR/HDR clips → representation selection and VAE round-trip tests → fit EquivFlow parameters → train/finetune video diffusion adapter with paired HDR supervision → evaluate chroma and radiance fidelity under seen/unseen tone curves.

### Agent/control layer

No agent is used. The encoding is a fixed representation module; there is no online candidate search or semantic judge.

**系统比较字段（2026-12-06）：** 输入是RAW、已线性化图还是未知SDR；HDR母数据的光度/色域；encoder/decoder冻结或微调；denoiser预算；对可靠观测的约束位置；最后交付EXR或显示HDR。训练成本、模型采样延迟与完整颜色转换/编解码成本分别记录。不能把“能编码更多动态范围”当成“生成器恢复了真实缺失信息”。

## 6. What is supported, assumed and not established

- **Literature-supported:** the input distribution seen by a pretrained VAE can constrain downstream generative reconstruction; log-like encodings can make HDR more compatible with pretrained priors.
- **Paper-local evidence:** EquivFlow transports deep-dark chroma across the tested VAE hosts and improves reported chromatic metrics in the selected end-to-end settings.
- **Design hypothesis:** exposure-equivariant coordinates may be more transferable across camera exposure and tone-curve variation than a fixed log encoding.
- **Not established:** universal superiority over LogC3/Log-Gamma, cross-camera robustness, mobile runtime, or recovery of physically unique HDR radiance from heavily clipped SDR.

## 7. Open bottlenecks and minimal discriminating experiment

The decisive experiment is a matched-input, matched-backbone comparison of ACEScct, PU21/PQ, Log-Gamma and EquivFlow; keep LogC3 as the historical LumiVid v1 baseline:

- same SDR input and inverse-tone-mapping contract;
- same frozen VAE, video backbone, adapter budget and training clips;
- held-out scenes and unseen tone curves;
- separate metrics for deep-shadow chroma, highlight reconstruction, temporal stability and aggregate radiance fidelity.

Do not conflate representation quality with the quality of the inverse-tone-mapped proxy or the strength of the diffusion prior.

**2026-11-14 cross-topic boundary:** [Blind inverse tone mapping and operator identifiability](blind-video-inverse-tone-mapping.md) adds a separate T02 branch: unknown SDR formation operator and clipped-region luminance bias. In contrast, this survey addresses HDR encoding before a frozen VAE (LogC3/Log-Gamma/EquivFlow). The studies are **complementary system interfaces**, not a validated combination or proof that one representation solves inverse-operator uncertainty. [Canonical card](../papers/arxiv-2611.15146.md).

## 8. Current judgment

A representation-level research branch is emerging around making HDR radiance compatible with pretrained VAE latents. The important variable is not “log versus linear” alone; it is whether the representation preserves exposure structure and chroma through the actual encoder. No single encoding is established as the winner.

**旧判断→新判断：** 旧页主要比较三种log样式；补核发现另有decoder适配、SDR+GM分解、PU21/PQ，以及LumiVid自身换到ACEScct。当前应按表示/条件合同/适配范围/预算比较。仍保留：VAE round-trip不等于端到端收益，生成高光不等于唯一真实radiance，当前文献没有建立普遍手机部署结论。

## 9. 2026-12-06 核验与纠错

- **LumiVid：** 重新读v1与v2的§3、编码表和系统说明；确认LogC3→ACEScct以及backbone/训练配方变化。保留2026-11-12旧记录的历史来源，更新当前版本；本轮没有声称完成全部实验逐项diff。
- **Dark Matters：** 重读v1的Table 1–4、输入合同、结果与补充选段，纠正色度指标名称，保留域外aggregate PSNR反例。
- **历史回填：** LEDiff、GM-Diffusion、X2HDR、DiffHDR已核原文选段；GM-Diffusion数据阶段的VAE LoRA与生成阶段分开。此页汇总系统位置，详细论文事实链接canonical card。
- **核验级别：** selected_sections_checked；未进行独立复现。下载到全文不自动等于逐页精读；GMNet等其他未精读锚点的证据状态沿[总图](../HDR/HDR_Papers_and_IQA.md)逐项记录。
- **待补：** 相同输入与光度合同下的新版本比较；实时长视频/跨相机及完整成本；与真实测量约束的接口尚未得到联合系统验证。

## References

- [LumiVid, arXiv:2604.11788](https://arxiv.org/abs/2604.11788)
- [DiffHDR, arXiv:2604.06161](https://arxiv.org/abs/2604.06161)
- [Dark Matters, arXiv:2611.13504](https://arxiv.org/abs/2611.13504)
- [LumiVid v1](https://arxiv.org/abs/2604.11788v1) · [v2](https://arxiv.org/abs/2604.11788v2) · [当前官方项目](https://hdr-lumivid.github.io/)
- [LEDiff v2](https://arxiv.org/abs/2412.14456v2)
- [GM-Diffusion, ICCV2025原文](https://openaccess.thecvf.com/content/ICCV2025/papers/Guan_HDR_Image_Generation_via_Gain_Map_Decomposed_Diffusion_ICCV_2025_paper.pdf)
- [X2HDR v2](https://arxiv.org/abs/2602.04814v2)
- [UniHDR v1](https://arxiv.org/abs/2611.40149v1)
- [2024–至今HDR总图](../HDR/HDR_Papers_and_IQA.md)

