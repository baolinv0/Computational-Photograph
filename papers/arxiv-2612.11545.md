# SpyCraft: Learning Image Retouching Agents through Asymmetric-Information Self-Play

## Recall
- **结论**：把多轮修图轨迹变成信息不对称博弈：spy 观察一个 crafter 的动作/中间结果，再从原图单轮竞争，减少共同漏改。
- **身份/时间**：arXiv:2612.11545v1，2026-12-07；MSU / Adobe Research / UCSB。
- **核验范围**：全文选段；无代码/独立复现证据。

## Evidence note
共享策略联合训练 crafter 与 spy，视觉裁判给相对奖励。CraftEval 总分 83.11，对基策略 JarvisEvo 提升 6.91；ArtEdit-Bench-Lr overall 8.92 vs 8.75。未显著增加编辑轮数。

### Limitations / competing explanations
评估部分依赖 GPT-4o/视觉裁判，存在奖励模型偏差与自洽循环；增益不等于真实用户偏好；专业软件操作集合、许可证和端侧成本未展开。

### Next experiment
固定渲染器和动作预算，做人类成对偏好与参数执行准确率双评估，并加入裁判交换、盲裁判及共同失败集。

## References
- [arXiv v1](https://arxiv.org/abs/2612.11545)
