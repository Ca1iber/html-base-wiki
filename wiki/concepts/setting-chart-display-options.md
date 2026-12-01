---
type: concept
title: Setting Chart Display Options（结果图表显示选项）
tags: [concept, result-chart, display, axis, zoom, bin-count, preferences]
related:
  - "[[results]]"
  - "[[integrated-result-tool]]"
  - "[[analysis-views]]"
  - "[[data-navigation-views]]"
  - "[[test-summary-tab]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.02.04.05_Setting_chart_display_options.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.02.04.05.01_Configuring_value_categories_in_result_graphs.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.02.04.05.02_Zooming_the_display_of_charts.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.01_Principles_of_operation_of_the_Integrated_Result_Tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.03.04.01.01_Trend_chart_properties.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.03.04.02.01_Histogram_properties.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.03.04.04.01_Box_chart_properties.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.03.04.09.01_Parametric_wafer_map_properties.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Setting Chart Display Options（结果图表显示选项）

> 显示选项改的是「你怎么看」，不是「数据是什么」。把轴范围当成数据裁剪、把 Bin Count 当成原始结果、
> 把标题和图例设置当成会随图保存的配置，都会让从图上读出的结论和日志里的数据对不上。

## 是什么

**分层关系**：图不是直接读日志画出来的，而是叠在 data navigation view 的汇总表之上的一层呈现。文档原文：

> The Analysis views are based on the data from the data navigation views and display the same information in visual or tabular ways. The views allow some control over their formatting.

因此「显示选项」控制的只是 formatting；它决定同一批汇总数字以什么粒度、什么视口、什么装饰呈现，而不改变日志里记录了哪些结果。本文档把可定制项归成三类入口：

> The display options of result charts in the Integrated Result Tool can be customized in various ways, using shortcut menu command, property dialog options, and preference settings.

下面几组机制决定了「读图时看到的数字到底代表什么」。

### 1. 轴范围是视口，不是数据过滤

**文档事实**：轴的最小/最大值定义的是要显示的坐标区域，即缩放后的视口：

> Set the scales of the axes to the limits of the area you want to view.

**文档事实**：不只是数值输入会改轴，交互式缩放本身也会改轴上显示的值：

> Note that other ways of zooming the chart area also change the values displayed by the axes.

也就是说，轴刻度是「当前视口」的映射；读某个点的数值前要先确认当前刻度，而不是沿用上一次看到的范围。**推断**：视口外的数据点并未被删除，只是不在当前显示区域内；要判断整体分布仍需回到整图，不能拿放大后的局部当全貌。

**文档事实**：恢复整图也不是纯粹的「撤销缩放」——`Restore Defaults` 和双击都会重置轴到默认范围，并且可能重置该图表类型的其它属性；且并非所有缩放方式在所有图表类型都可用：

> Note that both methods also reset the axes to their default ranges and may reset other properties, depending on the chart type. Not all methods are supported in all chart types.

### 2. 不是所有图表都能配轴

**文档事实**：

> In box charts, you can specify only one axis. In shmoo plots, parametric wafer maps, and bin wafer maps, you cannot configure the axes.

**推断（原因）**：这些图的轴不全是「自由数值轴」——box chart 的横轴是数据分类、纵轴才是数值轴（`02.08.04.13.03.04.04.01` 只给 Y Axis Scale）；parametric/bin wafer map 的轴是 Die X / Die Y 的空间坐标（`02.08.04.13.03.04.09.01` 只有标题，没有 Scales）；shmoo 的轴是扫描条件。所以想让这些图「显示得更细/更粗」，应改值分类或 accumulation，而不是去找轴范围设置。**这是推断，文档未解释原因。**

### 3. 值分类改的是聚合粒度

**文档事实**：值分类不是筛选原始结果，而是决定结果如何被归并：

> In several types of result graphs, you can specify how the individual results are grouped into categories.

其目的被明确写成粗细两档：

> Configure the value categories to display the underlying data more finely or more coarsely differentiated.

- **Histogram / FFC Pareto**：`Bin Count` 决定分类数；直方图把结果分进指定数量的类，FFC Pareto 则只显示指定数量的首失败 cycle，而且是首失败次数最多的那些 cycle：

  > In the histogram, the test results are sorted into the specified number of categories. In the FFC Pareto chart, the specified number of first failing cycles are displayed. (The chart displays the cycles that had the greatest numbers of first fails.)

  **读图陷阱**：直方图形状会随 `Bin Count` 变；两张 bin 数不同的直方图不能直接比形状。FFC Pareto 的柱子是「排名后的前 N 个 cycle」，不是全部 cycle 的分布。
