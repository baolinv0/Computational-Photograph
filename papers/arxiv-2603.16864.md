# SparkVSR / SparkVSR++ — 可编辑关键帧引导视频超分
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)
- Canonical ID arxiv-2603.16864（2026-03-17，ECCV 2026）；扩展版 alias arxiv-2612.49794 v1（2026-12-31）；first_covered: 历史CameraPaper G06记录已存在，具体首次简报未知；首次本卡 2027-01-02；material_update 2027-01-02。GO-E，T03/T06/T04/X01；Engineering maturity + Boundary refinement。
- Jiongze Yu, Xiangbo Gao, Pooja Verlani, Akshay Gadde, Yilin Wang, Balu Adsumilli, Ming-Hsuan Yang, Zhengzhong Tu；Texas A&M / YouTube Google / UC Merced。
## 快速回忆
旧版已用ISR生成稀疏HR参考，DiT传播并用LR约束运动；新版实质增量是可选锚点的位置、重绘/回滚闭环和VAE蒸馏，不是新发现关键帧传播。
## 精读记录
Pro 延长pixel训练窗、联合编码、flow-warp损失；Agent 在线 LR镜头→MLLM选锚→ISR/编辑器→一致性检查重绘→VSR传播→人评校准的NR critic识别差镜头→试补锚、回滚不改善的尝试。内容由锚点定义、跟随程度由reference-free guidance控制。Flash将VAE蒸馏为tiny AE并适配DiT latent。
- Table V MovieLQ-MS 9 anchors uniform DOVER .739、随机 .709、MLLM .753；warp error (×1e3) .492/.469/.523。17 uniform .754/.525；gap rollback 10.3 anchors、warp .529，15/42镜头被flag、8实际改变。作者人评8/8改变镜头偏好新输出（非全部镜头）。Supplement S3 17 uniform vs full Agent：297 vs980 processed frames，估计API $2.51 vs $1.63；不是整体省时或等总成本。
- Tables VIII/IX 单H200，33 LR帧，4×，bf16预加载；无参考1K(1280×768) 3.34→26.3FPS；2K 0.719→3.09，4K .257→.706。VAE 89→15% at 1K；有参考25.62FPS，PiSA-SR计入为推算22.89，未含Agent或联合计时。FlashVSR-Tiny 1K 30.25/2K 8.32 FPS；Flash相对Pro存在平均MUSIQ约-3、DOVER约-.03及tLPIPS退化。
## 证据边界
固定锚点数不等于固定计算量。感知改善不能证明参考中的细节是真实的；错误锚点可能跨帧传播。仅验证受测视频/模型，未证手机部署。最小判别：固定同一VSR/ISR、相同参考生成与传播总预算，对比uniform/基于运动或模糊的确定性选点/MLLM，报告人评+有GT保真+时序和全成本，单独注入错误参考。
## References
- https://arxiv.org/abs/2603.16864 (旧版)
- https://arxiv.org/html/2612.49794v1 §III–IV Tables V,VIII,IX,S3
- https://sparkvsr.github.io/ (旧版资产已公开；新版资产可用性未独立确认)
- [CameraPaper G06历史品牌索引](https://github.com/baolinv0/CameraPaper/blob/main/google/PAPER_LIST.md)
- 主 [高分辨率恢复](../surveys/high-resolution-restoration-generation-editing.md)
