---
type: concept
title: Utility Lines（辅助控制线）
tags: [concept, utility, dut-board, relay, eeprom, sequencer]
related:
  - "[[utility-line-assignments]]"
  - "[[utility-line-view]]"
  - "[[utility-purpose-editor]]"
  - "[[get-utility-lines]]"
  - "[[set-utility-lines]]"
  - "[[utility-power-supplies]]"
  - "[[utility-card]]"
  - "[[pogo-pad-and-via-design]]"
  - "[[pin]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04_Utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.01_Utility_line_assignments.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.02_Utility_line_characteristics.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.02.01_Utility_lines__V93000_EXA_Scale_systems.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.02.02_Utility_lines__V93000_systems.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.03_Utility_line_interface_circuitry.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.03.01_Relay_drivers.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.03.02_Reducing_noise_on_utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.04_Utility_line_control_software.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.05_Sequencer-controlled_utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.06_Utility_lines_and_DUT_board_EEPROMs.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.07_Utility_line_compatibility__configuration__and_capability.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.07.01_Designing_compatible_utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04.07.02_Configuration_of_4-row_or_2-row_utility_pogo_blocks.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01_Sequencer-controlled_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.01_Serial_interface_for_sequencer-controlled_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.03_Ganging_utility_blocks.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.04_Mask_mode_of_sequencer-controlled_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.05_Setting_up_sequencer_control_of_utility_lines.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.06_SmarTest_7_dependencies_between_static_and_dynamic_access.htm
  - 03_Use_cases_and_application_papers/03.09_How_to_set_up_sequencer_controlled_utility_lines/03.09.01.07_Utility_line_capabilities_in_relation_to_the_system_hardware.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Utility Lines（辅助控制线）

> utility line 不是 digital pin，也不受 connect/disconnect 管理；它是一条「开集/开漏
> 只拉低」的板级控制通道。把它当普通 TTL push-pull 输出、或以为静态写随时可用，
> 都会让 DUT 板上的继电器、EEPROM 读到错误状态。

## 语法 / 参数

utility line 的“能力”在 model 文件与 `.technology` 文件中声明，两处必须与实装硬件一致
（`03.09.01.01`、`03.09.01.05`）：

| 声明位置 | 条目 | 含义 |
|---|---|---|
| SmarTest 7 model 文件 / SmarTest 8 `tester.model` 的 `GLOBAL` 段 | `utility_lines = 128, type = sequencer_controlled, pogo_size = 16` | `utility_lines` 为总条数，`pogo_size` 为每个 pogo block 的条数；`type` 为 `static` 或 `sequencer_controlled`。 |
| `.technology` 文件 | `utility_lines_per_pogo_block: 16` | 每个 utility pogo block 的条数；4-row block 时加倍。 |

`03.09.01.05` 举出的常用组合是 `64/16`、`128/16`、`256/32`，并明确：

> Combinations such as 128/32 or 256/16 are invalid.

SmarTest 7 动态访问还涉及 API `UTILITY_SEQ_MODE`、`UTILITY_SEQ_STATIC_MASK`；
它们决定静态/动态模式与掩码，见 [[set-utility-lines]] 与 [[get-utility-lines]] 所在层。

## 是什么

### 1. 定位：DUT 板上的“旁路”控制线，不属于 connect/disconnect 域

**文档事实**：

> Using utility lines allows you to control or read the states of external devices such as relays, EEPROMS and indicators on your DUT board. Utility lines can be controlled statically (workstation‑controlled) or dynamically (sequencer‑controlled).

> Utility lines are not affected by standard connect/disconnect sequences.

它们由 V93000 Pin Scale / Smart Scale 的 internal wiring board，或 EXA Scale 的 internal
utility resources / 可选 Utility Card 提供，经 utility pogo block `UTIL 1 … UTIL 8` 引到
DUT interface。所有 utility line 都同时具备读、写能力。

**为什么这条重要**：DUT 板上的继电器可能在测试程序未连接 DUT 时仍需保持状态；若把它
当成“普通 pin”，就会错误地期待 connect/disconnect 或 pin state 会复位它。文档明确给出
的例外只有这一条，文档未说明其他复位语义。

### 2. 静态访问与动态访问是两条互斥的路径

**文档事实**（`03.09.01.06`）：

> Static access to utility lines is defined as parallel read/write using test method APIs or firmware commands. Dynamic access to utility lines is defined as serial read/write using the serial interface of utility pogo blocks which has to be set up and stimulated by a user‑defined pattern. Dynamic access must be enabled using test method APIs or firmware commands.

