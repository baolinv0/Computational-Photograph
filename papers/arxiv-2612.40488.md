# DeCache: Decoupled and Damped Memory Purification for Robust Streaming Video Enhancement

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.40488; Rongpeng Zhu, Weimin Bai, Yixuan Jia, Kai Zhao, He Sun（SJTU/PKU/UMich/Kuaishou Technology）。
- arxiv_v1_first_submitted 2026-12-24 07:33 UTC; earliest_public_verified 2026-12-24（v1 dated preprint，未找到独立更早证据）；12-26 已发现候选，first_covered / checked_on 2026-12-28（首次技术卡）。历史 backfill，非新通知。
- T03 / X01；执行、部署；PROBE / Boundary refinement + Counter-evidence；decision_key: causal_video_memory_separate_write_from_measurement_and_stop_before_fixed_point；v1 selected_sections_checked，未独立复现。

## 快速回忆
问题：损坏帧污染因果缓存，导致后续已恢复正常的输入仍产生错误。
旧→新：FlashVSR同一LR条件用于渲染和写KV → 渲染继续读真实LR，写历史状态使用独立初始恢复轨迹再降采样，Value按比例混合。一次修订优于追求递归自洽的固定点。
记住：伪干净历史不是新测量；收敛不等于更接近真实场景。
行动：保留原始观测，先做污染注入后恢复正常的时序审计，再决定是否支付额外计算成本。

## 精读记录
在线（Sec.3, Algorithm 1–2）：固定FlashVSR权重；先行流计算普通恢复 y0，再4倍下采样成伪干净条件。渲染流每chunk用真实LR和已修订历史生成输出；独立memory forward读取同一历史、用伪干净条件生成候选KV。K择真实或memory；V=(1-lambda)*V_real+lambda*V_mem；固定FIFO容量。单chunk先行实现与离线一次修订相同依赖，非递归至收敛。无需额外训练，无Agent，无在线GT；lambda及K由离线选择，目标是兼顾感知与FR保真。
作者证据（Table1）：TAPE原FlashVSR→DeCache，PSNR 20.24→20.08，MUSIQ 70.91→72.28；BSCV PSNR 23.11→22.59；BSD PSNR 21.63→21.69，MUSIQ 56.97→58.53。真实老影片无配对GT，NR分数不能证实细节真实。BSD有分光同步实拍模糊/清晰对；BSCV GT来自未损坏码流，LR为bicubic。Fig3：重复修订降低FR保真，CLIP-IQA第一轮最佳；Appendix B.3 缩短历史及额外整图恢复作为竞争对照，额外pass可提高部分NR却损伤FR。
成本（Appendix A.3 Table3）：A800-80GB bf16，1 NFE，batch1，6次中位，180输入/173输出；含载入、预处理、推理、解码、回传，不含模型加载/磁盘写/直播输入等待。TAPE 512² incrementally-decoded FlashVSR→DeCache(K_real,lambda=.5): 20.80→9.06 FPS，首chunk 0.91→1.93 s，后续8帧chunk 0.35→0.85 s，峰值allocated 7.43→10.05 GiB。三次backbone forward+两次decoder。恒定历史状态不等于文件测试全链恒定内存。

## 证据边界
- FlashVSR（直接使用的骨干）已有一步因果恢复；BasicVSR/BasicVSR++ 是更早的传播/对齐竞争路线，非直接继承；FlashVSR+ 的局部全局交互与reward训练、Stream-STVSR 的近期KV/长程生成参考分离是互补机制，不证明其已解决缓存污染。
- 方法只适用于具备受管理流式KV和持续LQ conditioning接口的骨干；当前实证单骨干。额外计算、不同数据选择K/lambda、缺少同成本的强适配基线及更广泛跨骨干复现限制结论。收敛定理是给定draft/算子下的自洽性，不是真值恢复定理。未实测移动端。
- 最小判别：固定输入、模型、seed、lookahead和总预算，在局部受控损坏结束后比较原KV、清空/缩短KV、伪干净KV、混合KV；分别记录恢复到正常所需帧数、配对FR、局部文字/身份漂移、NR与首帧/P95耗时。另审计无损坏段误修复。

## References
- [DeCache v1](https://arxiv.org/html/2612.40488v1) Sec.3–4, Tables1/3, Appendix A/B/F 选段。
- [FlashVSR](https://arxiv.org/abs/2510.12747), [FlashVSR+](https://arxiv.org/abs/2610.17552), [BasicVSR](https://arxiv.org/abs/2012.02181), [BasicVSR++](https://arxiv.org/abs/2104.13371), [Stream-STVSR](https://arxiv.org/abs/2612.14373)（原摘要核验，非全文复现）。
