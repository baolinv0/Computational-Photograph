# FLASH: Efficient and Faithful High-Resolution Image Editing with Sparse Cross-Resolution Denoising

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据与成本](#证据与成本) · [边界与关系](#边界与关系) · [纠错轨迹](#纠错轨迹) · [系统证据补核](#2026-12-02-系统证据补核) · [References](#references)

身份：`arxiv-2611.04416`｜arXiv v1 2026-11-03｜首次覆盖 2026-11-06，保留原日期。  
作者：Maosen Zhao、Xianfang Zeng、Pengtao Chen、Peng Ye、Gang Yu、Jiayuan Fan、Tao Chen。  
团队：Shanghai Innovation Institute、Fudan University、StepFun、The Chinese University of Hong Kong。  
核验：2026-12-02；v1 原始PDF首页、方法、表1–3、forward诊断及附录选段；未独立复现。  
主题：T02；连接T03/X01；系统角色：执行、训练、部署；裁决 **GO-E / Engineering maturity + Bridge**。  
Canonical survey：[高分辨率恢复、生成与编辑](../surveys/high-resolution-restoration-generation-editing.md)；产品侧复用[既有手机高分辨率编辑专题](https://github.com/baolinv0/CameraPaper/blob/main/trend_analysis/functions/mobile-high-resolution-editing.md)。

## 快速回忆

- **一句机制**：在同一个编辑器中，用低分辨率分支组织全局语义，用高分辨率分支读取局部原图细节，并对齐空间位置与扩散状态。
- **旧→新**：低清编辑后接独立SR、或昂贵的稠密高清编辑，增加同一Transformer内跨分辨率协作路线。
- **记住**：高清原图是细节条件；仅把低清编辑结果放大，不能描述其完整机制。
- **价值**：有同文稀疏算子、主质量配置和渐进推理证据，但这些计时不能拼成同一个倍速结论。

## 精读记录

FLASH以FLUX.2 Klein Base 4B为骨干，冻结1K分支，高清分支用rank-32 LoRA适配。输入包含文本、低清带噪目标、低清源图、高清带噪目标和高清源图。1K分支保持内部全attention且不读取高清分支；高清query访问局部Halo中的高清源图/目标，以及空间对齐的低清带噪目标。[1，§3–4]

分辨率相关的扩散状态映射与spatial YaRN处理尺度变化；按低清父单元重排token以执行稀疏算子。主配置R=3，2K/4K的Halo宽度分别6/12。[1，§3.3]

可选渐进路径先执行1K前缀；在干净图像估计处VAE解码→RGB放大→VAE重编码→重新加噪，再继续同一编辑器的高清去噪。放大只是中间初始化，不是独立SR模型的最终输出。[1，§3.4]

## 证据与成本

| 测量 | 原文配置及结果 | 可得结论 |
|---|---|---|
| 4K单次forward诊断 | 独立R=1；attention约15.2→0.60s；total forward17.33→4.13s | attention约25.3×、总forward约4.2×，不等于主配置整次编辑 |
| 主4K编辑 | R=3；Direct309.69s；Progressive K=12为215.31s | 端到端减少30.5%，同时部分质量指标下降 |
| 主评价 | VINS-4KEval，2K/4K；HaarPSI全图、mPSNR/mSSIM保持区、mLPIPS编辑区或全局编辑全图 | 原图保持与编辑实现应分别判断，不能只奖励“不修改” |

来源：[1，Figure2、Table1及附录]。上述材料未明确GPU型号，不补写A100/H100；端到端排除模型加载。本轮读取并非独立复现。

## 边界与关系

ScaleEdit/EditBridge同样研究低清语义与高清源图细节的分工；FLASH把协作放进同一Transformer的去噪过程。此为机制比较，不依据先后顺序宣称直接继承。普通单图SR没有同分辨率干净源图，不能直接继承编辑保持区的保真结果。

长距离高清关系、模糊文字、身份以及几何变化仍应单独检验；这属于分析者提出的边界检查，不是作者已证明全部失败。建议保留为跨尺度稀疏执行对照，不据该文宣称手机端已可用。

## 纠错轨迹

**2026-12-02 / correction + historical synthesis，非新论文通知：** 原卡标题“FLASH: High-Resolution Image Editing with Sparse Halo Attention”不是原文正式题名；现按v1首页纠正，并补全作者。原代码链接 `FLASH-edit/FLASH` 改为原文给出的 `FDUPeter/FLASH`。本轮只核到作者代码入口，不能继承旧卡“已公开实现”的验证程度。

旧卡“实验是高端GPU”缺少已读取材料的具体硬件依据，改为GPU型号未确认。保留首次覆盖2026-11-06、同一canonical身份和原事件；区分R=1算子诊断与R=3主质量配置。原“结构保真不等于文字/身份真实”和“分钟级结果不能直接称移动部署”的判断保持。

## 2026-12-02 系统证据补核

4B指FLUX.2 Klein Base主干；两分辨率分支共享参数，不是两套4B模型。rank32 LoRA的总可训练增量、辅助编码器、文件和显存未披露。

VINS-4K-Eval 509样本：低清编辑＋FaithDiff HaarPSI0.3630/保留区mSSIM0.6578/87.04秒；FLASH直接0.4067/0.7621/309.69秒；渐进K12为0.3775/0.7369/215.31秒。主配置28步/CFG4/batch1。保持指标支持源内容保留，不单独证明指令成功。GPU型号仍未核验；独立R1算子诊断和R3质量配置继续分开。来源：[v1 Table1与设置](https://arxiv.org/pdf/2611.04416v1)。

跨系统配置与同协议对照见[统一系统证据附录](../surveys/high-resolution-systems-evidence.md)。本次为supporting_evidence，不改变首次公开、首次覆盖与既有阅读状态。

## References

1. [原始PDF v1](https://arxiv.org/pdf/2611.04416v1)：首页、§3–4、表1–3、Figure2及相关附录选段。
2. [arXiv身份入口](https://arxiv.org/abs/2611.04416)：本轮部分网页请求失败；身份与日期同时由PDF首页确认。
3. [作者原文代码入口](https://github.com/FDUPeter/FLASH)：未运行。

