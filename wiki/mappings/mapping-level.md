---
type: mapping
title: Level 电平配置 — 跨层映射
tags: [mapping, level, dc, dps, termination, equation-based]
layer: n/a
stage: level
related:
  - "[[level]]"
sources:
  - 01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.03_Setting_up_your_levels.htm
  - 01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.03.02_How_to_create_an_equation_set_using_the_Equation_editor.htm
  - 01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.03.03_Creating_new_specification_sets.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.04.03_Using_the_Setup_Management_Tool_from_the_Command_Line.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.04.04_Creating_a_level_master_file.htm
  - 02_System_reference/02.06_Command_Reference/02.06.04.02.01_DSCP__DSCP__-__Define_System_Control_Parameter.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.04.02.05_DPS_module.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.04.02.06_Level_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.04.02.07_IO_PINS_resources.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.04.02.09_Spec_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.04.03_Testing_with_equation_based_level_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.05.01_Create_a_fixed_level_set.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.05.05_Controlling_high-Z_behavior_of_digital_pins_while_the_sequencers_are_OFF.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.05.07_Example_of_a_Fixed_Level_Setup_File.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.01_APRM_-__Activate_PRiMary_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.02_CLMP__CLMP__-__CLaMP_level.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.05_DRLV__DRLV__-__DRive_LeVel.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.09_EQFS_-__EQuation_FileS_command_transfer.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.10_EQSP__EQSP__-__EQuation_SPecification_transfer.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.12_LSUS__LSUS__-__Level_Sets_USed.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.15_PSLV__PSLV__-__Power_Supply_LeVel.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.18_RCLV__RCLV__-__ReCeive_LeVel.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.21_SLDO_-__Switch_Level_and_Dps_Order.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.22_SPRM__SPRM__-__Set_PRiMary_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.24_SVLR__SVLR__-__Spec_VaLues_at_Runtime.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.25_TERM__TERM__-__TERMination_mode.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.08.03.02_Changing_the_level_set__CLEV.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.123_LevelSetSelector.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.124_LEVEL_SPEC.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.167_PRIMARY_STATUS_-__Primary.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.14.02_CCTchangeLevelSpec.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.77_FW_TASK.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.04.06_SetupLevelSet0.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.11.01.05.01_Level_equation_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.03.07.01_DPSPINS_resources.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.05_Level_setup_master_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.05.01_Master_file_format_for_level_setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.05.02_Editing_the_level_and_timing_subfiles.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.03.01_How_to_read_the_IO_Level_Setup_window.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.03.02_How_to_read_the_DPS_Setup_window.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04_Opening_and_using_the_Level_Setup_Tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.01_Setting_up_your_levels.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.06_How_to_set_the_driver_levels_for_single_ended_pins.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.08.01_Using_the_clamp_for_termination.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.09_How_to_set_the_comparator_thresholds_for_single-ended_pins.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.11_Working_with_level_sets_and_DPS_sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.11.01_Setting_switching_order_modes_of_level_sets_and_DPS_sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.06.01.01_To_set_the_power_supply_voltage_levels.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.30.02_General_Editing_Features_of_the_Spec_Tool.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.10_GetEQVariableValue.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.22_InsertEQVariableInCache.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.26_GetLevelProfile.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.02_Level_control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.02.01_StartLevel.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.05_TestsuiteProxy.getLevelEquation.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.06_TestsuiteProxy.getLevelSet.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.07_TestsuiteProxy.getLevelSpec.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.25_TestsuiteProxy.setEquationBasedLevel.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Level 电平配置 — 跨层映射

> 同一件电平配置在 GUI、文件、L1 命令、L2 API、L3 接口上各有说法。本页只对齐这五层；
> 每一层的完整语义在 [[level]]，不在这里重抄。
>
> 以下除标注「推断」「建议」外均为文档事实；本页不据文档推断机台行为，`verified` 全部为 `doc-only`。

