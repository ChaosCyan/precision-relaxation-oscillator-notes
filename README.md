# 高精度张弛振荡器研究笔记

**1 MHz、3.3 V、40 nm CMOS 的文献综述、35 篇精读、96 条文献、Cadence 实施路线与方案级详细电路图。**

本仓库是一个文档型研究仓库，记录高精度张弛振荡器课题的文献调研、误差分析、拓扑比较、版图验证方案和方案级详细电路设计。当前不包含已经流片的芯片、最终晶体管网表或版图数据库。

## 设计目标

| 项目 | 目标 |
|---|---|
| 工艺 | TSMC 40 nm CMOS |
| 电源电压 | 3.3 V |
| 振荡频率 | 1 MHz |
| 频率稳定性 | PVT 频率偏差小于 5% |
| 设计流程 | 原理图、前仿、版图、DRC、LVS、PEX、后仿与前后对照 |

## 建议阅读顺序

先读 **[00 导读](docs/00-overview.pdf)**，它说明了任务拆解、技术主线、阅读路线和证据等级。

然后依次阅读：

1. **[01 文献综述](docs/01-literature-review.pdf)**：工作原理、误差来源、35 篇论文的量化对照和 8 个重点专题。
2. **[02 核心文献精读卡](docs/02-reading-cards.pdf)**：每篇论文的研究问题、机制、指标、证据类型、可迁移点和局限。
3. **[05 设计与 Cadence 实施](docs/05-design-and-cadence.pdf)**：1 MHz 初值、主方案、testbench、PVT/蒙特卡洛矩阵、版图、DRC/LVS/PEX 和前后仿模板。

完整的 96 条分类文献目录见 **[03 文献总目录](docs/03-annotated-bibliography.pdf)**；检索式、筛选过程和证据局限见 **[04 检索与核验](docs/04-search-methodology.pdf)**。开题、论文和答辩的写作建议见 **[06 研究与写作指南](docs/06-research-writing-guide.pdf)**。

若直接看电路，先看 **[07 完整详细电路图](docs/07-complete-schematic.pdf)**（单页 30 × 20.67 英寸）和 **[08 电路设计说明](docs/08-detailed-circuit-notes.pdf)**（8 页，第 3 页为 A2 横向整页电路图，含公式、时序、模块说明与验证风险）；可编辑 PSD 与面板说明见 **[schematics/](schematics/README.md)**。

## 详细电路图与设计说明

![完整详细电路原理图预览](assets/detailed-schematic-preview.jpg)

图纸在 M1–M8 顶层互连之外，把 M3–M8 展开为晶体管级、门级或开关级子图：双比较器的五管差分对与电流镜负载、启动注入与 RC POR、SR 锁存与非交叠时钟、三级 CMOS 输出缓冲、四个互补传输门及双定时电容、两组 8 bit 开关电容修调阵列。图纸为 **方案级详细原理图**，不是最终晶体管网表。

- **[07 完整详细电路图（单页 PDF）](docs/07-complete-schematic.pdf)**：9000 × 6200 px、300 dpi 源图排版，30 × 20.67 英寸。
- **[08 电路设计说明（8 页 PDF）](docs/08-detailed-circuit-notes.pdf)**：与图纸配套的公式、初值、工作原理、时序、M1–M8 模块说明、修调阵列和验证风险。
- **[schematics/README.md](schematics/README.md)**：图层结构、各子图内容、PSD/PNG 用法与已知边界。

## 文件清单

| 文件 | 内容 | 页数 |
|---|---|---:|
| [00-overview.pdf](docs/00-overview.pdf) | 任务拆解、技术主线、12 周阅读路线、证据分级 | 4 |
| [01-literature-review.pdf](docs/01-literature-review.pdf) | 原理、误差来源、架构对比、35 篇指标表、专题讨论 | 13 |
| [02-reading-cards.pdf](docs/02-reading-cards.pdf) | 35 篇结构化文献卡片 | 21 |
| [03-annotated-bibliography.pdf](docs/03-annotated-bibliography.pdf) | 96 条分类注释文献 | 13 |
| [04-search-methodology.pdf](docs/04-search-methodology.pdf) | 检索式、筛选标准、核验记录与局限 | 5 |
| [05-design-and-cadence.pdf](docs/05-design-and-cadence.pdf) | 电路与 Cadence 实施方案 | 9 |
| [06-research-writing-guide.pdf](docs/06-research-writing-guide.pdf) | 开题/论文结构、25 个答辩问题、检查表 | 8 |
| [07-complete-schematic.pdf](docs/07-complete-schematic.pdf) | 完整详细电路原理图（9000 × 6200 px 源图导出） | 1 |
| [08-detailed-circuit-notes.pdf](docs/08-detailed-circuit-notes.pdf) | 方案级详细设计说明、公式、时序、模块说明与风险 | 8 |

机器可读文件：

- [`docs/references.bib`](docs/references.bib)：BibTeX 文献库
- [`docs/references.ris`](docs/references.ris)：RIS 文献库
- [`docs/references.csv`](docs/references.csv)：文献总表
- [`docs/openalex-search-log.csv`](docs/openalex-search-log.csv)：24 个 OpenAlex 检索式记录

