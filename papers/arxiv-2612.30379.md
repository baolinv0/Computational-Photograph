# FaceRoute: Reweighting Reference Access for Multi-Person Identity Preservation
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.30379；Boyu Deng, Zhiping Luo, Hsinyu Chen；Meitu（alphaXiv作者机构索引及原文）。
- earliest_public_verified / arxiv_v1_first_submitted: 2026-12-18；Dec21 arXiv 公告；first_covered / checked_on: 2026-12-22；v1；未穷尽更早公开材料。
- 主 T06；次 T02/T04；执行/评价审计；GO-E（反证与归因价值）；Counter-evidence + Boundary refinement。原文 HTML §4–10、Tables1/3及配对审计部分核验；未独立复现。
- decision_key: reference_identity_vs_copying_strength_matched_routing_audit

## 快速回忆
强化参考注意力可以改善身份相似度，却会增加复制倾向；复杂路由若未在相同参考相似度下超过简单强度扫描，不能归因于路由结构。跨照片身份、参考外观和身份位置绑定分别评价。

## 精读记录
输入多人物参考与场景prompt，冻结Qwen-Image-Edit-2511及FLUX.2-klein-base-9B；对目标图query到参考VAE key的attention logits加log(alpha)，全参考或人脸检测框内key。无训练，alpha须选择，未解决自动选择/错绑定。离线评估MultiID-Bench P2/P3、MultiHuman-Testbench及留出照片；目标身份由参考/指令定义，GT新照片不参与在线控制。sim_ref是与输入参考的embedding相似度，sim_GT是与同身份未输入照片相似度，CP为作者复制偏好代理（非人评）；另计美学、融合、人数和逐人最差身份。
Table1 P2 194/194处理，Qwen base→W alpha1.5：sim_GT .3892→.4214、sim_ref .5466→.6056、CP .1848→.2289、Aes 5.5301→5.4815；FLUX base→W1.5：.3465→.3766、.4388→.4866、.1044→.1236、5.8342→5.7901。方法内IQR过滤汇总，不等于配对效应。MultiHuman 1125个3–5人场景，FLUX官方Multi-ID 27.9→34.3，人数准确率85.0→84.9%。§8控制：43个比较中37个sim_GT与36个CP处于简单face-local alpha sweep插值范围；按骨干/分组Bonferroni校正后均未显示稳定额外收益。并非43个独立试验；中途路由CP改善第二seed未复现。30/168 fully matched Qwen P2出现逐人冲突；小规模逐人分配不胜共享alpha1.5。
与MultiID-Bench既有跨照片身份/复制审计前序及AutoRef外部harness互补；FaceRoute改变内部注意力权重，不是harness自动优化，也不是新身份表示。最强基线为固定模型、seed、参考和prompt的alpha sweep；匹配sim_ref并报告sim_GT、CP、逐人最差身份和位置绑定。实际部署与完整延迟、人工自然度及小脸阈值未闭环。小P3样本、回顾性插值、有限多seed；未证明等效或排除其他路由。人脸embedding相似度不是物理真实性。

## 证据边界
不能以参考图越像证明真实身份越好；不能把简单参考强度的增量归因于复杂路由。结论是作者在两种冻结骨干和所测机制的局部反证，而非否定多参考路由。在线无GT，跨照片GT只在离线审计。主综合：[多参考控制](../surveys/multi-reference-executable-scene-control.md)，IQA Map Q3/H1交叉。

## References
- https://arxiv.org/abs/2612.30379v1
- https://arxiv.org/html/2612.30379v1
- https://arxiv.org/abs/2609.35530 (AutoRef)
- https://openreview.net/forum?id=xFo13SaHQm (WithAnyone / MultiID-Bench)
