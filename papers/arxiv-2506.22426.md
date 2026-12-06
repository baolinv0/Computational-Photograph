# Single-shot HDR using conventional image sensor shutter functions and optical randomization

目录：[快速回忆](#快速回忆) · [输入输出与监督](#输入输出与监督) · [作者证据与成本](#作者证据与成本) · [前序、替代解释与关系](#前序替代解释与关系) · [失败边界与行动](#失败边界与行动) · [References](#references)

- **id**：arxiv-2506.22426
- **authors**：Xiang Dai; Kyrollos Yanny; Kristina Monakhova; Nicholas Antipa
- **publication**：ACM TOG 44(5), 2025；SIGGRAPH 2026 presentation不是新首发
- **source URL**：https://arxiv.org/abs/2506.22426
- **earliest_public_verified**：2025-06-27
- **source_version**：v2, 2025-09-12
- **first_covered**：2026-12-06；本轮回填日期；两库标题/别名及registry检索未找到更早覆盖记录。
- **checked_on**：2026-12-06（Asia/Shanghai）
- **verification_scope**：selected_sections_checked；重新读取原论文选节与官方材料；作者结果，未独立复现。
- **topic**：主 T01；次 T03 / X01
- **system_roles**：采集、执行、部署
- **map_change**：New route + Engineering maturity
- **decision_key**：hdr-single-shot-optical-randomization-observation-gain
- **verdict**：GO-E；价值以本卡成立条件为限。
- **archive_event**：backfill。历史研究回填，不作为本轮新发布通知；GitHub/alphaXiv实际同步状态由registry记录。

日期说明：arXiv v1早于TOG 2025-09-10在线发表；2026会议展示不能另计新论文。

## 快速回忆

**一句技术命题**：用商用快门产生空间曝光差，再把相邻场景光线打散到不同曝光位置，以已标定逆问题恢复HDR。

**旧→新**：空间变化曝光早已有研究；本文结合普通传感器的global-reset rolling-readout（GRR）快门与光学随机化，减少专用像素曝光电子设计需求。真正增量是可搭建的光学—传感—反演系统。

**记住**：新增物理观测本身就有价值；这个前序使用TV，而不依赖扩散才取得HDR结果。

## 输入输出与监督

输入是一幅经随机光学映射、各行曝光不同的传感器观测，以及曝光、空间映射和响应标定。输出为线性HDR估计。普通单LDR中全被裁掉的亮部，与这里被部分短曝光位置测到的亮部，信息条件不同。

离线包括光路与前向模型标定；该反演方法使用总变差（TV）等正则，不以大规模配对网络训练为必要条件。模拟用SI-HDR等可得真值审计；真实原型用Sony IMX226与光纤/relay optics，真实动态样例和模拟GT不能混为一类证据。具体对照采集协议未逐个独立复现。

在线：场景→随机光学映射→GRR行曝光编码→识别有效/饱和观测→数据一致反演→HDR。控制变量在传感器快门、光学映射及曝光范围；无Agent控制层。

## 作者证据与成本

核验v2原文§3–6、§6.4与Appendix C。作者在8bit读出原型中报告约73dB的恢复范围；该数属于其光学、标定和实验条件，不等于普遍有效位数、固定SNR门槛下任意相机的DR，亦不证明量产手机能力。

实物光纤直径约1.25英寸，光损耗、串扰、坏纤维与标定误差是直接工程成本。未得到完整手机体积/功耗/热、sensor→display实时吞吐合同，不以“商用传感器”替代移动部署证据。单次采集仍包含曝光期运动模糊。

## 前序、替代解释与关系

空间变化曝光/编码采集是更早抽象机制；不能把“单次HDR”本身称新问题。2026年的[CodedHDR](arxiv-2612.00855.md)原文直接引用并比较本文，属于可核验的前序关系；CodedHDR使用传感器SME而非本文光学打散。

**最强替代解释**：优势可能主要来自多曝光测量而非反演器；必须固定编码图案、光子预算和有效观测比较TV、确定性prior与生成prior。与普通单曝光法比较若观测不同，只能评系统组合。

## 失败边界与行动

随机化降低局部饱和集中损失，但每种曝光仍空间欠采样，TV会填补未测像素；光学吞吐降低可能抵消暗部SNR。运动、标定漂移、色通道串扰和光纤坏点会破坏前向模型。

**行动**：GO-E，保留物理编码分支和CodedHDR强前序。先在固定光子/曝光范围的仿真与一组真实标定数据上分解光学编码收益与正则收益，再讨论紧凑硬件。当前工程价值是证明观测设计可改变问题，不宣称手机实现。

## References

- [arXiv身份与版本](https://arxiv.org/abs/2506.22426)
- [v2全文：§3–6、§6.4、Appendix C](https://arxiv.org/html/2506.22426v2)
- [期刊DOI](https://doi.org/10.1145/3748718)
- [CodedHDR](arxiv-2612.00855.md)
- [HDR总地图](../HDR/HDR_Papers_and_IQA.md)
