---
type: concept
title: DUT Board Grounding（DUT 板接地）
tags: [concept, grounding, dut-board, return-path, signal-integrity]
related:
  - "[[pin]]"
  - "[[ground-sense-editor]]"
  - "[[utility-line-assignments]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.09.04_Grounding.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.01.09_Signal_return_paths.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.08.05_RF_grounding.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.08.05.01_Different_types_of_signal-ground_on_the_DUT_board.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.08.05.02_Connecting_the_different_grounds_on_the_DUT_board.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.08.05.03_Signal_integrity_of_propagating_signals.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.08.05.04_RF_signal_noise_degradation.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.02.03_Importance_of_ground_vias.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.04.06_Shielding_and_grounding.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.04.02_Electrical_design_for_mixed-signal_testing.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.04.07_Grounding_concept_for_power_applications.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.01.04_DPS_layout_rules_for_high_frequency_designs.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.01.04.01_Routing_sense_lines_and_guard.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.01.04.02_Channel_usage_in_multisite_DUT_boards.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.08.03.01.04_PS5000_ground_sensing.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04_Utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.02.03.08_Ground_connections_for_generic_WPI_DUT_boards.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.09_Ground_sense_editor.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# DUT Board Grounding（DUT 板接地）

> 把 "ground" 当成一个理想的零伏节点，就会漏掉回流电流走哪条路、要经过多少电感，
> 以及为什么同一个网络上有两个接地点就会形成环路。DUT 板的噪声、地弹、RF 泄漏和
> 测量偏差，多数不是"地不够多"，而是"回流路径不对"。

## 是什么

### 1. 地 = 受控回流路径，不是一个电压

文档先指出 "ground" 对每个人含义不同（signal ground、circuit ground、chassis ground、
safety ground、earth ground、reference ground、ground layer、zero volt、return path），
再给出 DUT 板设计者的定义：

> For DUT board designers, ground means "controlled return path" (see also Signal return paths) and grounding means connecting all grounds in a systematic way that all design objectives are met.

**推断**：同一块铜皮在不同语境下可以被称为参考、回流或屏蔽；设计问题不是"把地连起来"，
而是"让回流电流按设计意图流动"。

**文档事实**：文档还称，在电子设计中，研究显示了 grounding 相对于其他 compliance 方案的
重要性（`02.03.07.09.04`）。

文档列出的接地设计目标包括（`02.03.07.09.04`）：最小化 cross-talk、最小化 ground bounce、
最小化 RF loss、降低 voltage drop、可接受的 induced noise、改善 site-to-site correlation。
这些目标对不同子系统（digital、analog、DPS、RF）要求不同，甚至互相冲突，需要设计者判断
哪些要求适用。文档要求设计时考虑五项：

| 考虑项 | 文档说法 |
|---|---|
| Signal frequency | Digital signals are broadband. |
| Current amplitude | The voltage drop is proportional to the signal current. |
| Noise voltage threshold | The noise level a circuit can withstand or generate. For a cost effective design consider the acceptable noise level. |
| Return path | 低频走 least resistance，高频走 least inductance（更一般地说 least impedance）。 |
| Multiple propagation paths | 回流电流按各路径阻抗反比分配；必须只提供一条位于信号路径正下方（或附近）的回流路径。 |

### 2. 回流路径随频率改变

> High-speed signals follow the path of least inductance, and the DC/low speed signals follow the path of least resistance.

**文档事实**：DC/低速时地平面以宽大的弧形回流路径提供 least resistance；高速时 least inductance
的路径倾向于"直接在信号导体下方"（`02.03.07.01.09`）。对极小电流的 DUT 板，为了压低
ground noise source，信号和地的路径也要按高速数字的方式设计：

> When designing a DUT board for very low currents, you want to minimize any ground noise sources. So the paths for the signal and ground lines should be designed like the ones for high-speed digital.

回流路径不是理想导体，文档用电压误差点明了后果（`02.03.07.08.05.01`）：

> There is non-zero inductance in the return path: V error = L * dI/dt .

**推断**：所以"信号层旁边随便有一块地、板子另一端也连到地"并不构成高频意义上的回流路径；
高频回流必须紧贴信号，否则 L 与 dI/dt 产生的误差就会叠加到测量上。

### 3. 两种接地概念

文档明确区分两种根本不同的做法（`02.03.07.09.04`）：

