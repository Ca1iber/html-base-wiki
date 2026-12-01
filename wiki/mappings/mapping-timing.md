---
type: mapping
title: Timing / Wavetable 时序配置 — 跨层映射
tags: [mapping, timing, wavetable, equation-set, spec-set, timing-set, primary-set]
layer: n/a
stage: timing
related:
  - "[[timing]]"
sources:
  - 01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.04.02_Setting_up_the_wavetables.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.02.01_Timing_equation_set_reference.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.04.01.01_Defining_the_global_period.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.04.02_Setting_the_edge_delays.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.04.02.01_Defining_the_edge_delays_for_Pin_Scale_standard_pins.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.05_Defining_the_timing_specification.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.05.03_Multiport_timing_specifications.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.07.01_Data_organization_of_fixed_timing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.01_APRM_-__Activate_PRiMary_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.05_CLKR__CLKR__-__CLocK_Resolution.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.13_EQFS_-__EQuation_FileS_command_transfer.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.14_EQSP__EQSP__-__EQuation_SPecification_transfer.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.15_ETDS__ETDS__-__Edge_Timing_Definition_String.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.20_PCLK__PCLK__-__Pin_CLocK.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.26_SPCP__-__SPeCification_Port_list.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.28_SPRM__SPRM__-__Set_PRiMary_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.31_SVLR__SVLR__-__Spec_VaLues_at_Runtime.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.37_VTIM__-__Verify_TIMing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.42_WFDS__WFDS__-__WaveForm_Definition_String.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.08.03.01_Changing_the_timing_set__CTIM.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.167_PRIMARY_STATUS_-__Primary.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.232_SPECIFICATION.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.249_TIMING_SPEC.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.03_Selecting_setup_files.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.06_Editing_a_test_suite_in_the_Flow_Data_Editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.12.05_Changing_spec_values_at_run_time.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.02.01_Verifying_a_multiport_timing_setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.04_Example_of_the_equation_based_timing_setup_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.05.01_Master_file_format_for_timing_setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.05_Mode_context_in_timing_setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.01_Setting_up_the_wavetables.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.02_Defining_the_equation_sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.03_Defining_the_spec_sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.05_Setting_the_period.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.06.06_Downloading_Your_Timing_Setup_into_the_Firmware.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.12_Performing_Timing_Checks.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.07.04_The_Edge_Delays_Overlay.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.18_TestsuiteProxy.getTimingEquation.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.19_TestsuiteProxy.getTimingSet.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.20_TestsuiteProxy.getTimingSpec.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.22_TestsuiteProxy.isMultiportTiming.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.26_TestsuiteProxy.setEquationBasedTiming.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.27_TestsuiteProxy.setMultiportTiming.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Timing / Wavetable 时序配置 — 跨层映射

> 本页只把 timing 阶段的对象与动作在 GUI、文件、L1、L2、L3 上的说法对齐；
> 单层细节、46 条 L1 命令全表和错误表都在 [[timing]]，不在这里重复。

