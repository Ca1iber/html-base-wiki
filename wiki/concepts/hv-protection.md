---
type: concept
title: HV (High-Voltage) Protection（DUT 板高压保护）
tags: [concept, high-voltage, dut-board, compliance-range, clamp-diode, avi64]
related:
  - "[[pin]]"
  - "[[level]]"
  - "[[dut-board-grounding]]"
  - "[[utility-lines]]"
  - "[[utility-card]]"
  - "[[dc-scale-uhc4t-card]]"
  - "[[dps128-dps64-cards]]"
  - "[[dc-scale-xps256-card]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03_HV__High-Voltage__protection.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.01_HV_protection_-_Root_causes_for_high-voltage_damages.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.02_HV_protection_-_Compliance_range.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.03_HV_protection_-_Recommended_protection_circuitry.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.03.01_HV_protection_-_Clamp_diodes.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.03.02_HV_protection_-_Clamp_regulator.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.03.03_HV_protection_-_DC_supply.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.04_HV_protection_-_Impact_on_stimulations_and_measurements.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.04.01_HV_protection_-_Impact_on_leakage_current_example.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.03.04.02_HV_protection_-_Impact_on_rise_time_example.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.08.01.01.05_AVI64_HV__High-Voltage__protection.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# HV (High-Voltage) Protection（DUT 板高压保护）

> 高压针卡的能量足以烧毁低压针卡，而每张针卡自带的 ESD 保护吸收不了这股能量。把「合规范围
> （compliance range）」当成 ESD 规格、或者把钳位电压设到合规范围之外，DUT 板上的保护电路
> 就形同虚设；反过来，钳位电压设得太低又会吃掉正常工作电压和测量裕量。

## 语法 / 参数

本概念没有命令语法，可引用的是 DUT 板上钳位稳压器的电压计算式（`02.03.07.03.03.02`）：

正钳位轨：

```
VClampRail = VReference * ( ( R02 / R03 ) + 1)
```

负钳位轨：

```
VClampRail = -1.0 * VReference * R08 / R07
```

文档对变量的定义（逐字）：

> VClampRail = Resulting voltage at the clamp rail
>
> VReference = Selected reference voltage +2.5 V or +5.0 V

负轨的 `VReference` 固定为 `+5.0 V`。参考电压的选择规则（文档事实）：

- 正钳位电压 **高于 +5.0 V** 时用 **+5.0 V** 参考；
- 正钳位电压在 **+2.5 V … +5.0 V** 之间时用 **+2.5 V** 参考；
- 负钳位稳压器对**所有**钳位电压都要求 **+5.0 V** 参考。

两条公式给出的是**钳位轨**电压，受保护线路上的实际电压还要叠加二极管正向压降：

> The forward voltage of the clamp diodes must be added to the calculated value to get the actual (positive) voltage on the protected line.
>
> The forward voltage of the clamp diodes must be subtracted from the calculated value to get the actual (negative) voltage on the protected line.

`R02` / `R08` 不是任意值，文档按被保护卡型给出（假设每种卡有独立钳位轨；板上空间不足、
多种卡共用钳位稳压器时才取“best fit”值）：

| 被保护卡 | 正参考 | R02 | 正轨结果电压 | R08 | 负轨结果电压 |
|---|---|---|---|---|---|
| DC Scale DPS128/DPS64 HC | +5.0 V | 7.15 kΩ | 9.6 V | 64.9 kΩ | -4.2 V |
| DC Scale DPS128/DPS64 HV | +5.0 V | 18.7 kΩ | 15.4 V | 110.0 kΩ | -6.5 V |
| DC Scale UHC4 / UHC4T | +5.0 V | 1.96 kΩ | 7.0 V | 10.0 kΩ | -1.5 V |
| MBAV8+ measuring units | +2.5 V | 3.65 kΩ | 4.4 V | 68.1 kΩ | -4.4 V |
| MBAV8+ source units | +2.5 V | 3.65 kΩ | 4.4 V | 68.1 kΩ | -4.4 V |
| PS 1600 | +5.0 V | 2.49 kΩ | 7.2 V | 24.9 kΩ | -2.2 V |
| PS 1600 BADC | +5.0 V | 3.48 kΩ | 7.7 V | 33.2 kΩ | -2.7 V |
| PS 1600 HV | +5.0 V | 17.4 kΩ | 14.7 V | 40.2 kΩ | -3.0 V |

表注（文档事实）：结果电压已包含**假定的钳位二极管正向压降 `Uf = 1.0 V`**，实际 `Uf` 取决于
二极管电流。

## 是什么

