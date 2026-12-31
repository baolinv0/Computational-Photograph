# 多参考图像生成：参考绑定与可执行空间控制
T06 主 / T02,T04,T05,X01 | 2026-11-26 初建。与 [CameraPaper AgenticIR](https://github.com/baolinv0/CameraPaper/blob/main/knowledge/imaging-agent/agentic-image-restoration-survey.md) 互补；不是另一套恢复 Agent 总综述。
## 问题边界
输入多张参考+意图，输出满足指定主体/外观/相互关系的图像；区分选择哪个对象、长什么样、放在哪里、如何接触。非目标：真实恢复中的不可见事实重建或色彩-only修图。
## 竞争路线
| 路线 | 在线输入→控制→输出 | 训练/证据/失败 |
|---|---|---|
| Scone (2025-12-14, CVPR 2026) | refs+instruction→understanding expert→generation expert | 训练语义对齐/attention mask；SconeEval distinction 与 composition；不是外部几何执行 |
| [AutoRef](../papers/arxiv-2609.35530.md) (2026-09-28) | refs+instruction→优化后 harness→冻模型生成及诊断选择 | 离线 coding agent 搜索 harness、proposal/selection split；无 adapter 训练；不同 benchmark 与 MAGPIE 不可横比 |
| [PreciseGen](../papers/arxiv-2612.47191.md) (2026-12-29) | 指令/源图→对象框与描述→生成塔硬区域路由+边界RoPE→图像 | 360K数据适配；同计划硬路由与亚token边界增量；非多参考身份GT或3D几何闭环 |
| 文本/2D layout | refs+instruction→实体文字或 bbox→生成 | 表达遮挡、接触、姿势受限；MAGPIE Table4 分别适配对照 |
| MAGPIE (2026-11-24) | refs+instruction→Blender proxy program→几何+视觉检查/修订→render+refs→适配后 generator | target-assisted 3187对训练，LoRA；Table3/8 支持条件适配和场景修订；外观-only排除 |
| [LayoutRecall](../papers/arxiv-2611.33885.md) (2026-11-25) | current image + calibrated layouts/camera + history → box-local appearance tokens → adapted editor | historical observed appearance, not unseen geometry; per-op LoRA; returning objects and views, not arbitrary reference binding |
| Code-as-Room (2026-05-18) | top-down reference→Blender program→3D room | 相邻可执行表示，3D是最终输出而非2D生成条件；仅摘要核验 |
| [RulerEdit](../papers/arxiv-2612.06292.md) | 图像、相对参考长度、五点→3D ruler→shifted scene/swept surface→适配编辑器 | 相对尺寸控制；非多参考身份绑定；合成训练/真实测试，深度与测量误差 |

| [DreamLite2](../papers/arxiv-2612.12225.md) (2026-12-08) | 1–4 refs+指令→紧凑DiT内部来源RoPE和混合attention→4步端侧编辑 | 执行器而非harness；参考数增加导致平台特异成本，详见[端侧部署](mobile-isp-and-event-hdr-efficiency.md) |

| [FaceRoute](../papers/arxiv-2612.30379.md) (2026-12-18) | refs+prompt→冻结editor内参考key强度控制 | training-free；跨照片身份与复制倾向分测；同强度复杂路由未获可靠增量 |

## 证据与判断更新
DreamLite2增加执行器/部署维度：AUTOREF优化输入组织和候选搜索，DreamLite2压缩实际执行器，二者互补但未被联合验证。Table6 1024²四步 iPhone 1→4 refs 2.782→5.333s，Xiaomi 6.866→44.975s；因此harness的参考选择不能只看语义相关性，需实测参考数和完整调用预算、边际目标达成率。长文本/高精度保真仍待验证；不能据速度断言多参考冲突消解已成熟。


[新 MAGPIE 卡片](../papers/arxiv-2611.32462.md)。DreamOmni2 FLUX base 38.87, standard SFT 48.90, proxy only 46.08, full 67.08；Qwen proxy only 42.01→29.47 是反例。固定 adapted FLUX 0/3/6轮 53.61/61.13/67.08；SconeEval 同近似计时预算 best-of-six vs full 8.42/9.05。不是统一冻结 harness 的证明；人工选择时间未计。3D 先验不是新独立物理测量，也不保证最终生成准确。
旧判断：外层 harness 优化可改善多参考输入解释和候选选择。新判断：可检查中间状态（geometry proxy）是独立控制轴，但执行器对该表示的可读性是必要条件；有些模型 zero-shot 退化。不变：可达/发现/选择分开，几何验收不能替代像素验收。
## 2026-11-27：历史证据怎样绑定到移动的物体？
旧地图关注“参考是谁、放在哪里”。LayoutRecall 增加跨轮证据可用性：正确布局不足以恢复已经退出当前画面的物体外观。与 MAGPIE 的当前空间目标可执行验证互补，与 AutoRef 的参考解释/候选搜索处于不同控制轴。没有直接继承证据。
- **BoxCtrl / Thinking in Boxes**（2026-06，原摘要与后者项目页核验）：用户源/目标3D框给定几何变换，前者合成SFT+真实RL，后者合成场景+Objectron训练；为 LayoutRecall 直接引用和实验基线，不声称后者继承代码。
- **LayoutRecall**（11-25 v1，11-26 公告）：给定相机/3D框，SAM3+射线把历史VAE token寻址到物体ID和局部框表面，按目标视角投影；操作专属LoRA和匹配attention训练；非通用多参考生成。Table5 synthetic ten-round Back PSNR full/last2/no mem=23.75/19.18/15.71 dB；Table3 SeeThrough3D编辑成功率0.816高于LayoutRecall 0.732，保真与编辑成功仍存在 trade-off。真实COCO仅10条十轮，Back比较历史而非真实新视角GT。
- **AutoRef 旧锚点补齐**：Table4等3生成预算去complaint revision 7.37→6.99（以同prompt采样替代），因此不能说论文完全没有等预算修订对照；尚缺按诊断准确率与目标错误修复率拆分。Appendix I Qwen五参考1.89→1.87且87/96全部候选被hard-failure标记（作者判定）；候选可达、发现、选择独立。
判断变化：几何proxy不仅可作目标控制，也可作历史证据索引。关键区别是目标状态、历史观测、生成器对证据的利用三者独立。当前最强替代是同历史token/训练预算的原始参考检索；旧图可能被生成错误污染，不能把回忆等于事实恢复。
在线独立分支：已知布局+当前图+历史→对象绑定→重投影token→适配生成→写回；离线GT两编辑序列+对应监督；可选Agent判断历史是否可信再写回（设计假设，原文无独立验收层）。不将这些路线拼成已验证系统。GO-E：仅针对反复空间编辑。无手机、通用多参考或真实恢复增益证据。
## 相对尺寸与测量接口（2026-12-05）
RulerEdit PROBE：文本数字不必由生成器直接解释；规划层先构建相对3D度量，再渲染深度控制图。与MAGPIE可执行代理、BoxCtrl几何框、PhyEdit物理模拟及AUTOREF harness优化是竞争或互补机制，非直接继承。
同FLUX.2-klein 4B合成训练对照Table6，translation median px：text117.54/2D6.47/3D4.36；resizing38.07/9.38/5.95。主要增量先来自显式空间条件，再来自3D深度控制；不是所有收益由3D产生。Table2真实GT ruler成功93/105，GPT-Image-2 98/105，成功子集相对长度中位误差2.41%/15.51%；不同成功集需同时报告。Table3 Agent ruler 5.11% vs GT 2.41%，Agent仍获GT ratio和reference ruler，未验证任意用户指令。
旧判断→新增：几何代理可控制布局→进一步将尺寸与位移变成相对可量化目标；不变：多参考身份、引用归属及非目标保真需单测。离线Blender配对训练专用editor；在线用户或Agent选点→深度lift→relative ruler→渲染控制→editor→独立测量验收；不能从单图得到绝对长度。若不确定深度应预览/拒绝而非强行编辑。最小实验同编辑器text/2D/3D/Agent ruler、真实测量GT、全样本误差和非目标一致性；不替换现有多参考Harness。交叉IQA Map Q3。来源 https://arxiv.org/html/2612.06292v1 。

### 2026-12-09 交叉连接：参考绑定与序数身份不是同一个问题
[MorEdit](../papers/arxiv-2612.08699.md)锁定单张原图中同类实例的序数身份，再在当前画布定位与执行；AUTOREF 处理多张外部参考与工具harness。两者共同抽象为“先确定引用对象，再组装可执行证据”，但输入合同与监督不同，非直接继承。类型化重定位/重分割/重编辑可作为多参考冲突修复的待验接口；现有多参考保真、绑定和成本证据不因此改变。主比较见[多轮编辑](multi-turn-editing-preservation.md)。

### 2026-12-18｜交叉边界：同图相似对象与跨图参考绑定
[MIRAGE v2](../papers/arxiv-2604.05180.md) 研究同一源图的多实例编辑，不是多参考生成，也不是AutoRef继承。其早期ROI分支→全局细化、背景轨迹约束可作为可执行空间控制候选；200真实图人工泄漏审计支持局部执行价值，但全图伪影和跨参考身份、布局冲突尚待验证。主专题：[多轮编辑保真](multi-turn-editing-preservation.md)。不以单图结果改变多参考策略或新增重复正文。

### 2026-12-22｜参考强度与身份绑定必须分开（FaceRoute）

[FaceRoute](../papers/arxiv-2612.30379.md) T06/T02/T04，GO-E / Counter-evidence + Boundary refinement。冻结Qwen/FLUX，目标query到参考key加log(alpha)，全参考或脸部key；无需训练。MultiID-Bench P2 Qwen W1.5 sim_GT .3892→.4214，同时sim_ref .5466→.6056、CP .1848→.2289（Table1 IQR汇总）。1125个3–5人MultiHuman，FLUX Multi-ID27.9→34.3，人数85.0→84.9%。§8：43比较中37/36落入face-local强度扫描的身份/复制插值范围，校正后无可靠额外收益；非等效证明，P3小、回顾性匹配、有限seed。复杂路由可改变参考访问强度，但不能据此归因绑定、内容解耦。既有MultiID-Bench跨照片GT审计为直接前序；AutoRef在外层组织/选候选、MAGPIE显式几何与此互补（分析推断）。
旧判断：更精细的参考路由可能改善绑定；新判断：必须在匹配参考强度或sim_ref下证明跨照片身份、复制倾向和逐人绑定的增量。不变：可达、发现、选择分测。在线refs+prompt→可选logit强度控制→固定editor→独立绑定/质量验收；离线用未输入同人照片、逐人最差值与位置标注审计；无GT在线强度自动选择尚未验证。固定seed/预算、先简单alpha sweep，再复杂路由；不盲目加入Agent。IQA Map Q3/H1交叉；原文 https://arxiv.org/html/2612.30379v1 。

### 2026-12-23｜AutoRef v2: 跨评价器审计与分目标边界
[原卡更新](../papers/arxiv-2609.35530.md)，v2 Dec21；Appendix H.8/Table18对同133留出四参考任务复评，GPT-5 5.23→6.99、Gemini2.5 Flash 3.47→4.92，配对差区间均正；DINO人物和HPSv3无可靠改善，背景DINO改善。Table17对Best-of-3有可靠增量，但对Nano Banana Pro未证优势。旧→新：优化单评价器有过拟合疑虑→跨两模型评分改善支持综合任务收益→不变：单次搜索及单目标身份/美学、工具成本和失败边界未解决。v1人评不是v2新证据。
[Agentic Verification](../papers/arxiv-2612.32764.md)为互补检查路线：先冻结任务合同，再执行候选验收；未证明与AutoRef联合收益。在线保持独立验收与预算，离线固定生成器/任务拆分搜索harness，再换独立评价器与逐参考真值审计；不因分数提升替换身份绑定执行器。

### 2026-12-31｜从正确框到精确生成执行：PreciseGen
[PreciseGen](../papers/arxiv-2612.47191.md) GO-E / Bridge + Boundary refinement，T06主、T02/T04/T05/X01交叉。明确引用[MetaPoint](https://arxiv.org/abs/2606.05031)的坐标token机制及[SpatialEdit](https://arxiv.org/abs/2604.04911)的几何benchmark；与AutoRef外层组织、MAGPIE可执行3D代理是竞争/互补控制位置，不是直接继承。相同计划的Table6，COCO-MIG mIoU / 匹配框MAE：文本62.50%/125.46px、特殊token69.82%/113.32px、硬区域路由74.99%/28.71px、路由+边界RoPE82.48%/6.69px；SpatialEdit IoU .182/.309/.713/.826（分别对应四行）。测量1024²，只计算GPT检测后匹配实例，遗漏与重复另验收；SpatialEdit-16B .804、MetaPoint为同底座重实现。Table8合成编辑数据仍贡献IoU .809→.826。无需新增参数但优化生成塔需32 A100、3000步，非冻结harness或训练免费。计划错误、原位残影、细纹理/文字损伤仍存在。旧判断：可执行表示与执行器适配独立；新证据：二维布局目标还须跨越patch量化误差，硬区域绑定与边界位置编码在该实验有独立方向的增量；不证明真实3D或多参考身份绑定。Q3验收交叉[IQA Map](artifact-grounded-reward-and-verification.md)。

## 完整系统与行动
目标由指令/引用关系定义；在线 parse→结构控制→候选→独立评价；离线从数据筛选/结构监督训练 adapter 或独立 harness 搜索；Agent 控制层独立记录 proxy 失败和 final output 失败。成本分别统计构造/校验/生成/人工，不能只报 generator。最小测试 fixed refs/target/seed/train budget，先无 proxy vs frozen proxy，再与适配、2D及等预算 sampling对照。若目标只涉及 texture/color，不使用几何 proxy。GO-E for structural composition only.
**2026-12-31 接口细化：** 用户确认的目标与对象引用→规划框/代理/文本→匹配执行器可读条件（文本、硬路由、边界位置或3D render）→生成→布局、身份、非目标变化与伪影分账验收。离线适配与harness搜索分别计成本；Agent可选择控制表示，但不能把计划正确当执行正确。固定oracle计划、数据和采样预算先测跟随，之后换预测计划测规划误差。多参考联合接口未验证。
## 缺口
FaceRoute：自动选择强度、独立位置绑定、人评自然度、预注册等强度多seed检验仍待补；不能将参考相似度当跨照片身份真值。
MAGPIE 代码/权重实可用性、正式人评 final fidelity、开放多参考冲突、与 AutoRef 同数据同预算匹配、ContextGen/ConsistCompose/SeeThrough3D 原文及 NVIDIA 3D-guided blueprint 实现；这些是 backlog，不是独立复现或新作。历史锚点不占新增名额。
## References
- https://arxiv.org/html/2612.47191v1 (PreciseGen) · https://luo0207.github.io/PreciseGen/
- https://arxiv.org/abs/2606.05031 (MetaPoint) · https://arxiv.org/abs/2604.04911 (SpatialEdit)
- https://arxiv.org/html/2611.33885v1 (LayoutRecall)
- https://arxiv.org/abs/2606.23270 (BoxCtrl, abstract)
- https://arxiv.org/abs/2606.20556 (Thinking in Boxes, abstract)
- https://arxiv.org/html/2609.35530v1 (AutoRef, Table4/Appendix I)
- https://arxiv.org/abs/2512.12675 (Scone)
- https://arxiv.org/abs/2609.35530 (AutoRef)
- https://arxiv.org/html/2611.32462v1 (MAGPIE)
- https://arxiv.org/abs/2605.18451 (Code-as-Room)

## 2026-12-02 历史补录｜几何感知多参考全景 AnyStitch
[AnyStitch](../papers/arxiv-2611.37898.md) 主 T01，次 T03/T02/T06/X01；GO-E / Bridge + Boundary refinement，已在历史漏检审计讨论，非新通知。2025 [Generative Panoramic Image Stitching](https://arxiv.org/abs/2507.07133) 已做多参考生成式拼接；[PIS3R](https://arxiv.org/abs/2508.04236) 用重建点云→重投影→生成补洞；前序均为原始摘要核验。AnyStitch 在 DA3 几何条件下把局部/中值深度的投影位置分别注入不同 attention heads，保留原始 patch features，然后空间窗口生成与记忆传递。不是首创生成式拼接。Table3 合成 GT geometry vanilla 13.71→图像空间投影20.72→HPRoPE21.39 dB；几何信息贡献大，独立位置注入增量+0.67，不能外推估计几何。2K约5min/40GB等效A800，拥挤运动仍错；无事实保真保证。离线3DGS配对监督；在线多图+目标投影→DA3→HPRoPE+窗口记忆→全景；无外部Agent。与 MAGPIE 显式目标布局、LayoutRecall 历史证据寻址互补，非同一任务。与[华为多长焦RefSR](../papers/arxiv-2611.41664.md) 都面对多参考对应，但后者的广角锚与实际细节回填约束更强，不能直接互作基线。可比较轴是输入观测、目标视角合同、是否生成已测区域、可测真实性、预算。待同估计几何、同模型预算比较像素投影/位置编码和动态场景；原文 https://arxiv.org/html/2611.37898v1 。
