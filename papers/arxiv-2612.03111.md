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

## 2026-12-06 正文补核（历史整理，不作新论文）
原 arXiv HTML 本次不可达；通过 alphaXiv fullText 获取标有 arXiv:2612.03111v1（2026-12-02）的原文提取文本，核验 §3–5、Eq.1–8、Table1/Fig.4/10 的正文和结果陈述，未核补充材料全部表格。首覆仍为12-04，原 PROBE 保留（面向分类的实验有价值，跨3A/任务与实际在线部署仍待验证）。
- 输入：已获得的单张采集图、冻结分类器各重复空间block特征；CNN/ViT空间网格；1000张干净源图离线标定，不需要目标域标签在线训练。真实任务标签仅用于离线审计。
- 每通道 FFT 圆形低通半径2 Fourier bins，逆变换；绝对残差经3×3局部均值（circular padding）。每block/channel参考残差第25百分位为固定阈值，统计低于或等于阈值的空间比例CPU；每层取CPU最大的ceil(0.25C)通道均值U_l。参考分布的平滑上尾秩q_l=(n_greater+0.5 n_equal+0.5)/(N+1)，跨层U=-2 sum(log q_l)。全模式T=max(1+U,1)，用softmax(logits/T)最大值排序，不改变单张类别argmax。早筛只用前若干block的flatness，不执行后续logits。Fisher sum是评分构造，不是独立层假设成立的显著性检验。
- §3 Fig4：八骨干、64候选验证，首block flatness Failed-Exist AUROC .739 vs MSP .642；残差中位数与flat area均值仅差0.13百分点，不能把全部收益归因于二值面积。部分SwinV2末block ATS更优。改pooling的ResNet18试验是支持诊断，不证明唯一因果机制。
- §5.1/Table1：13冻结分类器、Luminous与Diverse，27个测试候选设置；FE（MSP选错但存在正确候选）与Succeed等权的Balanced选择准确率65.95%，比ATS高2.23个百分点（配对95% CI 1.57–2.88），MSP=50%由协议构造；恢复35.68% FE，保留96.22% MSP成功。不可外推到自然FE比例，也不提高候选oracle。
- §5.2/Fig10：自然场景混合，前10% block flatness选中正确候选72.29%，全block flatness72.20%，完整MSP71.12%；batch32评分耗时相对MSP减少82.68%，显存+1.24%。若要最终分类还要完成所选候选的剩余网络。RTX4090 DINOv2-g全评分时延增加4.3–6.8%（batch8/32/64），EfficientNet-B0增加31.1–117.4%；评分时延不是传感器+搜索+最终推理总成本。
- 前序：ATS中间激活温度缩放为直接竞争，Sobel/像素熵是无需模型强基线，Lens在线搜索与ES-Suite多任务效用审计是同组相关路线，不是独立复现。§5.3称附录有合成腐蚀和mask selection迁移试验，未核具体表格，不能宣称跨任务普遍成立。最小判别为同候选池、同预算对比MSP、熵、简单feature variance/median、flatness以及oracle；分别报告正确选优、总成本与跨场景校准。当前证据是观测后选择，不是预测未执行动作的未来效用。

## References

- https://arxiv.org/abs/2612.03111