## 对照表

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 定义 wavetable（波形形状 / device cycle） | `Timing Setup > Select > edit wavetables` → Wavetable Editor → `Generate` → 选 waveform set 与 pin → `create`（`01.07.01.04.02`） | timing 文件内的 `WAVETBL` 块；master 拆分时落到 `wvt_<name>.tim`（`02.08.04.34.04.05.01`） | `EQSP TIM,WVT`；fixed timing 用 `WFDS` / `WAVE` / `BWDS`（`02.06.06.02.14`、`.42`、`02.06.06.01.07.01`） | `?` | `?` |
| 定义 equation set | `Timing Setup > Select > Edit Equations` → `Generate`（`02.08.04.34.06.02`） | `EQNSET` 块；master 拆分时 `eqnset_<n>.tim`（`02.08.04.34.04.05.01`） | `EQSP TIM,EQN`（`02.06.06.02.14`） | `?` | `?` |
| 定义 spec set | Spec Tool；`Timing Setup > Select > Edit Specifications`（`02.08.04.34.06.03`） | `SPECSET` 块，位于 `<device_folder>/timing`（`02.06.06.01.05`） | `EQSP TIM,SPS`；运行值用 `SVLR`（`02.06.06.02.14`、`.31`） | `?` | `?` |
| 定义 period resolution | Edit Equations 时自定义 period resolution（`02.08.04.34.06.02`） | equation set 的 `period_res` 关键字（`02.06.06.01.02.01`） | `CLKR`（`02.06.06.02.05`） | `?` | `?` |
| 设置 period | `Select > period`，输入 ns（`02.08.04.34.06.05`） | `TIMINGSET` 下 `period = p`（`02.06.06.01.04.01.01`） | `PCLK`（`02.06.06.02.20`） | `?` | `?` |
| 设置 edge delay | Timing Entry 的 Edge Delays overlay，或拖动 edge / `Select > Edge Delay`（`02.08.04.34.07.04`、`.06.03`） | `TIMINGSET` 内每 pin 的 `d<n>=` / `r<n>=` / `e<n>=`（`02.06.06.01.04.02.01`、`02.06.06.01.05`） | `ETDS`（`02.06.06.02.15`） | `?` | `?` |
| 指定 / 校验 mode context | Timing Setup editor 的 `Context` 字段（`02.08.04.34.05`） | `MODECONTEXT "<name>"` 行（`02.08.04.34.05`） | `CONF` 每次执行只作用于一个 mode context（`02.08.04.34.05`） | `Primary.getModeContextName()`（`02.07.04.01.167`） | `?` |
| 组装 timing specification | Spec Tool 的 `Create New Specification`：选 equation set、wavetable、spec set（`02.08.04.34.06.03`） | `<device_folder>/timing` 下的 timing specification（`02.06.06.01.05`） | `EQFS` / `EQSP`（`02.06.06.01.05`、`02.06.06.02.13`） | `?` | `?` |
| 多端口 timing specification（查看 / 验证） | `Select > Select Specification` / `Select > Port` 逐 port 查看（`02.08.04.34.04.02.01`） | `SPECIFICATION "MultSpec"` 块（`02.06.06.01.05.03`） | `SPCP?` 查 port 列表；`SPRM {"multi-port_spec"}` 选中（`02.06.06.02.26`、`.28`） | `SPECIFICATION` 容器 + `Primary.timing(SPECIFICATION)`（`02.07.04.01.232`、`.167`） | `TestsuiteProxy.isMultiportTiming()` / `setMultiportTiming()`（`02.09.01.14.02.01.22`、`.27`） |
| 下载 timing setup 到 firmware | `Shell > Download` / `File > Download`（`01.07.01.04.02`、`02.08.04.34.06.03`） | `?` | `EQSP` 二进制下载；`PCLK` / `ETDS` 直接编程运行值（`02.06.06.02.14`、`.20`、`.15`） | `?` | `?` |
| 选 primary timing（test suite 用） | Test suites page 的 primary sets → Select Timing 窗口选 Specification + Timing set（`02.08.04.32.02.01.06`） | `?` | `SPRM` 定义 primary timing equation+spec set 与 timing set；`APRM` 激活（`02.06.06.02.28`、`.01`） | `Primary.timing(TIMING_SPEC)` / `Primary.timing(tset)`（`02.07.04.01.249`、`.167`） | `TestsuiteProxy.setEquationBasedTiming()` / `setMultiportTiming()`（`02.09.01.14.02.01.26`、`.27`） |
| 读取 test suite 当前 timing | Test suites page 的 `Eqn` / `Spec` / `Set` 单元格（`02.08.04.32.02.01.06`） | `?` | `SPRM?` 回读 primary sets；`SPCP?` 查 multiport port 列表（`02.06.06.02.28`、`.26`） | `Primary.getTimingSpec()` / `getTiming()`（`02.07.04.01.167`） | `TestsuiteProxy.getTimingEquation()` / `getTimingSet()` / `getTimingSpec()`（`02.09.01.14.02.01.18`–`.20`） |
| 测试中切换 timing set | `?` | `?` | `CTIM`（sequencer 指令）（`02.06.07.01.08.03.01`） | `?` | `?` |
| 运行期修改 timing spec 值 | Flow Sequence Editor 的 New Assign Timing Spec Wizard（`02.08.04.32.02.01.12.05`） | `?` | `SVLR`（`02.06.06.02.31`） | `TIMING_SPEC.change()` / `getSpecValue()`（`02.07.04.01.249`） | `?` |
| 校验 / 回读 timing | `Performing Timing Checks`：waveform set 兼容性与 device cycle 边界检查（`02.08.04.34.06.12`） | `?` | `VTIM?` / `VWFS?` / `VCLK?` / `SPST?`（`02.06.06.02.37` 等） | `?` | `?` |
| timing setup 文件级 load/save/merge | Test Program Explorer 保存 Timing Setup；Setups page `Open Timing Setup` / `Load All Setups`（`01.07.01.04.02`、`02.08.04.32.02.01.03`） | `<device_folder>/timing`；可选 timing master file（`02.06.06.01.05`、`02.08.04.34.04.05.01`） | `EQFS`（临时文件 load/save）；`EQSP?`（Test Program Explorer 生成 / 保存 setup 文件）（`02.06.06.02.13`、`.14`） | `?` | `DataManager(dm_timing, dm_load / dm_save / dm_merge / dm_utd)`（`02.09.01.09.02`） |
| 外部整包下载 / 切 device（间接带上 timing） | `?` | `?` | `?` | `?` | `DownloadTestprogram`（整份 test program，含 setup files）（`02.09.01.10.03.02.02.20`） |

