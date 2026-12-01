---
type: concept
title: Pogo Block Compatibility（探针块密度兼容）
tags: [concept, pogo, dut-board, landing-pad, vhd, sd, hd]
related:
  - "[[pin]]"
  - "[[pogo-pad-and-via-design]]"
  - "[[pogocabling-section]]"
  - "[[dc-scale-xps256-card]]"
  - "[[utility-pogo-block-utility-card-v93000-exa-scale-systems]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.01_Pogo_block_compatibility.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07_Pogo_pad_and_via_design.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.03.03_PS1600_pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.07_XPS256_pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.08.01.07.04_XPS256_VHD_pogo_pad_and_via_design.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.02.02_E8023PB_pogo_cable_assembly__2_VHD_pogo_blocks.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Pogo Block Compatibility（探针块密度兼容）

> 兼容不是把新针接到某个网络，而是在高密度 pogo 针会落下的位置预留一块**不连接**的
> landing pad。少留这些 pad，板子换到高密度 pogo 块时，新针会直接压在基材、走线或
> 阻焊上；留错行序，7-row VHD 板会直接不可用。

## 语法 / 参数

本概念没有 SmarTest 语法或命令；下表是文档给出的几何与通道参数，用于判断板子要按哪种密度预留 pad。

| 项目 | Standard-density (SD) | High-density (HD) | Very-high-density (VHD) |
|---|---|---|---|
| pogo pin 网格 | 100 mil（2.54 mm） | 与 SD 相同 | 相似网格；中间多 3 行，偏移 50 mil（1.27 mm），每行只有 16 个 pogo pin |
| 行结构与行序 | 4-row，`a-b-c-d` | 4-row，`a-b-c-d` | 7-row，`a-e-b-f-c-g-d` |
| PS1600 每块通道数 | 16 | 32 | 64 |
| XPS256 每块通道数 | — | 16 | 32 |

**文档事实**：SD/HD 同网格、VHD 多 3 条半间距行，出自种子页的 Note。4-row 与 7-row、`a-b-c-d` 与 `a-e-b-f-c-g-d` 的行序，出自 `02.03.06.03.03` 的 CAUTION 与 `02.03.06.02.02.02` 的 “VHD, 7-row pogo block”。PS1600/XPS256 的每块通道数分别来自各自 pogo 表的 Pogo cable assemblies 汇总。

**文档措辞差异**：`02.03.06.03.03` 的 Specific design rules 说 “The three types of pogo blocks use the same grid”，而种子页说得更精确——VHD 是 “similar grid” 加上 3 条偏移行。判断兼容位置时应以种子页的几何描述为准。

## 是什么

**这是一个板级（机械 + 接触）前提，不是软件设置。** 文档没有给出对应的 SmarTest 命令或参数；它约束的是 DUT board 上 pad 的布置。

**密度只会往上走**，所以兼容性必须在设计新板时就考虑，而不是换硬件时再补：

> The pogo pin density of pogo blocks can increase with newer versions of the pogo cables, test head cards or systems. In addition, due to the modular design of the V93000 system, many different configurations can be present. To ensure the compatibility of your DUT board with future hardware upgrades or other configurations, consider the increasing pogo pin density when designing a new DUT board.

文档对“兼容”的定义是**预留多余的 landing pad**，而不是增加信号连接：

> In this context, compatibility with newer versions of the hardware or other configurations means that extra landing pads are provided for the pins of higher density pogo blocks.

这些 pad 的作用是纯机械承托——让更高密度块的针不直接碰到板面材料：

> These extra, unconnected landing pads ensure, that the pogo pins of pogo blocks with higher density will not directly contact the substrate, traces, the solder stop mask or other coatings of your DUT board.

**为什么必须是 unconnected**：文档只说明这些 pad 是 “extra, unconnected”；PS1600 的 pin 描述也把这类位置写成 `NC`，并要求 “Do not connect these pins on the DUT board but provide landing pads.”。把它们接到信号、电源或地，就不再是文档定义的“纯机械落点”；**推断**：此时高密度块的针会把该网络引入板子，可能形成非预期的连接。文档未覆盖接错网络后的具体电气后果。

**三种密度的几何关系**：SD 与 HD 共用 100 mil 格点，所以两种块的针位落在同一套栅格上；VHD 在原有 4 行之间插入 3 条偏移 50 mil 的行，每行只有 16 针：

