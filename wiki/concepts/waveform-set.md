---
type: concept
title: Waveform Set 与 Timing Set / Wavetable / Equation Set 的概念区分
tags: [concept, timing, waveform-set, timing-set, wavetable, equation-set, specset, fixed-timing]
related:
  - "[[timing]]"
  - "[[mapping-timing]]"
  - "[[timing-equation-set]]"
  - "[[timing-specification]]"
  - "[[wavetable]]"
  - "[[timing-set-selector]]"
  - "[[equation-based-level-setup]]"
  - "[[wave-requires-logical-waveform]]"
  - "[[constraint-timing-mode-context-match]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.03_Waveform_and_timing_sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.03.01_Relationship_between_waveform_sets_and_timing_sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.03.02_Implications_when_running_tests.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.01_Waveform_Shapes_and_Edge_Delays.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.02_Data_organization_of_equation_based_timing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.02.01_Timing_equation_set_reference.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.07_Fixed_timing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.07.01_Data_organization_of_fixed_timing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.10_DSCP__DSCP__-__Define_System_Control_Parameter.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.32_TSUS__TSUS__-__Timing_Sets_USed.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.46_WSUS__WSUS__-__Waveform_Sets_USed.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.28_SPRM__SPRM__-__Set_PRiMary_sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.03.07_Glossary_of_terms_-_timing_setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.04_Example_of_the_equation_based_timing_setup_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.11.01_Creating_Waveform_and_Timing_Sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.11.02_Keeping_Waveform_Sets_Compatible.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.04.05.01_Function_of_the_base_wavetable.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.04.05.01.01_The_Significance_of_the_Base_Waveform_Set.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.04.01.02_Determining_the_period_resolution.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Waveform Set 与 Timing Set / Wavetable / Equation Set 的概念区分

> 这四个名字都带「timing」，但不是同一层的东西：waveform set 是运行时的容器，
> timing set 是容器里唯一可变的那一层，wavetable 只装波形形状，equation set 装的是
> 带变量的 timing set。混为一谈，就会拿 waveform set 号去 equation-based 里选 timing、
> 以为 timing set 可以跨 waveform set 复用，或以为改一个 timing set 的形状只影响自己。

## 语法 / 参数

同一个「选哪套 timing、第几个 timing set」的动作，在不同模式下标识方式不同：

| 场景 | fixed（非 equation-based） | equation-based 单端口 | equation-based 多端口 |
|---|---|---|---|
| 指定 primary timing | `waveform_set_no, timing_set_no` | `specset_id, timing_set_no` | `"multiport_spec", timing_set_no` 或 timing set 列表 |

**文档事实**：`SPRM` 的 primary sets 列表把两种模式并列：

> The primary sets include: A timing equation set and spec set (equation based testing) / A multi-port specification (in a multiport setup) / A waveform set (non-equation based testing) / A timing set, or (in a multiport setup) a timing set list ...

> In an equation based timing or level setup, you must identify a spec set ID, level set ID and DPS set ID instead of waveform set number, level set number and DPS set number.

源文件里的集合头：

| 关键字 | 标识 | 说明 |
|---|---|---|
| `EQNSET <equation_set_number>` | 编号（大于 0） | timing equation set；一个 setup file 最多 256 个 |
| `TIMINGSET <timing_set_number>` | 编号 | 在**所属 equation set 内**计数 |
| `WAVETBL "<wavetable_name>"` | 名字（最多 40 字符） | 只定义波形 / device cycle |
| `SPECSET <specset_no>` | 编号 | 在 timing specification 内，按所属 equation set 从 1 计数 |

**文档事实**：固件引用 equation-based timing specification 用 `specset_id = 100 * equation_set_no + specset_no`（`02.06.06.01.02`）。`TIMINGSET` 的号只在同一个 equation set 内计数（`02.06.06.01.02.01`）；固件的 `timing_set` 号却在同一个 waveform set 内计数（`TSUS`）。**推断**：两个编号作用域不同，不能拿 equation set 里的 `TIMINGSET 3` 直接当作某个 waveform set 的 timing set 3 去引用。

