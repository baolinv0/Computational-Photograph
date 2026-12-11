# Rethinking Mapping Conflicts in Joint Low-Light Image Enhancement and Deblurring

## Recall
- **结论**：联合低照增强/去模糊的关键不仅是网络容量，而是去噪与结构恢复、单输入多亮度目标的映射冲突。
- **身份/时间**：arXiv:2612.14707v1，2026-12-09；北京师范大学。
- **核验范围**：全文选段；无独立复现。

## Evidence note
DPG-Net 用多尺度结构先验与交叉注意力缓解任务间冲突，并以目标亮度/输入亮度构造空间光照先验，允许推理时亮度控制；在 LOL-Blur 与 Real-LOL-Blur 上报告竞争性保真和感知指标。

### Limitations / competing explanations
合成 LOL-Blur 是主要定量支点，Real-LOL-Blur 缺少参考真值；结构/亮度先验增益也可能来自额外容量；未给手机 RAW、跨传感器、端侧时延与功耗。

### Next experiment
在同参数量下与多任务梯度冲突方法比较；加入真实 RAW burst、不同快门/ISO 和动态主体，测伪影、亮度控制单调性与端侧成本。

## References
- [arXiv v1](https://arxiv.org/abs/2612.14707)
