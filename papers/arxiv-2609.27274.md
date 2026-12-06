# High Dynamic Range Video Reconstruction from Single-Exposure Raw Sequences

目录：[快速回忆](#快速回忆) · [输入输出与完整系统](#输入输出与完整系统) · [作者证据与GT边界](#作者证据与gt边界) · [前序、替代解释与关系](#前序替代解释与关系) · [失败边界与行动](#失败边界与行动) · [日期与历史记录](#日期与历史记录) · [References](#references)

- **id**：arxiv-2609.27274
- **authors**：Tao Zhang; Peixian Su; Xingyu Gao; Yunhao Zou; Yu Lu; Zunjie Zhu; Bolun Zheng; Ying Fu; Chenggang Yan
- **publication**：arXiv 2026
- **source URL**：https://arxiv.org/abs/2609.27274
- **earliest_public_verified**：2026-09-23
- **source_version**：v1
- **first_covered**：2026-09-25；保留archive/LEGACY.md的2026-09-25覆盖；本次补canonical正文。
- **checked_on**：2026-12-06（Asia/Shanghai）
- **verification_scope**：selected_sections_checked；重新读取原论文选节与官方材料；作者结果，未独立复现。
- **topic**：主 T01；次 T05 / T03 / T04
- **system_roles**：采集、数据、训练、执行、评价
- **map_change**：Engineering maturity + Boundary refinement
- **decision_key**：hdr-constant-exposure-raw-video-channel-temporal-complementarity
- **verdict**：GO-E；价值以本卡成立条件为限。
- **archive_event**：backfill。历史研究回填，不作为本轮新发布通知；GitHub/alphaXiv实际同步状态由registry记录。

日期说明：论文表II内部标Ours2025，不能用来证明2025已公开；本次可核验原文首传2026-09-23，GitHub更早公开内容仍待查。

## 快速回忆

**一句技术命题**：从恒曝光RAW序列的通道差异和邻帧互补里挑选未饱和、可靠信号，重建当前时刻HDR。

**旧→新**：交替曝光增加强度信息但带来跨曝光对齐；本文保持输入曝光不变，在Bayer通道与时间维度利用已有信号，并建设真实RAW视频监督集。主要价值是RAW系统和数据协议。

**记住**：同曝光不代表无可用互补；但所有帧、所有通道持续裁剪时，算法也没有新增测量。

## 输入输出与完整系统

在线输入为三帧恒曝光Bayer RAW；网络分通道处理、对齐与融合，用中心/邻帧饱和互补mask强调可靠观测，并用相关mask约束训练损失。输出为中心时刻HDR。它没有学习相机曝光动作，不应画成新AE控制器。

离线：IMX989每个时刻顺序采集EV−3…+3共7曝光→经典HDR融合→筛除失配/构建配对→训练通道和时间融合。数据为400个短序列、2455对，每序列5–8帧，10bit、4096×3072。另10个IMX921序列用于跨设备zero-shot审计。数据来源和模型执行成本分开。

## 作者证据与GT边界

本轮读原文§IV–V、图4、TableIV/VII。真实RAW而非仅从8bit RGB反合成，以及另一传感器未重训测试，都是有价值的工程证据；结果仍是作者报告。

GT来自顺序包围曝光及经典融合，不是动态场景同一瞬间的直接辐射真值。输入和目标共享观测，目标可能带光流/筛选/融合偏差。因此指标提高首先证明接近此代理目标，不能自动证明所有动态高光事实正确。

论文TableI把交替曝光输出率概括为1/3，不能推广到所有算法；例如可以在每个输入时间点重建的交替曝光方法。地图统一记录原始采样、输出时间点、邻域观察窗口与端到端延迟，不把方法的输出组织写成物理定律。TableIV的0.25s未完成硬件—分辨率合同核验，本卡不继承该数。

## 前序、替代解释与关系

与多曝光HDR、单图RAW高光恢复、RAW时序去噪是互补/竞争关系，不能只按输入均称“视频HDR”直接打榜。HDRFlow等跨曝光方法的新增曝光证据和本文通道/时间证据不同。

**最强替代解释**：真实RAW数据分布、通道未裁剪信息、三帧输入预算与代理GT构造都可能解释收益；需分别去掉时序、通道分解与mask，同时在同训练/输入协议下比较。论文自身消融是局部证据，不等于跨团队重复验证。

## 失败边界与行动

持续全通道饱和、遮挡、强非刚体运动、RAW黑白电平/噪声差异、跨相机CFA/响应均可改变有效性。短序列测试不能自动证明长视频色亮稳定、实时功耗或手机摄录部署。

**行动**：GO-E，保留真实RAW监督与可靠观测融合机制。最小判别是对同一真实序列分别审计“部分通道/邻帧可观察”与“全部不可观察”的区域，并量化融合GT误差；当前用户方案未被实测，不声称应立即替换。

## 日期与历史记录

[LEGACY](../archive/LEGACY.md)明确2026-09-25已经覆盖RawHDRV；本轮是旧记录补canonical卡，保留first_covered。原文首传2026-09-23；表内“Ours2025”不是2025已公开的证据，更早GitHub内容公开时间待核。此回填不占新增通知名额。

## References

- [arXiv原文v1](https://arxiv.org/abs/2609.27274v1)
- [alphaXiv原论文入口](https://www.alphaxiv.org/abs/2609.27274)
- [既有覆盖记录](../archive/LEGACY.md)
- [HDR总地图](../HDR/HDR_Papers_and_IQA.md)
- [数据分类与GT协议](../HDR/HDR_Data_Taxonomy.md)
