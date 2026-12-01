---
type: mapping
title: 建工程 / Device / 目录结构 — 跨层映射
tags: [mapping, project, workspace, device, technology-file]
layer: n/a
stage: project
related:
  - "[[project]]"
sources:
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.04_SmarTest_workspaces.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.04.01_Creating_and_opening_a_workspace.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.01.01_Device_Technology_Directory.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.01.02_Technology_file_for_a_device.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02_Test_Program_Explorer.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.01.01_Loading_a_single_setup_component.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.01.02_Creating_a_new_single_setup_component.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.01.03_Changing_setup_data_and_saving_the_changes.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.04_Setup_Management_Tool.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.04.01_Concept_of_the_Setup_Management_Tool.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.04.03_Using_the_Setup_Management_Tool_from_the_Command_Line.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.08.02.01.01_Importing_a_device_into_your_workspace.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.08.02.01.02_Changing_the_device_in_the_Project_Explorer_view.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.08.02.03_Device_Directories.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.08.02.04_SmarTest_lock_mechanism.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.10.03.02_Changing_the_device_with_the_Change_Device_button.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.10.03.03_Editing_technology_data.htm
  - 01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.01_Creating_a_new_device.htm
  - 01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.01.01_Device_directory_structure.htm
  - 01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.01.02_SmarTest_directory_structure.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.04_System_preparation_by_firmware_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.79_DMAS__DMAS__-__Define_Memory_Area_Size.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.90_DSCP__DSCP__-__Define_System_Control_Parameter.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.93_DTCP__DTCP__-__Define_Technology_Control_Parameters.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.345_RST_-__ReSeT.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.15_New_Device_wizard.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.01_Testflow_methodologies.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.07_Setups_page.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.01_ChangeDevice.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.12_ChangeDevice.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01_TestsuiteProxy.htm
  - 02_System_reference/02.15_SmartShell/02.15_SmartShell.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 建工程 / Device / 目录结构 — 跨层映射

> 同一件事在 GUI、文件、L1 命令、L2 API、L3 接口上各有说法。本页只负责把它们对齐；
> 单层的完整说明在 [[project]]，不在这里重复。

## 对照表

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 建 workspace | 启动时的 workspace 对话框；`File > Switch Workspace`（`01.01.04.01`） | workspace 目录，默认 `/home/<user>/workspace_<revision>`（`01.01.04`） | `?` | `?` | `?` |
| 建 device | New Device wizard：`93000 > Device > New Device`，或 `File > New Project > 93000 > New Device`（`01.07.01.01`） | device 目录 + 根下 `.technology`（`01.07.01.01.01`、`01.01.07.02.01.02`） | `?` | `?` | `?`（`ChangeDevice` 只切换，不创建） |
| 导入已有 device | `Import... > Existing Device/TestMethod into Workspace`（`01.01.08.02.01.01`） | workspace 里的 device 链接（不复制内容）；目标目录必须含 `.technology` | `?` | `?` | `?` |
| 切换 active device | Change Device wizard；或 Project Explorer 右键 `93000 > Change Device`（`01.01.10.03.02`、`01.01.08.02.01.02`） | `.device_inuse_soc@<hostname>`（`01.01.08.02.03`）；`lock_file`（`01.01.08.02.04`） | `DSCP`（切换 device 时自动调用，参数取自 `.technology`）（`02.06.02.02.90`） | `?` | `ChangeDevice`：TPI（`02.09.01.09.01`）/ HVM（`02.09.01.10.03.02.02.12`） |
| 改 `.technology` 参数 | Change Device wizard 的 Edit Device 页（`01.01.10.03.03`） | `.technology`（`01.01.07.02.01.02`） | `DSCP`；`DTCP` + `*RST`（仅 `testpoints` / `extended_dram_factor`）；回读 `DSCP?` / `DTCP?`（`02.06.02.02.90`、`.93`、`.345`） | `?` | `?` |
| 加载 / 新建 / 保存 setup component | Test Program Explorer（`01.01.07.02.02`；加载 `01.01.07.02.02.01.01`，新建 `.01.02`，保存 `.01.03`） | `configuration/`、`levels/`、`timing/`、`vectors/`、`testflow/`、`testmethod/` 等（完整 34 项见 [[project]] §2） | `?`（文档说这些文件内容就是 firmware 命令，但未给命令名） | `?` | `DataManager`：`dm_config` / `dm_level` / `dm_timing` / `dm_vector` / `dm_testflow` / `dm_testprog` / `dm_emap`（`02.09.01.09.02`） |
| 并行开发并合并 setup component | Setup Management Tool，集成在 Test Program Explorer 的 load/save 脚本里（`01.01.07.02.02.04`） | master file + 合并后的 tester setup file（`01.01.07.02.02.04.01`） | `?` | `?` | `smartest_mfh` 命令行（`assemble` / `split` / `assemble_all`）（`01.01.07.02.02.04.03`） |
| 下载 test program | `?` | test program + testflow + setup files（`02.09.01.10.03.02.02.20`） | `?` | `?` | `DownloadTestprogram`（HVM）（`02.09.01.10.03.02.02.20`） |
| 确认 device 已激活 / 上限一致 | Project Explorer 的 `(current device)`；Test Program Explorer 的 `*` / `[external]`（`01.01.08.02.01.02`、`01.01.07.02.02`） | `.technology`、`lock_file`、`.device_inuse_soc@<hostname>` | `DSCP?`、`DTCP?`、`DMAS? MFRE`（`02.06.02.02.90`、`.93`、`.79`） | `?` | `?` |

