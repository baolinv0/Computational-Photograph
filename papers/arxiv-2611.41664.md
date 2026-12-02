# Dual-Camera Multi-Reference Smartphone Super-Resolution
目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [References](#references)

ID arxiv-2611.41664；Alexander Yakovenko, Aleksei Denisov, Iaroslav Koshelev, Violetta Firyaridi, Aleksei Leonov, Xueyi Zou（Huawei Noah’s Ark Lab）。arXiv v1 2026-11-30；12-01 官方公告；first_covered 2026-12-02。会议预告更早存在，但 ACM 正式全文首发时间未核验；earliest full paper verified 2026-11-30。GO-E / Bridge + Engineering maturity；主 T01，次 T03/T05/X01；采集、执行、训练。selected_sections_checked；无独立复现。

## 快速回忆
用广角图固定画面几何与色彩，多张顺序拍摄的长焦图提供局部实测细节；不能可靠转移之处才用生成恢复，最后在像素域保住真实参考细节。不是普通单图4K SR，也不是无锚点拼接。

## 机制
在线：广角 anchor → 导引用户扫描长焦视野 → 半稠密匹配、局部 reference 检索 → 每 tile 的 RefSR transformer 同时输出 SR 与细节转移 mask → 合并 tiles → HYPIR 补不支持区 → 像素空间回填可靠 RefSR。离线：配对 LR/HQ 与参考裁片，比较同网络有参考与零参考的 LPIPS map 建 mask 监督，L1 重建+BCE mask。mask 衡量参考带来的实际收益，不只是几何匹配。无 Agent 必需。前序 KeDuSR 2023/2024（原摘要核验）在固定重叠区做 kernel-free matching；本文扩到全视野顺序扫描，不能把额外观测贡献全归网络。对照同视野同参考数的配准融合/单参考与同输入无mask方案。

## 证据与边界
作者 Table 1 仅 RefSR stage，三个同步真实双摄 ×2 benchmark，PSNR 对 KeDuSR：DuSR-Real 27.66→27.93；CameraFusion-Real 27.53→28.21；RealMCVSR-Real 27.05→27.21 dB。Table 2 CUFED5 合成 Real-ESRGAN ×4：23.32 dB vs AdaRefSR 20.48，但 LPIPS 0.355 vs 0.289，CLIP-IQA 0.2821 vs 0.5174。不可用后者证明真实纹理。
Fig.11 显示 VAE 可破坏已经正确恢复的文字和几何；像素旁路有明确动机。Table 3 单消费级 GPU 总 3.08 s/输出MP；§4.4 140MP约420s，300MP约850s，另有用户扫描时间。并非手机实时运行。全链多视角实拍以视觉比较为主，不能把同步双摄定量分数外推300MP整体。大运动遮挡回退到生成补全，anchor 饱和/欠曝不能完全修复。最小实验固定同一组参考，比较全图生成 refinement 与 mask 限定+像素回填，分别评估有/无真实支持区文字结构与色彩。保留采集与真实保真独立合同。

## References
- https://arxiv.org/html/2611.41664v1
- https://doi.org/10.1145/3829340.3842303
- https://dual-camera-multi-ref-sr.github.io/
- https://arxiv.org/abs/2312.17050 (KeDuSR)
- [非配准观测导引专题](../surveys/unaligned-guided-restoration.md)
