# ReViseSR: Revising Generative Real-World Super-Resolution Where It Fails

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

ID arxiv-2612.12336；Congyu Wang, Long Sun, Jiangxin Dong, Jinshan Pan（南京理工大学、湖南大学）；v1 首传2026-12-08，12-09官方新公告，首次覆盖/核验12-10；更早项目公开未闭合。主T03，次T06/T04/X01；执行/诊断/策略/训练；GO-E，Boundary refinement + Bridge。原文v1经alphaXiv全文文本提取，§3–4及Tables1–4选段核验；非独立复现。decision_key: realized_restoration_action_conditioned_local_trajectory_revision.

## 快速回忆
问题：发现某一区域不可靠，不代表某个具体修复动作会使它变好。把区域风险与候选动作效用拆开，基于同一latent状态计算两个速度场的差，再学习空间/时间变化的修订强度。
旧路线：FaithDiff在首次生成前强化LQ特征与生成先验对齐；SGVD在图内混合LQ与生成proposal；DriftIR用同次轨迹漂移决定提交；ReViseSR对已经生成的结果再进入采样轨迹。是共同问题/竞争控制位置，非已证明方法继承。

## 精读记录
离线：LSDIR/NKUSR8K、Real-ESRGAN合成LQ，Qwen3-VL生成描述；按源图分开残差训练与controller rollout数据；Qwen-Image-2.1 rank32 Base LoRA，冻结后训练rank8 Correction LoRA、风险融合与动作控制器；两张A800。HQ监督只在训练/离线审计。在线：LQ→30 Euler steps生成初稿并缓存状态→LQ与初稿的梯度、RTV及语义差异形成风险图M→在k_rev=21重入→在当前同一状态计算基线v_b与修正v_c→候选delta=v_c-v_b→按M、当前候选、观测一致性变化预测每token/step强度q→更新v_b+q*delta→解码。短rollout、第二遍状态适配及可靠区保留损失分别处理多步效用、分布偏移、泄漏。无外部VLM Judge控制回路；Qwen3-VL用于文本条件。30步首遍加末段双分支，不能当一步恢复；完整墙钟成本未核。

Table2 RealSR/DRealSR/ScreenSR PSNR：初稿25.95/28.12/24.85；固定强度26.44/28.75/25.25；完整26.54/28.86/25.20 dB。完整相对初稿+0.59/+0.74/+0.35，ScreenSR固定强度反而高0.05。Table4 双seed重采样26.09/28.26/24.88，可靠区漂移DP 5.75/6.01/5.19 vs full 2.23/2.18/1.96。仅rollout controller相对固定强度PSNR+0.24/+0.36/+0.06但漂移增大；加retention令DP约降48%，以0.09/0.20/0.05 dB为代价。Table3 LQ-only风险定位IoU .17、AUPRC .50，LQ+实际初稿 .38/.70；semantic-only IoU .02，梯度与RTV更重要；局部风险仍远非oracle。Table1 RealSR MUSIQ full63.07，VOSR70.59；PSNR 26.54 vs 25.23，感知指标和保真不能互换。RealSR/DRealSR为4x 128→512；ScreenSR为屏幕重拍512→512。VHA+为参考驱动学习型幻觉指标，不是独立人工真值。

## 证据边界
强简单基线：同checkpoint、同重入状态/分支评估次数，固定强度 vs risk-only vs action-conditioned；同时测真实错误ROI改善、原本可靠区漂移和完整延迟。DP仅衡量保留初稿而非证明初稿真实。全模型跨方法比较受Qwen-Image-2.1与采样预算影响；重采样未证明严格总算力相等；无移动部署、独立复现或跨ISP保证。新结论是诊断应与动作增益分开，不是更复杂controller必然值得采用。

## References
- https://arxiv.org/abs/2612.12336v1
- https://github.com/cywang22/ReViseSR （项目页访问待补）
- https://openaccess.thecvf.com/content/CVPR2025/html/Chen_FaithDiff_Unleashing_Diffusion_Priors_for_Faithful_Image_Super-resolution_CVPR_2025_paper.html
- [选择性恢复主专题](../surveys/selective-task-aware-restoration.md)
