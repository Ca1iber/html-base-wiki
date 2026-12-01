---
type: concept
title: Layout Information: DUT Board（DUT 板布局图纸包）
tags: [concept, dut-board, layout, drawing, mechanical, dxf]
related:
  - "[[dut-board-design-reference]]"
  - "[[pogo-pad-and-via-design]]"
  - "[[pogo-block-compatibility]]"
  - "[[pogocabling-section]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12.01.08_Layout_information__DUT_board.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12.01_Drawings.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12.01.09_Layout_information__DUT_board_prober_interface.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12.01.10_Layout_information__Probe_cards.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12.02_Advantest_product_numbers.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.01_DUT_board_design_overview.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06_Pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07_Pogo_pad_and_via_design.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.09.02_DUT_board_and_interface_alignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.10.01_DUT_board_stiffeners.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Layout Information: DUT Board（DUT 板布局图纸包）

> “Layout information: DUT board” 不是一张通用外形图，而是按测试头与 DUT interface 产品号
> 分开的机械设计输入。按板名（Half Size / Small / Large / HSSI）随手挑一个包，或者以为
> 图里的 pogo 信息覆盖所有卡，都会把板外形、开孔或焊盘位置做错——这类错误在装配阶段才暴露。

## 是什么

### 图纸是设计输入，不是可选的参考资料

文档对这批图纸的定位只有一句：

> The drawings provide the specs and dimensions required for your design tasks.

**文档事实**：DUT board 的机械尺寸、板外形和接口配合关系以这些技术图纸为准。为什么必须按具体
系统选图，`02.03.01` 给了原因：

> Because of this variability, it is important for the DUT board designer to have accurate information about the configuration of the specific test system head on which the DUT board will be used.

同样，`02.03.06` 把 pogo 分配和焊盘布局直接绑定到机台实际配置：

> The pogo pin assignment and pad layout on your DUT board is determined by the specific hardware installed in your system. The modular design of the test head allows for many different configurations.

**推断**：这两句合起来说明本页的核心——layout drawing 是“机台配置 → 板几何”的映射结果，
不存在一份脱离具体 test head / DUT interface 的通用 DUT board 外形。

### 选图的键是 test head + DUT interface + 板型

种子页把 DUT board 图纸包分成四组（`02.03.12.01.08`）：

| 图纸包 | 适用 TH | 适用 DUT IF | 压缩包 | 包内文件 |
|---|---|---|---|---|
| DUT Board Half Size | 未标注 | E6980xx/E8009xx | `E6980-96530_Q.zip` | 4 个 DXF（1Q–4Q）+ `_Q_bw.pdf` + `_Q_color.pdf` |
| DUT Board Large | E6978BB/E8001A,B | E6980C,CD/E8009B,BD,D,DD | `E6980-96550_P.zip` | 4 个 DXF（1P–4P）+ `_P_bw.pdf` + `_P_color.pdf` |
| DUT Board Small | 未标注 | E6980xx/E8009xx | `E6980-96540_Q.zip` | 4 个 DXF（1Q–4Q）+ `_Q_bw.pdf` + `_Q_color.pdf` |
| DUT Board HSSI | E6978Ax,Bx | E6980B,C | `D-E6980-96560-1S11B_dxf.zip` 与同名 PDF | 单个 DXF + 单个 PDF |

**文档事实**：Large 和 HSSI 明确列出 TH 与 DUT IF 产品号；Half Size 和 Small 只列 DUT IF，
未列 TH。“TH”指 test head，“DUT IF”指 DUT interface（`02.03.03`）。

**文档没有解释的地方**：Half Size 与 Small 两个包的 DUT IF 范围都写作 `E6980xx/E8009xx`，
但压缩包不同（`E6980-96530_Q` vs `E6980-96540_Q`），文档未说明二者应如何区分。这里不能仅凭
名字推断“Half Size 就是 Small”，也不能推断哪个用于哪种 test head。

### 包内文件的分工与边界

**文档事实**：除 HSSI 外，每个包都是 4 张 DXF 加 2 个 PDF（黑白、彩色各一）；HSSI 是单张
DXF 加单张 PDF。

**推断**：DXF 是给 CAD 直接用的矢量几何，PDF 用于人工阅读和评审；文档只列出文件名，没有说明
每种格式的用途，所以这一点按工具惯例标注为推断。

**抽不出的部分**：真正承载尺寸的是 DXF / PDF / ZIP 附件，不在本地文本语料里。以下内容
本页无法给出，文本抽取也没有：

- 每张 sheet 画的是哪个视图、哪些开孔/轮廓；
- 板外形、刚性区、避让区的具体数值与公差；
- pogo pad 的坐标表、孔径表和层叠（stackup）信息；
- 压缩包内文件之外的任何装配说明。

要得到这些数值，只能打开对应附件本身。

### 图里的 pogo 信息有明确边界

种子页的 Note 是这一页最容易被误读的地方：

> The drawings provided for the "DUT Board Half Size", "DUT Board Large", and "DUT Board Small" also contain the pogo pin assignment and pogo pad dimensional drawings for selected cards of the legacy Pin Scale system.

逐字读法：

1. 带 pogo 信息的是 Half Size、Large、Small 三个包；HSSI 未被提及。
2. 覆盖范围是 **selected cards**，不是全部卡。
3. 对象是 **legacy Pin Scale system**，不是所有世代（`02.03` 覆盖 EXA Scale、Smart Scale、
   Pin Scale、HSM 等多种系统）。

因此文档把权威来源分流：

