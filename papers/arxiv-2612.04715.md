# 4Sight: degradation-aware dynamic 3D reconstruction
ID arxiv-2612.04715 | Ruirui Lin, Joanne Lin, David Bull, Nantheera Anantrasirichai | v1 submitted 2026-12-02 22:52 UTC; official new listing 2026-12-04 (after previous cutoff); earliest verified listing, earlier disclosures not exhaustive; first covered/checked 2026-12-05. T03 main T04/T01/X01; task-oriented feature recovery, evidence; GO-E / Counter-evidence + Boundary refinement. Original selected sections/tables checked; no independent reproduction.
## 回忆
低光动态3D感知不一定应先恢复可看的RGB；对4D重建器的表征做退化条件化适配，输出深度、跟踪与相机运动，而非增强照片。
## 机制与证据
合成clean/degraded ELVIS bank，VDP-Net估计退化，LoRA/DCE/FR并使用clean teacher关系监督、pose/motion和GT depth。9.6M trainable / 0.63%是可训练部分，不是完整模型体积。
真实Dark3R Table3，ATE（低优）：冻结4RC .097，CID-Net+4RC .125，plain LoRA .055，4Sight .059；Dark3R RAW .032（不同观测/逐场景训练，不是同条件直接排名）。完整4Sight改善冻结基线，但真实pose弱于简单LoRA，不能说其专门组件优于简单适配；真实depth/track没有同等GT定量。Table4合成Kubric APD LoRA73.92→DCE77.23→full77.75，支持合成条件特征适配；仍需真实任务证据。 
前序Dark3R (https://arxiv.org/abs/2603.05330) RAW与干净/噪声配对知识迁移；与RGB预增强、端到端任务适配并行。不能把特征增强当作真实RGB保真改善。 
## 行动
离线paired clean/degraded+任务GT→训练适配；在线RGB序列→退化条件表征→动态几何任务。Agent非必要。固定相同RGB输入、训练预算与4RC，比较no enhancement、RGB增强、plain LoRA、完整适配，以真实独立pose/深度/跟踪GT分别评价，记录总资源。没有必要因该文重构照片恢复。
主survey [选择性任务恢复](../surveys/selective-task-aware-restoration.md)；IQA Map Q5。
## References
- https://arxiv.org/html/2612.04715v1
- https://arxiv.org/abs/2612.04715v1
- https://arxiv.org/abs/2603.05330