## 对照表

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 定义 / 编辑 equation set | `Test Program Explorer` 双击 `Level` → `Select > Edit Equations`（NEdit）；`Shell > Generate Level/DPS`（`01.07.01.03.02`） | `levels` / `.lev`：首行 `hp93000,level,0.1`，内含 `EQNSET`/`SPECS`/`EQUATIONS`/`DPSPINS`/`LEVELSET`（`02.07.11.01.05.01`、`02.06.05.01.04.02.06`） | `EQFS`（editor 读写临时文件）、`EQSP`（equation 数据二进制传输）（`02.06.05.01.04.03`、`02.06.05.02.09`） | `?` | `?` |
| 把 equation 数据存入 setup 文件并下载 | `Shell > Download` / F8（`01.07.01.03.02`）；窗口改值一离开字段即生效（`02.08.04.14.04`） | setup 文件中的 `EQSP` 字符串参数（`02.08.04.14.02.05.02`） | `EQSP`（`02.06.05.02.10`） | `?` | `?` |
| 建 spec set / 给 spec 变量赋值 | `Select > Edit Specification` → Spec Tool；`Change > Create Specification`；`File > Download`（`01.07.01.03.03`、`02.08.04.14.04.01`） | level 文件的 `SPECSET n "desc"` 块（`02.06.05.01.04.02.09`） | `?` | `?` | `?` |
| Spec Tool 下载后在前端生效 | Spec Tool 的 download 按钮；或全局 disconnect/connect；或 Hardware view（`02.08.04.30.02`） | `?` | `APRM`（`02.08.04.30.02`） | `?` | `?` |
| equation-based 的电平 / 端接 / clamp setup 值 | Level Setup 的 `level [V] low`/`high`、`termination`、`clamp low/high` 列；或方程里的 `vil`/`vih`/`vol`/`voh`/`term`/`vcl`/`vch`（`02.08.04.14.04.06`、`02.08.04.14.04.08.01`、`02.08.04.14.04.09`、`02.08.04.14.03.01`） | `LEVELSET`/`PINS` 段的同名资源（`02.06.05.01.04.02.07`、`02.06.05.01.04.02.06`） | `?` | `?` | `?` |
| equation-based 运行时直接覆盖电平 / 端接 | Level Setup 窗口直接改 `level [V]` 列（离开字段即生效）（`02.08.04.14.04`） | `?`（文档明说只改 runtime，不改 setup 值） | `DRLV` / `RCLV` / `TERM` / `CLMP`（`02.06.05.02.05`、`.18`、`.25`、`.02`） | `?` | `?` |
| 设 DPS 电压 / 限流 / setup time | Level Setup 的 DPS 视图：`level [V]`、`current [A]`、`off cur.`、`Tsetup [ms]`（`02.08.04.14.06.01.01`、`02.08.04.14.03.02`） | `DPSPINS` 模块的 `vout`/`ilimit`/`offcurr`/`t_ms`（`02.06.05.01.04.02.05`、`02.08.04.14.02.03.07.01`） | `?` | `?` | `?` |
| fixed level setup 文件（7.4.1T 起停止支持，历史对应） | `?` | fixed level 文件，正文直接是 `PSLV`/`DRLV`/`RCLV`/`TERM` 行（`02.06.05.01.05.07`） | `LSUS` / `DRLV` / `RCLV` / `TERM` / `CLMP`；DPS 侧 `PSLV`（`02.06.05.01.05.01`、`02.06.05.02.15`） | `?` | `?` |
| 测试方法读取 / 修改当前 primary level | `Test Program Explorer` / `Spec Tool`（经 `FLUSH` 反映）（`02.07.04.01.167`） | `?` | `?` | `PRIMARY_STATUS`（`Primary` 的 `level()`/`getLevel()`/`getLevelSpec()`）（`02.07.04.01.167`） | `?` |
| 运行时改 spec 值 | Level Setup 窗口直接改电平值（离开字段即生效）（`02.08.04.14.04`） | `?`（文档明说不改 level/timing 文件） | `SVLR`（`02.06.05.02.24`） | `LEVEL_SPEC.change()` / `CCTchangeLevelSpec`（`02.07.04.01.124`、`02.07.04.01.14.02`） | `?` |
| 并行编辑：master file + 子文件 | Test Program Explorer 把 `levels` 另存为 `levels.mfh`（`01.01.07.02.02.04.04`） | `levels.mfh` + `eqnset_01.lev`/`eqnset_02.lev`/`levels`/`changelog.txt`/`GENERAL.lev`（`01.01.07.02.02.04.04`、`02.08.04.14.02.05.01`） | `EQSP`（合并子文件时重算字节数）（`02.08.04.14.02.05.02`） | `?` | `smartest_mfh`（`assemble`/`split`/`assemble_all`/`split_all`/`create`）（`01.01.07.02.02.04.03`） |
| level set 0 / 高阻状态 | `?` | 只能用 fixed level setup，不能写进 equation-based（`02.06.05.01.05.05`） | `TERM` / `CLMP` + `SQST BRK`（`02.06.05.01.05.05`） | `SetupLevelSet0`（`02.07.05.04.06`） | `?` |
| 切换 level set 的电压切换顺序 | `Edit > Set Level Switching Order`（SLDO 窗口）（`02.08.04.14.04.11.01`） | level master file 的 `GENERAL` 条目 → `GENERAL.lev`（`02.08.04.14.02.05.01`、`02.08.04.14.04.11.01`） | `SLDO`（`02.06.05.02.21`） | `FW_TASK` 下发 `SLDO`（`02.08.04.14.04.11.01`） | `?` |
| 测试套件层面指定 level equation/spec/set | testflow tool 的测试套件（`02.09.01.14`） | `?` | `?` | `?` | `TestsuiteProxy.getLevelEquation()` / `getLevelSpec()` / `getLevelSet()` / `setEquationBasedLevel()`（`02.09.01.14.02.01`） |
| 程序访问 level setup 文件 | Test Program Explorer（`02.09.01.09.02`） | level setup 文件（`dm_level`）（`02.09.01.09.02`） | `?` | `?` | `DataManager`（`02.09.01.09.02`） |
| 程序读 spec / equation 变量值 | `?` | `SPECS` 声明的 spec，或 `EQUATIONS` 左侧的 derived value（`02.09.01.09.10`） | `?` | `?` | `GetEQVariableValue()` / `InsertEQVariableInCache()`（`02.09.01.09.10`、`02.09.01.09.22`） |

