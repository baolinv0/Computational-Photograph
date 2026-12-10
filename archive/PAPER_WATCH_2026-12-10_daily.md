# Paper Watch v3.2 — 2026-12-10

## Coverage / date / dedup
- Read default-branch ARCHIVE_PROTOCOL, PAPER_WATCH_V3, LEGACY, LITERATURE_MAP, registry, surveys index, 12-07/09 records and relevant canonical surveys/cards; CameraPaper README and knowledge index. Registry initially 222 items plus separate legacy records; did not create a second index.
- Dec 9 official arXiv announcement lists: cs.CV 339 entries/191 new, eess.IV 18/3, cs.AI 474/126, cs.LG 458/146. Counts include cross-list duplicates across categories; 466 new entries, not unique papers. Keyword screening and open web discovery over RAW/HDR/ISP, AWB, TM, restoration/SR, quality/reward, preference, editing/multi-reference/Agent, data/efficiency and benchmarks; not full-text reading of all listings.
- AlphaXiv author search since Nov 26: Michael S Brown, Yulun Zhang, Kai Zhang, Lei Zhang, Ying Fu, Hua Huang, Tianfan Xue, Felix Heide, Ramesh Raskar, David Bull, Javier Vazquez-Corral, Wenqi Ren, Xiaochun Cao, Hyung-Sin Kim, Yansong Tang, Jian Zhang, Jinshan Pan, Chao Dong, Jia-Bin Huang, Shuhang Gu. Author resolution errors (Javier resolved to different person; low-count/name ambiguity for several Chinese authors); Jinshan Pan author index missed new papers found on official list. Global successful-check watermark NOT advanced. No claim of exhaustive coverage.
- Three v1 papers first submitted Dec 8, official announcement Dec 9, first covered Dec 10, IDs absent from prior registry. Project/earlier public disclosure searches not exhaustive. Original extracted full text via alphaXiv, selected methods/tables checked; no independent reproduction.

## New findings (not backfill)
| ID | Primary / linked themes | Decision / substantive change | Main survey |
|---|---|---|---|
| [ReViseSR](../papers/arxiv-2612.12336.md) | T03 / T06,T04,X01 | GO-E; Bridge + Boundary refinement: regional risk is not marginal utility of an action, same-state residual and rollout | [selective recovery](../surveys/selective-task-aware-restoration.md) |
| [DreamLite2](../papers/arxiv-2612.12225.md) | X01 / T02,T06,T03 | GO-E; Engineering maturity + Boundary refinement: reference count and device-specific latency, 4-step executor | [mobile efficiency](../surveys/mobile-isp-and-event-hdr-efficiency.md) |
| [Calibrated Spectral Rendering](../papers/arxiv-2612.12895.md) | T04 / T05,T01,T02 | GO-E; Counter-evidence + Boundary refinement: distinguish physical color truth from preference and compare WB-only | [GT validity](../surveys/low-light-iqa-and-gt-validity.md) |

Historical comparisons: FaithDiff CVPR25 and Sea-thru CVPR19 official original passages/abstract checked; DreamLite/SnapGen predecessor from current related work; DriftIR, TrustUIQA, SGVD, AUTOREF as prior map anchors not independently reread today. No assertion of causal inheritance beyond shared team where verified. No claim of consensus or user project status.

## Persistence / readback
- Cards: 6aa925dce9dbfa561dea1ac9e563102d41860c88; 4e47663d61ac9f4044ae063e70c90c0e4fd4d9c4; 2bcae7107c8e1007bc70639a23bace1063468df2. Exact content readback all three.
- Six related existing surveys (selective-task-aware-restoration; artifact-grounded-reward-and-verification Q1/H1/H2 and property index; mobile-isp-and-event-hdr-efficiency; multi-reference-executable-scene-control; low-light-iqa-and-gt-validity; imaging-training-data-synthesis), LITERATURE_MAP, surveys/README updated and exact readback verified. No new survey. Latest map commit 4e19e272772e3087526529bb1af286489d986ff7; latest IQA Map a5e7ed5a322c4c8d2f3d1507b67e91a359cf44c9.
- Registry 222→225, exact readback; latest commit 4f2ef0ea6dc75edd348559d5488eb0a84bfb5e17. Separate legacy records preserved.
- AlphaXiv membership checked empty before save; all three verified afterward: ReViseSR→Restoration, DreamLite2→Agent, spectral→IQA. No reading-status changes.
- CameraPaper metadata/previous CAPTA sync pending; no write there. No private project data published. Task settings unchanged.

## Backlog / missing evidence (not new alerts)
- AGPOSR 2612.12319, NAGDiff 2612.12848, CLEMENS 2612.12441, HalluciText 2612.12446 (earlier conference disclosure/date pending), PhotoPeel 2612.11925, SARCache 2612.11769, exposure-conditioned defocus augmentation 2612.13333: candidate screening, not promoted; inspect matched budget, benchmark, earlier disclosure and related work. Same-team OPPO/Jinshan Pan papers are distinct mechanisms, not merged as one improvement.
- Harmony multi-reward, Spectral Tracing, Dark-Zero and latent reward interface 2612.02052 replacements, TGSR replacement: identity/version difference pending; no Update verdict. Prior LAMP, SHARP, SMORE, MIWB v2, DistortBench and Stably Wrong still pending, not re-alerted.
- For ReViseSR, strict equal compute and full end-to-end runtime; for DreamLite2, release/thermal/RAW/4K/quality-matched device analysis; for spectral benchmark, actual asset downloads and prior disclosure. Supplemental text explicitly limits initial release to 20 of 1000 scenes, remaining after publication; no full-release claim.
- No Capture Map revision: the spectral paper's measured range is an evaluation/modeling input; it does not establish a task-conditioned capture policy or new action value under controlled sensing. T01 searched; related cross-link in T04/T05, not forced.
