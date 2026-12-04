# Manufactured Matches: Generative Face Restoration Inflates False Alarms in Open-Set Low-Resolution Recognition

ID arxiv-2612.01644 | Alexander Apartsin, Yehudit Aperstein | HIT Holon; Afeka College | arXiv v1 2026-12-01；本周首归档。T03/T04/T05；恢复、身份保持、下游安全评价。GO-E / Counter-evidence + New acceptance test。原文全文与表3–6、局限节已核；未独立复现。

目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [下一步](#下一步) · [references](#references)

## 快速回忆

低清人脸在开放集watchlist里先做生成式修复，不只是“可能不像本人”：参考引导会把候选库身份写进probe，使陌生人被错误接受。真正可操作的结论是把“陌生人FPIR”纳入任何修复前端的验收合同，并在约16px以下直接拒识；普通rank-1、PSNR或闭集准确率看不见该失败。

## 机制

公开ArcFace R50与MagFace R100保持冻结；YouTube Faces构造8/12/16/24/48px分辨率阶梯，TinyFace作原生低清确认，ChokePoint作多帧控制。盲修复用GFPGAN、CodeFormer、Real-ESRGAN；参考修复用ReF-LDM，以系统自身top-1图库候选为guide；BasicVSR++和已知亚像素位移的多帧融合用于“真实新增观测”对照。评价为TPIR@固定FPIR、rank-1与known/unknown AUROC，身份层cluster bootstrap。

## 证据与边界

- 800个陌生probe、固定1% FPIR：参考引导修复后被接受为guide的比例在8/12/16px分别0.148、0.110、0.061，而低清基线均约0.011；提升6–15倍且真目标检测没有增加。
- 盲修复从16到48px均降低TPIR；TinyFace原生约20px上，GFPGAN使TPIR@1%从0.193降到0.013。
- 8px上最多32帧embedding pooling的rank-1仅0.105，仍远低于单帧12px的0.436；真正多帧像素融合需要约8–32帧才能跨一个分辨率台阶。它区分“新增测量信息”与“生成细节”。
- 参考引导危险仅在合成分辨率阶梯验证，尚未在原生sub-20px参考修复上闭环；只有两个matcher、一个参考修复器，跨人群、公平性与商用管线未覆盖。
- 论文末注明文稿来自项目验证结果、HTML为source of truth；当前arXiv是研究稿，不是独立监管复核。所有结论仍需独立复现后用于采购或合规。

## 下一步

建立恢复前端的开放集验收：按脸宽与参考清晰度分层，冻结matcher，报告陌生人FPIR、TPIR和guide身份泄漏率；将盲修复、参考修复、直接匹配、多帧真实融合并列。若单图恢复不能在目标FPIR下提升TPIR，默认不进入识别链。

## References

- https://arxiv.org/abs/2612.01644
- https://arxiv.org/abs/2104.13371
- https://arxiv.org/abs/2501.05177
- https://arxiv.org/abs/2605.02814