## 是什么

**总原则（文档事实）**：

> System timing is always stored in a waveform set.

也就是：固定时序最终落在 waveform set 里；fixed 与 equation-based 的区别，不是「一个用 waveform set、一个不用」，而是**这个 waveform set 由哪套源集合填写**。

### waveform set 是运行时容器

**文档事实**，waveform set 的定义逐字如下：

> A waveform set is a logical entity stored in system memory that holds:

> For all pins together: System clock period / Default device cycle name

> Per pin: Device cycle definitions in a device cycle table / Physical waveform definitions in a physical waveform table / One or more timing sets

timing set 不是并列的另一种「集合」，它是 waveform set 的组成部分：

> A timing set forms a part of a waveform set and stores: The test system period / Edge placement delays for the configured pins

所以 waveform set 装的是「形状表 + 每个 pin 的 device cycle + 一个或多个 timing set」，另外还有全局的 system clock period 和 default device cycle name。timing set 只覆盖 period 与 edge delay，不覆盖形状。

### 形状与边沿分离，且形状在整个 waveform set 内共享

**文档事实**：

> Physical waveform shapes are defined in a wavetable, edge delays are defined in a timing set. The timing sets also contain the definition of the period, that is, the length of a test system cycle.

由此得到一个容易写错配置的后果：**同一个 waveform set 内，所有 timing set 共享同一套波形形状和 edge 顺序，只有 period 与 edge delay 可以不同**。改动形状会波及该 waveform set 的所有 timing set：

> Remember, you can change the period and edge delays from one timing set to another, not the waveforms or the edge order. If you change a waveform in one timing set (assign a different shape), or swap a pair of edges round, the change affects all the other timing sets within their waveform set.

周期精度也锚在 waveform set 的 Timing Set 1 上，而不是各自独立：

> This is derived from the period setting of Timing Set 1 of the current waveform set. The master clock period always remains in the range of 4 to 10 ns.

> All other timing sets you create for the same waveform set assume a period which takes the nearest multiple of the master clock period. The deviation of the test system period in timing sets other than 1 from the desired period can be up to ± 6ns.

> To change from one accurate period to another, you must switch to a different waveform set. This reprograms the VCO. You can switch waveform sets only between tests.

**文档事实**：period resolution 的作用域同样是「同一个单端口 timing specification 或 waveform set」内的所有 pin、所有 timing set，而不是单个 timing set（`02.06.06.01.04.01.02`）。

### fixed：waveform set 既是源集合，也是运行时容器

**文档事实**：

> With fixed timing, timing data is organized in one or more waveform sets, which are identified by a number. Every waveform set contains one set of waveform shapes (physical and logical waveforms, device cycles), and one or more timing sets that contain different sets of values for the edge positions.

> In fixed timing, periods and edge delays must be specified as constants.

fixed 下没有独立的 wavetable、equation set、spec set：shape 直接定义在 waveform set 里（`WFDS` / `WAVE` 等），period 与 edge delay 也按 waveform set + timing set 用常量写死（`PCLK` / `ETDS` 等）。所以 fixed 的「集合」只有一层：**waveform set → (一套 shape) + (1..n 个 timing set)**。

### equation-based：三套源集合，由 timing specification 绑定

**文档事实**，源数据被拆成三类集合：

> Equation based timing setups consist of three main types of data collections: Timing sets and variable definitions are contained in an equation set / Waveforms are defined in a wavetable / The values for the variables are defined in a specification set within a timing specification.

> A timing specification defines which equation set, wavetable, and value set for the variables is to be used in a test. A timing setup file can contain several timing specifications.

timing specification 是**引用**，不是拷贝：

> Spec sets are defined within a so-called timing specification, which in addition contains pointers to an equation set and a wavetable, thus defining a complete timing.

并且有一个容易踩的编号约束：