## 证据分档（逐格）

`①` = 文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，另一侧写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 定义 / 编辑 equation set | ① | ① | ① | ③ | ③ |
| 存储为 EQSP 参数并下载 | ① | ① | ① | ③ | ③ |
| 建 spec set / 赋值 | ① | ① | ③ | ③ | ③ |
| Spec Tool 下载后前端生效 | ① | ③ | ① | ③ | ③ |
| equation-based setup 值 | ① | ① | ③ | ③ | ③ |
| equation-based 运行时覆盖 | ① | ③ | ① | ③ | ③ |
| DPS 设置 | ② | ② | ③ | ③ | ③ |
| fixed level setup 文件 | ③ | ① | ① | ③ | ③ |
| primary level（测试方法） | ① | ③ | ③ | ① | ③ |
| 运行时改 spec 值 | ① | ③ | ① | ① | ③ |
| master file + 子文件 | ① | ① | ① | ③ | ① |
| level set 0 / 高阻 | ③ | ① | ① | ① | ③ |
| 切换顺序 | ① | ① | ① | ① | ③ |
| 测试套件层面指定 level | ① | ③ | ③ | ③ | ① |
| 程序访问 level setup 文件 | ① | ① | ③ | ③ | ① |
| 程序读变量值 | ③ | ① | ③ | ③ | ① |

全表 16 行、80 格：`①` 39 格、`②` 2 格（DPS 行的 GUI 与文件）、`③` 39 格。
`③` 格在对照表里一律写 `?`；**没有任何 `—` 格**——本页找不到的对应都是「本页未找到证据」，
不是「这一层不存在该对应物」，所以不写 `—`。

## ① 文档明说对应

**Equation editor → `levels` 文件**（`01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.03.02_How_to_create_an_equation_set_using_the_Equation_editor.htm`）：

> "Right-click Levels. Click Save as. In the Enter or select new file name window type the file name (for example: levels)."

同一页给出 equation 内容的第一行写法：

