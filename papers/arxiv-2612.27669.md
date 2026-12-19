# Zero-Shot Document Image Quality Assessment from a Vision-Language Model’s Internal States
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- 作者：Gwang Gook Lee, Jay Mohta, Kenan Emir Ak, Yan Xu, Dimitrios Dimitriadis（Amazon）。
- ID arxiv-2612.27669；首次可核验公开/首传：2026-12-17 arXiv v1；2026-12-18 cs.CV 公告；首次覆盖/核验：2026-12-19。精确题名检索未找到更早公开原文，不代表全网穷尽。核验范围：官方 HTML 选定方法、实验及限制；非独立复现。
- T04 Q5/H1 主，连接 T01/T03/T06；评价、标签审计；GO-E；Boundary refinement + Counter-evidence；decision_key: task-execution-confidence-readout-and-reader-conditioned-label.

## 快速回忆
问题：可读性不是看起来清楚，而是当前读者能否准确读出文字。旧→新：直接问VLM画质 → 让同一VLM实际转录，从token低置信尾部等内部信号估计任务效用；用独立现代OCR重新定义旧标签。下一步：固定文档、同一VLM与token预算，比较直接评分、转录置信、OCR一致性，按源文档分组；GT仍是人工转录。

## 精读记录
在线单张文档图→Qwen3-VL-4B-Instruct全页转录→前128 token低置信分位数及图像attention、logit-lens、DoLa等→单图标量，无质量head训练；需要白盒访问。离线SmartDoc-QA 30文档×142=4260张真实手机采集、6文档852图开发/24文档3408图测试；按文档bootstrap。人类文字GT固定；label为三独立现代reader（PP-OCRv6 medium、LightOnOCR-2-1B、MinerU2.5-Pro）字符准确率中位数。Table2旧标签为零的910张，67.8%在新标签达到≥50%；全部中位5.6→91.1。Table4置信 .775、四信号等权标准化 .857（区间重叠，不证明显著优于单项）、长度基线 .681，控制长度后置信 .693。Table5同4B直接评分 .446，连续期望评分 .399，CoT .485，GPT-5.4评分 .734（与置信CI重叠）。Table8全页转录置信 .775 vs仅首行 .378、质量词置信 .550；多数差异来自任务而非只改变读出。Table6六模型置信 .652–.805，各模型配置分别开发选择。
历史：Q-Doc（2511.11410，PRCV2025）三粒度评价，CoT可助失真判断；本次仅针对可读性标签与任务读出，非全面推翻。Lost in Read-out（旧卡）是相邻表征/语言读出问题；DMRD（旧卡）OCR作为恢复目标，不等同评价器。关系综合推断。强简单基线转录长度及直接期望评分。

## 证据边界
标签是读者能力条件化的任务效用，不是人类MOS/客观光学质量；现代OCR仍可能猜错，同源OCR偏差、语言/字体/跨设备未证。仅30源文档，图数不是独立场景数；开发集选信号而非零选择；未等生成token预算、端到端时延未验证，无AE/AF/重拍控制实验。不能认为高置信意味着事实正确或质量更好。保留旧标签用于历史可比性，并在新读者版本下重算效用；不替换通用IQA。
## References
- https://arxiv.org/html/2612.27669v1
- https://arxiv.org/abs/2511.11410
- [Lost in Read-out](arxiv-2611.22564.md)
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
