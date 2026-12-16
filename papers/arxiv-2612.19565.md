# Fidelity-Aware Diffusion for All-in-One Image Restoration

- Authors: Yan-Ting Chen, Yu-Syuan Xu, Hao-Wei Chen, Hsien-Kai Kuo, Chun-Yi Lee.
- Canonical ID: arxiv-2612.19565; arXiv v1 submitted 2026-12-12 02:21 UTC; checked 2026-12-16. First covered: 2026-12-16. Earliest public evidence verified: arXiv v1; earlier public channels not exhaustively checked.
- Main theme: T03. Secondary: T05, X01. System roles: restoration executor, training, inference-time control.
- Verdict: GO-E. Map change: New route + Boundary refinement. Value: method/engineering, with an analytical decomposition of two error sources.
- Verification: official arXiv HTML v1, method §§2–4, Tables 1–5 and 10–12, Appendix D/E checked; no independent reproduction.

## 快速回忆

把扩散恢复的误差拆成两项：score 网络每步估计误差，以及反向采样噪声带来的随机误差。前者用回归恢复器提供的全局/局部上下文及轨迹锚定缓解；后者用推理时噪声尺度控制。因此同一模型可在推理时调节 distortion–perception 工作点，而不是训练时固定一个目标。

记住：**回归结果是参考与锚点，不是扩散阶段唯一输入；采样随机性是另一个独立控制轴。**

## 精读记录

### 输入、输出与机制

输入为退化图像 y。Stage 1 用轻量 U-Net 回归恢复器 R(y)，训练后冻结。Stage 2 的 IR-SDE score 网络同时接收 y 与从回归预测提取的双粒度上下文（global vector + local map）；上下文既条件化 score 预测，也可在每个反向步骤将状态以小权重 rho 拉向回归参考。采样噪声尺度 gamma 控制随机误差。输出为恢复图像；gamma/rho 提供推理期控制。

### 作者证据（限定于论文协议）

- 五项任务：denoising、deraining、dehazing、deblurring、low-light；合成/标准数据划分包括 CBSD68、Rain100、RESIDE、GoPro、LOL-v1。
- Table 1：作者报告 deterministic setting 平均 PSNR 31.12 dB、SSIM 0.924；stochastic setting 平均 LPIPS 0.059。两项是不同采样工作点，不能把三个最佳指标理解为同一输出同时取得。
- 同一训练模型的 gamma 扫描显示平均 PSNR 从 30.77 降至 29.62 dB，LPIPS 从 0.100 改善至 0.064（Table 4，三项任务）；轨迹锚定在 deterministic setting 将平均 PSNR 31.01 提至 31.12 dB（Table 5）。
- Table 3：去掉上下文平均 PSNR 30.11；global/local单独约30.99/31.02；组合31.01，说明双粒度组合对SSIM/LPIPS有补充，不应把全部收益都归于“global+local同时存在”。
- Table 10：H100、512×512、batch 1、bf16、50次平均；100 NFE 1.92s，降到5 NFE约0.149s、平均PSNR 31.07。仍慢于一步回归方法；不能外推手机或高分辨率。
- 作者给出未见噪声强度与雨强测试；不是跨相机、真实手机 RAW 或未知物理退化验证。

### 前序与关系

- IR-SDE：引用前序/基础采样框架；FADIR沿用 mean-reverting SDE。
- DA-CLIP、DiffRes：LQ条件扩散路线的直接比较对象。
- DiffBIR：回归先验条件扩散的相邻路线；FADIR的关键区别是扩散过程仍保留原始退化输入 y，不只看回归输出。
- AnyIR：强回归型 all-in-one baseline。FADIR报告的平均PSNR高0.37 dB，但数据/协议和完整成本仍需匹配审计。
- 关系判断：FADIR与DiffBIR属于相关条件化范式但输入信息保留方式不同；与AnyIR是恢复策略竞争，不是方法继承。

## 证据边界

1. 指标和数据以五个常见任务为主；不覆盖真实相机 RAW、跨设备颜色/噪声、移动端。
2. paired training依赖明确，论文承认无法直接处理无配对监督的退化。
3. 100步时生成阶段主导耗时；5步大幅降时但仍非一步/端侧方案。
4. 回归锚点失准理论上可能传播误差；作者对最差10%样本作了补充测试，但没有显式在线检测并切换锚定强度。
5. LPIPS改善表示感知特征距离变化，不证明生成细节与真实场景事实一致。

## 判断与行动

旧判断：扩散恢复的像素保真与感知质量通常在训练/架构层面取舍。新证据：可把采样噪声与逐步估计误差分开处理，并把主要 tradeoff 暴露为推理参数。当前判断：这是有价值的统一控制接口，但仍是配对监督、桌面GPU验证的多步扩散系统；不据此替换轻量确定性恢复器或移动ISP。

最小后续审查应固定训练数据、backbone、NFE和完整预后处理，对 gamma/rho 做任务分层，并独立审计结构真实性；尤其区分“LPIPS变好”与“细节更可信”。

## References

- Original v1: https://arxiv.org/abs/2612.19565
- HTML: https://arxiv.org/html/2612.19565v1
- Code: https://github.com/pithreeone/FADIR
- IR-SDE: https://arxiv.org/abs/2301.11699
