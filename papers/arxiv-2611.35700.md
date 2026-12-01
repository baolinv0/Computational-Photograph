# RawMoment: Recovering the Sharp Moment via Generative RAW-to-RGB Deblurring
ID: arxiv-2611.35700 | Sicheng Yang, Song Fei, Tian Ye, Jianan Sun, Bin Chen, Yu Wang, Lei Zhu (HKUST Guangzhou, HKUST, Honor Device)
T05 / T03,T01,X01 | data, execution, training | GO-E (data/system evidence) | Bridge / Boundary refinement
Earliest verified arXiv v1 2026-11-26; announcement 2026-11-30; first covered/checked 2026-12-01. Selected §2–3, Tables 1–4, Fig.5 checked; no independent replication. Earlier public artifacts not exhausted.
Decision key: real video motion + synthetic sensor observations for cross-camera joint deblur/ISP; perception gains do not establish physical fidelity.

## 快速回忆
真实视频的中心帧作为清晰目标，多帧积分合成模糊，再用参数化噪声/Bayer模拟构造配对；将RAW编码到预训练RGB生成器的潜空间，用空间和传感器条件约束生成。
## 精读记录
离线：OpenVid-1M筛选→10,000对（9,142视频）→积分模糊（233–584ms窗口）→曝光衰减、逆WB、异方差噪声、恢复WB、黑电平、RGGB→RAW/RGB配对。Stage1学习RAW encoder匹配冻结RGB decoder；Stage2冻结encoder，Qwen-Image-2.1 DiT attention LoRA + RAW spatial encoding + sensor physics modulation，flow matching；各100k步、512裁剪、batch4、B200。在线：模糊RAW+ISO/WB/噪声等→条件flow采样→锐利RGB；无Agent。
Table1：RawMoment-Bench 200对，LPIPS .1193 vs LoFormer .1911，PSNR26.128 vs 27.510；RealBlur-R Sony A7R3 980对（512裁剪、亮度对齐）LPIPS .2394 vs .2932，PSNR22.8191 vs 23.1651。Magic8 Pro 107无配对实拍（300–2000lux，1–30ms），MUSIQ49.0853 vs LDM-ISP43.7125；不证明真实纹理恢复。
Table2：同模型改训练数据，Magic8 Pro LoFormer MUSIQ38.8708→43.0311，LDM-ISP37.7333→43.7125，RawMoment48.1996→49.0853；后者CLIP-IQA+ .4655→.4649。Table4 RealBlur无两条件/完整 MUSIQ49.4919→54.6416，LPIPS .2494→.2394。Fig5 B200 512 batch1，40→5步 2979→411ms，不含I/O；MOS为3名观察者的小规模整体画质试验。
## 证据边界
RealBlur实拍配对是独立数据来源而非独立复现。视频为已处理RGB，未恢复真实色彩响应/饱和与滚快门；合成时间窗与手机实测曝光不同；Eq4还恢复WB，非原始未白平衡CFA。Qwen更强骨干、训练规模、目标筛选均是替代解释。Stage1 41dB是重建模糊RGB而非去模糊。无端侧部署证据。
前序：Unprocessing（显式逆ISP）、RSBlur（真实模糊退化建模）、RealBlur（真实配对）、ISPDiffuser（生成ISP）；共同抽象/竞争，非直接继承结论。最小实验：固定小骨干、样本数和更新量，以普通逆ISP+视频积分对照该筛选/传感器模拟，在真实配对运动ROI上同时报告结构、颜色与LPIPS。
## References
- https://arxiv.org/html/2611.35700v1
- https://github.com/script-Yang/rawmoment
- https://huggingface.co/yscript/RawMoment
- https://github.com/rimchang/RealBlur
- https://arxiv.org/abs/1811.11127
