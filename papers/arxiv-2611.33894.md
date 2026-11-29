# SIA: Selective Image Analogy
ID arxiv-2611.33894 | Amirhossein Alimohammadi, Kian Izadpanah, Bardiya Kariminia, Yiorgos Chrysanthou, Ali Mahdavi-Amiri | SFU, University of Cyprus, Shahid Beheshti, CYENS | T02 主 / T06,T05,T04,X01 | 目标、数据、执行 | GO-E（历史 backfill；Boundary refinement / New route，非新作通知）。
arXiv v1 2026-11-25，11-26 公告；2026-11-27 已发现，11-28 backlog；作者项目页有更早搜索抓取线索，精确首次公开日期未核定（earliest_public_verified 仅为 arXiv 首传可定日期，不排除更早公开）。2026-11-29 核验正文 §4–6、Tables 1–2、Appendix A–C/E；非独立复现。
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)
## 快速回忆
固定示范前后图 A/A'，从其中多种变化中仅迁移用户选定部分到 B。与把参考风格全部迁移不同，视觉条件本身含有不该执行的证据；仅改文字可能压不住视觉条件。先学习完整迁移，再学习对被禁用 edit phrase 的 token 门控更新，辅以文本 embedding 方向抑制。目标是选择性迁移，不是任意真实图像恢复。
## 精读记录
- 离线：多编辑示范对和完整/子集目标；AnaLoRA 学完整变换，ExLoRA 学被抑制 token 的局部 adapter 更新。数据 Table8 共1845，1606 train/239 test；两编辑占83.2%，训练集中绝大多数是 creature，两/三/四编辑分布不均，作者数据有合成及 RelationAdapter 衍生来源，非任意真实照片。
- 在线：A,A',B 三图 latent concat + 完整操作短语和用户指定抑制 mask → CSV 对禁用短语 embedding 去投影并反向偏移（方向由64组对比句构造并缓存）→ FLUX.2 Klein 9B + AnaLoRA + token-gated ExLoRA → B'。28步/512²，作者报告单 RTX PRO 6000 WS 每例低于一分钟；未单独测首次 CSV 构造及产品 E2E。
- Table2 固定 AnaLoRA，按 Ret.Acc./Supp./Pres.：无抑制9.07/1.93/9.00；CSV-only 8.81/4.93/9.16；ExLoRA-only 7.95/7.81/9.77；full 8.01/7.85/9.75。主抑制增益来自 ExLoRA，CSV在其上仅+0.04；抑制增强伴随保留编辑准确率下降。
- Appendix C Table5 Qwen3-VL：Text Only Ret.Acc.7.43/Recall .917，Full Transfer+Removal 7.68/.921，Nano Banana 7.36/.885，SIA 8.01/.892。Text-only和先迁移再去除的召回反而较高；作者人评 Table4（20人/8例）SIA fidelity 8.86 vs text 7.00、先全迁移再移除5.78。比较支持特定视觉形式而非简单语义类别；text-only 没有示范图，不是同信息强基线；Nano Banana 具有三图但未统一适配/预算。
## 证据边界
GO-E：选择性视觉迁移的数据与执行机制有工程价值；强简单基线仍是三图 + 完整差异分解 + 仅保留项的明确提示（固定候选/预算），与 ExLoRA-only 比较；另外同训练数据/步数训练普通 adapter 可区分监督收益与门控机制。保留项/抑制项/源图非目标区必须分别评价，不能只看平均分。作者 §6 明确大幅 A/A' 差异、编辑数量和细粒度去伪影、复杂布局仍有限。未证实对 RAW、精确摄影色调、真实恢复、跨相机有效。
## References
- https://arxiv.org/abs/2611.33894 ; https://arxiv.org/html/2611.33894v1
- https://selective-image-analogy.github.io/
- https://arxiv.org/abs/2506.02528 (RelationAdapter, abstract)
- https://arxiv.org/abs/2504.07960 ; https://visualcloze.github.io/ (VisualCloze)
- https://arxiv.org/abs/2602.15727 (LoRWeB, abstract, v2)
- https://arxiv.org/abs/2501.03495 (Textualize Visual Prompt, abstract; independent comparison)
- [主专题](../surveys/selective-visual-analogy-transfer.md)
