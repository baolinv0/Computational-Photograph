# RestoreSteer: Adaptive Flow Control for Faithful Image Restoration

- ID: arxiv-2612.30822
- Authors: Jinwen Liang, Jie Liu, Jie Tang
- First public verified: 2026-12-18 (arXiv v1); current version v2 checked, 2026-12-22
- Current version checked: v2 / ICLR 2027 conference paper
- Main theme: T03; secondary: T04, X01
- System roles: restoration, inference-time control, evaluation
- Verdict: GO-E
- Map change: New route + boundary refinement
- Verification: original v2 selected method/experiment pages and official arXiv metadata; no independent reproduction

## 快速回忆

问题：flow/diffusion 恢复的生成先验可以补细节，也可能在采样早期改变结构；固定强度的观测约束又会在后期破坏已形成的内容。

旧→新：RestoreSteer 把恢复看成沿采样轨迹的自适应观测控制：早期 RouteCal 修正场景形成，中期 StructAlign 修正几何边界，后期 ObsRefine 只优化受界限的 latent residual，并在每次干预前验证候选；无需重训 backbone，也不需要伪 clean 目标。

记住：**恢复约束的强度应随“可观察证据”和“可编辑自由度”变化，而不是全程固定。**

下一步：把 phase-adaptive correction 移植到 RAW/低照恢复时，分别测结构、亮度、色彩和事实细节约束，不能只沿用 RGB forward degradation。

## 精读记录

### 证据

论文用 300 个 input-reference pairs，覆盖 Gaussian denoising、dehazing、low-light、×4 SR、deblurring 和 colorization 六任务，每任务 50 对；冻结 Qwen-Image-Edit-2511 与 FLUX.2-klein-base-9B，不训练 backbone 或 restoration adapter。作者报告 RestoreSteer 在每个评估任务—backbone 组合上都提高 PSNR、SSIM 和 LPIPS，并通过三阶段消融显示互补作用。

### 批判性判断

数据是合成/标准 paired benchmark，且依赖已知或近似 forward degradation；论文没有手机 RAW、跨相机标定、端侧 latency、功耗、热或真实无 GT 证据。每次 trial 的接受检查只约束当前采样步，不能证明后续轨迹不会再次漂移。生成 backbone 规模也远离手机部署。

## 方案回忆

把 observation model 作为“阶段性证据”，而不是把 inverse operator 全程强塞进 latent。候选动作必须先评估，拒绝后保持原状态，适合做恢复工具链中的安全控制层。

## 裁决与行动

GO-E：值得做小型 RAW/低照验证；优先验证在亮度与结构约束冲突时是否比固定 data-consistency 更稳定。不能把六任务 RGB 结果直接迁移成移动 ISP 结论。

## References

- https://arxiv.org/abs/2612.30822
- https://github.com/JinwenRRRR/RestoreSteer
