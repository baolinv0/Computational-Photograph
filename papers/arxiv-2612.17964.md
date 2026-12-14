# Blind One-to-Any Image Restoration via a Degradation-Aligned Feature Frame

- 作者：Jinook Lee, Hong-Goo Kang, Moon Gi Kang（Yonsei University）
- [alphaXiv 原文](https://www.alphaxiv.org/abs/2612.17964)；[arXiv](https://arxiv.org/abs/2612.17964)。文稿标记 v1 / 2026-12-11；2026-12-14 首次核验公开索引及全文，索引 Published Dec 11；官方提交历史/更早公开/最新版本待核。
- 首次覆盖/核验：2026-12-14；原文、表1–4及五任务附录；非独立复现。
- T03 主，T06/T05/T04 次；执行/目标/训练/评价；GO-E；Boundary refinement + Bridge；decision_key: remove-request-vs-present-degradation-selective-control.

## 回忆卡
**命题**：盲恢复需要把“图中实际有什么退化”和“用户授权去除什么退化”分开。OneRestore、CURE 等控制/组合前序已存在；新增机制是固定正交特征子空间及投影，而非首次可控恢复。
在线：混合退化 RGB + K-bit 去除请求 → 浅层 skip features 按固定正交子块投影（目标退化块被抑制）→ request-conditioned gate/trunk → 一次前向，未要求去除的退化应保留，不存在的去除请求应近似 no-op。离线构造全部退化子集及部分恢复 GT，用两个对齐损失组织特征。无外部搜索或 Judge，用户定义请求；Agent 只可能在外部选择 bit（未验证）。
## 作者证据
表1 noise/rain/haze，1dB margin 的 IER 0.848 vs no exposure 0.383 / 忽略请求上限0.368；1/2/3种退化0.983/0.900/0.724，不存在类型0.912。表2 CCDD-11 remove-all 30.99 vs CURE28.28；low+haze 仅dehaze 33.21 vs CURE35.50，empty identity PSNR49.99 vs57.05，保留退化分类92.25% vs93.44%。表3常规平均33.06 vs QuReC33.16（训练数据不同）。表4 26.16M /155.4 GMACs / RTX5090 256² FP32 32.3ms。附录五任务 IER partial 0.401，noise augmentation 0.405，规模化是明显瓶颈。
评价合同：合成 partial GT/请求反事实作 FR 审计；IER 是执行器的请求遵循指标，不是可部署独立质量 Judge，不证明真实照片保真或偏好。空请求不是逐像素恒等；真实组合退化和外推欠验证。
**判断**：值得保留显式动作语义及 no-op 验收；不直接替换现有恢复器。最小实验：同一张混合退化图固定输入、交换请求 bit，按目标恢复、未授权变化、空请求、缺失退化请求分别验收；真实域单独测。固定训练/参数，与简单显式请求条件骨干对比，避免把全部收益归于正交投影。
主 survey：[统一恢复退化路由](../surveys/universal-restoration-degradation-routing.md)；交叉 [选择性恢复](../surveys/selective-task-aware-restoration.md)、[IQA Map](../surveys/artifact-grounded-reward-and-verification.md)。
