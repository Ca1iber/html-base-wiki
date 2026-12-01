---
type: concept
title: Logical Boards（逻辑板 / 16 通道寻址单位）
tags: [concept, pogo, addressing, pin, virtual-pogo]
related:
  - "[[pin]]"
  - "[[model-file]]"
  - "[[pogocabling-section]]"
  - "[[global-section]]"
  - "[[digital-pins-editor]]"
  - "[[pin-configuration-tool]]"
  - "[[dps128-dps64-cards]]"
  - "[[dc-scale-xps256-card]]"
  - "[[pogo-block-compatibility]]"
  - "[[mapping-pin]]"
sources:
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.02_Concepts_of_logical_boards.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.02.03_IOCHANNEL_section.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.02.03.02_Channel_range_conversion.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.02.02_POGOCABLING_section.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.02.02.01_Pogocabling_entries_for_various_card_types.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.01.02_CARD_CONFIGURATION_section.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.01.01_GLOBAL_section.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01_DUT_interface_layout.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.01.04_Pogo_mapping.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.04.01.05_PS1600_hardware_overview.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.04.02.05_Pin_Scale_5000_hardware_overview.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.05.01.04_DPS128___DPS64_hardware_overview.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.04.01.07.02_PS1600_card_configuration_in_the_model_file.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.04.02.07.03.01_Pin_Scale_5000_card_configuration_in_the_model_file.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.05.03.10.01_XPS256_specific_setup_tasks.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.02_Digital_Pins_editor.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Logical Boards（逻辑板 / 16 通道寻址单位）

> logical board 不是一块物理卡，也不是一个物理 pogo block，而是软件用来寻址的
> **16 通道地址单位**。把它当成物理块，就会在 32/64 通道的 HD/VHD 卡上漏掉后半段
> 通道的地址，在 model file 里少声明 virtual pogo block，或者写出跨组、无法解析的通道范围。

## 语法 / 参数

本概念没有自己的命令；可以直接引用的是通道地址语法和虚拟 pogo block 的编号规则。

IOCHANNEL 的通道地址（逐字，`02.04.01.03.02.03`）：

```
<io_channel> ::= <board><channel>
<board> ::= [101..132, 201..232, 301..332, 401..432]
<channel> ::= [01..16]
```

> For each range the channel numbers must start with the same digit. For example:
> 10101 - 13216 / 20101 - 23216 / Not allowed: 10101 - 23216

同一个五位数通道号在 Digital Pins editor 里的解释（逐字，`02.08.04.18.03.01.02`）：

> The software uniquely identifies each channel in the system using a five-digit channel-ID.
> The syntax for the channel specification of an IO channel is aaabb where:
> aaa: The physical pogo block number (range 101 ... 132, 201 ... 232, 301 ... 332 and 401 ... 432) or a virtual pogo block number.
> bb: The channel number (range 01 ... 16).

种子页把同一件事写成三段式地址范围：

> The address range is 1 01 01 ... 8 64 16.

**虚拟 pogo block 编号 = 物理块号 + 偏移**（`02.03.03.01`、`02.05.01.04`、`02.05.04.01.07.02`）：

| 偏移 | 典型来源 | 用途 |
|---|---|---|
| +400 | 32 通道 HD 物理块 | 同一物理块第 2 个 logical board 的地址 |
| +32 | 64 通道 VHD 物理块 | 同一物理块第 3 个 logical board 的地址 |
| +432 | 64 通道 VHD 物理块 | 同一物理块第 4 个 logical board 的地址（第一个虚拟块再 +32） |

DPS128/DPS64 的 pogo cable 也用同一思路：E8023PC / E8023PD 的虚拟块偏移是 +432；
E8023PE 则把所有 DPS128 通道都定义成虚拟块，再用 `config` 把虚拟的三位块号映射到物理
MS-DPS 位置（`02.04.01.03.02.02.01`）。

## 是什么

**定义。** 种子页逐字：

> A group of 16 digital channels forms a logical board.

> Each logical board requires up to 16 unique addresses (unique address= only used once, therefore not used to address any other resource in the test system).

中文读法：一个 logical board 的判据不是「一块硬件」，而是「16 个数字通道 + 一组系统内
唯一的地址」。地址只用于本次分配，不能再被测试系统的任何其它资源占用；「up to 16」指
这一级寻址最多容纳 16 个通道，不表示每个板都必须装满。

