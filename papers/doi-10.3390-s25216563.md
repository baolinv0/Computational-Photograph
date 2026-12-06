# Development of 3D-Stacked 1Megapixel Dual-Time-Gated SPAD Image Sensor with Simultaneous Dual Image Output Architecture for Efficient Sensor Fusion

目录：[快速回忆](#快速回忆) · [输入输出与控制](#输入输出与控制) · [作者证据与同模式成本](#作者证据与同模式成本) · [前序、替代解释与关系](#前序替代解释与关系) · [失败边界与行动](#失败边界与行动) · [日期与核验范围](#日期与核验范围) · [References](#references)

- **id**：doi-10.3390-s25216563
- **authors**：Kazuma Chida; Kazuhiro Morimoto; Naoki Isoda; Hiroshi Sekine; et al. (Canon)
- **publication**：IISW 2025-06前作；Sensors 2025-10-24扩展
- **source URL**：https://www.mdpi.com/1424-8220/25/21/6563
- **earliest_public_verified**：null（精确最早公开日未定位，时间窗口见正文）
- **source_version**：Sensors 25(21),6563
- **first_covered**：2026-12-06；本轮回填日期；两库标题/别名及registry检索未找到更早覆盖记录。
- **checked_on**：2026-12-06（Asia/Shanghai）
- **verification_scope**：selected_sections_checked；重新读取原论文选节与官方材料；作者结果，未独立复现。
- **topic**：主 T01；次 X01 / T03；硬件边界分支
- **system_roles**：采集、执行、部署
- **map_change**：Engineering maturity + Boundary refinement
- **decision_key**：dual-time-gated-spad-hdr-mode-bound-measurement
- **verdict**：GO-E；价值以本卡成立条件为限。
- **archive_event**：backfill。历史研究回填，不作为本轮新发布通知；GitHub/alphaXiv实际同步状态由registry记录。

日期说明：一手期刊说明为IISW2025-06-02至05前作扩展，未定位确切首次全文公开日，故first_public=null而非猜6月2日。

## 快速回忆

**一句技术命题**：在同一SPAD阵列中放两路时间门/存储，使两路图像共享视场、分辨率和帧时序，并利用光子计数响应扩展HDR测量。

**旧→新**：SPAD与双时间门已有前序；本文的工程证据是5µm、约1MP的3D堆叠芯片与双输出模式。IISW2025会议稿到Sensors期刊稿是同源扩展，不当两篇独立证据。

**记住**：119.5dB和1314.7fps属于不同模式，不能拼成一个运行点。

## 输入输出与控制

输入为光子事件；双时间门与两个像素内存储输出共享几何/时序的两路图像。该结构减轻跨传感器图像对齐负担，也能服务RGB-D；HDR采用single-recharge的pileup响应，仍需正确的响应与噪声解释。

这是硬件与标定系统，不是以HDR图像GT监督训练的生成器。离线审计基于实测响应、噪声和器件特性；在线控制包括门控、充电、读出及累加设置。没有Agent控制或普通手机ISP软件迁移证据。

## 作者证据与同模式成本

原文§2–3、Table1–2重新核验；作者芯片为1020×1020、5µm像素。

| 指标 | 必须同时保留的条件 |
|---|---|
| 119.5dB DR | 10bit聚合图、20.54fps；由实测响应与暗随机噪声计算 |
| 1314.7fps | 另一4bit×2输出模式 |
| 1053mW | §3.5饱和照明、dual-recharge条件的芯片功耗 |

这些不能拼成单一“119.5dB@1314fps、约1W整机”。数据不公开，属于作者芯片测量而非独立复验；尚无消费级手机运行合同。

## 前序、替代解释与关系

期刊明确引用IISW2025同源前作并标为扩展。与[Event Cameras Meet SPADs](arxiv-2404.11511.md)跨传感融合是互补设计层：本工作优先解决同阵列输出接口，后者利用不同传感器信息。

**最强替代解释**：聚合时间、位深、噪声口径与响应非线性变化都能改变DR/fps指标，不能只将收益归到双门控。有效对照须固定光照、输出精度、累加时间和功耗模式。

## 失败边界与行动

HDR响应标定、光子计数统计与pileup修正有适用范围；单芯片共享几何不代表所有RGB-D或动态场景误差消失。厂商芯片研究也不等于已进入手机、达到量产成本或具备开放复现资源。

**行动**：GO-E，保留真实硬件证据与跨模式数字审计；只在可用传感器/样片条件下考虑验证。关联CameraPaper作Canon公司署名元数据，本卡是唯一技术正文，避免双仓库复制。

## 日期与核验范围

Sensors正式稿发表于2025-10-24，DOI已核。其说明更早IISW稿发表于2025-06-02至05会议，但本轮未定位首次全文公开的精确日，因此earliest_public_verified为null并保留该时间窗口；不能猜6月2日。未逐项比较会议稿与期刊稿，不触发Update。

## References

- [Sensors原文：§2–3及Table1–2](https://www.mdpi.com/1424-8220/25/21/6563)
- [DOI](https://doi.org/10.3390/s25216563)
- [IISW2025前作DOI（期刊明确引用）](https://doi.org/10.60928/p3m1-o0rz)
- [HDR总地图](../HDR/HDR_Papers_and_IQA.md)
- [同模式成本比较](../surveys/mobile-isp-and-event-hdr-efficiency.md)
