---
type: concept
title: DUT Interface Layout（DUT 接口布局 / pogo block 坐标）
tags: [concept, pogo, dut-interface, model-file, test-head, dps, util]
related:
  - "[[logical-boards]]"
  - "[[pogocabling-section]]"
  - "[[global-section]]"
  - "[[model-file]]"
  - "[[pogo-block-compatibility]]"
  - "[[pogo-pad-and-via-design]]"
  - "[[utility-pogo-block-utility-card-v93000-exa-scale-systems]]"
  - "[[utility-card]]"
  - "[[dps128-dps64-cards]]"
  - "[[mapping-pin]]"
  - "[[pin]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01_DUT_interface_layout.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01.01_DUT_interface_layout_-_A-Test_Head.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01.02_DUT_interface_layout_-_Compact_Test_Head.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01.03_DUT_interface_layout_-_Small_Test_Head.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01.04_DUT_interface_layout_-_Large_Test_Head.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01.05_DUT_interface_layout_-_A-Test_Head_with_DUT_Scale_interface.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01.06_DUT_interface_layout_-_Compact_Test_Head_with_DUT_Scale_interface.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01.07_DUT_interface_layout_-_Small_Test_Head_with_DUT_Scale_interface.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.02.02_POGOCABLING_section.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.01.03.01.01_GLOBAL_section.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# DUT Interface Layout（DUT 接口布局 / pogo block 坐标）

> pogo block 编号描述的是 DUT interface 上的**物理位置**，不是卡槽号。把卡槽号当块号、
> 把某代机台的 DPS/UTIL 特殊编号套到别的机台、或在只有 4 个 group 的接口上引用
> Group 4–7，model file 就会把卡映射到不存在的 pogo block。

## 语法 / 参数

本概念本身没有命令；用到它的是 model file 的卡槽到 pogo block 映射。POGOCABLING 的左侧是卡槽，右侧才是本页定义的块号：

```
<physical_location>: pogoblocks = "<pogoblock_list>", type = SD | HD1x256 | HD2x32 | HD4x32 | VHD1x128 | VHD4x32 | REDIRECT, subtype
```

> Specifies the physical channel card position within the test head and the respective control segment. ... The format of the number is CSS: C represents the control segment (1 to 4). SS represents the control segment slot number (01 to 18).

> The total pogo block range is N MM, with N=1 to 8, MM=01 to 64.

块号空间（`List of all pogo blocks` 与 `Virtual pogo blocks` 表的摘要；完整的二维位置表在源页和 7 个 test head 子页）：

| 块 | 编号 / 位置 | 说明 |
|---|---|---|
| S1 pogo blocks | Group 1–4：101–132；Group 5–8：201–232 | 每组 8 个连续号 |
| S2 pogo blocks | Group 1–4：301–332；Group 5–8：401–432 | 与 S1 相邻；S2 = S1 + 200 |
| DPS 1 … 8 | 按名字定位；EXA Scale 备用号 265–272 | 备用号仅 EXA Scale |
| UTIL 1 … 8 | 按名字定位；EXA Scale 备用号 165–172 | 备用号仅 EXA Scale |
| MUX cards（中央区） | 左框 Block A 881,883,…,895、Block B 882,884,…,896；右框 Block A 865,867,…,879、Block B 866,868,…,880 | MUX 块编号另见 MUX cards pogo block numbering |
| Wave Scale RFIM | 901–906（左框）、909–914（右框） | SmarTest 8 only |
| Wave Scale Millimeter | 4128…7426（DUT Scale resources）、9901…9912（RFIM-6/18 ports）、190901…890208（RMM RF ports） | SmarTest 8 only |
| virtual pogo blocks | 物理块 +400；VHD 另加 +32 与 +432；WSMM virtual 4528…7826 | 不是 DUT interface 上的物理位置，见 [[logical-boards]] |

**文档事实**：S1、S2 的组范围出自 `List of all pogo blocks` 表；虚拟块偏移出自同页 `Virtual pogo blocks`。**推断**：S2 的 +200 是物理相邻关系（如 101 与 301），和虚拟块 +400/+32/+432 的软件寻址偏移不是同一回事。