**风险模型**：HV 应用的测试头里同时存在三类卡——会损伤别的卡的高压卡、会被高压卡损伤的
低压卡、以及会被**其它高压卡**损伤的高压卡（`02.03.07.03`）。总述页的原话：

> High-voltage (HV) test head cards, like the "DC Scale AVI64" for example, provide enough
> energy to damage low-voltage cards if both are connected via defective DUTs or unintentionally
> closed connections. Therefore, the low-voltage cards must be protected.

**ESD 保护不等于 HV 保护**——这是最常见的误解：

> All test head cards provide basic protection against electrostatic discharge (ESD) but
> require additional protection against unintentionally applied pulses of high-voltage cards.

而且保护不是“有高压卡就全板加”，判定条件是程序电压是否会超过被保护卡的合规范围：

> The maximum external input voltage (compliance range) of the test head cards defines the
> maximum voltage that can be applied without damage. Additional protection circuitry is
> required on the DUT board if these test head cards are used together with high-voltage cards
> and the programmed voltage exceeds the compliance range as defined below.
>
> Note All test head cards provide a basic protection against electrostatic discharge (ESD) but
> this protection cannot absorb the energy coming from a high-voltage card.

**根因**（`02.03.07.03.01`）：总述页归结为两类，细节页各给机制。

1. **缺陷 DUT**：缺陷器件把高压卡的高压经 DUT 的 controller 输入引到低压卡。关键一句：
   > A defective DUT may be the root cause for high-voltage transients even if the DUT already
   > has passed low voltage isolation tests.

   也就是说，低压隔离测试通过并不能排除这种瞬态风险。
2. **意外闭合的连接**：两个继电器同时闭合，把高压经继电器送到低压卡。文档列了三种触发：
   创建/调试 application 时两个继电器被误闭合；程序化了继电器**重叠切换**而高压卡已经接通；
   DUT 板上某个继电器**粘死（sticking）**。
3. （仅 `02.03.08.01.01.05` 列出）**关断电感性负载**产生的高压脉冲：
   > High-voltage pulses created through switching off an inductive load.

   注意总述页写“two main situations”，AVI64 页写“three main situations”；两处口径不完全一致，
   本页并列记录，不选边。

**合规范围（compliance range）与工作范围（operating range）** 是两个不同的量：工作范围是卡
自身正常驱动/测量的范围；合规范围是作为**外部输入**加进来、不造成损坏的上限。文档表同时列
两者（`02.03.07.03.02`）：

| 测试头卡 | 工作范围 min | 工作范围 max | 合规范围 min | 合规范围 max |
|---|---|---|---|---|
| DC Scale AVI64 | -40.0 V | +80.0 V | -44.0 V | +84.0 V |
| DC Scale DPS128/DPS64 HC | -2.5 V | +7.0 V | -6.0 V | +12.0 V |
| DC Scale DPS128/DPS64 HV | -6.0 V | +15.0 V | -7.0 V | +16.0 V |
| DC Scale FVI16 [1] | -60.0 V | +120.0 V | -200.0 V | +200.0 V |
| DC Scale PVI8 [1] | -80.0 V | +80.0 V | -160.0 V | +160.0 V |
| DC Scale UHC4 / UHC4T [1] | 0.0 V | +4.0 V | -3.0 V | +10.0 V |
| DC Scale XPS256 [2] | -2.5 V | +7.0 V | -4.5 V | +7.5 V |
| MBAV8+ measuring units [1] | -4.0 V | +4.0 V | -5.0 V | +5.0 V |
| MBAV8+ source units [1] | -3.5 V | +3.5 V | -5.0 V | +5.0 V |
| PS 1600 | -1.5 V | +6.5 V | -3.0 V | +8.0 V |
| PS 1600 BADC | -3.0 V | +8.0 V | -3.0 V | +8.0 V |
| PS 1600 HV | 0.0 V | +13.4 V | -6.0 V | +16.0 V |

[1] 仅 SmarTest 7；[2] 仅 SmarTest 8。

需要保护的**低压卡**范围很广：低压数字卡、模拟卡、DC Scale 器件电源、SmarTest 7 的 DPS 槽
器件电源、SmarTest 7 的 Port Scale RF 卡 / SmarTest 8 的 Wave Scale RF 卡、Utility 卡。
高压卡之间也要互查，文档列的冲突例子：不同卡的工作范围与合规范围不兼容；高压器件电源/VI 卡
与高压 Pin Scale/Smart Scale 数字卡组合；带浮空通道（例如 PVI8）的高压卡堆叠；浮空通道
反极性连接。

**保护电路拓扑**（`02.03.07.03.03`）：文档推荐的量产保护由三部分组成——

