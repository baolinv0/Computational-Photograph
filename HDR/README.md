# HDR Research Index

> Literature map updated: 2026-12-06; older resource pages keep their own verification scope.

This folder collects research resources for **SDR→HDR / inverse tone mapping, HDR video reconstruction, gain-map HDR, HDR-IQA/VQA, perceptual evaluation, generative HDR, and commonly used HDR datasets/benchmarks**.


## HDR 全局文献地图（2024–2026-12-06）

[主地图：观测、重建、显示与评价](HDR_Papers_and_IQA.md)沿用本目录既有入口，覆盖64项结构化记录，区分原文选节核验与摘要/项目核验。五条主线为真实采集、可靠融合、缺失信息推断、显示/任务渲染、质量评价；含完整系统接口、GT与成本条件、历史补齐和版本纠错。详细专题复用现有 surveys 与 CameraPaper。

快速入口：[路线比较](HDR_Papers_and_IQA.md#route-comparison) · [论文索引](HDR_Papers_and_IQA.md#paper-index) · [数据协议](HDR_Data_Taxonomy.md) · [本轮覆盖与归档](../archive/RESEARCH_2026-12-06_HDR.md)。这次是指定调研与backfill，不把全部记录算作新增论文。

## 目录

- [Files](#files)
  - [HDR_Scholars.md](#hdr-scholars)
  - [HDR_Papers_and_IQA.md](#hdr-papers-iqa)
  - [HDR_OpenSource.md](#hdr-open-source)
  - [HDR_Datasets.md](#hdr-datasets)
  - [HDR_Data_Taxonomy.md](#hdr-data-taxonomy)
  - [HDR_Dataset_References_and_PGT.md](#hdr-dataset-references-pgt)
- [Current Research Framing for Mobile Same-EV SDR Video → HDR](#current-research-framing)
- [Recommended core baseline stack](#recommended-core-baseline-stack)
- [Maintenance rule](#maintenance-rule)

---

<a id="files"></a>
## Files

<a id="hdr-scholars"></a>
### 1. [HDR_Scholars.md](./HDR_Scholars.md)
HDR-related researcher/team watchlist, including:
- Alan C. Bovik / Shreshth Saini / Bowen Chen
- Rafał K. Mantiuk
- Francesco Banterle
- Zhiwei Xiong / Yinuo Liao / Yuanshen Guan
- Ronggang Wang / Yuyao Ye
- Guanying Chen / HDRFlow team
- foundational single-image HDR researchers

Each entry records research focus, representative work, and why the line is relevant to mobile Video HDR.

<a id="hdr-papers-iqa"></a>
### 2. [HDR_Papers_and_IQA.md](./HDR_Papers_and_IQA.md)
Paper list organized by task:
- single-image SDR→HDR / inverse tone mapping;
- Gain Map / structured HDR representation;
- real-world/cinematic SDR→HDR;
- alternating-exposure HDR video reconstruction;
- same-video temporal-clue inverse tone mapping;
- generative HDR;
- HDR IQA/VQA and subjective datasets;
- ITU HDR standards and evaluation references.

The list explicitly distinguishes **peer-reviewed papers, preprints, datasets, metrics, and standards**.

<a id="hdr-open-source"></a>
### 3. [HDR_OpenSource.md](./HDR_OpenSource.md)
Verified open-source/project links, including:
- `jpneagle/sdr2hdr`
- `qtlark/GMNet`
- `ye3why/VITM-TC`
- `OpenImagingLab/HDRFlow`
- `guanyingc/DeepHDRVideo`
- `kepengxu/RealRep`
- `shreshthsaini/LumaFlux`
- `gfxdisp/ColorVideoVDP`
- `cpb68/HDRQA`
- `avinabsaha/HIDRO-VQA`
- `shreshthsaini/CHUG`
- `shreshthsaini/Beyond8Bits`

The table records **input assumptions, capture type, open assets, and direct relevance to same-EV compressed SDR video**.

<a id="hdr-datasets"></a>
### 4. [HDR_Datasets.md](./HDR_Datasets.md)
Task-oriented HDR dataset / benchmark index covering:
- SDR→HDR / inverse tone mapping pairs: HDRTV1K, AIM 2025 ITM, HDRMovie7K/1K, xDR;
- same-video HDR sources: HdM-HDRv, LiU-HDRv, MPI-HDRv and the VITM-TC synthesis protocol;
- alternating-exposure HDR video: DeepHDRVideo, Real-HDRV, TOG13/Kalantari13;
- multi-exposure HDR image: Kalantari17, SICE, NTIRE HDR;
- HDR-IQA/VQA: ESPL-LIVE HDR, LIVE HDR, LIVE HDR-vs-SDR, CHUG, BrightVQ, HDRSDR-VQA, Beyond8Bits, HDRC;
- calibrated/test content: Fairchild HDR Photographic Survey, EBU HDR sequences.

Each entry records **task/input assumption, scale, HDR target origin, GT/subjective labels, strengths, limitations, access link, and direct comparability to current Same-EV mobile Video HDR**.

<a id="hdr-data-taxonomy"></a>
### 5. [HDR_Data_Taxonomy.md](./HDR_Data_Taxonomy.md)
Data-construction taxonomy organized by **how SDR and HDR are actually obtained**, rather than only by dataset name:
- **Real HDR → Synthetic SDR**: HDR source types and five levels of SDR synthesis from simple TMO to ISP/codec-aware temporal degradation;
- **Real SDR + Real HDR Pair**: existing delivery pair, professional independent grading pair, and physical synchronized camera/reference pair;
- **Real Multi-Exposure + HDR GT**: capture-side bracketed/alternating-exposure HDR reconstruction data;
- **Real SDR + Pseudo HDR**: target-domain adaptation with teacher/professional/generative HDR targets.

It also gives the recommended data engine for the current project: **large-scale real-HDR-based synthesis + real-glasses target-domain adaptation + small high-value synchronized HDR reference capture**.

<a id="hdr-dataset-references-pgt"></a>
### 6. [HDR_Dataset_References_and_PGT.md](./HDR_Dataset_References_and_PGT.md)
Companion reference for dataset papers/project links and **Pseudo Ground Truth (PGT)** construction:
- gives paper/project links for HDRTV1K, AIM 2025, xDR, HDRMovie7K/1K, LIVE-TMHDR, HDRTV4K, GMNet datasets, LumaFlux corpus, HdM/LiU, DeepHDRVideo, Real-HDRV, CHUG, BrightVQ, HDRSDR-VQA, Beyond8Bits, etc.;
- compares PGT teachers: **RealRep, GMNet, HDRTVDM/HDRTVNet, LumaFlux, HDRMovieformer, product/professional HDR pipeline**;
- recommends **multi-teacher candidate generation + confidence masking + temporal/source consistency filtering**;
- cites direct HDR pseudo-GT precedents: **AAAI 2026 Bi-Level Uncertain Area Masking** and **IJCV 2025 HIDD pseudo-GT supervision**.

---

<a id="current-research-framing"></a>
## 2026-11-12 additions

- [Low-Light RAW Neural Rendering survey](../surveys/low-light-raw-neural-rendering.md)：RawNeRF → LE3D / From Chaos to Clarity / HDRSplat → RetinexGS。
- [VAE-Aware HDR Representation survey](../surveys/vae-aware-hdr-representation.md)：LumiVid / DiffHDR / Dark Matters 的 VAE 前 HDR 编码路线。
- [RetinexGS canonical card](../papers/arxiv-2611.13280.md)。
- [Dark Matters canonical card](../papers/arxiv-2611.13504.md)。

# Current Research Framing for Mobile Same-EV SDR Video → HDR

Keep the following distinctions explicit when comparing papers:

1. **Same-EV temporal information ≠ exposure-bracket information.**
2. **Temporal stabilization ≠ temporal information recovery.**
3. **PQ/BT.2020/HDR10 compliance ≠ successful HDR reconstruction.**
4. **Synthetic HDR→SDR pairs are useful training data but do not prove real-camera generalization.**
5. **Clipped SDR regions do not uniquely determine original HDR radiance; conservative rendering and generative completion are different research objectives.**
6. **Full-reference HDR metrics and no-reference HDR-VQA solve different evaluation problems.**

<a id="recommended-core-baseline-stack"></a>
## Recommended core baseline stack

```text
Same-EV compressed SDR video
        │
        ├─ Engineering control baseline: jpneagle/sdr2hdr
        ├─ Structured HDR representation: GMNet
        ├─ Temporal evidence recovery: VITM-TC
        ├─ Real-domain robustness: RealRep
        │
        ├─ Dataset baseline: HDRTV1K / AIM2025 / xDR + target-camera data
        ├─ FR evaluation: ColorVideoVDP / HDRQA
        ├─ NR / HDR reasoning: HIDRO-VQA / BrightRate / Beyond8Bits
        │
        └─ Generative upper-bound reference: LumaFlux / Generative HDR Video
```

<a id="maintenance-rule"></a>
## Maintenance rule

When adding a new paper/project/dataset, record at minimum:
- venue/year and publication status;
- exact input/capture assumption;
- HDR output/target representation;
- training data origin / target origin;
- temporal mechanism or video continuity;
- missing-information policy;
- evaluation dataset/metric / subjective label;
- dataset scale and split;
- open-source/data link and license if available;
- direct comparability to the current Same-EV compressed SDR video setting.

