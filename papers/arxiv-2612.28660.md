# Reusing Learned Degradation Models via Counter-Degradation Guidance for Diffusion Dehazing
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- 作者：Miso Park, Boseok Jang, Bushin Choi, Yong-Goo Shin（Korea University）。
- ID arxiv-2612.28660；首次可核验公开/首传：2026-12-17 arXiv v1；2026-12-18 cs.CV 公告；首次覆盖/核验：2026-12-19。精确题名检索未找到更早公开原文，不代表全网穷尽。核验范围：官方 HTML 选定方法、实验及限制；非独立复现。
- T03 主，连接 T05/T04/X01；执行、推理控制；PROBE（机制与负面保真证据）；Bridge + Boundary refinement；decision_key: reuse-degradation-generator-score-difference-for-frozen-restoration.

## 快速回忆
问题：训练阶段学到的退化生成器能否在推理时继续提供退化方向？旧→新：HazeGen造数据后丢弃 → 冻结HazeGen及restorer，从相同扩散状态下控制分支开/关的预测差估计退化方向，反向引导。记住：生成器知道怎样加雾，不代表反向去雾能找回真实场景。下一步：固定restorer、采样、预算，比较无引导、随机差值、普通负向prompt、学习退化差值，使用成对真实GT与NR分别评价。

## 精读记录
直接复用LHD（CVPR2025 Learning Hazing to Dehazing, 2503.19262）HazeGen/ DiffDehaze权重。每个锚步相同x_t,t,条件，g=eps_D(branch on)-eps_base(branch off)；eps_R'=eps_R-2g，2来自围绕base镜像参考且保持相对偏移，不是调参找到最优；最近锚点复用，原50步采样器不变。离线已有退化生成器/恢复器，zero-shot不更新权重；适配版只用每数据集20真实pair微调HazeGen 20 epoch。Agent层无。
Table3 RTTS baseline/neutralization/HazeCDG FADE 1.135/.855/.597，CLIPIQA .416/.460/.505，MUSIQ 64.609/65.124/64.589（并非一致变好）。Table4 RTX PRO 6000 RTTS 3.378→3.954s/img、8.370→9.732GiB (K=5)，K50 8.556s；原50步不变；非端侧。独立训练的一步DOD加同方向FADE 1.508→1.144但MUSIQ 53.544→51.858，跨骨干迁移未普遍改善。
Table7同留出配对：O-HAZE25张 PSNR 16.55→15.87→16.73（baseline/zero-shot/adapted），NH-HAZE35张 14.27→13.98→14.15；FADE 1.72→1.25→1.20 和1.22→.85→.86。证明NR改善可能与FR下降共存；适配的额外真实监督改善zero-shot但未全部超过baseline。LHD是直接权重复用；NAG（NeurIPS2025）/CRG（ICML2026）为负向生成引导的相似抽象机制而非直接继承；FADIR(旧卡)为回归参考及随机性控制的互补方向。

## 证据边界
差值依赖退化模型与restorer的score空间兼容性，不能推出其他退化/RAW/传感器噪声可直接逆转；雾模型加法/反向外推非物理逆算子。NR基准无GT、真实配对小、无独立人评/部署；两次额外模型评估/锚点成本，跨骨干恶化需校准。保留作为研究探针，不替换现有执行器。
## References
- https://arxiv.org/html/2612.28660v1
- https://arxiv.org/abs/2503.19262
- https://proceedings.neurips.cc/paper_files/paper/2025/hash/c8aefe45deba3639af7120b141b87b50-Abstract-Conference.html
- https://proceedings.mlr.press/v306/choi26m.html
- [高效生成恢复](../surveys/efficient-generative-restoration.md)
