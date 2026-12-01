---
type: concept
title: Ganging（utility block 级联）
tags: [concept, ganging, utility, sequencer, utsc, pogo-block]
related:
  - "[[pin]]"
  - "[[utility-card]]"
  - "[[utility-line-assignments]]"
  - "[[utility-pogo-block-utility-card-v93000-exa-scale-systems]]"
  - "[[utility-line-view]]"
  - "[[cross-card-ganging-requires-ddic]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05.03_Ganging_utility_blocks.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05_Sequencer-controlled_utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05.01_Serial_interface_for_sequencer-controlled_utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05.02_Specifications_for_the_serial_interface.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05.04_Mask_mode_of_sequencer-controlled_utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05.06_Setting_up_sequencer_control_of_utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05.07_SmarTest_7_dependencies_between_static_and_dynamic_access.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.312_UTSC__UTSC__-__UTility_line_Serial_Configuration.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.265.02_UTILITY_SEQ_MODE.pogoBlock.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.08.04_Utility_Card.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.01_Utility_line_assignments.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.07_Utility_line_capabilities_in_relation_to_the_system_hardware.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05.05_Galvanic_separation_between_utility_line_serial_interface_and_digital_pi.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.01.01_GLOBAL_section.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Ganging（utility block 级联）

> 几个 utility pogo block 串成一个 gang 后，只有 master 那块的串行接口接线有效，slave 的接口脚必须悬空，串行字长变成整组之和。接线、连续性或字长错一处，整组 utility line 都不会按预期翻转。

## 语法 / 参数

三种定义 gang 的入口（这里只列影响原理理解的形式，具体参数看对应 API/命令页）：

| 层面 | 形式 | 关键约束 |
|---|---|---|
| SmarTest 7 · L2 test method | `UTILITY_SEQ_MODE.pogoBlock(startPogo, endPogo)` | 范围即一个 group，`startPogo` 为 master；两端必须是同一 Utility Card 的块 |
| L1 firmware（`UTSC`） | `UTSC {(word) \| ALL}, {mode} [, maskMode]` 与 `UTSC? ...` | `word` 可给整组列表如 `(165,166,167,168)`；`mode` 为 `RD` / `RW` / `OFF`，可选 `MASK` |
| SmarTest 8 · DUT board description | `utilityControl` 元素 | 至少定义两个连续的 utility pogo block |

SmarTest 8 的定义原文：

> The ganged utility blocks are to be defined by element `utilityControl` of the DUT board description file with minimum two contiguous utility pogo blocks defined.

SmarTest 7 的定义原文：

> The ganged utility blocks are to be defined by the `UTILITY_SEQ_MODE.pogoBlock()` test method API.

`UTSC` 对自身机制的描述（逐字）：

> Serial control involves shifting data into or out of (for reading) a 32‑bit (4‑row utility block) shift register associated with each utility block. `UTSC` can internally chain the shift registers of the selected utility blocks together ('ganging'). Once a gang has been set up, all `UTSC` commands must reference the whole group.

## 是什么

**一句话原理**：每个 utility pogo block 自带一条串行接口和移位寄存器；ganging 把若干连续 block 的移位寄存器在硬件内部串成一条，使同一组数字 pin 的一次串行传输覆盖整组所有 utility line。

文档定义：

> A serial interface for sequencer‑controlled utility lines can handle the data stream for more than one utility block. This cascading of serial interfaces of utility blocks is called "ganging" in the context of the sequencer‑controlled utility lines.

**适用机型**（种子 Note）：V93000 Pin Scale / Smart Scale 的 SmarTest 7 与 SmarTest 8；V93000 EXA Scale 的 SmarTest 7 需配 optional Utility Card；EXA Scale 的 SmarTest 8 配 optional Utility Card 时由 pattern sequencer 经机内数据通路控制（此时串行接口脚无功能）。

**master / slave 是这套机制的核心**。串行信号只进 master，slave 的接口脚不参与，内部路由负责把它们串起来：

> The block with the lowest number becomes the master.
>
> Only the serial interface pins on the master must be connected to the digital pins that you will be using to supply the control signals.
>
> The interface pins of the slave utility blocks must be left floating. The required connections for ganging the slave blocks are routed internally.

**常见错法 1：把 slave 的接口脚也接到数字 pin。** 文档要求 slave 悬空；`UTSC` 也说明：

> Ganging is done internally; there is no need to connect the serial inputs and outputs of utility blocks together physically on the DUT interface board.

也就是说，gang 是硬件内部链，不是 DUT 板上的外部“手拉手”接线。**推断**：额外去驱动 slave 接口不仅不受支持，还会与内部路由冲突，无法按 master 的串行字控制整组。

**常见错法 2：把不连续的块编成一组。** 规则要求：

> The ganged utility blocks must be contiguous.
>
> Up to eight pogo blocks can be controlled by a single serial interface.

