# Paper Watch v3.2｜2026-12-06
## 新发现 / 通知
无达到本轮可核验新增门槛的项目；不作新论文通知。此结论限于实际检查范围，不等同全网无新增。
## 检索范围
- 12-06重新读取arXiv cs.CV/eess.IV/cs.LG/cs.AI新列表，仍显示Friday 4 December 2026（391/18/368/419条），与12-05日志为同一批。开放关键词查询覆盖ISP/RAW/HDR/恢复/SR/编辑/多参考/Agent/IQA/偏好/效率，返回主要为此前批次或旧工作；非全列表逐篇重新检查。
- alphaXiv作者级查询自11-26以来：Michael S. Brown、Yulun Zhang、Kai Zhang、Lei Zhang、Ying Fu、Hua Huang、Tianfan Xue、Felix Heide、Ramesh Raskar、David Bull、Javier Vazquez-Corral、Wenqi Ren、Xiaochun Cao、Hyung-Sin Kim、Yansong Tang、Jian Zhang、Jinshan Pan、Chao Dong、Jia-Bin Huang、Shuhang Gu。命中已知MIWB、AnyStitch、PhotonJEPA、ScaleSR、RulerEdit等；其他命中为邻域工作。已知作者漏召回及同名错配仍在（Javier误配，Lei/Kai/Ying/Hua/Jian待消歧；Yulun/David/Hyung-Sin/Wenqi漏召回）。不能据索引无返回断言无发表；未推进全局水位。
- AUTOREF相关分支继续作为开放查询的一部分，未核实新公开的合格证据；OpenReview、全部团队主页与全部版本差分尚未全面覆盖。
## 历史补齐（非新）
[PercepT](../papers/arxiv-2612.03111.md)：arXiv HTML不可达，alphaXiv原始全文提取文本v1成功，选段§3–5/Eq1–8/Table1/Fig4/10补核。13分类器等权选择65.95%，比ATS+2.23pp；自然场景前10% blocks 72.29% vs MSP71.12%，batch32评分耗时-82.68%。残差中位数与flat area验证AUROC仅差0.13pp；不能归因于面积统计本身。不是未来动作价值或完整相机系统的证明。保留PROBE与原始首覆；补充材料、跨任务和真实端侧部署待核。
已更新并读回：[Capture C5/CH2](../surveys/task-conditioned-capture-selection.md)、[IQA Q5/H1/H2及属性索引](../surveys/artifact-grounded-reward-and-verification.md)、[总图](../LITERATURE_MAP.md)、registry与canonical。原IQA收藏有既有verified_saved回执，本轮未重加或更改阅读状态。
## 候选/未完成
- DaRo 2612.05783：原文HTML v1首传12-03，属于12-04公告批；沿rollout逐步匹配同噪声目标图分布，以冻结视觉特征energy distance作局部梯度监督。主要实验为T2I而非条件恢复/源图保真，暂留WATCH线索；不能视为新公告或直接证明PGT恢复收益，完整预算/消融未核。
- PhotonJEPA 2612.04983、PLSS-UDA 2612.05207：原始abs/html访问仍失败，pending；不将失败等同无价值。
- DistortBench v2 官方abs确认12-02修订，v1 04-21；完整差分未完成。TailSteer abs失败，IRPO/Undertone-P/AdaPilot其余版本未完成实质差分，不标Update。
- PercepT之外其余前次候选、CloserFace历史事件补记仍待核，未重复通知。无任务设置改变，无私人项目写入。
