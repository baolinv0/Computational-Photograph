# CLEMENS: Controllable Learning for Multi-Degradation Image Restoration and Enhancement with Selectivity

## Recall
- **结论**：把 AIOIR 从“全清除”改为选择退化类型与连续强度，适合摄影中保留雾/氛围而非追求单一 clean target。
- **身份/时间**：arXiv:2612.12441v1，2026-12-08；上海交通大学。
- **核验范围**：全文选段；无独立复现。

## Evidence note
先分解粗 clean 与残余退化，再以原图共同条件化预训练单步扩散；多模式训练 + CFG 控制移除/保留与强度，门控跳连保结构。在 WeatherBench 报告最佳保真，在 CDD-11 报告最佳感知质量，CCDD-11 支持选择性移除。

### Limitations / competing explanations
控制建立在预定义合成退化标签上，现实复合退化可分性未证；负 CFG 强度的“增强”可能偏离物理证据；未给端侧成本与真实相机跨域。

### Next experiment
加入真实雨雾夜景、未知退化和错误标签，测目标退化移除率、非目标保持率、控制单调性及幻觉率。

## References
- [arXiv v1](https://arxiv.org/abs/2612.12441)
