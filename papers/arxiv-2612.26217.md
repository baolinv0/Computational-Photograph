# Adaptive Knot Quantization with Usage-Weighted Error for Efficient Look-Up Table Compression in Image Super-Resolution
ID arxiv-2612.26217 | Yuheng Xu, Jie Liu, Tong Lu | X01 主/T03 次；部署、执行；GO-E；Engineering maturity + Boundary refinement.
arXiv v1 2026-12-16，12-17官方新公告，first_covered/checked_on 2026-12-18；更早公开证据未穷尽。核验 arXiv HTML v1 §3–5、Tables 1–6，未独立复现。decision_key: lut-storage-vs-runtime-and-usage-tail.
目录：[回忆](#回忆) · [机制和证据](#机制和证据) · [边界](#边界) · [References](#references)
## 回忆
问题：固定已学习的 LUT，怎样按函数局部曲率和实际访问概率保存更少节点？不是改变恢复模型表示。ShiftLUT EAS 是明确直接前序；DILUT的差值表达及灵敏度节点删除是竞争/互补路线，非继承。
## 机制和证据
离线：已训练 ShiftLUT → 用100张DIV2K LR校准访问直方图（每图4个48² crop、4旋转）→ 计算每个区间线性插值误差 → 动态规划寻找误差阈值下最少节点；每个输入通道组共享节点索引以分摊存储，低收益组可退回EAS。UWE用带平滑的访问频率加权绝对误差。加载时展开密集LUT；在线仍是原查表、pixel shuffle。无需额外Agent；本身是导出压缩。
Table2 同ShiftLUT-L、bicubic ×4：EAS 107.52 KiB / Set5 31.31dB；UWE only 106.57 /31.31；AKQ only 43.48 /31.29；AKQ+UWE 33.38 /31.31；Manga109 29.16→29.11。AKQ本身贡献59.56%存储降幅；UWE单独仅0.89%，叠加AKQ再降23.2%。不把加权单独说成主要创新。Table1 OnePlus9 Snapdragon888、320×180输入、含输入抽取/密集查表/输出转换，不含加载：ShiftLUT-L 91.6ms，压缩版110.4ms；不同设备不能与DILUT直接比延迟。Table2原始数组+offset bytes，不含容器与metadata。Table6校准0/100/200张时43.48/33.38/31.91 KiB；未证实跨域尾部可靠。Table3灰度高斯噪声15与Table5 JPEG Q10有泛化局部证据。
## 边界
改进的是磁盘体积而非运行内存或延迟；曲率自适应不是新的通用压缩思想。单训练run；使用频率不等于像素错误对最终任务的灵敏度，罕见高光/肤色/暗部可能恰为关键。固定LUT与字节预算比较uniform、AKQ、UWE、灵敏度裁剪，报告分层误差、展开峰值内存、加载及真机时延；不直接采用于RAW/TM。
## References
- https://arxiv.org/html/2612.26217v1
- https://arxiv.org/abs/2603.00906 (ShiftLUT)
- https://arxiv.org/abs/2612.17971 (DILUT)
- [主专题](../surveys/mobile-isp-and-event-hdr-efficiency.md)
