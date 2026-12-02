---
topic: "T03"
first_covered: "2026-12-02"
coverage_type: "historical_backfill"
checked_on: "2026-12-02"
notification_eligible: false
coverage_note: "2026-12-02 按用户要求开展4K技术演进历史回填并核验原始材料；不据本次归档推断此前从未发现，不改变首次公开日期。"
publication_status: "public"
id: "arxiv-2610.17552"
title: "FlashVSR+: Efficient Video Super-Resolution via Hybrid Attention and Reward-Yield Distribution Matching"
authors: ["Ruchang Yao","Shi Guo","Junhao Zhuang","Mingde Yao","Xin Cai","Jiahao Zhan","Bin Fu","Xinyuan Chen","Yu Qiao","Tianfan Xue"]
teams: ["Shanghai AI Lab","CUHK","Tsinghua University","CPII under InnoHK"]
secondary_themes: ["X01","T04","T05"]
system_roles: ["执行","训练","评价","部署"]
map_change: ["Engineering maturity","Boundary refinement","Bridge"]
arxiv_v1_date: "2026-10-13"
arxiv_v1_timestamp: "2026-10-13T01:22:50Z"
earliest_public_verified: "2026-10-13"
source_version: "arXiv 2610.17552v1"
current_version_observed: "v1"
decision: "GO-E"
value_type: "消费级显卡空间不切块4K视频恢复及黑盒reward蒸馏"
verification_scope: "已读 v1 方法、§4.1–4.5、图6–7、表3/5、附录B与相关PDF页；核对作者身份及CPU offload条件；未独立运行。"
canonical_path: "papers/arxiv-2610.17552.md"
sources: ["https://arxiv.org/abs/2610.17552","https://arxiv.org/html/2610.17552v1","https://github.com/OpenImagingLab/FlashVSR_Plus","https://www.flashvsr.tech"]
---

# FlashVSR+：混合注意力、黑盒奖励蒸馏与消费级4K视频恢复

> 历史回填；“一步”“空间不切块”和“实时”分别记录，不能互相替代。

## 目录

- [一句命题](#一句命题)
- [机制与系统位置](#机制与系统位置)
- [关键证据与条件](#关键证据与条件)
- [前序、竞争与替代解释](#前序竞争与替代解释)
- [判断与失败边界](#判断与失败边界)
- [系统证据补核](#2026-12-02-系统证据补核)
- [References](#references)

## 一句命题

保留少数全局时空交互，把大多数注意力计算局部化，并用奖励加权教师轨迹改善一步视频恢复。

## 机制与系统位置

作者延续FlashVSR，将大部分DiT模块改为局部时空注意力，同时周期性保留全局层。采用训练适配后的(3,1,25)配置；免训练直接替换过多层会出现格纹和重影，全部局部化也会下降。[1，§3、§4.2]

Ry-DMD用黑盒reward评价教师rollout，以其权重改变分布匹配目标，不需要对reward网络反传。离线链涉及教师、学生初始化、合成监督和奖励；在线仍是一步学生。RTX4090方案另以CPU KV-cache卸载/预取降低GPU峰值，不能只计算DiT算子时间。[1，附录B]

## 关键证据与条件

图6在 **89帧**视频上比较1080p、2K、4K。作者报告单张24GB RTX4090能够空间不切块处理4K，完整墙钟时间为 **Turbo 90秒、Base 177秒**，包括CPU卸载/预取。不能把初代FlashVSR在768×1408下约17FPS的结果移到该4K条件。[1，图6、附录B]

文字监督的表3从同一初始模型出发：OCR得分由基线0.624提高到0.776，同时PSNR23.94→24.86、LPIPS0.246→0.240。结论限定在有标注文字GT的合成数据及该奖励设定，不能视为所有真实文字的盲恢复证明。[1，§4.3]

## 前序、竞争与替代解释

**直接延续**FlashVSR，并使用既有DMD/一步生成框架；SeedVR2构成独立的一步视频恢复竞争路线。将局部/全局注意力视为与高分辨率生成共同机制，属于跨论文综合推断。

最强替代解释是强教师和更好初始化本身提高结果：表5明确显示14B教师及强初始化均有收益。新奖励并非全部收益来源。§4.5还显示DMD训练更久不稳定地变好，因此不能以追加训练预算代替机制判断。

## 判断与失败边界

**GO-E：明确的4K工程成熟度，兼有训练桥接价值。** 新边界是“24GB可运行”不等于实时；空间不切块也不表示没有时间分块、缓存或CPU参与。局部上下文过小的失败在适配后仍存在。作者研究支持此配置下的质量/成本改善，尚未建立跨摄像机、任意长视频和真实不可辨识文字的可靠性。

## 2026-12-02 系统证据补核

1.3B是主干参数，LQ投影、TCDecoder与其他组件不能据此省略；训练teacher/reward不属于默认在线组件。Turbo的30层中25局部、5全局（0/6/12/18/24）。官方实现preset为BF16，不把这一精度自动绑定到所有原文图表点。

89帧“4K”：H200-equivalent GPU时间Turbo30.59秒/26.33GB，Base46.34秒/45GB；4090的CPU offload/prefetch墙钟分别90/177秒，不能跨口径计算倍速。Table2 Realis4K：Turbo32.06dB/LPIPS0.1625，旧FlashVSR30.84/0.1671；VideoLQ MUSIQ旧作49.70、Turbo46.93，非所有指标均优。来源：[v1 Tables1–2、AppendixB](https://arxiv.org/html/2610.17552v1)、[官方代码](https://github.com/OpenImagingLab/FlashVSR_Plus)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为supporting_evidence，不改变首次公开、首次覆盖与既有阅读状态。

## References

1. [原论文 v1：图6–7、表3/5、附录B](https://arxiv.org/html/2610.17552v1)。
2. [身份与首次上传](https://arxiv.org/abs/2610.17552)。
3. [官方代码](https://github.com/OpenImagingLab/FlashVSR_Plus)；[项目页](https://www.flashvsr.tech)。
4. [FlashVSR 前序](https://arxiv.org/abs/2510.12747)；[SeedVR2](https://arxiv.org/abs/2506.05301)。


