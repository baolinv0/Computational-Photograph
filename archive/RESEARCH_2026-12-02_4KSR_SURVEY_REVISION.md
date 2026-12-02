# 2026-12-02｜4K专题v0.2结构修订与v0.3演进图

目录：[任务与范围](#任务与范围) · [内容变化](#内容变化) · [纠错与原始证据](#纠错与原始证据) · [持久化状态](#持久化状态) · [未完成项](#未完成项) · [v0.3技术演进可视化](#v03技术演进可视化)

## 任务与范围

用户要求图文结合、先当前形态/代表系统/架构/效果/模型规模/运行时间，再检查主要survey组织与分类并完善。沿用[唯一主survey](../surveys/high-resolution-restoration-generation-editing.md)，此前v0.1完整回执见[原调研记录](RESEARCH_2026-12-02_4KSR.md)。本轮非日常Watch扫描，不更新successful_check或任何任务schedule/时区/condition_watch/启用/通知字段。

GitHub为唯一技术正文；未写私人项目、Notion私有ID或未公开实验。所有结果为作者或官方报告，未运行模型。原始材料读取范围按卡片/附录分别记录；没有把未重读历史摘要升级为全文结论。

## 内容变化

- 主survey v0.2：现状→代表系统与同协议质量→典型架构和八维属性→并行历史→跨任务接口→数据评价→完整成本与方案→survey审计。
- 三幅精确技术图：当前版图、四种典型架构、三条并行演进线；SVG源与PNG展示图同内容。图为综合机制示意，不伪称模型效果。
- 两个从属证据附录：[系统配置](../surveys/high-resolution-systems-evidence.md)、[六篇综述审计](../surveys/high-resolution-survey-audit.md)。主技术判断只维护一份，不建立第二主survey。
- 10张既有canonical卡片补核；既有历史索引、T03/X01段落、survey总索引和高效恢复父专题接入。
- 六篇综述为历史backfill；研究对象新增0，新增论文通知0。AnyStitch保留T01主主题与原主survey；DetailScale和其Raw收藏均未重复创建。

## 纠错与原始证据

| 类型 | 旧状态→当前状态 | 证据位置 |
|---|---|---|
| correction | 四/五混合空间路线→四种非互斥典型组合＋八维属性 | 六篇survey分类图、组件/资源表；审计附录 |
| correction | OP4KSR显存直接写GB→原表32.88 G | v1 Table5 |
| supporting evidence | MagnifiQ规模/显存与全链时间口径补齐；人评含/不含平局分母分开 | v1 Appendix C、用户研究 |
| supporting evidence | DreamSR86s只对应1440p去噪；README不等于完整实现 | v1实验与官方固定commit |
| correction | BluePixel整集规模/共同比较子集分开；论文模型与Turbo/INT8 release不混配 | v1表、官方HF模型卡与字节 |
| supporting evidence | Qwen-HD/FLASH主干未知项、双分辨率共享参数与计时条件补齐 | 原文方法/表格 |
| supporting evidence | Mobile AI模型文件与参数分开；AnyStitch两个计时尺寸分开 | 原文设置、§5/Table4 |
| correction | 旧稿将FlashVSR+描述为新增全局层→多数原有全局层局部化、保留少量全局层；VideoLQ名称按原表 | FlashVSR+ v1 §2.2/§3.2/Table2 |
| backfill | 六篇综述用于审计组织，不算新论文；未升级历史锚点阅读范围 | 审计附录逐条记录 |

## 持久化状态

- GitHub内容提交：[6d9b28d](https://github.com/baolinv0/Computational-Photograph/commit/6d9b28d7b2e17b7f1aa5a8a091a870ef04fed8c1)，默认main，基于最新HEAD进行非强制、expected-SHA更新。
- 25个文件实际读回：22个UTF-8文件（含3个SVG）、3个PNG；全部内容与预期逐字/逐base64一致，blob SHA全部匹配。涵盖主survey、两个新附录、历史索引、10张卡、总图/父专题/索引、registry与日志。
- registry保持147个items＋11个records；原始公开/first_covered/主主题/主survey及alphaXiv字段已作前后不变检查。10条支持证据/纠错事件单独登记，无新增研究对象。
- 三幅图已实际渲染检查；跨路线技术与数字由并行原文核验作一致性复核。FLASH单模块归因及FlashVSR+全局层变更方向已收窄/纠正。
- AlphaXiv：本轮无新增ID或缺失目的地需要同步；保留此前成功收藏，不重复添加、不改Reading/Completed。不声称本轮执行收藏写入。
- 本回执、registry成功状态及审计附录目录作为随后的小提交保存，并再次读回；首次内容提交与本回执分离，避免预先声称写入成功。

## 未完成项

没有统一机器/统一输入重跑；数项全系统参数、Qwen-HD/FLASH硬件与峰值显存未披露；SANA1.6B图表速度冲突；BluePixel发布包与论文quality的对应未证；Kandinsky最早正式日期与统一SR质量基准未核；RAW/burst/多摄像头完整历史尚未铺开。保留为对应主题backlog，不包装为已完成或额外通知。


## v0.3技术演进可视化

- 用户要求重点可视化不同技术方案的演进路线。本次为既有证据的组织和图示修订，不是新增研究、实质论文更新或日常扫描。
- 主survey增加两张16:9技术图及阅读导引：四条并行机制演进线；原文支持的直接采用链与待验证跨任务接口。PNG与SVG同内容；原有系统表、架构图和历史时间线保留。
- 四条问题轴为表示与空间计算、跨区域联系、执行成本、细节依据；同一系统可跨轴组合。图中不把SANA与F16路线、SinSR与OSEDiff、高清源图与多视图几何串成直接继承链。
- 所有图示复用v0.2已核验材料；没有升级MultiDiffusion、SeeSR等历史对象的阅读范围，没有产生新数值或运行模型。LDM按最早公开年2021标注。
- registry对象身份、first_covered、核验范围和原有同步状态不变；无需新建论文卡或重复收藏。没有调用alphaXiv或修改任何自动任务设置。
- 并发基线：main `6ff247648bf9eb7ac8f9c4890018925bbc36894f`；主survey blob `b3334ff6544339c59c0794c7022423c42a2aadd1`，本日志原blob `0434ac4b578566d8aeadfdf9f94239969803fb23`。本地修改仅限主survey、此日志及四个新图文件。
- 本次GitHub同步状态：synced。内容提交：[d02ea6a](https://github.com/baolinv0/Computational-Photograph/commit/d02ea6aa5a1ff88999593bf239488f0f97a67143)；默认main采用expected-SHA、非强制更新。
- 六个文件已经实际读回：主survey、日志、两张PNG和两份SVG；UTF-8/base64内容逐一完全一致，六项blob SHA全部匹配。两图已渲染检查，技术关系复核完成。
- 此回执在内容读回之后单独保存，再次读回确认。此前v0.2成功回执保持不变。此轮没有未完成的归档目的地；未解决的研究证据缺口继续沿用上节。
