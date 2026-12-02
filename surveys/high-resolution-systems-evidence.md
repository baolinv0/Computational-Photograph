# 高分辨率系统技术证据附录：超分、生成与编辑

主 canonical：[高分辨率恢复、生成与编辑：问题、路线与证据地图](high-resolution-restoration-generation-editing.md)。本页维护可核验的系统配置、质量结果与成本条件；跨阶段路线和综合判断以主综述为准。

核验日期：**2026-12-02**。依据为原论文固定版本、官方模型卡及实际可访问代码；发布包状态单独标明读取日期。**质量和性能数字均为作者报告，本次未独立复现。**历史材料的整理和补核不改变论文首次公开日期。

## 阅读口径

- **参数量、可训练增量、权重文件大小与峰值运行内存分别记录。**基础模型型号不能代替完整系统参数，LoRA rank 不能代替可训练参数数量，参数量乘字节也不能代替实测显存。
- **单步、采样步数与完整网络调用量分别记录。**分块、CFG、时间分段、caption、VAE 与缓存搬运均可能改变实际成本。
- **保持任务与测量范围。**超分处理退化输入；生成没有对应原场景真值；编辑还需验证指令完成和未编辑区域保留。不同任务、硬件、分辨率、采样预算和计时边界不合并为一个速度或画质排行榜。
- **未知保留为空缺。**没有披露或统计边界不明的参数、精度、硬件、时间和质量数据不依据同家族默认配置补齐。4096×4096 与 3840×2160 的像素量相差约一倍，“4K”必须结合具体尺寸理解。

## 目录