静态访问是“并行”写：由工作站经 API / 固件命令直接改线状态，不同步于 pattern。
动态访问是“串行”写：pattern sequencer 通过 utility pogo block 的串行接口
（`SINP` / `FRAMn` / `SCLK`，可选 `SOUT` 回读）逐位送出控制字，因此能与 pattern
同步。EXA Scale + SmarTest 8 + Utility Card 改走内部数据通路，不占数字 pin。

动态访问不是“打开就能用”，必须先被使能；而一旦使能，静态访问会被挡住：

> Static utility line access is blocked while sequencer control of utility lines is active.

`03.09.01.06` 的表进一步给出 SmarTest 7 的组合：pogo block 配成 `RW` 时，
`FLEX_UTILITY_RELAY`（静态写）被禁用，必须先关闭动态访问。**典型错法**：测试程序里已经
用 `UTILITY_SEQ_MODE` 打开动态模式，后面又用静态 API 写同一 block——写入不生效，且不会
表现为语法错误。

掩码是动态模式内部的另一层“是否真的改线”：

**文档事实**（`03.09.01.04`）：

> Both the dynamic mask bit of the serial protocol and the static mask bit must be set to 1 to unmask the belonging utility line.

动态掩码随串行协议每个 line 附带一位（协议字长翻倍），静态掩码由
`UTILITY_SEQ_STATIC_MASK` 写入硬件且默认全 1。SmarTest 8 默认自动做掩码处理；
SmarTest 7 需要显式设置。**错法**：只看控制字 bit，不看掩码，线状态“写了没变”。

### 3. 可用条数由“test head + DUT interface + wiring board”共同决定，软件必须照实声明

**文档事实**：能力取决于 test head 类型、DUT interface 和 wiring board 的类型/版本
（`03.09.01.07`）。同一 test head 换 wiring board，可能从 static-only 变成
static+dynamic，条数也从 64 变 128/256。例：CTH 的 `E8014-66405` 为 static only 64 条，
`E8014-66415`（序列号 ≥1000）可到 128/256 且支持动态。

**文档事实**：4-row block 才能提供 256 条 utility line 与 external utility power；
使用 256 条还要求 SmarTest 7.2 以上、DUT board 第 3/4 行有 4-row pad，并把 DSC/POG4R
接到 UGND。缺少任一项，多出的线不会被识别。

**文档事实**（`03.09.01.01`）：

> The utility_lines entry in the GLOBAL section of the SmarTest 7 model file or in the GLOBAL section of the SmarTest 8 / 7.10 tester.model file must always reflect the capabilities of the hardware currently installed in the test system.

> This is independent of whether you are using the utility lines in the sequencer controlled mode or the static mode.

也就是说：即使测试程序只用静态访问，只要硬件支持动态，声明也必须是
`sequencer_controlled`。声明与实装不符的后果文档写得很具体（`02.03.04.07.02`）：
2-row block 配 32-line 声明、或 4-row block 配 16-line 声明，轻则 warning，
重则 “SW does not start”。

**文档事实中的一处不一致（存疑）**：`03.09.01.05` 写 model 文件缺省为 128 条 / 每块 16 条；
`02.03.04.07.02` 的 Note 却写 “Default value (no entry) for utility lines in the model
file or the .technology file of SmarTest 7 is 16 utility lines.” 两条对缺省总条数的说法不同。
本页不替你选一个，实际机台应以 `edc_codes_pon` 读到的硬件能力为准再显式声明。

### 4. 电气本质：开集/开漏只拉低，高电平靠 pull-up

**文档事实**：

> The utility line driver (for the write operation) is a Darlington pair open collector circuit.

> At low collector currents (< 10 mA) the utility line driver typically has a low level of ~0.7 V. At higher collector currents it has a level of up to 1.0 V. Consider this when using the utility lines to write to a device.

V93000 Pin Scale / Smart Scale：open collector，每线最大 60 mA；EXA Scale：open drain，
每线最大 100 mA，并有 130 ±15 mA、250 µs 的切断保护。输出“开”时不是由驱动器推高，
而是靠内部 pull-up（EXA 为 10 kΩ 到 3.3 V；Pin/Smart Scale 依 test head 与 wiring board
不同，可为 3.3 V 或 5 V）。因此：

- **错法一**：把它当推挽输出直接驱动高阻输入。文档要求高输入阻抗器件外加强 pull-up，
  建议数百欧量级（`02.03.04.02`、`02.03.04.03`）。
- **错法二**：忽略拉低时的 ~0.7–1.0 V 剩余电压；对需要真正 0 V 的器件，这个电平可能
  落在其输入阈值之内。
- **错法三**：以为关掉 utility power 就能让线变 0。文档明确内部 pull-up 的供电独立于
  utility power 且不可关闭：

  > The internal power supplies, to which the internal pull‑up resistors of utility lines are connected, are independent of the utility power supplies and cannot be switched off. Therefore, the current through the internal pull‑up resistor of deactivated utility lines and the connected circuitry on the DUT board can push up the output voltage of a switched‑off utility power supply to an undefined value.

