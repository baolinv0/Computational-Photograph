# From Critique to Credit: Grounding VLM Feedback for Image Editing
- Jicai Pan, Yingguo Gao, Bingcan Wang, Jingting Ding, Jinjie Gu (Ant Group). arXiv v1 2026-12-11 08:15 UTC; Dec14 official announcement; first covered/checked 2026-12-15. Earlier public material not exhaustive. Original HTML §§2–4 and tables checked, no independent reproduction.
- T04 H2 primary; Q3/Q2/H1; T06/T03 links; training/reward; PROBE; Boundary refinement + Bridge; decision_key: defect-token-attention-negative-credit-redistribution.
## 快速回忆
用现有VLM的缺陷描述token对源图/候选的attention定位，重新分配负优势到局部缺陷，不需要额外mask标签或定位模型。评价器知道哪里出错不等于知道哪个训练动作造成错误。SpatialReward、SpatialFlow-GRPO、RC-GRPO已有空间评价/区域优势/区域探索；本作是对缺陷读出和负credit的低标注替代。
## 精读记录
离线在线RL（非部署时Agent）：source+instruction+16候选→judge整体分数及缺陷描述→token attention跨两图/多层，3×3异常滤波、top4层、聚合成图D→全局Flow-GRPO plus patch loss。仅A<0时 ΔA=ρ min(A,0)(D-mean(D))/(mean(D)+τ)，零均值校正不改变平均优势。Qwen-Image-Edit-2511与FLUX.2-klein-9B，rank64 LoRA、400步、48指令/批、12 sampling steps/3 SDE。无mask GT；注意力图仅定性，与定位真值的可靠性待审计。
表1 ImgEdit overall Flow-GRPO→C2C FLUX4.01→4.05、Qwen4.37→4.38。表2 GEdit EN FLUX7.858→7.864、Qwen8.339→8.327；CN FLUX7.922→7.895、Qwen8.334→8.300。表3 Qwen固定ρ=0/0.25/0.5/1分别4.37/4.33/4.35/4.28；后40%启用0.5为4.38。Figure2 Gemini-3.1-Pro反序双次比较，5/6设置胜率更高但66.2–76.9%平局；Qwen ImgEdit 15.2% vs12.9%，非人评。Figure3仍有纹理、尺度、构图退化。
## 证据边界
同骨干基线支持小幅局部收益而非全面提升；固定强局部权重退化是反证。尚无密集定位GT、独立人评和与等预算SpatialFlow-GRPO/随机图/显式框的严格控制。attention相关性非因果归因；需分开审计定位、授权、训练收益及成本。部署无需该训练judge，但训练整体开销未核实。最小实验：同候选/分数/预算，比较随机、显式框、attention、人工oracle定位；先测真实位置正确率及非目标保护，再测RL独立任务收益。
## References
- https://arxiv.org/html/2612.18134v1
- https://arxiv.org/abs/2602.07458 (SpatialReward)
- https://arxiv.org/abs/2606.26872 (SpatialFlow-GRPO)
- https://arxiv.org/abs/2604.09386 (RC-GRPO-Editing)
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
