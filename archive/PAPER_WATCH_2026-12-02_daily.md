# Paper Watch v3.2｜2026-12-02
## 实际检索覆盖
读取 ARCHIVE_PROTOCOL、PAPER_WATCH_V3、LITERATURE_MAP、LEGACY、registry（items 与 records 两组）、前次12-01回执、现有survey索引和相关正文；跨库检索CameraPaper。四官方分类 cs.CV/eess.IV/cs.LG/cs.AI 均显示12-01公告（分别778/25/860/872条含交叉与替换），进行相关关键词/机制定向筛选，并非每条替换全文核验。新增窗口为12-01公告，相对上轮12-01报告中的11-30公告；较早缺口仍开放，不推进完整成功检索水位。独立开放检索包含4K/UHD、高分辨率图像/视频SR、移动部署、RAW/HDR/ISP、恢复/评价/偏好/Agent等。
作者索引18个姓名查询，自11-19以来：Brown、Shuhang Gu、Chao Dong、Jinjin Gu、Junjun Jiang、Weisi Lin、Radu Timofte、Kai Zhang、Yulun Zhang、Qingsen Yan、Ying Fu、Tianfan Xue、Lei Zhang、Mahmoud Afifi、Wangmeng Zuo、Zhilu Zhang、Sida Peng、Xiaowei Zhou。Lei Zhang/Zhilu Zhang匹配疑似歧义；Kai Zhang需身份复核。仅Tianfan官网本次额外核验；非全部作者主页差分。Tianfan作者索引返回11-19以来无论文，却有AnyStitch arXiv11-27和官网记录，证明该索引有漏召回，不能用检查人数替代覆盖率。
## 新研究（3）
| ID | 主主题 | 裁决 | 发现来源 | 日期/状态 | 依据 |
|---|---|---|---|---|---|
| [2611.41664](../papers/arxiv-2611.41664.md) | T01 | GO-E | 12-01公告/开放检索 | arXiv11-30 v1；此前会议信息存在，ACM全文首发待核 | 全视野真实长焦观测+参考收益mask+像素保真旁路，300MP成本高 |
| [2611.40957](../papers/arxiv-2611.40957.md) | T03 | GO-E | 12-01公告/开放检索 | arXiv11-30 v1 | 图内残差样本+非参数漂移监督，单步无教师训练 |
| [2611.41583](../papers/arxiv-2611.41583.md) | T05 | GO-E | 12-01 eess.IV交叉/开放检索 | arXiv11-30 v1 | 当前Solver学习进展控制合成退化；3seed固定策略/随机消融 |
三篇均读原文选段与关键表；非独立复现。此前公开时间检索未穷尽；华为另有早期同名书目线索，出版身份未闭环，不重复作为将来新增。
## 历史补录、纠错
- [AnyStitch](../papers/arxiv-2611.37898.md)（11-27 arXiv v1；第三方11-09 TOG书目，官方ACM/Crossref受限）。此前用户漏检审计已讨论；本轮backfill，非新增。原文Table3 GT几何13.71→20.72→21.39；不能称首次生成拼接（2025 Tuli及PIS3R）。
- registry 与 canonical card、alphaXiv membership 均证明 Mobile AI 4K NPU 2611.00963 已于11-06覆盖、周报new_alert=true；TailSteer 2611.06741 同日已覆盖且台账称当天Paper Watch已推送。纠正此前推定二者从未发现/未归档；不能由registry证明客户端实际收到。Mobile AI Table1/2 计时输入720×1280→2160×3840 (×3)，与摘要Full HD表述不同；以表为准。原文已核对。TailSteer正式题名以 arXiv v1 为准，registry存在旧标题不一致待/已纠正。
- 4K专题：OP4KSR 2605.13457（05-13，F16 VAE全图）、MagnifiQ 2608.14543（08-14，渐进与线性空间计算）、4KLSDB 2605.24762（05-23，原生4K数据）、FlashVSR+ 2610.17552（10-13，时空注意力及Ry-DMD）。两组registry未匹配ID，已读原始摘要、均历史候选；不能证明曾被排除。优先回填同预算数据/架构/分块/部署证据，不当新通知。旧候选在高效恢复专题下保留积压；独立团队与Tianfan团队分别检查。
## 候选/未完成
- ARC 2611.39683（11-29，Radu Timofte作者索引+arXiv）PROBE待全文：压缩成为恢复Agent动作，需同码率/计算预算的先恢复后编码基线及clean负例；本轮未升级裁决、不收藏。
- DOMINO 2611.39488（11-29）PROBE待全文：物理因果规划与区域执行，需等预算prompt/图谱消融与真实人评。
- HiGLR 2611.33636（11-25）历史线索：高分辨率attention/FFN冗余，不等价4K SR；待审计/全文。
- UniHDR 2611.40149、TrailMix 2611.34839、Every Model Has Its Moment 2611.37728、Single-Photon AF 2611.36144、HDR-Polar1K 2611.35068：尚未完成实质/时间核验；不声称无新增。
- 仍未穷尽所有替换版本、全部作者主页、会议/项目提前公开；不以任务执行时间代替成功覆盖。
## 归档回执
四篇（3 new + 1 backfill）canonical cards及以下survey均写入后读回确认：unaligned-guided-restoration、efficient-generative-restoration、imaging-training-data-synthesis、multi-reference-executable-scene-control；LITERATURE_MAP、surveys/README与registry已读回。alphaXiv 41664/37898→ISP，40957/41583→Restoration，membership回查确认，阅读状态保留。CameraPaper HW-2026-032 已更新 data/papers.csv 与 huawei/PAPER_LIST.md，读回确认；未修改其他任务设置。
