# DILUT: Difference-Indexed Look-Up Tables for Efficient Image Restoration

- 作者：Jongwon Ko, Jinook Lee, Moon Gi Kang（Yonsei University）
- 来源：[alphaXiv 原文](https://www.alphaxiv.org/abs/2612.17971)；[arXiv](https://arxiv.org/abs/2612.17971)。文稿标记 v1 / 2026-12-11；2026-12-14 首次核验公开索引及全文，索引标注 Published Dec 11，官方 arXiv 提交历史及更早公开材料未核验。
- 首次覆盖/核验：2026-12-14；范围：原论文正文、表1–7；非独立复现。
- X01 主，T03 次；执行/训练/部署；GO-E；Engineering maturity + Boundary refinement；decision_key: lut-interaction-vs-device-cost.

## 回忆卡
**问题**：低维 LUT 便宜但独立相加缺少交互，高维 LUT 表容量及访存昂贵。**命题**：将两个输入的差值作为额外一维索引，低成本近似部分二维交互，而不是证明任意二维映射可分解。历史锚点：TinyLUT（2024，分离1D），ShiftLUT（2026，移位与高效采样）；与二者竞争/互补的综合判断，不声称代码继承。
在线：低清 RGB → 按中心/邻域及差值查一维表 → 逐层组合、halving adder tree → ×4 SR/任务输出；离线从头训练、灵敏度引导节点裁剪/微调；无 Agent。存储压缩不等于展开时运行内存。

## 作者实验（表1/4/5/6/7）
Galaxy S23 Ultra, Snapdragon 8 Gen 2，320×180 RGB，×4 bicubic，10次中位；五标准 SR benchmark 的 Y-PSNR 均值。ShiftLUT-L 119 KB / 230.1ms单核 /72.0ms四核 /28.19dB；DILUT-S5 49.9 KB /197.9 /65.7 ms /28.35dB；S7 60.4 KB /257.6 /86.3ms /28.41dB。S0 14.5 KB /48.4 /13.4ms /27.69dB，ShiftLUT-S 24.3 KB /44.4 /12.3ms /27.39dB。速度为作者同设备重测，部分质量引用旧结果；IQ-LUT未开放，非全面公平重测。
同深度无输出层差值项增加0.07–0.15dB，距二维表0.03–0.10dB；有输出层S7 28.46 vs 2D 28.49（非表1最终部署配置）。S5精确加法308.1ms→halving tree197.9ms、28.38→28.36dB（压缩前）；灵敏度裁剪325→49.9KB，Set5 31.51→31.52（含微调）。逐层增加查表（depthwise 9→17）仍有代价。BSD68去噪31.46 vs ShiftLUT31.32、DnCNN31.73；不是质量上限突破。
**边界**：合成退化、小尺寸 CPU、无真实 RAW/全分辨率/能耗/热稳定；不能外推完整 ISP 实时。当前不替换既有方案。最小实验：同精度/采样、同算力，比较单变量、差值、二维 LUT，记录展开内存、实际设备时延及颜色/纹理误差。
主 survey：[端侧 ISP 与部署](../surveys/mobile-isp-and-event-hdr-efficiency.md)。
前序：[ShiftLUT](https://arxiv.org/abs/2603.00906)，[TinyLUT](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9b01c4a7d3fc49875dad3c13848bcd9e-Abstract-Conference.html)。
