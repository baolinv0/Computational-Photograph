# AutoRef: Harness Optimization for Agentic Multi-Reference Image Generation

ID arxiv-2609.35530 | Yuta Oshima, Ku Onoda, Yusuke Iwasawa, Masahiro Suzuki, Yutaka Matsuo, Hiroki Furuta | T06 / T02,T04,X01 | harness search, planning, execution, selection | GO-E (historical anchor).
v1 2026-09-28, prior public evidence not exhaustive; already covered by at least 2026-11-17 (exact first coverage unknown); canonical backfill 2026-11-27. Not a new alert. Original selected §6,7 and Appendix I checked, not independently replicated.
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)
## 快速回忆
固定生成器和推理模型，离线让编码agent修改可执行harness；训练反馈与验证选择分离，保留beam候选。在线将参考绑定写成prompt，两种布局组织的draft、一次定向修订、hard failure筛选及双顺序pairwise。
## 精读记录
Table4 held-out MultiBanana FLUX.2 klein 4B generator only 5.72, grounding only 6.91 (1生成), selection only 6.15, full 7.37 (3生成)。用重复采样替代complaint revision 得6.99，去结构多样draft得7.01，替换选择器得6.93。提示grounding单独取得约72%绝对增量，不能把比例当成模块独立因果贡献。等生成次数修订消融已存在，但没有按诊断正确性/具体错误消失/非目标变化拆分。
Appendix I Qwen-Image-Edit-2511 3/4/5 refs：5.06→6.95 / 4.44→5.69 / 1.89→1.87；五参考96例中87例三张候选均被hard-failure检查标记。这个统计是作者评价器的判定，不是独立人审的不可达证明。
## 证据边界
可达性、可发现性、可选择性不同。负例说明当前预算/控制下无法找到可接受候选；不能证明生成器理论上永远不可达。最小判别：固定首个失败输出、执行器/seed配对/三图预算与独立评价器，对照原prompt重采样、grounded prompt重采样、oracle准确诊断修订、结构条件适配；按具体错误纠正率和保护内容损伤归因。不是已经完成的实验。
## References
- https://arxiv.org/abs/2609.35530 ; https://arxiv.org/html/2609.35530v1 (Table4, §7, Appendix I)
- https://github.com/KuOnoda/AutoRef (原作者给出代码链接；未复现)
- [主专题](../surveys/multi-reference-executable-scene-control.md)

## 2026-12-23 material update: arXiv v2 (2026-12-21)
原v1保留；v2 Appendix H.8/Table18新增跨评价器审计（v1无此小节、无Table18及HPSv3）。同一搜索后harness、133 held-out四参考任务：原搜索评价器5.72→7.37；GPT-5 5.23→6.99，配对差95% CI[1.51,2.01]；Gemini 2.5 Flash 3.47→4.92 [1.09,1.83]。DINO人物 .530→.515，差CI[-.044,.015]；对象 .585→.611 [-.015,.069]；背景 .420→.486 [.012,.120]；HPSv3 10.24→10.14，CI跨零。Table17 paired Best-of-3增益1.36 [0.92,1.77]；IPR +.35 p=.049、OmniContext best-of-3 +.21 p=.084、Nano Banana Pro +.17 p=.41，不能宣称全面胜过。v1已有人工评估，不能算新实验。判断：综合质量增益不只依赖一个评价器，仍未证人物身份或审美改善；作者新增审计非独立复现，单次harness搜索种子与更广域泛化未隔离。GO-E Update; T06/T04 H1/H2, Supporting evidence + Boundary refinement。原有Agent收藏不重加。原文 https://arxiv.org/html/2609.35530v2 。
