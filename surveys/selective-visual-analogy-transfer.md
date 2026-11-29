# 选择性视觉类比迁移：示范中的变化如何拆开、选择并执行
2026-11-29 历史补齐 | T02 主；连接 T06/T05/T04/X01。非空间布局主专题、非真实恢复；与[多参考空间控制](multi-reference-executable-scene-control.md)和[摄影属性目标](photo-attribute-targets-and-editor-control.md)互补。
## 问题边界
A→A' 表达一个或多个视觉变化，应用到 B 时，目标可以是完整关系或用户选择的子集。需要区分变化辨识、目标选择、目标表示与执行器抑制能力；与仅凭目标参考图猜测摄影风格不同。非目标：把可生成的细节认作真实观测。
## 路线图
| 代表路线 | 输入→控制→输出 | 监督/边界 |
|---|---|---|
| Textualize Visual Prompt (2025, arxiv:2501.03495) | 前后示范→优化文本 embedding/差分 attention→新图 | 摘要：diffusion bridge，无显式 image-to-image 重训；可用作显式变化表征的竞争路线，未核实子集实验 |
| RelationAdapter (2025, arxiv:2506.02528) | 前后示范+query→DiT关系适配→迁移 | 原摘要：Relation252K/218任务；主要整体迁移，SIA引用并用其数据来源；不等于直接继承代码 |
| VisualCloze (2025, arxiv:2504.07960) | 视觉示范及query→上下文拼接/补全→新图 | 原摘要+项目：Graph200K、统一图像填充，可组合任务；不是选择性抑制训练 |
| LoRWeB (2026, arxiv:2602.15727 v2) | 示范对→encoder加权LoRA基→专属编辑 | 原摘要：学习变换基而非固定单LoRA；动态组合不自动保证语义可分 |
| [SIA](../papers/arxiv-2611.33894.md) (2026-11-25 v1) | 示范对+query+用户子集mask→完整迁移LoRA+抑制LoRA+embedding抑制→选择性结果 | 1606 train/239 test，主要抑制增益由ExLoRA产生，细粒度、复杂布局和强域外未证 |
## 证据与判断
旧判断：视觉示范能表达不易文字化的编辑关系，适配或多参考直接输入可执行迁移。新证据：同一视觉示范携带冲突目标时，用户选择信息不等于生成器能遵守。SIA Table2 固定 AnaLoRA 下 suppression 1.93→7.81（ExLoRA）→7.85（+CSV），同时 retained accuracy 9.07→7.95→8.01；文本抑制增量小。Appendix C Table5 text-only recall .917 vs SIA .892，但视觉形态准确率7.43 vs8.01；20人8例的 fidelity 7.00 vs8.86。因而目标类别命中与示范形态复刻须分开。作者实验，不是独立复现；现有对照没有完全排除数据/适配和信息预算差异。不是视觉类比领域共识，也不是恢复可达性证明。
关系：前序均是直接被 SIA 比较/引用的竞争路线（Textualize 为独立搜索的机制相邻路线），方法继承仅限明确数据来源；AutoRef 的参考理解/候选选择是外层策略，与 SIA 的内部选择执行互补而未联合验证；与 MAGPIE 的几何控制同为控制表示与执行器匹配的综合抽象，不是同一任务。
## 完整系统方案
目标由用户指定保留/抑制变化，非审美自动优化。离线：前后示范及 query/子集GT→全迁移与选择性监督→训练两个adapter→独立保留/抑制/源图验收。在线：A,A',B→已知完整短语和子集mask→token级控制→适配后生成器→B'→评价。Agent（设计假设，未实现）：从图像推断变化集合、让用户确认或按规则选子集，再验收错误并决定重试/停止；不能假设变化识别总正确。评价按目标复刻、抑制成功、B非目标区和成本单列。首次文本方向构造、训练和生成延迟分别核算。未验证接口：自动差异分解、局部照片调色算子/RAW 迁移、跨编辑器泛化。
## 行动与缺口
GO-E 历史证据：保留为独立选择性控制路线，不替换已有摄影参数或恢复执行器。最小判别：固定示范三图、明确目标与预算，对比普通三图编辑（详细差异+选择指令）、同数据普通adapter、ExLoRA-only，人工验收目标/禁止项/非目标区。优先核验 Relation252K 原文数据关系、LoRWeB 基空间子集可控性、VisualCloze 数据组合与独立复现；真实摄影连续属性与合成离散编辑差别保留为 backlog。
## References
- https://arxiv.org/html/2611.33894v1
- https://arxiv.org/abs/2501.03495
- https://arxiv.org/abs/2506.02528
- https://arxiv.org/abs/2504.07960 ; https://visualcloze.github.io/
- https://arxiv.org/abs/2602.15727
