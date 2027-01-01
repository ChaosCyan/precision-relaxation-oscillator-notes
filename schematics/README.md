# 完整详细电路原理图

**高精度张弛振荡器 · 9000 × 6200 px · 300 dpi · Photoshop 2024 分层源文件**

![完整详细电路原理图预览](../assets/detailed-schematic-preview.jpg)

这张图在方案级顶层电路之外，把 M3–M8 展开为晶体管级、门级或开关级的详细子图。它不是最终晶体管网表，也不是已经流片验证的电路。

## 文件

| 文件 | 内容 |
|---|---|
| [precision-relaxation-oscillator.psd](precision-relaxation-oscillator.psd) | Photoshop 2024 分层源文件，9000 × 6200 px，300 dpi；18 个图层组、344 个图层，其中 320 个为可编辑文字层 |
| [precision-relaxation-oscillator.png](precision-relaxation-oscillator.png) | 9000 × 6200 px 无损高清导出 |
| [07-complete-schematic.pdf](../docs/07-complete-schematic.pdf) | 单页 30 × 20.67 英寸电路图 PDF |
| [08-detailed-circuit-notes.pdf](../docs/08-detailed-circuit-notes.pdf) | 8 页设计说明；第 3 页为 A2 横向整页电路图，含数学公式、时序、修调阵列、模块说明与验证风险 |

## 图纸构成

左上角是顶层互连总览，保留 M1–M8 的模块级电路、网络标签和双定时电容主回路。其余六个面板为：

1. **D5 双比较器 · 晶体管级**：COMP_H 为 NMOS 输入对 + PMOS 电流镜负载 + NMOS 尾管；COMP_L 为 PMOS 输入对 + NMOS 电流镜负载 + PMOS 尾管。输入斩波以 4×TG 等效块表示。
2. **D8 启动与 POR · 晶体管级**：两只受 STARTb 控制的 PMOS 启动注入管；R_POR + C_POR 的 RC 延时经两级 CMOS 反相器整形为 POR/STARTb。
3. **D6 相位逻辑 · 门级**：输入反相器、交叉耦合 NAND 的 SR 锁存器、交叉耦合 NOR 的非交叠时钟发生器、两组两级延迟链、PHI1b/PHI2b 与 CLK_INT 缓冲。两阶段保持/复位分配以 HOLD 行为级块表示。
4. **D7 输出缓冲 · 晶体管级**：三级 CMOS 反相器链（×1 / ×4 / ×16 归一化宽度），输出端画出 C_LOAD。
5. **D3 核心充放电网络 · 开关级**：S1、S2、RST1、RST2 四个互补传输门（八只 MOS 管）、C1/C2 定时电容、V_L 复位与 M4 修调接口。
6. **D4 8 bit 修调阵列 · 开关电容级**：C1、C2 各一行，每行 1 个固定基电容 C_b = 7.7 pF 与 D0–D7 八个加权开关电容支路（26 fF–3.33 pF）。

## PSD 编辑

顶层电路沿用原 `00/01/02/M1–M8` 图层组。新增的六个详细面板集中在根图层组 `20 详细子电路（晶体管 / 门级 / 开关级）` 下，子组为 `D3`–`D8`。文字层可编辑；连线、器件符号和面板底色绘制在像素图层上。

## 范围与限制

- M1 仍是带隙 / β 乘法基准的 PDK IP 级方块，M2 的 PMOS 共源共栅电流镜在顶层图中给出。
- D5 的输入斩波是 4×TG 等效块，传输门内部晶体管对见 D3；D6 的 HOLD / 复位分配仍是行为级块，待行为级时序收敛后再展开到门级。
- C = 10 pF、ΔV = 1.8 V、I_chg = 36 µA、R_ref = 200 kΩ 与 8 bit 修调范围都是算术初值，不是最终器件尺寸。真实设计须按 PDK、前仿、蒙特卡洛与 PEX 重新确定。
- 本目录不包含 PDK、模型卡、DRC/LVS 规则或版图数据库。版权与第三方材料说明见仓库根目录 [NOTICE.md](../NOTICE.md)。
