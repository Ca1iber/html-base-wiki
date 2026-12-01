---
type: concept
title: Sequencer-Controlled Utility Lines（由 pattern sequencer 控制的 utility line）
tags: [concept, utility, sequencer, pattern, dynamic-access, static-access]
related:
  - "[[utility-lines]]"
  - "[[ganging]]"
  - "[[pattern]]"
  - "[[sequencer]]"
  - "[[pattern-editor]]"
  - "[[set-utility-lines]]"
  - "[[get-utility-lines]]"
  - "[[utility-line-view]]"
  - "[[utility-card]]"
  - "[[utility-purpose-editor]]"
sources:
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09_How_to_set_up_sequencer_controlled_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01_Sequencer-controlled_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.01_Serial_interface_for_sequencer-controlled_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.02_Specifications_for_the_serial_interface.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.04_Mask_mode_of_sequencer-controlled_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.05_Setting_up_sequencer_control_of_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.06_SmarTest_7_dependencies_between_static_and_dynamic_access.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.07_Utility_line_capabilities_in_relation_to_the_system_hardware.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.04_Utility_line_control_software.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.265_UTILITY_SEQ_MODE.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.265.01_UTILITY_SEQ_POGO_MODE.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.266_UTILITY_SEQ_STATIC_MASK.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Sequencer-Controlled Utility Lines（由 pattern sequencer 控制的 utility line）

> utility line 不是「只能由工作站写」的慢速继电器控制线。同一批线还有一种动态访问方式：由
> pattern 驱动，与 sequencer 同步切换和读取。把它当成静态访问的加速版，或者开了动态后
> 又用静态 API 改同一块线，都会得到「命令没报错、线却没动」的结果。

## 语法 / 参数

本页只列区分两种访问方式所需的入口；完整的 API 参数见对应文档。

| 用途 | 形式 | 要点 |
|---|---|---|
| 声明硬件能力 | `utility_lines = 128, type = sequencer_controlled, pogo_size = 16` | `type` 是 `static` 或 `sequencer_controlled`，描述实装能力，不描述本次用法。 |
| 选择每块的模式（SmarTest 7） | `UTILITY_SEQ_MODE.pogoBlock(1).mode(TM::SEQ_POGO_MODE_RW)` | 模式是 per pogo block（或一个 gang）；枚举见下。 |
| 静态写 / 静态读（SmarTest 7） | `FLEX_UTILITY_RELAY` / `GET_UTILITY_LINES_STATUS`；固件命令 `UTOT` / `UTIX?` | 不经 pattern，不同步于 sequencer。 |
| 动态模式（固件层，SmarTest 7） | `UTSC {(word) \| ALL}, {mode} [, maskMode]` | 与 `UTILITY_SEQ_MODE` 管同一套模式；语法与整组约束见 [[ganging]]。 |
| 静态掩码（SmarTest 7） | `UTILITY_SEQ_STATIC_MASK.pogoBlock(1).mask(0x000E)` | 只在 mask mode 下有效，见下文「掩码」一节。 |
| SmarTest 8 | Utility Card 或 Wiring board 的 "utility actions" | 没有 `UTILITY_SEQ_MODE`；掩码由系统自动处理。 |

`UTILITY_SEQ_MODE.mode()` 的可选模式（`02.07.04.01.265.01`）：

| 选项 | 文档描述 |
|---|---|
| `TM::SEQ_POGO_MODE_OFF` | **Static mode** |
| `TM::SEQ_POGO_MODE_RD` | Sequencer-controlled reading mode |
| `TM::SEQ_POGO_MASK_MODE_RD` | Sequencer-controlled masked reading mode |
| `TM::SEQ_POGO_MODE_RW` | Sequencer-controlled reading and writing mode |
| `TM::SEQ_POGO_MASK_MODE_RW` | Sequencer-controlled masked reading and writing mode |

关键点是 `OFF` 并不叫 “disabled”，而就是 **static mode**。因此「关闭动态访问」与「回到静态访问」是同一个动作。

## 是什么

### 1. 同一批 utility line，两种访问方式；区别在「谁来驱动线状态变化」

**文档事实**（`03.09.01.06`）：

> Static access to utility lines is defined as parallel read/write using test method APIs or firmware commands. Dynamic access to utility lines is defined as serial read/write using the serial interface of utility pogo blocks which has to be set up and stimulated by a user‑defined pattern. Dynamic access must be enabled using test method APIs or firmware commands.

