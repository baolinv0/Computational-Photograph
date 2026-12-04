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
## 专项方法记录：配对标定与皮肤纹理 IQA（2026-12-04）
来源：[arXiv v1 §3.3 / Fig.5 / Eq.5–7](https://arxiv.org/html/2612.04102v1)。本次重读正文；非独立复现。

### A. AfarFace 采集与标定
目标：在保留设备输出的情况下，减少配对恢复评价中的色亮差异；不是标定传感器辐射响应或评价设备本身的色彩质量。
1. 高清屏幕显示源人像、定位标记、样本ID和色卡；手机长焦/高倍率数字变焦拍摄。按ID配对，利用marker估计几何变换，统一512×512网格。200源×5手机=1000对。
2. LQ保持不变。用色卡与对齐人像低频信息拟合sRGB仿射 M,b；固定仿射后，拟合逐通道平滑单调五阶曲线 C。HQ_color=C(clip(M HQ_orig+b))。两个阶段色卡MSE与平滑人像MSE等权；曲线阶段先应用曲线再Gaussian smoothing，正则鼓励平滑及接近恒等映射（Eq.5–6）。
3. 用配对低频亮度估计linear RGB平滑曝光场g，限制±0.25 EV并限制高光增益。HQ_cal=Gamma(g * Gamma_inverse(HQ_color))（Eq.7）。
4. 输出：固定LQ、校准HQ、配准与颜色/亮度参数。后者作为工程建议保存，非论文规定的文件格式。
边界：屏幕重拍非真人现场辐射真值；无法完全消除屏幕频谱、摩尔纹、几何和局部ISP差异。若评价AWB/TM/肤色风格，不应通过此标定消除待测属性。复现待确认：具体marker、几何拟合方法、平滑核、曲线约束求解、曝光场估计与高光限制参数。

### B. 皮肤纹理涂抹专项 FR-IQA：RCD
输入：统一尺度、已配准的HQ和待测图，所有候选共享HQ来源的面部皮肤mask。输出区域缺失率而非综合质量分。
1. RGB各通道水平/垂直梯度组成六维梯度场。
2. 在梯度幅值图上以规则64×64网格为marker做watershed。
3. 依据相邻区域合并后的梯度离散程度合并；阈值取该HQ初始相邻区域合并代价第15百分位，并固定用于对应LQ及全部恢复输出。
4. 统计共同皮肤mask内区域数 N_I、N_HQ；RCD=max(0,1-N_I/N_HQ)，越低表示区域数量亏损越小。HQ区域数为零时建议返回无效而非零（工程建议）。
作者Table2：无参考/有参考RCD 2.6219%/4.0389%，LPIPS .1975/.1916；说明RCD与感知重建不等价。
边界：不能证明毛孔真实性；噪声、过锐化、假纹理均可能降低RCD；受尺度、色亮、mask、配准影响；无HQ不能直接使用原定义。具体梯度算子、合并代价公式/顺序、mask生成与边界计数尚未确认，不将示意实现冒充原版。
最小验证建议：同一HQ固定mask与阈值，比较逐级平滑、噪声、过锐化、伪纹理；同时报告RCD、区域数比与保真指标，人工检查皮肤crop。先验证平滑敏感性与假纹理误判，再考虑接入评测。无GT情形可研究区域统计代理，但必须另命名、独立校准。

## References
- https://arxiv.org/html/2612.04102v1
- https://github.com/gobunu/CloserFace
- https://openaccess.thecvf.com/content/CVPR2025/html/Wang_OSDFace_One-Step_Diffusion_Model_for_Face_Restoration_CVPR_2025_paper.html
- https://openaccess.thecvf.com/content/CVPR2023/html/Wang_DR2_Diffusion-Based_Robust_Degradation_Remover_for_Blind_Face_Restoration_CVPR_2023_paper.html
