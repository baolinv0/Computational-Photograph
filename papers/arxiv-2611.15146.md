# Reframing Video Inverse Tone Mapping as Blind Posterior Inference via Latent Luminance Supervision

- **Canonical ID:** arxiv-2611.15146
- **Authors:** Hanwool Sul; Chang-Hoon Jeong; Kisung Shin; Bomseok Park; Donghoon Cha; Hansl von Kwon; DoHyung Ku; Byoung-Tak Zhang
- **First public verified:** 2026-11-11 07:36 UTC (arXiv v1)；历史数值记录对应 v1。
- **Current version checked:** 原文 PDF 页眉 v2，2026-11-16；2026-12-06 重读主文及附录 G/H/J 选节，未完成 v1/v2 全量差异审计。
- **First covered / historical check:** 2026-11-14
- **Latest check / event:** 2026-12-06；selected_sections_checked；backfill / boundary correction，不作为版本 Update 通知。
- **Main theme:** T02; secondary T01/T03/T05
- **Roles:** observation/target modeling, offline training, execution, evaluation
- **Map change / verdict:** New route + Boundary refinement / **GO**
- **Historical verification (v1, 2026-11-14):** arXiv full HTML §§2–6, Tables 1–4, appendix boundary, no independent reproduction；本次不把这项历史范围自动升级为 v2 全文核验。
- **Canonical survey:** [未知 Tone Operator 与逆影调可辨识性](../surveys/blind-video-inverse-tone-mapping.md)

## 30 秒回忆
**一句技术命题：** 在不知道源SDR由哪种tone operator生成时，饱和区域的HDR辐射不可唯一确定；训练时需覆盖可能operator，并控制未可观测区域的有符号亮度估计偏差。
**记忆锚点：** 逆影调不是简单的反曲线：operator未知＋高光裁剪会同时造成分布不确定性和亮度偏差。

## 先前路线与关系
- Banterle等（2006）手工扩展、Eilertsen等（2017）CNN ITM、Kim等（2019）视频ITM：历史奠基，非本轮新作。
- HDRTVNet++ / LumiVid（LogC3）/ LumaFlux / X2HDR / LEDiff：对照或竞争路线；作者区分固定tone operator、隐含operator与生成式prior。
- [Dark Matters](arxiv-2611.13504.md) 与 LumiVid/DiffHDR 探究**VAE前颜色编码**；本篇研究**未标定观测算子与饱和区训练动作**，属于互补接口，不能当直接继承。
- 论文引用 Xu 等 (2026) 对退化嵌入做测试时推断作为最近似的已知operator处理竞争路线；本篇选择训练期边缘化而非在线估计。

## 完整方案与关键证据（保留 v1 历史记录）

以下数值是 2026-11-14 对 v1 的存档，保留用于追踪判断；本轮没有逐表复核所有 v1→v2 变化，不将这些数值直接转标为 v2 结果。
- **目标：** SDR视频转换为可重曝光的HDR视频，在未知tone operator时降低高光/阴影有符号亮度偏差；**非目标：** 恢复被clip删除的唯一真实辐射、手机端实时TM。
- **输入/输出：** SDR序列 → HDR序列；操作隐变量为未知的tone curve，clip region的观测不足。
- **目标来源：** HDR源视频及已知操作族合成SDR，取高动态参考作监督。并非每张真实SDR均有HDR GT。
- **离线：** 真HDR clips→从五种tone operators随机采样生成SDR→冻结VAE编码→冻结视频flow backbone + LoRA学习；固定潜空间log亮度affine readout，按观测约束对clipped tokens加非对称expectile权重，其他token仍对称。
- **在线：** 输入真实SDR→编码与条件video model→生成HDR；不需要知道tone operator是哪一个。operator不是已识别的显式控制变量。无Agent。
- **关键证据：** 作者在三种clip/filmic/severe测试及84个配对clips分析：其全法均值有符号亮度RMSE 0.141，其他公开方法0.179–0.341；强对照LumiVid的CVVDP在Hard-Clip、Severe提升大，在Filmic很小。operator边缘化的同训练步骤对照把between-operator error fraction降到0.2%，single-operator为2.7%/8.0%；然而不同operator训练臂也改变样本变化数，需要额外数据等价控制。
- **限制/替代解释：** 作者明确一个单训练run；超出训练operator族（尤其Severe）仍有有符号残差，shadow PSNR较hard clip掉3.84dB；光度中值对齐、HDR语义和VAE表示可影响结果。不能等同跨手机未知ISP全面适配。
- **成本：** 冻结大视频生成backbone和LoRA，未报告手机端E2E部署证据。强基线包括固定曲线多样化数据增强、显式operator推断、同算力直接回归ITM。
- **可达/发现/选择：** 该文通过训练降低估计偏差，不是多候选Agent选择论文。

## 评审与决策
**GO（问题和机制增量）**：重要证据是同样输入条件下显式控制operator分布与clipping位置，而非“又一个更强diffusion模型”。建议最小实验：固定HDR→SDR源clips、五种训练TMO和完全相同数据量与模型预算，只变single/multi-operator、对称/非对称loss，分clipped/unclipped ROI报告signed bias、PU21/ΔEITP并测试未见operator。

## 2026-12-06 v2 选节补核与边界

原文 PDF 页眉确认 v2（2026-11-16）。本轮重读主文及附录 G/H/J，补充以下边界，不据此声称发现足以改变论文结论的版本更新：

1. **算子族支持有限。** 域外 Severe 仍保留明显残差；Filmic 的改进较窄，不能由个别平均指标领先推出所有 TMO、所有保真指标都成立。附录 H 的 PU21-SSIM 对照中 HDRTVNet++ 在 Severe 更强。
2. **光度对齐属于离线审计。** 用 GT 中位亮度作全局对齐会重新分配阴影、中间调、高光误差；论文主要检验相对光度，而不是绝对 scene-radiance 标定。原文亦报告 none/auto/median 对齐敏感性。
3. **训练不确定性未充分覆盖。** 每个 stack 只有一次训练；clip-paired bootstrap 衡量测试素材变化，不能代替多训练 seed 的结果分布。
4. **保留失败方向。** 以未裁剪统计预测测试时 operator 的尝试未奏效。这是一项局部失败结果，不足以断言所有在线曲线估计均不可行，也不改变同数据多 TMO 训练作为强基线的必要性。
5. **证据并非独立复现。** ReITM 与 Dark Matters 共享作者与技术体系；两篇分别讨论观测算子偏差和 VAE 前表示，不能计成两组独立确认。论文作者实验仍按原条件解释。

**旧判断→补核后的判断：** 多算子训练和裁剪区非对称监督在所测输入族内有价值；成立范围保留在所训练 TMO 支持及数据条件中，不扩张为跨相机/局部 ISP/任意未知 TMO 的通用能力。原 v1 数值与历史裁决不删；本次事件为历史补核和边界修正，未进行独立复现，也不发版本 Update。对应综合见[盲逆影调专题](../surveys/blind-video-inverse-tone-mapping.md)。

## References
- [arXiv v1 full HTML](https://arxiv.org/html/2611.15146v1)
- [arXiv v2 PDF](https://arxiv.org/pdf/2611.15146v2)
- [LumiVid](https://arxiv.org/abs/2604.11788)
- [DiffHDR](https://arxiv.org/abs/2604.06161)
- [Dark Matters canonical](arxiv-2611.13504.md)
- [HDRTV1K / HDRMovie datasets](../HDR/HDR_Dataset_References_and_PGT.md)

