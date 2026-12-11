# HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration

## Recall
- **结论**：生成式修复中的“清晰但错误文字”应被当作事实性失真；HalluciText 用 OCR 置信度定位和 VLM 测试时纠错，训练免改。
- **身份/时间**：arXiv:2612.12446v1，2026-12-08；NeurIPS 2026；Samsung AIC-Toronto。
- **核验范围**：全文与补充材料选段；无独立复现。

## Evidence note
CW-CFG 对文字区域按 OCR 置信度加权引导，V-TTG 用 VLM 识别幻觉区域并向低分辨率证据约束；在多数据集/两类文本感知扩散模型上 OCR-F1 最高提升 4.42 点，常规 IQA 基本持平。

### Limitations / competing explanations
UniT 基线 6.59s，组合方法约 10.37s（服务器级硬件；VLM mask 每 10 步复用），明确非移动端实时；OCR/VLM 自身错检会把“证据不足”误判为可纠正；常规感知指标不惩罚事实错误。

### Next experiment
建立手机场景文字忠实度集，按证据充足度分层；同时报告拒答/不增强策略、OCR 精确率召回率、端到端延迟和功耗。

## References
- [arXiv v1](https://arxiv.org/abs/2612.12446)
- [Project](https://hallucitext.github.io/)
