# Multi-Camera for Multi-Illuminant White Balance
ID: arxiv-2612.05766 | Sara Lumbreras-Navarro, David Serrano-Lozano, Michael S. Brown, Maria Vanrell, Javier Vazquez-Corral (UAB/CVC/York) | arXiv v1 submitted 2026-12-03 UTC; official new listing 2026-12-04, earliest verified public evidence; earlier disclosure not exhaustive; first covered/checked 2026-12-05.
T01 main; T02/T05/X01 secondary; state, multi-observation, estimation, data; Capture C2/C4/CH1; GO-E / Bridge + Boundary refinement. Selected sections/tables checked; not independently reproduced.

## 快速回忆
在多照明场景，仅主摄的有限视野和单一光谱响应可能丢失照明证据；将其他摄像头的图像作为上下文，不要求像素级配准，也不直接融合输出RGB。分别检查视野补充和不同传感器光谱响应的价值。不是新曝光/焦点控制器。

## 精读与证据
- 输入：各摄像头去马赛克RAW/log-chrominance。共享卷积提取特征，跨视角patch tokens联合attention（无位置embedding），仅主视角解码WB log chrominance；由输入与WB的比值推导像素级illuminant。训练对主视角WB GT计算MSE（排除色卡）。参数164K固定，跨视角token数增加仍带来attention成本。
- LSMI: 由955张Nikon图中筛选655组Nikon/Galaxy对应图像；主视角半视野裁切、support较宽，保留原split，跨设备而非手机同步双摄。模拟多光源：从单灯差分构造光源分量、逐灯跨相机CCM后合成；模拟建模可能有利于跨相机条件。
- Table1真实混合光：Nikon primary，ReMIWB 2.44°→1.78°；Galaxy primary，单图LSMI-U 2.38°，ReMIWB 2.40°，本文1.55°（mean angular error）。多个baseline而非同一算法只加镜头的全部效果。
- Galaxy S25 Ultra，257场景×3相机=771 RAW，**单光源**、设备AWB元数据为目标（非物理像素级illumination GT）；三折验证。Table3 ST主、ST单独训练1.61°，ST+T+W 1.41°；训练三视角但测试去掉两辅助1.73°。W/T单辅助1.43/1.45°，±64px平移测试约1.42±.01°；最广角作主时增加辅助未显示同样收益。说明主视野缺失与缺失辅助的训练测试失配均重要；不能归因于光谱差异一个因素。
- 前序：Abdelhamed CVPR21 两相机全局illuminant、几何对齐与跨相机映射；LSMI ICCV21 单灯差分得到真实多光源数据；ReMIWB ICCV25 同领域/同组相关基线，以WB presets融合。明确引用关系不等于直接继承。与CHROMA-MILL低光混合照明、Beyond CCT 光谱条件CCM是并行/互补证据。
## 判断与行动
此前局部AWB主要依赖同图空间证据；现在可额外测试多视角观测，但应分离宽视野和异光谱收益。最小实验：固定主RAW/标注及模型预算，比较同机宽视野、异机同视野、两者结合、无辅助；真实混合灯/移动/遮挡/跨未见传感器分层，统计angular error及实际最终RGB ΔE、延迟/带宽。非端侧实测；无真实手机空间多光源GT，不能据此替换当前3A。代码/数据待公开核实。 
主survey: [照明与AWB](../surveys/low-light-raw-awb-illumination.md)；交叉[Capture Map](../surveys/task-conditioned-capture-selection.md)。
## References
- https://arxiv.org/html/2612.05766v1
- https://arxiv.org/abs/2612.05766v1
- https://openaccess.thecvf.com/content/CVPR2021/html/Abdelhamed_Leveraging_the_Availability_of_Two_Cameras_for_Illuminant_Estimation_CVPR_2021_paper.html
- https://openaccess.thecvf.com/content/ICCV2021/html/Kim_Large_Scale_Multi-Illuminant_LSMI_Dataset_for_Developing_White_Balance_Algorithm_ICCV_2021_paper.html
