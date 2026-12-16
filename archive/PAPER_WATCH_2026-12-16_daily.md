# Paper Watch｜2026-12-16

## Discovery scope and coverage
- Restored ARCHIVE_PROTOCOL, PAPER_WATCH_V3 v3.2, LEGACY, registry, LITERATURE_MAP, survey index, T03 restoration survey and efficiency survey. Checked official arXiv listings/search results and open discovery across restoration, RAW/ISP, IQA/reward and agentic editing.
- The last full successful archive event is weekly 2026-W50 (Dec11). Dec14–15 daily checks explicitly remained partial and did not advance a global successful-check watermark. Therefore Dec12 first-submitted FADIR is treated as newly covered in this run, not claimed to be newly submitted today.
- Search coverage remains selective, not exhaustive. Core-author roster/per-source successful watermarks were not fully restored; no claim of complete author coverage.

## New paper / Topic Update
- **FADIR, arXiv:2612.19565 v1** — Yan-Ting Chen et al.; first submitted 2026-12-12 02:21 UTC; first covered 2026-12-16. GO-E; T03 main, T05/X01 secondary; roles: executor/training/inference control; map change: New route + Boundary refinement.
- Plain claim: separate reverse-diffusion estimation error from injected sampling-noise error; regression-derived global/local context and trajectory anchoring target the former, noise scale controls the latter.
- Official HTML v1 checked: §§1–4, Tables 1–5 and 10–12, Appendix D/E. Five standard paired tasks; deterministic average 31.12 dB PSNR/0.924 SSIM vs stochastic LPIPS 0.059 are different operating points. H100 512x512 batch1: 100 NFE 1.92s, 5 NFE 0.149s. Paired-data dependence, no mobile/RAW/cross-camera validation, no independent reproduction.
- Prior art: IR-SDE framework (direct sampling predecessor); DA-CLIP/DiffRes are LQ-conditioned diffusion comparators; DiffBIR is a related regression-conditioned route but FADIR retains original LQ input in the diffusion process. AnyIR is strong regression baseline. These are related/competing routes, not all method inheritance.
- Old judgment → new: tradeoff often fixed by model/training choice → FADIR exposes a controllable operating point via sampling noise and anchoring. Unchanged: generative detail is not automatically factual; paired GT and full inference cost remain constraints.
- Main survey: surveys/efficient-generative-restoration.md; T03 map updated; no IQA/Capture map change warranted.

## Historical / backlog
- AGPOSR arXiv:2612.12319 (v1 Dec8) is a useful T03/T04/T05 region-adaptive prior/strength and negative-driven preference route; predates last full successful Dec11 check, so not a new alert. Full text opened at arXiv; historical follow-up backlog only.
- MOD-ISP arXiv:2612.18891 already registered and alerted Dec15; no duplicate. Its project/code and local DNG stage verification remain backlog.
- LAMP arXiv:2612.07127 (Dec4) is historical, not new; action-conditioned predictor and retention/rollback are related to T06, but not a current alert.
- Further leads (ScoreLens, VPEBench, multi-instance steering, Gaussian aperture, information-shared SR) remain backlog from Dec15 log; not promoted without primary-source review.

## Archive and sync
- FADIR canonical card created: papers/arxiv-2612.19565.md.
- Updated: surveys/efficient-generative-restoration.md; LITERATURE_MAP.md; surveys/README.md; archive/registry.json.
- GitHub write responses recorded below; Exact readback complete: card, survey, map, index, registry and log confirmed; alphaXiv Restoration membership confirmed.