> For compatibility, the standard-density (SD) pogo block and the high-density (HD) pogo block use the same pogo pin grid of 100 mils (2.54 mm). The very-high-density (VHD) pogo block uses a similar grid, but has three more rows in between that are shifted by 50 mils (1.27 mm) and provide only 16 pogo pins per row.

因此，只按 SD/HD 画的板子在 VHD 块下会有一批针找不到 pad。文档按目标密度逐级给出推荐 layout：SD 板若预期上 HD 系统，按 HD 的推荐 layout 预留；HD 板若预期上 VHD 系统，按 VHD 的推荐 layout 预留。若新板可能接触 VHD，文档强烈建议直接用 VHD layout，即使当前只配置低密度块：

> If you expect your new DUT board to be installed on systems with very-high-density (VHD) pogo blocks, we strongly recommend using this layout, even if currently only lower density pogo blocks are configured.

**兼容是有方向的，两个方向的后果不同。**

1. **高密度块装到低密度设计的板上**：只有预留了额外 pad 才允许。PS1600 对 HD 和 VHD 分别写明：

   > The HD pogo block can also connect to DUT boards that are designed for the SD pogo block as long as landing pads are provided for the extra pogo pins of the HD block.

   > The VHD pogo block can also connect to DUT boards that are designed for the SD pogo block or for the HD pogo block as long as landing pads are provided for the extra pogo pins of the VHD block.

   XPS256 同样：VHD 块可接 HD 设计的板，条件是 “as long as landing pads are provided for the extra pogo pins of the VHD block.”（`02.03.06.02.07`）。**错在**：没留 pad 时问题不是“少几个通道”，而是针直接压在基材/走线/阻焊上（种子页原句）。

2. **低密度块装到高密度设计的板上**：机械上可以，但只能访问通道子集——这是通道规划陷阱，不是硬件故障。PS1600 写明：

   > The SD pogo block can also connect to DUT boards that are designed for the HD pogo block or for the VHD pogo block but can access only the channels A1 … A16 on rows b and c.

   > The HD pogo block can also connect to DUT boards that are designed for the VHD block but can access only channels A1 … A16 and B1 … B16 on rows a, b, c, and d.

   XPS256 的 HD 块接 VHD 设计的板时，也只能访问 “the channels on rows a, b, c, and d”（`02.03.06.02.07`）。**错在**：如果测试程序按整块 64 通道规划，换回低密度块后实际可达通道数会减少。

**7-row VHD 的行序是独立于 pad 数量的第二个陷阱。** e/f/g 三条半间距行不是排在最后，而是插在 a/b/c/d 之间：

> The 7-row VHD block uses the row sequence a-e-b-f-c-g-d for compatibility with the 4-row STD block and HD block. This sequence is different to the row sequence a-b-c-d of the 4-row pogo blocks. Do not use the wrong row sequence a-b-c-d-... for the 7-row VHD block. Use only the correct row sequence a-e-b-f-c-g-d for the 7-row VHD block. Violating this rule results in unusable DUT boards.

**为什么密度会不断上升**：高通道数的数字卡和 DC Scale 卡用 VHD 块来减少每个 test head card 所需的 pogo block 数量：

> Digital cards and DC Scale cards with higher channel count will use the very-high-density pogo blocks to minimize the number of required pogo blocks per test head card.

**本页的“错在哪”汇总**：

- 只画当前密度的 pad → 换高密度块时新针无落点，直接接触板面材料。
- 把兼容 pad 接到网络 → 违背文档 “unconnected” 的定义（推断：引入非预期连接）。
- 7-row VHD 用 `a-b-c-d` 行序 → 文档明确说 DUT board 不可用。
- 以为低密度块在高密度板上能用全部通道 → 实际只访问文档列出的行/通道子集。

## 典型用法

这是板级设计决策，不存在可运行的 SmarTest 片段。文档支持的判断顺序如下（除标注外为**文档事实**）：

