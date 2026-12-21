# SightLine: What a Vision-Language Model Reads From an Image Is Not What It Answers From

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- 作者：Qingtao Xia, Siyao Cheng, Jiahua Bao, Yuanjun Jiang, Jie Liu。
- ID arxiv-2612.28565；首次可核验公开/首传 2026-12-17 v1；12-18 cs.CV 公告；12-20 已见候选，12-21 历史补核，不是新论文或版本更新。精确题名检索未找到更早原始公开材料，非穷尽。
- T04 H1 主，关联 Q5/H2、T06；评价可靠性、表示审计；PROBE（反证/方法论价值）；Counter-evidence + Boundary refinement；decision_key: low-pass-quality-decodability-not-item-error-or-causal-use.
- 核验范围：原始 HTML v1 §1/8、Appendix F.2–F.4、Tables 27–28 与摘要；非独立复现。

## 快速回忆

问题：能从模型内部读出图像质量，不表示回答实际依赖这项信息，也不表示它能发现自身的错误。旧→新：可解码性与文字读出分离 → 再分离跨退化迁移、单样本任务错误预测及因果使用。记住：退化强度预测、任务错误预测、可修复性预测是不同目标。下一步：固定模型、任务和候选，对比可观察证据与白盒特征，按源图分组并去除退化条件均值，验证是否有增量收益。

## 精读记录

核心受控图例任务：固定符号像素而改变图例标签；对内部状态写入替代标签、用独立探针验证写入、观察答案是否随之变化。作者发现标签可解码但在后续层被覆盖，图例打印值路径实际影响答案；行身份干预仅在部分模型/条件有效。该干预并未在自然图像质量轴上实现，不把受控图例因果结论直接推广。

自然图像 Appendix F：单图及问题，pre-answer hidden states/connector tokens → 线性 probe；离线真值为人为模糊/降采样等级和 VQA correctness（非人类 MOS 或配对图像保真）。四模型×五 benchmark 按原图分组交叉验证。Table27 等级 R² .76–.98、二分 AUROC ≥.996；blur↔downscale 37/40 迁移条件超过匹配像素基线（Laplacian/Sobel/FFT/缩略图，同 probe/folds），但 Gaussian noise 在 MathVista 破坏迁移，故仅支持 low-pass accessibility。F.3 去除条件均值后，250 base items / 3750 degraded views / 每视图16路径：预测逐样本 clean–degraded accuracy 差，在五 benchmark 均未见有效信号；最佳 connector GQA R²=.031，CI [-.089,.094]。不是证明所有 hidden-state 预测都无效。

F.4 等容量、同数据、同 multimodal access 的 latent verifier vs observable-output verifier：GQA 受控20k paths/75,220 steps 的 grounding AUROC 差 +.00040 (CI [-.00162,.00317])；自然 on-policy 6400 paths、未重新训练/阈值校准，latent grounding AUROC 差 -.1011 ([-.1247,-.0811])，BoN .6100/.6038，typed repair 差 +.0025 CI 跨零，约88%被路由为不修，等效性检验不足。两者的输入都包含可用视觉/文本信息，区别是是否使用回答模型内部状态。没有证明 hidden state 带来额外实际修复收益。

前序与竞争：Lost in Read-out 的单图 MOS 校准、Zero-Shot DIQA 的文档任务读出（既有卡片；本轮重查 DIQA 原始摘要，Lost 原文访问失败，不继承数字）；SightLine 针对的是受控低通和 VQA 单样本错误，不直接推翻二者。共同抽象机制，非直接继承。相邻 adaptive resolution 研究 2612.25938（本轮仅摘要核验）区分错误与更高分辨率能救回的错误，列待补，不作为本卡强证据。

## 证据边界

Q2 感知质量、Q5任务效用、H1因果利用及H2选择收益不同。退化等级不是MOS；自然图像没有 quality axis 的合法精确干预；最佳残差区间跨零不能解释成普遍不可能。图例机制的模型/任务外推、跨相机、真实编辑候选、人类质量和完整算力成本未证。未运行代码。在线：图像+问题→可观察证据与可选白盒读出→独立校准→任务错误判断；离线：同源成对扰动、GT、分组验证、受控激活写入（适用时）及等预算选优审计。Agent动作与采集价值尚未验证；不替换现有Judge。

## References
- https://arxiv.org/html/2612.28565v1
- https://arxiv.org/abs/2612.28565
- [Lost in Read-out](arxiv-2611.22564.md)
- [Zero-Shot DIQA](arxiv-2612.27669.md)
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
- https://arxiv.org/abs/2612.25938 （待全文核验）
