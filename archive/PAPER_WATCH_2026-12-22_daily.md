# Paper Watch v3.2 | 2026-12-22

## Discovery and evidence scope
- Official arXiv 2026-12-21 announcements, cs.CV/eess.IV/cs.LG/cs.AI/cs.GR: 304/15/422/399/11 listed records (1151 including replacements and cross-lists; not unique papers). Selective keyword screening and open searches across acquisition/RAW/HDR/ISP, tone/color, restoration, evaluation/reward, data, agent/multi-reference and efficiency. AlphaXiv broad discovery since Dec18 and 28 researcher-index queries since Dec8. Chao Dong query surfaced AutoIR; Jinjin Gu query missed that coauthored work; name ambiguity and indexing delays remain. Not an exhaustive full-text or author-homepage scan; no global successful-check watermark advance.
- Read ARCHIVE_PROTOCOL, PAPER_WATCH_V3, LEGACY, LITERATURE_MAP, registry, prior daily log and survey indices, relevant canonical surveys and CameraPaper instructions/index. Deduplicated against registry. Both selected papers arXiv v1 submitted Dec18, Dec21 listing, first covered Dec22; exact-title searches found no earlier public source, not proof of earliest possible public disclosure.
- Two GO-E new notifications, both main T06. AutoIR: [original](https://arxiv.org/abs/2612.30322), [card](../papers/arxiv-2612.30322.md). FaceRoute: [original](https://arxiv.org/abs/2612.30379), [card](../papers/arxiv-2612.30379.md). No independent replication. AutoIR PDF selected figures/tables and alphaXiv text; FaceRoute original HTML methods, Table1, strength-matched comparisons and limitations.

## Decision deltas
- AutoIR: offline degradation identification + specialist development, given five paired support examples and predefined library. Table3 rules DC vs LLM DC fixed Swin 24.27→27.16 dB DIV2K; RS +0.04, CR +0.43. Main increment diagnostic/data model, not architecture search. Real SIDD 30.59 vs X-Restormer 31.95; equal-budget numerical search untested; full offline API/retraining cost unverified. Online fixed specialist. Historical AgenticIR/IKC/AutoRef distinguish control objects, not direct inheritance unless original cites.
- FaceRoute: attention reference gain vs copying; matched reference similarity sweep removes evidence for additional benefit of tested complex routing after correction, not equivalence. Offline held-out same-person image similarity vs online reference similarity; CP, per-person and position binding audited separately. No automatic alpha choice or independent human evaluation. Relates to AUTOREF, MAGPIE, WithAnyone as competitive or complementary mechanisms, not inheritance.

## Backlog / non-alert
- RestoreSteer 2612.30822, Quality Signal Is Already There 2612.29880, DARTCache 2612.31063: earlier public review/version provenance or substantive-delta checks pending; arXiv posting alone does not establish novelty.
- PTO 2612.30285, FAHA-SR 2612.31011, event weather restoration 2612.30398, PITA 2612.30448, 2612.31894: candidate-level screening; original evidence and relevance still pending. CV-Arena and AKQ 2612.26217 replacements: material version difference not established. Do not notify as new based on listing alone.
- Capture Map unchanged; no direct qualifying capture evidence promoted. No project-state claims, no private experiments archived. No task setting changes.

## Actual receipts (readback)
- AutoIR card e892a9f528177f7d93b309656cb5efb009040c23; FaceRoute card 1b7138b61a9267c69265a10064a09b36a4383c0b.
- [CameraPaper canonical restoration agent survey](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md) b5e25728b32a7af9db1b9aafac0f4d4e0aa65fae.
- [Multi-reference control](../surveys/multi-reference-executable-scene-control.md) 8a05dd013d97c09a4a1f98b8e531a04f26f3846f.
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md) bc57bdd9a852e2a308e8aaa4e4e31f8ac4658188.
- [Data synthesis](../surveys/imaging-training-data-synthesis.md) 85620e9483add7ec84fbb9cd1ba516c338cd534d.
- [Map](../LITERATURE_MAP.md) caaf6ee4dd9bde3fe1bbaf09b3d695152efa6acc; [survey index](../surveys/README.md) a279add24af80fa37dc2d2f93deb1e776465415c.
- Registry 260→262, commit e0f1bd4dcf35771289ff60ad3b268fdfe73b6123, exact readback.
- alphaXiv Agent: both previously absent, saved and membership read back; no reading-status changes.
