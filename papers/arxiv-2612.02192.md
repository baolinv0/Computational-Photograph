# Beyond perceptual quality: estimating the fidelity of surgical video restoration from imperfect re-observations

ID arxiv-2612.02192 | Bowen Xiang, Xiao Yu, Mingze Xu, Sunny Gu, Yingxu Hao, Haoran Zhang | arXiv v1 2026-12-01; 12-02 eess.IV announcement; first_covered 2026-12-03; earlier public evidence not exhausted. T04 / T03,T01; evaluation; PROBE / Bridge + Counter-evidence (against naive warped-reference proxy, conditional). Original v1 §§3–7, Tables1–2; not independently replicated.
目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [References](#references)
## 快速回忆
无GT时，邻帧更清晰却错位；不要直接将配准后MSE当真值。用频带能量比估相对传递率，再校正目标帧SURE的交叉项，并结合邻帧相干证据及覆盖率。只能评价可观察的相对清晰度，不是无条件恢复真实场景。
## 机制
候选恢复器S、当前观测、较清晰邻帧→有效cell/频带匹配→去噪能量比得到相对transfer（置信不足置1）→Monte-Carlo SURE（需重跑恢复器一次扰动输入）→频带反卷积校正+相干修正邻帧项→逆方差合成误差/coverage；无有效新证据回退当前帧SURE。目标为较锐利参考可观测频带，非绝对无模糊真值。SURE和re-degradation是经典前序；与LucidNFT的LR锚定学习型评分、配准FR-IQA竞争/互补，非直接继承。可与候选选择器接口组合，但尚未验证。
## 证据与边界
Table1 88个腹腔镜测试视频模拟0.3px/0.6px模糊，J1 fidelity-pair accuracy相对output-aligned (RAFT-warped) LPIPS +.046/+ .116，99% cluster bootstrap CI不跨零；相对OA-MSE +.172/+.193。Table2 exploratory 0.6px target SURE .652→仅反卷积校正 .868→full .870，说明主要收益来自相对传递率而非复杂融合；等权.872。398真实target，warped MSE将Gaussian smoothing判改善57–75%，ACE-D为0；真实无GT不是已证明正确。§7.7确认测试以模拟退化为主，真实覆盖有限，无烟雾模型；等曝光假设10%亮度变化引起0.05–.08偏差，事后归一化非预注册确认；H264为探索分析；额外扰动执行要求可重复调用候选生成器，不能直接用于只拿到输出的闭源API或单帧SR。没有手机/跨相机实测。
最小判别：固定同一批短视频与恢复器输出，生成独立GT测试的平滑/假纹理负例，比较warped FR、NR-IQA、target SURE与仅相对传递校正，记录pairwise accuracy与coverage；不把偏好等同保真。
## References
- https://arxiv.org/html/2612.02192v1
- [LucidNFT](arxiv-2603.05947.md) · [无GT IQA可靠性](../surveys/low-light-iqa-and-gt-validity.md)
