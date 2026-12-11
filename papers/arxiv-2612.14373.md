# StreamST: Real-Time Streaming Space-Time Video Super-Resolution with Diffusion Models

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.14373; Peilin Sun, Guo-Hua Wang, Xiaohao Chen, Qing-Guo Chen, Zhao Xu, Weihua Luo (Nanjing University / Alibaba).
- earliest_public_verified 2026-12-09 (arXiv v1 05:37 UTC); listing 12-10; first_covered / checked_on 2026-12-11; v1 selected_sections_checked; no independent replication.
- T03 / X01, T04; execution/training/deployment; GO-E / Engineering maturity + Boundary refinement; decision_key: streaming-stvsr-separate-reference-memory-and-history.

## 快速回忆
问题：连续视频同时提高空间分辨率与帧率，能否满足实时吞吐并控制等待时间？
旧→新：FlashVSR/SwiftVR因果一步空间恢复，OSDEnhancer一步时空联合 → 一步空间恢复+插帧流水线，近期KV与长期选定I-frame生成参考分离，并联合训练。记住：48FPS是输出吞吐，不等于每帧延迟20ms。
下一步：同硬件同倍率、同质量门槛测实时输入→首帧/P50/P95及场景切换、文字身份漂移，不把生成参考当新增实测证据。

## 精读记录
在线：低清视频/codec I-frame → StrSR一步增强选定参考并编码一次 → Wan2.2-5B block-causal单次空间恢复（t=910；近期5 latent frame KV+滚动参考）→ VAE解码 → RIFE以相邻已恢复帧做插帧；流水并行。Tiny使用轻量VAE。参考替换不是额外真实观测。无Agent。
离线：Tiny encoder匹配冻结Wan encoder；三阶段 latent恢复、像素细化、空间恢复+插帧联合训练；LucidFlux教师和辅助score分支用distribution matching蒸馏到视频模型，推理不调用该教师；另有StrSR在线参考成本。§3/4/Appendix A。
Table1/§4.1–2：2 NVIDIA GPU，480×270→1920×1080、2倍时间插值、721输入帧/25.07s=28.75输入FPS（足以处理24输入/48输出），OSDEnhancer .713输入FPS，SwiftVR+RIFE 6.296。注意质量协议为4×空间及4×插帧，不能与2×计时混作同一质量-速度点。UDM10 PSNR OSDEnhancer25.97、Tiny22.74，LPIPS .2617/.3318；真实VideoLQ无GT，DOVER .5510/.5353。并非质量全面胜出。
Table3 UDM10 CLIPIQA full .5882, w/o IPD .5424, w/o RRM .4417；DOVER .6590/.6246/.4722。Appendix B Table4同I-frame增强、只改变参考保留，MovieLQ CLIPIQA .4635→.5375，DOVER .5822→.6117（NR质量证据）。
Appendix C Table5 模拟24FPS实时到达、2 GPU预热后：Tiny chunk5首帧1407/P50 1183/P95 1637ms；chunk1 788/418/846ms；SwiftVR+RIFE 1448/534/970ms。Table6 chunk5→1 UDM10 PSNR22.74→22.84，LPIPS .3318→.3573、DOVER .6590→.6444。低延迟有感知质量权衡。

## 证据边界
FlashVSR已做一步流式空间SR；OSDEnhancer已做一步时空SR；SwiftVR已验证流式低延迟。这里是空间恢复与插帧、长短记忆和流水协同的工程证据，不称新范式。质量-时延比较倍率不同；仅作者两GPU环境，不推手机NPU、4K、实际直播热稳态。真实VideoLQ NR评价不证明真实纹理，RRM可能传播生成错误或陈旧参考。相同参考预算与场景切换审计仍缺。

## References
- [v1 §3–4/Tables1–6](https://arxiv.org/html/2612.14373v1)
- [FlashVSR](https://arxiv.org/abs/2510.12747), [OSDEnhancer](https://arxiv.org/abs/2601.20308), [SwiftVR](https://arxiv.org/abs/2606.09516)（原摘要核验；竞争/互补，不称直接继承）
- [高分辨率恢复专题](../surveys/high-resolution-restoration-generation-editing.md)
