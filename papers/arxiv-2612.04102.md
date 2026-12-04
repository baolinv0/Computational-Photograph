# Closer from Afar: Tackling Texture Smearing in Realistic Portrait Restoration
ID arxiv-2612.04102 | Jue Gong, Zihan Zhou, Kaidi Chen, Jingkai Wang, Zheng Chen, Yulun Zhang (SJTU)
earliest_public_verified 2026-12-03 (official public announcement; arXiv v1 submitted 2026-12-02; earlier disclosure not exhaustive); first_covered 2026-12-04; checked_on 2026-12-04; source_version v1; selected_sections_checked; no independent replication.
T05 main, T03/T04/T01 links | data/training/executor/evaluation | Boundary refinement + Engineering maturity | GO-E | decision_key restoration-as-degradation
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)
## 快速回忆
真实手机长焦输入往往已被ISP/计算摄影处理，纹理涂抹并非原始光学模糊+噪声即可模拟。把已有恢复器纳入训练退化算子，而不是只换生成模型。主价值是退化合同与跨手机配对测试，不是一步扩散首创。
## 精读记录
§3.1 HQ→下采样/噪声/模糊→均匀抽Real-ESRGAN/SCUNet/LIR/SwinIR→30%二次退化→LQ；HQ仍是原图。§3.2 SD2.1 latent一步UNet，冻结VAE/VQ encoder，连续VQ全局与局部提示；第二阶段冻结第一阶段，仅训练额外同身份参考attention。MSE+DISTS+edge DISTS+adversarial。§4.1 512px、2 A6000、batch2、120k+50k iterations；非手机实测。
AfarFace §3.3/4.1：200源人像×5手机＝1000配对，拍摄显示器而非真实3D人脸；marker几何对齐，色卡+低频匹配拟合affine和单调曲线，HQ局部曝光限制±0.25EV。另230真实图无配对。RCD为皮肤区域分割区域数量亏损，不是纹理真值。
Table3 同global/local条件：无restore合成 LPIPS .2493、DISTS .1866、ArcFace角28.6155；加restore .1975/.1417/25.6402；固定restore合成，无两提示 .1976/.1422/26.1310。数据是主收益，提示小增量。Table2 无ref/有ref RCD 2.6219%/4.0389%，DISTS .1417/.1349，LPIPS .1975/.1916，表明参考并非所有指标都改善。
## 证据边界
OSDFace（CVPR2025，有作者重叠且明确复用VQ encoder）已实现一步视觉提示；DR2(CVPR2023)已关注训练退化与真实输入失配，机制竞争而非直接继承。新贡献是显式加入已有恢复算子、配对测试。显示器重拍不覆盖真实人物运动/深度/光照及显示频谱干扰，GT色调拟合非辐射真值。RCD可被伪纹理影响，ArcFace平均角不能排除个体身份错误；需真实同人和错参考压力测试。最小实验同HQ/网络/预算，固定前端退化，仅切换restore算子，独立真实长焦配对与非配对分别测，另查错参考身份。无Agent/真机执行器部署证据。
## References
- https://arxiv.org/html/2612.04102v1
- https://github.com/gobunu/CloserFace
- https://openaccess.thecvf.com/content/CVPR2025/html/Wang_OSDFace_One-Step_Diffusion_Model_for_Face_Restoration_CVPR_2025_paper.html
- https://openaccess.thecvf.com/content/CVPR2023/html/Wang_DR2_Diffusion-Based_Robust_Degradation_Remover_for_Blind_Face_Restoration_CVPR_2023_paper.html
