# Dark-Zero: Learning to Illuminate via Evolving Degradations for Zero-Shot Low-Light Enhancement
目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [References](#references)

ID arxiv-2611.41583；Hanzhen Wang, Yuanyang Qi, Jie Hong, Shuang Qiu（CityU HK/HKU）。arXiv v1 2026-11-30，12-01公告，first_covered 2026-12-02；更早公开未穷尽。主 T05、次 T03/T01/X01/T06；数据/训练/策略。GO-E / Bridge + Boundary refinement；原文方法、Table3、Appendix C/D选段，未独立复现。

## 快速回忆
不只随机合成暗图，而根据当前恢复器在合成样本上的短期学习收益，调整后续退化的参数与顺序；最后在线只保留恢复器。不是从真实失败反馈学习，不需要真实暗图训练但仍有正常曝光图作为合成 GT。

## 机制
离线 COCO正常RGB→逆sRGB transfer→PPO Challenger 顺序选曝光、噪声、gamma、颜色增益和参数→sRGB低照合成对→Solver 两次配对更新→同一合成对更新前后相对PSNR收益→PPO调整 Challenger；Solver状态跨样本保留。在线低照RGB→输入均值预处理→固定Solver一步→RGB。作者明确改造 AdaptiveISP（2410.22939，原摘要核对），将在线ISP动作的思想用于离线数据生成；learning-progress curriculum、Learning to Simulate 等为机制前序，非新发明。MR. Illuminate (CVPR26) 是冻结生成先验竞争路线；RawMoment (已有卡) 是真实运动加传感器模拟的互补数据路线，不同任务。

## 证据与边界
Table3 LOL 同DarkIR 3 seeds均值：Uniform random 21.7617，Frozen pretrained policy22.0461，absolute gain22.1020，full22.8392dB；相对随机+1.0775，固定预训练+0.7931，LPIPS fixed .1604/full .1602几乎相同。支持动态退化对这个协议的PSNR增量，不证明PPO优于所有课程策略。强简单对照同数据/预算按退化严重度分桶、loss/验证收益重采样。reward来自同一合成对训练前后变化，可能奖励易记忆样本，不等价于真实域泛化。Appendix C噪声使用共享高斯draw（shot+read振幅相加，方差含交叉项），线性化sRGB非物理RAW，故不能声称准确复现传感器。
作者估计400×600 DarkIR 5.31e10 FLOPs vs MR. Illuminate报告5.8e13，非实测端到端时延/训练成本。无GT均值对齐；unpaired NR-IQA不证实真实保真。最小实验：相同退化算子、训练样本数/更新数、固定真实验证集，均匀随机 vs 简单基于近期学习进展的分桶重采样；先验证真实域收益，再决定是否需要PPO。保留已有ISP/AE–TM路线，不因论文扩张。

## References
- https://arxiv.org/html/2611.41583v1
- https://arxiv.org/abs/2410.22939
- https://openaccess.thecvf.com/content/CVPR2026/html/Cho_MR._Illuminate_Zero-Shot_Low-Light_Image_Enhancement_with_Diffusion_Prior_CVPR_2026_paper.html
- [RawMoment](arxiv-2611.35700.md)
- [数据合成专题](../surveys/imaging-training-data-synthesis.md)