## 证据分档（逐格）

`①` = 文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，对面那格写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 定义 wavetable | ① | ① | ① | ③ | ③ |
| 定义 equation set | ① | ① | ① | ③ | ③ |
| 定义 spec set | ① | ① | ① | ③ | ③ |
| 定义 period resolution | ① | ① | ① | ③ | ③ |
| 设置 period | ① | ① | ① | ③ | ③ |
| 设置 edge delay | ① | ① | ① | ③ | ③ |
| mode context | ① | ① | ① | ① | ③ |
| 组装 timing specification | ① | ① | ① | ③ | ③ |
| 多端口 timing specification | ① | ① | ① | ① | ① |
| 下载到 firmware | ① | ③ | ① | ③ | ③ |
| 选 primary timing | ① | ③ | ① | ① | ① |
| 读取当前 timing | ① | ③ | ① | ① | ① |
| 测试中切 timing set | ③ | ③ | ① | ③ | ③ |
| 运行期改 spec 值 | ① | ③ | ① | ① | ③ |
| 校验 / 回读 | ① | ③ | ① | ③ | ③ |
| 文件级 load/save/merge | ① | ① | ① | ③ | ① |
| 外部整包下载 / 切 device | ③ | ③ | ③ | ③ | ① |

**本页共 17 行 × 5 格 = 85 格：① 51 格、② 0 格、③ 34 格。**
所有 `③` 的对面都是 `?`。本页没有只用 `②` 支撑的格子，原因见下节。

## ① 文档明说对应

下面每条的出处都是本页实际读过的 rel。

### 1. wavetable

**GUI → Wavetable Editor**（`01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.04.02_Setting_up_the_wavetables.htm`）：

> The Wavetable Editor is an ASCII based editor, where you define a format description of the pins - the shapes, window edges, etc.

**文件 → wavetable 子文件**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.05.01_Master_file_format_for_timing_setup.htm`）：

> The smallest parts of a timing setup that can be stored in a separate subfile are wavetables

同一页给出自动文件名 `wvt_<wavetable_name>.tim`。

**L1 → `EQSP TIM,WVT`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.14_EQSP__EQSP__-__EQuation_SPecification_transfer.htm`）：

> The EQSP command downloads an equation based collection of setup data (for example, wavetables or equation sets) in binary format to firmware.

fixed timing 侧的同一对应（`02_System_reference/02.06_Command_Reference/02.06.06.01.07.01_Data_organization_of_fixed_timing.htm`）：

> logical waveforms with the WFDS command,
>
> physical waveforms with the WAVE command,

### 2. equation set

**GUI → Edit Equations**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.02_Defining_the_equation_sets.htm`）：

> Choose Edit Equations in the Select pulldown menu of the Timing Setup in order to define the equations.

**文件 → equation set 子文件**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.05.01_Master_file_format_for_timing_setup.htm`）：

> equation sets (together with their associated single-port timing specifications)

同一页给出自动文件名 `eqnset_<equation_set_number>.tim`。

**L1 → `EQSP TIM,EQN`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.14_EQSP__EQSP__-__EQuation_SPecification_transfer.htm`）：

> EQN to specify equations

### 3. spec set

**GUI → Spec Tool**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.03_Defining_the_spec_sets.htm`）：

