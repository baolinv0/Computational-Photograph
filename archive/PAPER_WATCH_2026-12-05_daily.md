# Paper Watch v3.2｜2026-12-05
## 新发现（3）
基于2026-12-04官方cs.CV新列表；v1首传与公开公告分开记录，尚未穷尽更早公开材料。原始正文选段/表格已核验，作者报告非独立复现。
| Canonical card | 首传（UTC） | 裁决/主主题 | 变化与主survey |
|---|---|---|---|
| [Multi-Camera MIWB](../papers/arxiv-2612.05766.md) | 12-03 | GO-E T01 | 宽视野/异光谱辅助AWB；[照明专题](../surveys/low-light-raw-awb-illumination.md)，Capture C2/C4/CH1 |
| [4Sight](../papers/arxiv-2612.04715.md) | 12-02 | GO-E T03 | 真实低光几何任务的预增强反例；[选择性恢复](../surveys/selective-task-aware-restoration.md)，IQA Q5 |
| [RulerEdit](../papers/arxiv-2612.06292.md) | 12-03 | PROBE T06 | 相对量化3D控制；[可执行空间控制](../surveys/multi-reference-executable-scene-control.md)，IQA Q3/H1 |
## 判断变更
- 多摄AWB：观测增量可缓解单图信息不足，但宽FOV与异光谱的因果贡献未分离；S25U数据为单光源设备AWB元数据目标，非真实手机空间混合光GT。164K参数不保证多摄端到端成本。
- 4Sight：视觉增强不保证位姿改善，固定RGB条件下plain LoRA的真实ATE .055优于完整 .059；完整模型相对冻结基线改善，不代表所有专用组件均必要。Dark3R RAW输入/逐场景优化不是直接匹配对照。
- RulerEdit：同骨干合成消融显示大部分量化控制收益来自显式空间条件（text→2D），3D再提供增量；GT ruler与Agent ruler分开。Agent仍给定GT ratio及参考尺。测量下限与成功子集偏差需审计。非多参考身份/风格绑定的新证据。
## 检索范围及水位
读取ARCHIVE_PROTOCOL、PAPER_WATCH_V3、LEGACY、LITERATURE_MAP、registry、surveys/README、三个主专题、Capture Map、IQA Map、CameraPaper README与knowledge索引。检查arXiv 12-04官方new列表：cs.CV 391（247主分类）、eess.IV 18（13主分类）、cs.LG 368（114主分类）、cs.AI 419（113主分类）；关键词抽查题名/摘要及相关替换条目，覆盖T01–T06/X01主题线索，非每条全文。另以20名研究者姓名查询alphaXiv自11-26以来（与上轮重叠），Michael S. Brown命中新AWB、Yansong Tang命中RulerEdit、Ramesh Raskar命中PhotonJEPA。Yulun Zhang与David Bull索引遗漏已知新作；Javier Vazquez-Corral错配，Kai Zhang、Ying Fu、Lei Zhang、Hua Huang消歧未完成；作者名单不保证完全覆盖。未逐一核验OpenReview、所有团队主页和替换版本；不推进全局成功检索水位。旧AUTOREF仍作历史锚点，本轮RulerEdit是邻接空间控制而非多参身份绑定更新。
## 历史与候选 backlog（不计新）
- 历史前序：Abdelhamed CVPR21、LSMI ICCV21、ReMIWB ICCV25、Dark3R CVPR26、BoxCtrl/PhyEdit 2026、MAGPIE、AUTOREF均作为不同角色锚点；未逐篇全文重审，不推断独立共识。
- PhotonJEPA 2612.04983：单光子观测直接任务特征，官方列表/作者索引可见；abs/html访问失败，保留待核验。
- Preference-guided Pareto enhancement 2612.06155：已核正文Table IV及§IV-D/E，任务增强多目标与多候选融合，非真实多曝光采集。YOLO11n shared detector ExDark Pareto/Exposure mAP50 .6836/.6816，DarkFace .4726/.4479但Raw .4802；compact两次检测仍未全面胜Raw。RT-DETR-L DarkFace出现正收益，其他域有负例。作为选择性任务恢复竞争路线WATCH，未单独收藏或通知；待与同预算强基线进一步比较。
- PLSS-UDA 2612.05207、DaRo 2612.05783、CAMSR 2612.04965、Sphere Encoders 2612.06311为候选；需核验真实增量、最早公开、强对照。TailSteer、IRPO、DistortBench、Undertone-P、AdaPilot替换版本尚未完成实质差分，不视作新论文。
- PercepT原registry已有12-04条目及IQA收藏，本轮不重复推荐；专题深审回写及历史事件登记仍待核。
## 回执
三篇canonical、三个主survey已读取核验；Capture Map、IQA Map、LITERATURE_MAP、surveys/README、registry均已增量写入并读回一致。alphaXiv三项先查membership，分别ISP/Restoration/Agent新增并回查；未动其他分类或阅读状态。无私人项目内容、无任务设置修改。新发现与候选/历史缺口分别记录，不将访问失败当无新增。
