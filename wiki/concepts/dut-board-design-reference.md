---
type: concept
title: DUT Board Design Reference（V93000 DUT 板设计参考）
tags: [concept, dut-board, pogo, test-head, design-flow, mechanical]
related:
  - "[[project]]"
  - "[[pin]]"
  - "[[layout-information-dut-board]]"
  - "[[dut-interface-layout]]"
  - "[[logical-boards]]"
  - "[[pogocabling-section]]"
  - "[[pogo-block-compatibility]]"
  - "[[pogo-pad-and-via-design]]"
  - "[[inter-layer-via-design]]"
  - "[[dut-board-grounding]]"
  - "[[hv-protection]]"
  - "[[utility-lines]]"
  - "[[utility-power-supplies]]"
  - "[[ganging]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03_DUT_board_design_reference.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.01_DUT_board_design_overview.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.01.01_Release_information.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.01.02_Safety_information.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.01.03_DUT_board_planning.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.02_Test_heads.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03_DUT_interfaces.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.01_DUT_interface_layout.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.02_DUT_Scale_interface.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.03.03_Twinning_DUT_interface.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.04_Utility_lines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.05_Utility_power_supplies.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06_Pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.08_Pogo_pin_assignment_-_Utility_pogo_blocks.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07_Electrical_design__General_rules.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.01_DC_DUT_board_design.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.09_Signal_path.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.08_Electrical_design__Product-specific_rules.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.09_DUT_board_docking.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.10_DUT_board_stiffeners_and_inlay_plates.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11_Wafer_prober_interfaces.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12_Drawings__product_numbers_and_commercial_parts.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# DUT Board Design Reference（V93000 DUT 板设计参考）

> 这一章不是通用的 PCB 规范，而是「某一台具体配置的测试头 + 某一代 SmarTest」的接口设计手册。
> 照错代际的 pogo 表画焊盘，或把 large DUT interface 的 group 布局套到 small 接口上，
> 板子可能做得出来、也装得上，但通道映射和机械配合会同时出错。

## 语法 / 参数

本概念没有 SmarTest 命令或文件语法。可引用的参数是 DUT 接口的几何与承载约束（`02.03.03`、`02.03.03.01`、`02.03.03.02`、`02.03.09`）：

| 项 | 文档值 |
|---|---|
| DUT 接口最大承重 | 25 kg（`02.03.03` 与 `02.03.09` 的 CAUTION） |
| 接口分组 | Group 1 … 8，"each providing 16 + 2 pogo blocks" |
| 所有 DUT 接口可用 | Groups 1、2、3、8 |
| 仅 large DUT interface / DUT Scale interface 可用 | Groups 4、5、6、7 |
| DUT Scale interface 容量 | 8 groups / 128 channel pogo blocks / 8 DPS / 8 utility |
| small DUT interface 容量 | 4 groups / 64 channel pogo blocks / 4 DPS / 4 utility |

**推断**：把「16 + 2」与容量表对上，每组应是 16 个 channel pogo blocks 加 2 个 DPS/utility 类块；8 组正好得到 128 channel + 8 DPS + 8 utility。文档没有把这个加法写出来，但布局表里每组的 DPS/UTIL 块数与此一致。

**文档事实**：DUT Scale interface 的用途是把 large DUT board 的可用性扩展到所有 test head 类型：

> Advantest offers several different test head sizes with a common DUT interface to provide DUT board compatibility across all test heads. The DUT Scale interface allows you to fully use the large DUT board on all V93000 test head types.

**文档事实**：`02.03.03.02` 的 Note 说 small DUT board 支持 CTH 和 ATH，且此时 group 数为 4；LTH 的 DUT interface 同时支持 large 和 small DUT board。

**文档不一致（并列记录）**：同一页的容量表在 STH 行也列出 small DUT interface 的 4 groups / 64 channel / 4 DPS / 4 utility，而 Note 只提 CTH 与 ATH。两条都照录，本页不判断以哪条为准。

## 是什么

### 范围：接口件，不是通用 PCB 教程

> This reference provides the information needed to design DUT boards, wafer prober interface boards, and wafer probe cards for the V93000. It is not intended to provide comprehensive information about the V93000 hardware, software, and testing capabilities.

> This guide also is not intended to provide information on generic printed circuit board (PCB) design and manufacturing.

文档还假定读者已经掌握受控阻抗 PCB 的设计与制造：

> This design guide assumes that the reader has knowledge of the design and manufacture of controlled impedance printed circuit boards.

**推断**：这三条边界决定了读法——机台与软件能力要去别的章查，PCB 工艺本身按通用规范做；本章只回答「接到 V93000 测试头上，必须满足什么」。因此不能把本章当作 V93000 硬件能力或板厂工艺参数的唯一依据。