> The recommended high-voltage protection circuitry for the production mode consists of
> the clamp diodes, the clamp regulators, and a DC supply with an additional voltage
> reference.

- **钳位二极管（clamp diodes）**：把高压脉冲泄放到钳位轨，并为低压提供隔离。每条被保护线
  对正、负钳位轨各需一只二极管：
  > The clamp diodes discharge high-voltage pulses to the clamp rails and provide the
  > required isolation for low voltages. For each protected line, one diode is required for the
  > positive clamp rail and one for the negative clamp rail.

  带 Kelvin 连接的卡，文档建议 force 线与 sense 线都接二极管。
- **钳位轨（clamp rails）**：把二极管连到钳位稳压器。同一条钳位轨对同一个 site 或 DUT 板上
  **使用同一钳位电压等级**的所有被保护线是公共的。
- **钳位稳压器（clamp regulator）**：把钳位轨维持在设定电平并吸收脉冲能量，每条正/负轨各
  一个：
  > The clamp regulator keeps the voltage at the clamp rail at a defined level and absorbs the
  > energy of the high-voltage pulses.

  文档说它的行为“基本上像齐纳二极管”，但用更复杂的电路缩短反应时间、提高稳定性。实现上正轨
  用 P 沟道 FET、负轨用 N 沟道 FET 串联在轨与地之间，FET 的 drain 接 DUT 板地以缩短反应时间；
  一对电阻的分压比决定钳位电压，另有一个电阻决定偏置电流。
- **DC 供电（DC supply）**：双输出 DC-DC 变换器把 +5 V 输入转成 ±24 V 供稳压器，并给出
  +5.0 V / +2.5 V 参考。输入必须接 DUT 板上的 +5 V utility power supply；该设计面向
  **±20 V 以内**的钳位轨。一个变换器最多供**四对**钳位稳压器。

泄放路径以 DUT 板公共地和高压卡地为参考，全程（二极管 → 钳位轨 → 稳压器 FET → 地 → 高压卡地）
必须用**低阻低感**走线；文档把这条路径标成绿色并明确要求 low-impedance traces。

**钳位电压怎么定**：文档要求 `R02` / `R08` 算出的钳位电压**不得超过合规范围**：

> The resistors R02 and R08 must be calculated so that the resulting clamp voltage does not
> exceed the compliance range as defined in the following table.

计算时还要按上文把二极管正向压降加/减进去。**推断**（不是文档原句）：钳位电压还必须高于被
保护卡的**工作范围上限**，否则正常信号会被钳位削顶。文档给出的 PS 1600 BADC 例子能佐证这个
下界——它的“结果电压”会把可用工作范围从 -3.0 V … 8.0 V 压缩到 -2.0 V … 7.0 V。所以钳位
窗口应落在「工作范围 max < 钳位电压 ≤ 合规范围 max」之间；这正是把保护电路做错的两个方向。

**布局与选型原则**（`02.03.07.03.03.01`）：脉冲电流叠加连接阻抗/电感**总会**抬高被保护线上的
电压，因此二极管要靠近低压卡的 pogo 针（防其它线串扰），并从二极管到 DUT 板地加小电容
（推荐 100 nF，引线尽量短；每只二极管或同一钳位轨上紧邻的一组二极管各配电容，一条轨可能需要
多只）。二极管本身要能承受最大预期脉冲电流、正向压降尽可能低（以最大化工作范围与合规范围之间
的余量）、小信号电阻尽可能低（以压低大电流脉冲下的最高电压）。AVI64 页另加两条：电容尽可能低、
最大反向漏电流尽可能低。

**对测量与激励的影响**（`02.03.07.03.04`）：任何 DUT 板附加电路都会影响激励和测量，DC 与 AC
表现不同。

- DC：漏电流测量可能略微增大；建立时间可能略变长。原因是钳位二极管的反向电流与寄生电容。
- AC：最高可用频率可能略降；波形质量会反映附加扰动。原因是二极管以及附加走线、焊盘、过孔。

文档给了两个量化例子（均为 PS 1600 通道）：

- **漏电流**（`02.03.07.03.04.01`）：PPMU 强制 6.5 V 与 -1.5 V，PPMU 与 BADC 测电流，128 次
  平均、建立时间 5.0 ms；空 pogo 针 vs 同一 pogo 针接保护电路，差值 **小于 1 nA**，与该型二极管
  的最大反向电流相符。
- **上升时间**（`02.03.07.03.04.02`）：VIH = 5.0 V、VIL = 0.0 V，示波器测 pogo 针处上升时间；
  接保护电路后上升时间**增加 0.3 ns**。

