# HDR Data Taxonomy for SDR→HDR / Video HDR

> Last checked: 2026-09-09；2026-12-06 增量核验 Real-HDRV / S2R-HDR / RawHDRV / MELD 的输入与 GT 边界，未重新核验本页其余历史数字。  
> Scope: data construction for **SDR→HDR / inverse tone mapping / Video HDR**, with emphasis on the current project: **same-EV, 8-bit compressed SDR video from smart glasses → HDR on phone**.

### 2026-12-14｜多曝光 bracket 条件合成（增量索引）
[HBS/HFANet](../papers/arxiv-2612.17838.md)：保持共享ISP、帧级曝光/运动、局部遮挡之间条件关系；与S2R-HDR渲染+适配互补，目标是参考时刻线性HDR而非显示TM。原始/独立/条件采样45.03/45.26/45.41 μ-law PSNR（Kalantari表5）；单独联合依赖增益0.15dB。主综述见[成像训练数据](../surveys/imaging-training-data-synthesis.md)，非新采集策略。

## 目录

- [1. 总览：HDR 数据一般分哪几类](#overview)
- [2. A类：真实 HDR → 合成 SDR](#class-a)
  - [2.1 真实 HDR 母数据的来源](#hdr-source-types)
  - [2.2 从 HDR 合成 SDR 的五个层级](#sdr-synthesis)
- [3. B类：真实 SDR + 真实 HDR Pair](#class-b)
  - [3.1 Existing delivery pair](#delivery-pair)
  - [3.2 Professional independent grading pair](#grading-pair)
  - [3.3 Physical camera SDR/HDR pair](#physical-pair)
- [4. C类：真实多曝光输入 + HDR GT](#class-c)
  - [4.1 采集输入与标签来源分别登记](#capture-label-audit)
- [5. D类：真实 SDR + Pseudo HDR](#class-d)
  - [5.1 相邻分支：MEF 显示参考不等于 Pseudo HDR](#mef-display-reference)
- [6. 四类数据的真实性与适用性对比](#comparison)
- [7. 当前项目建议的数据组合](#project-recommendation)
- [8. 关键数据集示例](#examples)
- [9. 使用数据时必须明确的标签](#metadata)
- [10. 论文 / 官方资源链接](#references)

---

<a id="overview"></a>
## 1. 总览：HDR 数据一般分哪几类

从 **“SDR 和 HDR 分别是怎么来的”** 出发，训练 / 测试数据最清楚可以分为四类：

```text
                         SDR→HDR Data
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
 A. Real HDR             B. Real SDR/HDR     C. Real Multi-
 + Synthetic SDR             Pair              Exposure HDR
          │                   │                   │
          │           ┌───────┼────────┐          │
          │           ▼       ▼        ▼          │
          │       Delivery  Pro-grade  Physical   │
          │        Pair      Pair      Pair        │
          │
          └────────────────────────────────────────────┐
                                                       ▼
                                           D. Real SDR + Pseudo HDR
```

### 一句话判断

- **A 类**：最容易规模化，适合做大规模训练；风险是 synthetic→real domain gap。
- **B 类**：最有价值，但“真实 pair”内部差异很大，必须说明 pair 是怎样建立的。
- **C 类**：物理信息最充分，但输入假设通常是多曝光，不等同于 same-EV SDR→HDR。
- **D 类**：目标域最真实，工程上很实用；但 HDR target 不是严格物理 GT。

---

<a id="class-a"></a>
## 2. A类：真实 HDR → 合成 SDR

这是当前 SDR→HDR / ITM 最常见的数据构造方式。

```text
Real HDR source H
        ↓
Synthetic SDR formation D(·)
        ↓
Synthetic SDR S
        ↓
(S, H) paired training data
```

数学上可写成：

\[
S = D(H; \theta)
\]

其中 \(H\) 是真实 HDR 内容，\(D\) 是人为定义的 SDR formation / degradation pipeline，\(\theta\) 是曝光、Tone Mapping、CRF、量化、压缩等参数。

<a id="hdr-source-types"></a>
### 2.1 真实 HDR 母数据的来源

> **阅读规则：**“代表数据”列中的具体数据集 / 项目名可直接点击。优先链接正式论文；若数据集没有独立 canonical paper，则链接官方 dataset / repository；同时存在论文和数据页时给出 `Paper` / `Project` 辅助入口。

| HDR 来源 | 原始 HDR 怎么得到 | 代表数据 | 优点 | 局限 | 对当前项目价值 |
|---|---|---|---|---|---|
| **Professional HDR Master / Graded HDR** | 影视制作 / DI / mastering 流程直接生成 PQ / HLG HDR master | [Netflix **Sol Levante**](https://opencontent.netflix.com/) | HDR rendering、色彩、峰值亮度较规范 | 内容偏 PGC / cinematic，不等于 camera scene GT | **高：作为 HDR rendering / color target** |
| **Consumer HDR UGC** | 手机等消费设备直接拍摄 HLG / PQ HDR video | [**LIVE UGC-HDR**](https://live.ece.utexas.edu/research/LIVE_UGC_HDR/index.html)；[**CHUG**](https://arxiv.org/abs/2510.09879) ([Project](https://shreshthsaini.github.io/CHUG/)) | 内容分布接近日常拍摄、运动、曝光变化、真实 UGC | SDR counterpart 通常没有现成 GT | **很高：最接近眼镜/手机消费场景** |
| **Professional / Multi-sensor HDR Capture** | 双机、多传感器或专用 HDR camera 直接捕获高动态范围视频 | [**HdM-HDR-2014**](https://www.hdm-stuttgart.de/vmlab/hdm-hdr-2014/) ([Paper](https://www.hdm-stuttgart.de/~froehlichj/hdm-hdr-2014/Paper_Jan%20Froehlich_Creating%20Cinematic%20Wide%20Gamut%20HDR-Video%20for%20the%20Evaluation%20of%20Tone%20Mapping%20Operators%20and%20HDR-Displays_SPIE-EI_2014.pdf))；[**LiU HDRv**](https://computergraphics.on.liu.se/hdrv_itn_liu/HDRv.php)；[MPI-HDRv](https://openaccess.thecvf.com/content/CVPR2024/html/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.html) | HDR 动态范围可信，可作为高质量 HDR mother data | 设备、场景分布偏实验 / cinematic | **很高：尤其适合 controlled temporal synthesis** |
| **Multi-exposure HDR Reconstruction** | 同一场景拍摄不同曝光，再做对齐/融合得到 HDR | [Fairchild HDRPS](https://markfairchild.org/HDR.html) ([Paper](https://library.imaging.org/cic/articles/15/1/art00044))；[Kalantari17](https://cseweb.ucsd.edu/~viscomp/projects/SIG17HDR/) | HDR GT 与曝光物理关系清楚 | 动态场景可能有 motion / merge artifact；常见于 image | **中：适合单图/物理验证** |
| **CG / Rendered HDR** | 渲染器直接输出 scene-linear HDR / EXR | [S2R-HDR](../papers/arxiv-2504.07667.md)（[原论文](https://arxiv.org/abs/2504.07667) / [官方项目](https://openimaginglab.github.io/S2R-HDR/)） | 可控制 HDR、运动、深度等监督并扩大覆盖 | 属于合成母数据，不能归为真实相机 HDR；仍有 optics / ISP / sensor 域差 | **条件价值：渲染预训练配合真实适配；不能单独证明实拍泛化** |

**S2R-HDR 的分类补充（2026-12-06，backfill）：**它属于合成 HDR 母数据，区别于本节的真实拍摄母数据。官方论文/数据说明给出 UE5 生成的 1,000 段 × 24 帧，共 24,000 张 1920×1080 HDR，并提供 flow、depth、normal、albedo 等辅助量；linear HDR/EXR 是虚拟场景真值。主文 Tables 2–4 与 Appendix Tables 14–15 应按“数据规模、真实适配、网络机制”分别解读。尤其 Appendix Table 14 的 HDRFlow / DeepHDRVideo / PSNR-μ 对照中，仅 S2R 为 43.13，Vimeo+Sintel 为 43.25，S2R 后用 Real-HDRV 微调为 43.51；它支持混合训练和域适配的条件价值，不支持“合成数据普遍胜过真实数据”。完整比较复用 [canonical 卡](../papers/arxiv-2504.07667.md)。

### 代表性的真实 HDR mother data

#### HdM-HDR-2014

- 来源：Hochschule der Medien Stuttgart。
- 类型：真实 cinematic HDR video。
- 采集：专业电影摄影机 + 双曝光 / mirror rig HDR capture。
- 动态范围：最高约 18 stops。
- 特点：专门包含高光进出画面、brightness change、skin、specular、饱和颜色等 HDR 难例。
- 适合：从同一真实 HDR video 人为生成 **Fixed-EV / AE-varying / bracketed** SDR，用于受控 temporal ablation。
- [Dataset](https://www.hdm-stuttgart.de/vmlab/hdm-hdr-2014/) · [Paper PDF](https://www.hdm-stuttgart.de/~froehlichj/hdm-hdr-2014/Paper_Jan%20Froehlich_Creating%20Cinematic%20Wide%20Gamut%20HDR-Video%20for%20the%20Evaluation%20of%20Tone%20Mapping%20Operators%20and%20HDR-Displays_SPIE-EI_2014.pdf)

#### LiU HDRv

- 来源：Linköping University HDR Video Repository。
- 类型：真实 HDR video，OpenEXR。
- 采集：多传感器 HDR camera；原系统约 2336×1752、最高 30 fps、>24 f-stops，公开版本常为 1280×720 OpenEXR。
- 特点：经典 HDR-video source，长期被 HDR reconstruction / tone mapping 工作复用。
- 适合：扩充真实 HDR scene diversity，与 HdM 共同作为 synthetic SDR 的 HDR GT。
- [Repository](https://computergraphics.on.liu.se/hdrv_itn_liu/HDRv.php) · [Resources](https://computergraphics.on.liu.se/hdrv_itn_liu/Resources.php)

#### LIVE UGC-HDR

- 类型：真实消费级 HDR UGC 视频。
- 基本规模：2,153 个 HDR source videos。
- 来源：iPhone amateur-user HDR capture，包含 HLG / Rec.2100 consumer content。
- 适合：生成更接近真实 UGC 的 SDR training distribution。
- [Dataset](https://live.ece.utexas.edu/research/LIVE_UGC_HDR/index.html)

---

<a id="sdr-synthesis"></a>
### 2.2 从 HDR 合成 SDR 的五个层级

#### Level A — Simple Tone Mapping

最简单形式：

\[
S = T(H)
\]

典型操作：

- Reinhard / Hable / Drago 等 global TMO；
- simple shoulder / toe；
- gamma；
- saturation / exposure variation。

```text
HDR
 ↓
Global TMO
 ↓
SDR
```

**优点**：简单、便宜、容易规模化。  
**问题**：很容易学成某个固定 \(T^{-1}\)，与真实 camera ISP 差距大。

---

#### Level B — Multi-TMO / Multi-style SDR

```text
                  ┌─ TMO 1
HDR ──────────────┼─ TMO 2
                  ├─ TMO 3
                  ├─ ...
                  └─ TMO N
```

进一步变化：

- global / local TMO；
- shoulder / toe strength；
- saturation；
- spatial strength；
- temporal mode。

**代表思路**：[LIVE-TMHDR](https://live.ece.utexas.edu/research/LIVE_TMHDR/index.html) ([Paper](https://arxiv.org/abs/2403.15061))、[LumaFlux](https://arxiv.org/abs/2604.02787) ([Code](https://github.com/shreshthsaini/LumaFlux)) data pipeline。  
**价值**：避免模型只拟合一个 Tone Mapping inverse，提升未知前端 TM 的鲁棒性。

---

#### Level C — Camera Imaging Model

比简单 TMO 更物理：

\[
S = Q\left[f\left(\operatorname{clip}(E\cdot H + n)\right)\right]
\]

其中：

- \(E\)：Exposure；
- \(n\)：Noise；
- `clip`：sensor / signal clipping；
- \(f\)：CRF / Gamma；
- \(Q\)：8-bit quantization。

```text
HDR radiance
   ↓
Exposure
   ↓
Noise
   ↓
Clipping
   ↓
CRF / Gamma
   ↓
Quantization
   ↓
8-bit SDR/LDR
```

**代表场景**：[AIM 2025 ITM](https://openaccess.thecvf.com/content/ICCV2025W/AIM/html/Wang_AIM_2025_challenge_on_Inverse_Tone_Mapping_Report_Methods_and_ICCVW_2025_paper.html)、[VITM-TC](https://openaccess.thecvf.com/content/CVPR2024/html/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.html) ([Code](https://github.com/ye3why/VITM-TC/)) 等 synthetic LDR protocol。  
**适合研究**：clipped highlight、exposure ambiguity、CRF inversion。

---

#### Level D — ISP-like Synthetic SDR

对当前眼镜项目更理想：

```text
HDR
 ↓
Exposure / AE
 ↓
Tone Mapping / Local TM
 ↓
Color / CCM / WB
 ↓
Denoise
 ↓
Sharpen
 ↓
Gamut Compression
 ↓
8-bit Quantization
 ↓
H.264 / H.265 Compression
 ↓
Synthetic glasses SDR
```

可抽象为：

\[
S = D_{ISP+Codec}(H; \theta)
\]

其中：

\[
\theta = \{EV, TM, CCM, AWB, DNR, Sharpen, Gamut, Quant, Codec, ...\}
\]

**这是当前项目最值得建设的数据引擎方向。**  
目标不是“模拟所有 ISP”，而是让 synthetic SDR 的信息损失与真实眼镜 SDR 尽可能接近。

---

#### Level E — Video-aware Synthetic SDR

除了空间退化，还要显式控制时间参数 \(\theta_t\)。

##### Fixed-EV

```text
Frame:  t-2   t-1   t   t+1   t+2
EV:      0     0    0    0     0
TM:     TM0   TM0  TM0  TM0   TM0
```

用于回答：

> **严格 same-EV 多帧究竟能增加多少真实信息？**

##### Smooth AE variation

```text
EV:  0 → -0.2 → -0.5 → -0.3 → 0
```

用于模拟普通相机 AE history。

##### Exposure-diverse / bracket-like

```text
EV:  0 → -1 → 0 → -1 → 0
```

用于研究 temporal exposure complementarity，但**不应与 Fixed-EV 结果混为一谈**。

##### TM / ISP temporal variation

可以单独改变：

- TM strength；
- local contrast；
- saturation / WB；
- denoise / sharpening；
- codec state。

用于研究 flicker、history stability、reference switching。

---

<a id="class-b"></a>
## 3. B类：真实 SDR + 真实 HDR Pair

“真实 pair”必须继续细分，不能简单写成 `Real SDR/HDR GT`。

<a id="delivery-pair"></a>
### 3.1 Existing Delivery Pair

```text
Original content
   ├─ Existing real SDR delivery
   └─ Existing real HDR delivery
```

特点：

- SDR 和 HDR 都是真实存在的成品版本；
- 中间 mastering / grading / transcoding pipeline 往往不完全可知；
- 两个版本可能并非严格 pixel-perfect 同源处理。

代表：

- [**HDRTV1K — A New Journey From SDRTV to HDRTV**](https://openaccess.thecvf.com/content/ICCV2021/html/Chen_A_New_Journey_From_SDRTV_to_HDRTV_ICCV_2021_paper.html)（[Code/Data](https://github.com/chxy95/HDRTVNet)）。

适合：

- public benchmark；
- output-to-output SDR→HDR mapping；
- 预训练 / 横向论文比较。

不适合宣称：

> HDR = 原始场景 radiance GT。

---

<a id="grading-pair"></a>
### 3.2 Professional Independent Grading Pair

```text
Same source / master
        │
        ├─ Professional SDR grading → SDR
        │
        └─ Professional HDR grading → HDR
```

特点：

- SDR / HDR 都是人为真实制作的；
- 不是“先有 HDR，再用算法 TMO 生成 SDR”；
- 更接近专业制作中“好的 SDR / HDR 应该怎样表达”。

代表：

- [**xDR Dataset**](https://www.sciencedirect.com/science/article/pii/S0923596526000536)：同一内容 native SDR / HDR grading；
- [**HDRMovie7K — HDRMovieformer**](https://ojs.aaai.org/index.php/AAAI/article/view/37578)：cinematic / DCDM-related SDR-HDR mapping。

适合：

- 检查 synthetic TMO inverse 是否偏离真实 grading；
- 研究 brightness / chroma / gamut mapping；
- 作为 perceptual / rendering target。

局限：

> HDR target 是 **creative / mastered target**，不是 physical scene GT。

---

<a id="physical-pair"></a>
### 3.3 Physical Camera SDR/HDR Pair

这是当前项目最理想、但公开数据最少的一类：

```text
                         ┌─ Target glasses / SDR pipeline
Scene / optics / time ───┤        ↓
                         │     Real 8-bit SDR
                         │
                         └─ HDR reference capture
                                  ↓
                             HDR reference
```

理想条件：

- 同一时刻 / 高时间同步；
- 同视角或可高精度几何对齐；
- reference HDR 有足够动态范围；
- 亮度 / 色彩 reference 明确；
- 能记录 target camera 的真实 ISP + codec output。

得到：

\[
(S_{real\ glasses}, H_{reference})
\]

这类数据最能验证：

> 从真实眼镜 SDR 到可信 HDR reference 的实际恢复能力。

**对当前项目价值：S++，建议通过自采平台建立。**

---

<a id="class-c"></a>
## 4. C类：真实多曝光输入 + HDR GT

```text
Short exposure
Long exposure
Short exposure
       ↓
Alignment / fusion / HDR GT
```

或者 RAW：

```text
RAW EV-3
RAW EV0
   ↓
HDR reference
```

代表：

- [**DeepHDRVideo — HDR Video Reconstruction: A Coarse-To-Fine Network and a Real-World Benchmark Dataset**](https://openaccess.thecvf.com/content/ICCV2021/html/Chen_HDR_Video_Reconstruction_A_Coarse-To-Fine_Network_and_a_Real-World_Benchmark_ICCV_2021_paper.html)（[Dataset/Code](https://github.com/guanyingc/DeepHDRVideo-Dataset/)）；
- [**Real-HDRV — Towards Real-World HDR Video Reconstruction**](https://openaccess.thecvf.com/content/CVPR2024/html/Shu_Towards_Real-World_HDR_Video_Reconstruction_A_Large-Scale_Benchmark_Dataset_and_CVPR_2024_paper.html)；
- [**Kalantari13 — Patch-Based High Dynamic Range Video**](https://web.ece.ucsb.edu/~psen/PaperPages/HDRVideo/)。

特点：

- LDR/RAW 输入是真实采集；
- HDR reference 也有较强物理依据；
- exposure diversity 真实存在。

价值：

- multi-exposure alignment；
- motion / ghosting；
- exposure fusion；
- future capture-side HDR design。

但对当前项目必须明确：

> **Alternating / bracketed exposure ≠ Same-EV compressed SDR video。**

因此不能直接拿这类 benchmark 的 PSNR 与当前算法做公平比较。

<a id="capture-label-audit"></a>
### 4.1 采集输入与标签来源分别登记

“使用真实相机”只回答样本来源；“HDR 标签如何获得”还需要检查是否同时曝光、是否允许场景状态停顿、是否经过对齐/融合及筛选。以下是 2026-12-06 的原文增量核验，主综述仍使用 [HDR 文献地图与评价](HDR_Papers_and_IQA.md)。

| 数据/论文 | 模型看到的输入 | HDR 标签怎样建立 | 监督能证明什么 | 主要边界 |
|---|---|---|---|---|
| [Real-HDRV](../papers/arxiv-2405.00244.md)，CVPR 2024 | 由真实相机样本构成的交替曝光 LDR 视频 | Canon R6 Mark2；每个近静态场景状态拍 7 张不同曝光并融合，再人工移动相机/物体到下一状态；500 对序列、约 28,000 LDR 帧/4,000 HDR 标签（原文 §3） | 保留真实相机噪声/响应；同架构换数据的对照可以分析真实域训练价值 | staged capture，不是连续动态同时 HDR GT；栈内运动、运动模糊、闪烁和遮挡转变仍有边界 |
| [RawHDRV](../papers/arxiv-2609.27274.md)，2026 | **同曝光** Bayer RAW 短序列，论文模型使用 3 帧 | IMX989 顺序采集 7 曝 EV−3…+3 并融合目标；400 段、2,455 对，单段 5–8 帧，10-bit 4096×3072；另有 10 段 IMX921 跨传感器测试（原文 §IV–V、Fig. 4、Tables IV/VII） | 研究 RAW 域多帧可靠观测互补及有限跨传感器迁移 | 这是**输入同曝光、标签用包围曝光**，不能归为线上交替曝光输入；顺序包围、融合及错位筛选不是动态同步真值 |

两种协议都能提供有价值的实拍监督，却不应把“真实采集 + HDR reference”压缩成一个绝对的 physical GT 标签。索引至少分别记录 `inference_exposure_pattern`、`label_exposure_pattern`、`capture_temporal_protocol`、`fusion/filtering` 与 `cross_camera_test`。RawHDRV 的以上数字来自本轮原文核验的 [canonical 卡](../papers/arxiv-2609.27274.md)；未把其表中对交替曝光帧率的笼统归纳扩成通用结论。

---

<a id="class-d"></a>
## 5. D类：真实 SDR + Pseudo HDR

这是产品工程中非常现实的一类：

```text
Real glasses SDR
       ↓
High-quality teacher / existing HDR pipeline /
professional grading / generator / PGT selector
       ↓
Pseudo HDR target
```

例如：

- 当前已有厂商 HDR pipeline output；
- offline high-quality HDR model；
- professional colorist output；
- [LumaFlux](https://arxiv.org/abs/2604.02787) / diffusion HDR candidate；
- 多候选 + HDR-IQA / human selection 得到的 PGT。

形成：

\[
(S_{real}, H_{pseudo})
\]

优点：

- **输入 domain 100% 是目标眼镜真实 SDR**；
- 能直接用于 target-domain adaptation；
- 很适合产品型“目标 HDR rendering”任务。

局限：

- HDR target 不是严格 physical ground truth；
- teacher bias / generator hallucination 会进入训练；
- 必须标注为 `Pseudo / Teacher / Target Rendering`，不能写成 Scene GT。

<a id="mef-display-reference"></a>
### 5.1 相邻分支：MEF 显示参考不等于 Pseudo HDR

[MELD](../papers/arxiv-2612.03783.md)（2026-12-02 v1）扩展了“教师外观→受限表示→训练目标”路线，但它的监督是 **MEF 的显示融合 reference**，不能因为输入是多曝光就登记成 HDR radiance GT。其离线链是 GPT-Image-2 教师外观 → 配准 → 双曝光 low-rank bilateral-grid 投影 → 从原始曝光像素在 native 分辨率重渲染 PGT；在线学生从缩略图预测网格，再对原分辨率双曝光 RGB 做局部 3×7 仿射融合（原文 §§3–4、补充 S1/S2）。

| 属性 | MELD 已建立的证据 | 不应混入的含义 |
|---|---|---|
| 目标定义者 | 生成教师的曝光、颜色和影调偏好，经可渲染表示投影 | 实际场景辐射量或标定亮度 |
| 内容来源 | 原始双曝光像素参与 native 分辨率仿射渲染 | 仿射系数、偏置与空间变化本身并非严格无幻觉证明 |
| 训练监督 | 投影后的 teacher reference | 独立采集的物理 GT |
| 评价 | Table 4 的 PSNR/色差是对投影 reference 的拟合；主表多为 NR/感知/审美/融合指标 | 真实 HDR 保真或所有运动条件的候选选择可靠性 |

因此保留 `Teacher / Pseudo HDR` 给真正输出 HDR 的教师目标；为这类相邻分支增加 `Teacher-projected MEF Display Reference`。这项更新是 **Boundary refinement + Bridge**：保留 PGT 的工程价值，同时分清目标域、监督依据与最终可证明的结论。技术正文复用 [MELD 卡片](../papers/arxiv-2612.03783.md) 与 [HDR 主地图](HDR_Papers_and_IQA.md)。

---

<a id="comparison"></a>
## 6. 四类数据的真实性与适用性对比

| 类型 | SDR 是否真实 | HDR 是否真实 | Pair 是否物理严格 | 是否易规模化 | 主要价值 | 当前项目适用度 |
|---|---:|---:|---:|---:|---|---:|
| **A. Real HDR + Synthetic SDR** | 否 | 是 | 是（synthetic mapping 已知） | **高** | 大规模训练、controlled ablation | **S** |
| **B1. Existing SDR/HDR delivery pair** | 是 | 是 | 通常否 | 中高 | 公共 benchmark / output mapping | **A** |
| **B2. Professional SDR/HDR grading pair** | 是 | 是 | 不追求 scene-physical GT | 低 | 真实 HDR rendering target | **A/S-评价** |
| **B3. Physical camera SDR/HDR pair** | 是 | 是 | **最高** | **低** | target-device 真正恢复 / 验收 | **S++** |
| **C. Real multi-exposure + HDR GT** | 是 | 是 | 高 | 中低 | 多曝光 reconstruction / future capture | **C（当前）/ A（未来）** |
| **D. Real SDR + Pseudo HDR** | **是** | Pseudo | 否 | 中高 | target-domain adaptation / PGT | **S-工程** |

### 重要原则

1. `Real HDR` 不代表 `Real SDR/HDR pair`。
2. `Real SDR/HDR pair` 不代表 `physical scene GT`。
3. Professional grading HDR 是可信的 **rendering target**，不是场景辐射真值。
4. Multi-exposure HDR 数据虽然物理信息强，但输入条件与 same-EV SDR 不同。
5. Pseudo HDR 可以非常有工程价值，但必须与真实 GT 分开命名。

---

<a id="project-recommendation"></a>
## 7. 当前项目建议的数据组合

当前项目不建议等待一个“完美的大规模真实 SDR/HDR 数据集”，而应组合不同数据类型。

### 7.1 大规模训练主体

> **Real HDR → diverse ISP-aware synthetic SDR**

建议 HDR source pool：

```text
Consumer HDR UGC
LIVE UGC-HDR / CHUG source
       +
Professional / cinematic HDR
Sol Levante / other HDR masters
       +
Real HDR capture
HdM / LiU / MPI
```

再通过：

```text
Multi-TMO
+ Exposure / clipping / CRF
+ Local TM / color / gamut
+ Denoise / sharpen
+ 8-bit quantization
+ H.264/H.265 compression
+ Video temporal variation
```

生成 synthetic glasses SDR。

---

### 7.2 Target-domain adaptation

> **Real glasses SDR + high-quality pseudo / teacher HDR**

用于：

- 缩小 synthetic→real gap；
- 针对真实眼镜 hard cases；
- 产品风格对齐。

---

### 7.3 高价值自采 GT

> **Real glasses SDR + synchronized HDR reference**

规模可以小，但应重点覆盖：

- strong backlight；
- night lights / specular；
- indoor→outdoor；
- skin + bright background；
- head motion；
- highlight entering/leaving frame；
- codec difficult scenes。

这部分应该作为最终模型选择和验收的核心证据。

---

### 7.4 Controlled temporal experiment

利用 HdM / LiU 等真实 HDR mother video，针对同一 HDR sequence 人工生成三组输入：

```text
A. Fixed-EV
EV0 EV0 EV0 EV0 EV0

B. Smooth AE-varying
0 -0.2 -0.5 -0.3 0

C. Exposure-diverse
0 -1 0 -1 0
```

然后比较：

```text
Single-frame
vs
Multi-frame
```

回答真正的问题：

> **Same-EV temporal information 到底贡献了 texture / denoise / visibility recovery，还是只有稳定作用？**

---

<a id="examples"></a>
## 8. 关键数据集示例

| 数据 | 分类 | 原始数据怎么得到 | SDR/HDR 关系 | 适合当前项目做什么 |
|---|---|---|---|---|
| [**LIVE UGC-HDR**](https://live.ece.utexas.edu/research/LIVE_UGC_HDR/index.html) | A-HDR source | iPhone 等 consumer HDR UGC capture | 只有真实 HDR source；SDR 需自行合成 | **最适合构造消费场景 synthetic SDR** |
| [**HdM-HDR-2014**](https://www.hdm-stuttgart.de/vmlab/hdm-hdr-2014/) ([Paper](https://www.hdm-stuttgart.de/~froehlichj/hdm-hdr-2014/Paper_Jan%20Froehlich_Creating%20Cinematic%20Wide%20Gamut%20HDR-Video%20for%20the%20Evaluation%20of%20Tone%20Mapping%20Operators%20and%20HDR-Displays_SPIE-EI_2014.pdf)) | A-HDR source | 双机 / 不同曝光专业 cinematic HDR capture | HDR 真实；SDR 常由后续论文合成 | **Controlled temporal synthesis** |
| [**LiU HDRv**](https://computergraphics.on.liu.se/hdrv_itn_liu/HDRv.php) | A-HDR source | 多传感器 HDR video camera | HDR 真实；SDR 需合成 | 扩充 HDR video scene diversity |
| [**Netflix Sol Levante**](https://opencontent.netflix.com/) | A-HDR source | 专业原生 4K HDR production / mastering | 真实 HDR master | HDR rendering / mastering sanity check |
| [**LIVE-TMHDR**](https://live.ece.utexas.edu/research/LIVE_TMHDR/index.html) ([Paper](https://arxiv.org/abs/2403.15061)) | A/B-like | 真实 HDR source 经多 TMO、空间/时间设置及专业 colorist 生成 SDR variants | HDR 真实；多数 SDR 为 TMO / expert rendered | **未知 Tone Mapping 鲁棒性** |
| [**HDRTV1K**](https://openaccess.thecvf.com/content/ICCV2021/html/Chen_A_New_Journey_From_SDRTV_to_HDRTV_ICCV_2021_paper.html) | B1 | 公开 SDRTV / HDRTV paired content | SDR/HDR 都是真实 delivery，非 scene-physical pair | 公共 baseline / 预训练 |
| [**xDR**](https://www.sciencedirect.com/science/article/pii/S0923596526000536) | B2 | 同内容分别做 native SDR / HDR professional grading | **真实独立 grading pair** | **真实 rendering target / evaluation** |
| [**HDRMovie7K**](https://ojs.aaai.org/index.php/AAAI/article/view/37578) | B2 | cinematic / professional SDR-HDR workflow | professional paired rendering | 检查 synthetic mapping 偏差 |
| [**Real-HDRV**](https://openaccess.thecvf.com/content/CVPR2024/html/Shu_Towards_Real-World_HDR_Video_Reconstruction_A_Large-Scale_Benchmark_Dataset_and_CVPR_2024_paper.html) | C | RAW multi-exposure real capture + HDR labels | 真实多曝光输入 + HDR GT | future capture / alignment，不直接做 same-EV benchmark |
| [**DeepHDRVideo**](https://openaccess.thecvf.com/content/ICCV2021/html/Chen_HDR_Video_Reconstruction_A_Coarse-To-Fine_Network_and_a_Real-World_Benchmark_ICCV_2021_paper.html) | C | real + synthetic alternating-exposure HDR video | 多曝光条件 | architecture reference |
| **Real glasses SDR + teacher HDR** | D | 真实产品 SDR + offline/teacher HDR | SDR 真实，HDR pseudo | **Target-domain adaptation** |
| **Real glasses SDR + synchronized HDR reference** | B3 | 自采同步 SDR / HDR reference | 最接近 physical pair | **最终验收 / 高价值 fine-tuning** |

---

<a id="metadata"></a>
## 9. 使用数据时必须明确的标签

任何新数据进入项目时，至少记录以下字段：

```text
Dataset / Source name
Task
HDR origin
SDR origin
Capture device / rendering pipeline
Real vs synthetic SDR
Real vs pseudo HDR
Exposure relationship
Same-EV / AE-varying / bracketed
Color space / transfer function
Bit depth
Compression
Temporal continuity
Pair alignment quality
GT type
Train / val / test role
Can be used for FR metric?
Can prove real-camera generalization?
```

推荐统一使用以下 GT 标签，避免概念混淆：

- `Scene / Physical HDR Reference`
- `Captured HDR Reference`
- `Professional HDR Grading Target`
- `Existing HDR Delivery`
- `Synthetic HDR Target`
- `Teacher / Pseudo HDR`
- `Rendered Scene-linear HDR`（渲染场景真值，如 S2R-HDR；与实拍母数据区分）
- `Staged Bracket-fused HDR Reference`（逐状态曝光包围融合，如 Real-HDRV）
- `Sequential Bracket-fused RAW HDR Reference`（标签由顺序曝光得到；线上输入曝光模式另记）
- `Teacher-projected MEF Display Reference`（如 MELD；不登记为物理 HDR GT）

### 最终项目数据策略

```text
Large-scale:
Real HDR → ISP-aware synthetic SDR

+

Target-domain:
Real glasses SDR → Pseudo / teacher HDR

+

High-value validation:
Real glasses SDR ↔ synchronized HDR reference
```

这三层组合，比单独依赖某一种公开数据，更适合当前 **same-EV compressed SDR video → mobile HDR** 项目。

---

<a id="references"></a>
## 10. 论文 / 官方资源链接

> 原则：优先给正式论文页；没有独立 canonical dataset paper 的数据集给官方 repository / project page。

### A. Real HDR mother data / SDR synthesis

- **HdM-HDR-2014**  
  Paper: *Creating cinematic wide gamut HDR-video for the evaluation of tone mapping operators and HDR-displays* — Fröhlich et al., SPIE 2014.  
  [Paper PDF](https://www.hdm-stuttgart.de/~froehlichj/hdm-hdr-2014/Paper_Jan%20Froehlich_Creating%20Cinematic%20Wide%20Gamut%20HDR-Video%20for%20the%20Evaluation%20of%20Tone%20Mapping%20Operators%20and%20HDR-Displays_SPIE-EI_2014.pdf) · [Dataset / project](https://www.hdm-stuttgart.de/vmlab/hdm-hdr-2014/)

- **LiU HDRv**  
  [Official HDR Video Repository](https://computergraphics.on.liu.se/hdrv_itn_liu/HDRv.php) · [Resources](https://computergraphics.on.liu.se/hdrv_itn_liu/Resources.php)  
  Note: LiU HDRv is generally cited via the official repository rather than one single canonical dataset paper.

- **MPI HDRv**  
  Historical HDR video source used by HDRCNN / STPN / VITM-TC and related work.  
  For current research comparison, see [VITM-TC](https://openaccess.thecvf.com/content/CVPR2024/html/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.html).

- **LIVE UGC-HDR**  
  [Official dataset](https://live.ece.utexas.edu/research/LIVE_UGC_HDR/index.html)

- **CHUG**  
  Paper: *CHUG: Crowdsourced User-Generated HDR Video Quality Dataset* — Saini et al., ICIP 2025.  
  [Paper](https://arxiv.org/abs/2510.09879) · [Project](https://shreshthsaini.github.io/CHUG/)

- **Netflix Sol Levante**  
  [Official Netflix Open Content](https://opencontent.netflix.com/)

- **Fairchild HDR Photographic Survey**  
  Paper: *The HDR Photographic Survey* — Mark D. Fairchild, CIC 2007.  
  [Paper](https://library.imaging.org/cic/articles/15/1/art00044) · [Dataset / HDR resources](https://markfairchild.org/HDR.html)

- **Kalantari17**  
  Paper: *Deep High Dynamic Range Imaging of Dynamic Scenes* — Kalantari & Ramamoorthi, SIGGRAPH 2017.  
  [Project / paper / dataset](https://cseweb.ucsd.edu/~viscomp/projects/SIG17HDR/)

### B. Multi-TMO / camera-model synthetic SDR

- **LIVE-TMHDR**  
  Paper: *Subjective Quality Assessment of Compressed Tone-Mapped High Dynamic Range Videos* — Venkataramanan & Bovik, IEEE TIP 2024.  
  [Paper](https://arxiv.org/abs/2403.15061) · [Dataset](https://live.ece.utexas.edu/research/LIVE_TMHDR/index.html)

- **LumaFlux**  
  Paper: *LumaFlux: Lifting 8-Bit Worlds to HDR Reality with Physically-Guided Diffusion Transformers* — Saini et al., 2026.  
  [Paper](https://arxiv.org/abs/2604.02787) · [Code](https://github.com/shreshthsaini/LumaFlux)

- **AIM 2025 ITM Challenge**  
  Paper: *AIM 2025 challenge on Inverse Tone Mapping: Report, Methods and Results* — ICCV Workshops 2025.  
  [Paper](https://openaccess.thecvf.com/content/ICCV2025W/AIM/html/Wang_AIM_2025_challenge_on_Inverse_Tone_Mapping_Report_Methods_and_ICCVW_2025_paper.html)

- **VITM-TC synthetic protocol**  
  Paper: *Deep Video Inverse Tone Mapping Based on Temporal Clues* — Ye et al., CVPR 2024.  
  [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.html) · [Code](https://github.com/ye3why/VITM-TC/)

### C. Real SDR / HDR paired or professionally graded data

- **HDRTV1K**  
  Paper: *A New Journey From SDRTV to HDRTV* — Chen et al., ICCV 2021.  
  [Paper](https://openaccess.thecvf.com/content/ICCV2021/html/Chen_A_New_Journey_From_SDRTV_to_HDRTV_ICCV_2021_paper.html) · [Code / dataset](https://github.com/chxy95/HDRTVNet)

- **xDR Dataset**  
  Paper: *The xDR dataset: A cinematic natively graded HDR & SDR dataset for evaluation of inverse tone mapping methods* — Luzardo et al., Signal Processing: Image Communication 2026.  
  [Paper](https://www.sciencedirect.com/science/article/pii/S0923596526000536)

- **HDRMovie7K / HDRMovie1K**  
  Paper: *HDRMovieformer: A Transformer Framework and Benchmark for Cinematic SDR-to-HDR Conversion* — Li et al., AAAI 2026.  
  [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/37578)

### D. Real multi-exposure HDR video

- **DeepHDRVideo**  
  Paper: *HDR Video Reconstruction: A Coarse-To-Fine Network and a Real-World Benchmark Dataset* — Chen et al., ICCV 2021.  
  [Paper](https://openaccess.thecvf.com/content/ICCV2021/html/Chen_HDR_Video_Reconstruction_A_Coarse-To-Fine_Network_and_a_Real-World_Benchmark_ICCV_2021_paper.html) · [Dataset/code](https://github.com/guanyingc/DeepHDRVideo-Dataset/)

- **Real-HDRV**  
  Paper: *Towards Real-World HDR Video Reconstruction: A Large-Scale Benchmark Dataset and A Two-Stage Alignment Network* — Shu et al., CVPR 2024.  
  [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Shu_Towards_Real-World_HDR_Video_Reconstruction_A_Large-Scale_Benchmark_Dataset_and_CVPR_2024_paper.html) · [canonical 卡](../papers/arxiv-2405.00244.md)；§3 的 staged capture 标签条件见本页 §4.1。

- **S2R-HDR**  
  Paper: *S2R-HDR: A Large-Scale Rendered Dataset for HDR Fusion* — Wang et al., arXiv 首传 2025-04-10；ICLR 2026，当前已读 v2。  
  [Paper](https://arxiv.org/abs/2504.07667) · [官方项目](https://openimaginglab.github.io/S2R-HDR/) · [canonical 卡](../papers/arxiv-2504.07667.md)；渲染母数据，非真实相机 GT。

- **RawHDRV**  
  Paper: *High Dynamic Range Video Reconstruction from Single-Exposure Raw Sequences* — Zhang et al., 2026-09-23 v1。  
  [Paper](https://arxiv.org/abs/2609.27274) · [canonical 卡](../papers/arxiv-2609.27274.md)；输入同曝光 RAW，标签用顺序包围曝光，见 §4.1。

- **MELD（相邻 MEF 显示 PGT 分支）**  
  Paper: *MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation* — Ding et al., 2026-12-02 v1。  
  [Paper](https://arxiv.org/abs/2612.03783) · [canonical 卡](../papers/arxiv-2612.03783.md)；监督为投影后的显示融合 reference，见 §5.1。

- **Kalantari13 HDR Video**  
  Paper: *Patch-Based High Dynamic Range Video* — Kalantari et al., SIGGRAPH Asia / ACM TOG 2013.  
  [Project / paper / dataset](https://web.ece.ucsb.edu/~psen/PaperPages/HDRVideo/)

### E. 与当前 same-EV Video HDR 最值得优先阅读的 6 篇

1. [**A New Journey From SDRTV to HDRTV**](https://openaccess.thecvf.com/content/ICCV2021/html/Chen_A_New_Journey_From_SDRTV_to_HDRTV_ICCV_2021_paper.html) — HDRTV1K / SDR→HDR baseline
2. [**Subjective Quality Assessment of Compressed Tone-Mapped HDR Videos**](https://arxiv.org/abs/2403.15061) — LIVE-TMHDR / 多 TMO
3. [**Deep Video Inverse Tone Mapping Based on Temporal Clues**](https://openaccess.thecvf.com/content/CVPR2024/html/Ye_Deep_Video_Inverse_Tone_Mapping_Based_on_Temporal_Clues_CVPR_2024_paper.html) — Video temporal clue
4. [**HDRMovieformer**](https://ojs.aaai.org/index.php/AAAI/article/view/37578) — professional SDR/HDR grading / cinematic pair
5. [**Real-HDRV**](https://openaccess.thecvf.com/content/CVPR2024/html/Shu_Towards_Real-World_HDR_Video_Reconstruction_A_Large-Scale_Benchmark_Dataset_and_CVPR_2024_paper.html) — real-data vs synthetic-data gap / capture-side HDR
6. [**LumaFlux**](https://arxiv.org/abs/2604.02787) — large-scale HDR-source → diverse synthetic SDR data engine

## 增量变更记录

- **2026-12-06 · backfill / Boundary refinement：**补充 Real-HDRV 的逐状态采集、S2R-HDR 的渲染真值与真实适配、RawHDRV 的输入/标签曝光模式分离、MELD 的显示 PGT 边界。新增内容只覆盖公开论文；没有新增私人实验或项目状态。此次未逐项重新核验既有条目，旧数字不因本次编辑升级为已复核。