> "In the first line, type: EQNSET 1 "NonSpecs""

**Level GUI 与 L1 命令是同一件事的两种入口**（`02_System_reference/02.06_Command_Reference/02.06.05.01.04.03_Testing_with_equation_based_level_sets.htm`）：

> "To run a test with equation based level sets you may either use the level GUIs or the following commands:"

该页随后把 `EQFS` 说成“editor tools 的 load/save”，把 `EQSP` 说成 equation 数据的二进制下载/回读。

**setup 文件里的 equation 数据就是 `EQSP` 的参数**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.05.02_Editing_the_level_and_timing_subfiles.htm`）：

> "Equation based level and timing setups are stored in the setup file as a string parameter of the EQSP firmware command, which serves to download the setup data to the tester."

**GUI 下载 = 写硬件**（`01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.03.02_How_to_create_an_equation_set_using_the_Equation_editor.htm`）：

> "On the menu, click Shell > Download"

> "Note Do not use the File > Save option of NEdit. In order to save your work you must first download the changed data, and then save them from the Test Program Explorer."

同一语义在 Level Setup 总述里更直接（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04_Opening_and_using_the_Level_Setup_Tool.htm`）：

> "whenever you edit a level value, your changes take effect in the hardware as soon as you exit the field that you are editing."

**Spec set 的 GUI 与文件是同一个模块**（`02_System_reference/02.06_Command_Reference/02.06.05.01.04.02.09_Spec_sets.htm`）：

> "To create a spec set and to specify or modify the values, use the Spec Tool."

> "Spec sets are not displayed in the equation editor. To see the module you would have to open the level file in an ASCII editor (for example, vi)."

**Spec Tool 的 download 只改后端，前端要 `APRM`**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.30.02_General_Editing_Features_of_the_Spec_Tool.htm`）：

> "The Spec Tool UI download changes levels or DPS sets inside the backend hardware, but not the frontend state. To apply the modifications to the frontend, the primaries need to be activated:"

> "or invoke the FW command APRM in the Firmware view tab."

**Level Setup 的列与 level equation 文件同源**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.06_How_to_set_the_driver_levels_for_single_ended_pins.htm`）：

> "To set the drive levels, you can also directly type the values in the level [V] low and high columns of the Level Setup window. However, this will result in the inconsistence between the setting in the Level Setup window and the content of the level equation file."

clamp 的同一句在 `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.08.01_Using_the_clamp_for_termination.htm`：

> "You can also directly set the clamp in the Level Setup window. [...] However, this will result in the inconsistence between the setting in the Level Setup window and the content of the level equation file."

**equation-based 下直接改电平只动 runtime**（`02_System_reference/02.06_Command_Reference/02.06.05.02.05_DRLV__DRLV__-__DRive_LeVel.htm`）：

> "In connection with equation based timing, note that DRLV only changes the runtime values, not the setup values specified in the level set."

`CLMP` 有同句（`02_System_reference/02.06_Command_Reference/02.06.05.02.02_CLMP__CLMP__-__CLaMP_level.htm`）：

> "In connection with equation based timing, note that CLMP only changes the runtime values, not the setup values specified in the level set."

**fixed level 文件正文就是 L1 命令**（`02_System_reference/02.06_Command_Reference/02.06.05.01.05.07_Example_of_a_Fixed_Level_Setup_File.htm`）：

> "The following example shows a levels file for a fixed level setup."

> "Note The support for fixed level setups is discontinued with SmarTest version 7.4.1T. We recommend using the Equation based level setup for all releases of SmarTest 7.2 or higher versions."

文件内容是 `hp93330,level,0.1` 加 `PSLV`/`DRLV`/`RCLV`/`TERM` 四行；同一组命令由 `02_System_reference/02.06_Command_Reference/02.06.05.01.05.01_Create_a_fixed_level_set.htm` 列出：

> "The commands associated with creating a level set are as follows:"

**`PRIMARY_STATUS` 改的就是当前的 level primaries，并经 `FLUSH` 反映到 UI**（`02_System_reference/02.07_Test_Method_Reference/02.07.04.01.167_PRIMARY_STATUS_-__Primary.htm`）：

