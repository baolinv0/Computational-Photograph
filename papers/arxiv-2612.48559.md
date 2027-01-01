# AnyMEF: Unified Multi-Exposure Fusion with a Flexible Generative Model
2027-01-01｜arxiv-2612.48559｜v1 首传 2026-12-30，12-31 官方公告；首次覆盖 2027-01-01。Hanyue Lou, Miao Cao, Yibin Huang, Xiaotao Wang, Lei Lei, Guangnan Ye, Boxin Shi（北大/上海创智学院/小米/复旦）。主 T01（既有观测融合），次 T02/T03/T05/X01；角色 数据/执行/部署；GO-E（协议灵活性及结构保留）；Bridge + Boundary refinement。最早可核验为 arXiv；未穷尽更早公开。
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)
## 快速回忆
多曝光输入帧数、基准时刻、空间覆盖可以变化，用生成式观看图像模型先做外观，再把真实观测的归一化结构旁路注入解码器。不是首次可变帧数融合（FreeMEF已有）；新增任意anchor的训练合同和稀疏输入/细节旁路。输出是增强观看 RGB，不是标定 scene-linear HDR。
## 精读记录
离线：10662 Unsplash-Lite 高质量图像合成多种观测、发光标牌和遮挡；任意帧anchor，随机丢弃参考区域。FLUX.2-klein-4B rank16 LoRA 30k步512 crop；冻结生成器/VAE后训练结构refiner另30k步，GT按通道均值/标准差匹配生成外观。在线：选择anchor→RAFT对齐其余观测并排除遮挡→min-cover参考token+bounding box VAE编码，anchor保留完整→单步Euler→EAGF用最后两层attention权重融合归一化结构图→结构残差注入decoder→增强RGB。不是在线Agent或采集策略。
Table 4 RealHDRV 2-OE TMQI_S：全0.8435，无refiner0.8215、无attention0.8412、无合成标牌0.8344；DeepHDRVideo分别0.7542/0.7180/0.7500/0.7370。注意力权重相对结构旁路本身收益小。N-OE 8帧 min-cover相对dense：tokens 32256→4714；含RAFT总TFLOPs 323.60→126.97，TMQI_S 0.8284→0.8418。Table2 RealHDRV H20-3e 不含对齐：UltraFusion 2-OE 36988ms，AnyMEF 2-OE 1787ms，N-OE min-cover 1658ms；另加RAFT约340ms/2392ms，故N-OE总约4.05s而非1.66s；2-OE约2.13s，更多帧不一定更快。FreeMEF 2-OE 252ms（表中不需额外RAFT），轻量路线仍重要。Table3 UltraFusionPlus 换anchor MUSIQ 70.29→54.82 vs AnyMEF 73.70→73.17；NR指标非同一时刻真实结构证明。
## 证据边界
五个benchmark，仅DeepHDRVideo/RealHDRV有HDR GT，TMQI_S为结构度量、NR美学为感知代理，未验证真实radiance/色度或所有不可见细节。原文承认颜色漂移、全部参考遮挡时模糊、仅FLUX骨干，代码待内部批准；非实时手机。与UltraFusion（固定OE/UE，生成式inpainting）及FreeMEF（可变帧数、递归融合）竞争，非直接技术继承。强骨干及合成数据也是替代解释。最小对照：固定观测与外观目标，比较有无结构旁路及均匀/attention权重，分有真实补充观测与全部遮挡区域、报端到端时延和真实结构差异。主 [HDR地图](../HDR/HDR_Papers_and_IQA.md)，Capture C4/CH2 和数据合成只交叉链接。不改采集控制。
## References
- [arXiv v1 §3–4 Tables 2–5, Appendix A/E](https://arxiv.org/html/2612.48559v1)
- [UltraFusion 原摘要](https://arxiv.org/abs/2501.11515)
- [FreeMEF 原摘要](https://arxiv.org/abs/2606.27905)
