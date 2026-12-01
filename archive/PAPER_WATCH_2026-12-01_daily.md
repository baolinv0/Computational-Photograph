# Paper Watch v3.2 — 2026-12-01

## 发现与覆盖
- 四个官方 [cs.CV](https://arxiv.org/list/cs.CV/new)、[eess.IV](https://arxiv.org/list/eess.IV/new)、[cs.AI](https://arxiv.org/list/cs.AI/new)、[cs.LG](https://arxiv.org/list/cs.LG/new) 均实际打开，已显示11-30公告（分别604/34/656/635条含交叉和替换）；此前11-30检查尚停在11-26公告。本轮题名/关键词及摘要选择性检查，非逐条全读；官方公告时间已确认但完整覆盖水位不推进。开放搜索覆盖近期 RAW/ISP/HDR/TM、恢复/SR、IQA/Reward、多参考和Agent；高效训练、PGT及未索引项目、替换版本未穷尽。
- alphaXiv 11位作者重查11-18起：Michael S. Brown、Shuhang Gu、Chao Dong、Jinjin Gu、Junjun Jiang、Weisi Lin、Radu Timofte、Kai Zhang、Yulun Zhang、Qingsen Yan、Ying Fu。返回FAIR、Dual-Stream Event-to-Video、ApexFuse、PrismRestore、VADE、SIR-Agent、RegionAgent等旧项；索引partial，未推进作者主页覆盖水位。
- 新发现：两篇11-26 v1（11-30公告），registry及canonical路径均去重；更早公开未穷尽。
  - [RawMoment](../papers/arxiv-2611.35700.md) GO-E，T05→T03/T01；真实视频运动和合成传感退化分开，RealBlur真实配对与Magic8 Pro无配对的证据边界。 [主survey](../surveys/imaging-training-data-synthesis.md)
  - [R²LR](../papers/arxiv-2611.35658.md) GO-E，T04→T05/T06；标签是否含信息与偏差校准区分，EM为同骨干主要初始收益；普通few-shot负例。 [主survey](../surveys/artifact-grounded-reward-and-verification.md)
- 待核验：SyncShare (2611.37728，11-27 v1) 多扩散轨迹共享，四NR-IQA做相对LR排名；待同计算预算、真实细节保持与最终pool/粒子方法对照，暂不推荐、不收藏。HDR-Polar1K (2611.35068) 偏振RAW/HDR数据、Single-Photon Autofocus (2611.36144) 新传感AF线索，待全文与首次公开核验；此前TrailMix、SIA最早项目日期等缺口继续保留。未把旧锚点当新论文。
- 历史前序查阅原始摘要/项目或新论文引用：Unprocessing、RealBlur、Dawid–Skene 1979、EditReward、SpatialReward、CheckDistill；RSBlur等未完整重读，不升级为全文核验。没有独立复现或修改私人研究方案。

## 实际归档
两张canonical卡、两份survey、总图、survey索引、registry均已写入并逐份精确读回；alphaXiv新加入ISP和IQA各一篇，membership回查确认，保留阅读状态。CameraPaper 的 data/papers.csv 与 honor/PAPER_LIST.md 已写入并读回（原文三位Honor Device作者；非单纯使用荣耀手机），未重算历史数量。其他公司归属非手机厂商不写入品牌表。
## 未完成
完整日列表/替换版本、核心作者独立主页、早期工件时间、代码运行及更强公平对照未完成。所有新增研究均为作者证据、无独立复现。无配置变更。