> If two different specifications point to the same equation set, their specification sets must have a different specification set number. Due to this, every pair of equation set and specification set numbers uniquely identifies the wavetable of the specification, so that timing specifications can be identified by their equation set number and specification set number.

**文档事实**：下载到硬件时，由 specset 完成分配：

> Timing Specset: Allocates timing sets and period resolution in hardware by applying spec values to the logical assignments set up in the level equation sets. Also allocates wavetables in hardware from the information supplied in the Timing Wavetables component.

**推断**：因此 equation-based 的「选 timing」不经过 waveform set 号，而是用 specset ID；specset 把 equation set 里的 timing set 与 wavetable 里的 shape 分配到硬件，硬件侧仍以 waveform set 承载这些 timing set。`SPRM` / `TSUS` / `DPRT` 都同时提供 `waveform_set, timing_set` 和 `specset_id, timing_set` 两套寻址形式，支持这一理解。

### 谁引用谁

**文档事实**：

- **一个 timing set 只属于一个 waveform set，不能共享**：

  > A timing set always belongs to one waveform set. You cannot use the same timing set in several waveform sets.

- **同号不同义**：不同 waveform set 里编号相同的 timing set 可以装不同内容：

  > Timing sets of the same number belonging to different waveform sets may contain different timing information.

  所以单独说「timing set 5」是有歧义的，必须带上是哪个 waveform set / specset。

- **每个 waveform set 至少一个 timing set，且就叫 TS 1**：`Each waveform set contains at least one timing set. This is called Timing Set 1 (TS 1).`
- **一次测试只用一对**：`When the system runs a test, it always uses one waveform set and one timing set.` 执行 test suite 时从 Primary Waveform Set + Primary Timing Set 开始，运行中可切到同 waveform set 里的其他 timing set。
- **equation-based 的 wavetable 不单独传给固件**：

  > In equation based testing, you must identify the appropriate wavetable instead of a waveform set. This is achieved by supplying a specset ID, calculated from equation set number and spec set number as follows: 100 * equation_set_no + specset_no.
  >
  > The appropriate wavetable is determined by looking at which wavetable is referenced by equation_set_no and specset_no in the timing specification file.

- **Primary 与 Base 不是一回事**：primary 是测试开始时用的那一套；base 是 Pattern/Vector Setup 用来解释 Vector Memory 的那一套：

  > Interpretation of Vector Memory data depends on the waveform set used. The Base Waveform Set serves as the waveform set which the Vector Setup uses to interpret the current contents of the Vector Memory.

  wavetable 同样分 base 与 primary：base 用于 Pattern Editor 显示 / 编辑，primary 用于测试执行；文档允许两者用不同 wavetable，但通常相同（`02.08.04.16.04.05.01`）。文档明确警告 `Do not confuse the primary waveform set with the base waveform set.`

### 数量上限怎么叠加

**文档事实**（单条来源内）：

- 上电时只有 **1 个 waveform set，含 1 个 timing set**（seed、`WSUS`）。
- 一个 waveform set 最多 **256 个 timing set**（seed；`TSUS` 同）。
- 一个 timing setup file 最多 **256 个 timing equation set**；一个 equation set 最多 **99 个 spec set**；base + derived 变量合计最多 **4096**（`02.06.06.01.02.01`、`02.06.06.01.02`）。
- **所有 equation set 和所有 waveform set 的 timing set 总数**由 `DSCP` 定义（`02.06.06.01.02.01`）。
- `DSCP` 的两个预算参数是**跨模式合并计数**，这是最容易算错的地方：

  > The waveform_set parameter defines the maximum combined total of waveform sets (fixed timing) and wavetables (equation based timing) you can create. Thus, if you specify a value of 32, you could, for example, create 10 waveform sets and 22 wavetables.

  > The timing_set parameter is an integer that defines the maximum combined total of timing sets for fixed and equation based timing you can create. Default: 256 / Maximum: 999 / The number of timing sets must be equal to or greater than the number of waveform sets, as there must be at least one timing set per waveform set.