> For the pogo pin assignment of all available cards and additional dimensional drawings, refer to Pogo pin assignment. For the default pogo pad layout and via design, refer also to Pogo pad and via design.

**错在哪**：如果直接把图纸包里的 pogo pad 尺寸当成当前系统的全部定义，可能拿到的是旧
Pin Scale 卡、且只是部分卡的尺寸。pogo 分配要按实际安装的卡查 `02.03.06`，焊盘/过孔通用规则
查 `02.03.07.07`（后者明确说焊盘过小会造成接触问题）。

### 外形还必须满足对接与加强件的机械约束

**文档事实**（`02.03.09.02`）：DUT board 可以比 DUT interface 更大，只要 interface 或机械臂
不碰到板面；但

> DUT boards that cover the hard-docking cylinders must provide recesses or holes for the coarse alignment pins.

**文档事实**（`02.03.10.01`）：stiffener 为 DUT board 提供抵抗 pogo 压力的刚性，并带对接锁紧
元件；stiffener 图纸只适用于图上列出的 handler 配置。

**推断**：所以 layout drawing 选错，不只是“板子大一点小一点”，而是粗对位销、hard-docking
cylinder、stiffener 开孔和 pogo 落点可能同时错位；这类问题在校板或上机对接时才暴露。

## 典型用法

以下是设计者使用这批图纸的最小顺序（**建议**，不是文档规定的流程）：

1. 先确认实际机台的 test head 产品号与 DUT interface 产品号；`02.03.01` 要求设计前掌握具体
   test head 配置，非标准接口还要先确认是否有客户专用图纸。
2. 按上表选对应图纸包，不要只按“Half Size / Small / Large”的字面大小选。
3. 用 DXF 作为板外形、开孔和 pogo 落点的几何输入；用 PDF 做人工核对（推断的格式分工）。
4. pogo 分配不要只信包内图：按实际卡型查 `02.03.06`，焊盘/过孔按 `02.03.07.07` 的通用规则
   和产品专用规则。
5. 同时核对待用 stiffener / inlay 的图纸和对接避让（`02.03.10.01`、`02.03.09.02`），确认
   hard-docking cylinder 位置有开孔或避让。

**不要做的事**（文档事实可支持）：不要把 `DUT Board Half Size` 与 `DUT Board Small` 当成同一
个包；不要把图纸包里的 legacy Pin Scale pogo 图当成“所有 available cards”的定义。

## 和谁有关

- **[[pogo-pad-and-via-design]]** —— 种子页明确把“default pogo pad layout and via design”指向
  这里；图纸包里的 pad 图只是部分 legacy 卡，通用规则以该页为准。
- **[[pogo-block-compatibility]]** —— pogo block 的物理兼容性决定同一块板上哪些块能共存，
  是 layout 外形之外的另一个约束。
- **[[pogocabling-section]]** —— model file 的 `POGOCABLING` 段把卡笼位置映射到 DUT interface
  的 pogo block 位置（`02.03.03.01`）；这解释了为什么 layout 随系统配置变化。
- `DUT board stiffeners`（`02.03.10.01`，尚无独立页）—— stiffener 图纸与 DUT board 外形、
  对接开孔配套；文档称其机械信息只适用于图上列出的 handler 配置。
- `Advantest product numbers`（`02.03.12.02`，尚无独立页）—— 从产品号反查 stiffener / DUT
  board 图纸的入口。
- `dut-board-design-reference`（建页计划中，尚无页）—— 本章的总览页，给出 test head、
  DUT interface、pogo 分配、电气规则的整体结构。

## 版本

- 种子页 `02.03.12.01.08` 与父页 `02.03.12.01` 均写 **Introduced in SmarTest 7.2.1**。
- 同一批 layout 页（DUT board prober interface、Probe cards）也都是 SmarTest 7.2.1 引入
  （`02.03.12.01.09`、`02.03.12.01.10`）。
- **注意**：这里的版本是文档主题的引入版本，不等于图纸所描述硬件的引入版本；图纸包本身还包含
  legacy Pin Scale 系统的内容。
- 废弃信息：文档未覆盖。

## 出处

- `02.03.12.01.08_Layout_information__DUT_board.htm` —— 种子页；四个图纸包、适用 TH/DUT IF、
  包内文件清单、legacy Pin Scale pogo 图的 Note、分流到 pogo assignment / pogo pad 的链接。
- `02.03.12.01_Drawings.htm` —— 上级索引；说明 drawings 提供 DUT board、test head、floor plan
  等设计所需规格与尺寸。
- `02.03.12.01.09_Layout_information__DUT_board_prober_interface.htm` —— 同章的 prober interface
  图纸包，展示同类“多个 PDF/ZIP 附件 + 版本 7.2.1”的组织方式。
- `02.03.12.01.10_Layout_information__Probe_cards.htm` —— 同章的 probe card 图纸包。
- `02.03.12.02_Advantest_product_numbers.htm` —— stiffener / DUT board 产品号与图纸的对应表。
- `02.03.01_DUT_board_design_overview.htm` —— 模块化 test head 使“具体配置”成为设计前提；
  非标准配置的客户专用图纸优先于本设计指南。
- `02.03.06_Pogo_pin_assignment.htm` —— pogo 分配与 pad layout 由实际安装硬件决定。
- `02.03.07.07_Pogo_pad_and_via_design.htm` —— 种子页指向的 default pogo pad / via 规则。
- `02.03.09.02_DUT_board_and_interface_alignment.htm` —— 粗对位销/cylinder 对板开孔的要求。
- `02.03.10.01_DUT_board_stiffeners.htm` —— stiffener 的机械作用及其图纸的适用范围。