### 中心原则：板子对着「具体测试头配置」设计

测试头是模块化的，装哪些卡因机台而异：

> Because of this variability, it is important for the DUT board designer to have accurate information about the configuration of the specific test system head on which the DUT board will be used.

> The pogo pin assignment and pad layout on your DUT board is determined by the specific hardware installed in your system. The modular design of the test head allows for many different configurations.

**本页归纳**：「通用 DUT 接口」说的是接口家族与坐标系共通，不是「所有配置落针相同」。接口在机械层面可以通用，电气层面却由实际装卡决定：同一个 pogo block 编号在不同代际/卡组合下可能是不同资源，甚至没有针。

**错在哪**：拿别的机台或别的代际的 pogo 表画 pad，板子可能装得上，但通道对不上，或者焊盘落在无针区。这类错误在板厂阶段发现不了，只会在上机或 pin configuration 时暴露。

软件侧有同一套坐标系：

> The POGOCABLING section of the model file (SmarTest 7) and the CARD_CONFIGURATION section of the tester.model file (SmarTest 8) map the physical card cage location of a card with the corresponding pogo block position of the DUT interface.

**推断**：板上的 pogo block 用法与软件里的「卡槽 → pogo block」映射必须能互相表达；改了板侧的资源分配却不改模型文件，pin configuration 里的通道就会和板上走线脱节。软件侧的展开见 [[logical-boards]] 与 [[pogocabling-section]]。

### 组织原则一：通用规则与产品特定规则分开

`02.03.07` 先按应用类型给通用电气规则：DC、high-speed、HV protection、mixed-signal、multisite、Fast Sync/Fast Match 的 pin assignment、pogo pad and via design、RF、signal path。`02.03.08` 再按具体卡给产品特定规则：

> For some products, specific design rules must be followed when designing a new DUT board. This section holds all product-specific rules.

> DUT board design guidelines and recommendations for DC applications differ from those for high-speed designs.

**错在哪**：DC 与 high-speed 的规则不是「更严/更松」的关系，而是关注量不同；用错类别的通用规则会漏掉真正敏感的项。产品特定规则也不是通用规则的重复——具体卡的端接、电容、电流、散热要求只在 `02.03.08` 的对应卡篇里。

**建议**：先判应用类型，选用 `02.03.07` 的通用规则；再叠加该卡在 `02.03.08` 的产品特定规则。两者都满足，才算规则闭合。

### 组织原则二：代际/变体 × 卡类别，两轴定位

`02.03.06` 与 `02.03.08` 的目录都是先按系统代际/变体分节，节内再按卡类别列。**文档事实**：分节键是系统对 test head 卡的支持集合：

> The generations, variants and used SmarTest versions of the V93000 system support different sets of test head cards:

- **系统轴**：V93000 EXA Scale（SmarTest 8 / SmarTest 7.10 and higher）、Smart Scale（SmarTest 8 / SmarTest 7）、Pin Scale、HSM（`02.03.06`）。
- **卡类别轴**：Analog、DC Scale、Digital、DPS-slot device power supplies、MUX、Other、RF、Utility pogo blocks、Utility power supplies（`02.03.06` 的分类）。

**错在哪**：同一张卡在不同代际、不同 SmarTest 版本下的 pogo 布局与设计规则不同；只匹配「卡名」而不匹配「系统轴」，会拿错表。**建议**：查任何 pogo 表或规则前，先写出四元组「系统代际 + SmarTest 版本 + test head 型号 + 卡型号」。

### 组织原则三：电气、机械、图纸分族

- **机械/接口**：`02.03.02` test heads（型号决定可装卡数）、`02.03.03` DUT interfaces（layout、DUT Scale、Twinning、remote control unit）、`02.03.09` docking、`02.03.10` stiffeners and inlay plates、`02.03.11` wafer prober interfaces（Direct-Probe 与 9.5"/12" WPI）。
- **资源**：`02.03.04` utility lines、`02.03.05` utility power supplies。
- **出图与采购**：`02.03.12` drawings、Advantest product numbers、commercial parts。

Test head 型号给出的是板的规模上限，不是软件配置上限：

> The test head type of a V93000 test system defines the maximum number of test head cards that can be installed.

机械不是附属项。文档把 DUT board assembly 定义成「板 + 加强件 + inlay」：

> The DUT board assembly is made up of a DUT board attached to a stiffener. An inlay plate is attached to the stiffener for docking to a parts handler.

Docking 也被单独定义：

> The process of connecting the DUT board assembly to the DUT interface is called DUT board docking.

**错在哪**：只画 PCB、不管 stiffener/inlay/docking，板子做出来可能无法上 handler 或对不准。而且本章的机械信息有明确适用域：

