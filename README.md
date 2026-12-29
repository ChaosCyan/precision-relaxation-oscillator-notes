# 高精度张弛振荡器研究笔记

**1 MHz、3.3 V、40 nm CMOS 的文献综述、35 篇精读、96 条文献与 Cadence 实施路线。**

本仓库是一个文档型研究仓库，记录高精度张弛振荡器课题的文献调研、误差分析、拓扑比较和版图验证方案。当前不包含已经流片的芯片、完整的晶体管级原理图或版图数据库。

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

机器可读文件：

- [`docs/references.bib`](docs/references.bib)：BibTeX 文献库
- [`docs/references.ris`](docs/references.ris)：RIS 文献库
- [`docs/references.csv`](docs/references.csv)：文献总表
- [`docs/openalex-search-log.csv`](docs/openalex-search-log.csv)：24 个 OpenAlex 检索式记录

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
├─ assets/
│  └─ technical-route.png
└─ docs/
   ├─ 00-overview.pdf
   ├─ 01-literature-review.pdf
   ├─ 02-reading-cards.pdf
   ├─ 03-annotated-bibliography.pdf
   ├─ 04-search-methodology.pdf
   ├─ 05-design-and-cadence.pdf
   ├─ 06-research-writing-guide.pdf
   ├─ references.bib
   ├─ references.ris
   ├─ references.csv
   └─ openalex-search-log.csv
```

## 范围与限制

- 本仓库是文献研究和设计规划资料，不包含已经完成的晶体管级电路、仿真数据库、版图或测试芯片。
- 10 pF、36 μA、1.8 V 和 8 bit 修调都是初步计算，需要根据实际 PDK、版图寄生和仿真结果重新确定。
- 文献笔记主要基于论文摘要和少量开放获取全文；只看到摘要的记录在卡片中标明了证据边界。
- 不声称“首次提出”“完全优化”或“已经流片验证”。
- TSMC 是台湾积体电路制造股份有限公司的商标；仓库不分发任何 TSMC PDK、模型卡、DRC 规则或其他受限工艺文件。

## 第三方材料

仓库包含原创的综述、阅读卡片、检索记录和整理后的文献目录，不包含第三方论文全文。被引用论文、图表和引文的版权归各自权利人所有，详见 [NOTICE.md](NOTICE.md)。

## 状态

文献调研和架构规划已完成；晶体管级设计、版图、前后仿和流片验证属于后续工作。欢迎通过 Issue 指出文献或技术错误。
