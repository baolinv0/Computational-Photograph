---
id: "arxiv-2612.03783"
title: "MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation"
authors: "Jianfeng Ding; Linfeng Tang; Hao Zhang; Xunpeng Yi; Muhang Cheng; Huabing Zhou; Zhongyuan Wang; Jiayi Ma"
affiliations: "Wuhan University / Wuhan Institute of Technology（论文首页）"
alias: "MELD / Large-Model Teacher Projection / Joint-Exposure Grid Fusion"
earliest_public_verified: "2026-12-02"
publication: "arXiv 2026"
source_version: "v1"
first_covered: "2026-12-06"
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_and_supplement_checked"
event_type: "backfill"
decision_key: "teacher-projected-mef-and-native-affine-rendering"
verdict: "GO-E"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2612.03783"
---

# MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**离线让大模型决定融合外观，再把教师结果投影成原始双曝光像素可渲染的监督，在线只预测小网格并在原分辨率执行局部仿射融合。

**旧方法→新增机制：**把教师的外观判断、PGT 的可渲染约束、学生的缩略图控制和原分辨率执行分开；系统增量在监督构建与执行表示。

**记忆锚点：**教师决定想要的外观，投影决定源像素能支持的监督，学生只学习低成本执行。

## 技术方案

**输入、输出与目标：**输入为两张曝光 RGB 图；输出用于观看的 MEF 融合图。GPT-Image-2 教师生成显示外观目标；投影后的 reference 仍是显示 PGT，不是线性场景 radiance 或绝对亮度 GT。在线状态包含 256×256 缩略图的语义/光度特征与原图像素。

**离线数据/训练：**教师生成外观 → 配准 → 用可靠像素、Cauchy 稳健损失及平滑约束拟合双曝光 low-rank bilateral grids → 在 native 分辨率重渲染 PGT → 训练带冻结 CLIP RN50 的语义网格预测器。训练集含 473 个 SICE 与 802 个 MEFLUT 样本；40 个验证样本。

**在线推理：**双曝光缩略图 → CLIP＋光度预测器 → 16×16 空间网格、8 个亮度 bins、rank 4 → 双曝光亮度查表 → 对 [RGB_under, RGB_over, 1] 应用局部 3×7 仿射矩阵 → native 分辨率融合。大模型教师不在线；本工作没有在线 Agent 搜索。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2612.03783)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| §§3–4 / Table 3 | 同学生结构下，投影后 native PGT 优于直接教师图监督；比较网格表示与语义模块 | 证明目标/表示对本文任务有效，未直接证明真实物理保真 |
| Table 4 | 以 projected teacher reference 计算 PSNR/色差等对照 | 是对自家 PGT 的拟合；不应写成 radiance 恢复精度 |
| 主要 benchmark / S1 | SICE 56 测试（有 2 个排除）、MEFLUT 155、MEFB 100 | 大量 NR/感知/美学/融合指标；未见独立人类偏好验证 |
| Table 6 / S2 | RTX 3090，10 对 SICE，batch 1，decoded CPU RGB→CPU RGB：长边 1024/2048/4096 为 9.80/21.04/67.70 ms；native 平均 22.66MP 为 151.73 ms | 排除文件 I/O 与模型加载；这比 GPU-only fusion 计时更完整，但仍非手机实测 |

## 历史与关系

与 UltraFusion 的联系是把“外观由生成先验决定”移到离线目标构建，再限制在线执行器；没有核实直接继承。与常规 HDR radiance fusion 共享曝光输入，任务目标不同。与 IQA Map 的关系主要是 Q3/Q4 的目标/偏好和 H1 的真值有效性；不是用 NR 指标证明 Q1 物理保真。

## 证据边界

投影可降低教师几何漂移，但空间变化的仿射系数和 bias 不是严格无幻觉定理。教师偏好、较强语义编码、目标构建和表示容量共同影响结果。部分基线使用 static branch、关闭配准，不能推出大运动条件下优胜；完整教师生成成本与学生推理成本须分开。S2 同边界的 MEFLUT 计时不能替代所有方法在最佳实现下的端侧排名。

## 地图与判断

主 T02；次 T05/X01/T04/T01；角色=目标、数据、执行、训练。变化=Bridge + Engineering maturity + Boundary refinement。

GO-E：保留为“教师外观→可渲染 PGT→原分辨率受限执行”的系统证据。首次进入本轮地图为 2026-12-06，但此轮是用户请求的历史调研/backfill，不计新的日常研究通知。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：§§3–4、Tables 3–6、补充 S1/S2 选段；未运行作者代码，未独立重建 PGT。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：首次覆盖按已知记录记为 2026-12-06；本轮事件为 backfill，不生成日常新增通知。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2612.03783)
- [原始 PDF](https://arxiv.org/pdf/2612.03783)