> This is done using a dedicated tool - the Spec Tool.

> in the Timing Setup window, click the menu Select > Edit Specifications.

**文件 → `SPECSET` 块**（`02_System_reference/02.06_Command_Reference/02.06.06.01.05_Defining_the_timing_specification.htm`）：

> This specification also contains a spec set where values are assigned to the base variables of the equation set

同一页给出文件位置：

> The timing specification file can be found here: `<device_folder>/timing`.

**L1 → `EQSP TIM,SPS`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.14_EQSP__EQSP__-__EQuation_SPecification_transfer.htm`）：

> SPS to specify specs

### 4. period resolution

**GUI → Edit Equations 内自定义**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.02_Defining_the_equation_sets.htm`）：

> If necessary, define your own period resolution.

**文件 → `period_res`**（`02_System_reference/02.06_Command_Reference/02.06.06.01.02.01_Timing_equation_set_reference.htm`）：

> The period resolution is defined with the period_res keyword.

**L1 → `CLKR`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.05_CLKR__CLKR__-__CLocK_Resolution.htm`）：

> The CLKR command defines the period resolution for a (single-port or multi-port) timing specification or a waveform set.

### 5. period

**GUI → `Select > period`**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.05_Setting_the_period.htm`）：

> Click period on the Select pulldown menu of the Timing Setup window. Enter the desired period (in ns) into the period entry field.

**文件 → `TIMINGSET` 的 `period=`**（`02_System_reference/02.06_Command_Reference/02.06.06.01.04.01.01_Defining_the_global_period.htm`）：

> The global period of timing set 1 is specified with the period= p statement immediately below the TIMINGSET keyword.

**L1 → `PCLK`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.20_PCLK__PCLK__-__Pin_CLocK.htm`）：

> The PCLK (Pin CLocK) command defines the test system period for the specified waveform set/equation set and timing set.

### 6. edge delay

**GUI → Edge Delays overlay**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.07.04_The_Edge_Delays_Overlay.htm`）：

> The overlay lets you select and position an edge by directly entering a delay value into the appropriate edge delays field.

**文件 → equation set 的 edge 表达式**（`02_System_reference/02.06_Command_Reference/02.06.06.01.04.02.01_Defining_the_edge_delays_for_Pin_Scale_standard_pins.htm`）：

> In equation based timing, timing sets are part of an equation set, and are edited within this equation set. The general format for the edge delay of a drive pin is
>
> `d<n>=<expression>`

**L1 → `ETDS`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.15_ETDS__ETDS__-__Edge_Timing_Definition_String.htm`）：

> The ETDS(Edge Timing Definition String) command defines or modifies the edge delays for a timing set and selected pins within an already existing waveform set/specification.

### 7. mode context

**GUI → `Context` 字段**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.05_Mode_context_in_timing_setup.htm`）：

> The mode context defined in the timing equation set is displayed in the Context field of the Timing Setup editor

**文件 → `MODECONTEXT`**（同一篇）：

> The mode context can be specified by keyword MODECONTEXT followed by the context name in quotes.

**L1 → `CONF`**（同一篇）：

> Every test is associated with a mode context, and every execution of the CONF command applies to exactly one mode context.

**L2 → `getModeContextName()`**（`02_System_reference/02.07_Test_Method_Reference/02.07.04.01.167_PRIMARY_STATUS_-__Primary.htm`）：

> This member function returns the name of the currently active mode context.

### 8. timing specification

**GUI → Spec Tool 的 Create New Specification**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.03_Defining_the_spec_sets.htm`）：

> Within this window you define which equation set you are using, which wavetable, which specification set, and the values you are using for each specification set.

**文件 → `<device_folder>/timing`**（`02_System_reference/02.06_Command_Reference/02.06.06.01.05_Defining_the_timing_specification.htm`）：

> The timing specification file can be found here: `<device_folder>/timing`.

**L1 → `EQFS` / `EQSP`**（同一篇）：

> Usually, the specification is defined with the spec tool. However, if you want to download a specification with the EQFS or the EQSP command, you must specify it as it is coded in the timing setup file.

`EQFS` 自身的载荷说明（`02_System_reference/02.06_Command_Reference/02.06.06.02.13_EQFS_-__EQuation_FileS_command_transfer.htm`）：

> The EQFS command provides the load/save operations required by the editor tools for loading/saving the equation based testing files from/to temporary files.

### 9. 多端口 timing specification

**GUI → Select Specification / Select Port**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.02.01_Verifying_a_multiport_timing_setup.htm`）：

