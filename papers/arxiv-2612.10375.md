# EvECam: Joint Frame Synthesis and Exposure Fusion with Events and Video Diffusion

目录：[快速回忆](#快速回忆) · [精读记录](#精读记录) · [证据边界](#证据边界) · [References](#references)

ID arxiv-2612.10375；Kevin Tandi, Chinmay Talegaonkar, David Hinckley, Fynn Reinbacher, Christopher McKenna, Nicholas Antipa（UC San Diego/Creare LLC）。v1首传2026-12-07，官方公告12-08，首次覆盖/核验12-09；未发现更早公开，非穷尽。T01主，T03/T05/X01次；采集/执行/训练；GO-E（观测合同与反证价值），Bridge + Boundary refinement。原文§2/4/5/6、Tables1–4和附录A选段核验，非独立复现。decision_key: sparse_alternating_exposure_event_joint_hdr_reconstruction.

## 快速回忆
两个已知曝光RGB关键帧提供辐射/颜色锚点，事件提供中间变化；直接联合补帧与HDR恢复，不先将所有信息压缩成同曝光SDR序列。
## 精读记录
离线：HdM-HDR-2014 23训练场景，3–10帧窗口，HDR线性帧模拟events（随机阈值、无噪声/不应期），曝光随机、端点缺失/可选中间anchor；log-gamma HDR编码适配LDR VAE；Wan DiT rank64 LoRA flow matching。在线：LDR+events→VAE tokens及曝光/模态/时间/编码RoPE→30步采样→逆log-gamma HDR；跨窗口每步共享重叠latent。不是AE策略学习。
Table2：HdM-9/DML-10，81/90个512×320五帧窗口，EV−3/+2端点、评价3中间帧。PSNR-mu 30.7/34.3dB；同模型无events 27.9/30.8；同训练步数无multimodal RoPE 23.4/26.0（Table4），Q*-PSNR拟合尺度后24.5/29.5 vs full25.2/30.1，说明曝光/模态编码主要影响尺度；不能把组合RoPE消融等同纯曝光metadata单因素。TimeLens→SDR2HDR 26.2/29.2（同RGB帧数但auto exposure）；dense HDRFlow 41.6/45.9，使用5帧不同观测，不是公平同输入竞争。
Table3：两真实序列、各4窗口，beam splitter RGB/event设备，12FPS RGB三曝光循环；未输入的高/中曝光8bit well-exposed像素重投影PSNR Gesture 23.15/21.72、Lab 24.29/26.00，非HDR全真值。附录A：4 A100 40GB训练9000 steps约21h，30 Euler步5帧约15s A40，代码权重承诺发布；非实时，未计完整传感带宽。
竞争：Event-assisted 12-stop (2024) 多曝光事件辅助对齐；HIVE-Diff (2026) 单LDR anchor+events；HDRFlow (2024) 稠密交替曝光。作者Related Work直接引用；当前各路线条件不同。事件与曝光元数据对不同误差轴有作用，不能推断生成先验可取代真实采集。
## 证据边界
缺少同曝光/同传感器预算的强确定性级联、完整事件噪声与带宽审计、真实HDR GT；双端点需要等待，静态无事件且均饱和区域仍不可辨识。最小判别：固定关键帧、退化、模型和训练预算，events正确/打乱/去掉、曝光标签正确/打乱，分别测运动局部误差和跨曝光辐射偏差；未执行。当前常规手机无事件输入不应替换。
## References
- https://arxiv.org/abs/2612.10375v1 ; https://arxiv.org/html/2612.10375v1
- https://arxiv.org/abs/2412.14705 ; https://arxiv.org/abs/2611.03465 ; https://arxiv.org/abs/2403.03447
- [主专题](../surveys/mobile-isp-and-event-hdr-efficiency.md)
