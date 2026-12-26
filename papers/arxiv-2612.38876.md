# ShotPath: Evaluating and Improving Photographic Guidance with Before-After Image Pairs
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID: arxiv-2612.38876; Tian Qiu, Hui Liu, Kecheng Chen, Haoliang Li; City University of Hong Kong (alphaXiv institution index).
- arXiv v1 submitted 2026-12-23; official cs.CV announcement 2026-12-24 (earliest verified public date); earlier distinct publication not established by exact-title search; first covered/checked 2026-12-26.
- GO-E; T06 primary, T02/T04/T05/T01 links; target, data, policy, evaluation, training; Bridge + Boundary refinement. decision_key: photographic_guidance_after_pair_supervision.
- Verification: original HTML v1 selected sections 3–5, Tables 1–3, E10–E11, Appendix B; not independently replicated.

## 快速回忆
把专家实际改善前后的视觉变化作为建议方向的离线监督，而不是只对照一段可能遗漏正确建议的文本。在线仍只看待拍/待修照片，输出建议，不执行相机。
## 精读记录
ShotPath-Bench 1000 tutorial before-after pairs, four scene types. Judge sees both photos and suggestion, rates Direction/Specificity/Actionability (0–2). EPA SFT: visual evidence → issue → action, five aspects framing/camera position/subject/focus/exposure, curated DPC-Captions/RPCD. PGPC: separate training pairs, candidate suggestions compared to after image, chosen/rejected DPO; same preference pool across four model families. Table 2 Qwen3-VL-8B direction 0.66→1.38, mean 1.43→1.76, expert mean 1.34→1.56; 12 blinded experts on selected 100 pairs, model-level rank correlation 0.864 (not sample-level). Table E10 Stage1 1.06 vs before-only PGPC 0.68 vs full 1.38 direction; E11 chosen-only SFT 0.78. Table 1 omitted text reference: Qwen judge matches accepted 2% vs image-pair 93.5% (200 constructed examples). These are author results.
## 证据边界
One expert after is a demonstrated outcome, not exhaustive optimal intent or causal control log. Geometric/semantic changes may be confounded; rubric may penalize valid alternative advice; DPO vs SFT comparison confounds training objectives. Human audit is selected subset, no actual user execution or 3A actuation, no mobile latency. Strong baseline same candidates/budget with before-only judge and multiple accepted actions, then physical re-shoot with measured improvement. Offline pairs→EPA SFT/DPO; online RGB+query→advice; human/robot execution and outcome feedback unverified. Historical competitors AesGuide text-reference evaluation, AesFormer/AesRecon portrait pairs (authors cite), PhotoFramer text + visual example and robotic PhotoAgent (complementary, not direct inheritance). Current evidence local support, no consensus. Capture C1/C3/CH1 only advisory; no change to task-driven AE/3A.
## References
- https://arxiv.org/html/2612.38876v1
- https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/photography-intent-action-feedback.md
