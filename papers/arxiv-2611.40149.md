---
canonical_id: "arxiv-2611.40149"
title: "UniHDR: Universal HDR Reconstruction from a Single Image"
authors: "Xiaopan Chu; Guanzhou Ji; Zheng Zheng"
first_public: "2026-11-29"
first_public_note: "arXiv首传日期已核；不将会议年份或当前版本日期作为首传。"
publication: "arXiv preprint; Northeastern University"
current_version: "v1"
first_covered: "2026-12-02"
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
independent_replication: "not_performed"
event: "backfill"
primary_theme: "T03"
secondary_themes: ["T01", "T02", "T04", "T05", "X01"]
system_roles: ["执行", "训练", "评价"]
map_change: "Boundary refinement"
verdict: "PROBE"
source_url: "https://arxiv.org/abs/2611.40149v1"
legacy_coverage_note: "2026-12-02日检记录已含UniHDR/2611.40149待核候选；本轮是补审、建卡和地图接入，不能标为此前完全漏发现或12月6日新公开。"
---

# UniHDR: Universal HDR Reconstruction from a Single Image

## 一句话与裁决

**技术命题：** Qwen图像编辑DiT+LoRA；先两步生成估iCRF，将未饱和输入线性化为latent锚；按估计噪声确定最后K步解除锚定；同模型处理普通图/全景。

**PROBE：** 最值得保留的是错误测量约束的反证与输入可靠性接口。SI-HDR约29%场景启用锚，panorama约98%，总榜收益不可全归因锚定；B200约10秒且未知曲线需额外步骤，无手机部署证据。

## 身份、时间与核验范围

作者：Xiaopan Chu; Guanzhou Ji; Zheng Zheng。最早公开：2026-11-29；发表/收录：arXiv preprint; Northeastern University；本轮查验版本：v1。

2026-12-06重新读取原始材料，证据级别为`selected_sections_checked`；不把下载全文等同逐页审查，不把作者实验称为独立复现。2026-12-02日检记录已含UniHDR/2611.40149待核候选；本轮是补审、建卡和地图接入，不能标为此前完全漏发现或12月6日新公开。 历史回填与首次建卡均不占新研究通知名额。

## 问题、目标与系统合同

**目标定义：** 用一套模型处理普通透视图和完整LDR全景，在缺失区生成并对可靠观测区施加噪声自适应约束；输出相对于输入饱和阈值的scene-linear HDR。

**输入/输出：** 单张8bit LDR透视图或360°全景，输入派生的VLM描述；不依赖GT提供推理曲线。输出HDR，不是绝对辐亮度标定，也不是HDR视频。

**离线数据与监督：** Qwen-Image-Edit-2511 20B DiT，rank64 LoRA；冻结encoder/text模型，微调VAE decoder。约86580配对样本；10k步LoRA加1000 DRaFT更新，8张B200。核心收益不只来自锚定；需分开数据、20B先验与训练目标。

**在线执行与控制：** 两步无锚生成估计HDR，并按输入亮度分箱拟合单调iCRF；未饱和输入线性化后编码为锚。十步主Euler采样在前T−K步重置已知区latent，输入噪声决定最后K步释放；干净输入K=0可像素paste-back。通常十二次transformer评估，“one pass”仅指同一canvas。

**反馈/Agent层：** 本文按已发表固定模型或采样规则执行；本轮未发现并核验在线Agent搜索闭环，不将语义条件、曝光mask或迭代采样自动命名为Agent。

## 前序与竞争关系

原文§2明确引用RePaint/Blended Diffusion的逐步已知区替换、Differential Diffusion的提前解除，以及Sagiri的clipped-input latent replacement；作者承认共享逐步blend形式。增量在linearized-input锚与传感器噪声控制持续步数。原文同时将LEDiff后验blend列为前序，不能把已知像素约束本身当新思想。

## 原文证据及实际支持的结论

§3/4/补充D/Table4/7/8：SI-HDR181场景、117PolyHaven+150Laval全景path-traced spheres、46自采bracket场景；clean paste-back强、noise时差；错误sRGB锚显著损害panorama；20B模型约10s/B200。

这支持论文在所述输入、数据与预算下的局部结果；显示偏好、感知距离、像素保真与下游任务效用分别解释。若评价拟合GT尺度/CRF，则该步骤属于离线审计，不应偷偷进入在线输入合同。

## 最强替代解释、失败边界与强基线

SI-HDR只有29%场景启用锚（强噪声），总榜领先不能全归锚定；camera曲线和oracle曲线仍有明显差距；全局CRF不足表示local ISP；高光生成非唯一真值、无手机时延。

**最小判别实验：** 固定模型/训练数据，对比无锚、简单paste-back、错误sRGB、估计iCRF、已知iCRF；按噪声强弱及裁剪区域报告保真与高光radiance error。此实验先回答约束是否正确，再讨论搜索/评价器。

高光完全裁剪后的数值与结构不能仅凭一张输入唯一辨识。生成内容、相对HDR重曝光、显示HDR交付与绝对scene-radiance测量是不同主张；本卡按本文实际合同判断，不借高NR-IQA分数升级到物理保真。训练步骤、单模型时间与完整端到端时间分别记录。

## 地图位置与行动

- 主主题：T03；次连接：T01 / T02 / T04 / T05 / X01。
- 系统角色：执行 / 训练 / 评价。
- 地图变化：Boundary refinement；事件为历史补齐/边界修正，不是本轮新增公开论文。
- 总览：[2024–至今HDR地图](../HDR/HDR_Papers_and_IQA.md)。
- 主问题相关综合：[canonical survey](../surveys/blind-video-inverse-tone-mapping.md)；详细论文事实保留本卡，专题只维护路线与接口。
- 项目状态：文献支持与设计建议；未读取私人实验记录，不声称用户已实现或已实测。

## 决定性反例与成本合同

原文Table 4全景PU21-PSNR：无锚29.65；固定错误sRGB锚23.75；自估iCRF锚32.57；oracle曲线35.90。错误硬约束比不约束更差；当前曲线估计距oracle仍明显。SI-HDR的传感器噪声使许多场景自动释放约束，不能用全局均值单独证明锚定模块普适优越。

原文Table 7的均值8.2秒包含部分已知曲线情形，未知曲线约10.2秒；一般叙述按B200约10秒/图。20B主干、VLM描述、VAE及输入读取不能混写成手机完整链时延。渲染验证用117个新PolyHaven与150个留出Laval环境图对漫反射/银/镜面球做path tracing；这是下游照明任务证据，并非独立复现。另有46组自采bracket及662张RAW噪声标定。

本卡首次覆盖依据：[2026-12-02候选记录](../archive/PAPER_WATCH_2026-12-02_daily.md)。

## 原始来源

- [论文原始材料](https://arxiv.org/abs/2611.40149v1)。
- 核验位置：§3/4/补充D/Table4/7/8：SI-HDR181场景、117PolyHaven+150Laval全景path-traced spheres、46自采bracket场景；clean paste-back强、noise时差；错误sRGB锚显著损害panorama；20B模型约10s/B200。
- 未完成：全部版本逐表差异、独立复现、未在原文覆盖的跨设备/长时序和完整部署成本。以上缺口不替代已核局部证据。
