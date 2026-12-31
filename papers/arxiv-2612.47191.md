# PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models

- ID: arxiv-2612.47191; PreciseGen.
- Authors: Yawen Luo, Nanxuan Zhao, Ziwen Chen, Difan Liu, Haitian Zheng, Krishna Kumar Singh, Yiran Xu, Tianfan Xue (CUHK MMLab / Adobe Research / CPII).
- Earliest verified: arXiv v1 submitted 2026-12-29 18:59 UTC; first covered / checked 2026-12-31. Official project page date not independently established; earlier disclosure not found in exact-title query, not exhaustive.
- T06 main; T02/T04/T05/X01 secondary; roles strategy, execution, training, data. GO-E / Bridge + Boundary refinement.
- Verification: original HTML v1 selected methods, §5 Tables 3,5,6, supplementary §§9,12,13 Tables 7–8; official project page. No independent reproduction/download of weights.
- Canonical survey: [多参考可执行空间控制](../surveys/multi-reference-executable-scene-control.md).

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

## 快速回忆
空间目标用数字写对，并不表示生成模型能遵守。把理解塔输出的对象框+描述变成生成塔可执行注意力约束：Region-Aware Routing Attention限制对象描述可被哪些视觉token读取；Boundary-Aligned RoPE补patch量化造成的框边界精度损失。不是首次空间计划：MetaPoint以特殊坐标token/位置编码连接规划与生成，SpatialEdit用Blender构建精确几何数据和训练。PreciseGen明确引用两者，独立增量在按框路由与亚token边界注入；不是多参考身份保持的验证。

## 精读记录
在线：输入文本或源图+指令→理解塔输出对象框/描述（编辑为目标对象）→原指令和计划进入生成塔→按框路由描述→边界视觉query对对应caption的2D RoPE空间位置作边界对齐→flow生成→图像。可用外部更强planner；未建立独立计划核验闭环。离线：PreciseGen360K，Fine-T2I/ConceptEdit为主要来源，VLM过滤/实例标注，GPT合成空间编辑并重标实际框和指令；SenseNova-U1，32 A100、3000步，优化MoT generation与flow模块，迭代45%实例生成/45%编辑/10%通用T2I；另适配BAGEL。无新增可训练参数不等于训练免费。
Table 6 同设置同计划消融（COCO-MIG mIoU % / 匹配框MAE px / SpatialEdit-Bench目标框IoU）：text 62.50/125.46/.182；special text 69.82/113.32/.309；soft attn weight 59.95/69.81/.485；region routing 74.99/28.71/.713；routing+special token 74.70/27.94/.719；routing+boundary RoPE 82.48/6.69/.826。MAE在1024²按检测后匹配对象平均，排除漏检和多余对象（Suppl §9 GPT-6.1-sol检测/匹配）；不能解读为全部实例或真实像素精度。
Table 3 SenseNova-U1 .176→.826 positional IoU；SpatialEdit-16B .804。Table5 T2I-CoReBench mean base82.8/native83.5/plan-as-prompt82.9/ours85.2/external GPT plan86.3；Table8 去GPT空间数据IoU .809→完整.826，表明数据也贡献。MetaPoint是作者同底座/数据重实现，不是其官方发布模型。
## 证据边界
强增量主要体现空间条件接口，而非单纯更聪明规划；各消融含训练策略差异，不是零成本推理替换证明。框IoU不等于实例身份、真实纹理与摄影保真。Fig15仍有原位残影、花纹和数字损坏；依赖计划质量，未验证复杂3D接触/遮挡、多参考冲突及手机E2E时延。项目页有代码/模型/数据入口，未下载运行。与AutoRef冻结harness搜索、MAGPIE外部可执行3D代理、MetaPoint内部坐标控制是互补/竞争轴；不是已验证联合系统或直接继承AutoRef。建议固定oracle计划、数据/训练和采样预算，对比文本、特殊token、硬框路由、边界RoPE；按布局误差、遗漏/重复、保护区像素与独立人工验收分别评估，再替换预测计划测可发现性。生成器候选可达性和Judge选择能力仍独立。
记忆锚点：计划正确≠计划能被执行；框内token正确≠框边界/内容保真。

## References
- https://arxiv.org/abs/2612.47191 ; https://arxiv.org/html/2612.47191v1
- https://luo0207.github.io/PreciseGen/
- MetaPoint, https://arxiv.org/abs/2606.05031 （原摘要重新核验）
- SpatialEdit, https://arxiv.org/abs/2604.04911 （原摘要、官方benchmark页重新核验）
- [AutoRef](arxiv-2609.35530.md), [MAGPIE](arxiv-2611.32462.md)（本轮原摘要重核）
