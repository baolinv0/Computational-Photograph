# Ordinally Referenced Image Editing: ORIE-Bench and the MorEdit Verification-Guided Agent

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

ID arxiv-2612.08699；Xiaohaoyang Lei, Kai Cheng, Haojie Li, Kai Ma, Cunjian Chen（Monash、东南大学、Duke）；v1首传2026-12-05，官方新公告2026-12-08，首次覆盖/核验2026-12-09；更早公开未发现但未穷尽。主T06、次T02/T04/T05；策略/执行/评价/数据；GO-E，Boundary refinement + Bridge；v1原文方法、Tables1–6选段核验，未独立复现。decision_key: source_anchored_ordinal_identity_and_typed_commit_recovery.

## 快速回忆
问题：多同类实例、多指令时，一个视觉合理的编辑可能改错对象。新增的是以原图为不可变对象身份基准，当前画布只承载编辑状态；失败类型决定重做哪个模块。
## 精读记录
离线：ORIE-25K 共25,652 screened source records（MHPv2/COCO），原生标注初始化、VLM排序、SAM2再分割、核验及人类QC；训练解析、定位、区域验证、QA四个专门组件。在线：原图+指令→不可变referent/edit/preservation合同→Qwen3-VL-8B LoRA定位box/point→SAM2.1候选→区域验证→局部编辑、ORB/RANSAC配准及mask feathering→规则和VLM双验收、旧条款不回退→提交或有限ReGround/ReMask/ReEdit，失败保留incumbent。Supervisor只给建议，确定性controller掌握预算和commit。
Table2：Compound All-Goals MorEdit 54.6% vs MIRAGE 38.3%、FLUX.2-dev 38.4%；47 Compound base cases。Table3 Full 54.6%，去Supervisor 50.7、去canonicalization 34.8、去mask verification 29.1、去retry 28.6。Table5 非人50场景100目标，micro Strict 58% vs MIRAGE 56%，差距收窄；FLUX.2 edit completion 70%但Strict 5%。Table6 100双图/5评审、500 ratings，69.8%偏好MorEdit；非独立复现。自动Strict把RR、CP二元及EF/PQ≥7联合。运行QA与离线Gemini judge角色分离，输出有效判断条件化统计，完整排除敏感性/成本待核。
竞争：R-SIE (TACL 2025) 已做区域独立噪声及源对象/背景指标；MIRAGE (2026-04) 已有多实例benchmark及并行区域latent注入。新增不是局部编辑本身，而是source-relative ordinal contract与typed rollback。与AUTOREF外部参考harness、多轮CRIE/TRACE为综合互补，非直接继承。
## 证据边界
不同native模型、专门训练、重试次数和完整成本未匹配；不能将总增益归于judge或Supervisor。强简单基线：同执行器、同mask候选/调用预算，固定原图对象ID+确定性排序+局部合成，比较通用best-of-K及typed recovery。测对象正确、区域外保留、共同成功、回退率、成本；不证明真实皮肤/细边界修图保真。可达性、可发现性、可选择性分别测量。
## References
- https://arxiv.org/abs/2612.08699v1 ; https://arxiv.org/html/2612.08699v1
- https://arxiv.org/html/2604.05180v1 (MIRAGE)
- https://aclanthology.org/2025.tacl-1.54/ (R-SIE)
- [主专题](../surveys/multi-turn-editing-preservation.md)