## 是什么

**layout 是一套物理坐标，不是卡清单。** test head 由不同组合的卡组成，卡与 utility 等基础设施资源通过 head 内布线接到 DUT interface 的 pogo pin block：

> The V93000 test head can be configured with different combinations of different types of cards to meet specific test requirements. Cabling within the test head connects the cards and the infrastructure resources like utility lines and utility power supplies to one or more pogo pin blocks of the DUT interface.

**卡槽到 pogo block 的对应关系写在 model file，块号就是这套 layout 里的位置号**：

> The POGOCABLING section of the model file (SmarTest 7) and the CARD_CONFIGURATION section of the tester.model file (SmarTest 8) map the physical card cage location of a card with the corresponding pogo block position of the DUT interface.

所以 `pogoblocks` 里必须填本页的块号，而 `<physical_location>` 是 CSS 卡槽地址；两者是不同的编号空间。**错在**：把卡槽号复制进 `pogoblocks`，卡会接到另一个物理位置；反之把 pogo block 号当卡槽也找不到卡。

**分组与可用范围。** 文档逐字：

> The pogo blocks are organized in eight groups, each providing 16 + 2 pogo blocks:
> Groups 1, 2, 3, and 8 are available on all DUT interfaces.
> Groups 4, 5, 6, and 7 are available on the large DUT interface and on the DUT Scale interface.

**推断**：每组 16 个编号块是 8 个 S1 + 8 个 S2；额外的 2 个对应 DPS 与 UTIL 位置。`GLOBAL` 的 `dut_interface = SOC_8GROUP | SOC_4GROUP` 与 `testhead` 大小对应：`TH_8CC` 用 `SOC_8GROUP`，更小的 head 用 `SOC_4GROUP`（`02.04.01.03.01.01`）。**错在**：在 compact / small / A-Test head 这类 4-group 接口上引用 Group 4–7 的块号，该位置在物理接口上不存在。

**S1 / S2 的编号规则。** 逐字：

> Adjacent pogo blocks are sometimes referred as S1 and S2 pogo block. The number of the S2 pogo block is the number of the S1 block plus an offset of 200.

**DPS 位置的含义随机台世代变化，这是最容易配错的地方。** 同一个 `DPS 1 … 8` 位置在不同系统上承载不同资源：

> V93000 Pin Scale and Smart Scale systems (SmarTest 7): These pogo blocks are reserved for Pogo pin assignment - DPS-slot device power supplies and the Internal Utility Power Supply (SE-UDPS).

> V93000 Smart Scale systems (SmarTest 8): These pogo block positions are reserved for future use. The MS-DPS style pogo blocks of DPS128/64 and the pogo block of the Internal Utility Power Supply (SE-UDPS) may also be installed at these positions.

> V93000 EXA Scale systems (SmarTest 7.10 and higher and SmarTest 8): These pogo block positions are reserved for utility pogo blocks of the second optional Utility Card. The alternate pogo block numbers 265 … 272 must be used to define these utility blocks in the DUT board description file.

另外，`Internal Utility Power Option` 的 pogo block 在只装一块可选 Utility Card 时可以放在 DPS 1 位置。**错在**：按当前系统的 DPS 含义去推断另一代系统；例如在 EXA Scale 上仍用 `DPS n` 名字定义第二块 Utility Card 的 utility block，而文档要求必须用 265–272 的备用号。

**备用号并非按序号一一对应。** 文档逐字：

> The pogo block number in round brackets (…) are alternate pogo block designations of the DPS 1 … 8 and UTIL 1 … 8 pogo blocks that apply only to the V93000 EXA Scale systems.

> Note: The sequence of block 265 ... 272 and DPS 1 … DPS 8 differs. For the correct assignment from block 265 ... 272 to DPS 1 … DPS 8, refer to the Pogo_block_locations_table above.

**错在**：用 `265 + (n-1)` 之类算术推算 DPS n，而不查位置表；文档明确说顺序不同。备用号也只适用于 EXA Scale。

**UTIL 位置的性质。** 逐字：

> These are the utility pogo blocks that provide connections to the Utility lines, the Utility power supplies, and some other resources of the V93000 infrastructure.

