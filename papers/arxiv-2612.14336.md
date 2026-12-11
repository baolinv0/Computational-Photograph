# Beyond Achromatic Pixels: Camera-Agnostic Color Constancy via Cross-Camera Color Mapping

## Recall
- **结论**：跨相机 AWB 的主要不稳定证据来自有色表面；CACM 用保持光源信息的跨相机颜色映射做在线相机增广，并逐步白平衡迭代。
- **身份/时间**：arXiv:2612.14336v1，2026-12-09；AAAI 2027。
- **核验范围**：全文选段；代码链接已声明；无独立复现。

## Evidence note
在 Gehler-Shi 留一相机测试中报告 1.49°±0.04° mean，并在 Cube+ 与 NUS-8→Gehler-Shi 的 mean / worst-25% 取得领先；不需目标相机图像或元数据，参数量低于 1B VLM-CC 的三分之一。

### Limitations / competing explanations
公开数据集相机池仍小，光谱响应与手机多摄联合 AWB 的覆盖不足；在线“虚拟相机”可能插值已有响应而非外推新 CFA/滤光片。未报告 ISP 量化、端侧时延或复杂混合光。

### Next experiment
做“完全留出传感器族 + 双光源 + 饱和通道”三轴测试，并与简单传感器线性校准、少样本目标相机适配比较。

## References
- [arXiv v1](https://arxiv.org/abs/2612.14336)
- [Code](https://github.com/NothingIknow/cacm)