1. **先取未来可能遇到的最高密度**。种子页的推荐 layout 按“你预计板子会装到哪些系统”来选，而不是按当前机台配置选。
2. **按目标密度预留 landing pads**：SD 板要考虑 HD 系统；HD 板要考虑 VHD 系统；可能接触 VHD 时，即使当前只有低密度块，文档也强烈建议按 VHD layout 设计（种子页两个推荐 layout 表）。
3. **额外 pad 保持不连接**。PS1600 的 `NC` 行写明 “Do not connect these pins on the DUT board but provide landing pads.”；种子页把这些 pad 定义为 “extra, unconnected”。
4. **7-row VHD 用 `a-e-b-f-c-g-d` 行序**，不要用 4-row 的 `a-b-c-d`（`02.03.06.03.03` CAUTION）。
5. **记录低密度回退时的通道子集**：PS1600 SD 在 HD/VHD 板上只达 A1 … A16（rows b、c）；HD 在 VHD 板上只达 A1 … A16 与 B1 … B16（rows a–d）。测试程序按这些子集分配通道。
6. **pad/via 尺寸另算**：本页只管“哪里要 pad”。通用最小 pad 尺寸与 via 规则见 `Pogo pad and via design`（56 mil ≈ 1.4 mm 起）；XPS256 的 VHD 块因密度更高，必须按 `XPS256 VHD pogo pad and via design` 的 product-specific 规则设计。

## 和谁有关

- **[[pin]]** —— pin 配置以 DUT board 走线为输入；本页是 pin 名/通道分配之前的板级物理前提，决定某块卡实际能访问哪些通道。
- **[[pogocabling-section]]** —— model file 的 `pogoblocks` / `type`（`SD`、`HD4x32`、`VHD1x128` 等）描述实际 pogo cable 与每块通道数；板子的 pad 兼容性必须对得上这里的 pogo 类型。
- **[[dc-scale-xps256-card]]** —— XPS256 用 HD（16 ch/块）或 VHD（32 ch/块）pogo cable；VHD 还要求 product-specific pad/via 设计（`02.03.08.01.07.04`）。
- **[[utility-pogo-block-utility-card-v93000-exa-scale-systems]]** —— utility pogo block 也有 2-row/4-row 与行序兼容问题，但那是另一套规则（4-row utility 用 `c-a-b-d`），不要和本页数字 pogo 的 SD/HD/VHD 行序混淆。
- **`Pogo pad and via design` / `XPS256 VHD pogo pad and via design`** —— 同章但不同主题：管 pad 尺寸、钻孔、via 结构；本页只管 pad 的有无与位置。
- **`PS1600 pogo pin assignment` / `XPS256 pogo pin assignment`** —— 各卡的 pin 表、通道命名（A/B/C/D 行）与行序 CAUTION 的原始出处。

## 版本

- 种子页 Functional changes：`Introduced before SmarTest 6.3.2`。
- 种子页：`SmarTest 7.5.3 / 8.3.2: Recommendation for very-high-density (VHD) pogo blocks added.` —— VHD 兼容建议是后来补进文档的。
- `02.03.06.02.02.02`（E8023PB，2 个 VHD pogo blocks）注明支持 SmarTest 7.5.4.4、8.3.4.2 及更高。
- `02.03.08.01.07.04`（XPS256 VHD pogo pad/via 设计）`Introduced in SmarTest 8.3.4`。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.03.07.07.01_Pogo_block_compatibility.htm` —— 兼容定义、额外 unconnected landing pads 的作用、SD/HD/VHD 网格与推荐 layout、版本记录（种子页）。
- `02.03.07.07_Pogo_pad_and_via_design.htm` —— pogo pad/via 的通用最小尺寸与设计变量；说明 pad 设计取决于 pogo 类型与 stackup。
- `02.03.06.03.03_PS1600_pogo_pin_assignment.htm` —— SD/HD/VHD 行序与 `a-e-b-f-c-g-d` CAUTION、各密度每块通道数、低密度块在高密度板上的通道子集、`NC` 的 landing pad 要求。
- `02.03.06.02.07_XPS256_pogo_pin_assignment.htm` —— XPS256 的 HD 16 ch/块与 VHD 32 ch/块、两个方向的兼容条件与可达行。
- `02.03.08.01.07.04_XPS256_VHD_pogo_pad_and_via_design.htm` —— VHD 需要 product-specific pad/via 规则；给出 56 mil pad 等尺寸。
- `02.03.06.02.02.02_E8023PB_pogo_cable_assembly__2_VHD_pogo_blocks.htm` —— VHD pogo block 为 7-row；该 cable assembly 的 SmarTest 支持版本。
