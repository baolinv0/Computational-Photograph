# Multidimensional Observer Model

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- 完整标题：Multidimensional Observer Model and Perceptual Dimensions of Human Image Quality Assessment
- 作者：Sheng Zhao、Weikai Lin、Yuhao Zhu
- ID：arxiv-2609.38487；主题：IQA / perceptual modeling
- arXiv 公开元数据日期：2026-09-29；首次简报：2026-10-01；核验：2026-10-03。
- 核验范围：arXiv 索引中的原摘要与元数据；全文、会议归属、当前版本与资产状态未完整核验。
- Decision key：task-dependent-perceptual-quality-subspace

## 快速回忆

**问题：**图像表征很高维，人类判断质量实际使用多少维？

**旧→新：**不只训练一个 MOS 分数，而把图像表示成感知空间中的分布，用带噪采样比较建模人类判断。

**记住：**低维且依任务变化，不是“所有 IQA 只需要二维”。

**下一步：**分色彩、纹理、结构和语义任务，检查维度变化与跨数据集迁移。

## 精读记录

[原摘要](https://arxiv.org/abs/2609.38487) 描述以神经表征约束并拟合行为数据的多维 observer model；作者报告不同层级质量判断需要不同结构的低维感知空间。

待精读：维度选择方法；被试与任务协议；训练/测试分割；模型可辨识性；相比现有感知指标的统计显著性。旧简报中二维坐标轴的具体解释在本轮未核表，不作为一般规律继承。

## 证据边界

模型能解释特定行为数据，不自动证明这些维度是大脑唯一真实机制。不同任务和失真分布可能需要不同空间。当前不作“新行业标准”或“替代 VLM-IQA”的判断。

## 2026-11-30｜v1/v2 原文差分与证据补齐（非新通知）

- 核验版本：[v1](https://arxiv.org/abs/2609.38487v1) 2026-09-29；[v2](https://arxiv.org/abs/2609.38487v2) 2026-11-25（原文首页版本戳）。首次覆盖仍为 2026-10-01。经 alphaXiv 原论文文本读取两版，核对 §3–6、Tables 1–3、v2 Appendix D/E；非独立复现。
- 主 T04，连接 T02/T03/T06；角色：评价、感知建模。GO-E（解释性与实验边界价值）；Supporting evidence，非改变结论的 material update。

**机制**：冻结 CORnet-S 多层视觉表征，线性投影到 N 维均值，MLP 预测图像相关的协方差（Cholesky 参数化）；参考图和两候选分别采样，用可学习加权 Minkowski 距离预测二选一概率，离线最大似然拟合人类选择分布；在线 Monte Carlo 比较。N* 定义为达到该模型自身高于随机表现的 95% 所需最小维数，而非人脑真实维数测量。v1/v2 主表相同：

| 数据集 / CORnet-S Multi | 作者指标 | N* | 边界 |
|---|---:|---:|---|
| BAPPS | agreement .688 | 3 | 同表 LPIPS .662 |
| PieAPP | agreement .710 | 9 | DreamSim .719，非领先 |
| NIGHTS | accuracy .859 | 96 | DreamSim .957，语义判断仍有缺口 |
| Deep-Ranking（v2新增 Appendix D Table 6） | accuracy .814 | 96 | IT 单层 .821 / 96；V1 .667 / 8 |

BAPPS → PieAPP 与 BAPPS → NIGHTS 冻结迁移（v2 Appendix E Table 7）分别 .707 agreement、.825 accuracy，后者低于目标域拟合 .859。不能用不同指标绝对值比较任务难度。新增 Deep-Ranking 用另一数据分布支持旧判断，但仍是同一作者、同一模型、各域重新拟合，不能算独立复现。v2 §6 明确协方差是**模型内部噪声**，不能直接读作人类不确定性；triplet 以外分布尺度不具唯一性。二维 BAPPS 可视化只是纹理/色彩的模型实例，不是普适 IQA 两轴。项目页 [交互演示](https://horizon-lab.org/iqa/) 提供该二维实例，首次上线时间与代码可执行性未核定。

**竞争路线**（原文 Related Work 与同表对照）：LPIPS/BAPPS、PieAPP 从人类参考比较学习感知距离；DreamSim/NIGHTS 在语义相似度上更强；Bradley–Terry 直接拟合选择概率，作者 Appendix G 认为预测能力相近。本文增量主要是用受约束的分布表示研究任务相关的感知空间，而非更强通用评分器；尚未独立逐篇复核前序全文。强简单基线应固定 encoder、训练数据与预算，比较确定性距离/BT 与异方差 observer；单独测试跨内容排序、候选池赢家及置信度校准。DCT 同稀疏度控制排除了一个简单解释，但没有排除编码器容量、任务数据和模型先验的影响。

**行动**：保留任务条件化评价与独立事实保真；不替换 NR-IQA / 编辑 Judge，不把潜空间协方差用作拒绝阈值。现有评价路线对照见 [伪影与候选验证](../surveys/artifact-grounded-reward-and-verification.md)。v2 增强旧证据并限定解释，不改变系统决策。

## References

- [原论文](https://arxiv.org/abs/2609.38487)
- [alphaXiv 阅读入口](https://www.alphaxiv.org/abs/2609.38487)
- [归档协议](../ARCHIVE_PROTOCOL.md)