> "The PRIMARY_STATUS API accesses the data container holding the current definitions of digital primaries (timing-related primaries, level-related primaries, and start label). These definitions can be changed using the member functions."

> "This is an option to reflect the changes on the user interface such as the Test Program Explorer and the Spec Tool."

**`SVLR` 与 `LEVEL_SPEC` 是同一类“运行时改 spec 值”的两层**（`02_System_reference/02.06_Command_Reference/02.06.05.02.24_SVLR__SVLR__-__Spec_VaLues_at_Runtime.htm`）：

> "The SVLR command sets a base (spec) variable to the supplied value and recalculates the timing or levels."

> "Never mix the LEVEL_SPEC or TIMING_SPEC API and firmware commands modifying values for other reasons than debugging purposes"

> "In both cases, changing spec values takes effect without changing the level or timing file!"

**另存为 `.mfh` 会生成 master file 与子文件**（`01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.04.04_Creating_a_level_master_file.htm`）：

> "Save the level setup file as file.mfh i.e levels.mfh"

> "As a result, you have created a levels master file levels.mfh that references the eqnset_01.lev and eqnset_02.lev."

**master file 的操作由 `smartest_mfh` 执行**（`01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.04.03_Using_the_Setup_Management_Tool_from_the_Command_Line.htm`）：

> "The program file of the Setup Management tool has the name smartest_mfh and is located in the directory /opt/hp93000/soc/com/SETUP_MAN."

该页的 `assemble`/`split`/`assemble_all`/`split_all`/`create` 选项说明里直接以 level tester file 举例。

**level set 0 只能 fixed 编程，L1 是 `TERM`/`CLMP`**（`02_System_reference/02.06_Command_Reference/02.06.05.01.05.05_Controlling_high-Z_behavior_of_digital_pins_while_the_sequencers_are_OFF.htm`）：

> "Programming of level set 0 is supported by the relevant firmware commands TERM and CLMP."

> "It cannot be defined in an equation based level setup. You must use a fixed level setup for this feature."

**L2 的 `SetupLevelSet0` 对的是同一个 level set 0**（`02_System_reference/02.07_Test_Method_Reference/02.07.05.04.06_SetupLevelSet0.htm`）：

> "This test method allows you to change the clamp settings and active load settings of level set 0 (high-z state)."

> "the currently selected primaries can be checked by executing the SPRM?-firmware command."