## 证据分档（逐格）

`①` = 文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，另一侧写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 建 workspace | ① | ① | ③ | ③ | ③ |
| 建 device | ① | ① | ③ | ③ | ③ |
| 导入已有 device | ① | ① | ③ | ③ | ③ |
| 切换 active device | ① | ① | ① | ③ | ① |
| 改 `.technology` | ① | ① | ① | ③ | ③ |
| setup component | ① | ① | ③ | ③ | ① |
| Setup Management Tool | ① | ① | ③ | ③ | ① |
| 下载 test program | ③ | ① | ③ | ③ | ① |
| 确认激活 / 上限 | ① | ① | ① | ③ | ③ |

**本页没有只用 `②` 支撑的格子。** 文档之间的链接（例如 `DSCP` 页链回 `.technology` 页、
New Device 页链到 `.technology` 页）只作为①的旁证；不靠链接单独填一格。

## ① 文档明说对应

**New Device wizard → `.technology`**（`01.07.01.01`）：

> The values you entered during this task are written to the Technology file for a device.

**Edit Device 页 → `.technology` → firmware 命令**（`01.01.07.02.01.02`）：

> Changes made in this window are saved in the .technology file and communicated immediately to the firmware using the DSCP (Define System Control Parameter) and other firmware commands.

> The parameters that are not present in the Change Device window can be changed permanently only by editing the .technology file directly. In this case, the DSCP command must be issued manually to define the new values to the firmware, or the device must be re-selected (which will reissue the DSCP command).

**切换 device → `DSCP` 自动调用，参数来自 `.technology`**（`02.06.02.02.90`）：

> DSCP is called every time you switch to another device. You can specify the parameter values of this call in the technology file (.technology), which is located in the main directory of every device.

**`DTCP` 只覆盖 `.technology` 的两个键**（`02.06.02.02.93`）：

> Currently, the only supported control parameters are testpoints and extended_dram_factor.

该页同时把这两个键链回 `.technology` 页的 `testpoints` / `extended_dram_factor` 行。

**导入 device = 建链接，不复制**（`01.01.08.02.01.01`）：

> Importing a device means that you create a link to your device directory. It does not copy the contents of your device directory to your workspace.

**`.device_inuse_soc@<hostname>` 记住上次的 device**（`01.01.08.02.03`）：

> Each time you use the system, a file called .device_inuse_soc@<hostname> is stored in your home directory. This file remembers which device you were using last, and sets a path to its device directory.

**`lock_file` 由「有写权限的用户使用 device」触发**（`01.01.08.02.04`）：

> If a device directory is being used by a user (normally the superuser) with write permission for that directory, then a lock file is created in the directory.

**`DataManager` 就是 Test Program Explorer 的程序接口**（`02.09.01.09.02`）：

> This procedure allows access from within a program to the SmarTest Test Program Explorer (successor of the Data Manager). The programming interface is the mirror image of the interactive interface.

同一页的 `Fid` 枚举把 `dm_config` / `dm_level` / `dm_timing` / `dm_vector` / `dm_testflow` / `dm_testprog` / `dm_emap` 分别对到 pin configuration、level、timing、vector、testflow、test program、error map 文件。

**`DownloadTestprogram` 下载的是整个 test program**（`02.09.01.10.03.02.02.20`）：

> Downloading the test program involves downloading the test flow, the setup files and other components of the test program.

**Setup Management Tool 的 master file → 单一 tester setup file**（`01.01.07.02.02.04.01`）：

> Therefore the Setup Management Tool must merge the subfiles listed in the master file into a single setup file before they can be downloaded into the tester memory and changed. The name of this setup file is also defined in the master file.

