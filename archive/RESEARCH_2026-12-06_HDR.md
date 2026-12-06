# HDR 2024–至今调研、纠错与归档记录

日期：2026-12-06（Asia/Shanghai）｜run_key：hdr-survey-2024-to-2026-12-06

## 任务与完成边界

用户指定总结2024–至今HDR并完成文献地图。本轮是专题调研与历史回填，正常回复用户；不将64项记录当作每日New，不以旧会议、晚上传或同步重试触发新研究通知。没有修改schedule、时区、condition_watch、启用状态或客户端通知。

## 实际覆盖

- 恢复默认分支协议、Paper Watch v3.2、LEGACY、registry、总图、HDR目录、surveys索引及相关canonical正文；读取CameraPaper的README、AGENTS、knowledge索引与HDR物理/局部TM既有正文。
- 四个并行检索组：多帧/交替曝光/MEF；单图与视频ITM/生成表示；采集/RAW/事件/SPAD/相邻3D；TM/任务HDR/IQA/VQA/显示协议。
- 一手来源：arXiv元数据和原文、CVF、ICLR/OpenReview、NeurIPS、IJCAI、作者官方项目与实现、TOG/IEEE/MDPI等原始记录。网页检索、原文相关工作、强基线和独立关键词交叉使用。没有宣称穷尽所有作者主页、期刊和挑战赛。
- 64项结构化记录：52项原文方法/实验/附录/实现选节；12项限原摘要/官方项目。两项2023首传、2024发表的条目作为历史锚点。另保留旧阅读笔记和待核backlog，不把它们纳入52项选节核验。
- 40张新canonical卡；2张旧卡局部纠错/补核；其余16项无卡记录以survey索引或既有专题链接登记，明确E1/E2和record_status。8项已有registry身份保留，新增56个历史对象。

## 路线与判断变化

主正文继续在[HDR/HDR_Papers_and_IQA.md](../HDR/HDR_Papers_and_IQA.md)，扩充A真实观测、B可靠融合、C缺失推断、D目标渲染、E评价。原专题保留技术正文，主图负责横向比较与完整方案。补齐数据/GT、离线/在线/可选Agent分层、帧数/预算、强简单基线、失败边界和成本条件。

- LuckyHDR：观测凸组合与手机实测有工程价值；低分辨率单次merge不能扩大成完整高分辨率手机链实时。
- Real-HDRV/RawHDRV：实采构造不等于连续动态同时刻辐射真值；S2R是动态渲染真值，Lucky主训练是已有HDR图像上的二维采集退化，两者分开。
- UniHDR：错误响应锚定可能更差；曝光/噪声/未知ISP使约束本身也有条件。
- MELD：离线教师外观＋投影伪目标＋在线局部仿射MEF；目标为观看图像，不是辐射GT。
- ColorVideoVDP/HDRQA/TM adaptation/HDR-VLM/HDR-Q：参考、显示、人评问题和用途不同；相关性不等于控制收益。

## 历史与纠错

| 对象 | 可核的旧记录 | 本轮事件 |
|---|---|---|
| UniHDR | archive/PAPER_WATCH_2026-12-02_daily.md候选，尚未完成日期/实质核验 | 补审、canonical和地图归位；first_covered12-02 |
| ApexHDR | Recent_Papers_2026-12-04.md watchlist | 补原文与地图；first_covered12-04 |
| CodedHDR | 12-04卡片、registry、地图与HDR收藏 | 补横向关系，不称漏检、不重复收藏；首传12-01/公开listing12-02分开 |
| MELD | 两库名称/ID搜索与registry未见更早覆盖 | 本轮首次可核覆盖；指定调研backfill，不伪造历史通知 |
| RawHDRV | LEGACY 2026-09-25 | 旧记录转canonical |
| task-oriented TM | LEGACY2026-09-03、NeurIPS2025 | 保留晚上传纠错，arXiv2026不当新研究 |
| LumiVid | 旧v1 LogC3；v2为2026-10-07 | 主要方法/表示变化已核，历史material_update；全量实验diff待核 |
| Dark Matters | 旧卡指标笼统为Delta-E；LogC3比较 | 纠正为主表Delta-C_TC_P，不外推胜过当前LumiVidv2 |

“未被通知”包括候选跟进与地图接入缺口，不等于全部未被检索命中。对没有完整运行日志的日期不倒推扫描成功；本轮不修改上次成功全领域检查水位，也不声称完成T01–T06的非HDR日常广扫描。

## 持久化与回执

- Computational-Photograph：主图、40卡、2旧卡、数据taxonomy、相关surveys、总图、入口与registry；状态verified_written_and_readback（60个文件逐项内容与blob SHA匹配）。
- CameraPaper：原局部TM五范式插入FastGaMer/DPRNet/MELD的证据位置，knowledge与当日日志联动；不改品牌论文统计，状态verified_written_and_readback（4个文件逐项内容与blob SHA匹配）。
- alphaXiv：先查membership再保存，35个缺失收藏已实际添加并逐ID回查；HDR31、IQA3、ISP1。HDRAgent、FreeMEF、CodedHDR已有membership并保留；没有修改Reading/Completed或已有分类；未写长笔记。
- 没有可核arXiv别名的官方/DOI条目为pending_verified_arxiv_alias，不猜ID；历史上下文锚点不因本轮重复添加收藏。

## 未完成项

精确最早日及匿名稿身份（FastGaMer等）；GMNet/HDRMovieformer全文访问与部分E1候选；ReITMv1-v2、ExposureInterpolationv1-v4和LumiVid全部实验差分；跨相机、全链能耗与独立复现。完整backlog位于主图，缺口不包装成已核结果。技术正文只含公开材料，未读取或披露私人项目状态。

### 实际GitHub回执

- Computational-Photograph内容提交：[cb45767](https://github.com/baolinv0/Computational-Photograph/commit/cb457675522a2ee978c5cafa7a52d3c068ea41ff)；60个变更文件已通过默认分支逐项fetch读回，内容和SHA匹配。
- CameraPaper内容提交：[e8a2b40](https://github.com/baolinv0/CameraPaper/commit/e8a2b40d6a2984150db30d7c9ede22509574a0be)；4个变更文件已逐项读回，内容和SHA匹配。
- 两库均基于读取的当前head构造commit，并以expected_sha更新main，force=false；未覆盖并发变更。
- 本回执只更新同步状态，技术结论与首次公开/覆盖日期不因同步改变。非arXiv别名、E1全文和完整版本差分仍按上文pending。