静态访问是 **parallel**：测试方法 API 或固件命令一次改多根线；动态访问是 **serial**：由用户 pattern 产生串行帧，经 utility pogo block 的串行接口写入。两者控制的是同一批 utility line，不是两套物理线路。

**文档事实**：两种能力由不同的板卡提供。静态线由 Clock board 经 passive Wiring board 引到 DUT interface；动态线由 active Wiring board 提供（`03.09.01.07`、`03.09.01`）：

> Static only utility lines can be controlled only by the SmarTest software. They are made available by the Clock board and passed through a passive Wiring board to the DUT interface.

> The master clock board is used only for static setup of utility lines and for configuring the active wiring board for "dynamic access" to utility lines via the serial interface.

所以「某台机能不能用 sequencer 控制」首先是 wiring board 能力问题，不是测试程序里开个开关就行。`03.09.01.07` 的对照表里，CTH/STH 的小 DUT interface 及部分旧序列号 wiring board 明确是 “Static access only”。

### 2. 为什么用 sequencer：把切换点放进 pattern 的时间轴

**文档事实**（`03.09.01`）：

> The advantage over the standard static access is that the utility lines can be controlled synchronously to the pattern sequencer.

静态 API 的问题不在慢，而在**不同步**（`03.09.01.01`）：

> Accessing the utility lines using these test method APIs is not synchronized with the pattern‑sequencer and can only be used to control slow devices such as relays.

**文档事实**：在 SmarTest 7 的串行接口上，切换动作确实落在 pattern 的波形上。`FRAMn` 的边沿定义了一次传输的边界（`03.09.01.02`）：

> With the falling edge of FRAMn, the state of the utility lines is read in parallel into a shift-register of the utility line controller.

> On the rising edge of FRAMn the content of the register is written in parallel to the utility line outputs.

因此动态访问的「同步」含义是：线的刷新时刻由 pattern 中 `FRAMn` 的上升沿决定，而不是由测试方法执行到哪一行的时刻决定。**错法**：在 functional test 中间调用静态 API 去切继电器，然后假设它和某个 vector 对得上——文档明确静态访问只适合 relay 这类慢器件。

**注意（推断）**：文档只承诺 “synchronously to the pattern sequencer”，没有给出逐 vector 的抖动/延迟数值；不要把它当成亚周期级时序保证。

### 3. 静态/动态如何分工：以 pogo block 为单位，动态使能后静态写受限

**文档事实**：模式按 utility pogo block 选择，`OFF` 即静态模式。动态访问不是自动生效的，必须先使能（定义见上）；一旦使能，同一块的静态写被挡住（`03.09.01.05`）：

> Static utility line access is blocked while sequencer control of utility lines is active.

SmarTest 7 的具体依赖（`03.09.01.06`）：

> For the utility blocks that have been configured with the UTILITY_SEQ_POGO_MODE test method API in RW mode it is not possible to set the utility line state via static access (see FLEX_UTILITY_RELAY test method AP). You must disable dynamic access inside the test method first.

`03.09.01.06` 的交互表（V93000 Pin Scale / Smart Scale，SmarTest 7）可整理为：

| 模式 | `FLEX_UTILITY_RELAY`（静态写） | `GET_UTILITY_LINES_STATUS`（静态读） | SINP 串行写 | SOUT 串行读 |
|---|---|---|---|---|
| `OFF`（static） | enabled | enabled | disabled | disabled |
| `RD` | enabled | enabled | disabled | enabled |
| `RW` | disabled | enabled | enabled | enabled |

由此可读出分工的关键细节：**被挡住的是静态写，不是静态读**。`GET_UTILITY_LINES_STATUS` 在三种模式下都 enabled；`RW` 只禁掉 `FLEX_UTILITY_RELAY` 这类静态写入口。`RD` 则只打开串行读，静态写仍然可用。注意 `03.09.01.05` 的 Note 是概括说法（“Static utility line access is blocked…”）；`03.09.01.06` 的逐模式表更细，只有 `RW` 禁用静态写。

关闭动态访问会把串行接口脚还原（`03.09.01.01`）：

> The four lines that make up the serial interface revert back to their original states (UGND or Reserved)

