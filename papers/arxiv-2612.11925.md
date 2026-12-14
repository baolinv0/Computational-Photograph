# PhotoPeel: Decomposing Photos into Multiple Layers

- 作者：Mridul Khurana, Anirudth Nambirajan, Philippe Bouttefroy（Virginia Tech / Apple）
- [arXiv v1](https://arxiv.org/abs/2612.11925v1)，[alphaXiv 原文](https://www.alphaxiv.org/abs/2612.11925)；v1 2026-12-07 19:01 UTC；12-10已覆盖候选并有专题讨论，12-14历史回填，非新提醒。原文正文/附录表3/5/7/9/11核验，非独立复现。
- T02 主，T06/T03/T05/X01 次；执行/数据/训练；GO-E；Bridge + Engineering maturity；decision_key: rgba-editable-state-frozen-rgb-vae.

## 回忆卡
问题：把照片分解成可重用、可合成的对象外观和 alpha，而非仅分割可见区域。固定 RGB VAE 对前景颜色和灰度复制三通道的 alpha 分别编码，再以 channel concat 联合扩散；同时预测清洁背景，另用 fusion adapter 合成光影。历史锚点：LayerDiffuse、RevealLayer、Qwen-Image-Layered（2025），均非首创图层编辑。不能把对象层与摄影调节层或物理内在分解混同。
离线：170k合成摄影场景/396k RGBA前景，约150k基础及20k遮挡 refinement，FLUX.2 klein 9B LoRA，1024²最多5前景；数据为生成配对，隐藏对象不是实拍真值。在线：图+对象mask → 前景RGBA及无对象背景 → 可执行图层操作或另一个生成式fusion。没有完整Agent策略或长期编辑漂移实验。
## 作者证据
Table3合成heldout PhotoPeel-bench 218场景、509前景，BG PSNR29.00 vs RevealLayer24.03，FG33.78 vs30.99。Table5 37个遮挡>10%层，遮挡区mIoU Stage1 .204→Stage2 .734，RevealLayer .627。Table7同FLUX2 VAE round trip alpha PSNR49.63 vs LayerDiffuse trained36.59，非整模型输出。Table11 channel concat37.5 vs sequence51.2s/img，OmniPaint BG PSNR24.61低于25.11，AIM500 SAD28.7 vs28.3，速度与质量取舍。Table9 alpha loss SAD32.7→28.7，OBER BG31.29→31.13。已分离的 RGB 不等于源像素完整保留；补全是假设，融合可能改变内容，真实多轮/手机未证。
**系统判断**：可编辑状态是控制接口；显式层可避免重复生成未改层，但须测首次分层误差和依赖效果。对于无需移动对象的摄影调节，保留原图+确定性调节层是强简单基线，不应强制生成 RGBA。最小比较：固定源/任务，直接mask调节 vs RGBA分层再调节，核验边界、非目标变化、重复编辑漂移及总成本。
主关联：[多轮编辑保真](../surveys/multi-turn-editing-preservation.md)；[物体场景合成](../surveys/object-scene-composition-and-relighting.md)。前序 [Qwen-Image-Layered](https://github.com/QwenLM/Qwen-Image-Layered)。
