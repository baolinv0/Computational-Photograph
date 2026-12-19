# AffectEdit: What Should an Affective Image Editing Metric Measure?
目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

- 作者：Kilichbek Haydarov, Digbalay Bose, Sanjoy Chowdhury, Sayan Nag, Mohamed Elhoseiny（KAUST / Adobe / University of Maryland）。
- ID arxiv-2612.28798；首次可核验公开/首传：2026-12-17 arXiv v1；2026-12-18 cs.CV 公告；首次覆盖/核验：2026-12-19。精确题名检索未找到更早公开原文，不代表全网穷尽。核验范围：官方 HTML 选定方法、实验及限制；非独立复现。
- T04 Q3/H1/H2 主，连接 T02/T06；评价、数据；GO-E（评价工程/反证）；Counter-evidence + Boundary refinement；decision_key: affect-target-shift-gated-by-scene-preservation.

## 快速回忆
问题：目标情绪改变与场景保护不能相互无限补偿。旧→新：独立情感分类和相似度、加权和 → 有方向的情感变化乘场景保留门。记住：完全不改和换掉整幅场景都可能骗过单一指标。下一步：固定候选池，插入identity、scene swap和真正只调色三个对照，独立审计目标达成、场景保留及局部伪影。

## 精读记录
输入源图、编辑结果、目标情绪；无需唯一GT输出。PAEF=(DA+ES)/2*C，DA为valence-arousal方向投影（截断负值），ES为目标类别概率变化（有符号），C为DINOv2-B/14 CLS余弦。软乘法门，不是严格布尔否决。全局C不敏感于正常颜色/光照改变，亦可能漏小对象错误。离线1,406编辑/5模型，约5人/编辑联合评分；62 rated swaps、200 identity controls；第一批定型，第二批留出；无需在评分上拟合权重，但有开发选择。Table2 Kendall tau-b .219/.229（全体/留出）、去门 .203/.215，swap误接收0% vs34%；top fifth失败2.1% vs4.3%。Table3三种情感分类器替换仍支持乘场景门；零样本CLIP变体 .253/.267 是留出后探索，非同等预注册；原分类器与EmoEdit训练数据同源偏置，作者指出人评EmoEdit第三而PAEF第一。Table4 filter-only 100样本 PAEF .248 vs Qwen3-VL-32B .050、InternVL3.5-14B -.090；总体VLM更好（第一批共享编辑器 .371 vs .213）。§6 A100 batch1 59ms/2GiB，计时零样本judge 1.3–3.6s；不能视为全部编辑成本。
历史：EmoEditor/ESMI（2024/ICCV2025）用情绪+变化区域加和；EmoEdit（2024/CVPR2025）训练情感编辑器；本次直接审计前类指标。ReSwap是授权反事实的互补路线（旧卡，仅作线索）；不是直接继承。反例：加和的高分内容替换、identity；乘积门无法解决情感分类错误。

## 证据边界
作者§7：加火会刷高愤怒/恐惧情感，最大编辑和特定颜色cue上较弱；仅一个benchmark，同源协议、四共享编辑器、英语国家人群；强滤镜和纯表情编辑缺失；代码/评分承诺录用后公开，未实测下载。人际一致性 .436 vs最佳judge .339（全体口径）；不等同摄影个性化审美或真实保真。无候选选优闭环/奖励训练收益证据。建议先做非补偿验收+细粒度保留，再按偏好排序，不直接替代Judge。
## References
- https://arxiv.org/html/2612.28798v1
- https://arxiv.org/abs/2403.08255
- https://arxiv.org/abs/2405.12661
- [ReSwap](arxiv-2612.16052.md)
- [IQA Map](../surveys/artifact-grounded-reward-and-verification.md)
