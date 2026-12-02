# AnyStitch: Generative Large Parallax Image Stitching
目录：[快速回忆](#快速回忆) · [机制与前序](#机制与前序) · [证据与边界](#证据与边界) · [系统证据补核](#2026-12-02-系统证据补核) · [References](#references)

ID arxiv-2611.37898；Zixuan Chen, Lingen Li, Junhao Zhuang, Ruikang Li, Tianfan Xue。arXiv v1 2026-11-27，已于用户指定的历史漏检审计中讨论，本次12-02补档；TOG DOI 10.1145/3842587，第三方书目有11-09出版线索，ACM/Crossref访问失败，最早可核验全文暂为11-27，不认定新论文。主 T01，次 T03/T02/T06/X01；执行/数据/训练。GO-E / Bridge + Boundary refinement；选段核验，无独立复现。

## 快速回忆
不是首次生成式拼接：核心增量是把输入原始 patch 的投影坐标而不是已扭曲像素交给生成器，让几何定位与纹理内容分离；大图由空间自回归窗口与历史 token 衔接。

## 机制与前序
在线多参考+目标视角/投影→DA3预测相机位姿/深度→局部深度和中值深度两组 projected RoPE→DiT空间窗口自回归→全景；离线3DGS渲染输入、目标全景与几何→监督训练（包括GT overlap memory模拟）。Agent非必需。2025 Generative Panoramic Image Stitching（arXiv:2507.07133）早已提出多参考生成式拼接；PIS3R（2508.04236 v4）用VGGT点云重投影后扩散补洞；AnyStitch引用两者，差异是几何注入位置及大画布机制，不把引用等同直接继承。另有传统UDIS++/RopStitch与SRStitcher，原文比较。

## 证据与边界
Table1 合成 AnyStitchSyn、DA3估计几何、共同有效非黑区域：SSIM .8061/LPIPS .3200；RopStitch .7487/.5052。Table3 合成GT几何消融：vanilla 13.71 dB，projected inputs 20.72，HPRoPE 21.39；显式几何贡献主要初始提升，HPRoPE相对于图像投影仅+0.67dB，该条件不能外推到估计几何。§5 2K 约5分钟、40GB A800等效GPU、40步；拥挤动态场景仍会复制人/ghosting。合成GT和案例不证明全部真实细节；无手机端证据。强对照同DA3/同窗口/同模型容量下像素投影、单尺度RoPE与双尺度RoPE，按深度误差和动态分层。保留几何控制路线，不替换真实测量型融合。

## 2026-12-02 系统证据补核

主干为FLUX.2 klein9B，rank32 LoRA，DA3辅助几何另计。空间自回归40步、1024窗口/768步幅（25%重叠）。§5的2K约5分钟/40GB和Table4平均3337×1586、1024/768配置7.2分钟是不同测试点；不合并为一个4K速度值。

本次在[高分辨率综述](../surveys/high-resolution-restoration-generation-editing.md)增加几何—空间状态Bridge；主canonical survey仍为多参考场景控制，主主题T01保持。旧Table1估计几何和Table3 GT几何结论继续分开。来源：[v1 §3–5/Table4](https://arxiv.org/html/2611.37898v1)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为supporting_evidence，不改变首次公开、首次覆盖与既有阅读状态。

## References
- https://arxiv.org/html/2611.37898v1
- https://cecret3350.github.io/AnyStitch/
- https://arxiv.org/abs/2507.07133
- https://arxiv.org/abs/2508.04236
- https://doi.org/10.1145/3842587