**文档事实**：utility block 的 `UGND` 可以接 DUT 板的 `DGND`，但两地之间可能需要
galvanic separation，以免 ground loop 影响 level 精度并把噪声带入测量；使用串行接口时
尤其要考虑。**建议（文档）**：噪声敏感模拟电路加 100 nF 电容，必要时加 LC 滤波，并让
电感饱和/发热电流大于最大负载电流；继电器线圈加续流二极管。

### 5. 编号与 pogo block 拓扑：01 起算、2/4-row 不可混用、4-row 行序特殊

**文档事实**：

> SmarTest 7.2 and higher reference utility lines as 01 to 16 or as 01 to 32, depending on the pogo block type you select. This is in contrast to the hardware notation (00 to 15 or 00 to 31).

即软件线号比硬件 `URW##` 大 1。**错法**：按硬件 00 为基础写偏移，整块线错一位。
（[[utility-line-view]] 也记录了同样的一位移。）

**文档事实**：16-line 2-row block 共 34 pogo pin；32-line 4-row block 共 68 pin。
小 DUT interface 固定 4 个 block / 64 条；DUT Scale / 大 DUT interface 可用 2-row（8 block /
128 条）或 4-row（8 block / 256 条）。**2-row 与 4-row 不得混用**：

> Mixing 2-row and 4-row utility pogo blocks on a DUT interface is not supported.

**文档事实（CAUTION，后果最重的一条）**：4-row utility block 的行序是 **c-a-b-d**，
不是其他 4-row pogo block 的 a-b-c-d：

> Violating this rule results in unusable DUT boards.

**文档事实**：ganging（菊花链）时，被串联的 block 必须连续，最多 8 块，编号最小者为
master，只有 master 的接口 pin 接数字 pin，slave 的接口 pin 悬空；数据传完后所有线
并行翻转，传输过程中不翻转。

### 6. 有两条线被系统保留

**文档事实**（`02.03.04.06`）：DUT board EEPROM 挂在 I2C 上，用 utility block 1 的
`URW14`（SCL）和 `URW15`（SDA）寻址：

> Utility pins URW14 and URW15 on utility block 1 are not to be used for a purpose other than EEPROM access otherwise the readout from the DUT Interface EEPROM may become corrupted.

**错法**：把 block 1 的 15/16 号线分配给用户继电器，之后读 DUT board ID 得到乱码。
另外 LTH 大 DUT interface 的 utility block 2/4/6/8 的 **B9 pin 必须悬空**，否则
slave wiring board EEPROM 会被读错。

## 典型用法

最小配置是“先声明能力，再决定访问方式”。以 128 条、2-row block 为例（`03.09.01.05`）：

```
# SmarTest 7 model file / SmarTest 8 tester.model, GLOBAL section
utility_lines = 128, type = sequencer_controlled, pogo_size = 16
```

```
# .technology file
utility_lines_per_pogo_block: 16
```

- 若实装 4-row：`utility_lines = 256, type = sequencer_controlled, pogo_size = 32`，
  `.technology` 的 `utility_lines_per_pogo_block` 改为 `32`。
- 若只用静态且硬件确实 static-only（如 CTH/STH 小 DUT interface 的旧板）：
  `type = static`，条数按实际 64。
- **建议（非文档强制）**：先按 `edc_codes_pon` 确认 wiring board 型号与 FPGA 版本，
  再写这两个条目；否则 warning / 启动失败会浪费一轮排障。

动态访问的配置骨架（SmarTest 7）是：数字 pin 接 `SINP`/`FRAMn`/`SCLK`（可选 `SOUT`
回读）→ 在 pin/level/timing 中把这几条数字 pin 当普通 pin 建好 → 用
`UTILITY_SEQ_MODE` 打开对应 block 的 `RD`/`RW` → pattern 里送出串行控制字。
操作细节在 [[pin]] 阶段与 [[utility-line-view]]，本页只强调顺序：**先声明硬件能力，
再使能动态模式，最后才发控制字**；顺序颠倒会撞上“静态被动态挡住”或 model 声明不符。

## 和谁有关

- **[[utility-line-assignments]]** —— 每个 test head/DUT interface 的 block 数、16/32 条、
  2/4-row 与线号定义；本页拓扑部分的索引。
- **[[utility-line-view]]** —— GUI 中查看读/写状态、block 与 channel 编号（含 -1 偏移）。
- **[[utility-purpose-editor]]** —— 把多条 line 与 0/1/X 控制数据编成一组，可按 site 不同；
  是静态批量控制继电器的手段。