`UTSC` 的报错说明把 `(1,3,5)` 这种非连续组合列为“不可连接”；改模式必须以整组为单位（先全组 `OFF` 再重组），一个块不能同时属于两个 gang，且最多八块。`UTILITY_SEQ_MODE.pogoBlock(startPogo, endPogo)` 还要求范围不跨卡：

> `startPogo` and `endPogo` must define pogo blocks of the same Utility Card. Defining a range that covers multiple Utility Cards is not supported.

种子文档另有一条机型限制：

> On V93000 EXA Scale systems running SmarTest 7 and equipped with more than one optional Utility Card, ganging utility blocks across Utility cards is not supported.

**常见错法 3：以为各 block 会依次或独立翻转。** 实际是整组一次性并行刷新：

> The serially transferred data are internally stored in a hardware register and transferred in parallel to all utility lines of the controlled group of ganged blocks:
>
> - Utility lines are not toggled while the data are transferred via the serial interface is in progress.
> - All lines change the state in parallel as soon as the transfer via the serial interface has been finished.
> - Because the time required for this hardware based dynamic switching is negligible, latency can be disregarded.

**推断**：gang 内各线在同一时刻生效；如果按“先 block 1、再 block 2”的顺序去设计 DUT 侧电路或时序假设，就会对不上。

**数据宽度是 ganging 的直接后果。** 单个 block 的字宽是 16 bit（2-row）或 32 bit（4-row），gang 后字宽相加：

> Ganging of utility blocks allows you to expand the data width beyond that of a single word (either 16 or 32 bits), where the number of ganged utility blocks multiplies the available word width.
>
> With word widths of 32 bits, available on 4‑row utility blocks, it is possible to control up to 256 utility lines (8 utility blocks with 32 utility lines each) by three (or four) digital pins.

种子另举了 16-bit 的例子：三个 16-bit 块 gang 后得到 48 bit，一次数字串行 burst 就能写完。

因此 pattern 的串行位长必须按整组算：两个 2-row 块要移 32 bit，两个 4-row 块要移 64 bit（`02.03.04.05.06` 的 Example 2）。字宽由 DUT 接口上装的 2-row / 4-row pogo block 决定；DUT 接口不允许混装两种块（`02.03.04.01`），所以**推断**同一接口上的 gang 以同一种字宽为基准。

**多组 gang 可以并存。** 种子文档：

> It is possible to configure more than one ganged group. For example, you can set up digital control of utility blocks 1,2,3 via a set of three digital channels and at the same time set up digital control of utility blocks 4,5,6,7 via another set of three digital channels. Sequencer control of the groups of utility blocks can be switched on and off independently.

即：每一组占自己的几个连续块、自己的数字 pin，互不干扰；但同一个块不能同时属于两个 gang（`UTSC` 错误条件）。

**和 mask mode 的关系**：增强串行协议的 mask mode 同样支持连续块 ganging（`02.03.04.05.04`：`Ganging (or cascading) of contiguous utility blocks is supported.`）。mask 只是每线增加掩码位，master/slave、连续性、字宽规则不变。

**和静态访问的关系**：`RW` / `RD` 都会在关闭状态下打开 ganging，`OFF` 关掉 ganging 并回到并行访问；`RW` 经 SINP 串行写，`RD` 经 SOUT 串行读（也可配合 `UTOT` / `UTIX?` 并行访问）。gang 以 `RW` 配置时，该 block 不能再通过静态访问（如 `FLEX_UTILITY_RELAY`）改变线状态，必须先关闭 dynamic access（`02.03.04.05.07`）；`UTSC` 文档的概括是 `If sequencer control is active, static utility line access is disabled`。

**术语陷阱**：本页的 ganging 是 **utility block 的串行级联**。同一套文档里 "ganging" 还用于 **DC Scale 电源通道并联**（UHC4T、DPS128/64、XPS256，由 `DFPS` / `DDIC` / `PALS` 描述），那是另一套硬件和命令族，见 [[cross-card-ganging-requires-ddic]]。两者不能互相套用规则。

## 典型用法

SmarTest 7 的最小 API 片段（`02.03.04.05.06` Example 2，两个 2-row block）：

```
UTILITY_SEQ_MODE utiSeqModeOn;

utiSeqModeOn.pogoBlock(1,2).mode(TM::SEQ_POGO_MODE_RW );
utiSeqModeOn.execute();
```

同例对位长的说明：

> If you were to gang two 2-row utility line blocks together you would need to set up a pattern of twice the length as you would have to shift in 32 bits instead of just 16.

L1 `UTSC` 的整组写法（`02.06.02.02.312` 示例）：

```
UTSC (165,166,167,168),RW     # 四个连续块组成一个 gang
UTSC? ALL                     # 查询所有 gang 与模式
UTSC (165,166,167,168),OFF    # 解散
```

SmarTest 8 的 `utilityControl` 片段（取自 `02.03.04.05.05` 的 galvanic separation 例子，只示意“连续块成组 + 三个控制 pin”；完整通用语法在它引用的 *Controlling utility lines*，本语料未收录）：

