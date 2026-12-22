# AutoIR: Auto Research for Image Restoration with LLM Agents
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.30322；Zheyuan Li, Boyun Li, Jinjin Gu, Kemou Li, Chao Dong, Jiantao Zhou；澳门大学/INSAIT/SIAT。
- earliest_public_verified / arxiv_v1_first_submitted: 2026-12-18；Dec21 arXiv 公告；first_covered / checked_on: 2026-12-22；source_version v1。更早公开材料检索未发现，非穷尽。
- 主 T06；次 T03/T05/X01；策略、数据、训练、执行；GO-E（系统/受控实验价值）；New route + Boundary refinement；原文 PDF、Fig2、Tables2–9 和限制核验，未独立复现。
- decision_key: paired_support_closed_loop_degradation_simulator_and_specialist_development

## 快速回忆
不是让 Agent 在线调用更多恢复工具，而是给少量目标域成对样本，让 Agent 离线提出可执行退化假设、合成训练对、训练专用小网络，再用结果修订退化与模型。主要增益来自退化诊断/标定而非架构搜索；不能声称无GT自主科研或开放退化发现。

## 精读记录
输入：每场景5对LQ/HQ support和待处理LQ集合；任务由恢复目标及配对HQ定义。DC 用频谱、残差、JPEG块统计和强度变化提出有序退化链（类型、强度、顺序）；确定性部分以模拟LQ与观测LQ误差检验，随机退化以分布/特征统计核验；先调整参数，再增删/重排算子。RS 从预定义架构部件选择，缺乏证据保留默认Swin；在DIV2K clean上合成配对，L1/AdamW训练。CR 检查support输出、训练曲线和日志，修改DC/RS后重训；最多3轮、按support PSNR保留最佳checkpoint。在线仅部署冻结的小模型，不需要逐图LLM或HQ。24个合成场景（8单/8双/8三退化），20类预定义算子、5级强度；DIV2K val 100张、LSDIR val 250张；另SIDD实噪声。
Table2（作者）：DIV2K/LSDIR PSNR AutoIR 27.63/25.18，X-Restormer 20.98/19.43，AgenticIR 20.25/18.56；SIDD AutoIR 30.59，X-Restormer 31.95，AgenticIR 31.81（SIDD训练†）。SIDD上SSIM/LPIPS也不胜。不同适配信息/训练预算，不能将全部优势归于LLM。512² specialist 0.42M、111 GMAC、98.3ms；单次训练约1.5 RTX A6000 GPU-hours（15k steps），与完整开发成本分账，未报告完整API/token/诊断成本和真机延迟。
Table3 相同support选checkpoint、固定测试：Qwen直接诊断 21.46/19.74；粗DC 23.81/21.85；同工具规则DC 24.27/22.13；LLM DC + 固定Swin 27.16/24.67；加RS 27.20/24.80；加CR 27.63/25.18（DIV2K/LSDIR dB）。架构边际仅0.04/0.13 dB；规则→LLM DC +2.89/+2.54，尚缺等候选评估预算自动拟合。Table4 两轮最新27.63，三轮27.59；最佳保留27.63。Table6 精确链仅13/24（初始12/24）；NED 31.25→24.31%。Table5 三退化21.43 vs 单34.67 dB。Table9 能标记摩尔纹/雨为库外，未恢复这些场景。

## 证据边界
前序（直接引用）AgenticIR 2025 调用现成工具、IKC 2019 以恢复反馈修正核、NAS预定义任务上寻架构、AI Scientist/Agent Laboratory自动实验；AutoRef冻结生成器/推理器改harness属于共同抽象而非继承。新颖性在离线联合退化链及专用模型闭环，不是发明反演或NAS。强替代解释：相同五对+同退化库下，程序化参数/顺序搜索及固定Swin能否达到相同质量；固定搜索/训练预算、等候选、盲留出support和跨真实相机审计。保留简单模型与数据校准优先；不因本论文修改已有私人项目。局部作者证据非共识。代码可用性未确认。
主综合：[CameraPaper AgenticIR](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)。

## References
- https://arxiv.org/abs/2612.30322v1
- https://arxiv.org/pdf/2612.30322v1
- https://arxiv.org/abs/2410.17809 (AgenticIR)
- https://arxiv.org/abs/1904.03377 (IKC)
- https://arxiv.org/abs/2609.35530 (AutoRef)
- https://arxiv.org/abs/2408.06292 (AI Scientist)