- **Parametric wafer map**：值分类由 `Minimum` / `Maximum` / `Class Count` 定义，各类等宽：

  > All classes have the same size; you can see in the Class Width field how big the range of each class is.

  **文档事实**：`Class Width` 明确是「由你的设置得出的」宽度（`02.08.04.13.03.04.09.01`）；`Bin Width` 被定义为每个分类的区间宽度，即该分类上下限之差（`02.08.04.13.03.04.02.01`）。**推断**：两者都不应被当作与分类数并列的独立自由量。

### 4. 设置的作用域不同：单图 / 单图表类型 / 全局

同一个「显示选项」概念下，设置的作用域和生命周期并不一样，混为一谈会导致误判：

- **标题与轴标签：单图、会话内。** `Titles` 页签改的是当前图；但 Link 打开时切换 data navigation view 的选择会把它们重置为默认，只有切到同一主条目的 grouped subitem 才保留；切回选择又会恢复自定义版本。卸载 data log 或退出 SmarTest 后自定义标题丢失：

  > When you unload a data log or quit SmarTest, the customized titles and labels are lost.

- **图例可见性：按图表类型。** 它不在单图属性里，而是在 `Preferences` 的 `Advantest 93000 > Result Tool` 下对应图表类型的偏好页里设置；文档还提醒不是每种图表都有该偏好页：

  > Note that not all chart types may have a preference page.

  图例位置（右侧/下方）只是工具栏切换，与「显示/隐藏」不是同一层设置。
- **Shmoo 每格数值：全局。** 文档写明该设置 `affects all shmoo plots`。
- **旋转：按图表类型。** 文档用 `Depending on the chart type, the chart is rotated in different ways:` 把 histogram / FFC Pareto（`Bar` 选项）、parametric / bin wafer map（`Exchange axes`）、scatter（`Swap Axes`）分开，说明没有一套统一的旋转语义。

**读图陷阱**：不要以为改了某张图的图例或旋转，其它同类型图会跟着变；也不要以为自定义标题会写进日志或随图保存。

### 5. 旋转与换轴会改变轴的含义

**文档事实**：部分图表类型允许旋转 90 度以便呈现或满足个人偏好：

> Some chart types let you rotate the display by 90 degrees, to allow a more useful presentation of the data or simply to meet personal preferences.

**推断**：既然 scatter 的实现是 `Swap Axes`、wafer map 是 `Exchange axes`，旋转后哪个轴承载数值、哪个轴承载分类/频次要重新确认；比较旋转前后的图时，不能默认 x/y 语义不变。histogram 与 FFC Pareto 的 `Bar` 选项在文档里也被归入「rotate the display」，但它是柱状布局切换，与 scatter 的换轴不是同一动作。

### 6. 叠加线与标记是统计层

这些开关只改变图上叠加了什么，不改变参与绘制的数据：

- **Histogram**：均值、2σ、3σ 参考线可在图表属性或右键菜单显示/隐藏（`02.08.04.13.02.04.05`）。
- **Box chart**：须须（whiskers）指示的百分位是用户指定的，不是固定算法：

  > Upper Whisker: Specifies the percentile indicated by the upper whiskers in the chart.

  文档没有给出默认百分位，**文档未覆盖**。
- **Parametric wafer map**：可按 site 给 die 加标记，是叠加在分类颜色之上的符号。
- **Scan view**：按 instance 过滤有前提——

  > Filtering by instance has only an effect if Group by Instance is active.

  **读图陷阱**：未开 `Group by Instance` 时按 instance 过滤，视图看起来仍包含全部 instance，容易误判为「过滤后没有差异」。

## 典型用法

按「想解决什么读图问题」选对应的选项类别（表中的作用域与生命周期来自上节文档事实）：

