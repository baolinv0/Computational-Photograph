# Beyond the Cover: Motion Alignment Meets Reference-Guided Refinement for Live Photo Enhancement (LiveMoRe)
- ID arxiv-2612.35101 | Wenrui Li, Zitong Hu, Boyun Li, Yeyu Chai, Jiantao Zhou, Xiaopeng Fan; HIT / University of Macau, affiliations per paper.
- v1 dated 2026-12-21; official Dec22 new listing; first covered/check 2026-12-23. No earlier distinct source found, not exhaustive. Official direct fulltext access failed; alphaXiv extracted original v1 sections III–VII, Tables I–V read; not independently reproduced.
- GO-E; T03 primary, T01/T02/T05/X01 secondary; execution/data; Engineering maturity + Boundary refinement.

## 快速回忆
从短视频重选一帧时，同时解决邻帧几何错配、高清封面纹理错配和影调颜色不一致。增量是更多真实多设备夜景/运动数据、局部对应细化和分离亮度/颜色调制，而不是新任务。

## 精读记录
离线 LiveSpectrum-1.6K: 1605 Live Photos, 535三录制同场景组；iPhone16 Pro/17、Xiaomi14、Redmi K70等，428组1284训练、107组321测试。选SIFT与本录制封面匹配最多的视频帧+8邻帧，本录制封面homography对齐为GT，其他录制封面作为Ref避免直接GT泄漏。512×384输入→1024×768输出（竖图反向）。局部运动、视差、遮挡仍可能造成GT错配；并非任意重选瞬间真值。
在线九帧→MTAF粗到细位移+deformable sampling+融合→RTA窗口top3匹配及局部采样offset→HVI双支路（目标条件亮度、空间门控参考颜色）→输出静态帧。无Agent。
Table I同数据重训：LPENet 27.5731→27.9070dB Y-PSNR，ΔE00 4.2471→4.0659，5.06M→4.69M参数。Table IV 单目标+ref27.7169、仅邻帧27.7562、两者27.9070；Table V TSA替换27.7036、无局部参考细化27.8233、普通卷积替代HDPM27.7870。跨数据直接迁移（Live2K iPhone/OPPO训练→LiveSpectrum测试）分别22.5075→22.7287/24.4779→25.1370；不等于设备完全留出。另100组真实任意换帧，原封面ref，无GT；NR指标不能证明事实保真。
## 证据边界
历史 Live2K/LPENet、LiveMoments 为同任务竞争；后者4.27B参数被作者排除，不能称全面胜过。无手机端时延/能耗，非整段视频时序恢复。数据实际下载未验证。行动：固定帧、参考、算力，比较邻帧-only/ref-only/双源，分层运动和夜景，单独测细节泄漏及亮色；无任意时刻GT时需真实同步高质观测或标明缺失。
## References
- https://arxiv.org/abs/2612.35101
- https://www.alphaxiv.org/abs/2612.35101
- https://github.com/huzit123/LiveMoRe (作者报告)
- https://arxiv.org/abs/2604.12286
- https://openreview.net/forum?id=02mgFnnfqG
- [Live专题](https://github.com/baolinv0/CameraPaper/blob/main/trend_analysis/Reframe_3D_Live_Research_2026-09-20.md)
