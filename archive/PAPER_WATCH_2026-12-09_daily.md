# Paper Watch 2026-12-09 — Topic Update

## Coverage / discovery
- Dec 8 official arXiv announcement lists: cs.CV 781 entries (451 new), eess.IV 47 (24 new), cs.AI 901 (224 new), cs.LG 927 (304 new). Keyword screening (not exhaustive individual full-text review), open web queries across T01–T06/X01, including AUTOREF/multi-reference, quality/reward, HDR/RAW/AWB/TM, restoration/SR, editing, data and efficiency.
- Author-index queries: 20 names with Dec 3 lower bound; identity mismatches remain (Javier, Lei Zhang/Ying Fu/Jian Zhang require disambiguation); CAPTA not recovered in Hyung-Sin index. No global successful-search watermark advance. Earlier disclosure search not exhaustive. Current v1 checked for both new records.
- Registry and legacy dedup: both IDs absent before this run; Dec 8 new announcement, first arXiv submission Dec 5 and Dec 7 respectively.

## New findings
- [MorEdit](../papers/arxiv-2612.08699.md), GO-E, T06/T02/T04/T05: immutable source-relative identity and typed recovery; compound joint success and nonhuman boundary. Primary [multi-turn](../surveys/multi-turn-editing-preservation.md); links [IQA](../surveys/artifact-grounded-reward-and-verification.md), [multi-reference](../surveys/multi-reference-executable-scene-control.md). Prior art R-SIE and MIRAGE original material checked. Equal-budget causal attribution remains open.
- [EvECam](../papers/arxiv-2612.10375.md), GO-E, T01/T03/T05/X01: sparse alternating-exposure RGB anchors + events for joint HDR/time synthesis; synthetic ablations and real re-projection, not real HDR GT or mobile deployment. Primary [event HDR](../surveys/mobile-isp-and-event-hdr-efficiency.md); [Capture Map](../surveys/task-conditioned-capture-selection.md), [HDR overview](../HDR/HDR_Papers_and_IQA.md). Prior routes Event-assisted 12-stop/HIVE-Diff/HDRFlow used as comparison, not asserted lineage.

## Backfill / backlog (not new alerts)
- Stably Wrong 2612.08166: Dec 3 submission, Dec 8 announcement, author repository created Nov 30; earlier public visibility not established. Original selected text/table reviewed; useful counter-evidence on temporal filtering and hallucinated high-frequency fidelity, synthetic REDS protocol. Treat conservatively as historical candidate; dedicated canonical backfill and survey insertion pending.
- Screened candidates, not promoted: RecolorFlow 2612.09492; Looped Conditioning 2612.10918; IQA-guided attention 2612.09738; OVSQA 2612.10359; R3 2612.08933; Inspiration Sliders 2612.11002; RouteUp 2612.08704; high-resolution editing 2612.08955; author index adjacent motion planning 2612.10531, RIVEL 2612.10960, skill routing 2612.11154. Full audit and earliest disclosure checks pending.
- Manufactured Matches 2612.01644 replacement needs version diff; previous LAMP/SHARP/SMORE/MIWB v2 still pending. CAPTA CameraPaper metadata sync not retried this run; no new success claimed.

## Persistence
- Cards exact readback: 432426f71fb022469fe38c03f6b2721dee4331d5 (MorEdit), e8287714885cb286b26f55de9eac60f2fe727be5 (EvECam).
- Six related survey/map files, LITERATURE_MAP and surveys/README updated; exact readback confirmed.
- Registry commit c4805d5b77076b6bed402119abe021321f73b782, exact readback confirmed.
- alphaXiv pre-check empty memberships; added MorEdit to Agent and EvECam to HDR; post-check confirms both. No reading status changes.
- No private project data written, no schedule/config change. No independent reproduction or exhaustive source coverage claimed.