1. [图像超分与视频恢复](#1-图像超分与视频恢复)
2. [高分辨率生成与编辑](#2-高分辨率生成与编辑)
3. [跨域执行机制的图解依据](#3-跨域执行机制的图解依据)
4. [基于现有证据的综合判断](#4-基于现有证据的综合判断)
5. [仍待补核的证据](#5-仍待补核的证据)

## 1. 图像超分与视频恢复

### 1.1 系统总览

| 系统 / 当前形态 | 主要架构与推理形态 | 已核验模型规模 | 有条件的运行时间 | 最有用的画质证据 |
|---|---|---|---|---|
| OP4KSR：整图单步图像 SR | UltraFlux / F16 VAE；整张 latent 单步；重新设置 RoPE、训练时压制周期伪影 | 主干、全管线、LoRA 可训练参数均未知 | H20；1024²→4096²；5.75 s，作者 memory usage 32.88 G；完整计时范围未详细定义 | 4KSR-Syn：LPIPS 0.3297、PSNR 24.31；OSEDiff 为 0.3478、25.79。感知距离更好，像素保真并非更好 |
| Kandinsky ImageSR 2.0：可运行的分块单步产品模型 | Kandinsky 5 T2I Lite DiT；FLUX.1-schnell VAE；1024² 输出块、25% overlap；无在线 caption | 精确参数量未知；当前 baked transformer 文件 7.39 GiB，**不是显存或参数量** | H100；1024²→4096²；BF16 热启动 eager 7.96 s / 11.22 GiB；编译 DiT+decoder+FA3 为 4.04 s / 9.35 GiB | 没有找到可核验的统一 SR 基准数值；官方示例只能展示效果。优化表 PSNR 是对自身 BF16 输出的数值一致性 |
| MagnifiQ：多阶段、局部文字控制的图像恢复 | SDXL-PD U-Net；PADRe + PACA；全 latent，四阶段逐级放大；额外 LLaVA caption | restoration/enhancement 合计 3.61B，**排除 caption 模型**；LLaVA-v1.5-7B 为额外组件 | H100；256²→4096²；393 s = caption 243 + denoise 114 + other 36；18.0 GB 显存统计却排除 caption | DIV8K：global LPIPS 0.504，FaithDiff 0.407；小型盲评 MagnifiQ 获 64.4% 全部投票。偏好更好不等于更忠于参考 |
| DreamSR：分块 SR 的上下文与局部细节增强 | FLUX.1-dev + 9-block MM-ControlNet；全局/局部 caption；1 步粗恢复 + 16 步纹理生成 | 主干、ControlNet、LoRA 及完整管线精确参数均未知 | H20；2560×1440；86 s 是 **diffusion process**，不是 4K 完整链路；显存未知 | RealSR 512² 输出评测：MUSIQ 70.5560 vs FaithDiff 68.7046，但 LPIPS 0.4079 vs 0.2949；不能包装成 4K 保真胜出 |
| FlashVSR+：视频单步、空间不分块、时间流式 | FlashVSR DiT；Turbo 用 25 局部层 + 5 全局层；LQ projection + TCDecoder；Ry-DMD 仅训练 | **DiT backbone 1.3B**；完整推理参数未知；14B teacher 不部署 | 89 帧、作者标注 4K：H200 equivalent Turbo GPU time 30.59 s / 26.33 GB；4090 完整 wall-clock 90 s、含 KV offload/prefetch | Realis-4K：Turbo PSNR 32.06 / LPIPS 0.1625；旧 FlashVSR 30.84 / 0.1671；同一论文同一测试协议下的有效支持 |

“单步”不等于一次完整系统调用：Kandinsky 是每块单步；DreamSR 每块经过多步；MagnifiQ 是多阶段多步；FlashVSR+ 还有时间分段、KV cache 和解码。4K 也需保留具体尺寸：4096² 比常见 3840×2160 多约一倍像素，不能直接比较秒数。

### 1.2 OP4KSR

**身份。**《OP4KSR: One-Step Patch-Free 4K Super-Resolution with Periodic Artifact Suppression》，Chengyan Deng 等，UESTC / OPPO / 南京大学合作。`arxiv-2605.13457`；v1 2026-05-13，本次读 v1。

**组件及规模。**原表 3 明确 prior 为 **UltraFlux**，不是笼统写成原版 FLUX。F16 VAE 加 2×2 token packing，使 4096² 图像对应 128² token 网格。推理保留 VAE encoder、DiT、VAE decoder；使用固定文本提示避免在线 caption，文本编码是否缓存及是否计入作者成本未详细披露。VAE decoder 冻结，VAE encoder 和 DiT 用 rank-64 LoRA 训练。主干参数、全系统参数、LoRA 参数均没有在已读原文中找到，不能凭基础模型名填 12B。

**采样 / 成本。**全图一次扩散恢复，NFE=1；论文讨论 BF16 下 RoPE 的数值问题，但这不能证明表 5 的全链路精度配置，故计时精度记未知。表 5 / PDF p13：H20、输入 1024×1024、输出 4096×4096，5.75 s / 32.88 G；同表 OSEDiff 61.77 s / 46.53 G，OMGSR 91.33 s / 64.10 G。这里的内存单位照录作者 `G`；加载、预热、文本、VAE、I/O 的具体计时边界未逐项给出，不提升为已确认端到端延迟。

**画质。**表 3：4KSR-Syn 的 OP4KSR 为 PSNR 24.31、LPIPS 0.3297、DISTS 0.1496；OSEDiff 为 25.79、0.3478、0.1678。4KSR-Syn 有 82 张训练外图，HR 最大边 4096，LR 用作者适配的 Real-ESRGAN 退化；PSNR 在 Y 通道，深特征指标采用 patch evaluation。表 6 模块消融更有助于限定结论：Base→RFR+artifact loss，PSNR 25.32→24.31、LPIPS 0.2976→0.3297，而 MUSIQ 52.94→56.51。即抑制可见周期伪影与改善 NR 分数同时付出部分参考距离代价。不同 backbone、数据筛选、训练规模仍是跨方法比较的替代解释。

**官方来源。**[原文](https://arxiv.org/html/2605.13457v1)，§3、§4.1、表 3/5/6；[arXiv 身份](https://arxiv.org/abs/2605.13457)。

### 1.3 Kandinsky ImageSR 2.0

**身份。**Kandinsky Lab 官方模型发布；无已核验独立 arXiv 论文。准确最早发布日期仍为 `null`，不以本次页面抓取时间代替发布日期。核验模型 revision `44f95143faaac940723baba66e82ad01e8f0cba7`；代码 commit `f09333ebc068dc95ce40e315b87899269d17b6f0`。

**组件及规模。**官方 transformer config：50 个视觉 block，width 2560，FFN 10240，latent 16 channels，patch 1×2×2；`KandinskyImageSRBakedTransformer3DModel`。FLUX.1-schnell VAE 冻结；零文本 conditioning 与 26 个 timestep 的 visual modulation 预计算，运行时无需 caption 或 text encoder。没有逐组件精确参数披露；不得用文件大小反推一项确定参数量，HF 的模型规模显示也不能自动当成完整管线合计。

**明确的存储量。**官方 optimizations 的 Native-resolution release：原 BF16 transformer 9.55 GiB；baked modulation 7.39 GiB；GGUF Q8_0 3.95 GiB；TorchAO FP8 5.25 GiB。全部是 transformer 文件存储量，未包含完整 VAE/配置，也不等于峰值显存。训练可调参数总量未知。

**采样 / 成本。**单步指每个 tile 一次恢复，整图需要多个 overlap tile，不能写成整张 4K 只有一次网络前向。H100，1024² 输入×4，25% overlap、tile batch=1、Creativity 4；预热后的 3 次运行取 median。计时包含结果传回 host；不含 PNG 导出与预热，编译首次成本也不包含。eager BF16：7.96 s / 11.22 GiB；编译 DiT 和 VAE decoder + FlashAttention-3：4.04 s / 9.35 GiB。再编译 encoder 可到 3.44 s / 9.10 GiB，但官方明确可能改变细节；不把两档当成相同输出的纯加速。

**画质。**没有找到可核验的跨系统标准 SR 质量表。上述 4.04 s 档的 PSNR 50.79 dB，是**相对自己 eager BF16 输出**，用于优化数值一致性；不是相对 HR 真值，也不能与 OP4KSR 的 24.31 dB 排列。GGUF/FP8 档同理。可用于综述的画质描述限于官方可视案例和训练机制，完整评测留缺口。

**官方来源。**[模型卡](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)、[transformer config](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0/blob/main/transformer/config.json)、[完整优化测量说明](https://github.com/kandinskylab/kandinsky-image-sr/blob/f09333ebc068dc95ce40e315b87899269d17b6f0/docs/optimizations.md)、[原始机制说明](https://kandinskylab.ai/en/models/image-super-resolution-2/)。

### 1.4 MagnifiQ

**身份。**《MagnifiQ: Patch-aware Text Guided Progressive Upscaling for High-Resolution Image Restoration》，Mahesh Reddy、Yashesh Savani、Antoine Mercier、Hong Cai、Fatih Porikli、Guillaume Berger，Qualcomm AI Research。`arxiv-2608.14543`，v1 2026-08-14；本次读 v1 PDF，未把未核实的后续版本记为当前版本。

**组件及规模。**SDXL-PD 为 SDXL U-Net 派生模型，用 PADRe 替代 self-attention、PACA 将局部 caption 路由到对应位置，条件图像拼接输入。附录表 3 / PDF p21 给出 **3.61B restoration/enhancement params**，统计排除外部 captioner，未拆分 U-Net、VAE、文本塔。额外默认用 **LLaVA-v1.5-7B**；这里 7B 是型号标签，不代表已经数过包含视觉模块的精确总参数。辅助参数、可训练增量均未知。

**采样 / 成本。**默认 1K→2K→3K→4K 四阶段，每阶段 50 sampler steps，CFG 4；可写 200 个采样步，不能未经代码核验就写 200 次单分支网络前向。H100 上 256²→4096²：完整配置 393 s = caption 243 + denoise 114 + other 36。other 含 resizing、degradation、patch extraction、bookkeeping 和 I/O。附录 B.3 / 表 3 的峰值 allocated 显存 18.0 GB **排除 captioner**，而 393 s 包括 captioner；这两个数的系统边界不同。浮点精度未明确。单阶段整 latent 操作与局部语义条件并不等于“将各块独立 SR 后拼接”。

**画质。**附录表 3，DIV8K 4K 有参考评测：MagnifiQ global LPIPS 0.504 / DISTS 0.222，FaithDiff 0.407 / 0.212；patch LPIPS 0.485 vs 0.391。相对 FaithDiff 并没有参考相似性优势。同一工作额外做 50 对 DIV8K 输出、5 名参与者的盲评，250 票中 MagnifiQ 161 票（64.4%）、FaithDiff 50 票（20.0%）、无偏好 39 票（15.6%）；76.3% 仅是剔除平票后的占比，不能冒充全部投票胜率。全局 prompt 96 s 与局部 full 393 s 的消融说明，增加局部文字提升部分 NR 指标也显著增加成本；未成为质量与成本同时占优的方案。

**官方来源。**[原 PDF](https://arxiv.org/pdf/2608.14543)、[arXiv 身份](https://arxiv.org/abs/2608.14543)，正文 §3、附录 B.3 / C.1，表 3（p21）、表 4（p22）。核验范围为 PDF 原文选页，包含表 3 和表 4；HTML/摘要页访问曾不稳定，未据此补写其他版本结论。

### 1.5 DreamSR

**身份。**《DreamSR: Towards Ultra-High-Resolution Image Super-Resolution via a Receptive-Field Enhanced Diffusion Transformer》，Qingji Dong、Hang Dong、Mingqin Chen、Rui Zhang、Yitong Wang，ByteDance。`arxiv-2605.15682`，v1 2026-05-15，本次读 v1。

**组件及规模。**冻结 FLUX.1-dev DiT，加 9-block MM-ControlNet、context cross-attention、全局与局部 LLaVA caption、VAE 与文字编码。Restoration Acceleration LoRA rank 256。首个粗恢复步骤再接 16 个纹理步骤；分块执行，总网络调用量依赖 tile 数及具体分支实现。主干、ControlNet、LoRA、辅助模块和完整参数量均未知，不根据 FLUX 名称或 block 比例推算。

**采样 / 成本。**表 2：H20、2560×1440，DreamSR `(1+16)` steps 的 diffusion process 86 s；FaithDiff 20 steps 为 30 s，SUPIR 50 steps 为 124 s。作者描述只覆盖扩散过程，caption、文本编码、VAE、I/O 未核验包含；此数也不是 4K。精度、峰值显存未知。

**画质。**表 1 的 RealSR 采用 LR 128² 中心裁剪、×4 输出 512²。DreamSR：PSNR 20.9305、LPIPS 0.4079、MUSIQ 70.5560；FaithDiff：24.5681、0.2949、68.7046。适合表达局部锐度/NR 感知与保真之间的取舍，不能写成 4K 恢复保真领先。无参考的 RealDeg 大图评测中，DreamSR MUSIQ 45.6234 也低于 FaithDiff 47.5436，说明优势并不遍历数据集和指标。

**实际公开状态。**论文称 code/model available，但 2026-12-02 核验的官方仓库 tree 仅有 README.md，commit `6b1c3c497caf51b2d98420105045fd6b78283bd0`。README 首标题还误写 PGP-DiffSR，正文和 arXiv 链接是 DreamSR；应据论文确认身份，不能当成两个已释放方案。目前未核验可运行源码、config、权重，无法从源码补齐参数量。

**官方来源。**[原文](https://arxiv.org/html/2605.15682v1)，§3、§4.1、表 1/2；[官方仓库](https://github.com/jerrydong0219/DreamSR)。

### 1.6 FlashVSR+ 与 SeedVR2 对照

**身份。**《FlashVSR+: Efficient Video Super-Resolution via Hybrid Attention and Reward-Yield Distribution Matching》，Ruchang Yao、Shi Guo、Junhao Zhuang、Mingde Yao、Xin Cai、Jiahao Zhan、Bin Fu、Xinyuan Chen、Yu Qiao、Tianfan Xue。`arxiv-2610.17552`，v1 2026-10-13，本次读 v1。官方实现核验 commit `b515ffc6dba57fdc9ad84c66cadd87d05f27590a`。

**组件及规模。**图 6 是 **backbone 1.3B**，并非全管线。代码 DiT width 1536、30 layers、12 heads、FFN 8960；Turbo 的 25 局部层外保留 0/6/12/18/24 五个全局层。推理还含 LQ projection、默认 TCDecoder、预计算正向提示 embedding；可选 Wan2.1 VAE decoder 不能误写成默认必需。辅助参数量、总参数量未知。训练时使用 14B teacher，teacher LoRA rank 384；student 在适配/单步蒸馏阶段 full-parameter training，不是只训一小组 LoRA。14B teacher 与 reward/OCR 模型不进入部署推理链。

**采样 / 成本。**代码 preset 为 BF16、`num_inference_steps=1`，但论文图 6 未明确将其计时精度逐项对应到这个 commit。空间不分块、时间分段处理并维护 KV cache。89 帧“4K”：H200 equivalent 的 GPU time / peak memory 为 Base 46.34 s / 45.00 GB，Turbo 30.59 s / 26.33 GB；SeedVR2-3B 410.5 s / 51.76 GB，后者因 full-frame OOM 使用 tiled。4090 图 6(b) 是含 CPU KV-cache offloading 与异步 prefetch 的端到端 wall-clock：Base 177 s，Turbo 90 s，SeedVR2 tiled 497 s。不能拿 H200 的 30.59 s 声称 4090 上相同速度。原图仅写 4K，没有逐项明确 H×W；当前 README 示例是 2048×3840，并要求尺寸是 128 的倍数，不擅自改成 3840×2160。

**画质。**表 2 的同协议 Realis-4K：旧 FlashVSR PSNR 30.84 / LPIPS 0.1671；Base 31.23 / 0.1639；Turbo 32.06 / 0.1625；SeedVR2-3B 30.88 / 0.1929。此处支持 Turbo 在这套合成有参考 4K 条件下的保真与 LPIPS 进步。真实 VideoLQ 上 MUSIQ 旧 FlashVSR 49.70、Base 47.64、Turbo 46.93，而 DOVER 为 7.811/8.045/7.827；不能概括为所有画质指标均提升。

**SeedVR2 参数口径补充。**《SeedVR2: One-Step Video Restoration via Diffusion Adversarial Post-Training》，`arxiv-2506.05301`，v1 2025-06-05，本次读 v2（2026-01-28）。附录 A.3 表 6 的 **generator only** 为 3391.5 M（3B 档）与 8239.6 M（7B 档），是作者该表口径，不把简称 3B/7B 当精确总量，也不和 FlashVSR+ 的 backbone 1.3B 直接计算系统压缩倍数。VAE、其它模块的拆分口径没有充分明确。§4.3 指出，在 720p / 100 帧条件下 VAE 编解码占超过 95% 总时间，说明单步之后成本可能迁移到解码器。它在 FlashVSR+ 表 2 的数字是后者作者重跑/报告的基线，不叫独立第三方复现。

**官方来源。**[FlashVSR+ 原文](https://arxiv.org/html/2610.17552v1)，§3.1、图 6、表 2、附录 A/B；[官方代码](https://github.com/OpenImagingLab/FlashVSR_Plus)、[模型 config](https://github.com/OpenImagingLab/FlashVSR_Plus/blob/b515ffc6dba57fdc9ad84c66cadd87d05f27590a/models/config.py)、[推理 presets](https://github.com/OpenImagingLab/FlashVSR_Plus/blob/b515ffc6dba57fdc9ad84c66cadd87d05f27590a/inference/presets.py)、[推理 config](https://github.com/OpenImagingLab/FlashVSR_Plus/blob/b515ffc6dba57fdc9ad84c66cadd87d05f27590a/inference/config.py)；[SeedVR2 v2](https://arxiv.org/html/2506.05301v2)，表 6、§4.3。

### 1.7 Mobile AI 2026：AntYSP 与受控退化下的端侧4K

Canonical：[arxiv-2611.00963](../papers/arxiv-2611.00963.md)。原文身份仍为2611.00963v1，首次覆盖2026-11-06；本轮补核，不作新推荐。

| 字段 | 已核验事实 |
|---|---|
| 实际任务 | 720×1280 LR→2160×3840 HR，×3；DIV2K bicubic下采样。摘要“FullHD→4K”与明确尺寸不一致，按设置/表格记录 |
| 架构 | AntYSP LiteRF，32 channels、4 blocks，结构重参数化与PixelShuffle；推理主体在LR网格 |
| 模型规模 | 54.9 KB为INT8模型文件；精确参数与峰值内存未核到，不能把KB当K参数 |
| 平台/时间 | Snapdragon8EliteGen5 NPU，4.33ms模型推理；不包括完整相机采集/前后处理链的证据 |
| 质量 | PSNR29.96dB、SSIM0.8729；相对FP32降约0.08dB |
| 另一赛道 | ZTE-cv的FP16模型1689KB、Dimensity9500、110ms、PSNR30.91/SSIM0.8921；不同平台与精度不作统一快慢榜 |
| 缺口 | 真实成像退化、跨相机、峰值内存、功耗、温升、P95与完整I/O没有由这些表格验证 |

来源：[原始PDF v1](https://arxiv.org/pdf/2611.00963v1)，赛题设置、团队方法与结果表；[身份入口](https://arxiv.org/abs/2611.00963v1)。作者实测，未独立复现。

## 2. 高分辨率生成与编辑

### 2.1 系统总览

| 系统 | 输入与输出 | 主干 / 辅助模型规模 | 4K 执行方式 | 可核验时间与硬件 | 内存 / 权重证据 |
|---|---|---|---|---|---|
| Qwen-Image-HD | 文本 → 4096×4096 图像 | Qwen-Image 2.0 生成 Transformer；**HD 主干、文本编码器和完整总参数未披露**。底座论文 VAE 编码器 79M、解码器 259M，可作为组件信息，不能补出完整总量 | 16 个 1024² 块，各 40 步；历史缩略图 + 上/左边界 + 画布坐标；串行或波前并行 | 串行 520s / 1 GPU、166s / 4 GPU；优化波前 139s / 4 GPU。硬件型号和峰值显存未核得 | 不写 20B，不沿用旧 Qwen-Image 参数；未核得 HD 发布权重字节或显存 |
| 原版 SANA-0.6B | 文本 → 4096×4096 图像 | DiT **590M**；1.6B 型为 **1604M**。Gemma2-2B 系列文本编码器表列 **2614M**，Gemma-2B-IT 为 2506M；DC-AE 参数未在本次核得 | F32C32P1 整画布紧凑潜变量 + 线性 self-attention + Mix-FFN + Flow-DPM-Solver | 0.6B **9.6s**，单 A100、FP16、batch 1；论文 4K Figure 1/2 和 Table 14 相符 | 原版 16GB 笔记本 GPU 部署证据是 **1024²**，不是 4K 峰值显存；整套参数明显大于 0.6B |
| FLASH | HR 原图 + 编辑指令 → 4096² 编辑结果 | **FLUX.2 Klein Base 4B**；1K 适配合并后冻结，HR 注意力/FFN 用 rank-32 LoRA；LoRA 总参数、辅助编码器/VAE 参数未披露 | 同一 Transformer 内 1K 全局锚点 + HR 稀疏 Halo + 空间对应的 LR→HR 状态引导；28 步 | Direct R=3 **309.69s**；Progressive R=3,K=12 **215.31s**。含完整前缀、转换、推理，不含模型加载；GPU型号/峰值显存未核得 | 4B 是主干，不是两个独立 4B 编辑器；不把 rank 32 当作可训练参数数量 |
| BluePixel / Turbo | 4K 原图 + 指令 → 原生 4096²；非方图约保持长宽比 | 官方仓库 **9B** 双流+单流 DiT；Qwen3 文本编码器，DCAE-F64；辅助组件精确参数未知 | 原图 F64 编码后 64² latent；原图条件和噪声目标联合建模；SATP 蒸馏为 4 步；外层 Agent 可再调用/验证 | 论文单编辑模型 **8.7s**，单昆仑芯 P800 XPU、BF16、4 步；**不是完整 Agent 的总时间** | 当前官方 FP32 Transformer 文件约 **36.3GB**，VAE约2.7GB，BF16文本编码器约8.2GB；推荐80GB+GPU。INT8 Transformer约9.1GB；这些不是峰值显存 |
| MobilePicasso | HR 原图 + 指令 → 论文所称 4K 编辑结果 | 512² 编辑 SD1.5 U-Net **860M**；潜变量投影包含 **1.2M Tiny AE + 6K CNN**；SR U-Net和CLIP参数未核得，完整系统总量未知 | 512² 编辑 → 学习的 latent projection → ACPT 分块 SR → Tiny VAE 解码 | **42.0s**，Galaxy S23 / Snapdragon 8 Gen 2 NPU，完整流程；输入输出具体4K边长未在已读材料核得 | 论文测得 **1.15GB 峰值运行内存**；不能视为参数文件大小，也不据此推断量化精度 |

**数值呈现规则：**五种系统任务、硬件、采样预算和计时边界不同，本表不能排序成统一的“4K 最快/最好”。参数量、权重文件大小、驻留权重、峰值运行内存分别列。以参数量乘字节的理论权重估算不能代替实测显存。

### 2.2 Qwen-Image-HD：每次生成局部，但条件覆盖已经生成的全局历史

#### 执行架构

1. 固定目标画布为 4096²，划分为 4×4 个不重叠 1024² 块。
2. 为当前块构造文本条件、1024² 的历史画布缩略图、上方 1024×256 边界和左方 256×1024 边界；尚未生成的区域在历史缩略图中置白。
3. 通过共享画布坐标对齐局部目标、邻块和历史缩略图，避免各块各自从局部坐标零点解释内容。
4. 在当前块上执行 40 步扩散，生成结果写回完整 latent 画布，并更新解码后的历史条件。
5. 串行版逐行推进；Wavefront 版同时生成同一反对角线上的块，只能读取此前轮次。优化版叠加 CFG/sequence parallelism 及动态 GPU 分配。
6. 所有块完成后对完整画布做 VAE 解码；这不是先生成一张低分辨率完整图再交给外部 SR。

训练更新全部生成 Transformer 参数，冻结文本编码器和 VAE；不是 LoRA 轻量适配。1K latent 为64²、完整4K latent为256²；每次局部生成的图像 token 上限10,240，完整4K为65,536。这里的压缩来自有限历史表示与局部执行，同时依赖 f16 VAE。

#### 同任务、同骨干质量对照

| 4096² 方法；Table 4 | Q-Judger Overall ↑；Qwen-Image-Bench | NSE ↓；Nature-384 | 时间 |
|---|---:|---:|---|
| 同骨干 full-image SFT | 58.27 | 0.0316 | 660s / 1GPU；180s / 4GPU |
| HD Serial | **59.44** | 0.0124 | 520s / 1GPU；166s / 4GPU |
| HD Wavefront Opt.，Serial训练权重 | 58.52 | **0.0123** | 139s / 4GPU |
| HD Wavefront Opt.，Wavefront训练 | 58.26 | 0.0169 | 139s / 4GPU |

NSE 测窄带重复条纹，不是恢复原场景细节的保真指标。波前速度提升伴随 Overall 从59.44降至58.52；改为波前训练并没有恢复串行分数，因此不能把差距仅解释为训练/推理不一致。同骨干控制有助于排除“换了更强 backbone”的解释，但训练步数和累计GPU预算不同：HD20K步/966GPU·h，SFT6K步/4426GPU·h。

时间包含条件准备、采样、通信、历史更新和解码；排除加载、warmup、PNG保存。完整 GPU 型号、显存和HD主干参数未在已读一手材料找到。Qwen-Image-2.0底座报告Table1给出VAE79M+259M；底座另有Qwen3.5-9B Prompt Enhancer，但**HD没有核实把它纳入实测流程，不能擅自加进HD总量或时延**。

来源：HD [2611.32736v1](https://arxiv.org/html/2611.32736v1)，§3、§4.1、Table4、p15–16；底座 [2605.10730v1](https://arxiv.org/html/2605.10730v1)，§3、Table1、§3.3。HD首传2026-11-24；底座首传2026-05-11。

### 2.3 SANA：让整幅 4K 图进入较短的序列，再降低每步计算

#### 执行架构

文本通过 decoder-only Gemma 获取语义条件；训练时采用高压缩 DC-AE-F32C32，将图像映射到低空间分辨率、32通道的潜变量。生成时从噪声latent出发，Linear DiT以线性self-attention交换整画布信息，以text cross-attention注入语义，以3×3 depth-wise卷积Mix-FFN补局部建模，最后用DC-AE解码。NoPE表示该DiT不使用显式位置embedding，不等于系统没有空间信息。4K时4096/32=128，即16,384个图像token；相较f8加2×2 patchify的65,536个token减为1/4。

空间压缩、attention设计、采样器、kernel融合是不同优化维度。Figure2成本分解从469s基线，经压缩变41s，再到24s、21s、最终9.6s；不能把全部收益归于线性attention。

Table6明确590M/1604M为DiT参数。文本编码器Table9包含Gemma2-2B-IT=2614M、Gemma-2B-IT=2506M等比较；论文§2.3使用Gemma2家族，但**主结果每个checkpoint的精确encoder config本轮未逐一绑定**，所以不写一个精确“全系统参数”。DC-AE、textencoder、DiT要分列。

#### 质量证据与分辨率边界

| 方法；Table7；**1024²** | MJHQ-30K FID ↓ | GenEval ↑ | DPG ↑ |
|---|---:|---:|---:|
| PixArt-Σ 0.6B | 6.15 | 0.54 | 80.5 |
| SANA-0.6B | **5.81** | **0.64** | **83.6** |
| SANA-1.6B | 5.76 | 0.66 | 84.8 |
| FLUX-dev 12B | 10.15 | 0.67 | 84.0 |

这是1024²生成质量，不能与4K延迟拼成“4K质量全面优于FLUX”。4K原文主要是运行成本和视觉示例，本次未见同等完整4K量化质量表。Figure1、2及Table14一致给0.6B的4096²单A100 FP16延迟9.6s；Table7明确latency以batch1、20steps测，throughput用batch16，二者不可互换。4K Table14沿用同论文协议但未再独立列采样步数，不扩写为经过逐组件审计的端到端时间。

**原文冲突：**v3 Figure1给1.6B的4K延迟15.9s，Table14却给5.9，且该表表头写Latency(ms)而正文与Figure1为秒。主对照采用一致的0.6B=9.6s；1.6B暂不作为精确4K速度锚点。

部署Table5是1024²、笔记本GPU：FP16 .88s→W8A8 .37s，CLIP28.5→28.3、ImageReward1.03→.96；不是4K移动端结果，也不能称所有质量指标无损。原版16GB laptop GPU表明可运行的设备容量，不是经报告的4K峰值显存。

来源：[2410.10629v3 PDF](https://arxiv.org/pdf/2410.10629v3)、[HTML](https://arxiv.org/html/2410.10629v3)，§2–5、Figures1/2/5、Tables5/6/7/9/14；首传2024-10-14，读取v3(2024-10-20)。

### 2.4 FLASH：用 1K 编辑轨迹控制 4K，而 4K 原图持续提供细节条件

#### 执行架构

输入包括文本、1K噪声目标、1K干净源图、4K噪声目标、4K干净源图。1K分支保留原模型full attention，不读取HR分支，因此HR不能反向扰动1K轨迹。HR查询读取局部HR目标/源图Halo，以及空间对齐的1K噪声目标邻域；**HR不是直接读取LR源图来代替原生HR细节**。原生HR源图始终是条件。

1K适配器合并冻结；HR attention与FFN投影训练rank32LoRA。时间嵌入按分辨率分别对应、空间轴YaRN、parent-cell token排列和专用稀疏kernel是共同实现条件。主质量配置R3，4K Halo h12。Direct28步全程联合；Progressive先执行12步1K，取干净估计→RGB解码→resize→编码→重新加噪，再执行剩余16步联合推理。该转换只提供初始化，后续4K模型仍受源图、指令和1K编辑状态控制。

#### 可直接用的 4K 质量/时间表

| 方法；VINS-4KEval，509指令，4096² | HaarPSI ↑ | keep-region mSSIM ↑ | 时间，秒 |
|---|---:|---:|---:|
| 1K编辑 + FaithDiff SR | 0.3630 | 0.6578 | 87.04 |
| 1K编辑 + DiT4SR | 0.3512 | 0.6806 | 317.73 |
| VINS | 0.2426 | 0.4598 | 997.21 |
| FLASH Direct R3 | **0.4067** | **0.7621** | 309.69 |
| FLASH Progressive R3,K12 | 0.3775 | 0.7369 | 215.31 |

HaarPSI比较全图；keep区域指标排除全局编辑。论文明确这些source-output指标**不直接测指令完成率**，保留原图也可能提高相似度。编辑区mLPIPS也以源图为参照，不能单独当成任务成功。结论应是该协议的结构/保留区域保真更强，同时尚需独立指令成功评估。

正文Figure2另有R1单次forward dense17.33s→sparse4.13s、attention15.2s→.60s；不能与R3质量拼成同配置“25.3倍端到端加速”。主表为28步CFG4.0、batch1、禁用KVcache，计时不含加载；附录A.4明确progressive包含完整1K前缀和resolution transition。硬件型号、精确可训练参数、文件大小和峰值显存未核得。

来源：[2611.04416v1 PDF](https://arxiv.org/pdf/2611.04416v1)，§3.3–3.4、§4.1、Tables1–4、AppendixA.1–A.4(p14–15)。首传2026-11-03。准确题名：**Efficient and Faithful High-Resolution Image Editing with Sparse Cross-Resolution Denoising**；作者MaosenZhao、XianfangZeng、PengtaoChen、PengYe、GangYu、JiayuanFan、TaoChen。[官方仓库](https://github.com/FDUPeter/FLASH)本次访问失败，未据此声称没有代码。

### 2.5 BluePixel：原生高压缩整图编辑、少步蒸馏和外层 Agent 要分开

#### 模型执行架构

HR源图经DCAE-F64得到64×64×128潜变量；Qwen3抽取第9/18/27层语义特征；9B双流+单流Transformer对目标噪声和源图条件做联合attention；4步CPS采样；DCAE解码回4096²。默认pipeline约保持非方图比例，维度对齐64，bucket_area=4096²。可选VAE tiling是编解码阶段内存优化，不代表DiT采用Qwen式逐块自回归。

训练以F8→F32→F64适配避免一次跳到128通道造成失稳，之后进行质量SFT、ACE-LoRA/MOPD持续学习、reward优化和SATP蒸馏。SATP利用源图非编辑区域约束蒸馏目标，这是训练机制，**不能图解成运行时把源图背景硬粘贴到输出**。外层BluePixelAgent还有规划、工具分工、prompt改写、judge和有限重试；其模型总参数/总时间不包含在9B和8.7s中。

#### 模型质量、采样与评估协议

| VINS-4KEval，509任务，4K；Table7 | Instruction Adherence ↑ | Naturalness ↑ |
|---|---:|---:|
| FLUX.1 Kontext Dev + VINS | 4.23 | 4.70 |
| 论文BluePixel完整训练模型 | **4.52** | **4.70** |
| Nano Banana2.0 | 4.68 | 4.79 |

该表用ImgEditJudge；Detail列是前两项的平均值，**不应改写成直接测高频细节保真**。

| VINS-4KEval++共同2513案例；Table8 | Overall ↑ | Non-edited consistency ↑ | Success↑ |
|---|---:|---:|---:|
| GPT Image2 | 9.15 | 9.34 | 74.8% |
| Nano Banana Pro | 8.60 | 8.72 | 59.4% |
| BluePixel | 8.62 | 9.06 | 63.2% |

此处BluePixReward参与了训练/筛选/终评；BluePixel8个seed取均值并有prompt rewriting，外部模型每例一份输出。8.62与8.60无置信区间，不能把.02差距当稳定优势。论文报告单P800、BF16、4步8.7s；实际包括哪些I/O/warmup并未像Qwen表述完整，故写“作者报告每次4K编辑”，不擅自变成所有设备或全Agent端到端基准。

#### 新核验：公开发布包与论文模型不完全相同

- 官方GitHub当前README模型架构明确**9B**，不是FLASH的4B。
- HuggingFace当前Turbo卡记录FP32发布Transformer权重共36,314,324,992bytes；config的torch_dtype=bfloat16表示预期推理dtype，不表示文件已经是BF16。GitHub默认loader运行FP32Transformer，textencoder/latent使用BF16；请按实际调用代码确认转换，不把文件dtype、计算dtype混为一谈。
- README约36.3GB Transformer +2.7GBVAE +8.2GBBF16文本编码器，建议80GB+GPU；INT8 Transformer约9.1GB。权重大小不能直接当推理峰值显存。
- 2026-11-03更新声明Turbo为SATP蒸馏的**中间checkpoint，尚无额外post-training，RL继续优化计划中**。HF当前卡的v2是新Transformer权重，其他组件不变。论文Table7/8分数没有逐一绑定此Turbo或INT8权重；HF卡也明确该对应缺失。
- 2026-11-17发布INT8；没有独立量化质量表时，只能说官方声称轻微损失，不能把论文分数填到INT8行。

原始链接与定位：

- [论文2610.19882v1](https://arxiv.org/pdf/2610.19882v1)，§3.1.1–3.1.3、§3.2、Tables7/8(p19)；首传2026-10-14。
- [官方GitHub](https://github.com/vivo/BluePixel)，Model Architecture、Memory Optimization、Updates、Inference Pipeline；截至2026-12-02读取。
- [Turbo官方权重卡](https://huggingface.co/openvivo/BluePixel-Turbo)，Model Versions、Benchmarks及torch_dtype说明；
- [Turbo-INT8官方权重卡](https://huggingface.co/openvivo/BluePixel-Turbo-INT8)，
- [推理脚本](https://github.com/vivo/BluePixel/blob/main/vins_infer.py)为仓库可见入口，本次没有逐行审计所有时间边界。

### 2.6 MobilePicasso：低分辨率完成语义修改，再以移动友好的 SR 放大

#### 执行架构与容量

512²编辑阶段使用SD1.5U-Net(860M)和CLIP文本条件；完成编辑的latent通过学习投影进入SR latent空间，再由diffusion SR做ACPT分块，TinyVAE输出4K。投影组件为1.2M TinyAE和6K CNN，附录B说明TinyAE冻结、训练轻量CNN。SR模型引用Noroozi等2024，本次未核得其实际加载版本的参数量，不能把860M当整个系统，也不能把1.2M+6K当完整执行器。

ACPT通过邻块真实上下文padding降低重叠冗余。这里的邻域是上采样/生成过程的latent，**没有像FLASH那样明确把原始HR源图作为高分辨率阶段的独立细节条件**。因此本方案的编辑成功和放大画质，不能自动证明保留了原始4K图中的细字/纹理。

#### 质量证据和主收益来源

| LIU4K的4K图像；Table5；SR/tiling质量 | PSNR ↑ | SSIM ↑ |
|---|---:|---:|
| 50% overlap | 19.78 | .5470 |
| 0% overlap + reflect padding | 19.34 | .5277 |
| ACPT，0% overlap | **19.73** | **.5389** |

ACPT接近50%重叠，但并未超过；这些是该SR/tiling实验的像素指标，不等同完整指令编辑质量。不要沿用“19.73/19.78=99.7%质量”这种对dB取比例的解释。

| 手机端Table4执行链消融 | 时间 | 峰值内存 |
|---|---:|---:|
| 50%重叠分块编辑基线 |2340s|1.06GB|
| 改ACPT，0%重叠 |749s|1.15GB|
| 再采用512²编辑+SR的hybrid pipeline |48.8s|1.15GB|
| 再用learnable latent projection |42.0s|1.15GB|

主收益是把昂贵语义编辑移到512²；ACPT与projection解决另外两种成本。表中55.8倍是手机50%重叠基线到完整MobilePicasso，不是对所有4K方法的通用加速。设备GalaxyS23/Snapdragon8Gen2NPU；42s为作者定义的end-to-end。197s、76.2GB另属A100直接4K编辑基线，不能与手机形成同硬件比较。论文运行精度、各阶段采样步数与具体4K像素边长本次未核得，保留空值。

来源：[2510.06295v1 PDF](https://arxiv.org/pdf/2510.06295v1)，§3.1、Figure2、§4.1、Tables3/4/5、AppendixA.2/A.3/B；首传2025-10-07。标题**Efficient High-Resolution Image Editing with Hallucination-Aware Loss and Adaptive Tiling**。

### 2.7 AnyStitch：几何条件与空间自回归的大画布拼接

Canonical：[arxiv-2611.37898](../papers/arxiv-2611.37898.md)；主survey仍为[多参考场景控制](multi-reference-executable-scene-control.md)，这里仅补跨任务系统比较。作者Zixuan Chen、Lingen Li、Junhao Zhuang、Ruikang Li、Tianfan Xue；已核验arXiv v1首传2026-11-27。此前TOG出版日期线索未由出版方读回，最早日期不因此前移；first_covered仍为null，不把本次补核当首次发现。

**机制。** 多视图与目标投影→DA3估计深度/位姿→分别使用局部深度与中值深度的head-split projected RoPE→在目标画布局部窗口生成→读取既有重叠history继续扩展。不先硬扭曲输入patch图像特征，几何进入坐标与attention的位置联系。离线来自3DGS场景渲染配对和几何监督，含GT overlap memory模拟；不要求Agent控制层。

| 字段 | 原文条件 |
|---|---|
| 基础模型 | FLUX.2 klein9B主干；rank32 LoRA；DA3与辅助模块另计，精确系统参数未披露 |
| 执行 | 40采样步，窗口1024×1024、stride768，25% overlap；空间自回归 |
| §5工程限制 | 2K输出约5分钟、40GB，单A800-equivalentGPU；不是4K消费端实时 |
| Table4另一计时 | 测试平均分辨率3337×1586；1024窗口/768步幅，7.2分钟。不能与§5的2K约5分钟拼为同一测试点 |
| Table1估计几何 | AnyStitchSyn合成测试、DA3几何、共同有效非黑区：SSIM0.8061/LPIPS0.3200；RopStitch为0.7487/0.5052 |
| Table3 GT几何消融 | vanilla13.71dB→projected inputs20.72→HPRoPE21.39；可靠几何贡献主要初始收益，最终增量0.67dB只在该条件成立 |
| 数据与失败 | 950个3DGS场景产生2192训练对，三种投影；测试100对/50场景。动态密集人群仍有重影、复制；合成GT不等于真实所有细节都有保证 |

对SR的联系是**综合推断**：额外已观测细节、几何对应和历史状态可协同组织大图，错误对应也会传播。没有把AnyStitch评测等同SR，也未将其主主题从T01搬到T03。

来源：[原文v1 §3–5、Tables1/3/4](https://arxiv.org/html/2611.37898v1)、[项目](https://cecret3350.github.io/AnyStitch/)、[DOI入口](https://doi.org/10.1145/3842587)。本轮原文选段核验，未运行代码。

## 3. 跨域执行机制的图解依据

### 3.1 整画布潜变量压缩：SANA 与 BluePixel 的共同结构

“4K 像素画布 → 压缩表示 → 扩散主干 → 解码”对应计算表示的变换。SANA F32/P1 对应 128² 图像 token，BluePixel F64/P1 对应 64² 图像 token。BluePixel 额外编码源图作为条件；SANA 文本生成没有源图条件。线性 attention 是 SANA 的具体选择，4 步 SATP 是 BluePixel 的具体蒸馏机制。二者支持压缩表示这一可迁移思路，但任务条件和训练机制不同。

### 3.2 有限历史协调局部生成：Qwen-Image-HD

4×4 画布中，当前块同时接收已经生成画布的缩略图和上/左邻块边界。缩略图承载全局历史，边界承载局部连续性；它们是两类互补信息。Wavefront 让同一反对角线上的块并行执行，同轮生成的块不能互读。该系统有条件协调各块，不是独立生成后拼接，也不是将低分辨率完整图交给外部 SR。

### 3.3 语义与细节分工：FLASH 与 MobilePicasso

FLASH 在同一 Transformer 中维护 1K 全局编辑轨迹和 4K 局部状态，原生 4K 源图直接进入 HR 分支，1K 状态引导 HR 更新。MobilePicasso 则串联 512² 编辑、latent projection 与 ACPT SR；已核验方案中源图进入低分辨率编辑，没有确认独立 HR 源图细节旁路。二者都把主要语义修改放在较低分辨率，但源图控制路径、联合或串联执行以及训练方式不同。

**图像证据口径。**效果对照应来自原论文同一案例，并保留来源、倍率、裁剪区域和任务条件。示意照片不能作为 baseline 或方法输出证据。缺少相同输入、同硬件或同任务条件时，机制图与带条件数值表能表达已核验差异，不能替代统一实测。

## 4. 基于现有证据的综合判断

1. **当前已经有“几秒完成一张 4096²”的可运行或论文系统，但不是一个统一配置。**OP4KSR 用更强压缩保留整图上下文；Kandinsky 用分块、预计算、编译与量化。二者分别承担 token 压缩伪影和分块全局一致性的代价。
2. **生成式高分辨率画质已经从“有没有纹理”走向“纹理放在哪里、是否可信、全局是否一致”。**MagnifiQ、DreamSR 的文字/上下文路由有意义，但原表也显示部分感知得分或人类偏好改善伴随参考相似性下降。只有任务与评价条件对齐才谈画质优劣。
3. **参数量和单步数已不能单独预测工程成本。**MagnifiQ 的 caption 占 243/393 s；SeedVR2 的旧设定 VAE 占超过 95%；FlashVSR+ 用轻解码与缓存管理推进消费级 GPU 可运行性；Kandinsky 同一权重仅编译策略就改变时间和数值一致性。完整组件与计时范围应共同记录，未知参数保持未知。

## 5. 仍待补核的证据

| 任务组 / 系统 | 未核验内容 | 对现有结论的限制 |
|---|---|---|
| OP4KSR | 主干/全系统/LoRA 参数；表 5 精度与逐组件计时边界 | 5.75 s 保留为作者指定硬件与分辨率的时间，不升级为完整部署成本 |
| Kandinsky ImageSR 2.0 | 最早公开日期；逐组件参数；与其它系统统一的 SR 质量基准 | 不把模型卡读取时间当首发日期，不用文件大小或优化一致性 PSNR 补质量排名 |
| MagnifiQ | 包含 captioner 的完整参数与峰值显存；精度；CFG 实际分支调用口径 | 3.61B/18.0 GB 与 393 s 的组件边界不同 |
| DreamSR | 可运行源码、config、权重；全部参数；4K 全链路时间与峰值显存 | 论文提供方法和实验，当前仓库公开状态尚不足以验证完整工程流程 |
| FlashVSR+ / SeedVR2 | 完整管线参数；FlashVSR+ 图 6 各档精确 H×W 和精度绑定；SeedVR2 generator-only 计数与各辅助模块拆分 | 不用 1.3B 与 3B/7B 型号直接计算系统规模或成本倍数 |
| Qwen-Image-HD | HD 主干/完整系统参数、GPU 型号、峰值显存与发布权重大小 | 不继承旧 Qwen-Image 参数，也不把底座 prompt enhancer 自动计入 HD 流程 |
| SANA | 主结果 checkpoint 的精确 Gemma 配置；DC-AE 参数；4K 计时逐组件范围；1.6B 速度原文冲突 | 主速度锚点保留一致的 0.6B 结果；不以 1024² 质量填充 4K 质量空缺 |
| FLASH | rank-32 LoRA 总增量；辅助编码器/VAE 参数；GPU 型号、文件大小、峰值显存；仓库可用状态 | 访问失败不等于没有代码；保真指标不能独立代表编辑成功 |
| BluePixel | 当前 Turbo/INT8 各 checkpoint 质量；实际峰值运行内存；完整 Agent 延迟 | 论文完整模型分数不能直接写到中间 Turbo 或量化包名下 |
| MobilePicasso | 实际 SR checkpoint 容量、量化精度、各阶段步数、具体 4K 边长 | 860M 仅是编辑 U-Net；42.0 s 的适用范围按作者手机端完整流程保留 |

AnyStitch补齐了几何条件/空间自回归接口，Mobile AI补齐了移动重建基线；两者均沿用已有canonical身份和首覆盖记录。