**适用范围与诊断**：推荐电路针对的是**量产模式下可能出现的短高压脉冲**；文档明确说静态调试
（static debugging）条件需要“更复杂的方案”：

> The circuitry prevents low-voltage cards from being damaged by short high-voltage pulses that
> may occur in production mode. A more complex solution is required for static debugging conditions.

DC 供电部分还提供**可选诊断**：一个常闭诊断开关配合 R14 … R16 分压参考电压，让被保护通道
用自己的资源检查「钳位二极管 → 降低后的钳位轨 → 稳压器 FET → DUT 板地」这条连接。开关由
utility line 或其它合适控制信号控制；即使不需要 2.5 V 参考，R15/R16 也应装上以支持诊断。
电路 24 V 侧每个正/负稳压器约耗 4.5 mA；按 75% 效率估算，DC-DC 的 +5 V 输入约需 30 mA。

**AVI64 自身的高压保护**（`02.03.08.01.01.05`）：AVI64 也是高压卡，会被 FVI16 等另一张高压卡
损伤。它不能照搬上面的有源钳位方案，因为 AVI64 的电压规格不对称（-40 V / +80 V，合规
-44 V / +84 V），推荐用**快速开关二极管 + 两只 TVS 二极管**接 DUT 板地，组合后表现为钳位：
正电压高于 **+85 V**、负电压低于 **-45 V** 时导通。正、负各需一只 TVS；每条被保护线需两只
快速开关二极管来分离正负电压（一只在正电压导通、一只在负电压导通）。器件：`CR1` = SMLJ45A
（负压，工作峰值反向电压 ±45 V，±45 V 时最大反向漏电 2 μA）、`CR2` = SMLJ85A（正压，±85 V，
±85 V 时 2 μA）、`CR3…CR8` = CMOD3003 开关二极管。同样建议 force/sense 都做 Kelvin 连接。

## 典型用法

下面是一个可读的设计片段，不是操作步骤。以保护 **PS 1600** 通道为例（数值来自
`02.03.07.03.03.02` 的参考电阻表）：

1. 目标卡的工作范围是 -1.5 V … +6.5 V，合规范围是 -3.0 V … +8.0 V。
2. 正轨选 +5.0 V 参考，`R03 = 10 kΩ`、`R02 = 2.49 kΩ`，算得结果电压 **+7.2 V**；
   负轨选 +5.0 V 参考，`R07 = 100 kΩ`、`R08 = 24.9 kΩ`，算得 **-2.2 V**。
3. 两个结果都已含 `Uf = 1.0 V`；+7.2 V 在 +6.5 V 之上、未超过 +8.0 V，-2.2 V 在 -1.5 V 之下、
   未低于 -3.0 V。**推断**：这个组合不会削减 PS 1600 的正常工作范围。

对照 PS 1600 BADC：结果电压 +7.7 V / -2.7 V 虽然都在合规范围内，但低于其工作上限 +8.0 V，
可用范围被压到 -2.0 V … +7.0 V（文档表注）。这就是“钳位选低了”的代价。

主要物料（`02.03.07.03.03.01` … `.03`）：

| 部件 | 推荐型号 / 值 | 说明 |
|---|---|---|
| 数字信号线钳位二极管 | CMLD6001（双二极管封装） | 单条数字信号线 |
| Kelvin 通道钳位二极管 | DSL70（四二极管阵列） | 同一钳位轨上每两条被保护线用一只阵列 |
| 二极管去耦电容 | 100 nF 陶瓷 | 每只二极管或紧邻的一组二极管；每条钳位轨可能需多只 |
| 钳位稳压器运放 | OPA172（单/双/四封装） | 高压 CMOS |
| 钳位稳压器 MOSFET | FDD8424H（N/P 双沟道） | 正轨用 P 沟道，负轨用 N 沟道 |
| DC-DC 变换器 | IH 0524S-H，2 W | +5 V → ±24 V；一个可供四对稳压器 |
| 5.0 V 参考 | LM4040CIM3-5.0 | 精密微功耗并联参考；R13 = 10.0 kΩ 限流约 1.9 mA |
| 诊断（可选） | R14 = 4.8 kΩ + 常闭开关；R15/R16 = 2.4 kΩ | 分压参考、检查保护通路 |

稳压器的固定阻容：R01 = 10 kΩ、R09 = 20 kΩ（偏置），R03 = 10 kΩ、R04/R10 = 100 kΩ、
R05/R11 = 1 kΩ、R06/R12 = 21.5 Ω；C01/C04 = 1 nF、C02/C05 = 10 nF、C03/C06 = 1 μF、
C* = 100 nF。DC 供电侧：C07/C10/C12 = 47 μF、C08/C09/C11 = 470 nF、C13/C14 = 100 nF。

