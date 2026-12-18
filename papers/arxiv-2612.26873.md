# The Unified IQA Benchmark: a common scale, ceilings and evaluation by components for full-reference image quality datasets

- ID: arxiv-2612.26873
- Authors: Nuria Alabau-Bosque, Jorge Vila-Tomás, Pablo Hernández-Cámara, Paula Daudén-Oliver, Raúl Santos-Rodríguez, Alexander Hepburn, Valero Laparra
- First public verified: 2026-12-16 (arXiv v1)
- Current version checked: v1
- Main theme: T04; secondary: T05, X01
- System roles: evaluation, data, training
- Verdict: GO-E
- Map change: Benchmark upgrade + Boundary refinement
- Verification: original PDF, benchmark construction/results sections and official arXiv metadata; no independent reproduction

## 快速回忆

问题：单数据集一个相关系数混合了量表、观看几何、实验噪声、训练泄漏和局部排序能力，容易把“过拟合某套实验条件”误判成感知模型进步。

旧→新：将 14 个 FR-IQA 主观数据集视作同一感知量的测量；8 个数据集统一到 JOD 标尺，6 个保留排序作外部测试，并为每个子集同时给出噪声上限、跨实验上限和单观察者基线，再拆为全局、cell 间、类型内和 cell 内四个分量。

记住：**评价模型要同时接近跨实验上限并保住未见 cell 的局部排序；单一 pooled correlation 不够。**

下一步：把内部 IQA 回归表改成 grouped-by-reference split + viewing geometry + ceiling-normalized component table。

## 精读记录

### 数据与协议
Tier A 含 8 个数据集、17,446 张失真图、79 种失真、430 个“类型×强度”cell，统一到 JOD；Tier B 的 6 个数据集只保留排序，用于新失真、观看距离、小图和偏好外测。划分按 reference 跨数据集分组，减少同内容泄漏。

### 证据
对 21 个 FR 指标，最佳方法在全部失真测试图上相关仅 0.83–0.84，而对应上限为 0.92；在未训练失真图的 cell 内，最佳相关降到 0.57，上限 0.89，仅在约 60% cell 达到单观察者水平。单数据集指标有时超过“另一实验”的上限，但在统一基准上没有任何方法达到该上限。

### 批判性判断
统一缩放依赖敏感度/JOD假设，不代表所有语义、审美和任务效用都能压到一个轴；它主要是 FR 失真评价，不覆盖无参考真实相机、HDR显示、视频时间伪影或生成式事实性。价值在评测纪律，而不是宣布某个指标成为通用赢家。

## 方案回忆
把“总分”拆成跨内容泛化、失真强度排序、同 cell 细粒度排序和 ceiling-normalized gap，优先查训练集重叠和 reference 泄漏。

## 裁决与行动
GO-E：作为 IQA 评测协议升级；在内部结果中至少同时报告 pooled、unseen-cell、跨实验上限和单观察者基线。

## References
- https://arxiv.org/abs/2612.26873