**中央区与扩展另有编号。** `List of all pogo blocks` 还覆盖中央区的 MUX cards、Wave Scale RFIM-6/18 接口模块，以及 SmarTest 8 的 Wave Scale Millimeter 资源与 RF 端口；它们不是 S1/S2 编号的延续，不能套用 101–432 的规则。

**虚拟块是软件地址，不是物理位置。** 逐字：

> SmarTest divides physical pogo blocks of more than 16 channels into 16 channel units called logical boards. The first logical board is assigned to the physical pogo block. The other logical boards are assigned to so-called virtual pogo blocks.

虚拟块的 +400 / +32 / +432 偏移与 16 通道寻址规则见 [[logical-boards]]。**错在**：按虚拟块号去 DUT interface 上找针或画走线；它只是寻址用。

**每种 test head 有自己的 layout。** 源页下分 A-Test Head、Compact、Small、Large，以及带 DUT Scale interface 的 A-Test / Compact / Small 版本；子页说明这些图给出 control segment slot number 到实际 channel board number 的映射，且为 “view from service side”。**错在**：拿一种 test head 的 layout 去配另一种 head；同号块在物理排列上可能不同。

**本页的“错在哪”汇总**：

- 把卡槽号（CSS）当 pogo block 号写进 `pogoblocks`，或反过来。
- 在 4-group 接口上引用 Group 4–7。
- 把某一代系统的 DPS 位置含义套到另一代系统。
- 在 EXA Scale 上用 `DPS n` 名字代替 265–272 定义第二块 Utility Card 的 utility block。
- 用算术推算 265–272 与 DPS 1–8 的对应，而不查位置表。
- 把虚拟块号当物理位置，或把虚拟块 +400/+32/+432 与 S2 的 +200 混为一谈。

## 典型用法

这是建模/接线前的坐标选择，没有可运行的配置片段。文档支持的读法如下（第 3、4 步为**建议**，其余为文档事实）：

1. **先确定接口的组数**：`GLOBAL` 的 `testhead` 与 `dut_interface` 决定是 `SOC_8GROUP` 还是 `SOC_4GROUP`，也就决定 Group 4–7 是否存在（`02.04.01.03.01.01`）。
2. **在该 test head 对应的 layout 子页里查目标 pogo block 的位置号**（A-Test Head / Compact / Small / Large，以及是否带 DUT Scale interface）。
3. **在 model file 里写映射**：SmarTest 7 用 `POGOCABLING`，SmarTest 8 用 `CARD_CONFIGURATION`。左侧写卡槽 CSS，右侧写查到的 pogo block 号。文档示例（`02.04.01.03.02.02`）：

   ```
   101: pogoblocks= "101,102"
   ```

   这里左侧 `101` 是控制段 1、槽 01（CSS），右侧才是 DUT interface 的 pogo block 列表；“double density digital card 的 32 通道经 2 个 16 通道 pogo block 布线”是文档对它的说明。

4. **EXA Scale 的 utility block 用备用号**：第二块可选 [[utility-card]] 的 utility pogo block 必须按 265–272（DPS 位置）或 165–172（UTIL 位置）定义，并查位置表确认顺序。具体见 [[utility-pogo-block-utility-card-v93000-exa-scale-systems]]。
5. **高密度物理块再补虚拟块号**：物理块号只给第一个 logical board，其余地址按 +400/+32/+432 生成，写法见 [[pogocabling-section]] 与 [[logical-boards]]。

## 和谁有关

