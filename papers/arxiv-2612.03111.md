# PercepT: Perceptual Uncertainty for Model-Specific Image Quality Estimation under Physical Capture Shifts

ID arxiv-2612.03111 | Eunsu Baek, Keondo Park, Jiyoon Kim, Sojung Kim, Taesik Gong, Hyung-Sin Kim | arXiv v1 2026-12-02；本周首归档。T04/T01；IQA、相机捕获、模型特定质量门控。PROBE / New problem framing + Early-exit signal。原文摘要与alphaXiv相关正文页已核；未独立复现，完整表格仍待二次核验。

目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [下一步](#下一步) · [references](#references)

## 快速回忆

把“图像质量”定义成某个冻结视觉模型在物理光照/相机设置变化下能否正确识别，而不是人的通用美感。通过早期特征相对低通重建的空间平坦度测量感知不确定性，目标是比softmax置信度更早发现“看起来熟悉但已不可辨”的输入。

## 机制

PercepT不训练通用NR-IQA网络，而在目标分类器的中间特征上比较局部响应与低通重建，量化广泛区域缺乏空间细节、少量强激活却维持高MSP的情况。分数用于同一场景不同捕获版本的选择，并可只跑前10% blocks作为早期质量门。

## 证据与边界

作者在两个物理捕获shift基准ImageNet-ES Luminous与Diverse、13个分类器上报告：保留96.22% MSP成功样本的同时找回35.68%可恢复的MSP失败；前10% blocks选择准确率72.29%，高于完整前向MSP的71.12%。这是作者局部信号，不等于通用IQA共识。

尚未验证RAW/ISP中间域、检测/分割/生成模型、端侧墙钟与能耗；相同场景多拍选择不等同于绝对质量评分。结果依赖目标模型，跨模型复用和对人眼观感一致性不应假定。完整方法表与误差分层仍需二次核验，故标记PROBE而非部署建议。

## 下一步

用固定相机拍同场景的曝光、增益、模糊与白平衡阶梯；对目标下游模型比较PercepT、MSP、通用IQA与真实任务错误，并记录早退后实际节省的端到端时延/功耗。若跨ISP版本排序稳定，再考虑用于3A或拍摄重试门控。

## References

- https://arxiv.org/abs/2612.03111