> The mixed-signal grounding concept, where different ground types (such as DGND, AGND and UGND) were kept separate until connected close to the DUT using electric (inductors) or magnetic (beads)

> Today's SOC-type grounding concept, where all grounds are connected right underneath each DUT in a robust Faraday-Cage-like grid.

**mixed-signal 做法**（`02.03.07.04.02`、`02.03.07.04.06`）：数字地与模拟地各用大面积独立
ground plane，两个平面只在靠近 DUT 处（例如插座下方）用电感连接；电感挡住数字地上的
spike，保护模拟地。文档还要求所有地连到一个 common star point；utility line 或外部器件
（buffer 等）单独一层地，再用 inductor 连到其它地平面。

**SOC / Faraday cage 做法**（`02.03.07.08.05.02`）：RF、analog、DPS、utility、digital 各自用
专用地层（RFGND、AGND、DPSGND、UGND、DGND），在整个信号走线过程中保持分离，只在 DUT
正下方或附近才连接；垂直连接靠多个 ground via，整体呈感性。文档说今天的多数现代器件
DUT 板用这种 SOC-type 方案。

两种做法的适用边界，文档只给了一句关键判据（`02.03.07.08.05.02`）：

> The traditional concept of grounding is applicable at low frequencies only. At higher frequencies the more generalized concept of return path applies instead.

**文档事实（同章 note）**：ferrite bead / inductor chip 做地间磁去耦的做法，是 SOC 器件还很
EMC 敏感时代的推荐；除 Mixed Signal board 等接地方案外，对今天多数 SOC 应用已被视为
over-designed 或 undesirable（`02.03.07.04.02`）。

**文档事实（WPI 板例）**：generic WPI DUT board 的 analog 与 digital ground 是分开的；
有些模拟板上的 pin 属于 digital ground，其 ground pin 不连接模拟 pogo segment 的地块
（`02.03.11.02.03.08`）。

### 4. 唯一回流路径与地环路

文档把"避免地环路"写成硬要求：

> Always avoid ground loops. That is, avoid ground circuits where currents can flow in more than one path, or for higher frequencies, where signals can propagate in more than one path.

> Note Avoid ground loops! Provide one path only!

为什么"多一条路"不是冗余而是错误：

> The return current is distributed inversely proportional to the impedance of each path. Therefore, make sure to always provide only one return path right underneath (or nearby) the signal path.

> If a ground connects two points, current should have one path but not an alternative path. Even a return via or return pin far away from the signal pin will cause a ground loop.

**文档事实**：两条（或多条）路径上的信号分配会随频率或电平轻微变化而改变；如果其中一条
路径拾取更多感应噪声、或串扰抑制更差，结果就会变得尤其糟糕（`02.03.07.09.04`）。
RF 文档给了一个具体失效机制：loop-back 路径中大部分信号功率走预期路径，但一小部分
经另一条路径返回；第二条路径上有 aggressor 噪声时，这路低电平绕行信号会把"信号 + 噪声"
带回来，造成 S/N 退化（`02.03.07.08.05.04`）。

**推断**："把所有地在 DUT 下汇合"与"每个信号只有一条回流路径"并不矛盾：前者说的是不同
地域之间的唯一连接点，后者说的是同一信号的回流不得分叉。把前者理解成"到处连"，就会
制造后者要避免的环路。

### 5. 回流路径的连续性 = 屏蔽

RF 文档把传播模式说得很明确（`02.03.07.08.05.03`）：

> Once inside the DUT board, the integrity of the signal needs to be protected and propagation must be kept in TEM-mode at all time.

水平传播靠信号层旁边的一层地（microstrip）或两侧各一层地（stripline）把场"夹住"；垂直
传播靠信号 via 周围的 ground via 提供回流路径和 fencing/shielding。**文档事实**：信号 via
某一侧缺少 ground via 时，RF 泄漏和串扰就会出现在没有 ground via 的那个方向。过孔本身也
有频率上限——四个 ground via 包围的 optimized via 相对稳定，没有 ground via 的
non-optimized via 在超过 1.5 GHz 后性能急剧下降（`02.03.07.02.03`）。

**文档事实**：不同信号类型要按层在垂直方向分开；RF 器件常放板子两面，所以两侧各需一对
RF signal-ground 层，中间夹 digital、analog、DPS、utility 层（`02.03.07.08.05.01`）。