同一页说明 SmarTest 本身不支持这些组件的 master file 概念；工具在 Test Program Explorer 里只是 load/save 时被调用的脚本，也可从命令行调用（`01.01.07.02.02.04`、`.04.03`）。

## ③ 只有单侧材料的格子

- **建 workspace 的 L1 / L2 / L3**：文档只写 GUI 选择/切换与目录语义；本次未找到创建 workspace 的 firmware 命令、test method API 或外部控制接口。
- **建 device 的 L1 / L2 / L3**：文档只给 New Device wizard。`02.06.01.04` 的 `DSCP` 是建好 device 之后的系统准备，不是建目录；`ChangeDevice`（TPI/HVM）只切换已有 device；本次未找到 C++ 侧建 device API。
- **导入 device 的 L1 / L2 / L3**：只有 GUI 的 Import 路径与 workspace 链接语义。
- **`DSCP` / `DTCP` 的 L2 侧**：本次未找到 test method API 直接设定这些参数的入口；`FW_TASK` 是命令下发通道，不等于参数 API。
- **`.technology` 的 L3 侧**：`DataManager` 的 `Fid` 表里没有 `dm_device` / `dm_workspace`；本次未找到外部接口直接改 `.technology`。
- **setup component 的 L1 侧**：`01.01.07.02.01.01` 只说各子目录里的文件「containing firmware commands」，没给具体命令名，因此 L1 格写 `?`，不把某个命令猜进去。
- **下载 test program 的 GUI 侧**：文档只描述 HVM 远程命令；本次未找到「在哪个 GUI 页面点下载」的一句对应说明。
- **所有 L2 格**：本阶段没有找到 C++ test method API 侧的建工程入口。测试方法运行在已存在的 device 内（`02.07.09.04.01` 的 `Before you begin` 也把 setup files 列为前提）。

**本页没有任何 `—` 格。** 所有空白都是 `?`——「本页没找到证据」；
`schema-pages.md` §2.5 里 `—` 表示「这一层不存在这个对应物」，本页没有足够结论去写 `—`。

## 参数级对应：`.technology` 的 27 项

`01.01.07.02.01.02` 的参数表本身就把三列并排：文件键 ↔ Change Device wizard 字段 ↔ DSCP 参数。
按「有没有 L1 对应」分成四组（逐项默认值与规则见 [[project]] §3）：

| 组 | 数量 | 参数 |
|---|---|---|
| 有 DSCP 参数（8） | 8 | `device_cycles`→`device_cycle`、`dps_sets`→`dps_set`、`level_sets`→`level_set`、`m_sets`→`pmu_set`、`pdc_sets`→`devicecycle_set`、`period_res_precision`→`period_res_prec`、`timing_sets`→`timing_set`、`waveform_sets`→`waveform_set` |
| 有 DTCP 参数（2） | 2 | `testpoints`、`extended_dram_factor` |
| 只有 GUI 字段 + 文件键（15） | 15 | `check_compatibility_with_smart_scale`、`check_exa_scale_seq_restrictions`、`digital_default_result_area_size`、`enforce_smart_scale_dc_sync_compatibility`、`fast_bi_directional_capability`、`fast_transfer_buffer_size`、`himem`、`init_vectors_with_value`、`licensing_file`、`mset_program_memory_preallocation`、`optimized_multiport_memory_allocation`、`pulldown_in_level_set_0`、`pulldown_not_configured_pins`、`pretty_printed_analog`、`utility_lines_per_pogoblock` |
| 只有文件键（2） | 2 | `/dev_tech/cmos` 或 `/dev_tech/ecl`、`tester_model` |

**读法**：只有 10/27 项能在 L1 找到对应参数；其余 17 项只存在于 GUI 或文件里。
`digital_default_result_area_size` 虽无 DSCP/DTCP 参数，但可用 `DMAS? MFRE` 查询其占用（`02.06.02.02.79`、`01.01.07.02.01.02`）。

## 不写进本页的对应

- **SmartShell**：`02.15` 写明 `Introduced in SmarTest 8.2.5`，本 wiki 面向 7.10.3，不能作为本阶段的 L3 入口。
- **Test suite control API**：`02.09.01.14` 限定只控制 UTM test suite，且不能在 test method 编程中使用、不能与 HVM API 并行；`TestsuiteProxy` 的成员表里没有 device / workspace 相关成员（`02.09.01.14.02.01`）。
- **STILReader**：`03.14.07.03` 只说它能把一个 STIL 文件转换成完整 device 目录（pin configuration、levels、timing、vectors）；这是转换工具路径，不是 New Device wizard 路径，且文档没给接口层归属，故不进对照表。

## 相关

- 单层细节：[[project]]
- 下一段：[[pin]]