**logical board 与物理 channel module 也不是一对一。** 文档按卡给出三种关系：

- PS1600：`Each 16-channel module represents one logical board ... This corresponds to one 16-pin pogo block of the standard pogo cable assembly (8x16 pins).`（`02.05.04.01.05`）
- PS5000：`Each physical channel module has two logical boards, with 16 channels each.`（`02.05.04.02.05`）
- DPS128/DPS64：`The DPS128/DPS64 has one channel module per logical board.`（`02.05.05.01.04`）

所以「一个模块 = 一个 logical board」只对 DPS128/DPS64 和 PS1600 的 16 通道模块成立；
PS5000 一个物理模块已经是两个 logical board。

**virtual pogo block 为什么存在。** 地址语法固定了「一个 pogo block 号最多带 `bb = 01...16`
这 16 个通道号」。但物理 pogo block 可以比 16 通道更密。DUT interface layout 逐字：

> SmarTest divides physical pogo blocks of more than 16 channels into 16 channel units called
> logical boards. The first logical board is assigned to the physical pogo block. The other
> logical boards are assigned to so-called virtual pogo blocks.

**推断**：把这段话和每块通道数合起来——32 通道的物理块 = 2 个 logical board，第一个用物理
块号，第二个必须用另一个块号；64 通道 = 4 个 logical board，需要物理块号再加三个虚拟块号。
偏移就是文档给出的 +400 / +32 / +432：

> For physical pogo blocks covering four logical boards, two more virtual pogo blocks are reserved
> using an offset of 32 to the position of the physical block and an offset of 432 to the position
> of the physical block respectively an offset of 32 to the position of the first virtual block.
> （`02.03.03.01`）

> An offset of 400, 32, or 432 is to be added for additional channels of HD and VHD blocks.
> （`02.05.01.04`）

虚拟块只是软件地址，不是 DUT interface 上多出来的物理位置：

> virtual pogo block, not physically used in the DUT interface, but required by the software to address the channels.

**配置上的连锁反应。** 只要物理块被声明，与它配套的虚拟块也必须出现在所有按块号描述通道
的地方。PS1600 的 model-file 文档逐字：

> For type HD4x32, you must enter the same physical and virtual pogo blocks also in the IOCHANNEL
> section of the model file ...

XPS256 的文档把数量关系说得更直接：

> Note that in the tester.model file you have to define twice as many pogo blocks as the pogo cable
> assembly has pogo blocks: All physically available pogo blocks and the same number of virtual
> pogoblocks that cover the additional channels B1 … B16.

IOCHANNEL 自己还规定：`Any installed channel card which is not specified in the IOCHANNEL section,
is activated with its minimum capabilities only.`（`02.04.01.03.02.03`）**推断**：漏写虚拟块对应的
通道范围，不只是「少几条配置」，而是这些通道按最低能力激活。

**错在哪**：

1. **按物理块数算通道容量。** 4 个 32 通道的 HD 物理块共有 128 个通道，但只有 4 个物理块号，
   只能直接寻址 64 个通道；剩下 64 个必须落在 4 个 +400 的虚拟块上。少算虚拟块，就会把
   「128 pin」的 cable 配成一半容量。
2. **只写物理块、不写虚拟块。** 卡的后半段通道没有地址；model file 的 `pogoblocks` 与
   IOCHANNEL 的通道范围必须成对出现。
3. **复用地址。** 文档要求地址 `only used once`；把同一个块号同时分给两个资源，或把虚拟块号
   写成某个已用的物理块号，都违背这一点。
4. **写跨首位的通道范围。** `10101 - 23216` 被文档明确列为不允许；必须拆成
   `10101 - 13216` 与 `20101 - 23216`（`02.04.01.03.02.03`、`02.04.01.03.02.03.02`）。
5. **把虚拟块当成物理位置。** 它不在 DUT interface 上；按它去找针、算板级走线都会错位。
   DPS 的 E8023PE 更极端：文档写 `All DPS128 channels are to be defined by virtual pogo blocks.`，
   物理 MS-DPS 位置由 `config` 映射，而不是直接写块号（`02.04.01.03.02.02.01`）。

