# Agentic Verification for Faithful Image Editing
- ID arxiv-2612.32764 | Silong Yong, Yu Duan, Yilin Wang, Mang Tik Chiu, Ayush Shrivastava, Zhixin Shu, Yuqian Zhou, Xu Ma, Ding Liu, Lingzhi Zhang, Eli Shechtman, Sohrab Amirghodsi, Yaqi Xie, Katia Sycara, Xiaohang Zhan.
- arXiv v1 submitted 2026-12-17; official new listing 2026-12-22; first covered/check 2026-12-23. Exact-title search did not establish earlier distinct public material. Selected HTML method/tables/limitations, not replication.
- GO-E; T04 Q3/H1/H2, T06/T05/T02; evaluation, data, training, selection; Bridge + Engineering maturity + Boundary refinement.

## 快速回忆
不是直接要求VLM给候选打总分，而是在看候选前由源图+指令定义可执行验收合同，再用同一合同测量所有候选。工具用于几何、颜色、文字、身份、区域变化；开放语义仍由VLM判断。区分硬性保护和软目标，不能把符合目标与高审美混为一谈。

## 精读记录
在线：源图+指令→固定 verification recipe（检查、区域、工具、权重、门控）→候选→执行工具（SIFT/Canny、Lab、OCR、SAM3、DINO/LPIPS、ArcFace等）及VLM检查→聚合、排序或过滤。候选全失败时排名不等于通过。离线：人工审计1000对（633可接受），同保留437对，直接VLM precision/recall .71/.49、EditReward .75/.52、作者 .84/.58。1.811M候选保留711388（39.3%），实际公开下载待验。Table5 full precision .838、spatial leak 3.6%；无工具 .702/45.8%；固定检查 .817/6.2%，tone leak 61.5% vs full 25.6%；无gate .827、tone leak 41%。说明工具是主要增量，自适应检查有条件收益。
固定嵌套32候选池：PICA preservation工具约+.78–.92dB，gate约+.40–.65dB；通用GEdit/ImgEdit收益有限。人评对随机K16胜率约.52，不支持大幅普遍选择收益。CE-Bench RL 75.21 vs Edit-R1 75.04，consistency72.02 vs70.82；相机旋转误差 .607→.468，平移1.102→1.118，注意VGGT奖励与评价同源。RSI 280留出任务固定预算56.4→61.2，对照59.8；不是普适闭环收益。

## 证据边界与行动
GIE-Bench（2025）grounded QA/mask为历史竞争证据；ReSwap请求反事实与AffectEdit场景保护是互补问题，不是直接继承。工具失效、全局光影编辑过度约束、OCR排版、肖像阈值、执行器不可达仍在。最小实验：固定候选、预算、人类授权真值，比较直接VLM、固定工具、任务合同，分开评价precision/recall、合法全局调整误拒、选择regret及完整成本。不自动替换现有Judge。
## References
- https://arxiv.org/html/2612.32764v1
- [ReSwap](arxiv-2612.16052.md), [AffectEdit](arxiv-2612.28798.md)
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