> Select a specification: click the menu Select > Select Specification ... The Select Specification window is displayed. In this window you select a specification.

**文件 → `SPECIFICATION` 块**（`02_System_reference/02.06_Command_Reference/02.06.06.01.05.03_Multiport_timing_specifications.htm`）：

> In contrast to a single-port setup, a multiport timing specification is identified by a name, not a pair of numbers.

**L1 → `SPCP?`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.26_SPCP__-__SPeCification_Port_list.htm`）：

> The SPCP? (SPeCification Port list) query displays the ports to which a multiport specification applies.

**L2 → `SPECIFICATION` 容器**（`02_System_reference/02.07_Test_Method_Reference/02.07.04.01.232_SPECIFICATION.htm`）：

> The SPECIFICATION API accesses the data container holding the contents of an existing specification, which is used in the timing setup of the multi-port testing.

**L3 → `isMultiportTiming()`**（`02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.22_TestsuiteProxy.isMultiportTiming.htm`）：

> This function queries whether the timing set in use is multi-port timing.

### 10. 下载到 firmware

**GUI → `Shell > Download`**（`01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.04.02_Setting_up_the_wavetables.htm`）：

> In the Wavetable Editor screen, select Shell > Download to download the settings to the test system.

**L1 → `EQSP` 二进制下载**（`02_System_reference/02.06_Command_Reference/02.06.06.02.14_EQSP__EQSP__-__EQuation_SPecification_transfer.htm`）：

> The EQSP command downloads an equation based collection of setup data (for example, wavetables or equation sets) in binary format to firmware.

### 11. 选 primary timing

**GUI → Test suites page 的 primary sets**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.06_Editing_a_test_suite_in_the_Flow_Data_Editor.htm`）：

> On the Test suites page, you can edit the test suite name, the primary sets, and the test setup

> In this window, select a timing setup from the Specification list and the Timing set list.

**L1 → `SPRM`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.28_SPRM__SPRM__-__Set_PRiMary_sets.htm`）：

> The SPRM (Set PRiMary sets) command is used to define and change the primary sets in a test suite or a test that is defined in a user procedure.

> The primary sets include:
>
> A timing equation set and spec set (equation based testing)
>
> A multi-port specification (in a multiport setup)
>
> A waveform set (non-equation based testing)
>
> A timing set, or (in a multiport setup) a timing set list

`APRM` 负责把 `SPRM` 告知 firmware 的 primary sets 激活到硬件（`02_System_reference/02.06_Command_Reference/02.06.06.02.01_APRM_-__Activate_PRiMary_sets.htm`）：

> The APRM command activates primary sets in the hardware which were made known to the firmware by the SPRM (Set PRiMary sets).

**L2 → `Primary.timing(...)`**（`02_System_reference/02.07_Test_Method_Reference/02.07.04.01.249_TIMING_SPEC.htm`）：

> To define a spec set of an equation set as the primary, execute the PRIMARY_STATUS API member function timing() for the corresponding TIMING_SPEC API's class object.

**L3 → `setEquationBasedTiming()`**（`02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.26_TestsuiteProxy.setEquationBasedTiming.htm`）：

> This function sets the equation based timing for the test suite.

### 12. 读取 test suite 当前 timing

**GUI → Test suites page 的 timing 单元格**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.06_Editing_a_test_suite_in_the_Flow_Data_Editor.htm`）：

> Double-click a timing setup cell (Eqn or Spec/Waveform Set or Set cells) and the cell becomes editable

