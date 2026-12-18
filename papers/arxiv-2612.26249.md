# Lorikeet: A Unified Multimodal Model for Panoramic Photography, Perception, and Editing

- ID: arxiv-2612.26249
- Authors: Junsong Zhang, Ziyang Wang, Zhijie Shen, Yinxi He, Chunyu Lin, Lang Nie, Rongxin Xu, Tao Hu, Huaida Liu, Kang Liao
- First public verified: 2026-12-16 (arXiv v1)
- Current version checked: v1
- Main theme: T01; secondary: T03, T06
- System roles: execution, perception, editing, data
- Verdict: PROBE
- Map change: Bridge + Problem reframing
- Verification: original PDF, selected method/experiment pages and official arXiv metadata; no independent reproduction

## 快速回忆

问题：全景相机通常先把双鱼眼拼成 ERP，再分别交给超分、深度、分割、描述和编辑模型，重复学习球面连续性与畸变。

旧→新：一个 prompt-guided ERP canvas 同时接收相机原生双鱼眼或 ERP，统一 13 个摄影、感知、语言和编辑任务，不设任务专属 head/adapter；任务包括拼接、超分、深度、法线、实例、描述、修补、外扩和对象增删。

记住：**最有价值的是把 camera-native 双鱼眼作为统一模型输入，而不是“13 项任务”这个数量。**

下一步：先测 seam、极区、跨镜曝光/白平衡和运动视差四类全景专有失败，再谈统一模型替代流水线。

## 精读记录

作者与 DJI 署名团队构建全景多任务数据联合训练，论文在自建测试集和公共基准上声称与专用模型有竞争力，并承诺发布代码、模型和数据。当前公开证据仍是作者结果；“将发布”不是已核验可复现资产。

### 批判性判断
统一生成 canvas 可能共享球面先验，也可能在精确几何、色彩一致性与开放式编辑之间产生冲突。需要单独核验真实双鱼眼相机、动态物体、曝光差、近景视差和 seam；没有端侧内存、功耗和实时 8K 全景证据。DJI 作者署名不等于产品部署。

## 方案回忆
作为“采集域→ERP→感知/编辑”的联合系统边界参考，优先复用相机原生输入与跨任务一致性测试。

## 裁决与行动
PROBE：等代码/数据落地后做真实双鱼眼小样本复现；现阶段不替代生产拼接链。

## References
- https://arxiv.org/abs/2612.26249
- https://oceanwzy.github.io/Lorikeet/
