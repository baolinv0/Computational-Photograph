# Spatially Resolved Priors for All-in-One Image Restoration (DAIR)

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID: arxiv-2509.17792；别名：DAIR / Degradation-Aware All-in-One Image Restoration via Latent Prior Encoding (v1–v3)
- 作者（v4）：S M A Sharif, Abdur Rehman, Fayaz Ali Dharejo, Marcos V. Conde, Rizwan Ali Naqvi, Radu Timofte；Opt-AI / Würzburg / Sejong。
- earliest_public_verified: 2025-09-22（arXiv v1，非穷尽）；v3: 2025-12-26；source_version: v4 2026-12-17（12-18官方替换公告）；首次候选 2026-12-19；first_covered: 2026-12-20（实质版本审查，非新论文）；checked_on: 2026-12-20。
- T03 主，连接 T05/X01；系统角色：表示、执行、训练；Boundary refinement + Supporting evidence；GO-E（归因方法/作者工程证据）。
- verification_scope: official arXiv abstract/history + v3 HTML and v3/v4 version-specific extracted original text selected sections/tables; no figure pixel diff or independent replication. v4 direct HTML/PDF unavailable during check.
- decision_key: spatially-aligned-joint-scene-degradation-conditioning-vs-global-cues.

## 快速回忆
问题：统一恢复模型的条件只需识别退化类型，还是必须保留与图像对齐的空间信息？
旧→新：2025 DAIR 已有 VAE 先验和 which/where/what；2026 v4 主要新增同骨干空间粒度/乱序与 2×2 先验交换对照（Tables 2–3），更强 R2R 基线；不是全新网络。
记住：可分类的退化表示不等于可执行的恢复条件。dense prior 同时携带场景内容和退化信息，不是纯物理退化场。
下一步：保持输入、编码器、训练预算和 decoder，比较 global/coarse/aligned/shuffled，并做同场景异退化、异场景同退化交换；独立真实配对检查恢复/clean identity；另设普通等容量 spatial skip/control 对照。

## 精读记录
离线：对退化RGB做 VAE 自重建（L1+KL+supervised contrastive；200K steps，11类退化训练）；冻结编码器，使用 paired clean supervision L1+SSIM 训练恢复器（500K steps，256² patch，batch4）；6D train 126,457、5D 11,830。在线：LQ→多尺度 dense SDP {x_l} 与空间均值图 μ→亮度/色度双支路 value modulation (which)，频域辅助定位 gate (where)，μ 条件空间 scale/shift (what)→融合、重建 RGB。无外部任务标签/Agent 搜索。双支路不是物理独立证明。
版本变化：v3 Table1 六任务 DAIR 28.15 dB；v4 Table4 仍为28.15，新增 R2R 26.81（差1.34），去模糊 R2R 27.37>DAIR26.82。故 v4 的主价值不是新的总 PSNR，而是证据与竞争基线变化。v3 extracted text 未找到 v4 conditioning ladder、spatial shuffling、prior swap 控制；非逐像素完整版本差分。
v4 Table2：相同先验编码器和恢复骨干，各条件重新训练；四任务代表性消融池1900图，图像bootstrap不涵盖多次训练随机性。GT label25.53；label+severity22.59；residual cue21.05；global1×1 23.52；coarse4×4 24.11；full-res shuffled22.10；aligned26.90 dB。clean inputs global20.60/shuffled32.93/aligned37.79；localized snow global18.25/shuffled20.60/aligned22.76 dB。重训的 shuffle 不是纯推理时因果干预，池化也会丢失信息量。
v4 Table3 paired-scene subset (不同于Table2)：同场景同退化25.58；异场景同退化20.41；同场景异退化17.88；二者都异15.75 dB。退化交换下降7.70，场景交换下降5.17。clean-only19.96/residual-only17.76；两者相对编码器训练分布 OOD，不能作为严格因素纯化。附录C.1 normal 27.76 与主Table3 25.58 不一致或子集口径未明确；引用主表、保留待核，不混用。
v4 Table4 六任务 28.15 vs R2R26.81；16.39M、43.76 GFLOPs/256² 含冻结编码器（非移动时延）；Table5 low+snow 21.79 vs OneRestore24.10；Table6 两个留出组合均值20.97 vs PromptIR19.50（已见退化族的未见组合）；Table7 OOD 无参考分数不是物理保真；极端退化破坏结构时先验不可靠。
相关路线：PromptIR（2023）图级退化相关提示；MPerceiver（CVPR2024）多模态、多尺度视觉提示及细节旁路；DFPIR（CVPR2025）条件通道扰动和attention mask；UniRestorer++ 与 ExplicitIR 既有地图路由/内部动作路线（综合关系，未重审数值）。v4 引用前3项；无证据证明空间先验首次出现。

## 证据边界
作者共享骨干实验支持保留局部信息的价值，不单独证明退化语义、场景内容或物理因素已解耦。最强替代解释：dense encoder 提供额外场景信息/普通空间 skip 的收益，和全局池化的容量、插值信息量差异；需要同等空间容量的普通编码特征对照。真实 RAW、跨 Sensor、手机E2E、独立复现和训练随机种子区间均未验证。无直接 IQA/采集策略增量，当前摄影目标/TM执行器不因本文变更。

## References
- [官方 arXiv 与提交记录](https://arxiv.org/abs/2509.17792)
- [v3 HTML](https://arxiv.org/html/2509.17792v3) · [v4 PDF入口](https://arxiv.org/pdf/2509.17792v4) · [alphaXiv 原文入口](https://www.alphaxiv.org/abs/2509.17792)
- [作者代码入口](https://github.com/sharif-apu/DAIR)（未运行）
- [PromptIR](https://arxiv.org/abs/2306.13090) · [MPerceiver](https://arxiv.org/abs/2312.02918) · [DFPIR](https://arxiv.org/abs/2505.12630)
- [统一恢复主专题](../surveys/universal-restoration-degradation-routing.md)
