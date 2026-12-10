# DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

ID arxiv-2612.12225；Haoxiang Rao, Kailai Feng, Yuxiang Wei, Bo Chen, Yang Pan, Wei Zhou, Chun Liu, Xiaoming Li, Fang Zhao, Caifeng Shan, Jagmohan Chauhan, Yuan Gao, Daniel K. Du（ByteDance、南京大学、UCL）；v1首传2026-12-08，12-09官方新公告，首次覆盖/核验12-10；更早项目公开未闭合。主X01，次T02/T06/T03；执行/训练/部署；GO-E，Engineering maturity + Boundary refinement；原文v1经alphaXiv全文文本提取，§4、§5、Tables1–6选段核验；作者设备实测，非独立复现。decision_key: mobile_multi_reference_editor_cost_scaling_and_selective_precision.

## 快速回忆
在同一小型生成骨干上支持单图和多图编辑，并真正拆账参考数增加后的手机推理时延。0.39B是DiT骨干，不是完整模型。DreamLite前作单输入固定分辨率；SnapGen/SnapGen++偏T2I；本作将多参考合同带入紧凑执行器。与AUTOREF外层参考组织互补，未验证Agent联合系统。

## 精读记录
在线：文本→Qwen3.5-0.8B；参考RGB→TAEF2(2.68M, 8x下采样)；卷积wing再4x空间降采样（DiT token grid H/32×W/32）；目标和参考tokens拼接、3D-RoPE区分来源；20层（首末各2层full attention，中间16层linear attention），独立text cross-attention，4步生成→upsampling wing→VAE解码。支持最多4个参考；非RAW/TM或独立保真验收。
离线：渐进多任务预训→筛选合成数据SFT→生成expert以server teacher OPD，编辑expert以reward优化→按任务路由双teacher OPD合并成单学生→20步teacher对学生4步状态做step distillation→DMD2分布匹配。教师与reward的贡献不可全归于架构。
Table6 1024×1024四步，iPhone17 Pro T2I/1/2/3/4 refs E2E 1.926/2.782/3.685/4.771/5.333秒，峰值physical footprint 1791/2458/2507/2615/2859 MiB；Xiaomi15 Pro 2.069/6.866/10.659/31.695/44.975秒，PSS 1385.3/1440.3/1455.3/1437.9/1502.5 MiB。Android 4ref DiT 43.048秒，占总时延约96%。§5.4协议从prompt到内存PNG，排除加载/编译/warmup/写盘，一次warmup+三次测量；两平台memory口径不同，不能直接作同口径比较。
Table5 M2/Core ML ALL，固定seed/prompt，相对全FP32参考：DiT全FP16 nMAE12.95%，仅linear attention core保FP32降至1.75%，时延1.964→2.416s；W8A8部署失败；选用混精配置10，总文件1485.55MiB、2.190s、2480.68MiB峰值、nMAE6.24%。nMAE不是人类质量或场景GT。
Table1 不同基线默认分辨率/步数，非固定计算公平比较。DreamLite2-mobile和非mobile存在分数退化；长文字准确性仍弱（§6）。作者原文Figure10有设备样例；不等于商品APP上市或持续热负载验证。

## 证据边界
真实硬件作者结果是主要价值，不是多参考生成新原理。未验证4K、RAW、长文本、复杂局部颜色保真和真实Agent多调用总成本；OPD/RL训练成本及独立复现待补。强简单基线：固定模型、任务与输出质量目标，逐个增加参考并测边际成功率、延迟、峰值、热稳态，比较拼图/裁剪/直接单图执行；不以参考越多或更快推理直接推导质量更好。

## References
- https://arxiv.org/abs/2612.12225v1
- https://echrao.github.io/DreamLite2/ （项目页访问待补）
- [多参考可执行控制](../surveys/multi-reference-executable-scene-control.md)
- [高效生成恢复](../surveys/efficient-generative-restoration.md)