| 想做的事 | 用哪类选项 | 作用域 / 注意 |
|---|---|---|
| 看清局部数据点 | `Zoom In` / 框选 / `Scales` 的 min–max | 仅视口；交互缩放也会改变轴上显示值；恢复整图会重置轴及其它属性 |
| 回到整图 | `Restore Defaults` 或双击 | 不是单纯撤销缩放，可能重置其它属性 |
| 调直方图分组粗细 | `Bin Count`（Scales 页签或右键子菜单） | 聚合粒度；不同 bin 数的图不可直接比形状 |
| 调 FFC Pareto 显示多少个失败 cycle | `Bin Count` / Failing Cycle Axis 子菜单 | 显示首失败最多的前 N 个 cycle，不是全部 cycle |
| 调 wafer map 颜色分级 | `Classes` 的 Minimum / Maximum / Class Count | 等宽分类；Class Width 自动得出 |
| 改图表标题、轴标签 | `Titles` 页签 | 单图、会话内；Link 切换选择可能重置，卸载即丢 |
| 显示/隐藏图例 | `Preferences` → `Advantest 93000 > Result Tool` → 该图表类型 | 按图表类型；并非所有类型都有偏好页 |
| 旋转 / 换轴方向 | histogram/FFC Pareto 的 `Bar`；wafer map 的 `Exchange axes`；scatter 的 `Swap Axes` | 按图表类型；换轴后要重新确认轴的含义 |
| 看均值、σ 线或须须区间 | 图表属性或右键菜单 | 统计叠加层，不改变原始分布；须须百分位由用户设定 |
| 按 instance 看 scan 结果 | `Group by Instance` + `Filter` 页签 | 过滤仅在该模式开启时生效 |

**建议（不是文档要求）**：读图时按「汇总来源 → 轴范围 → 分组粒度 → 装饰性设置」的顺序确认。前两项决定数字落在哪里、代表什么；标题、图例、旋转只是让图更易读，改了它们不能改变结论。

## 和谁有关

- **[[results]]** —— 结果阶段总览；本页是该阶段 GUI 显示侧的一条原理线，与 Error Map、数据日志的记录配置不是一回事。
- **[[integrated-result-tool]]** —— 图表所属工具；本页所有显示选项都作用于 IRT 的 result chart。
- **[[analysis-views]]** —— 各类视图及其对选择行的要求；本页处理「图已经建好之后」的显示设置，入口关系见该页的 `What to do next`。
- **[[data-navigation-views]]** —— 图表所依据的 summary 表；**文档事实**：chart 由 data navigation view 中选定的行创建，分析视图显示的就是这些汇总信息。
- **[[test-summary-tab]]** —— 多数图表（trend / histogram / probability / box / scatter / FFC Pareto 等）的行来源；值分类与轴设置建立在这些行之上。

## 版本

- **文档事实**：种子页 `Functional changes` 记 `Introduced in SmarTest 7.2.0`。
- **文档事实**：SmarTest 7.2.1 起图例位置可切换（`The location of the legend can now be switched.`）。
- **文档事实**：SmarTest 7.3.2 起 scan view 支持 `Group by Instance`。
- **文档事实**：值分类子页同为 7.2.0 引入；其 `Functional changes` 另记 SmarTest 7.2.1 `Removed shmoo configuration options`。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.08.04.13.02.04.05_Setting_chart_display_options.htm` —— 种子；显示选项的三类入口、标题/标签的生命周期、图例与旋转、各图表类型的附加设置、版本记录。
- `02.08.04.13.02.04.05.01_Configuring_value_categories_in_result_graphs.htm` —— 值分类的目的、histogram/FFC Pareto 的 Bin Count、wafer map 的等宽 classes。
- `02.08.04.13.02.04.05.02_Zooming_the_display_of_charts.htm` —— 缩放方式、轴范围即显示区域、哪些图表不能配轴、恢复整图的副作用。
- `02.08.04.13.01_Principles_of_operation_of_the_Integrated_Result_Tool.htm` —— analysis view 基于 data navigation view、只控制 formatting 的分层定义。
- `02.08.04.13.03.04.01.01_Trend_chart_properties.htm` —— Titles/Scales 页签与「displayed」轴范围语义；该页 X/Y 轴文字有互串（见存疑），仅作旁证。
- `02.08.04.13.03.04.02.01_Histogram_properties.htm` —— `Bin Count` 与 `Bin Width` 的定义、频率轴与数据轴。
- `02.08.04.13.03.04.04.01_Box_chart_properties.htm` —— 须须百分位由用户指定、box chart 只有纵轴可配。
- `02.08.04.13.03.04.09.01_Parametric_wafer_map_properties.htm` —— Classes 的 Minimum/Maximum/Class Count/Class Width、Accumulation 与 Mark site。