**错法**：测试程序里先用 `UTILITY_SEQ_MODE.pogoBlock(1).mode(RW)` 打开块 1，后面又用 `FLEX_UTILITY_RELAY` 写块 1。写入不生效，也不会表现为语法错误；必须先 `mode(OFF)`。

**推断**：因为模式是 per block（或一个 gang）选择的，未进入 `RD`/`RW` 的其它块仍可按静态方式使用。文档只按块给模式表，没有直接写出「混合使用」的完整规则；设计时应按块划分动态/静态用途并实机确认。

**文档未覆盖**：`OFF` 之后 utility line 的输出状态是保持最后一次值还是复位，文档没有说明；只写了串行接口四脚回到 UGND/Reserved。SmarTest 8 是否有同等的静态/动态互斥规则，文档也没有给出对应表——本节只覆盖 SmarTest 7。

### 4. 「sequencer 控制」有两种物理实现，配置面完全不同

**文档事实**：SmarTest 7 及 SmarTest 8 的 Pin Scale / Smart Scale，动态访问靠 **DUT 板上的数字 pin 驱动串行接口**：

> Every utility block can be independently controlled by its own serial interface and several interfaces can be operated at the same time. Alternatively, several utility blocks can be ganged together (daisy‑chained) so that a single serial interface controls several blocks

三根数字 pin 接 `SINP`、`FRAMn`、`SCLK`；SmarTest 7 可选第四根接 `SOUT` 回读。**推断**：SmarTest 7 的 pattern 里没有一条「切 utility line」的专用指令（文档只描述数字 pin 上的串行波形，未见 utility 专用 vector opcode）；pattern 产生的是这三根 pin 上的串行波形，utility line 控制器只是这段波形的接收方。**错法**：只改了测试方法 API 的 mode，却没有为这三根数字 pin 建 pin/level/timing/pattern，动态访问不会产生任何切换。

**文档事实**：EXA Scale + SmarTest 8 + optional Utility Card 走另一条路：

> On V93000 EXA Scale systems running SmarTest 8 and equipped with the optional Utility Card, the pattern sequencer controls utility lines via an internal data path.

此时 DUT 板上不需要额外连接，`FRAMn` / `SCLK` / `SINP` 无功能（已接的数字 pin 被容忍但无效）；用 Utility Card 的 “utility actions” 在 operating sequence 中控制 utility line。`utilityControl` 关键字不需要，已有也无效果。文档另有一条限制：Utility Card 不能作为 operating sequence 中唯一的 instrument，必须伴随另一个 test processor based instrument。

SmarTest 8 的 Smart Scale 则仍接三根数字 pin，但用 Wiring board 的 “utility actions”。

**文档事实**：SmarTest 8 的掩码由系统自动处理；SmarTest 7 需要显式设置。这一点决定了同一份测试程序跨版本迁移时不能照搬 mask 配置。

### 5. 掩码是动态模式内部的一层，不是第三种访问方式

**文档事实**（`03.09.01.04`）：掩码只作用于 sequencer-controlled 的线；被掩码的线忽略串行控制字里的对应位。

> Sequencer‑controlled utility lines can be masked using an enhanced serial protocol. Masked utility lines are ignored and the state is not changed regardless of the corresponding bit in the serial control word.

> The static mask allows masking utility lines, so that they do not get switched dynamically anymore.

「static mask」这个名字容易误解：它掩的是**动态翻转**，不是静态访问。动态掩码随串行协议逐线附带一位，使协议字长相对普通模式**翻倍**：

> The dynamic mask is included in the serial protocol and doubles the protocol word compared to the normal sequential mode. The protocol is enhanced with an extra mask bit per utility line.

动态掩码与静态掩码是 AND 关系：

> Both the dynamic mask bit of the serial protocol and the static mask bit must be set to 1 to unmask the belonging utility line.

**错法**：把块设成 `SEQ_POGO_MASK_MODE_RW`，pattern 却仍按普通字长（每线 1 bit）发送。掩码模式要求每线 2 bit，字长和位序都会错。增强协议同样支持 2-row 与 4-row block，也支持连续块 ganging。SmarTest 8 默认掩码，不需要在测试程序里追加这一步。