- **[[get-utility-lines]] / [[set-utility-lines]]** —— L2 universal test method 的读写入口。
- **[[utility-power-supplies]]** —— `UP5V` / `XPP5V` 与内部 pull-up 供电是两套系统；
  external utility power 只能经 4-row block 取得。
- **[[utility-card]]**、**[[utility-pogo-block-utility-card-v93000-exa-scale-systems]]** ——
  EXA Scale 上提供动态能力的可选卡；basic configuration 只有静态线。
- **[[pogo-pad-and-via-design]]** —— utility pogo pad 的尺寸/孔径设计。
- **[[pin]]** —— utility line 名称与 utility purpose 必须在 pin configuration 中定义，
  否则 routing set 无法引用它们。

## 版本

文档 `Functional changes` 汇总：

- utility lines 本体：**Introduced before SmarTest 6.3.2**。
- **SmarTest 7.1.0**：引入 sequencer-controlled utility lines；同一版本移除 Standard Test Functions。
- **SmarTest 7.2.0**：ATH/CTH/STH DUT Scale 与 LTH 上引入 256 条 sequencer-controlled
  utility lines；引入 external utility power；4-row block 配置。
- **SmarTest 7.4.2**：新增 mask mode，由 `UTILITY_SEQ_STATIC_MASK` 控制。
- **SmarTest 7.10.0 / 8.3.4**：EXA Scale 的 utility line 特性；sequencer control 支持 EXA Scale。
- **SmarTest 7.10.1 / 8.3.5**：支持 EXA Scale 的第二块 Utility Card。
- **SmarTest 8.4.3**：支持 EXA Scale 的 LX test head。
- 本 wiki 面向 SmarTest 7.10.3；以上为文档记载，未在机台上验证。

## 出处

- `02.03.04_Utility_lines.htm` —— 定义、static/dynamic 总述、不受 connect/disconnect 影响、UGND 注意事项。
- `02.03.04.01_Utility_line_assignments.htm` —— 16/32 条 block、2/4-row、编号偏移、c-a-b-d 行序、混用限制。
- `02.03.04.02_Utility_line_characteristics.htm` —— pull-up 依 test head/wiring board 的表格、+5 V 附加 pull-up、内部供电不可关。
- `02.03.04.02.01_Utility_lines__V93000_EXA_Scale_systems.htm` —— EXA 条数/开漏/100 mA/10 kΩ/阈值。
- `02.03.04.02.02_Utility_lines__V93000_systems.htm` —— Pin/Smart Scale 的 60 mA、开集、TTL 输入。
- `02.03.04.03_Utility_line_interface_circuitry.htm` —— Darlington 开集与 ~0.7–1.0 V 低电平。
- `02.03.04.03.01_Relay_drivers.htm` —— 一条线驱动 8 路继电器、级联。
- `02.03.04.03.02_Reducing_noise_on_utility_lines.htm` —— 100 nF/LC 滤波、续流二极管。
- `02.03.04.04_Utility_line_control_software.htm` —— SmartRDI、routing set、utility purpose、固件命令。
- `02.03.04.05_Sequencer-controlled_utility_lines.htm` —— 串行接口、支持矩阵、SmarTest 7/8 差异。
- `02.03.04.06_Utility_lines_and_DUT_board_EEPROMs.htm` —— URW14/15 保留、I2C 地址、B9 悬空。
- `02.03.04.07_Utility_line_compatibility__configuration__and_capability.htm` —— 兼容性、配置、能力三主题索引。
- `02.03.04.07.01_Designing_compatible_utility_lines.htm` —— 内部 utility 电源分配、每 block 800 mA/1 A、设计规则。
- `02.03.04.07.02_Configuration_of_4-row_or_2-row_utility_pogo_blocks.htm` —— 256 条前提、model/technology 错误组合表、缺省值 Note。
- `03.09.01_Sequencer-controlled_utility_lines.htm` —— 动态访问定义、串行接口与 test head 支持表。
- `03.09.01.01_Serial_interface_for_sequencer-controlled_utility_lines.htm` —— 接口 pin、model 声明必须反映硬件、pass-through mode。
- `03.09.01.03_Ganging_utility_blocks.htm` —— ganging 规则、master/slave、并行翻转。
- `03.09.01.04_Mask_mode_of_sequencer-controlled_utility_lines.htm` —— 动态/静态掩码语义、SmarTest 7 示例。
- `03.09.01.05_Setting_up_sequencer_control_of_utility_lines.htm` —— 配置流程、合法 `utility_lines/pogo_size` 组合、默认值。
- `03.09.01.06_SmarTest_7_dependencies_between_static_and_dynamic_access.htm` —— 静态/动态定义、RW 模式下静态写被禁。
- `03.09.01.07_Utility_line_capabilities_in_relation_to_the_system_hardware.htm` —— wiring board 型号/序列号与 64/128/256、static/dynamic 对照表。