**L1 → `SPRM?`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.28_SPRM__SPRM__-__Set_PRiMary_sets.htm`）：`SPRM?` 返回同一组 primary sets，例如：

```
> SPRM?
< SPRM "spec_ClockP_P1_P2",2,101002,101003
```

**L2 → `getTiming()` / `getTimingSpec()`**（`02_System_reference/02.07_Test_Method_Reference/02.07.04.01.167_PRIMARY_STATUS_-__Primary.htm`）：

> This member function returns the currently defined primary timing set number.

> This member function returns the TIMING_SPEC API's class object that represents the currently defined primary timing equation and spec set numbers and the spec values.

**L3 → `getTimingEquation()` / `getTimingSet()` / `getTimingSpec()`**（`02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.18`–`.20`）：

> This function gets the timing equation used in the test suite.

> This function gets the timing set used in the test suite.

> This function gets the timing spec used in the test suite.

### 13. 测试中切 timing set

**L1 → `CTIM`**（`02_System_reference/02.06_Command_Reference/02.06.07.01.08.03.01_Changing_the_timing_set__CTIM.htm`）：

> The CTIM (Change TIMing) instruction allows you to change the timing set during a test by specifying a new timing set number.

### 14. 运行期改 spec 值

**GUI 与 L1 同句对应**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.12.05_Changing_spec_values_at_run_time.htm`）：

> Level and timing spec values can change at run time using the firmware command SVLR or in the New Assign Level Spec Wizard and New Assign Timing Spec Wizard windows in the Flow Sequence Editor.

**L2 → `TIMING_SPEC.change()`**（`02_System_reference/02.07_Test_Method_Reference/02.07.04.01.249_TIMING_SPEC.htm`）：

> This member function changes the value of the specified spec.

### 15. 校验 / 回读

**GUI → Performing Timing Checks**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.12_Performing_Timing_Checks.htm`）：

> The system has several features that let you check whether your new timing and tests that you've put together will actually be capable of executing.

**L1 → `VTIM?`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.37_VTIM__-__Verify_TIMing.htm`）：

> The VTIM? (Verify TIMing) query checks if the period and edge timing is the same for all the specified pins in one or all timing sets of a waveform set or equation set.

### 16. 文件级 load/save/merge

**GUI → Test Program Explorer / Setups page**（`01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.04.02_Setting_up_the_wavetables.htm`）：

> If necessary, save the Timing Setup again in the Test Program Explorer, as it will now be out of date.

（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.03_Selecting_setup_files.htm`）：

> For example, to edit the timing setup file, on the Setups page, right-click the timing file and select Open Timing Setup.

**文件 → timing 文件与 master file**（`02_System_reference/02.06_Command_Reference/02.06.06.01.05_Defining_the_timing_specification.htm`）：

> The timing specification file can be found here: `<device_folder>/timing`.

（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.04.05.01_Master_file_format_for_timing_setup.htm`）：

> The first line of a timing master file must be
>
> hp93000,timing_master_file,0.1

**L1 → `EQFS` / `EQSP?`**（`02_System_reference/02.06_Command_Reference/02.06.06.02.13_EQFS_-__EQuation_FileS_command_transfer.htm`）：

> The EQFS command provides the load/save operations required by the editor tools for loading/saving the equation based testing files from/to temporary files.

（`02_System_reference/02.06_Command_Reference/02.06.06.02.14_EQSP__EQSP__-__EQuation_SPecification_transfer.htm`）：

> The EQSP? query is used by the test program explorer to generate and save setup files.

**L3 → `DataManager(dm_timing, ...)`**（`02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm`）：

> This procedure allows access from within a program to the SmarTest Test Program Explorer (successor of the Data Manager). The programming interface is the mirror image of the interactive interface.

同一页 `Fid` 表把 `dm_timing` 描述为 `timing setup`，`Opc` 表把 `dm_load` 描述为 `replace current setup by file`、`dm_save` 为 `save current setup to file`。

### 17. 外部整包下载

**L3 → `DownloadTestprogram`**（`02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm`）：

> Downloading the test program involves downloading the test flow, the setup files and other components of the test program.

## ② 文档之间有链接

**本页没有只用 `②` 支撑的格子。**

- 种子 `01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.04.02_Setting_up_the_wavetables.htm`
  与 `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.06.01_Setting_up_the_wavetables.htm`
  是**同一篇文档的跨章重复投放**，正文逐句相同。本页只用种子作 GUI 侧原文，二者之间的互链不当作跨层证据。
- 种子的 `Related information` 链到 `01.07.01.04`（Waveform and timing sets）与 `02.08.04.34.06`（Using the Timing Setup Tool）。
  这类链接只说明「该去看那一篇」，**不证明等价**；本页未拿它填任何一格。
- `02.08.04.34.06.03` 链到 Spec Tool 页面、`02.06.06.01.05` 链到 `EQFS` / `EQSP`，
  都只作①引文的旁证，不单独构成②档。