### 6. 噪声如何变成测量误差

- **数字信号**：快速开关和大摆幅产生较大电平噪声；数字电路内部比较器有阈值裕量，能容忍
  一部分噪声（`02.03.07.08.05.01`）。
- **模拟/RF 信号**：对注入噪声非常敏感，会直接造成测量值误差和精度下降；但它们本身
  "clean"，不会向邻近信号注入噪声。降低 aggressor 影响的办法是给它们低电感回流路径，
  即信号走线旁的地结构。
- **DPS**：性质取决于它供电的 DUT 信号，所以文档要求不同信号类型用独立 DPS 供电
  （例如 DPS1 给 digital、DPS2 给 analog、DPS3 给 RF）。
- **utility 地**：utility pogo block 的 UGND 可以接到 DUT 板的 DGND，但两个地域之间可能
  需要加 galvanic separation，否则地环路会负面影响 level accuracy 并向测量引入噪声
  （`02.03.04`）。
- **ground sense**：Pin Scale 5000 用独立 ground sense pin 远端 sensing DGND 连接，补偿
  force/measure 回流路径上的压降；默认地参考是卡内内部地，要获得最佳精度必须在 SmarTest
  里启用 ground sense（`02.03.08.03.01.04`）。板子有没有 ground sense，必须反映到测试
  程序的 ground sense 定义中；文档还明确 ground sense 连接上不许加串联电阻。
- **测量时序**：高精度低噪声测量的 best practice 是避免在做敏感 analog/RF 测量时同时
  切换大电流（`02.03.07.08.05.02`）。

### 7. 错用会错在哪

以下后果由前文的文档原理推出（**推断**），文档没有逐条列出这些错误组合。

1. **把地当理想零伏节点**：忽略回流电感和 `V error = L * dI/dt`，以为"多铺地、多打孔"
   就够；高频下回流不贴着信号走，噪声和压降直接进入测量。
2. **各信号地在多处相连**：DGND/AGND/UGND 在整块板上到处短接，形成地环路；数字噪声经
   地进入模拟/RF，UTILITY 地环路还会拉低 level accuracy。
3. **给回流留了第二条路**：哪怕只是一个远处的 return via 或 return pin，也会构成 loop；
   回流按阻抗分配、随频率漂移，噪声和串扰的路径不可控。
4. **信号层旁没有完整回流层，或 via 周围缺 ground via**：高频场泄漏/串扰沿缺失方向发生；
   没有 ground via 的 via 在 1.5 GHz 以上性能急剧下降。
5. **DPS 或地按"能供电就行"共用**：digital 的开关噪声经共用电源/地耦合到 analog/RF，
   SNR 下降，multisite 时 site 间相关性也变差。
6. **板与程序不一致**：DUT 板做了 ground sense，程序却按无 ground sense 的板型定义（或
   在 ground sense 线里串电阻），远端补偿失效，精度达不到板子设计要求。

## 典型用法

### 文档推荐的板级组织顺序

以下是文档给出的设计组织方式，不是 SmarTest 的操作步骤。

1. **先分信号域，再分层**：RFGND、AGND、DPSGND、UGND、DGND 各用专用地层；不同信号类型
   在垂直方向分层，RF 信号-地成对层放在板子两面，中间放 digital / analog / DPS / utility 层
   （`02.03.07.08.05.01`）。
2. **给每一段信号配回流**：水平方向用相邻地平面（microstrip 一侧、stripline 两侧）；垂直
   方向在信号 via 周围放 ground via。DPS 的 Force、Sense、Ground Sense 走信号层，Ground 走
   相邻层，两层 polygon 形状相近且地 polygon 覆盖信号层区域；用 ground island polygon 可以
   隔层省地层（`02.03.07.01.04`）。
3. **只在 DUT 下汇合**：不同地域贯穿整个走线保持分离，只在 DUT 正下方或附近用多个 via
   连接。把电源层和地层放在靠近 DUT 侧（而不是旧设计的中间层）可以缩短 via、降低电感。
   若必须维持单一接地点，可以容性多点连接到 signal ground，并保持电容引线短
   （`02.03.07.09.04`）。
