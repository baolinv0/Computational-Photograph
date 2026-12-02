# BluePixel：原生 4K 模型与 Agent 协同的图像编辑系统

目录：[快速回忆](#快速回忆) · [系统证据补核](#2026-12-02-系统证据补核) · [References](#references)

- **身份**：arXiv:2610.19882
- **首次公开（已核）**：2026-10-14，v1
- **本次核验**：2026-12-02；原论文方法/表格及官方release模型卡；2026-10-16首次覆盖保留
- **独立复现**：未进行

## 快速回忆

**问题**：单一端到端编辑器难同时完成精确参数调节、垂直专家任务、模糊指令理解与 4K 保真。

**机制**：从 1K 预训练编辑器逐步适配 VAE 到 4K，continual learning 吸收长尾技能，RL 调整美学—保真权衡；SATP 将 50 步蒸馏到 4 步。Agent 把指令拆成专家/通用操作，用同一 reward model 验证并限次重试。

**证据**：作者报告单张 Kunlunxin P800 XPU 上 4K 编辑 8.7 s；VINS-4KEval++ 共3,305个样例；共同模型比较采用2,513样本子集，详见下方2026-12-02纠错。首页明确 vivo、南京大学、上海交大署名，并给出项目、代码和模型入口。

**决策边界**：8.7 s 是服务器级 XPU 的单次模型结果，不是手机端时延/功耗。训练与验证复用 reward model，可能形成共同偏差；排名不等于身份、文字或局部颜色绝对安全。

**下一步**：复核代码/权重许可证与可下载性；用脸、文字、重复纹理、局部色彩和极小编辑区域测试 SATP 与 agent 重试的保真回归。

## 精读记录

- 主要工业意义是把 native 4K 编辑公开成系统工程，而非只公布 backbone。
- 参数工具与生成模型的路由边界可能比继续放大单模型更可控。
- **可能关联**：适合作为编辑器“确定性工具优先、生成模型兜底、统一 verifier”的产品架构样板。

## 2026-12-02 系统证据补核

**核验扩展与纠错。** 论文为9B主干、F64C128 DCAE、Qwen3文字编码器；8.7秒是P800 BF16四步编辑模型，不是完整Agent。原卡VINS-4K-Eval++的3305为整个数据集；共同比较用2513个样本，不能把整集规模写成所有模型共同评测规模。该子集论文BluePixel Overall8.62、NC9.06、success63.2；GPT Image2为9.15、9.34、74.8。

官方2026-11-03 Turbo release是SATP中间checkpoint，未附加完整后训练/RL；当前Turbo/INT8不能直接继承论文完整模型质量。Turbo transformer safetensors为FP32共36,314,324,992字节（约36.3GB），VAE约2.7GB、BF16 TE约8.2GB另计；官方建议80GB+GPU。INT8 transformer约9.1GB是文件，不是显存峰值；config写BF16不能改变已存FP32张量的字节数。

保留首次覆盖2026-10-16；此前“模型与Agent协同”机制仍成立，参数/精度/quality/checkpoint分别记账。来源：[原论文v1](https://arxiv.org/pdf/2610.19882v1)、[官方代码](https://github.com/vivo/BluePixel)、[Turbo模型卡](https://huggingface.co/openvivo/BluePixel-Turbo)、[INT8](https://huggingface.co/openvivo/BluePixel-Turbo-INT8)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为correction，不改变首次公开、首次覆盖与既有阅读状态。

## References

- [arXiv abstract](https://arxiv.org/abs/2610.19882)
- [Project page](https://tech.vivo.com/BluePixel)
- [Author repository](https://github.com/vivo/BluePixel)

