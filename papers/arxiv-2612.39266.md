# Rethinking Inference Acceleration for Instruction-Based Image Editing: Disentangling Quality, Fidelity, and Computational Cost
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.39266; Aman Mussa, Yuan Gao, Jiawen Wu, Pengfei Zhang, Bo Xin, Madina Mansurova, Yanwei Fu.
- arXiv v1 submitted 2026-12-23; official cs.CV announcement 2026-12-24 (earliest verified public date; earlier distinct publication not established by exact-title search); first covered/checked 2026-12-26.
- GO-E / Counter-evidence + Engineering maturity; X01 primary, T04/T02/T06; execution, evaluation, deployment. decision_key: editing_acceleration_matched_latency_step_baseline.
- Verification: original HTML v1 selected sections 2–4, 7, 9.6, 20 and conclusions, Tables 12/24 as described; no independent replication.

## 快速回忆
评价免训练编辑加速时，必须与相同真实延迟的原采样器少步版本比较，且将编辑目标达成、与原多步输出一致、实际延迟分别报告。
## 精读记录
Two main backbones Qwen-Image-Edit-2511 and FLUX.2-klein-base-9B; subset on Qwen-Image-2.1 and FLUX.3. Four families: fewer steps, cache, fewer guidance branches, fewer tokens. Same-speed comparison uses reduced steps and measured wall time; paired photo-level intervals, two seeds for selected stack. About quarter steps yields ~4x and overall automatic judge equivalence with secondary warnings. Most individual settings' intervals against equal-speed step control include zero; Qwen some methods improve PSNR to full-step up to 6.3dB, FLUX benefit shrinks/reverses. Section 9.6 Qwen stack on one A800 9.6–9.7x vs uncompiled full steps; ~6.3x vs compiled INT8 full steps, execution/precision ~1.54x. No step-only run at stack's speed, hence no matched superiority claim. Sections 7/20: automatic judges miss localized failures/color shifts; full-step output is not scene truth. Authors report, not independent.
## 证据边界
Strong simple baseline is equal-wall-time fewer steps, same model/precision/compile/seed; comparison with full baseline measures total speed only. Equivalence applies to selected judge criterion, not every edit or human preference. No phone, 12MP or real GT fidelity evidence. Separate offline calibration on held-out configs and online frozen editor+sampler→RGB+latency. Agent search optional, not evaluated. Compare cache/forecast (SpecKCast, TeaCache, TaylorSeer), guidance/token pruning and distillation; not direct inheritance or general proof. Distillation changes weights/output distribution. Action: keep existing approach, add latency-matched simple baseline and per-region protection/independent blind audit before increasing complexity. 
## References
- https://arxiv.org/html/2612.39266v1
- https://github.com/aman-mussa/EditPace (author-provided; installation not tested)
- [SpecKCast](arxiv-2610.26837.md)
