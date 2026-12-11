# High Dynamic Range Video Quality Assessment: A Large Scale Benchmark Dataset and a Full-reference Method

## Recall
- **结论**：HDR VQA 的失真边界从分发压缩扩展到采集日志曲线和 SDR→HDR 重建；这是比单一指标涨点更重要的资产。
- **身份/时间**：arXiv:2612.07663v1，2026-12-04；AAAI 2027；上海大学 / Huawei。
- **核验范围**：全文选段；数据与代码“将发布”，本次未验证可下载。

## Evidence note
HDRVQD 含 300 个 4K HDR 源视频、1,800 个失真视频和 37,800 个主观评分，覆盖压缩、缩放、采集日志/格式与 SDR→HDR 重建。跨库实验显示在旧库训练后测 HDRVQD 的 SRCC 仅约 0.45–0.71，反向训练泛化较好。

### Limitations / competing explanations
主观库由高端相机与受控后期构建，未覆盖手机 AE/HDR 合成、显示峰值差异和真实用户生成内容；全参考方法不等于端侧可用；发布承诺不是可复现性。

### Next experiment
待数据可下后，按采集/重建/分发拆分训练，验证现有 ColorVideoVDP、HDR-MAX 与学习指标的失真归因和跨显示稳定性。

## References
- [arXiv v1](https://arxiv.org/abs/2612.07663)
- [Dataset/code repository](https://github.com/sdkinda/HDRVQD)