4. **把噪声挡在源头**：按需求选卡（普通多 pin 卡用于一般要求，clean-signal 卡只给低电平
   严格 pin）；在卡输出、靠近 pogo pin landing 处滤波；在 DUT 附近做强滤波；走线避免拾取
   额外噪声；以上手段组合使用（`02.03.07.09.04`）。
5. **多 site 分开**：每 site 用独立 DPS channel；digital 与 analog/RF 用不同 DPS block；
   每个需要 DUT 电源的 pin 用独立 DPS channel。每 site 有独立接地结构，用地层或
   ground island 分隔；同层不同信号类型之间留 void（文档给 0.1 inch、即 100 mil 或更大的
   void path）；site 之间用 through-board via 形成各自独立的 Faraday cage
   （`02.03.07.01.04.02`）。
6. **sense / guard 按临界信号处理**：sense line 作为走线，在尽量靠近 DUT 处接到 force；
   小电流高精度测量时 guard trace 环绕 force/sense，guard DPS channel 不接 device、充到与
   供电 pin 相同的电压（`02.03.07.01.04.01`）。
7. **板与程序对齐**：Pin Scale 5000 用 [[ground-sense-editor]] 按 site 配置 ground sense
   pogo；测试程序里的 ground sense 定义要匹配 DUT 板类型；ground sense 连接上不加串联
   电阻（`02.03.08.03.01.04`）。

### 文档明确给出的数值

| 项 | 文档值 | 出处 |
|---|---|---|
| DGND 与 UGND 之间的连接（power applications） | 10 Ω、≥ 1 W 电阻 | `02.03.07.04.07` |
| ground sense 电压范围 | \|VGS\| ≤ 500 mV；\|VGS\| > 100 mV 时规格范围要相应缩减 | `02.03.08.03.01.04` |
| ground sense 串联电阻 | 不允许加 | `02.03.08.03.01.04` |
| 高频 RF 的 ground pin 数 | > 1 GHz 用四个 ground pin | `02.03.07.08.05.04` |
| 无 ground via 的 via 性能 | 超过 1.5 GHz 急剧下降（有四个 ground via 的 optimized via 相对稳定） | `02.03.07.02.03` |
| 同层不同信号类型之间的 void | 100 mil void path；ground island 分隔常用 0.1 inch 或更大 | `02.03.07.01.04.02` |
| 同轴电缆阻抗 | 50 Ω（视频 75 Ω） | `02.03.07.04.06` |
| RF 同轴电缆泄漏 | 通常远低于 -100 dBc | `02.03.07.08.05.03` |

### 屏蔽、guard 与接地细节

- **屏蔽**（`02.03.07.04.06`）：grounded shield trace 吸收两条走线之间的信号，使敏感节点不受
  干扰。同轴电缆阻抗用 50 Ω（视频 75 Ω）；analog 电缆屏蔽接 AGND，digital 接 DGND，
  DPS/PMU 的 force/sense 线屏蔽接 guard connector；传输线阻抗要与测量仪器匹配，低电压 ECL
  用阻抗匹配同轴电缆。接高阻输入时同轴约呈 100 pF/m 的容性负载，高频下要确认信号源能驱动。
  要求不严时可用 twisted pair 或 strip line（信号线正下方一条宽地导体）。屏蔽会增加干扰线和
  被保护节点的容性负载；必要时把屏蔽环改成 driven guard（用 voltage follower 驱动到与被保护
  节点同电压），但 follower 带宽有限，只能用于音频等低频场合。
- **mixed-signal 补充**（`02.03.07.04.02`）：物理分开输入和输出信号线；analog 与 digital 信号
  分开，必要时在两层之间加地平面；数字/模拟信号及其地的连线尽量短，以减小寄生 L/C；用滤波
  去掉经电源引入的 spike；DUT 的 digital 与 analog 尽量用独立电源通道。文档还注明，utility
  ground 与 digital ground 之间"低电感并非绝对必要"。
- **power application 的地平面归属**（`02.03.07.04.07`）：UGND 供 utility line、utility power
  和 V93000 infrastructure；digital 测试头卡接 DGND；analog 测试头卡、DC Scale 卡、DPS-slot
  电源接 AGND。例：PS1600 的全部 ground pin→DGND；AVI64、DPS128/DPS64、XPS256 的 GND→AGND；
  utility power 的 UGND/UGNDs→UGND；SE-UDPS 的 G1…G4 可按需接任意 GND。DUT GND 是每个 DUT
  的局部地区，经多条低阻 trace 或 via 连到 AGND 和 DGND；文档图中未画 ground sense line。
