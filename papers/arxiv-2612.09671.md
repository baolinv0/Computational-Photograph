# SAKI: A Zero-Reference Scene-Adaptive Auto-Tuning Framework for Image Signal Processing and Photo Retouching

## Recall
- **结论**：把 ISP/修图参数调优改写为“固定视觉质量先验 + 可解释渲染器参数”的逐图优化，并蒸馏成单次前向预测器；价值在跨相机/跨图库而非单域峰值。
- **身份/时间**：arXiv:2612.09671v1，2026-12-06；NTU / MediaTek。
- **核验范围**：全文与补充材料选段；无独立复现。

## Evidence note
### Mechanism
RALI 无参考 IQA 作为共享目标，对曝光、白平衡、CCM/修图参数做梯度上升；再用未标注源图蒸馏 EfficientNetV2-S 参数预测器。逐图 ISP 50 步、修图 25 步。

### Evidence scope
跨 DSLR、手机和人像修图域，四项全参考及两项无参考指标的跨域均值优于基线；三选一用户研究中，ISP 与修图偏好占比 54.2% / 61.6%。作者提供项目页。

### Limitations / competing explanations
要求渲染链可微；优化目标继承 NR-IQA 偏好与盲点；单次前向仅说明模型调用次数，未给手机端到端功耗、热与延迟。用户研究优势不能推出生产 ISP 收敛或安全性。

### Next experiment
在真实不可微 ISP 上用代理梯度/混合搜索，按肤色、夜景、饱和高光分层评估；同时记录参数越界率、端侧耗时与盲评偏好。

## References
- [arXiv v1](https://arxiv.org/abs/2612.09671)
- [Project](https://ntuneillee.github.io/research/saki/)
