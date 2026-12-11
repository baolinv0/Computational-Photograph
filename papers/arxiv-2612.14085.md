# ReCAST: Long-Horizon Multi-Turn Image Editing via Sequential Resampling

## Recall
- **结论**：长链编辑应显式训练“带误差的历史状态”，同时用原图和已验证参考锚定，避免逐轮漂移。
- **身份/时间**：arXiv:2612.14085v1，2026-12-08；Adobe / Boston University。
- **核验范围**：全文选段；项目页可访问，未独立复现。

## Evidence note
构建最多 10 轮的高保真轨迹，训练时顺序重采样参考 latent，并条件于原图、上一状态和指令。EdiVal-Bench overall 76.8%，略高于 Nano Banana 2 的 75.6%；20 轮中指令跟随 46.8%→79.4%，背景 LPIPS 降 47.3%。

### Limitations / competing explanations
训练轨迹的验证器与基准可能共享偏好；封闭模型比较受版本和提示影响；20 轮累计成功仍明显下降，模型与移动端成本未披露。

### Next experiment
将“无操作保持、局部编辑、全局调色、重建”交错到 40 轮，逐轮记录身份、文字、色彩和背景漂移，并在不同基座复现。

## References
- [arXiv v1](https://arxiv.org/abs/2612.14085)
- [Project](https://kim-dahye.github.io/ReCAST/)