- device cycle 预算也在同一池子里按数量均分：

  > Note that the total number of device cycles gets evenly divided between the combined number of waveform sets and wavetables.

  即：多建一个 equation-based wavetable，和 fixed 模式下多建一个 waveform set 一样，都从 `DSCP` 的 `waveform_set` 预算里扣，同时摊薄每个 waveform set / wavetable 可用的 device cycle 数。**文档事实**：`DSCP` 每次调用都会清空 Sequencer Memory，改完必须重新 load device setup。

**文档事实（数字互相冲突）**：`DSCP` 参数表写 `waveform_set` 默认 **32**、最大 **128**，`timing_set` 默认 **256**、最大 **999**（`02.06.06.02.10`）；但同一命令章里的 `WSUS` 写 waveform set「the default is 16, the maximum is 16」，`TSUS` 写所有 waveform set 的 timing set 总数最大 **512**、默认 **256**、单个 waveform set 最大 **256**（`02.06.06.02.46`、`02.06.06.02.32`）。本页不裁决哪组数字对。**建议**：以设备 `.technology` 里实际配置的 `DSCP` 参数、或 `DSCP?` 的回读值为准，不要拿单个命令页里的数字当全局上限。

## 典型用法

一个 equation-based timing setup file 的骨架（按「equation set → wavetable → specification」重组自 `02.08.04.34.04.04`，有删节）：

```
EQNSET 2 "spec_search_eqn"

SPECS
f [MHz]

EQUATIONS
p = 1/f*1000
CP_ref = p/2

TIMINGSET 1 "std"
period = p
PINS CP
d1 = CP_ref
...

WAVETBL "spec_search_wtb"
PINS CP
0 "d1:0 d2:0"
1 "d1:1 d2:0"

EQNSET 2 "spec_search_eqn"       # specification 中把三样绑在一起
WAVETBL "spec_search_wtb"
SPECSET 1 "spec_search_specs"
f 50 [MHz]
```

读法：这个 specification 绑定 `EQNSET 2` 的 timing set、`WAVETBL "spec_search_wtb"` 的形状、`SPECSET 1` 的变量值；固件标识是 `2 * 100 + 1 = 201`。选 timing 时用 `201, timing_set_no`，**不传 wavetable 名**——它由 specification 里的指针决定。

对照 fixed 模式：同一件事写成 `SPRM 3,7` 这类形式，表示 waveform set 3 的 timing set 7。

**建议**（不是文档要求）的最小理解顺序：先判断当前是 fixed 还是 equation-based；fixed 看 waveform set 号 + timing set 号，equation-based 先算 specset ID（`100 * eqnset + specset`）再选 timing set 号；最后确认要改的是形状（wavetable / waveform set 级，影响同组全部 timing set）还是 period / edge delay（timing set 级）。

## 和谁有关

- **[[timing]]** —— 本阶段的完整操作流程、工具入口与命令清单；本页不重复步骤。
- **[[mapping-timing]]** —— wavetable / equation set / specification / primary set 在 GUI、文件、L1–L3 各层的对应。
- **[[timing-equation-set]]** —— `EQNSET` 内部结构、`SPECS` / `EQUATIONS` / `TIMINGSET` 的语法与上限。
- **[[timing-specification]]** —— spec set、specset ID 与 `EQSP TIM,SPS` 的绑定关系。
- **[[wavetable]]** —— 波形形状与 device cycle 的定义；本页只讲它在集合层级中的位置。
- **[[timing-set-selector]]** —— L2 中引用 primary timing set 的选择器。
- **[[equation-based-level-setup]]** —— level 侧同构的 equation set / specset 原理，可对照阅读。
- **[[wave-requires-logical-waveform]]** —— fixed 模式 shape 链的命令前置关系。
- **[[constraint-timing-mode-context-match]]** —— equation-based 的 equation set 与 base wavetable 必须同 mode context，属于 specification 引用链上的约束。

## 版本

