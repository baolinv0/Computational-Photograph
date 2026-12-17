# Paper Watch — 2026-12-17

## Topic Update — T03 / X01

### PixRestore: Unified Image Restoration via Pixel Diffusion Transformer
- ID: arXiv:2608.16793; authors: Lingchen Sun et al. (PolyU VCLab / OPPO Research Institute).
- Earliest verified public: 2026-08-17 (v1); material update: v2 submitted 2026-12-15; checked: 2026-12-17. This is an Update, not a new paper identity.
- Claim in plain language: train a restoration-native pixel-space diffusion transformer with degradation-aware DINO conditioning, then convert it to one-step inference.
- Increment: v2 full experiment/ablation and 600-image no-GT real-world evaluation; about 53.70M total parameters and author-reported A800 512² batch-1 ~44ms. Flow pretraining + one-step finetuning beats same-iteration direct regression in the reported setup.
- Caveats: NR-IQA on no-GT images is not fidelity evidence; 44ms is not mobile/4K/end-to-end latency; no independent replication. Training uses 2.83M images across eight tasks.
- Prior routes: PromptIR/AirNet/DINO-IR regression; DiffUIR restoration-native diffusion; FoundIR-v2/Flux-IR pretrained T2I latent adaptation; JiT pixel DiT. ScaleSR is a related pixel-space high-resolution route, not evidence of direct inheritance.
- Main theme T03; secondary T05/T04/X01. Roles: execution/training/data/evaluation/deployment. Map: Engineering maturity + Boundary refinement. Verdict GO-E.
- Action: retain as a strong unified restoration engineering route; do not infer RAW/ISP or phone deployment, and do not change capture/TM strategy.
- Original evidence: https://arxiv.org/abs/2608.16793 ; https://arxiv.org/html/2608.16793v2

## Coverage and limits
- Restored core knowledge base first: ARCHIVE_PROTOCOL, PAPER_WATCH_V3, LITERATURE_MAP, LEGACY, registry, surveys index, IQA Map, Capture Map, relevant restoration/high-resolution surveys.
- Open discovery included recent restoration, RAW/ISP, IQA/reward, agentic editing and multi-reference search; targeted arXiv discovery plus existing registry/survey keyword search. This is a partial keyword/source sweep, not an exhaustive cs.CV/eess.IV/cs.LG daily listing or full core-author roster sweep. Do not advance global successful-coverage watermark.
- AutoRef (arXiv:2609.35530, 2026-09-28) is already backfilled and saved; not new. ARM (arXiv:2612.01149, 2026-12-01) is older than this verified update window and no evidence here that it is a newly surfaced material update; do not notify as new.
- No IQA Map or Capture Map content change was justified by this update. No other candidate passed the combined novelty/evidence threshold in this partial sweep.
- No independent reproduction was performed.

## Archive receipts
- GitHub canonical card, T03 universal restoration survey, high-resolution survey, LITERATURE_MAP and registry updated and read back.
- alphaXiv membership checked before save; arXiv:2608.16793 added to existing Restoration folder and membership rechecked.
- Historical backfill and non-qualifying candidates are not treated as new alerts.
