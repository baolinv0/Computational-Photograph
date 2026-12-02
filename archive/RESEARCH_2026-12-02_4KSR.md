# 2026-12-02｜4K SR、生成与编辑技术演进：历史调研记录

目录：[目的与范围](#目的与范围) · [实际变化](#实际变化) · [纠错](#纠错) · [同步回执](#同步回执) · [未完成项](#未完成项)

## 目的与范围

按用户要求先制定调研计划，再并行追溯SR历史、当前4K机制与高分辨率生成/编辑交叉路线。先读取默认分支归档协议、Paper Watch v3.2、总图、LEGACY、registry两个集合、两个仓库README及既有高效恢复/高分辨率编辑专题，再核原文与官方材料。核心正文为[高分辨率survey](../surveys/high-resolution-restoration-generation-editing.md)，文献身份与读取范围见[证据索引](../surveys/high-resolution-evidence-index.md)。

本轮是历史综合/纠错，不是日更新论文通知，不更改任何定时任务、时区、condition_watch或客户端通知设置。未执行模型实验，不声明独立复现。未读取私人项目实验，正文不描述个人实现状态。

## 实际变化

- 新稳定问题页：六个重叠阶段、五条空间竞争路线、输入证据和细节控制横向轴、生成/编辑/视频机制交叉、数据与评价、带尺寸/硬件/计时口径的成果比较。
- 新canonical卡片7项：OP4KSR、MagnifiQ、DreamSR、4KLSDB、FlashVSR+、Qwen-Image-HD及Kandinsky ImageSR 2.0官方模型release。均按backfill，不计新研究名额。
- 复用DetailScale-SR与FLASH既有身份；前者补控制接口和4K边界，后者纠错。
- 接入总图T03/T05/X01、既有高效恢复父survey与专题索引；CameraPaper手机编辑正文通过canonical链接复用，未复制全文。
- 历史22项、生成/编辑15项列入可搜索证据索引；每项阅读范围分别标注，摘要级内容没有升级为全文结论。

## 纠错

1. DetailScale-SR已有2026-11-20首次覆盖；registry同时有items/records，本轮两集合查重，不能只查items得出“从未发现”。
2. FLASH保留2026-11-06首次覆盖；修正题名/作者/官方代码入口，清除未核实硬件断言；25.3×attention、4.2×total forward与30.5%端到端分别记录。
3. Mobile AI 2026 4K SR已有2026-11-06记录。摘要FullHD表述与表1/2明确720×1280→2160×3840不一致，本轮使用后者、×3。
4. Qwen-HD是文生图；DetailScale模型Qwen-Image-2.1-SR另有身份。HR-Bench为2024年MLLM高分辨率理解基准，不是SR质量榜。
5. Kandinsky无已核验独立arXiv身份或首发日；记录官方模型版本，日期null。

## 同步回执

- GitHub正文与registry：verified_written；[内容提交 8d33aaf](https://github.com/baolinv0/Computational-Photograph/commit/8d33aafdcd517554b8ab85def0bf7487b45dbbc5)。17个新建/更新文件逐个从默认分支读回，与准备内容一致；canonical链接和JSON身份去重检查通过。本回执后写入，另读回确认。
- alphaXiv：6个新归档且ID核验的GO-E/PROBE论文已真实保存至现有Restoration，并查询membership读回确认；Qwen-HD作为高分辨率生成的技术交叉收藏。DetailScale已有Raw、FLASH已有Agent保留，不重复添加；Reading/Completed未改动。
- Kandinsky：无已核验论文ID，不向alphaXiv伪造论文收藏。旧历史锚点没有批量重复收藏。

## 未完成项

MagnifiQ当前最新版本号未确认，但v1原始PDF相关页已读；Kandinsky最早官方公开日及独立论文ID待核；Qwen-HD/FLASH计时GPU型号未核到。RAW/burst/跨摄像头SR、全部任意尺度/轻量模型与工业私有实现未穷尽。下一步是同骨干与相同预算的整图/上下文分块比较、VAE细节上限以及真实文字/身份评价证据，未预先执行实验。