```
utilityControl {
  SPI UT1, UT2 {
    // You must use consecutive utility blocks UT1, UT2,...
    sinp = 42516;
    fram = 42503;
    sclk = 45716;
  }
}
```

SmarTest 7 的典型配置顺序（`02.03.04.05.06`）：接三（或四）根数字 pin 到 master 的串行脚 → 在 model file / `.technology` 里配 `utility_lines` 与 `pogo_size` → pin / level / timing → 按整组位长做 pattern → `UTILITY_SEQ_MODE.pogoBlock(start,end).mode(RW)` 启用。EXA Scale 的 SmarTest 8 把数据通路收进机内，DUT 板上的接口脚不再起作用（原文：`Already wired digital pins or other hardware at the interface pins are tolerated but does not have any functionality.`）。

## 和谁有关

- [[pin]] —— utility line / pogo block 属于 pin 阶段的资源配置。
- [[utility-card]] —— 提供八个 4-row utility pogo block、每卡 256 条 utility line 的硬件；EXA Scale 的 ganging 依赖它。
- [[utility-line-assignments]] —— 2-row/4-row block、每块 16/32 线、接口块编号，决定 gang 的字宽基准。
- [[utility-pogo-block-utility-card-v93000-exa-scale-systems]] —— Utility Card 上 pogo 引脚与块编号的映射。
- [[utility-line-view]] —— 运行期查看 utility line 状态。
- [[cross-card-ganging-requires-ddic]] —— 同名但不同机制：DC Scale 电源通道 ganging，命令族是 `DFPS` / `DDIC` / `PALS`。
- `UTILITY_SEQ_MODE.pogoBlock()`、`UTSC`、`utilityControl` —— 三种定义 gang 的入口；本 wiki 暂无独立 object 页。

## 版本

- ganging 功能：**Introduced in SmarTest 7.1.0**（种子 `Functional changes`）；SmarTest 7.2.0 在 ATH/CTH/STH DUT Scale 与 LTH 引入 256 条 sequencer-controlled utility line。
- `UTILITY_SEQ_MODE.pogoBlock()`：Introduced in SmarTest 7.2.1；7.10.1 增加 165…272 / 265…272 的 Utility Card pogo block 编号范围。
- `UTSC`：Introduced in SmarTest 7.1.0；7.4.2 增加 `maskMode`；7.10.1 支持三位块编号。
- Utility Card：Introduced in SmarTest 7.10.0；第二张 Utility Card 在 7.10.1 / 8.3.5 支持。
- EXA Scale 的 sequencer control：SmarTest 8.3.4 支持；SmarTest 8 走机内数据通路。
- SmarTest 8 `utilityControl` 元素的引入版本：文档未覆盖。
- 本 wiki 面向 SmarTest 7.10.3；本页按文档整理，未在机台验证。

## 出处

- `02.03.04.05.03_Ganging_utility_blocks.htm` —— 种子：定义、master/slave、连续性与八块上限、并行刷新、字宽、机型限制、版本。
- `02.03.04.05_Sequencer-controlled_utility_lines.htm` —— dynamic access 背景、串行接口与 Utility Card 的适用机型。
- `02.03.04.05.01_Serial_interface_for_sequencer-controlled_utility_lines.htm` —— SINP/FRAMn/SCLK/SOUT 四脚，以及“每个接口可独立、也可级联”。
- `02.03.04.05.02_Specifications_for_the_serial_interface.htm` —— 串行接口电平、时序与 10 MHz 上限（整组一次刷新的物理层）。
- `02.03.04.05.04_Mask_mode_of_sequencer-controlled_utility_lines.htm` —— mask mode 明确支持连续块 ganging。
- `02.03.04.05.06_Setting_up_sequencer_control_of_utility_lines.htm` —— Example 2 的 ganging API 调用与 32/64 bit 位长说明。
- `02.03.04.05.07_SmarTest_7_dependencies_between_static_and_dynamic_access.htm` —— `RW` 模式下静态访问被禁用。
- `02.06.02.02.312_UTSC__UTSC__-__UTility_line_Serial_Configuration.htm` —— `UTSC` 语法、整组约束、错误情形与示例。
- `02.07.04.01.265.02_UTILITY_SEQ_MODE.pogoBlock.htm` —— `startPogo`/`endPogo` 范围、master 规则、同一 Utility Card 限制。
- `02.05.08.04_Utility_Card.htm` —— 八个 4-row block / 256 线的硬件来源。
- `02.03.04.01_Utility_line_assignments.htm` —— 16/32 线块与 2-row/4-row 不可混装。
- `03.09.01.07_Utility_line_capabilities_in_relation_to_the_system_hardware.htm` —— 各 test head 的 dynamic/static 能力。
- `02.03.04.05.05_Galvanic_separation_between_utility_line_serial_interface_and_digital_pi.htm` —— `utilityControl` 连续块片段。
- `02.04.01.03.01.01_GLOBAL_section.htm` —— `utility_lines` / `pogo_size` 的模型文件定义。
