# Looking Outside the Box: Leveraging Context for Generative Super-Resolution
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- ID arxiv-2612.15991；Asvin Kumar Venkataramanan, Abhiram Gnanasambandam, Abhinau K. Venkataramanan, Seok-Jun Lee, Hamid Rahim Sheikh；Samsung Research America / UT Austin；earliest_public_verified 2026-12-10 arXiv v1，12-11公告；first_covered/checked_on 2026-12-12；selected_sections_checked；更早公开材料未穷尽；非独立复现。
- T03，连接T01/T04/X01；观测/表示/执行；PROBE / Bridge + Boundary refinement；decision_key: same-sensor-wide-context-conditioned-crop-sr.

## 快速回忆
问题：数码变焦裁剪把目标区域外的真实场景上下文丢掉，能否用这些原本存在的观测改善生成式SR？
旧→新：仅LR crop，或CoZ从更宽场景提取文字条件 → 保留更宽视场的同传感器图像，作为条件而非高清像素参考。
记住：更宽视场可缩小语义歧义，但不是提高局部光学分辨率。
下一步：同模型/预算比较crop-only、正确宽视场、错配宽视场和文本条件；真实HR GT分别审计事实细节与感知质量。

## 精读记录
离线：合成退化配对crop+较宽上下文（默认2倍视场），FLUX.2-klein-base-4B LoRA，条件flow及权重0.5重建损失。在线：目标crop和周围场景作为独立视觉条件→SmartRoPE以分数坐标编码相对位置/尺度→25 NFE生成SR。作者提出双ISP或保留全视场的实现接口，未验证整机功耗/带宽。没有Agent。
Table1 DIV2K-Train 4x LOB vs CoZ：MUSIQ71.13/67.10，MANIQA .706/.636，NIQE4.845/4.675（越低越好，LOB反而差）；DIV8K CLIP-IQA .688/.695。不同执行器/步数，不能把全部增量归上下文。
Table2 同模型image vs text context：MUSIQ71.134/68.815、MANIQA .706/.672，NIQE4.845/4.591。Table3 context concat→multi-stream（两者均用SmartRoPE） MUSIQ70.545→71.134，MANIQA .698→.706；Table4 位置编码消融MUSIQ70.604→71.134、NIQE4.611→4.845。关键增量为真实上下文的可用性，位置机制增量相对有限。
历史：CoZ（Chain-of-Zoom, 2025）逐级放大、VLM从较宽视场生成文本引导；SeeSR与DreamSR为作者引用的语义条件类前序；同场景多摄RefSR则用另一观测真实补充细节，属于不同输入合同。此处不是方法直接继承。

## 证据边界
真实手机10x示例为定性，缺对齐HR事实真值；多数证据为合成benchmark的NR-IQA，不能推出文字/身份真实恢复。DIV2K-Train测试的训练数据划分需要进一步审计。25 NFE与CoZ比较非严格等预算；无端侧完整链路。目标仍由SR配对及感知指标定义，不是已学采集策略。

## References
- [原文 v1](https://arxiv.org/html/2612.15991v1)
- [CoZ](https://arxiv.org/abs/2505.18600)
- [高分辨率恢复](../surveys/high-resolution-restoration-generation-editing.md)
- [Capture Map](../surveys/task-conditioned-capture-selection.md)
