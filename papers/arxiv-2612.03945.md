# CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models

ID arxiv-2612.03945 | Hengjie Xie, Qiang Chen, Hui Liu, Yi Xu, Hao Guo, Xiu Su, Yi Chen | arXiv v1 2026-12-02；本周首归档。T06/X01；世界模型组合、规划、风险校准。GO-E / New failure model + Transferable control principle。原文全文、关键表与官方复现仓库已核；未独立运行。

目录：[快速回忆](#快速回忆) · [机制](#机制) · [证据与边界](#证据与边界) · [下一步](#下一步) · [references](#references)

## 快速回忆

多个局部世界模型各自准确，并不意味着组合后规划可靠：搜索会主动选择连接误差被低估的方案。CALICO从成对接口数据校准“连接残差”的分布并沿冻结专家传播；对影像Agent的价值是提醒工具链评价不能只逐工具验收，还要校准连接处和搜索后偏差。

## 机制

每条专家连接用pairwise数据交叉拟合分层残差分布，并让同一rollout的隐藏扰动保持相关；Monte Carlo把残差穿过冻结专家，得到每个plan的期望回报与失败概率。它不需要联合任务结果训练，但需要每条连接的成对校准数据。点预测、完美接口、per-expert残差、ensemble、PETS、conformal margin和特权joint-task margin均作对照。

## 证据与边界

- 耦合物流144方案：点组合regret 0.942、过度自信+8.6pp；CALICO 0.498、+0.5pp。Kelmarsh真实SCADA功率承诺：0.649/+40.1pp降至0.242/+0.2pp。
- 论文还覆盖真实生产线、三座风场、EV配电网、最长8专家链与64×64像素latent world model；主结论在多域重复，但大多是作者自建任务与离线决策。
- 官方仓库复现物流与Kelmarsh两项核心表，含checkpoint；单物流seed约7分钟GPU，风场CPU约2分钟。代码可运行不等于独立复现。
- 对影像恢复/编辑Agent只是机制迁移推断：论文未测试相机控制、恢复工具或图像质量。若工具间误差可由联合观测直接校准，端到端模型也可能是更简单基线。

## 下一步

在固定恢复Agent上，把每个工具局部指标与相邻工具连接误差分开；保持同一planner，比较点预测、per-tool残差与pairwise connection残差在候选数增加时的后悔值和失败率。若搜索越强、真实失败越多，才支持引入分布式组合。

## References

- https://arxiv.org/abs/2612.03945
- https://github.com/Nihe404/CALICO
