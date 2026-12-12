# ReSwap: Do Image Editing Judges Match Changes to the Request?
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.16052；Sihyun Kim, Sanghyun Jo, Kyungsu Kim；earliest_public_verified 2026-12-10 (arXiv v1)，12-11公告；first_covered / checked_on 2026-12-12；selected_sections_checked；更早公开材料未穷尽；非独立复现。
- T04 Q3/H1，连接 T06/H2；评价/审计/训练；GO-E；Counter-evidence + Boundary refinement；decision_key: preservation-request-swap-audit.

## 快速回忆
问题：编辑评价器到底测量未授权变化，还是只测量源图和输出的相似程度？
旧→新：固定指令/候选的人类偏好相关性 → 固定图像对、交换指令的反事实审计。记住：相同像素差异，授权范围改变时，保真评价应该改变。
下一步：固定候选池，建立 A/B/AB 请求与对应输出组合，独立评审授权与目标达成；不直接替换执行器。

## 精读记录
43个合成场景及153张COCO照片，构造两个编辑变化；原图及A/B/AB输出与不同请求交叉，12项控制测试。真实Qwen编辑子集包含76 recolor、79 replace、46 remove。该测试关注未授权变化，不将指令完成度混为保真。
Fig3：VCReward-Bench 1525个人评pair/810源图；纯像素变化对专家排序75.6%却只通过3/12；SpatialReward 68.1%却12/12；PVC-Judge 77.9%但并非全部通过。相同Qwen3-VL-8B直接prompt 4/12，已训reward 6–12/12。
位置审计：源图+请求→VLM定位可编辑区域→区域外像素差异；同8B位置方式10/12。组合方式另从源图+输出自由列举变化，再逐项判断授权，联合区域外变化：12/12、专家排序76.2%、相邻变化量排序92.9%；约2+n次VLM调用，相对位置方案一次。自然同对象额外变化仅2/3控制通过。
Table3：同8B学生使用模型评分标签9/12，位置依据标签12/12。两对Edit-R1公开checkpoint未授权区域像素变化8.6→15.5%、5.9→11.9%，为checkpoint审计，不能单独归因于RL。
历史对照：GEditBench v2/VCReward-Bench/PVC-Judge的源图+目标+候选；现有IQA Map中的EditJudge-Bench与PreserveReward是旧归档线索（本次未逐篇重读）。关系为审计互补而非声称方法继承。

## 证据边界
两个独立变化的受控测试不代表所有编辑。调色/风格的授权可能覆盖全图；必要阴影/反射变化与配准、阈值会影响区域外像素差异。模型指出授权不等于事实真实性或最终候选选优。需要固定候选池、独立人工授权标签及等调用成本测试。

## References
- [原文 v1](https://arxiv.org/html/2612.16052v1)
- [GEditBench v2 / VCReward-Bench](https://arxiv.org/abs/2603.28547)
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