- **[[logical-boards]]** —— 本页给出物理块号；logical board / virtual pogo block 给出 16 通道寻址与 +400/+32/+432 偏移。S2 的 +200 属于物理编号，不要与虚拟偏移混用。
- **[[pogocabling-section]]** —— SmarTest 7 model file 的 `POGOCABLING`，把卡槽 CSS 映射到本页的 pogo block 号。
- **[[global-section]]** —— `testhead` / `dut_interface` 决定接口大小，从而决定 Group 4–7 是否存在。
- **[[model-file]]** —— SmarTest 8 用 `CARD_CONFIGURATION` 完成同类映射。
- **[[pogo-block-compatibility]]** —— 板级 pad 密度兼容（SD/HD/VHD）；本页是块号坐标，它管同一块位置上的针距与 landing pad。
- **[[pogo-pad-and-via-design]]** —— pogo pad 与 via 的尺寸/钻孔设计。
- **[[utility-pogo-block-utility-card-v93000-exa-scale-systems]]** —— EXA Scale 第二块 Utility Card 的 utility pogo block 备用编号规则。
- **[[utility-card]]** —— DPS 位置在 EXA Scale 上为何让给第二块 Utility Card。
- **[[dps128-dps64-cards]]** —— SmarTest 8 Smart Scale 的 DPS 位置可能安装 MS-DPS 风格 pogo block 与 SE-UDPS。
- **[[mapping-pin]] / [[pin]]** —— pin 阶段用到的 pogo block 号与通道号，源头是本页的 layout。

## 版本

- 种子页 `Functional changes`：`Introduced before SmarTest 6.3.2`；`SmarTest 6.5.4: CTH with DUT Scale interface introduced`；`SmarTest 7.1.0: Support of A-Test Head (ATH)`；`SmarTest 8.3.4: Alternate UTIL and DPS pogo block numbers for V93000 EXA Scale systems added`。
- 子页：A-Test Head `Introduced in SmarTest 7.1.4`；Compact / Small / Large `Introduced before SmarTest 6.3.2`；A-Test Head with DUT Scale `Introduced in SmarTest 7.1.1`；Compact Test Head with DUT Scale `Introduced in SmarTest 7.1.1`；Small Test Head with DUT Scale `Introduced before SmarTest 6.3.2`。
- **文档不一致**：种子页说 A-Test Head 支持自 SmarTest 7.1.0 起，A-Test Head 子页写 `Introduced in SmarTest 7.1.4`；文档未解释差异。
- EXA Scale 的 DPS 位置用途注明适用 `SmarTest 7.10 and higher and SmarTest 8`；备用号 265–272 / 165–172 自 SmarTest 8.3.4 起。本 wiki 面向 SmarTest 7.10.3，本页内容按该版本及沿途文档整理，未在机台上验证。

## 出处

- `02.03.03.01_DUT_interface_layout.htm` —— 种子页：layout 总述、测试头布线、POGOCABLING/CARD_CONFIGURATION 映射、组结构、S1/S2、DPS/UTIL 各系统含义、全部 pogo block 与虚拟块编号、版本记录。
- `02.03.03.01.01_DUT_interface_layout_-_A-Test_Head.htm` —— A-Test Head 的 layout 子页；control segment slot 到 channel board 的映射（view from service side）；版本 7.1.4。
- `02.03.03.01.02_DUT_interface_layout_-_Compact_Test_Head.htm` —— Compact Test Head 的 layout 与版本。
- `02.03.03.01.03_DUT_interface_layout_-_Small_Test_Head.htm` —— Small Test Head 的 layout 与版本。
- `02.03.03.01.04_DUT_interface_layout_-_Large_Test_Head.htm` —— Large Test Head 的 layout 与版本。
- `02.03.03.01.05_DUT_interface_layout_-_A-Test_Head_with_DUT_Scale_interface.htm` —— 带 DUT Scale interface 的 A-Test Head layout；版本 7.1.1。
- `02.03.03.01.06_DUT_interface_layout_-_Compact_Test_Head_with_DUT_Scale_interface.htm` —— 带 DUT Scale interface 的 Compact Test Head layout 与版本。
- `02.03.03.01.07_DUT_interface_layout_-_Small_Test_Head_with_DUT_Scale_interface.htm` —— 带 DUT Scale interface 的 Small Test Head layout 与版本。
- `02.04.01.03.02.02_POGOCABLING_section.htm` —— `physical_location` 的 CSS 定义、`pogoblocks` 参数与编号范围、卡槽到 pogo block 的映射示例。
- `02.04.01.03.01.01_GLOBAL_section.htm` —— `testhead` 大小与 `dut_interface = SOC_8GROUP | SOC_4GROUP` 的对应关系。
