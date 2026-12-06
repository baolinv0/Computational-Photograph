---
id: "arxiv-2407.13309"
title: "Exposure Completing for Temporally Consistent Neural High Dynamic Range Video Rendering"
authors: "Jiahao Cui; Wei Jiang; Zhan Peng; Zhiyu Pan; Zhiguo Cao"
affiliations: "Huazhong University of Science and Technology（论文首页）"
alias: "NECHDR"
earliest_public_verified: "2024-07-18"
publication: "ACM Multimedia 2024"
source_version: "v2 (2024-08-04)"
first_covered: null
first_canonical_card: "2026-12-06"
checked_on: "2026-12-06"
verification_scope: "selected_sections_checked"
event_type: "backfill"
decision_key: "temporal-exposure-completion"
verdict: "GO-E"
primary_survey: "HDR/HDR_Papers_and_IQA.md"
source_url: "https://arxiv.org/abs/2407.13309"
---

# Exposure Completing for Temporally Consistent Neural High Dynamic Range Video Rendering

目录：[快速回忆](#快速回忆) · [技术方案](#技术方案) · [原文证据](#原文证据) · [历史与关系](#历史与关系) · [证据边界](#证据边界) · [地图与判断](#地图与判断) · [核验记录](#核验记录) · [References](#references)

## 快速回忆

**技术一句话：**把交替曝光造成的缺失曝光显式插值补齐，并让曝光补齐与 HDR 渲染的两个解码过程相互提供信息。

**旧方法→新增机制：**从单纯把邻帧对齐到参考帧，改为先形成参考时刻所缺的曝光候选；中间候选与 HDR 渲染相互耦合，而不是两个完全独立步骤。

**记忆锚点：**交替曝光的缺口首先是“这个时刻没拍到另一曝光”；插值是在生成候选，融合是在选择候选。

## 技术方案

**输入、输出与目标：**输入为双曝光或三曝光交替 LDR 视频窗口，输出参考时刻 HDR。插值曝光是模型推断候选，不是同一时刻真实拍摄的图像。

**离线数据/训练：**用曝光补齐和 HDR 目标联合训练耦合解码器；消融分别考察 exposure completing、HDR rendering、解耦组合和相互耦合。

**在线推理：**交替曝光邻帧 → exposure completing decoder 与 HDR rendering decoder 互馈 → 融合输入、插值候选和粗 HDR → HDR 视频。线上无需 GT；仍需未来邻帧时，窗口等待应加入时延。

## 原文证据

以下均为[原论文](https://arxiv.org/abs/2407.13309)作者报告，按所列版本选段核验；不是独立复现。

| 原文位置 | 可支持的判断 | 条件与边界 |
|---|---|---|
| 主文 Table 3 | EC-only、HR-only、解耦和耦合的对照支持两任务交互价值 | 不能只把完整模型提升归于 interpolation 名称 |
| 补充 Tables 4–5 | 报告 HDR-VDP-3、PU 域指标和 ForVideoVDP 等补充评价 | 扩大到时序/感知证据，但仍受既定测试数据与显示参数约束 |
| 方法与图示 | 最终输出由多类候选融合形成 | 插值候选可错误，融合权重的选择也可能失败 |

## 历史与关系

与 HDRFlow 竞争于交替曝光视频重建的执行结构。ApexHDR §4.5 明确说明继承 NECHDR 的 encoder/decoder，并增加参考锚定的 cost volumes 与跨曝光去噪；这项继承有原文依据。LRHDR 官方实现也显式补缺曝光，但其主文尚待读取，不继承其比较数字。

## 证据边界

显式候选改善可解释分工，却不自动解决可达性：严重遮挡、快速运动、所有输入共同饱和时，插值没有新增真实信息。逐帧/窗口测试不能替代长时间真实相机视频的稳定性和部署证明。

## 地图与判断

主 T01；次 T03/X01；角色=执行、训练。变化=New route（相对于直接对齐融合）+ Supporting evidence。

GO-E：保留为时间曝光补齐路线的核心锚点。把后续论文的改进拆成候选形成、候选清理与候选融合，避免只比较总体分数。

主技术综合复用 [HDR 文献地图与评价](../HDR/HDR_Papers_and_IQA.md)；GT 构建条件复用 [HDR 数据 taxonomy](../HDR/HDR_Data_Taxonomy.md)。本卡描述公共文献，不推断私人项目已实现或已实测状态。

## 核验记录

- 核验日期：2026-12-06；范围：方法、Table 3 与补充 Tables 4–5；未独立运行。
- 日期与版本：首公开与版本日期来自原 arXiv abs 的 Submission history；没有将会议年份替代首公开年份。
- 覆盖历史：本轮为 2024—2026 HDR 历史调研建立卡片；无已核验精确旧覆盖日时 first_covered 留 null，first_canonical_card 单独记载。
- 本轮归档类型：`backfill`；同一稿件因补读而加深认识，不自动成为 `material_update`。
- 原始证据：论文首页核对作者/机构；arXiv abs 核对可访问的 submission history；正文选段支撑机制、数据和计时边界。

## References

- [原论文与版本历史](https://arxiv.org/abs/2407.13309)
- [原始 PDF](https://arxiv.org/pdf/2407.13309)

