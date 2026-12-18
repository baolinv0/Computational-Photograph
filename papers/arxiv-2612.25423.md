# Can We Rely On Visual Quality Models When Assessing Video Super-Resolution Methods?

- ID: arxiv-2612.25423
- Authors: Benjamin Herb, Steve Göring, Alexander Raake, Rakesh Rao Ramachandra Rao
- First public verified: 2026-12-15 (arXiv v1)
- Current version checked: v1
- Main theme: T04; secondary: T03, X01
- System roles: evaluation, data, benchmark
- Verdict: GO-E
- Map change: Negative evidence + Benchmark upgrade
- Verification: original PDF, subjective-protocol/results pages and official arXiv metadata; no independent reproduction

## 快速回忆

问题：VSR 尤其扩散 VSR 会生成不存在的细节；压缩质量指标或普通感知指标能否可靠替代人评来排序方法？

旧→新：新增 AVT-VSR-1/2 两套主观数据，并与另外四套数据联合，对 35 个图像/视频质量模型做跨数据集基准；覆盖传统、CNN和扩散 VSR，以及压缩/未压缩低分辨率到 1080p/4K 的不同路线。

记住：**没有一个已测 FR/NR 指标足以单独承担 VSR 方法选型；共同偏差不会因多报几个指标自动抵消。**

下一步：为 VSR 建立小规模重复测量人评，并把 hallucination、时间稳定、压缩交互和 identity/text fidelity 分层。

## 精读记录

AVT-VSR-1 比较 Lanczos、Rhea、SCST、DOVE、SeedVR2、Starlight Mini，把 360p/720p 的未压缩、AV1 或 DCVC-RT 输入放大到 4K；AVT-VSR-2 比较 Lanczos、Real-ESRGAN、SwinIR、RealBasicVSR、DOVE、SeedVR2、FlashVSR、SparkVSR，把 AV1 270p 放大到 1080p。作者公开参考、退化、放大视频、主观分数与模型分数。

### 证据
跨六套数据、35 个模型，没有 FR/NR 模型在 sequence 内比较的平均 Spearman 超过 0.79；分析还显示对不同 upscaler 的一致性偏差。论文结论是当前模型不足以可靠比较 VSR 方法。

### 批判性判断
0.79 不是“所有指标完全无效”，而是说明对方法排名和细粒度取舍仍不够可靠；结论受内容、显示、观看距离和所选 VSR/压缩组合限制。该研究也没有给出定位空间/时间伪影的结构化诊断器。

## 方案回忆
把模型分数用于筛选和分层抽样，而不是最终方法排名；关键差异回到盲化重复人评。

## 裁决与行动
GO-E：立即用于修正 VSR benchmark；保留多个指标，但必须报告其相对人评的 per-method bias。

## References
- https://arxiv.org/abs/2612.25423