> The mechanical information for DUT boards and DUT board stiffeners in this design guide applies only to the handler setups that are listed on the respective stiffener drawings.

> These customer-specific drawings supersede the mechanical information contained in this design guide.

**建议**：先确认有没有非标接口硬件——

> Before designing your DUT board, determine first whether any nonstandard interface hardware is being used.

Twinning 与晶圆接口属于「选错族就全盘重做」的决策：

- **Twinning** 只能用于装了 Enhanced DUT Scale Interface 的 CTH；`The SmarTest software is not aware of the usage of the Twinning solution`——软件不能区分普通 DUT board 与 Twinning，且 Twinning 会引入额外的 pogo 信号路径（`02.03.07.09`），校准与诊断在 test head 的 pogo 层，由使用方完成（`02.03.03.03`）。
- **晶圆接口**：Direct-Probe 支持 Pin Scale / Smart Scale / EXA Scale；9.5" 与 12" WPI 支持 Pin Scale / Smart Scale，**不支持 EXA Scale**（`02.03.11`）。

### 组织原则四：共用内容 + 版本标记

> Many sections of the guide apply to all generations and variants of the V93000 system and are independent of the installed SmarTest version. This common guide contains therefore topics that may not apply to your system or SmarTest version. The involved topics are structured accordingly in an overview topic or otherwise marked.

所以每篇末尾的 `Functional changes` 不是附录，而是适用性声明：它给出该节从哪个 SmarTest 版本引入或变更。**建议**：读任何一节前，先确认本机代际与 SmarTest 版本落在该节标明的范围内；图纸还要看修订号（release notes 见 `02.03.01.01`）。

### 最常见的三类错

1. **坐标系错**：用错代际/版本的 pogo 表；或把 large/DUT Scale 的 Groups 4–7 假设套到 small DUT interface 上。
2. **规则错**：用 DC 规则做高速板、用通用规则替代产品特定规则；或把 utility power supply 当 device power supply——utility power supply 固定电压、无程控钳位与测量（`02.03.05`），不能按可程控的 DPS 来设计。
3. **机械假设错**：忽略 handler 专用 stiffener 图、忽略「客户专用图 supersede 本章」、忽略 25 kg 承重，或选错 Twinning/WPI 族。

## 典型用法

### 按任务定位子族

| 你要定什么 | 章内入口 | 已有页 |
|---|---|---|
| test head 规模 / 接口族 | `02.03.02`、`02.03.03` | — |
| 具体 pogo 落针与 pad | `02.03.06`、`02.03.07.07` | [[pogo-block-compatibility]]、[[pogo-pad-and-via-design]] |
| 板级电规则 | `02.03.07`（通用）、`02.03.08`（产品特定） | [[dut-board-grounding]]、[[hv-protection]]、[[inter-layer-via-design]] |
| utility 资源 | `02.03.04`、`02.03.05` | [[utility-lines]]、[[utility-power-supplies]]、[[ganging]] |
| 机械与上机 | `02.03.09`、`02.03.10` | — |
| 晶圆测试 | `02.03.11` | — |
| 图纸 / 料号 | `02.03.12` | — |

### 设计顺序（本页归纳，文档未给编号流程）

0. **规划**：用 DUT Board Design Planner 收集 vendor 所需信息——pin list、schematic（optional）、BOM（含 socket 与元件 datasheet）、handler interface 机械图（`02.03.01.03`，SmarTest 7.3.1 引入）。
1. **定机台基准**：test head 型号 → 最大可装卡数；系统代际与 SmarTest 版本 → 决定查哪一版 pogo 表。
2. **定接口基准**：large / small / DUT Scale / Twinning / WPI；确认 Groups 1–8 中哪些物理存在，并记住 25 kg 上限。
3. **定资源基准**：实际装卡清单 → `02.03.06` 的 pogo 分配；utility lines 与 utility power supplies 单独定（`02.03.04`/`02.03.05`）。
4. **定电规则**：`02.03.07` 通用规则 → `02.03.08` 产品特定规则；再展开到接地、HV、pogo pad/via 等专页。
5. **定机械**：stiffener + inlay plate + docking；核对 handler 专用图与客户专用图。
6. **出图 / 料号**：`02.03.12` 的 drawings、product numbers、commercial parts。

**推断**：这个顺序是按章的排列与 `02.03.01.03` 的规划要求整理出来的；文档本身没有编号的设计流程。实际项目可以并行，但「先锁坐标系、再谈布线」的依赖关系不能倒置。

## 和谁有关

