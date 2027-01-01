# Judge the Image, Not the Words: Label-Free Self-Distillation against Text Bias in VLM Quality Judges

- ID: arxiv-2612.49023
- Authors: Zhuangzi Li, Shilv Cai, Haihong Xiao, Zhiyi Pan, Jian Jin, Weisi Lin
- First public verified: 2026-12-30 (arXiv v1)
- Current version checked: v1
- Main theme: T04; secondary: T06, X01
- System roles: evaluation, reward, verification
- Verdict: GO-E
- Map change: Negative evidence + evaluator hardening
- Verification: official arXiv metadata and original PDF pages 1–2, 4; no independent reproduction

## 快速回忆

问题：VLM 质量裁判同时接收图像、prompt、caption 或图内文字时，评分是否真的来自视觉缺陷？

旧→新：论文先证明“文本会改分，但裁判仍能看见缺陷”，再用 consistency self-distillation（CSD）把无文本视觉评分作为分数教师，把文本—图像一致性作为验证标签；图中文字再引入 pixel teacher，避免把遮挡本身误当作中性。

记住：**质量评分与事实核验必须拆成两条输出；仅让模型“忽略文字”会把裁判训练聋。**

下一步：在内部 IQA/TM judge 上做 prompt、caption、图内文字的 counterfactual stress test，并单独报告 score stability 与 claim verification。

## 精读记录

### 证据

作者在五个开放裁判上观察到：一句负面质量描述会让同一图像 1–5 分下降 1.3–2.0；把文字打印到图中也能产生类似影响；把另一张图的人类质量描述随机配给当前图像，会让与人评的 SRCC 下降 0.25–0.47。裁判对模糊、噪声、欠曝等 yes/no 缺陷判断仍有 89–100% 正确率，却会跟随文本给出相反分数。

CSD 在两个裁判上消除主要文字偏置，同时保留 97–100% 的错误 claim 检出率；五套公共 IQA 数据的无文本 SRCC 变化不超过 0.01，三次随机种子结论一致。第三个模型家族仍有较弱偏置和较低验证可靠性。

### 批判性判断

CSD 依赖裁判自己的 text-free perception 作为教师，不能证明教师本身与真实人评一致；论文主要测试图像质量和文字冲突，不覆盖 RAW、HDR 显示和时间视频伪影。训练只用 800 张无标签图并不等价于端侧可部署成本。作者也明确指出作为 reward 时只能缩小、不能关闭文字通道。

## 方案回忆

把 quality score、defect verification、instruction alignment 作为三个不同 head/协议，而不是一个总分。每次评测同时给出原图、文字扰动、图中文字和无文字结果。

## 裁决与行动

GO-E：直接用于内部 VLM-IQA/TM 评测防护；先做 counterfactual 诊断，再决定是否引入 CSD。不能把 CSD 的偏置消除直接等同于人类主观一致性。

## References

- https://arxiv.org/abs/2612.49023
