# 高分辨率恢复、生成与编辑：文献证据索引

更新：2026-12-02；历史回填。主判断、方案和路线比较只维护在[canonical survey](high-resolution-restoration-generation-editing.md)。本页是其可搜索历史参考附录，不是独立综述或新论文推荐。v0.2的详细配置/性能统一见[系统证据](high-resolution-systems-evidence.md)，六篇综述的原文分类核验统一见[审计附录](high-resolution-survey-audit.md)。

目录：[核验口径](#核验口径) · [SR历史索引](#sr历史索引) · [已核验继承关系](#已核验继承关系) · [生成与编辑索引](#生成与编辑索引) · [近期SR卡片](#近期sr卡片)

## 核验口径


- **A：原文选段核验。** 通过 alphaXiv 返回的原始 PDF 页段阅读方法、实验设置或理论定义；没有把摘要级材料升级为整篇全文审查。本表共有 19 篇 A 级原文选段记录。
- **C：官方实现核验。** 阅读作者官方 README/实现说明；这证明作者公布了相应功能或计时条件，不等于本轮独立运行。SwinIR 为 C，InvSR/AdcSR 同时有 A/C。
- **B：摘要级核验。** DiffBIR、SeeSR 本轮只核实身份与摘要机制。不能由本表推出它们的消融、完整成本或 4K 性能结论。
- 日期列默认是已核验的 **arXiv v1**。若会议材料更早，另行注明；未核实的作者项目首次上线时间不以 v1 代替。早期论文的日级最早公开材料未完全追溯，不称绝对最早日期。
- alphaXiv 返回的是当次可用 PDF 页段，没有统一固定为 v1。下文未锁定版本号的条目一律注明“当次 PDF，版本号未锁定”；其方法核验范围与已核验的 v1 日期分开记录。版本清单只在确实读到元数据时填写，不借助论文接受年份推测当前版本。
- “4K 输出可运行”“高分辨率源数据”“512² patch 训练”“原生 4K 全图建模”和“4K 端到端计时”是不同证据。未发现后两种证据时不填成已有。
- 下列阶段关系为分析者综合，直接继承单列作者已明确的关系；所有实验结果属于作者报告。

A/B/C 表示读取方式，不替代统一证据级别；原文选段或官方代码说明检查可支持 E2，单纯摘要陈述为 E1；本页没有 E4 独立复现。

## SR历史索引


### H01 — SRCNN

- **会议标题：** Learning a Deep Convolutional Network for Image Super-Resolution。
- **已核验扩展版标题：** Image Super-Resolution Using Deep Convolutional Networks。
- **作者：** Chao Dong、Chen Change Loy、Kaiming He、Xiaoou Tang。
- **身份/时间：** ECCV 2014 会议版早于扩展版 arXiv；扩展版 `1501.00092`，v1 2014-12-31。ECCV 首次上线日未锁定，不把 arXiv 首传当作 SRCNN 首次公开日。
- **版本与证据：** A；读取 `1501.00092` 当次 PDF §3、pp.3–4，版本号未锁定。ECCV 官方 PDF 链接存在但本轮直接下载受长度限制，未将扩展版阅读冒充会议版逐页阅读。
- **去术语机制：** 先 bicubic 放至目标尺寸，再联合学习局部表示、非线性映射和重建的三层卷积。
- **尺寸/计算边界：** 主体特征在已放大的网格计算；本轮未核到专门 4K 时延/整图训练证据。
- **关系：** 原文将稀疏编码式 SR 分阶段操作与卷积网络作明确对应；这不是后续 4K 方法的直接继承证据。
- **原始来源：** https://arxiv.org/abs/1501.00092 ；https://people.csail.mit.edu/kaiming/publications/eccv14srcnn.pdf ；https://mmlab.ie.cuhk.edu.hk/projects/SRCNN.html

### H02 — ESPCN

- **标题：** Real-Time Single Image and Video Super-Resolution Using an Efficient Sub-Pixel Convolutional Neural Network。
- **作者：** Wenzhe Shi、Jose Caballero、Ferenc Huszár 等。
- **身份/时间：** `1609.05158`，v1 2016-09-16、v2 2016-09-23；CVPR 2016 会议材料更早，会议时间 2016-06-27 至 06-30。
- **版本与证据：** A；当次 PDF pp.1、3–4、7，方法与计时设置；读取版本号未锁定。
- **机制：** 在 LR 网格提取特征，最后产生 `C×r²` 通道，并周期重排成 `rH×rW×C`。避免先放大再运行全部卷积。
- **尺寸/计算：** 原文计时包括输出 1920×1080、K2 GPU；不能将其 1080p 实时结论扩展成 4K。训练使用 ImageNet 图源、Y 通道、按倍率分别训练。
- **关系：** SRGAN 方法部分明确引用并采用 Shi 等的亚像素上采样，属于可核实组件继承。
- **原始来源：** https://arxiv.org/abs/1609.05158 ；https://arxiv.org/pdf/1609.05158

### H03 — EDSR / DIV2K

- **标题：** Enhanced Deep Residual Networks for Single Image Super-Resolution。
- **作者：** Bee Lim、Sanghyun Son、Heewon Kim、Seungjun Nah、Kyoung Mu Lee。
- **身份/时间：** `1707.02921`，v1 2017-07-10；CVPRW 2017 会议版更早，日级公开时间未锁定。
- **版本与证据：** A；当次 PDF pp.1–5，§3 架构和训练设置；读取版本号未锁定。
- **机制：** 直接以 SRResNet 为基础去除 BN，扩大网络宽深，用残差缩放稳定训练；主体 LR 运算，末端上采样；L1 训练。
- **数据/尺寸：** DIV2K 为 800 train/100 validation/100 test 高质量图；EDSR 训练为 48×48 LR patch、×2/3/4。不是整张 2K 或 4K 训练证据。
- **关系：** SRResNet→EDSR 为原文明确继承；DIV2K 数据价值与架构改动分别记账。
- **原始来源：** https://arxiv.org/abs/1707.02921 ；https://data.vision.ee.ethz.ch/cvl/DIV2K/

### H04 — SRGAN

- **标题：** Photo-Realistic Single Image Super-Resolution Using a Generative Adversarial Network。
- **作者：** Christian Ledig、Lucas Theis、Ferenc Huszár 等。
- **身份/时间：** `1609.04802`，v1 2016-09-15；元数据可见 v5 2017-05-25；CVPR 2017。
- **版本与证据：** A；当次 PDF pp.4–5 方法、目标函数；读取版本号未锁定，不假定为 v1。
- **机制：** 残差生成器以 VGG 特征内容损失和对抗损失共同优化，目标由像素误差扩展到自然图像分布。
- **尺寸/边界：** 主要研究 ×4；作者 MOS 是作者组织的人评，不是独立复现。4K 测量条件本轮未知。
- **关系：** 显式采用 ESPCN 的亚像素上采样；ESRGAN 明确以其为改进对象。
- **原始来源：** https://arxiv.org/abs/1609.04802 ；https://arxiv.org/pdf/1609.04802

### H05 — ESRGAN

- **标题：** ESRGAN: Enhanced Super-Resolution Generative Adversarial Networks。
- **作者：** Xintao Wang、Ke Yu、Shixiang Wu 等。
- **身份/时间：** `1809.00219`，v1 2018-09-01、v2 2018-09-17；ECCVW 2018。
- **版本与证据：** A；当次 PDF pp.4–5 的相关工作与方法开头；网络插值、相对判别器和激活前损失亦由原文摘要/结构确认；读取版本号未锁定。
- **机制：** SRGAN 骨架中去 BN，以 RRDB 替换基本块，改用相对判别器和激活前 VGG 特征；可通过网络权重插值调节质量与 PSNR。
- **尺寸/边界：** 主要 ×4 SR；本轮不填未核实的 4K 时延。
- **关系：** SRGAN→ESRGAN 为直接继承；去 BN/残差缩放与 EDSR 等工作联系有作者引用。
- **原始来源：** https://arxiv.org/abs/1809.00219 ；https://arxiv.org/pdf/1809.00219

### H06 — Perception–Distortion

- **标题：** The Perception-Distortion Tradeoff。
- **作者：** Yochai Blau、Tomer Michaeli。
- **身份/时间：** `1711.06077`，v1 2017-11-16；CVPR 2018。
- **版本与证据：** A；当次 PDF §2–4、pp.2–3、5，读到定义3、定理2及条件；读取版本号未锁定。
- **技术命题：** 给定不可逆退化与失真约束，输出分布接近自然图像分布的程度存在可达边界；若分布距离对第二参数凸，边界非增且凸。
- **边界：** “感知”在该理论中指分布自然性，不是逐实例保真。不能解释成两个次优算法不可能同时改善 PSNR 与感知指标。
- **关系：** 为 GAN/生成式恢复评估提供理论视角，不能据时间先后说它直接导致后续所有生成方法。
- **原始来源：** https://arxiv.org/abs/1711.06077 ；https://openaccess.thecvf.com/content_cvpr_2018/html/Blau_The_Perception-Distortion_Tradeoff_CVPR_2018_paper.html

### H07 — RealSR

- **标题：** Toward Real-World Single Image Super-Resolution: A New Benchmark and A New Model。
- **作者：** Jianrui Cai、Hui Zeng、Hongwei Yong、Zisheng Cao、Lei Zhang。
- **身份/时间：** `1904.00523`，v1 2019-04-01；ICCV 2019。
- **版本与证据：** A；当次 PDF pp.3–4 真实数据形成、相机和薄透镜设置；读取版本号未锁定。
- **机制：** 固定场景与拍摄位置，调 DSLR 焦距采集内容对应、空间细节不同的图像，再进行配准。LP-KPN 用金字塔中的像素级核处理空间变化退化。
- **条件：** Canon 5D3、Nikon D810；静态场景，原文薄透镜推导处物距超过3米、最大焦距105mm。未将其扩展为任意相机/运动场景严格配对方案；本轮未核实完整像素尺寸表。
- **关系：** 真实采集与 BSRGAN/Real-ESRGAN 合成退化为互补/竞争路线；非单纯前者被后者替代。
- **原始来源：** https://arxiv.org/abs/1904.00523 ；https://openaccess.thecvf.com/content_ICCV_2019/papers/Cai_Toward_Real-World_Single_Image_Super-Resolution_A_New_Benchmark_and_a_ICCV_2019_paper.pdf

### H08 — BSRGAN

- **标题：** Designing a Practical Degradation Model for Deep Blind Image Super-Resolution。
- **作者：** Kai Zhang、Jingyun Liang、Luc Van Gool、Radu Timofte。
- **身份/时间：** `2103.14006`，v1 2021-03-25、v2 2021-09-30；ICCV 2021。
- **版本与证据：** A；当次 PDF pp.3–5，退化与 ISP 噪声方法；读取版本号未锁定。
- **机制：** 模糊、下采样、噪声随机排序；噪声包括 Gaussian/JPEG/经 ISP 处理的传感器噪声。后者由 RGB 反向 ISP→模拟 RAW 噪声→正向 ISP 得到。
- **条件：** 重点倍率 ×2/4；反向/正向 ISP 池包含 Canon 和华为设备参数。合成过程不保证覆盖所有真实图像；4K 计时未知。
- **关系：** 与 Real-ESRGAN 有共同退化建模抽象；不能仅依发表时间声称后者直接继承全部设计。
- **原始来源：** https://arxiv.org/abs/2103.14006 ；https://github.com/cszn/BSRGAN ；https://openaccess.thecvf.com/content/ICCV2021/papers/Zhang_Designing_a_Practical_Degradation_Model_for_Deep_Blind_Image_Super-Resolution_ICCV_2021_paper.pdf

### H09 — Real-ESRGAN

- **标题：** Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data。
- **作者：** Xintao Wang、Liangbin Xie、Chao Dong、Ying Shan。
- **身份/时间：** `2107.10833`，v1 2021-07-22、v2 2021-08-17；ICCVW 2021。
- **版本与证据：** A；当次 PDF pp.3–6、8，退化、训练、消融与失败；读取版本号未锁定。
- **机制：** 重复执行退化链（采用二阶流程），用 sinc 模拟振铃/过冲，配合 ESRGAN 生成器与带 spectral normalization 的 U-Net 判别器。“高阶”不指高阶导数模型。
- **条件：** 256×256 HR 训练块；DIV2K/Flickr2K/OST；先 L1 训练 RealESRNet，再 GAN 微调。原文承认线条扭曲、GAN 伪影、未知退化可能被放大。
- **关系：** ESRGAN→Real-ESRGAN 是明确模型继承；数据形成与判别器是独立贡献。
- **原始来源：** https://arxiv.org/abs/2107.10833 ；https://arxiv.org/pdf/2107.10833

### H10 — SwinIR

- **标题：** SwinIR: Image Restoration Using Swin Transformer。
- **作者：** Jingyun Liang、Jiezhang Cao、Guolei Sun、Kai Zhang、Luc Van Gool、Radu Timofte。
- **身份/时间：** `2108.10257`，v1 2021-08-23；ICCVW 2021。
- **版本与证据：** C；2026-12-02 读取官方 README，未固定 git commit；另核验 arXiv 元数据。本轮未逐段读取论文方法，不升级为 A。
- **机制：** 浅层卷积→残差 Swin Transformer 块→重建，使用移位窗口。
- **条件：** 官方列 48/64 LR 训练块、窗口8，并给真实 SR 的 `--tile 400` 内存选项。官方比较中，256×256 LR、×4、RTX2080Ti 下，RCAN为15.6M/850.6G/0.180s，SwinIR为11.9M/788.6G/0.539s；这里只支持“参数/FLOPs不能替代实际时延”，不是同质量全场景胜负。
- **关系：** 直接使用 Swin Transformer；更广的 CNN→Transformer 叙事为综合阶段归纳。
- **原始来源：** https://arxiv.org/abs/2108.10257 ；https://github.com/JingyunLiang/SwinIR

### H11 — HAT

- **标题：** Activating More Pixels in Image Super-Resolution Transformer。
- **作者：** Xiangyu Chen、Xintao Wang、Jiantao Zhou、Yu Qiao、Chao Dong。
- **身份/时间：** `2205.04437`，v1 2022-05-09；元数据可见v3 2023-03-19；CVPR2023。
- **版本与证据：** A；当次 PDF pp.3–6，信息利用分析、注意力结构、预训练与消融；读取版本号未锁定。
- **机制：** 通道注意力提供全局统计，窗口自注意力结合重叠跨注意力扩大有效信息范围；同任务 ImageNet 预训练后微调。
- **条件：** 默认窗口16；DF2K训练，作者发现仅DIV2K更容易过拟合；Set5/14/BSD100/Urban100/Manga109等评估。更大窗口/模型/数据与模块改动都贡献收益；没有本轮可用的4K端到端证据。
- **关系：** 明确分析并以 SwinIR 比较/改造窗口设置；不是任意全局attention方案。
- **原始来源：** https://arxiv.org/abs/2205.04437 ；https://openaccess.thecvf.com/content/CVPR2023/html/Chen_Activating_More_Pixels_in_Image_Super-Resolution_Transformer_CVPR_2023_paper.html

### H12 — SR3

- **标题：** Image Super-Resolution via Iterative Refinement。
- **作者：** Chitwan Saharia、Jonathan Ho、William Chan 等。
- **身份/时间：** `2104.07636`，v1 2021-04-15、v2 2021-06-30。
- **版本与证据：** A；当次 PDF pp.4–5，条件注入、采样与实验任务；读取版本号未锁定。
- **机制：** 目标尺寸的带噪图与上采样 LR 条件拼接，U-Net 执行条件像素扩散；可以用 SR 组成生成级联。
- **尺寸/成本：** 自然图64×64→256×256；人脸16→128与64→512；级联人脸生成1024×1024。原文训练噪声时间尺度与推理采样数不同，不能混报。上述不是原生4K证据。
- **关系：** SR 与级联生成的连接是作者直接演示；不是后来分析者才建立的类比。
- **原始来源：** https://arxiv.org/abs/2104.07636 ；https://iterative-refinement.github.io/

### H13 — LDM

- **标题：** High-Resolution Image Synthesis with Latent Diffusion Models。
- **作者：** Robin Rombach、Andreas Blattmann、Dominik Lorenz、Patrick Esser、Björn Ommer。
- **身份/时间：** `2112.10752`，v1 2021-12-20、v2 2022-04-13；CVPR2022。
- **版本与证据：** A；当次 PDF pp.3–4、6–7，压缩表示、条件机制、分辨率外推；读取版本号未锁定。
- **机制：** 将感知压缩与生成建模分离，在自编码器 latent 上扩散，用拼接/交叉注意力输入条件。
- **尺寸/边界：** §4.3.2 说明256²训练的空间条件任务可卷积外推至512²–1024²；512×1024图例。压缩过强会限制细节质量；标题 High-Resolution 不能解读成4K原生实测。
- **关系：** 后续 Stable Diffusion 恢复路线借用其潜空间生成基础。具体后续方法逐一按作者使用模型核实。
- **原始来源：** https://arxiv.org/abs/2112.10752 ；https://arxiv.org/pdf/2112.10752

### H14 — StableSR

- **标题：** Exploiting Diffusion Prior for Real-World Image Super-Resolution。
- **作者：** Jianyi Wang、Zongsheng Yue、Shangchen Zhou、Kelvin C. K. Chan、Chen Change Loy。
- **身份/时间：** `2305.07015`，v1 2023-05-11；IJCV2024。
- **版本与证据：** A；alphaXiv当次返回包含期刊扩展内容的PDF，读pp.3–4的机制；具体版本号未锁定。不能把期刊扩展中所有细节自动回溯为v1首发。
- **机制：** 冻结SD、时间感知编码器/SFT调节；可控特征融合在解码时调节保真与生成；progressive aggregation 在每一个扩散步融合重叠块的预测。
- **尺寸/边界：** 原文支持任意尺寸的分块采样机制；重叠区用Gaussian权重融合。未核实具体4096²单图耗时，不引用非作者fork的4K例子。
- **关系：** 直接使用SD先验；可控特征融合明确受CodeFormer启发；与后续4K跨块机制的联系是共同问题/机制层面的综合判断。
- **原始来源：** https://arxiv.org/abs/2305.07015 ；https://iceclear.github.io/projects/stablesr/ ；https://github.com/IceClear/StableSR

### H15 — DiffBIR

- **标题：** DiffBIR: Towards Blind Image Restoration with Generative Diffusion Prior。
- **作者：** Xinqi Lin、Jingwen He、Ziyan Chen 等。
- **身份/时间：** `2308.15070`，v1 2023-08-29；ECCV2024。
- **版本与证据：** B；元数据、摘要及官方项目入口；当前版本号及版本差异未核验，未读完整方法/消融。
- **摘要级机制：** 先恢复/去退化，再借生成扩散先验重建；带输入约束的生成恢复。
- **尺寸/边界：** 不从摘要推出4K支持、统一速度或局部组件的独立因果贡献。
- **关系：** 与StableSR归为预训练先验+恢复控制的共同路线，不声称直接方法继承。
- **原始来源：** https://arxiv.org/abs/2308.15070 ；https://github.com/XPixelGroup/DiffBIR ；https://0x3f3f3f3fun.github.io/projects/diffbir/

### H16 — SeeSR

- **标题：** SeeSR: Towards Semantics-Aware Real-World Image Super-Resolution。
- **作者：** Rongyuan Wu、Tao Yang、Lingchen Sun、Zhengqiang Zhang、Shuai Li、Lei Zhang。
- **身份/时间：** `2311.16518`，v1 2023-11-27、元数据可见v2 2024-06-04；CVPR2024。
- **版本与证据：** B；摘要机制。另在OSEDiff原文明确读到其复用SeeSR的DAPE，这只能升级“组件关系”证据，不升级SeeSR整篇阅读范围。
- **摘要级机制：** 退化感知提示提取，结合语义条件指导生成恢复。
- **尺寸/边界：** 不填本轮未读的4K、消融或端到端成本结论。
- **关系：** SeeSR DAPE→OSEDiff 为明确组件复用。
- **原始来源：** https://arxiv.org/abs/2311.16518 ；https://openaccess.thecvf.com/content/CVPR2024/html/Wu_SeeSR_Towards_Semantics-Aware_Real-World_Image_Super-Resolution_CVPR_2024_paper.html

### H17 — SUPIR

- **标题：** Scaling Up to Excellence: Practicing Model Scaling for Photo-Realistic Image Restoration In the Wild。
- **作者：** Fanghua Yu、Jinjin Gu、Zheyuan Li 等。
- **身份/时间：** `2401.13627`，v1 2024-01-24、v2 2024-04-03；CVPR2024。
- **版本与证据：** A；当次PDF pp.3–4方法及摘要；具体读取版本号未锁定。大型数据规模的摘要信息未升级成数据审计。
- **机制：** SDXL生成先验、退化鲁棒编码、裁剪ControlNet及恢复引导采样；通过更大模型/更高质量数据增强真实恢复。
- **尺寸/边界：** 本轮没有核到可作横向基准的4K吞吐、峰值显存与完整pipeline计时。OSEDiff未纳入SUPIR比较的理由是后者作者判断，不能当作独立反证。
- **关系：** 明确使用SDXL；不能把大数据/大backbone收益全归因于某个恢复模块。
- **原始来源：** https://arxiv.org/abs/2401.13627 ；https://openaccess.thecvf.com/content/CVPR2024/html/Yu_Scaling_Up_to_Excellence_Practicing_Model_Scaling_for_Photo-Realistic_Image_CVPR_2024_paper.html

### H18 — ResShift

- **标题：** ResShift: Efficient Diffusion Model for Image Super-resolution by Residual Shifting。
- **作者：** Zongsheng Yue、Jianyi Wang、Chen Change Loy。
- **身份/时间：** `2307.12348`，v1 2023-07-23；NeurIPS2023。`2403.07319`是后续扩展身份，不与首次公开混合。
- **版本与证据：** A；当次PDF pp.3–5方法、图注；具体读取版本号未锁定。
- **机制：** 用LR与HR之间残差构造短的扩散桥，避免从完全噪声起点恢复全部内容；原工作报告15步采样。
- **关键纠错：** 原文图注明确为**潜空间实现**。不能照抄一些后续文献“pixel-space”的概括。
- **尺寸/边界：** 不从15步推导4K时延；本轮未填4K实测。
- **关系：** SinSR明确以ResShift为教师，属于直接继承；与大T2I先验适配是并行路线。
- **原始来源：** https://arxiv.org/abs/2307.12348 ；https://proceedings.neurips.cc/paper_files/paper/2023/hash/2ac2eac5098dba08208807b65c5851cc-Abstract-Conference.html

### H19 — SinSR

- **标题：** SinSR: Diffusion-Based Image Super-Resolution in a Single Step。
- **作者：** Yufei Wang、Wenhan Yang、Xinyuan Chen、Yaohui Wang 等。
- **身份/时间：** `2311.14760`，v1 2023-11-23；CVPR2024。
- **版本与证据：** A；当次PDF pp.3–5方法/实验设置；读取版本号未锁定。
- **机制：** 基于ResShift推导确定性路径，蒸馏单步映射，加入反演与GT一致性保持约束。
- **条件：** 同教师backbone/data；原文脚注明确latent实现，LR预先上采样至目标网格。单步来自训练，不是测试时单纯跳过迭代。
- **关系：** ResShift→SinSR明确直接蒸馏；不能因同样单步就将OSEDiff写成SinSR的直接后继。
- **原始来源：** https://arxiv.org/abs/2311.14760 ；https://openaccess.thecvf.com/content/CVPR2024/papers/Wang_SinSR_Diffusion-Based_Image_Super-Resolution_in_a_Single_Step_CVPR_2024_paper.pdf

### H20 — OSEDiff

- **标题：** One-Step Effective Diffusion Network for Real-World Image Super-Resolution。
- **作者：** Rongyuan Wu、Lingchen Sun、Zhiyuan Ma、Lei Zhang。
- **身份/时间：** `2406.08177`，v1 2024-06-12；元数据可见v3 2024-10-24；NeurIPS2024。
- **版本与证据：** A；arXiv HTML v3与alphaXiv PDF方法pp.3、5、实验pp.7–8；其中HTML可锁定v3。
- **机制：** 低质量latent作为确定性起点；encoder/UNet LoRA；配对重建监督+潜空间VSD正则；固定decoder；DAPE提取语义。
- **条件：** SD2.1-base；表2写所有方法在A100上、512×512 input计时，不能外推为4K。LoRA可训练参数少不代表总模型/显存小。
- **评价边界：** 表1本身显示PSNR、NR-IQA与参考感知指标排序不完全一致；作者关于某些方法过度生成的描述不能替代独立人评结论。
- **关系：** 明确复用SeeSR DAPE；AdcSR明确以其为蒸馏教师。
- **原始来源：** https://arxiv.org/abs/2406.08177 ；https://arxiv.org/html/2406.08177v3 ；https://proceedings.nips.cc/paper_files/paper/2024/file/a8223b0ad64007423ffb308b0dd92298-Paper-Conference.pdf

### H21 — InvSR

- **标题：** Arbitrary-steps Image Super-resolution via Diffusion Inversion。
- **作者：** Zongsheng Yue、Kang Liao、Chen Change Loy。
- **身份/时间：** `2412.09013`，v1 2024-12-12。官方README记2024-12-11创建仓库，但未核实当天已有可读论文/方法材料，故不自动把首次公开改成12-11；CVPR2025。
- **版本与证据：** A/C；当次PDF pp.3–4的部分噪声预测及反演轨迹、CVF实验设置原段；PDF版本号未锁定。官方README读取2026-12-02，未固定commit。
- **机制：** 根据LR预测噪声以构造扩散中间起点，利用预训练扩散先验用1–5步恢复；无需对每张测试图优化完整噪声轨迹。
- **尺寸/计算：** 512×512训练块；官方README明确1K→4K推荐`--chopping_size 256`，显存有限用`--chopping_bs 1`。这是实际公布的分块运行接口，不是本轮独立4K实测或原生4K全图建模证据。
- **关系：** 原文明确将常用于编辑的diffusion inversion改造用于SR；不能简写成直接继承某一编辑模型。官方基于SD-Turbo。
- **原始来源：** https://arxiv.org/abs/2412.09013 ；https://github.com/zsyOAOA/InvSR ；https://openaccess.thecvf.com/content/CVPR2025/papers/Yue_Arbitrary-steps_Image_Super-resolution_via_Diffusion_Inversion_CVPR_2025_paper.pdf

### H22 — AdcSR

- **标题：** Adversarial Diffusion Compression for Real-World Image Super-Resolution。
- **作者：** Bin Chen、Gehui Li、Rongyuan Wu、Xindong Zhang、Jie Chen、Jian Zhang、Lei Zhang。
- **身份/时间：** `2411.13383`，v1 2024-11-20；CVPR2025。
- **版本与证据：** A/C；当次PDF pp.3–4原始结构与训练图、CVF/官方README；PDF版本号及README commit未锁定。
- **机制：** 直接从OSEDiff蒸馏。移除VAE encoder、prompt/text、cross-attention和time embeddings；以PixelUnshuffle保留LR输入信息，UNet与decoder通道剪枝；高维特征直接连接避免压成4通道再扩张；预训练剪枝decoder，再特征域蒸馏/对抗学习。
- **尺寸/计算：** 官方明确128×128→512×512、A100约0.03s，为作者报告。不可称4K时间。原文UNet保留75%通道、decoder保留50%，压缩执行器而非再次减少采样次数。
- **关系：** OSEDiff→AdcSR是明确直接继承/蒸馏；与通用生成模型压缩有引用关联，但任务特定删模块结论不自动适用于文本编辑。
- **原始来源：** https://arxiv.org/abs/2411.13383 ；https://github.com/Guaishou74851/AdcSR ；https://openaccess.thecvf.com/content/CVPR2025/html/Chen_Adversarial_Diffusion_Compression_for_Real-World_Image_Super-Resolution_CVPR_2025_paper.html

## 已核验继承关系


| 起点→后续 | 已核验关系 | 不能扩大的解释 |
|---|---|---|
| ESPCN→SRGAN | SRGAN明确采用Shi等提出的亚像素上采样 | 不代表其GAN损失来自ESPCN |
| SRResNet→EDSR | EDSR明确去BN、修改残差网络并扩容 | 不把EDSR写成SRGAN感知目标的延续 |
| SRGAN→ESRGAN→Real-ESRGAN | ESRGAN明确改进SRGAN；Real-ESRGAN沿用ESRGAN生成器并改退化/训练 | 不把数据价值全部写成架构价值 |
| Swin Transformer→SwinIR | 官方实现明确采用残差Swin Transformer块 | 不等同全图全局注意力 |
| SwinIR→HAT的分析/结构比较 | HAT明确诊断其信息利用范围，比较/修改窗口并加入模块 | HAT全部收益还包括窗口、预训练和数据规模 |
| SD→StableSR | 冻结预训练生成先验，加恢复条件与适配组件 | 不是不经训练即可用于恢复 |
| CodeFormer→StableSR的CFW启发 | 原文明确说明特征融合设计启发 | 只标组件启发，不标整个系统直接继承 |
| ResShift→SinSR | 直接教师蒸馏、确定性轨迹推导 | OSEDiff不是因此自动成为SinSR后继 |
| SeeSR DAPE→OSEDiff | OSEDiff原文明确采用DAPE | 不继承未经本轮读取的SeeSR数值与消融结论 |
| SD-Turbo→InvSR | 官方模型依赖/作者方法说明 | inversion思想与编辑的联系仍要按作者具体表述描述 |
| OSEDiff→AdcSR | 原文明示教师和压缩对象 | 压缩有效不等于所有SR/编辑都可以去掉文本条件 |

## 生成与编辑索引

日期列为 arXiv 首传UTC日期，不以会议接受或PDF排版日期代替；各版本与阅读范围单列。SANA主文与v3选段均核，Diffusion-4K读过v1 HTML和v2选段，未做全面版本差分。


| 工作/正式题名 | 作者 | arXiv首传 | ID/本轮读取版本与范围 | 原始来源 |
|---|---|---|---|---|
| MultiDiffusion: Fusing Diffusion Paths for Controlled Image Generation | Omer Bar-Tal; Lior Yariv; Yaron Lipman; Tali Dekel | 2023-02-16 | 2302.08113v1；原始摘要/身份，仅E1 | https://arxiv.org/abs/2302.08113 |
| ScaleCrafter: Tuning-free Higher-Resolution Visual Generation with Diffusion Models | Yingqing He; Shaoshu Yang; Haoxin Chen; Xiaodong Cun; Menghan Xia; Yong Zhang; Xintao Wang; Ran He; Qifeng Chen; Ying Shan | 2023-10-11 | 2310.07702v1；原始摘要/身份，仅E1 | https://arxiv.org/abs/2310.07702 |
| DemoFusion: Democratising High-Resolution Image Generation With No $$$ | Ruoyi Du; Dongliang Chang; Timothy Hospedales; Yi-Zhe Song; Zhanyu Ma | 2023-11-24 | 2311.16973v2，2023-12-15；方法、表1、局限与附录；PDF第1–5、7–8、11、13页 | https://arxiv.org/abs/2311.16973v2 ; https://ruoyidu.github.io/demofusion/demofusion.html |
| HiDiffusion: Unlocking Higher-Resolution Creativity and Efficiency in Pretrained Diffusion Models | Shen Zhang; Zhaowei Chen; Zhenyu Zhao; Yuhao Chen; Yao Tang; Jiajun Liang | 2023-11-29 | 2311.17528v2，2024-04-29；方法、消融、4K与图生图/ControlNet附录 | https://arxiv.org/abs/2311.17528v2 ; https://hidiffusion.github.io/ |
| PixArt-Σ: Weak-to-Strong Training of Diffusion Transformer for 4K Text-to-Image Generation | Junsong Chen; Chongjian Ge; Enze Xie; Yue Wu; Lewei Yao; Xiaozhe Ren; Zhongdao Wang; Ping Luo; Huchuan Lu; Zhenguo Li | 2024-03-07 | 2403.04692v2，2024-03-17；原始摘要/身份，仅E1 | https://arxiv.org/abs/2403.04692v2 |
| SANA: Efficient High-Resolution Image Synthesis with Linear Diffusion Transformers | Enze Xie; Junsong Chen; Junyu Chen; Han Cai; Haotian Tang; Yujun Lin; Zhekai Zhang; Muyang Li; Ligeng Zhu; Yao Lu; Song Han | 2024-10-14 | 2410.10629v3，2024-10-20；AE/Linear-DiT/solver方法、成本消融及附录 | https://arxiv.org/abs/2410.10629v3 ; https://hanlab.mit.edu/projects/sana |
| Diffusion-4K: Ultra-High-Resolution Image Synthesis with Latent Diffusion Models | Jinjin Zhang; Qiuyu Huang; Junjie Liu; Xiefan Guo; Di Huang | 2025-03-24 | 2503.18352v2，2025-03-28；原始HTML v1及PDF v2方法、数据、成本表/附录；未做版本差分 | https://arxiv.org/abs/2503.18352v2 ; https://github.com/zhang0jhon/diffusion-4k |
| Efficient High-Resolution Image Editing with Hallucination-Aware Loss and Adaptive Tiling (MobilePicasso) | Young D. Kwon; Abhinav Mehrotra; Malcolm Chadwick; Alberto Gil Ramos; Sourav Bhattacharya | 2025-10-07 | 2510.06295v1；方法、系统延迟表3–5、训练与测试集附录 | https://arxiv.org/abs/2510.06295v1 |
| UltraFlux: Data-Model Co-Design for High-quality Native 4K Text-to-Image Generation across Diverse Aspect Ratios | Tian Ye; Song Fei; Lei Zhu | 2025-11-22 | 2511.18050v1；数据、F16 VAE后训练、RoPE、损失与附录。官方仓库news记2025-11-20发布，未追历史commit确认最早公开时刻 | https://arxiv.org/abs/2511.18050v1 ; https://github.com/W2GenAI-Lab/UltraFlux |
| Low-Resolution Editing is All You Need for High-Resolution Editing (ScaleEdit) | Junsung Lee; Hyunsoo Lee; Yong Jae Lee; Bohyung Han | 2025-11-25 | 2511.19945v3，2026-06-01；方法、1K/2K实验、8K定性与附录 | https://arxiv.org/abs/2511.19945v3 ; https://hleephilip.github.io/ScaleEdit |
| VINS-120K: Ultra High-Resolution Image Editing with A Large-Scale Dataset | Zhizhou Chen; Shanyan Guan; Zhanxin Gao; En Ci; Yanhao Ge; Wei Li; Zhenyu Zhang; Jian Yang; Ying Tai | 2026-05-22 | 2605.23518v1；方法、数据、基准与附录D.1/训练配置 | https://arxiv.org/abs/2605.23518v1 ; https://nju-pcalab.github.io/projects/VINS-120K/ |
| EDITBRIDGE: Towards Faithful and Efficient Ultra-High-Resolution Image Editing | Jiayi Song; Shijie Huang; Fangtai Wu; Yubo Huang; Zhenxiong Tan; Songhua Liu; Jiaming Liu; Ruihua Huang | **2026-08-18** | 2608.18063v1；PDF首页2026-08-19，不是首传日；方法、表1–3与算法1–2 | https://arxiv.org/abs/2608.18063v1 ; https://editbridge.github.io/ |
| BluePixel: Toward Native 4K Agentic Image Editing | Shanyan Guan; Shiyu Li; Xin Li; Zhizhou Chen; Yunzhe Xu; Yuehao Liu; Ruixue Shen; Shiju Zhang; Min Jin; Qiang Liu; Junbo Liu; Penggang Shi; Sheng Sun; Xiao Wang; Yong Zhang; Zhongang Qi; Wei Li; Chao Ma; Ying Tai; Yanhao Ge | 2026-10-14 | 2610.19882v1；VAE/continual learning/RL/distillation、Agent、数据和评估协议 | https://arxiv.org/abs/2610.19882v1 ; https://tech.vivo.com/BluePixel/ |
| Efficient and Faithful High-Resolution Image Editing with Sparse Cross-Resolution Denoising (FLASH) | Maosen Zhao; Xianfang Zeng; Pengtao Chen; Peng Ye; Gang Yu; Jiayuan Fan; Tao Chen | 2026-11-03 | 2611.04416v1；PDF第1–10、14–16、19页：方法、质量/forward/端到端成本；旧正式标题需纠正 | https://arxiv.org/pdf/2611.04416v1 ; https://github.com/FDUPeter/FLASH |
| Qwen-Image-HD: Autoregressive Diffusion for High Definition Image Generation | Zihao Liu; Zekai Zhang; Shengming Yin; Zikai Zhou; Donghao Zhou; Chenyang Zhu; Lihan Jiang; Ningyuan Tang; Bingxuan Zhao; Yanran Zhang; Yan Shu; Zhening Liu; Jiahao Li; Jie Zhang; Kaiyuan Gao; Kun Yan; Qihang Ai; Rui Song; Shuo Cao; Xiao Xu; Xiaoyue Chen; Yuxiang Chen; Zhendong Wang; Zhouyang Li; Bo Zheng; Jun Zhou; Xiu Li; Chenfei Wu | 2026-11-24 | 2611.32736v1；方法、消融与训练/推理成本表；PDF第1–7、14–16页 | https://arxiv.org/abs/2611.32736v1 ; https://arxiv.org/html/2611.32736v1 |

## 技术路线、真实分辨率和成本边界

| 工作 | 问题与机制位置 | 本轮可确认的分辨率/成本条件 | 不能升级的结论 |
|---|---|---|---|
| MultiDiffusion | 局部扩散路径的共享约束融合；画幅/区域控制前序 | 原始摘要支持全景、mask、box控制；本轮未核验统一4K成本 | 不能据此宣称全局语义/身份一致性已解决 |
| ScaleCrafter | 推理时卷积感受野适配 | 原始摘要明确4096²；本轮不引用精确速度 | U-Net感受野诊断不能直接泛化到所有DiT |
| DemoFusion | 逐级分辨率、低清残差、dilated全局视图＋局部去噪 | 主实验含4096²；表1该设置RTX3090约25分钟，MultiDiffusion约15分钟、ScaleCrafter约19分钟；这些是同文设置 | 输出大不等于真实SR；局部重复/不合理小物体仍存在；整体FID与cropFID可给相反排序 |
| HiDiffusion | RAU-Net动态空间尺度＋较大窗口shifted attention | 4096²；SDXL 50 DDIM步，T1=15/T2=35、CFG7.5；大窗口并非任意缩小到4×4都有效 | 图生图/ControlNet定性不是ISR基准；不单独搬用1.5–6×摘要速度 |
| PixArt-Σ | 原生DiT训练＋KV压缩＋数据/描述升级 | 原始摘要支持4K、0.6B；本轮不把他文3840×2160转述升级为该原文实测 | 与SANA、4096²论文不能未经像素/步数校准排速度 |
| SANA | F32 autoencoder、linear attention、MixFFN、Flow-DPM | 本文展示4096²；0.6B 4K约9.6秒A100设置；16GB笔记本<1秒是1024² | F32vsF8潜变量位置16×减少，与F32P1vsF8P2 DiT token4×减少要分开；表格ms表头与正文秒有冲突，以正文条件记录，不写9.6ms |
| Diffusion-4K | 原生高清数据、wavelet监督、F16分区VAE | 4096²；Flux配置约2000 A100 GPUh；BF16 A100 50.4GB/2.42秒每步，CPUoffload26.9GB/3.16秒每步 | 每步时间不是整图延迟；GLCM/JPEG压缩量不是细节真实度；等权Haar-L2与原空间L2关系还需代码核查 |
| UltraFlux | 数据/位置编码/VAE/高频训练共同设计 | 4096²以及宽/竖画幅；1,007,230图，阈值按至少3840×2160总像素量；明确继承Diffusion-4K F16路线再后训练decoder | 不是每张图短边4096；RoPE收益不能替代整体协同解释；未提取到完整硬件条件时不引用49.50秒作排名 |
| MobilePicasso | 512²编辑→learned latent projection→高分辨率SR，ACPT相邻padding | 4K输入/输出实验；骁龙8 Gen2 NPU端到端42.0秒、峰值1.15GB；同机IP2P直接大图50% overlap为2340秒 | 55.8×针对该IP2P基准；大头来自低清编辑，不是仅新tiling；不是原生4K编辑架构，也不是当前最强DiT公平排名 |
| ScaleEdit | 从高清源图轨迹学习细节变换，迁移到低清编辑目标；patch同步 | 主定量1K/2K、每设置400对；100张FreeScale合成源图；50步、τ=15；8K定性 | 不能写成真实4K大基准已验证；逐图优化成本需与离线训练方案分开；支持FLUX定性，不能说只适用U-Net |
| VINS-120K | 原生编辑数据与高频后适配 | 名义120K；附录25K原生视频对＋95K筛选放大编辑对；平均4656×4138；训练96×H20 96GB约11天为作者配置 | 不是全部原生4K真实GT；视觉质量改进不意味着每个语义指标都提高 |
| EditBridge | LR编辑结果→HR目标的diffusion bridge；原始HR源图条件＋语义对应稀疏attention | 到4K；单步refinement；2K表中4.08秒、4K61.10秒，明确含prior估计；实验环境8×H80080GB，单样本推理卡数未明确 | 不将61.1秒当包含第一阶段编辑的全链；1K bridge0.84秒而direct editor20秒；自动分区指标不是独立人评 |
| BluePixel | F8→F32→F64表示适配、原生4K SFT、持续学习/RL、源图锚定4步蒸馏、Agent工具 | 4096²；F8P2→F64P1的token16×减少；单P800 bf16模型编辑8.7秒；32P800×4天仅Phase1初始化 | 不把Phase1写成全部训练成本；不把单次模型延迟写成Agent全链；同reward用于训练/选择/评估，不是独立验证；外部single-output与prompt rewriting需预算注明 |
| FLASH | 冻结1K语义分支＋原图高清detail condition＋同一Transformer稀疏跨分辨率去噪 | 2K/4K；主配置R3。独立R1诊断attention25.3×、总forward4.2×；渐进端到端309.69→215.31秒，质量有损；GPU型号未确认 | 三种加速分开；不是先编辑后独立SR；低清全局锚未证明足以处理所有高清小字/远距结构 |
| Qwen-HD | 1024² tile、历史thumbnail、256宽邻接边界、统一canvas RoPE | 4096²由16块生成，40步；serial1GPU520秒/4GPU166秒，optimized wavefront4GPU139秒；计时含条件/通信/VAE，不含加载/预热/写PNG；GPU型号未确认 | thumbnail只是已生成历史，未来空白；per-call token6.4×减少不等于整图6.4×省；wavefront质量下降；T2I不证明SR保真 |

## 近期SR卡片

- [OP4KSR: One-Step Patch-Free 4K Super-Resolution with Periodic Artifact Suppression](../papers/arxiv-2605.13457.md)：arXiv 2605.13457v1；GO-E，整图一步 4K 的工程方案与高压缩周期伪影边界。
- [MagnifiQ: Patch-aware Text Guided Progressive Upscaling for High-Resolution Image Restoration](../papers/arxiv-2608.14543.md)：arXiv 2608.14543v1；PROBE，渐进高分辨率恢复、局部语义条件与端到端成本边界。
- [DreamSR: Towards Ultra-High-Resolution Image Super-Resolution via a Receptive-Field Enhanced Diffusion Transformer](../papers/arxiv-2605.15682.md)：arXiv 2605.15682v1；PROBE，高分辨率分块时的局部/全局语义对齐与训练尺度匹配。
- [4KLSDB: A Large-Scale Dataset for 4K Image Restoration and Generation](../papers/arxiv-2605.24762.md)：arXiv 2605.24762v1；GO-E，高分辨率源数据及跨恢复/生成任务的数据工程价值。
- [FlashVSR+: Efficient Video Super-Resolution via Hybrid Attention and Reward-Yield Distribution Matching](../papers/arxiv-2610.17552.md)：arXiv 2610.17552v1；GO-E，消费级显卡空间不切块4K视频恢复及黑盒reward蒸馏。
- [Kandinsky Image Super Resolution 2.0](../papers/model-kandinsky-imagesr-2-0.md)：官方技术页及2026-12-02模型卡/README；HF BF16 revision 44f95143faaac940723baba66e82ad01e8f0cba7；GO-E，开放模型、逐块一步恢复、完整推理链编译和显存优化。
- [DetailScale-SR](../papers/arxiv-2611.24212.md)：已有2026-11-20记录，保持首次覆盖；本轮补细节条件与成本边界。
- [Mobile AI 2026 4K SR](../papers/arxiv-2611.00963.md)：已有2026-11-06记录，按Table1/2明确尺寸720×1280→2160×3840记录，不继承摘要FullHD措辞。
- [Qwen-Image-HD](../papers/arxiv-2611.32736.md)与[FLASH](../papers/arxiv-2611.04416.md)：本轮已核选段；FLASH纠错沿用原身份。


## 2026-12-02 v0.2证据扩展

- 当前系统补读参数、外部模块、权重、运行与质量反例，统一写入[系统证据附录](high-resolution-systems-evidence.md)，不复制本历史索引全文。AnyStitch与Mobile AI复用已有canonical卡片，不新增身份。
- 六篇综述：1902.06068v2、2107.03055v1、2401.00736v3、2007.12928v3、2402.17525v4、2505.02527v1；读取范围为分类图/机制章节/结果资源表，见[逐项身份与范围](high-resolution-survey-audit.md)。它们是历史backfill，不占新增推荐名额。
- v0.1四/五空间路线的混轴已在主文修正；原历史对象的首传、first_covered与未锁定版本状态未改变。
- 本索引上文19篇A级阅读计数只对应原SR历史表，不代表当前所有附录的合计全文核验数。