**上游原文的两处矛盾（照录，不代为改写）**：

- 种子页的例子 `4 31 01 ... 4 63 16`（physical）与 `5 32 01 ... 5 64 16`（virtual）跨了多个
  两位块号，和同页「每个 logical board 至多 16 个地址」的粒度对不上；该页也没有解释三段式
  与 `aaabb` 的对应关系。实际配置应以 model file 的块号列表和 `aaabb` 语法为准（**推断**）。
- 种子页的 VHD 条目写 `Very-high-density pogo (HD) blocks with 32 channels per physical pogo
  block (PS1600, PS5000): Four pogo blocks are needed where one is physical and three are virtual.`
  其中「32 通道」与「四个 pogo block」互相矛盾，且把 VHD 误写成 `(HD)`。按 PS1600/PS5000 的
  model-file 文档，VHD 的一个物理块覆盖四个 logical board（64 通道）；32 通道是 XPS256 的 VHD
  块（见 [[pogo-block-compatibility]] 的每块通道数表）。**因此不能拿种子这一条的「32 通道」
  去推算 PS1600/PS5000 的 VHD 地址数。**

## 典型用法

下列片段来自文档，用于看清「物理块 + 虚拟块」的成对写法；不是操作步骤。

**PS1600，HD4x32（128 通道 = 8 个 logical board 地址）**（`02.05.04.01.07.02`）：

```
POGOCABLING
101: pogoblocks = "101, 102, 103, 104, 501, 502, 503, 504", type=HD4x32

IOCHANNEL
10101-10416:HW = PS1600, speed = ...
50101-50416:HW = PS1600, speed = ...
```

四个物理块 `101...104` 承载 A1…A16；同一个物理块的另一半 B1…B16 走 +400 的虚拟块
`501...504`。四个物理块共 128 pin，所以需要 4 + 4 = 8 个块地址。

**PS1600，VHD1x128（每个物理块 4 个 logical board）**（同一文档）：

```
POGOCABLING
101: pogoblocks = "101, 501, 133, 533, 102, 502, 134, 534", type=VHD1x128
```

`101 / 501 / 133 / 533` 是同一个物理块的四个地址：+0、+400、+32、+432。IOCHANNEL 也要
写四段对应的 `10101-...`、`50101-...`、`13301-...`、`53301-...` 范围。

**DPS128，E8023PC（虚拟块偏移 +432）**（`02.04.01.03.02.02.01`）：

```
112: pogoblocks = "225, 657, 425, 857, 229, 661, 429, 861",
     type=REDIRECT, subtype=E8023PC,
     config="225=225,657; 425=425,857; 229=229,661; 429=429,861"
```

四对地址中，`657 = 225 + 432`、`857 = 425 + 432`，依此类推。文档还写明软件会检查
`eight addresses are entered`、偏移为 432，并核对 `config` 映射。

**计数法（推断，不是文档规则）**：卡的通道总数 ÷ 16 = 该卡需要的 pogo block 地址数；
cable 的物理块数之外，其余地址由 +400/+32/+432 的虚拟块补齐。用它核对 `pogoblocks` 的
条目数（含虚拟块），而不是只数物理块。

Digital Pins editor 填 tester channel 时再落到单通道：`10301` 表示 pogo block `103` 的
通道 `01`（`02.08.04.18.03.01.02`）。

## 和谁有关

- **[[pin]]** —— pin 阶段要给 pin 填五位数 tester channel；logical board 决定了该号码中
  `aaa` 与 `bb` 的合法范围，以及哪些通道必须借用虚拟块号。
- **[[model-file]]** —— `POGOCABLING` / `CARD_CONFIGURATION` 声明卡槽到 pogo block 的映射；
  虚拟块要在这里出现。
- **[[pogocabling-section]]** —— `type = SD | HD4x32 | VHD1x128 ...` 决定一个物理块有多少通道，
  也就是要切成几个 logical board。
- **[[global-section]]** —— `testhead` / `dut_interface` 决定哪几组 pogo block 存在（DUT interface
  layout 写明 Groups 4、5、6、7 只在 large / DUT Scale interface 上可用，`02.04.01.03.01.01`
  定义 `testhead` / `dut_interface`）；**推断**：地址范围并非所有机台都全开。