## 和谁有关

- **[[pin]]** —— DUT board 走线与 resource pin 的对应关系在 pin 阶段确定；HV 保护是板级设计
  约束，不是 test program 里能开关的配置。pin 配置必须在知道“哪些通道可能被高压串到”之后
  才能正确划分。
- **[[level]]** —— level 阶段设定的驱动/比较电平必须落在卡的 operating range 内；钳位电压又
  给可用工作范围设了上/下界（见 PS 1600 BADC 例子）。保护电路带来的漏电与上升时间变化，
  会进入漏电、时序类测试的 guardband。
- **[[dc-scale-uhc4t-card]]**、**[[dps128-dps64-cards]]**、**[[dc-scale-xps256-card]]** ——
  合规范围表与 R02/R08 参考表都按卡型给值；这三页各自记录卡的规格与配置。
- **[[dut-board-grounding]]** —— 保护电路以 DUT 板公共地为参考，泄放路径要从钳位器 FET 经
  DUT 板地回到高压卡地；这条低阻低感路径的接地设计属于 DUT 板接地概念。
- **[[utility-lines]]** —— DC 供电的可选诊断开关由 utility line 或其它控制信号控制。
- **[[utility-card]]** —— DC 供电文档要求变换器输入接 DUT 板上的 +5 V utility power supply；
  Utility Card 的 `UP5V` 是 +5.0 V utility 电源。**推断**：`UP5V` 是该输入的常见来源，但文档
  没有逐字把两者绑定。
- 本页未建页的卡：`DC Scale AVI64`、`DC Scale FVI16`、`DC Scale PVI8`、`PS 1600` 系列。

## 版本

- 总述页 `Functional changes`：**Introduced in SmarTest 7.3.1 / 8.1.0**；各子页写 7.3.1。
- 7.4.0：AVI64 加入合规范围表；7.4.3：保护电路优化（新增推荐二极管型号、新增诊断继电器）；
  7.5.0：FVI16 加入；7.6.0 / 8.3.4：XPS256 加入。
- AVI64 HV 保护专页：**Introduced in SmarTest 7.5.4**。
- 表注：FVI16、PVI8、UHC4/UHC4T、MBAV8+ 仅 SmarTest 7；XPS256 仅 SmarTest 8。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本的文档整理，未在机台上验证。

## 出处

- `02.03.07.03_HV__High-Voltage__protection.htm` —— 风险模型、三类卡、三组件方案、生产模式
  作用域、版本 7.3.1/8.1.0。
- `02.03.07.03.01_HV_protection_-_Root_causes_for_high-voltage_damages.htm` —— 缺陷 DUT
  （含“已通过低压隔离测试仍可能有瞬态”）、意外闭合继电器（误闭合/重叠切换/粘死）。
- `02.03.07.03.02_HV_protection_-_Compliance_range.htm` —— operating/compliance 定义、全部
  卡型数值表、高低压卡清单、HV-HV 冲突例子。
- `02.03.07.03.03_HV_protection_-_Recommended_protection_circuitry.htm` —— 三组件拓扑、公共
  钳位轨、泄放地路径、电流消耗。
- `02.03.07.03.03.01_HV_protection_-_Clamp_diodes.htm` —— 二极管接法、Kelvin、布局规则、
  选型要求、CMLD6001/DSL70/100 nF 物料。
- `02.03.07.03.03.02_HV_protection_-_Clamp_regulator.htm` —— 正/负钳位公式、参考电压选择、
  二极管 Uf 修正、按卡型的 R02/R08 表、BADC 可用范围缩小、完整 BOM。
- `02.03.07.03.03.03_HV_protection_-_DC_supply.htm` —— ±24 V DC-DC、+5 V 输入、参考电压、
  诊断开关、物料与电流。
- `02.03.07.03.04_HV_protection_-_Impact_on_stimulations_and_measurements.htm` —— DC/AC 影响
  分类与原因。
- `02.03.07.03.04.01_HV_protection_-_Impact_on_leakage_current_example.htm` —— 漏电差值
  < 1 nA 的测试条件与结果。
- `02.03.07.03.04.02_HV_protection_-_Impact_on_rise_time_example.htm` —— 上升时间 +0.3 ns 的
  测试条件与结果。
- `02.03.08.01.01.05_AVI64_HV__High-Voltage__protection.htm` —— AVI64 被 FVI16 损伤、TVS +
  快速开关二极管方案、SMLJ45A/SMLJ85A/CMOD3003、感生负载脉冲根因。