可编辑图纸源文件见 [`schematics/`](schematics/README.md)：Photoshop PSD（9000 × 6200 px，300 dpi）、无损 PNG，以及各面板的说明。

## 技术主线

张弛振荡器的标称周期由 RC 时间常数决定，但实际周期还叠加比较器失调、比较器传播延迟、复位开关延迟、电流镜失配、电容漏电、参考电压漂移以及电源和工艺变化。1 MHz 对应 1 μs 周期，若比较器延迟为 50 ns 且未补偿，单是延迟就约占 5% 的周期。

因此，报告把问题拆成四个部分：

1. **延迟与失调**：能否通过斩波、自调零、两阶段电荷存储、延迟抵消或平均环路，把非理想项从周期定义中移除？
2. **温度与电源**：复合电阻、PTAT/CTAT 偏置、比较器延迟温度特性和数字补偿，哪一种更适合 40 nm、3.3 V？
3. **工艺与修调**：3.3 V 厚栅器件与 LDO 方案如何取舍？40 nm 下需要多少位修调、修调范围多大？
4. **版图与验证**：怎样用同一 testbench 完成 PVT、蒙特卡洛和 PEX 前后对照，而不是只给一个前仿频率？

建议从电流模/双电容结构入手，配合两阶段延迟抵消、斩波或自调零，以及 8 bit 电容修调。一个便于手算的起点是：

```text
T = 2 C ΔV / I
C = 10 pF, ΔV = 1.8 V, I = 36 μA  ->  T ≈ 1 μs  ->  f ≈ 1 MHz
```

这些数值只是方案初值，不是最终晶体管尺寸。

```mermaid
flowchart LR
    A[基准与偏置] --> B[共源共栅电流镜]
    B --> C[双定时电容]
    C --> D[比较器与斩波/自调零]
    D --> E[相位逻辑与延迟抵消]
    E --> F[时钟输出缓冲]
    E --> C
    G[8 bit 电容修调] -.-> C
    H[启动与 POR] --> A
```

## 文献证据概览

- 0.35 μm 工艺、3–4.5 V 供电的 1 MHz 原型已有流片实测，温度变化约 ±0.26% 和 ±0.4%，电源灵敏度约 ±0.08%/V 和 0.28%/V。这是频率和供电最接近的参考，但不能直接外推到 40 nm。
- 40 nm、1.1 V、64.6 kHz 的仿真研究报告 12.4 ppm/°C（TT）和 25 ppm/°C（MC），同时给出未修调工艺敏感度 σ/μ ≈ 9.86%。这说明讨论“PVT < 5%”时必须说明是否包含修调。
- 40 nm 已有 10–140 MHz 的流片结果，包括 3.0–4.1 V、10 MHz 的自适应偏置设计，以及 50 MHz、带数字电容修调的设计。
- 40 nm、8 MHz 的延时抵消和低功耗延时抵消研究目前主要停留在仿真/后仿阶段，提供了机制参考，但不是流片证明。

报告为每个指标标注了“实测 / 后仿 / 仿真 / 待确认”等证据类型，避免把所有 ppm/°C 数字当成同一种证据。

## 目录结构

```text
.
├─ README.md
├─ NOTICE.md
├─ .gitattributes
├─ assets/
│  ├─ technical-route.png
│  └─ detailed-schematic-preview.jpg
├─ schematics/
│  ├─ README.md
│  ├─ precision-relaxation-oscillator.psd
│  └─ precision-relaxation-oscillator.png
└─ docs/
   ├─ 00-overview.pdf
   ├─ 01-literature-review.pdf
   ├─ 02-reading-cards.pdf
   ├─ 03-annotated-bibliography.pdf
   ├─ 04-search-methodology.pdf
   ├─ 05-design-and-cadence.pdf
   ├─ 06-research-writing-guide.pdf
   ├─ 07-complete-schematic.pdf
   ├─ 08-detailed-circuit-notes.pdf
   ├─ references.bib
   ├─ references.ris
   ├─ references.csv
   └─ openalex-search-log.csv
```

## 范围与限制

- 本仓库包含文献研究、设计规划与方案级详细电路图，但不包含完成器件尺寸定标的最终晶体管网表、仿真数据库、版图或测试芯片。
- 详细图中的 M5 输入斩波为 4×TG 等效块，M6 的 HOLD/复位分配为行为级块；这些部分尚未确定到门级拓扑。
- 10 pF、36 μA、1.8 V 和 8 bit 修调都是初步计算，需要根据实际 PDK、版图寄生和仿真结果重新确定。
- 文献笔记主要基于论文摘要和少量开放获取全文；只看到摘要的记录在卡片中标明了证据边界。
- 不声称“首次提出”“完全优化”或“已经流片验证”。
- TSMC 是台湾积体电路制造股份有限公司的商标；仓库不分发任何 TSMC PDK、模型卡、DRC 规则或其他受限工艺文件。

## 第三方材料

仓库包含原创的综述、阅读卡片、检索记录和整理后的文献目录，不包含第三方论文全文。被引用论文、图表和引文的版权归各自权利人所有，详见 [NOTICE.md](NOTICE.md)。

## 状态

文献调研、架构规划和方案级详细电路图已完成；器件尺寸定标、最终晶体管网表、版图、前后仿和流片验证属于后续工作。欢迎通过 Issue 指出文献或技术错误。