- **ground sense 补充**（`02.03.08.03.01.04`）：SD/HD pogo block 的 ground sense pin 由 16 个
  通道共享，VHD 由 32 个通道共享；32-channel 模块上相邻逻辑板的 ground sense pogo 之间经
  1 kΩ 电阻相连。PS1600 会忽略 ground sense 连接。DGNDS pin 每 site 独立时，最好用独立 probe
  或 Kelvin socket 的 sense 连接接到 DUT ground pad；多 site 共享时接到靠近 DUT 的地平面。
  HD 与 VHD 兼用的板子只接 DGNDS-A，不要接 DGNDS-B（除非板子设计为使用 VHD 的全部 pin）。
  ground sense editor 中，SD/HD pogo block 的 pin 17、VHD pogo block 的 pin 33 是地 pin。
- **multisite 补充**（`02.03.07.01.04.02`）：先设计第一 site 的最优 DPS 通道分配，再一致地
  copy-and-paste 到其它 site；最理想是每层都用 void 街道隔开 site，至少 top 和 bottom 层要为
  最关键的 RF/analog 路径做完整分隔。
- **guard 补充**（`02.03.07.01.04.01`）：某些 DC Scale 电源卡没有专用 guard pin，可用相邻的
  force pin 布 guard trace。

### 同文档的相邻警告

`02.03.07.04.02` 在 mixed-signal 接地的同一页还给了 PS400 的板级警告：PS400 的 ESD
保护电路即使在 DISCONNECT 状态也把 I/O 线硬钳到内部电源轨（-4 V 和 +8 V）；若同一 device
pin 还要接"高压"资源，必须在 DUT 板上加 relay 隔离 PS400，否则会永久损坏 PS400 Pin Scale
卡；为 PS800/PS3600 设计的 DUT 板不一定适用于 PS400。

## 和谁有关

- **[[pin]]** —— pin 阶段以 DUT board wiring 为输入来划分通道与 device pin；该阶段也把
  ground sense editor 列为可选配置项（`02.08.04.18.03.09`）。
- **[[ground-sense-editor]]** —— Pin Scale 5000 上按 site 配置 ground sense pogo 的 GUI；
  配置结果必须与 DUT 板是否做 ground sense 一致，否则远端补偿对不上。
- **[[utility-line-assignments]]** —— utility pogo block 的线数与 block 布局；这些 block 上的
  UGND 是 DUT 板接地设计的一部分（UGND 接 DGND 时可能需要 galvanic separation）。
- 文档中的 "Connecting the different grounds on the DUT board"、"Signal return paths"、
  "RF grounding" 等主题在本 wiki 尚无独立页面，先以反引号记名，不建链。

## 版本

- `02.03.07.09.04_Grounding.htm`、`02.03.07.08.05_RF_grounding.htm` 及其四个子话题：
  **Introduced in SmarTest 7.2.0**。
- `02.03.07.01.09_Signal_return_paths.htm`、`02.03.07.02.03_Importance_of_ground_vias.htm`：
  **Introduced before SmarTest 6.3.2**。
- `02.03.07.01.04_DPS_layout_rules_for_high_frequency_designs.htm`：**Introduced in SmarTest 7.1.4**。
- `02.03.07.01.04.02_Channel_usage_in_multisite_DUT_boards.htm`：**Introduced in SmarTest 7.2.0**。
- `02.03.07.04.07_Grounding_concept_for_power_applications.htm`：**Introduced in SmarTest 7.5.2 / 8.2.3**。
- `02.03.04_Utility_lines.htm`：**Introduced before SmarTest 6.3.2**；7.1.0 引入 sequencer‑controlled
  utility lines，7.2.0 引入 ATH/CTH/STH DUT Scale 与 LTH 上的 256 条 sequencer‑controlled
  utility line 及 external utility power（与接地无直接关系，仅记版本）。
- `02.08.04.18.03.09_Ground_sense_editor.htm`：**Introduced in SmarTest 7.10.3**。
- `02.03.08.03.01.04_PS5000_ground_sensing.htm`：**Introduced in SmarTest 8.4.2**——晚于本 wiki
  面向的 7.10.3，引用该页内容时需按版本核对。