**文档口径不一致（存疑）**：`03.09.01.04` 写 “The static mask applies only to the mask mode `TM::SEQ_POGO_MODE_OFF` of the `UTILITY_SEQ_POGO_MODE.mode()` test method API.”；而 `UTILITY_SEQ_STATIC_MASK` 的 API 页写 “This API requires that the dynamic mask mode is enabled by API `UTILITY_SEQ_POGO_MODE` using the keywords `TM::SEQ_POGO_MASK_MODE_RD` or `TM::SEQ_POGO_MASK_MODE_RW`.”，并说其他 sequencer-controlled 模式下的设置会被忽略。两处不能同时成立，本页不替你选一个；实际以所用 SmarTest 版本的 API 行为为准。

## 典型用法

SmarTest 7 的最小配置顺序（`03.09.01.05`）：

1. 在 model file 的 `GLOBAL` 段写 `utility_lines = 128, type = sequencer_controlled, pogo_size = 16`，`.technology` 写 `utility_lines_per_pogo_block: 16`。
2. 把三（或四）根数字 pin 接到目标 utility block 的 `SINP` / `FRAMn` / `SCLK`（可选 `SOUT`）。
3. 用 Pin configuration / Level setup / Timing Setup 为这几根 pin 建普通数字 pin 的配置。
4. 在 Pattern Editor 中生成串行帧：`FRAMn` 拉低期间，按 `SCLK` 逐位移入控制字，`FRAMn` 上升沿并行刷新。
5. 在测试方法里先使能，再跑 functional test，最后关闭：

```
UTILITY_SEQ_MODE utiSeqModeReset;
UTILITY_SEQ_MODE utiSeqModeOn;
UTILITY_SEQ_MODE utiSeqModeOff;

ON_FIRST_INVOCATION_BEGIN();

//
// Reset previous settings
//
utiSeqModeReset.pogoBlock().mode(TM::SEQ_POGO_MODE_OFF);
utiSeqModeReset.execute();

//
// Enable utility block 1 for serial control
//
utiSeqModeOn.pogoBlock(1).mode(TM::SEQ_POGO_MODE_RW );
utiSeqModeOn.execute();

//
// Perform the functional test
//
FUNCTIONAL_TEST();

//
// Disable the sequencer‑controlled mode of all utility blocks
//
utiSeqModeOff.pogoBlock().mode(TM::SEQ_POGO_MODE_OFF);
utiSeqModeOff.execute();

ON_FIRST_INVOCATION_END();
```

**文档事实**：示例的 pattern 为单个 2-row block 移 16 bit；`SINP` 的 bit 0 对应 utility line 1，bit 15 对应 line 16；示例中一个 bit 用两个 vector 表示（`SCLK` 需要 0、1 才能形成一个周期）。4-row block 要移 32 bit；ganging 后按整组 block 数相乘，见 [[ganging]]。mask mode 再翻倍。

**注意（文档不一致）**：`03.09.01.05` 的 timing 示例注释写 `Frequency [MHz] # max 20 MHz`，而同一篇正文与 `03.09.01.02` 的接口规格都写控制器最高 **10 MHz**，超过会被滤波忽略。两处不一致；按接口规格应不超过 10 MHz，实机需确认。

静态访问的入口是另一套（SmarTest 7）：`FLEX_UTILITY_RELAY` 写、`GET_UTILITY_LINES_STATUS` 读，或用固件 `UTOT` / `UTIX?`；SmartRDI 还提供 `rdi.util()` 与 Routing Tools。它们适合 relay 等慢器件，不适合需要与 pattern 对齐的切换（`03.09.01.01`、`02.03.04.04`）。

SmarTest 8 EXA Scale 的典型用法不涉及这三根 pin：配置 `tester.model` 的 `GLOBAL` 段 pogo block size，用 Utility Card 的 “utility actions” 在 operating sequence 内控制；SmarTest 8 自动处理掩码（`03.09.01.05`、`03.09.01.04`）。

## 和谁有关