**切换顺序的 GUI、文件、L1、L2 由同一页串起来**（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.11.01_Setting_switching_order_modes_of_level_sets_and_DPS_sets.htm`）：

> "If you edit the settings in the level master file and save the file, the change will be saved in the GENERAL entry of the level master file."

> "If you want to apply different switching order modes during the execution of a testflow, execute firmware command "SLDO" by using FW_TASK API."

`GENERAL` 条目写的是 `GENERAL.lev`（`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.05.01_Master_file_format_for_level_setup.htm`）：

> "Automatically added when the level switching order was changed and saved. The level switching order is saved in the auto-generated file GENERAL.lev."

**`TestsuiteProxy` 控制的就是 testflow tool 里的测试套件**（`02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm`）：

> "Test suite control API is used to directly control the test suites outside of the testflow tool."

其 level 成员（`02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.25_TestsuiteProxy.setEquationBasedLevel.htm`）：

> "This function sets the equation based level information to the test suite."

**TPI `DataManager` 就是 Test Program Explorer 的程序接口，`dm_level` 指 level setup 文件**（`02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm`）：

> "This procedure allows access from within a program to the SmarTest Test Program Explorer (successor of the Data Manager). The programming interface is the mirror image of the interactive interface."

同页 `Fid` 表：`dm_level` — "level setup"。

**TPI 读的变量就来自 `SPECS` / `EQUATIONS`**（`02_System_reference/02.09_Test_Program_Management/02.09.01.09.10_GetEQVariableValue.htm`）：

> "A variable is either a specification (the name is listed in the SPECS section of an equation definition), or a derived value (the name appears left to an "=" sign in the EQUATIONS section)."

同页 `equation_system` 取 `TIMING_EQ_SYSTEM or LEVEL_EQ_SYSTEM`。

## ② 文档之间有链接

**只有 DPS 行用 `②` 支撑。** `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.03.02_How_to_read_the_DPS_Setup_window.htm` 在列出 GUI 的 `level [V]`、`current [A]`、`off cur.`、`Tsetup` 等列后写：

> "For details on the DPS settings, see [DPSPINS resources]"

链接只证明“该去看 `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.03.07.01_DPSPINS_resources.htm`”，**不证明** GUI 列与 `DPSPINS` 资源逐项相等；因此本行 GUI、文件两格都是 `②`，不是 `①`。

**已剔除的跨章重复投放（不作 `②` 证据）：**

- `01.07.01.03.02` 与 `02.08.04.14.04.03` 同名（How to create an equation set using the Equation editor），是同一篇的两个投放；本页只引前者。
- `01.07.01.03.01/.03/.04` 与 `02.08.04.14.04.02/.04/.05` 等是一批 Getting Started / Reference 的镜像；互链不算新证据。
- `02.06.05.01.01`–`.03` 与 `02.08.04.14.01` 下的概念页是跨章重复（[[level]] §概念页对照已注明）；它们之间的链接只作旁证。
- `02.06.05.02.09` 与 `02.06.02.02.108`、`02.06.05.02.10` 与 `02.06.02.02.109` 是同一篇命令页的不同投放；不把“命令页链自己”当 `②`。

## ③ 只有单侧材料的格子

**第 1 行（equation set）的 L2 / L3**：文档只写 equation 文件与 `EQFS`/`EQSP`；本次未找到写 equation set 的 MAPI 或外部接口。`LEVEL_SPEC` 只访问已有 set 的 spec 值，`TestsuiteProxy` 只指定已有名称，均不是“定义 equation set”。

**第 2 行（下载）的 L2 / L3**：`EQSP` 是 firmware 下载通道；本次未找到对应的 test method API 或外部下载接口。`PRIMARY_STATUS`/`FLUSH` 是把已定义值反映到硬件，不是把 equation 块送进 firmware。

**第 3 行（spec set）的 L1 / L2 / L3**：文档明说建 spec set 用 Spec Tool；本次未找到“建 SPECSET”的固件命令、MAPI 或外部接口。`LEVEL_SPEC`/`CCTchangeLevelSpec` 是改已有 spec 的值，不是创建 spec set。

**第 4 行的文件 / L2 / L3**：Spec Tool 的 download 语义只见于 `02.08.04.30.02` 与 `APRM`；未找到它直接写哪个文件、也未找到对应的 L2/L3 调用。

**第 5 行（equation-based setup 值）的 L1 / L2 / L3**：equation-based 的 setup 值由 `EQSP` 数据块整体携带（第 2 行），单条 `DRLV`/`RCLV`/`TERM`/`CLMP` 在 equation-based 下只改 runtime（第 6 行）；本次未找到逐资源的 setup 命令，也未找到直接写 `vil`/`vih` 的 L2/L3。**不是“没有命令”，而是命令语义不对应 setup 值。**

**第 6 行（运行时覆盖）的文件 / L2 / L3**：文档明说 `DRLV`/`CLMP` 不改 setup 值，也就不落 level 文件；本次未找到对应的 L2 API（`LEVEL_SPEC` 改的是 spec 变量，不是直接电平）或 L3 成员。

**第 7 行（DPS）的 L1 / L2 / L3**：`PSLV`/`PSSR` 是 DPS 命令，但文档没有一句把它们对到 `DPSPINS` 模块或 GUI 的 DPS 列；本次未找到 DPS 的 L2/L3 专用入口。此格写 `?`，不把 `PSLV` 猜进去。

**第 8 行（fixed）的 GUI / L2 / L3**：fixed level 文件示例只有文件与命令两侧；本次未找到 fixed 专用 GUI、MAPI 或外部接口。文档另写 fixed level setup 自 7.4.1T 停止支持（`02.06.05.01.05.07` 的 Note），本行只作历史对应。

**第 9 行（primary level）的文件 / L1 / L3**：`PRIMARY_STATUS` 文档只描述 L2 容器与 `FLUSH` 到 UI 的效果；本次未找到它写回哪个文件、也未找到对应的 `SPRM`/`APRM` 调用句或 L3 成员。`SPRM`/`APRM` 在 [[level]] 的 L1 章，不在本行强行并列。

**第 10 行（运行时改 spec）的文件 / L3**：`SVLR` 的 CAUTION 明说“不改 level or timing file”，所以文件格是 `?` 而不是某个文件；本次未找到写 spec 运行时值的 L3 成员（`GetEQVariableValue` 只读，`TestsuiteProxy` 只设名称）。

**第 11 行（master file）的 L2**：`smartest_mfh` 是命令行工具，不归 L2；本次未找到拆分/合并 master file 的 test method API。

**第 12 行（level set 0）的 GUI / L3**：level set 0 的编程只见于 fixed 命令与 `SetupLevelSet0`；Level Setup 窗口是否可编辑 set 0、以及外部接口如何设 set 0，本次未找到文档依据。

**第 13 行（切换顺序）的 L3**：`SLDO` 的 L2 入口明写 `FW_TASK`；本次未找到 TPI/HVM/Test Suite Control 侧的专用切换顺序成员。

**第 14 行（测试套件 level）的文件 / L1 / L2**：`TestsuiteProxy` 只接受 equation/spec/set 的名称字符串，文档未说它写哪个文件；L1/L2 侧本次未找到与“给测试套件指定 level 归属”同语义的入口。

**第 15 行（DataManager）的 L1 / L2**：`DataManager` 是 TPI 过程，文档只说它镜像 Test Program Explorer；本次未找到它调用的具体固件命令或 MAPI 成员。

**第 16 行（读变量）的 GUI / L1 / L2**：`GetEQVariableValue` 是 TPI 例程；本次未找到对应的 GUI 读值入口、固件查询命令或 MAPI 等价物。`SVLR?` 能查 runtime 值，但文档没有把它对到 TPI 的缓存变量。

## 不写进本页的对应

- **`GetLevelProfile`（HVM）**：返回 application model 中某个 level 的变量名/值，类型是 `WAFER_LEVEL`/`DEVICE_LEVEL`/`CUSTOM_LEVEL`，不是引脚电压 level（`02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.26_GetLevelProfile.htm`）。
- **BLC `StartLevel()`/`LoopLevel()`/`CompleteLevel()`**：维护 application model 文件的 level 结构并发 `AppModelLevelStartEventType`/`LEVEL_STARTED` 事件，同样不是电压 level（`02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.02_Level_control_API.htm`、`02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.02.01_StartLevel.htm`）。
- **`LevelSetSelector`**：只给 `DIGITAL_OFFSET_SEARCH_TASK`/`PINS` 指认 level set，不设电平值；属于 offset search，不属于 level setup（`02_System_reference/02.07_Test_Method_Reference/02.07.04.01.123_LevelSetSelector.htm`）。
- **`CLEV`**：sequencer 指令，在向量执行中切 level set；归 pattern 阶段的运行时切换，不作为本页的 setup 对应物（`02_System_reference/02.06_Command_Reference/02.06.07.01.08.03.02_Changing_the_level_set__CLEV.htm`）。
- **SmartShell**：`02.15` 明写 `Introduced in SmarTest 8.2.5`，本 wiki 面向 7.10.3，不作为 L3 入口。
- **`DSCP`**：只定义 level set / DPS set 的最大数量与 Sequencer Memory（`02_System_reference/02.06_Command_Reference/02.06.04.02.01_DSCP__DSCP__-__Define_System_Control_Parameter.htm`），是容量前提，不是电平值入口。

**没有参数级对应表。** 本阶段没有 project 的 `.technology` 那样“参数名 ↔ GUI 字段 ↔ 命令参数”三列并排的逐项表；`vil`/`vih`/`vol`/`voh`/`term`/`vcl`/`vch` 等资源的完整清单与语义见 [[level]] §L1 的 IO PINS resources 与 §涉及对象，本页不复制。

## 相关

- 单层细节：[[level]]
- 格式样板：[[mapping-project]]