## ③ 只有单侧材料的格子

以下逐条说明 `?` 的原因。**本页没有任何 `—` 格**：所有空白都是 `?`。

- **wavetable 的 L2 / L3**：文档只给 GUI、文件与 `EQSP` / `WFDS` 侧；本次未找到 C++ 侧创建 wavetable 的 API，也未找到只操作 wavetable 的外部接口。L3 的 `dm_timing` 只能整份 timing setup 文件级操作，见第 16 行。
- **equation set 的 L2 / L3**：同上；`TIMING_SPEC` 只访问已存在的 equation/spec set，不创建。
- **spec set 的 L2 / L3**：`TIMING_SPEC` 的开头限定为 “holding the contents of an existing timing equation and spec set”，因此创建侧本次未找到 L2/L3 入口。
- **period resolution 的 L2 / L3**：文档只给 GUI 的 “define your own period resolution” 与 L1 的 `CLKR` / `period_res`；本次未找到 test method API 或外部接口设置 period resolution。
- **period 的 L2 / L3**：本次未找到设置 period 的 C++ API 或外部命令；`PCLK` 只出现在 L1。
- **edge delay 的 L2 / L3**：本次未找到设置 edge delay 的 C++ API 或外部命令；`ETDS` 只出现在 L1。
- **mode context 的 L3**：`PRIMARY_STATUS.getModeContextName()` 能读当前 mode context，但本次未找到外部接口写 mode context。
- **timing specification 的 L2 / L3**：本次未找到组装或新建 timing specification 的 C++ / 外部入口；L3 只能按文件类型整份操作（第 16 行）。
- **下载到 firmware 的文件列**：文档描述的是 GUI 的 `Download` 与 L1 的 `EQSP` 二进制传输，没有把下载本身写成一种文件产物，故记 `?`。
- **下载到 firmware 的 L2 / L3**：本次未找到 timing 专用的 C++ 下载 API 或 HVM 命令；HVM 只有整份 test program 下载（第 17 行）。
- **选 primary timing 的文件列**：primary sets 是 test suite / testflow 的状态；本次未找到一篇文档说明它落到哪个具体文件。
- **读取当前 timing 的文件列**：同上。
- **`CTIM` 的 GUI / 文件 / L2 / L3**：`CTIM` 只作为 sequencer 指令出现在 `02.06.07.01.08.03.01`；本次未找到对应的 GUI 操作、文件产物、C++ API 或外部接口。`PRIMARY_STATUS` 文档另说明 `CTIM` 不改变 primary timing set 的定义，这是边界说明，不是等价物。
- **运行期改 spec 值的文件列**：`SVLR` 与 `TIMING_SPEC` 的文档都说明改的是运行值；`02.06.06.02.31` 的 CAUTION 写明 “changing spec values takes effect without changing the level or timing file!”。本页据此记 `?`，表示该动作没有文件产物，不升级为 `—`。
- **运行期改 spec 值的 L3**：`TestsuiteProxy` 的 timing 方法是选择 equation/spec/set 或 multiport timing，不是改 spec 数值；本次未找到运行时 spec 值的外部接口。
- **校验 / 回读的文件 / L2 / L3**：文档只给 GUI 的 checks 与 L1 的查询命令；本次未找到校验结果的落盘格式、C++ 校验 API 或外部校验接口。
- **外部整包下载的 GUI / 文件 / L1 / L2**：`DownloadTestprogram` 是 HVM 远程命令；本次未找到与之并列的 GUI 下载页、文件格式或 firmware 命令。

## 边界

**Test Suite Control API 只控制 test suite，不是 timing 定义入口**（`02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm`）：

> Test suite control API is used to directly control the test suites outside of the testflow tool. Only UTM-based test suites are supported with these APIs.

> They cannot be used in test method programming and also cannot be used in parallel with HVM API and BLC API by the same client process.

因此第 11–12 行的 L3 只表示「从外部选 / 读某个 test suite 的 timing」，不表示能从外部创建 wavetable、equation set 或 spec set。

**`dm_tdiag` 不是 `dm_timing`**（`02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm`）：`Fid` 表中 `dm_timing` 是 `timing setup`，`dm_tdiag` 是 `timing diagram`，不要把两者混用。

## 相关

- 单层细节：[[timing]]
- 格式样板：[[mapping-project]]