- `02.03.07.04.06_Shielding_and_grounding.htm`、`02.03.07.04.02_Electrical_design_for_mixed-signal_testing.htm`、
  `02.03.11.02.03.08_Ground_connections_for_generic_WPI_DUT_boards.htm`：文档未覆盖版本信息。
- 本页按文档整理，未在机台或实际 DUT 板上验证。

**文档未覆盖**：

- ground via 的数量、间距、孔径，以及层厚、铜厚等具体 stack-up 数值（本页只列了文档明确写出的
  少数值）。
- "低频 / 高频"的分界频率，以及 mixed-signal 与 SOC-type 两种接地概念的定量选择判据。
- 可接受的 ground noise、voltage drop、induced noise 的具体阈值；文档只说要按应用判断。
- 种子页 "Related information" 里的 "SmarTest 7: Grounding of Trigger Signals (MBAV8+ (MCE)
  specific / AV8 (MCA) specific / 6GQS (MCC) specific)"：语料未收录正文。
- 如何在 SmarTest 中真正启用 PS5000 ground sensing：`02.03.08.03.01.04` 的 "Defining ground
  sense in SmarTest" 只回指另一主题，本语料没有可操作的命令/步骤。

## 出处

- `02.03.07.09.04_Grounding.htm` —— 种子：ground 的定义、两种接地概念、设计目标与考虑项、
  推荐做法、限制噪声、避免地环路。
- `02.03.07.01.09_Signal_return_paths.htm` —— 低速/高速回流路径差异，极小电流板按高速设计。
- `02.03.07.08.05_RF_grounding.htm` —— RF 接地的总述：接地与信号完整性是 DUT 板布局的关键。
- `02.03.07.08.05.01_Different_types_of_signal-ground_on_the_DUT_board.htm` —— digital / analog /
  RF / DPS 的噪声特性，DPS 分供，RF 双层结构。
- `02.03.07.08.05.02_Connecting_the_different_grounds_on_the_DUT_board.htm` —— 专地层分离、
  只在 DUT 下汇合、垂直连接的电感行为、传统接地只适用低频。
- `02.03.07.08.05.03_Signal_integrity_of_propagating_signals.htm` —— TEM 模式、水平/垂直
  传播的回流层与 ground via、缺失 ground via 的泄漏方向。
- `02.03.07.08.05.04_RF_signal_noise_degradation.htm` —— 多路径导致 S/N 退化的机制与六条规则。
- `02.03.07.02.03_Importance_of_ground_vias.htm` —— 信号 via 周围四个 ground via 的作用与
  1.5 GHz 性能分界。
- `02.03.07.04.06_Shielding_and_grounding.htm` —— 屏蔽走线、同轴电缆屏蔽接地、driven guard、
  混合信号独立地平面与电感连接。
- `02.03.07.04.02_Electrical_design_for_mixed-signal_testing.htm` —— mixed-signal 的接地细则、
  star point、ferrite/inductor 的时代评价、PS400 警告。
- `02.03.07.04.07_Grounding_concept_for_power_applications.htm` —— UGND/DGND/AGND 三个 force
  ground plane、10 Ω 电阻、各卡的地平面归属、DUT GND 的低阻连接。
- `02.03.07.01.04_DPS_layout_rules_for_high_frequency_designs.htm` —— Force/Sense/Ground Sense
  与相邻 Ground 层、polygon 覆盖、ground island 省层。
- `02.03.07.01.04.01_Routing_sense_lines_and_guard.htm` —— sense line 与 guard 的走线规则。
- `02.03.07.01.04.02_Channel_usage_in_multisite_DUT_boards.htm` —— multisite 的 DPS 通道、
  site 间地隔离、void 宽度、每 site Faraday cage。
- `02.03.08.03.01.04_PS5000_ground_sensing.htm` —— ground sense 的通道分配、电压范围、板级
  接线建议、与测试程序 ground sense 定义的一致性。
- `02.03.04_Utility_lines.htm` —— utility pogo block 的 UGND 与 DGND 连接及 galvanic separation。
- `02.03.11.02.03.08_Ground_connections_for_generic_WPI_DUT_boards.htm` —— WPI 板 analog/digital
  地分离及部分 analog 板 pin 归 digital ground。
- `02.08.04.18.03.09_Ground_sense_editor.htm` —— Pin Scale 5000 按 site 配置 ground sense pogo 的 GUI。