- [[project]] —— 建工程/device 侧；`POGOCABLING`（SmarTest 7）/ `CARD_CONFIGURATION`（SmarTest 8）把卡槽映射到 pogo block，DUT 板设计必须与这套映射一致。
- [[pin]] —— 通道与 pin 定义；板上 pogo block 的用法要和 pin configuration 里的通道分配对得上。
- [[logical-boards]]、[[pogocabling-section]] —— 软件侧对 pogo block / 通道寻址与布线的建模，是本章物理坐标系的对应物。
- [[pogo-block-compatibility]]、[[pogo-pad-and-via-design]]、[[inter-layer-via-design]] —— `02.03.07.07` 的 pad/via 规则展开。
- [[dut-board-grounding]]、[[hv-protection]] —— `02.03.07` 中接地与高压保护的专页。
- [[utility-lines]]、[[utility-power-supplies]]、[[ganging]] —— `02.03.04`/`02.03.05` 的 utility 资源族；utility power 与 device power 是不同的资源类。
- 具体卡/选件页（如 [[dps128-dps64-cards]]、[[dc-scale-xps256-card]]、[[utility-card]]）—— 核对产品特定规则与 pogo 表时的落点。

## 版本

- 章级 `Functional changes`：**Introduced before SmarTest 6.3.2**。
- 设计指南版本号跟 SmarTest release 走：

  > The versions of the DUT board design reference are published regularly together with the SmarTest releases. Therefore, the version numbers follow the SmarTest release numbering scheme.

- 本语料的 release notes 首条（最新）为 **Version 7.6.2 / 7.10.3 / 8.4.4**（`02.03.01.01`）。
- 后续新增的重点族：DUT board planning **7.3.1**；Product-specific rules 章 **7.5.2 / 8.2.5**；HV protection 节 **7.3.1 / 8.1.0**；Wafer prober interfaces **6.3.2**。
- Test head 支持：A-Test Head **7.1.0**；Scalable A-Class **7.3.4**；EXA Scale test heads **7.6.1 / 7.10.0 / 8.4.2**；EXA Scale LX **7.6.2 / 7.10.1 / 8.4.3**。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本语料整理，未在机台或板厂验证。

## 出处

- `02.03_DUT_board_design_reference.htm` —— 章范围、覆盖的系统代际、设计知识前提、非标配置与客户专用图。
- `02.03.01_DUT_board_design_overview.htm` —— 章的定位（不含通用 PCB/机台全貌）、模块化设计、跨系统兼容、handler 支持。
- `02.03.01.01_Release_information.htm` —— 指南版本号与 SmarTest release 的对应、图纸修订记录。
- `02.03.01.02_Safety_information.htm` —— 通用安全须知（本页未展开）。
- `02.03.01.03_DUT_board_planning.htm` —— DUT Board Design Planner、vendor 所需信息、7.3.1 引入。
- `02.03.02_Test_heads.htm` —— test head 型号与卡槽上限、各代际新增版本。
- `02.03.03_DUT_interfaces.htm` —— 通用 DUT 接口定义、25 kg 上限。
- `02.03.03.01_DUT_interface_layout.htm` —— 8 个 group 的结构、pogo block 列表、POGOCABLING/CARD_CONFIGURATION 映射。
- `02.03.03.02_DUT_Scale_interface.htm` —— DUT Scale / small 接口容量与兼容性。
- `02.03.03.03_Twinning_DUT_interface.htm` —— Twinning 的组成、适用 CTH、软件不可见、额外校准。
- `02.03.04_Utility_lines.htm` —— utility lines 的资源来源与控制方式。
- `02.03.05_Utility_power_supplies.htm` —— utility power 与 device power 的区别、固定电压/无钳位测量。
- `02.03.06_Pogo_pin_assignment.htm` —— 按代际/变体与卡类别的两轴组织、"layout determined by installed hardware"。
- `02.03.06.08_Pogo_pin_assignment_-_Utility_pogo_blocks.htm` —— utility pogo block 随系统/接口/卡变化的配置。
- `02.03.07_Electrical_design__General_rules.htm` —— 通用电规则的应用类型清单。
- `02.03.07.01_DC_DUT_board_design.htm` —— DC 与 high-speed 规则的区别、卡笼功率限制。
- `02.03.07.09_Signal_path.htm` —— 信号路径模型、Twinning 额外 pogo 路径。
- `02.03.08_Electrical_design__Product-specific_rules.htm` —— 产品特定规则的分节与 7.5.2 / 8.2.5 引入。
- `02.03.09_DUT_board_docking.htm` —— docking 定义、handler/stiffener/docking plate 流程与 25 kg。
- `02.03.10_DUT_board_stiffeners_and_inlay_plates.htm` —— DUT board assembly 三层定义、stiffener 族。
- `02.03.11_Wafer_prober_interfaces.htm` —— Direct-Probe 与 9.5"/12" WPI 的支持矩阵。
- `02.03.12_Drawings__product_numbers_and_commercial_parts.htm` —— 图纸、Advantest 料号、商用件来源。