- **[[digital-pins-editor]]** —— 五位数通道 ID `aaabb` 的 `aaa` 取物理或虚拟块号，`bb` 只能
  是 `01...16`。
- **[[pin-configuration-tool]]** —— DUT 信号到 pogo pin 的分配在这里配置（`02.05.01.04`）。
- **[[pogo-block-compatibility]]** —— 板级物理侧：同一密度名称在不同卡上的每块通道数不同
  （PS1600 VHD 64、XPS256 VHD 32），这直接决定一个物理块要几个 logical board 地址。
- **[[dps128-dps64-cards]] / [[dc-scale-xps256-card]]** —— 本文用到的 DPS 与 XPS256 例子。
- **[[mapping-pin]]** —— pin 阶段的 GUI / 文件 / L1 命令映射。

## 版本

- 种子页 `Functional changes`：`Introduced in SmarTest 7.10.0`。
- 但 `02.03.03.01`（含 `Virtual pogo blocks` 一节）写 `Introduced before SmarTest 6.3.2`；
  PS1600 的 model-file 配置页写 `Introduced in SmarTest 7.1.0`，VHD pogo cable 支持写
  `SmarTest 7.5.4`。**推断**：logical board / 虚拟块的做法早于 7.10.0，7.10.0 可能只是该主题页
  的改写版本；文档没有解释这个差异。
- DPS128/DPS64 支持自 SmarTest 7.2.1 起（`02.05.05.01.04`、`02.04.01.03.02.02.01`）。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.04.01.02_Concepts_of_logical_boards.htm` —— 种子页：16 通道定义、地址范围与唯一性、
  物理/虚拟 pogo block 的例子、VHD 条目、版本记录。
- `02.04.01.03.02.03_IOCHANNEL_section.htm` —— `aaabb` 的 board/channel 语法、范围首位必须
  相同、未在 IOCHANNEL 中指定的卡只按最低能力激活。
- `02.04.01.03.02.03.02_Channel_range_conversion.htm` —— 跨首位范围为何要拆分，以及转换脚本。
- `02.04.01.03.02.02_POGOCABLING_section.htm` —— SD/HD/VHD cable 类型与每块通道数、物理位置格式。
- `02.04.01.03.02.02.01_Pogocabling_entries_for_various_card_types.htm` —— DPS128/64 的虚拟块
  偏移、E8023PC/PD 的 +432、E8023PE 全虚拟块与 `config` 映射。
- `02.04.01.03.01.02_CARD_CONFIGURATION_section.htm` —— tester.model 的卡槽到 pogo blocks 配置入口。
- `02.04.01.03.01.01_GLOBAL_section.htm` —— `testhead` / `dut_interface` 的系统级定义，决定可用
  DUT interface 大小与分组。
- `02.03.03.01_DUT_interface_layout.htm` —— 虚拟块的定义、第一块用物理块其余用虚拟块、+400/+32/+432、
  DUT interface 分组。
- `02.05.01.04_Pogo_mapping.htm` —— 物理块号范围、`aaabb` 的 XXXYY 方案、虚拟块偏移。
- `02.05.04.01.05_PS1600_hardware_overview.htm` —— 16 通道模块 = 1 logical board，对应标准
  cable 的 16-pin pogo block。
- `02.05.04.02.05_Pin_Scale_5000_hardware_overview.htm` —— 一个物理 channel module = 2 个 logical board。
- `02.05.05.01.04_DPS128___DPS64_hardware_overview.htm` —— DPS128/DPS64 一个 channel module
  对应一个 logical board。
- `02.05.04.01.07.02_PS1600_card_configuration_in_the_model_file.htm` —— HD4x32 / VHD1x128 的
  `pogoblocks` 与 IOCHANNEL 成对示例。
- `02.05.04.02.07.03.01_Pin_Scale_5000_card_configuration_in_the_model_file.htm` —— VHD4x64
  一个物理块覆盖四个 logical board、三段偏移。
- `02.05.05.03.10.01_XPS256_specific_setup_tasks.htm` —— XPS256 VHD 块 32 通道、A/B 两组、
  物理块与虚拟块成倍声明。
- `02.08.04.18.03.01.02_Digital_Pins_editor.htm` —— 五位数通道 ID 的正式解释与 `10301` 示例。