- seed、`02.06.06.01.01`、`02.06.06.01.02`、`02.06.06.01.07.01` 的 Functional changes 均写 **Introduced before SmarTest 6.3.2**。
- **SmarTest 6.5.2**：logical waveforms 不再支持（`02.06.06.01.01`），影响 fixed 模式的 logical/physical waveform 概念。
- **文档未覆盖** fixed timing 在 SmarTest 7.10.3 是否已停止支持；本页读到的 fixed timing 文档只给「Introduced before SmarTest 6.3.2」，没有废弃说明。
- 本 wiki 面向 SmarTest 7.10.3；本页内容按该版本文档整理，未在机台上验证。

## 出处

- `02.08.04.34.03_Waveform_and_timing_sets.htm` —— 种子；waveform set / timing set 的定义与内容清单。
- `02.08.04.34.03.01_Relationship_between_waveform_sets_and_timing_sets.htm` —— timing set 归属、TS1、同号不同义、每 waveform set 256 个 timing set、primary 概念。
- `02.08.04.34.03.02_Implications_when_running_tests.htm` —— 多 waveform set / 多 timing set、master clock、±6 ns 与切换代价。
- `02.06.06.01.01_Waveform_Shapes_and_Edge_Delays.htm` —— shape 与 edge delay 分离；shape 在 wavetable、edge delay 在 timing set。
- `02.06.06.01.02_Data_organization_of_equation_based_timing.htm` —— 三类集合、spec set 99 上限、specset ID 与 wavetable 唯一性。
- `02.06.06.01.02.01_Timing_equation_set_reference.htm` —— `EQNSET` 256 上限、`TIMINGSET` 语法与编号作用域、变量 4096、timing set 总数受 DSCP 约束。
- `02.06.06.01.07_Fixed_timing.htm` —— fixed timing 逐元素命令定义、period/edge 必须为常量。
- `02.06.06.01.07.01_Data_organization_of_fixed_timing.htm` —— fixed 的 waveform set → shape + timing sets 结构。
- `02.06.06.02.10_DSCP__DSCP__-__Define_System_Control_Parameter.htm` —— waveform set / wavetable 合并预算、timing set 合并预算、device cycle 均分、DSCP 清空 Sequencer Memory。
- `02.06.06.02.32_TSUS__TSUS__-__Timing_Sets_USed.htm` —— equation-based 用 specset ID 代替 waveform set；timing set 上限的一种数字。
- `02.06.06.02.46_WSUS__WSUS__-__Waveform_Sets_USed.htm` —— waveform set 计数与上电默认值。
- `02.06.06.02.28_SPRM__SPRM__-__Set_PRiMary_sets.htm` —— primary sets 的两种寻址形式与 specset ID 计算。
- `02.08.04.34.04.03.07_Glossary_of_terms_-_timing_setup.htm` —— Timing Specset 在硬件中分配 timing sets / period resolution / wavetables。
- `02.08.04.34.04.04_Example_of_the_equation_based_timing_setup_file.htm` —— `EQNSET` / `WAVETBL` / `SPECSET` 的完整示例。
- `02.08.04.34.06.11.01_Creating_Waveform_and_Timing_Sets.htm` —— 改形状或 edge 顺序会波及同 waveform set 的所有 timing set。
- `02.08.04.34.06.11.02_Keeping_Waveform_Sets_Compatible.htm` —— 「System timing is always stored in a waveform set」；timing 先于 vector 定稿。
- `02.08.04.16.04.05.01_Function_of_the_base_wavetable.htm` —— wavetable 的 base / primary 两种用途：base 用于 Pattern Editor 显示与编辑，primary 用于测试执行。
- `02.08.04.16.04.05.01.01_The_Significance_of_the_Base_Waveform_Set.htm` —— base waveform set 用于解释 Vector Memory；勿与 primary 混淆。
- `02.06.06.01.04.01.02_Determining_the_period_resolution.htm` —— period resolution 的作用域是整个 timing specification / waveform set。
