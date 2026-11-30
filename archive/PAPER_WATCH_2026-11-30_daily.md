# Paper Watch v3.2 — 2026-11-30

## 检索覆盖
- 官方分类 [cs.CV](https://arxiv.org/list/cs.CV/new)、[eess.IV](https://arxiv.org/list/eess.IV/new)、[cs.AI](https://arxiv.org/list/cs.AI/new)、[cs.LG](https://arxiv.org/list/cs.LG/new) 实际读取，仍显示 11-26 公告；recent cs.CV/eess.IV 亦未显示更晚公告。本轮未重新穷尽旧公告全文和所有替换，不推进成功覆盖水位。
- 开放检索覆盖 11-27–30、近期 RAW/ISP/HDR/TM、增强/恢复/SR、IQA/reward/偏好、Pseudo-GT、效率、多参考与 Agent；部分关键词召回，OpenReview、项目页及未索引发布不穷尽。未确认满足新公开且改变决策的研究。
- 11 个核心作者 alphaXiv 索引再次重查 11-18 起：Michael S. Brown、Shuhang Gu、Chao Dong、Jinjin Gu、Junjun Jiang、Weisi Lin、Radu Timofte、Kai Zhang、Yulun Zhang、Qingsen Yan、Ying Fu。Chao Dong 返回 FAIR 2611.26456（11-19）；Junjun Jiang 返回 2611.25453/24915（11-19/18）；Kai Zhang 返回 VADE 2611.30202（11-23，非目标）；其余未返回更晚项。作者索引仍 partial，不推断全组无新作，不推进各自主页水位。
- DocDUR-Net 2611.34860 v1 11-25，已在旧 backlog；原摘要及 HTML 可读，退化估计+共享 backbone，仍待同机制公平对照，不作新增。TrailMix 2611.34839 v1 11-25，训练免调优的 denoising 轨迹 reward 重采样和 SEAM-Bench，原摘要已核验；需检查同等计算、judge 与 Best-of-N/粒子重采样前序及首次公开，按历史候选入待核，不伪装今天的新作。

## 历史补齐（T04，不触发通知）
[Multidimensional Observer Model](../papers/arxiv-2609.38487.md)：解决前三轮 v2 原文不可访问的缺口。alphaXiv 原文文本分别有 v1 2026-09-29、v2 2026-11-25 版本戳；比较 §3–6、主表与附录。v2 Table1–3 核心结果未变；Appendix D Table6 新增 Deep-Ranking（CORnet-S Multi accuracy .814 / n*=96；IT .821 / 96），与 NIGHTS 同向；§6 增加协方差为模型内部噪声、非人类不确定性的解释限制。原论文 10-01 已覆盖，新增证据支持旧结论，不改变决策。GO-E / Supporting evidence，非独立复现；项目页 https://horizon-lab.org/iqa/ 首次上线日期/可执行代码未核定。
- 保留任务条件化评价、独立事实保真；参考三元组感知概率不是无参考画质、指令验收或候选可达性。旧 LPIPS/PieAPP/DreamSim/BT 前序仅由原文对照核验，未逐篇重读全文。
- [评价专题](../surveys/artifact-grounded-reward-and-verification.md)、[总图](../LITERATURE_MAP.md)、[专题索引](../surveys/README.md)、[registry](registry.json) 和原 canonical card 已实际写入且逐份精确读回。保留已有 alphaXiv IQA 收藏记录，未重建收藏或修改阅读状态；本轮未重新核验 membership。

## 未完成
SIA 首次项目公开时间、同信息预算基线、Relation252K/LoRWeB 全文、TORE/X-Matte/RelPRM 及以上候选细节仍待核；Observer Model 的全文版本访问缺口已解决，代码与更早公开材料仍未穷尽。无新增通知，不改变既有研究方案。未写私人项目资料。
