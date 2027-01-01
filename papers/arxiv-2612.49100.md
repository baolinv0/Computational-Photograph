# RestoreJev: Learning Agentic Image Restoration with System One Decisions
2027-01-01｜arxiv-2612.49100｜v1 首传 2026-12-30 18:46 UTC；12-31 官方公告；首次覆盖 2027-01-01。Song Fei, Tian Ye, Sicheng Yang, Wenxue Li, Lei Zhu (HKUST Guangzhou / HKUST). 主 T06；次 T03/T04/T05/X01；角色 策略/训练/执行/部署；GO-E（工程与归因）；Engineering maturity + Boundary refinement. 最早可核验为 arXiv，未穷尽更早公开。
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)
## 快速回忆
把昂贵的多步试错移到离线，用每个动作的最佳已探索后续收益监督直接输出工具/停止概率的策略。不是首次提出策略蒸馏或快慢控制。记忆：当前动作价值不等于立即质量增益；推理便宜不代表研发便宜。
## 精读记录
离线：约10k LSDIR clean 图像 + 合成退化，最多6步有限搜索树，各节点评估23工具，三目标（保真、感知、折中）共享树。目标为标准化指标加权；全参考指标使用 clean GT。动作价值为以该动作开始的最佳已探索后续评分减去当前评分与步成本；按退化类别先取最大值再分组 softmax，避免工具多的类别仅凭数量占优。Qwen3.5-9B LoRA 交叉熵拟合软标签。在线：当前图+目标→24个选项logits一次读取→argmax→仅执行一个冻结工具或Stop→更新图像；上限6，无在线候选评估与回滚。
Table 6，固定23工具/停止规则，MiO100 1440张保真模式 RGB PSNR：预训练18.97，单步分组20.92，多步平坦21.06，多步分组21.42 dB。多步改变41.1%保留的21797个根-目标第一动作。停止margin 0.07回放使低于输入PSNR的比例12.8%→7.6%，均值21.42→21.57；不是独立验证阈值。作者报告的Table 5：单H200、48张、模型预载、API计入，AgenticIR原工具30.96s，4KAgent原工具123.45s，同23工具66.06s，RestoreJev balanced 2.06s（决策0.54s，工具1.51s；平均1.75次调用）。同池对照约32.1倍；原池约60倍，非质量完全等价。基线使用替代API模型，主质量表部分为文献报告、通道口径不完全统一。
## 证据边界
合成退化及固定工具池；扩工具需重评交互，离线总搜索预算未知；在线无独立保护验证，低置信/未知退化可能直接提交损伤。NR指标虽不用于目标构造，仍不是事实保真或人评。停止margin回放与oracle仍有差距。没有手机部署、独立复现或验证真实无GT泛化。SEAR（2026）保留在线树搜索+经验复用，MAIR（2025）用物理阶段先验缩搜索，RestoreJev用离线蒸馏；共同问题、竞争路线，不是直接继承。RegionAgent旧卡可追索（本轮原摘要重取失败，不继承旧数值）。最小对照：固定工具、总在线预算和场景留出，比较即时策略/多步策略/等时延启发式，单独测停止遗憾、低于原图比例及真实域；保留独立安全验收。主综述 [AgenticIR](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md)，交叉 IQA H2。
## References
- [arXiv v1 §3–4, Appendix A/E](https://arxiv.org/html/2612.49100v1)
- [项目（代码与模型入口）](https://w2genai-lab.github.io/RestoreJev/)
- [SEAR 原摘要](https://arxiv.org/abs/2606.28971)
- [MAIR 原摘要](https://arxiv.org/abs/2503.09403)
