# MIRAGE: Benchmarking and Aligning Multi-Instance Image Editing
ID arxiv-2604.05180 | Ziqian Liu, Stephan Alaniz (Télécom Paris/IP Paris) | T06主/T02,T04,X01次；执行、策略、评价、数据；GO-E；material_update / Boundary refinement + Supporting evidence.
arXiv v1 2026-04-06，v2 2026-12-16，12-17 replacements；2026-12-09 MorEdit卡片曾引用v1（不宣称此前已独立通知），2026-12-18首个独立canonical及实质更新覆盖。原文 v1/v2选段、v2 Tables4/5、§3/4/5，未独立复现。更早公开材料未穷尽。decision_key: instance-bound-regional-early-diffusion-global-refinement-and-human-leak-audit.
目录：[回忆](#回忆) · [机制](#机制) · [版本与证据](#版本与证据) · [边界](#边界) · [References](#references)
## 回忆
问题：同图中多个相似实例接收各自编辑请求，怎样避免指令串扰和区域拼接破坏？v1已提出分支去噪，不将其冒充v2创新。v2以真实场景及人工泄漏审计加强证据。MorEdit是外部序数定位/验证/回退竞争路线；AutoRef多参考harness优化是互补接口，不同任务。
## 机制
在线：源图+复合指令→Gemma4-12B拆为 referring expression/atomic instruction→预测bbox并裁剪→各ROI早期并行去噪→目标latent注入全图→后期全局联合细化，背景由源图forward-diffusion参考轨迹锚定。离线不额外训练编辑器；MIRA-Bench人工指令/box+SAM2并人工检查。背景锚定不代表像素级无损。
## 版本与证据
v2 §3脚注明确将v1的100张合成样本替换为200张真实图（100 Wikimedia+100 COCO，3–5同类实例，5个原子编辑）。Table5盲评12人、32图、128独立pair、192 pair ratings/960 instance ratings：三开源骨干平均目标执行70.8→93.1%，保留48.5→74.6%，跨实例泄漏24.9→5.6%；偏好win74.3%、loss9.7%。同一研究者组织的受控人工评价，非独立复现。Qwen分支无伪影比例72.9→54.2%、major6.2→16.7%；自动PQ与人工伪影 Spearman -0.012（39.6% pair agreement），执行rho .552、AUROC .874；不能用综合VLM分替代局部验收。
Table4 FLUX.2 Klein：base PF6.768/Cons7.460/PQ7.113/overall6.938/68.79s；顺序344.41s/overall5.107；同VLM bbox crop-edit-paste 55.82s/overall6.551/PQ5.710；full 65.40s/overall7.268/PQ6.670；移除目标注入PF6.640，oracle grounding PF8.314 vs full7.919。作者同设置完整延迟包含VLM parsing/localization，不是手机实测；全局细化补偿拼接而非消除所有伪影。
## 边界
定位与执行的能力分账；局部图像语义形成与场景协调的调度可独立测试。适用于有空间可分目标的生成编辑，不能推广到任意跨对象物理作用或摄影非破坏性调节。固定同一骨干和预测框/预算，比较整图、顺序、crop-paste、早期区域+后期全局；报告目标、非授权泄漏、伪影、人类偏好、完整成本。未验证跨轮漂移/真实手机；无需改变现有修图路线。
## References
- https://arxiv.org/html/2604.05180v1
- https://arxiv.org/html/2604.05180v2
- https://github.com/ZiqianLiu666/MIRAGE
- https://arxiv.org/abs/2612.08699 (MorEdit)
- [主专题](../surveys/multi-turn-editing-preservation.md)