- **[[utility-lines]]** —— utility line 本体：电气特性、pogo block 拓扑、编号、静态/动态的总述。本页只讲 sequencer 控制的原理与分工。
- **[[ganging]]** —— 多个 block 串行级联：master/slave、连续性、位长相加。动态访问的位长必须按 gang 计算。
- **[[pattern]]** —— 动态访问的波形在这里产生；SmarTest 7 的 pattern 就是三根数字 pin 的串行帧。
- **[[sequencer]]** —— 执行 pattern、提供同步时间基准的对象。
- **[[pattern-editor]]** —— 手工构造串行帧的入口；文档提到控制很多线时可用 d2s 或 Protocol Aware。
- **[[set-utility-lines]] / [[get-utility-lines]]** —— 静态读写入口所在的 L2 API 层。
- **[[utility-purpose-editor]]** —— 把多条静态线编成一组；是静态批量控制手段，不产生 pattern 同步。
- **[[utility-line-view]]** —— 运行期查看 utility line 状态。
- **[[utility-card]]** —— EXA Scale 上提供动态能力（SmarTest 7 串行接口 / SmarTest 8 内部通路）的可选卡。
- `UTILITY_SEQ_MODE`、`UTILITY_SEQ_STATIC_MASK`、`FLEX_UTILITY_RELAY`、`UTSC`、`UTOT`、`UTIX?` —— 本 wiki 暂无独立 object 页，用反引号表示。

## 版本

- 静态 utility line 控制：**Introduced before SmarTest 6.3.2**（`02.03.04.04`）。
- sequencer-controlled utility lines：**Introduced in SmarTest 7.1.0**（`03.09.01`、`03.09.01.05`）。
- SmarTest 7.2.0：ATH/CTH/STH DUT Scale 与 LTH 引入 256 条 sequencer-controlled utility line。
- `UTILITY_SEQ_MODE`：Introduced in SmarTest 7.2.1；掩码模式 `SEQ_POGO_MASK_MODE_RD/RW` 于 **7.4.2** 加入（`02.07.04.01.265.01`）。
- `UTILITY_SEQ_STATIC_MASK`：Introduced in SmarTest 7.4.2（`02.07.04.01.266`）。
- SmarTest 8.3.4：EXA Scale 支持 sequencer-controlled utility line；SmarTest 8 走机内数据通路。
- SmarTest 7.10.1 / 8.3.5：支持 EXA Scale 第二张 Utility Card。
- SmarTest 8.4.3：支持 EXA Scale 的 LX test head。
- 本 wiki 面向 SmarTest 7.10.3；以上为文档记载，未在机台上验证。

## 出处

- `03.09_How_to_set_up_sequencer_controlled_utility_lines.htm` —— 用例总述：在支持该功能的系统上同步切换与读取 utility line。
- `03.09.01_Sequencer-controlled_utility_lines.htm` —— 种子：dynamic access 定义、同步优势、支持矩阵、Clock board/active wiring board 分工、SmarTest 8 内部通路。
- `03.09.01.01_Serial_interface_for_sequencer-controlled_utility_lines.htm` —— 串行接口四脚、静态 API 不同步且只适合慢器件、关闭动态后脚位还原、model 声明须反映硬件。
- `03.09.01.02_Specifications_for_the_serial_interface.htm` —— 串行协议时序、`FRAMn` 边沿语义、10 MHz 上限、电平。
- `03.09.01.04_Mask_mode_of_sequencer-controlled_utility_lines.htm` —— 动态/静态掩码语义、协议字长翻倍、SmarTest 8 自动掩码。
- `03.09.01.05_Setting_up_sequencer_control_of_utility_lines.htm` —— 配置顺序、model/technology 条目、Example 1 的 16-bit pattern 与 enable/disable 代码、静态访问被挡的 Note。
- `03.09.01.06_SmarTest_7_dependencies_between_static_and_dynamic_access.htm` —— 静态/动态定义、`RW` 下静态写被禁、OFF/RD/RW 交互表。
- `03.09.01.07_Utility_line_capabilities_in_relation_to_the_system_hardware.htm` —— static-only 与 dynamic 的硬件来源、wiring board 能力表。
- `02.03.04.04_Utility_line_control_software.htm` —— SmarTest 7 静态控制入口（SmartRDI、routing set、utility purpose、固件命令）。
- `02.07.04.01.265_UTILITY_SEQ_MODE.htm` —— API 总览与 per-block 设置示例。
- `02.07.04.01.265.01_UTILITY_SEQ_POGO_MODE.htm` —— 模式枚举；`OFF` 即 static mode。
- `02.07.04.01.266_UTILITY_SEQ_STATIC_MASK.htm` —— 静态掩码要求 mask mode 已开启，否则设置被忽略。
