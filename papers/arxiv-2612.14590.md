# Finding a Reference in the Reference-Free: Revealing Image Quality through Diffusion Inversion Gaussianity (DIGS)

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID: arxiv-2612.14590; Kejin Li, Fangyuan Qi, Yue Shi, Jiezhang Cao (SJTU / Shanghai AI Lab)
- earliest_public_verified: 2026-12-09 (arXiv v1 08:49 UTC); official listing 12-10; first_covered / checked_on: 2026-12-11; source_version v1; selected_sections_checked; no independent replication.
- T04 Q2 / H1; T03/X01; evaluation; PROBE / New route + Boundary refinement. decision_key: frozen-diffusion-inversion-statistical-quality-readout.

## 快速回忆
问题：不训练质量预测器时，生成模型的逆向状态能否提供比语言相似度更直接的感知质量信号？
旧→新：NSS像素统计、CLIP-IQA零样本语言读出、DP-IQA监督学习扩散特征 → 冻结扩散反演的高阶统计读出。记住：生成分布相容性不是源场景真实性。
下一步：固定同源候选池，比较CLIP-IQA、DIGS*与FR/人工审计的同场景排序、成本和拒绝错误；不立即作奖励。

## 精读记录
在线：单张候选RGB（无LQ、参考、指令）→1024²预处理→冻结SDXL-base VAE、空prompt、20步DDIM inversion→terminal latent 标准化的三/四阶矩偏差；DIGS*增加通道高阶、白化后空间差分与能量相关统计→标量（低为佳）。离线没有IQA训练，但KonIQ-Dev用于步数选择；MOS为审计而非单图推理输入。patch readout是局部探针，非验证过的缺陷定位。无Agent控制实测。
Table2 SROCC (KonIQ/HRIQ/SPAQ)：CLIP-IQA .685/.725/.666；DIGS .516/.612/.671；DIGS* .696/.729/.713。Table8 同latent局部方差 .120、单位方差偏离 .100 vs .696。Table9同SDXL反演重建误差负号 -.416、latent ELBO -.141；不是所有生成相容性读出都有效。Table7 EDICT步数10/75/100的KonIQ-Dev SROCC .780/.406/.530，说明逆向数值路径影响指标。Appendix 7.5 KADID-10k同内容同失真类型的severity pair排序78.77%，仍有错误。
Table13 1024² batch1 60次：基本DIGS端到端1.359s/9.284GB，CLIP-IQA metric inference 12.841ms；DIGS*缓存latent后CPU 21.600ms。不能把readout时延当全链。附录11.2/11.3存在与MOS相反、失真强度不单调的实例。

## 证据边界
感知MOS非保真GT；GAN/扩散幻觉、颜色风格偏好、局部错误与候选控制收益未建立。CLIP强基线差值在KonIQ/HRIQ很小，无统一显著性证明；基本版多集弱于CLIP。SDXL与DDIM及选步依赖、真实恢复同源排序泛化需验。DP-IQA利用扩散特征已是前序；区别是无需质量监督的固定反演统计，并非首次用diffusion评价。对比为共同机制与竞争，未宣称方法继承。

## 2026-12-13 版本差分（非 material Update）
arXiv v2 2026-12-10 03:00:58 UTC。通过 alphaXiv 分别提取明确带 v1/v2 页眉的原论文文本，逐行 LCS 比较（2867 vs 2856行，36处差分块）。正文结论段改写、删除LLM写作辅助声明、章节号及分页变化；未见方法、实验表数字或补充实验实质变化。该判断限于提取文本，未逐像素比较图或PDF；维持PROBE、原首次覆盖日期及原实验判断，不重复通知。附录旧节号为v1，v2整体前移一节。 [v2](https://arxiv.org/abs/2612.14590v2)

## References
- [v1 原文 §2–4、Tables2/7–9/13、Appendix7/11](https://arxiv.org/html/2612.14590v1)
- [CLIP-IQA](https://arxiv.org/abs/2207.12396)（AAAI 2023，摘要核对）
- [DP-IQA](https://arxiv.org/abs/2405.19996)（2024，摘要核对）
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
