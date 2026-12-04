# CodedHDR: Single-Shot HDR from Coded Frames

ID arxiv-2612.00855 | Peiran Li, Rohit Banerjee, Christopher Metzler, Sotiris Nousias, Adithya Pediredla | Dartmouth, Purdue, UMD | arXiv v1 2026-12-01；本周首归档。T01/T03/T05；传感器采集、物理反演、HDR视频。GO-E / New route + System-boundary evidence。原文全文、关键表和官方代码/数据README已核；未独立复现。

目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [下一步](#下一步) · [references](#references)

## 快速回忆

不是从单张LDR“猜回”过曝细节，而是让同一RAW帧的不同photosite分别长/短曝光，再用冻结扩散先验补空间缺失，同时以噪声、曝光与饱和物理似然强制数据一致。核心价值在“可设计测量＋生成先验”，不是现有4分钟/帧求解器本身。

## 机制

Sony IMX378 SME模式以4×4周期zig-zag在每个2×2 Bayer cell内分配2个长曝光、2个短曝光photosite，曝光比约64。未饱和读数按Poisson-Gaussian逆方差加权；饱和读数作为辐射下界而非精确值或丢弃。线性HDR与tone-mapped 256² ADM先验之间交替64个噪声层，每层13步Adam。视频用相邻帧估计RAFT光流，将长曝光期积分为虚拟帧；短曝光近似瞬时。

## 证据与边界

- SI-HDR 181景合成编码RAW：PSNR-PU 35.25 dB，较最佳单曝光RawHDR高11.0 dB，较最佳编码曝光Dai等高3.1 dB；LPIPS 0.1037。
- 10段Blender HDR视频：26.95 dB，较三帧交替曝光HDRFlow高3.1 dB；去掉运动模型降2.1 dB，TV/DRUNet替代扩散先验再低约1.1 dB。
- 27段真实Sony IMX378 SME RAW视频已发布；仅以无参考指标和厂商CA378 merge作比较，无真实HDR辐射GT。数据集规模小、传感器单一。
- RTX 4090：3870²约4分钟/帧、1920×1056约24秒/帧；单图样例约需23GB显存。不是实时、更不是手机可部署。64层改16层几乎不掉PSNR-PU，但每层仍含数据优化，蒸馏空间明确。
- 相邻帧仍用于视频运动估计，因此“每输出帧一个编码RAW”不等于完全单帧视频方法；光流在遮挡/非匀速运动下是脆弱点。真实数据无GT，扩散是否在双曝光都饱和区域产生幻觉未被强约束。

## 下一步

先在公开代码上复现一个SI-HDR样例及一段真实SME视频；随后只替换求解器为16层/少步蒸馏，保持同一物理likelihood，测PSNR-PU、饱和区事实误差、运动边界与端到端时延。专利检索应围绕SME读出、饱和下界似然与运动期积分的组合，而非宽泛“扩散HDR”。

## References

- https://arxiv.org/abs/2612.00855
- https://github.com/Prsteps/CodedHDR
- https://huggingface.co/datasets/Prsteps/CodedHDR-SME-Video
