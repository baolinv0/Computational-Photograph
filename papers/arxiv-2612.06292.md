# RulerEdit: Quantitative Image Editing via 3D Rulers
ID arxiv-2612.06292 | Jinglin Chen, Shiyi Zhang, Zetong Zhao, Shilin Ma, Yansong Tang (Tsinghua SIGS) | v1 submitted 2026-12-03, official new listing 2026-12-04; earliest public evidence verified on listing (prior disclosures not exhaustive); first covered/checked 2026-12-05. T06 main, T02/T04/T05 secondary; spatial control/executor/target verification; PROBE / Bridge. Original selected sections and tables checked; no independent replication.
## 快速回忆
把“移动/缩放多少”的相对尺寸约束从自然语言转成可测量的3D ruler条件，而不是要求生成器理解数字prompt。不是多参考身份绑定新SOTA，而是可执行空间控制的邻接路线。
## 机制
用户或Agent选可见表面上的五点，以单目深度lift，依据相对参考长度和比例，投影/渲染目标控制：translation使用shifted scene，resizing使用swept depth-colored ruler surface。Blender合成配对训练专用FLUX.2-klein 4B编辑器适配。Agent使用点/距离/投影/Python工具，深度不连续需预警及预览；不是已知绝对尺度3D重建。
## 证据
Table6同backbone/训练的合成对照，median pixel error：translation text117.54 → 2D line6.47 → shifted4.36；resizing text38.07 → 2D line9.38 → 3D ruler5.95。大部分改善来自显式空间控制，相比强2D控制的3D增量较小但存在。
Table2真实采集/GT ruler，成功数RulerEdit93/105，GPT-Image-2 98/105，BoxCtrl31/105；成功子集median length error分别2.41%、15.51%、3.83%，不同成功子集不能直接作为无条件排名。Table3 Agent ruler vs GT ruler 5.11% vs 2.41%；Agent仍给定GT ratio和reference ruler，不是任意指令端到端。深度预测和代理评估不提供独立绝对度量真值。
## 关系/边界
BoxCtrl 2026 显式几何框/训练控制，PhyEdit 2026显式物理模拟，为竞争/互补路线；MAGPIE Blender proxy与AUTOREF冻结模型Harness是邻接机制，不能推断直接继承或其多参考收益。将计划→可度量控制→执行器→检查分层；旧判断是空间约束可由文本/框/代理表示，新增相对尺寸基准和3D控制的同backbone证据。遮挡、深度不连续、非刚性、绝对尺度、任意参考、未知模型迁移待验证。
最小实验同backbone同训练同指令对比text、2D、3D与Agent ruler，真实已测相对长度/位移、成功率、全样本误差和非目标保真同时报告。不默认修改已有Harness或多参照执行器。
主survey [多参考可执行空间控制](../surveys/multi-reference-executable-scene-control.md)；IQA Map Q3目标度量。
## References
- https://arxiv.org/html/2612.06292v1
- https://arxiv.org/abs/2612.06292v1
