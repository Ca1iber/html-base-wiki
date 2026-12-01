---
type: mapping
title: Testflow 组装 — 跨层映射
tags: [mapping, testflow, testflow-file, testflow-master-file, test-suite, bin, multibin, flag, hre]
layer: n/a
stage: testflow
related:
  - "[[testflow]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32_Testflow_Tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.02_Flow_control_nodes.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.01_Alphabetical_list_of_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.02_Testflow_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.03_Testflow_flags_for_data_logging.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.04_Test_suite_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.05_Site_control_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.01_Opening_the_Testflow_Tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.02_Creating_a_testflow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.03_Selecting_setup_files.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.04_Inserting_a_test_suite_into_the_testflow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.04.03_Creating_a_floating_test_suite.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.04.03.01_Connecting_a_floating_test_suite_to_the_testflow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.05_Inserting_a_bin_into_the_testflow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.12.01_Defining_variables.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.12.03_Assigning_values_to_variables.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.12.04_Assigning_a_level_or_timing_spec_value.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.12.05_Changing_spec_values_at_run_time.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.15_Importing_a_testflow_from_a_CSV_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.16_Exporting_a_testflow_to_a_CSV_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.03_Running_a_testflow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.04.01_Single_step_testflow_debugging.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.05_Merging_the_testflows.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.06_Hardware_Response_Emulator.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.06.02_Using_hardware_response_files_for_execution.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.06.03_Hardware_response_files.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.01_Test_Suites_page.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.06_Flags_page.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.07_Setups_page.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.08_Information_page.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.04_Testflow_Properties_view.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.05_Testflow_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.06_Testflow_master_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.06.01_Top-level_control_structures.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.27_Site_Control_Window.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.01.05_Loading_a_testflow_and_all_setup_components.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.07.02.02.04.03_Using_the_Setup_Management_Tool_from_the_Command_Line.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.16_PACT__PACT__-__Parallel_ACTivities_control.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.02.24_SVLR__SVLR__-__Spec_VaLues_at_Runtime.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.08.05_Setting_Testflow_Variables.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.80_GET_BIN.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.91_GET_MULTIBIN.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.124_LEVEL_SPEC.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.188_RESET_MULTIBIN.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.212_SET_MULTIBIN.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.216_SET_SYSTEM_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.217_SET_TESTFLOW_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.219_SET_TESTSUITE_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.94_GET_SYSTEM_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.96_GET_TESTFLOW_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.100_GET_TESTSUITE_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.249_TIMING_SPEC.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.02.05.02.36_GET_TEST_INFO.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05_Command_Set_Programming_Interface.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04_Miscellaneous.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.01_Test_suite_Flag.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.02_Testflow_Flag.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.03_System_Flag.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.20_Execute_a_TestFlow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.34_Set_multibin.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09_TPI_Program_Routines.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.12_GetLoadedTestflowName.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.17_GetTestflowRevisionInfo.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.19_DownloadTestflow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.22_ExecTestflow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.30_LoadTestflowSync.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.06_Synchronous_testflow_execution_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.06.01_DownloadTestflowSync.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.06.02_ExecuteTestflowSync.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.12.03_GetTestflowInformation.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.01_How_to_use_the_test_suite_control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02_Test_suite_control_API_reference.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01_TestsuiteProxy.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.02_TestsuiteProxy.executeActiveSites.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.17_TestsuiteProxy.getTestsuiteFlag.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.33_TestsuiteProxy.setTestsuiteFlag.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.08_createFloatingTestsuite.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.14_setActiveSites.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Testflow 组装 — 跨层映射

> 本页只列同一件事在 GUI、文件、L1、L2、L3 上分别怎么表达；单层的完整说明在 [[testflow]]，不在这里重复。

**读法与边界**

- `?` = 本页没找到证据；`—` = 这一层不存在这个对应物。**本页没有 `—` 格**：没有一条材料能证明某一层在结构上不可能有对应物（理由见 §③）。
- 文件列的 testflow 文件语句（`run()`、`stop_bin` 等）放在「文件」列，不放进「L1 命令」列。[[testflow]] §L1 的判断是「testflow 文件/母文件的语句集是 L1 覆盖对象」，同时该页也明确 `02.06` 下没有 testflow 专属命令子树；映射到「固件命令」这一列时，只有 `SVLR`、`PACT` 两条散落命令有值，其余写 `?`。
- `verified: doc-only`。本页不据文档推断机台行为。

## 对照表

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 新建 testflow | Test Program Explorer 右键 testflow → `New`，填名字后 `Finish`（`02.08.04.32.02.01.02`） | 新文件落在 `<device_directory>/testflow`，目录不可编辑（`02.08.04.32.02.01.02`、`02.08.04.32.03.05`） | `?` | `?` | `?` |
| 打开 / 加载 testflow | 双击 Test Program Explorer 里的 testflow；或右键 `Load...` 再 `Load All Setups`（`02.08.04.32.02.01.01`、`01.01.07.02.02.01.05`） | testflow 文件在 `<device_dir>/testflow`；`context` 段引用各 setup 文件（`02.08.04.32.03.05`） | `?` | `?` | `LoadTestflowSync`（HVM，对应 testflow load，不含 setup 下载；`02.09.01.10.03.02.02.30`） |
| 插入 test suite | Flow Sequence Editor 插入点 → Palette `Run Test` / `Run and Branch`；或先在 Test Suites 页建 floating suite 再接入（`02.08.04.32.02.01.04`、`02.08.04.32.02.01.04.03`、`02.08.04.32.02.01.04.03.01`） | `test_flow` 段 `run(<test_suite>)` / `run_and_branch(<test_suite>) then ... else ...`；suite 定义在 `test_suites` 段（`02.08.04.32.03.05`） | `?` | `?` | `?` |
| 插入 flow control 节点 | Palette 的 `if ... then` / `repeat ... until` / `while ... do` / `for ... do`（`02.08.04.32.01.02.02`） | `test_flow` 段的 `if` / `while` / `for` / `repeat` 语句（`02.08.04.32.03.05`） | `?` | `?` | `?` |
| 插入 bin / multibin，运行期选 bin | Palette `goodbin` / `badbin`；multibin 由 floating bin + `Multi Bin` 组成（`02.08.04.32.02.01.05`） | `binning` 段 `otherwise bin...`；`test_flow` 段 `stop_bin(...)`（`02.08.04.32.03.05`） | `?` | `SET_MULTIBIN`（写）、`GET_MULTIBIN` / `RESET_MULTIBIN` / `GET_BIN`（读）（`02.07.04.01.212`、`02.07.04.01.91`、`02.07.04.01.188`、`02.07.04.01.80`） | `SetMultiBin` / `SetMultiBinOfSite`（CPI，`02.09.01.08.05.04.34`） |
| 定义 / 赋值 testflow 变量 | Variables 页 `Add Variable`；或 Assign Value 节点（`02.08.04.32.02.01.12.01`、`02.08.04.32.02.01.12.03`） | `declarations` 段 `@<var_name> = <expression>` / `@<var_name> = <string>`（`02.08.04.32.03.05`） | `?` | `SET_USER_FLAG` / `SET_USER_DOUBLE` / `SET_USER_STRING`（`02.07.03.08.05`） | `?` |
| 设置 testflow / test suite / site flag | Flags 页；Test Suites 页或 Properties view 的 flag 区（`02.08.04.32.03.01.06`、`02.08.04.32.03.04`） | testflow / system flags 在 `flags` 段；test suite / site control flags 在 `test_suites` 段（`02.08.04.32.01.02.07.02`、`.03`、`.04`、`.05`） | `?` | `SET_TESTFLOW_FLAG`、`SET_SYSTEM_FLAG`、`SET_TESTSUITE_FLAG`（`02.07.04.01.217`、`02.07.04.01.216`、`02.07.04.01.219`） | `SetTestflowFlag`（CPI）、`TestsuiteProxy.setTestsuiteFlag`（`02.09.01.08.05.04.02`、`02.09.01.14.02.01.33`） |
| 选择 / 加载 primary setup 文件 | Flow Data Editor → Setups 页逐项选文件；右键 `Load All Setups` 或单项 `Load`（`02.08.04.32.03.01.07`、`02.08.04.32.02.01.03`） | `context` 段 `context_config_file` / `context_levels_file` / `context_timing_file` 等（`02.08.04.32.03.05`） | `?` | `?` | `?` |
| 运行 testflow | `Run > Run configurations` → `Testflow (Full)` / `(Selection)` / `(User Defined)`；可设 loop（`02.08.04.32.02.03`） | `?` | `?` | `?` | `ExecTestFlow` / `ExecTestFlowSync`（CPI，`02.09.01.08.05.04.20`）；HVM `ExecTestflow`（`02.09.01.10.03.02.02.22`） |
| 单步调试 | Debug view 的 `Suspend` / `Step Over` / `Resume` / `Terminate`（`02.08.04.32.02.04.01`） | `?` | `?` | `?` | `?` |
| 离线验证执行流（HRE） | Run 对话框 Response Emulator 区 `Enable` + Import / Store mode（`02.08.04.32.02.06`、`02.08.04.32.02.06.02`） | hardware response files，文件名 `Testsuite;MAPI; call#; site#`（`02.08.04.32.02.06.03`） | `?` | `?` | `ExecTestFlowImport` / `ExecTestFlowSyncImport` / `ExecTestFlowStore`（CPI，`02.09.01.08.05.04.20`） |
| 合并 testflow | Test Program Explorer 右键 target → `Open testflow to merge`；在 source 里复制元素粘贴到 target（`02.08.04.32.02.05`） | `?` | `?` | `?` | `?` |
| 导入 / 导出 CSV | Test Program Explorer 右键 testflow → `Import` / `Export`（`02.08.04.32.02.01.15`、`02.08.04.32.02.01.16`） | CSV 文件，含 `$,Testsuites` 等九段（`02.08.04.32.02.01.16`） | `?` | `?` | `?` |
| 拆分 / 组装 testflow 母文件 | `?` | `.mfh` 母文件 + `group_<name>.tfl` 子文件；`GROUP` / `information` / `flags` / `bins` / `setup` / `VAR`（`02.08.04.32.03.06`、`02.08.04.32.03.06.01`） | `?` | `?` | `smartest_mfh assemble / split / assemble_all / split_all / create`，`file_type` 可为 `testflow`（`01.01.07.02.02.04.03`） |
| 下载 testflow | `?` | testflow + 其使用的全部 setup 文件（`02.09.01.10.03.02.02.19`） | `?` | `?` | `DownloadTestflow`（HVM，`02.09.01.10.03.02.02.19`）、`DownloadTestflowSync`（BLC，`02.09.01.11.03.06.01`） |
| 查询 testflow 身份 / 版本信息 | Flow Data Editor → Information 页（`02.08.04.32.03.01.08`） | `information` 段 `description` / `device_name` / `device_revision` / `test_revision`（`02.08.04.32.03.05`） | `?` | `?` | `GetTestflowInformation`（BLC，`02.09.01.11.03.12.03`）、`GetTestflowRevisionInfo` / `GetLoadedTestflowName`（TPI，`02.09.01.09.17`、`02.09.01.09.12`）、`GET_TEST_INFO`（application model，`02.09.01.02.05.02.36`） |
| 运行期改 level / timing spec 值 | Palette `assign level value` / `assign timing value`，填 equation set、spec set、变量与值（`02.08.04.32.02.01.12.04`、`02.08.04.32.02.01.12.05`） | `?` | `SVLR` / `SVLR?`（`02.06.05.02.24`） | `LEVEL_SPEC` / `TIMING_SPEC`（`02.07.04.01.124`、`02.07.04.01.249`） | `?` |
| 控制 site 执行 | Properties view 的 `Site Control`（PARALLEL / SERIAL / SEMIPARALLEL / OTHER / UNDEF）；`93000 > System > Site Control` 窗口（`02.08.04.32.03.04`、`02.08.04.27`） | `test_suites` 段 `site_match` / `site_control = "<site_control_info>"`（`02.08.04.32.03.05`、`02.08.04.32.01.02.07.05`） | `PACT` / `PACT?`（`02.06.03.02.16`） | `?` | `setActiveSites`（Test Suite Control，只改 active sites，`02.09.01.14.02.14`） |
| 外部创建 / 删除 / 执行 floating suite | Test Suites 页 `Add Test Suite` / `Add Special Test Suite`（`02.08.04.32.03.01.01`、`02.08.04.32.02.01.04.03`） | `?` | `?` | `?` | `createFloatingTestsuite` / `deleteFloatingTestsuite`；`executeActiveSites` / `executeSiteInFocus`（`02.09.01.14.02.08`、`02.09.01.14.02.01.02`） |

> **testflow 语句的列归属**：[[testflow]] 把 testflow 文件/母文件的语句集当作 L1 的覆盖对象
> （该页明说这是它的判断，不是文档称其为 L1）；本表把语句放在「文件」列，
> L1 列只收真正的固件命令（`SVLR` / `PACT`）。两处口径不同，在此并列说明。

## 证据分档（逐格）

`①` = 文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，另一侧写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 新建 testflow | ① | ① | ③ | ③ | ③ |
| 打开 / 加载 testflow | ① | ① | ③ | ③ | ① |
| 插入 test suite | ① | ① | ③ | ③ | ③ |
| 插入 flow control 节点 | ① | ① | ③ | ③ | ③ |
| 插入 bin / multibin，运行期选 bin | ① | ① | ③ | ① | ① |
| 定义 / 赋值 testflow 变量 | ① | ① | ③ | ① | ③ |
| 设置 testflow / test suite / site flag | ① | ① | ③ | ① | ① |
| 选择 / 加载 primary setup 文件 | ① | ① | ③ | ③ | ③ |
| 运行 testflow | ① | ③ | ③ | ③ | ① |
| 单步调试 | ① | ③ | ③ | ③ | ③ |
| 离线验证执行流（HRE） | ① | ① | ③ | ③ | ① |
| 合并 testflow | ① | ③ | ③ | ③ | ③ |
| 导入 / 导出 CSV | ① | ① | ③ | ③ | ③ |
| 拆分 / 组装 testflow 母文件 | ③ | ① | ③ | ③ | ① |
| 下载 testflow | ③ | ① | ③ | ③ | ① |
| 查询 testflow 身份 / 版本信息 | ① | ① | ③ | ③ | ① |
| 运行期改 level / timing spec 值 | ① | ③ | ① | ① | ③ |
| 控制 site 执行 | ① | ① | ① | ③ | ① |
| 外部创建 / 删除 / 执行 floating suite | ① | ③ | ③ | ③ | ① |

**本页没有只用 `②` 支撑的格子。**

**文件列 ① 的依据**：`02.08.04.32.03.05` 有一句总述（见 §①）证明「Testflow Tool 的数据写入 testflow 文件」；具体段落/语句名由同篇 BNF 给出。文档没有逐节点写「哪个 GUI 节点存成哪条语句」，节点名与语句名的对齐是按同名对象做的（**推断**）；「数据落在该文件」本身是文档事实。

## ① 文档明说对应

**工具数据落在 testflow 文件（所有 file 格的总依据）**（`02.08.04.32.03.05`）：

> The testflow tool stores the data in the testflow file located in the directory
> <device_dir>/testflow

同篇还说明该文件可直接用文本编辑器改，但推荐只用 Testflow Tool：

> Since the testflow file is a text file, you can change parameters directly using a
> text editor. However, we recommend changing the settings only by the Testflow Tool of the SmarTest Work Center.

**新建 testflow → 自动落到 `device_directory/testflow`**（`02.08.04.32.02.01.02`）：

> In the Test Program Explorer view, right-click the testflow item and select
> New.

> The directory of the testflow file is automatically set to
> device_directory/testflow and uneditable.

**打开 Testflow Tool / 加载全部 setup**（`02.08.04.32.02.01.01`、`01.01.07.02.02.01.05`）：

> To open the Testflow Tool, in the Test Program Explorer view, double-click the testflow
> item.

> In the Test Program Explorer highlight the Test Flow item, right-click and select
> Load All Setups.

**`LoadTestflowSync` 与 GUI 的 load 是同一操作**（`02.09.01.10.03.02.02.30`）：

> It is similar to the test flow load operation on the graphic user interface.

同篇说明它不下载 setups、可指定替代 setup 元素：

> LoadTestflowSync does not download the setups in the test flow to
> SmarTest.

**插入 test suite 的 GUI 入口**（`02.08.04.32.02.01.04`）：

> In the Flow Sequence Editor, click an insertion point to highlight it. The point becomes
> red.

> On the Palette, click Run Test (or Run and
> Branch) according to your requirement.

**`test_flow` 段的执行语句**（`02.08.04.32.03.05`，BNF 原文）：

```
<statement> := {<assignment> |
run(<test_suite>) |
run_and_branch(<test_suite>)
then <statement> [else <statement>] |
print(<print_expression>) |
print_dl(<print_expression>) |
if <expression> then <statement>
[else <statement>] |
while <expression> do <statement> |
for <assignment>;<expression>;<assignment>;
do <statement> |
repeat <statement>; until <expression> |
'{' <statement> [;<statement>]... '}'
[[<compound_state>],
[<compound_label>],
[<compound_description>]] |
stop_bin1)(<major_bin>, <minor_bin>, , <good_flag>,
<reprobe_flag>, <color>, <physical_bin>
[, <over_on_flag>]);}
```

**Flow control 节点就是条件分支与循环**（`02.08.04.32.01.02.02`）：

> Flow control nodes represent conditional branches and loops in the testflow.

同篇说明 flow control 节点是插进 testflow 的（`02.08.04.32.01.02.02`）：

> When you
> insert any of the flow control nodes, the appropriate dialog window appears in which you state the
> conditions

**插入 bin 的 GUI 与文件语句**（`02.08.04.32.02.01.05`）：

> In the Flow Sequence Editor, select an insertion point where you want to insert a bin and
> click goodbin or badbin on the Palette.

文件侧（`02.08.04.32.03.05`，BNF 原文）：

```
stop_bin1)(<major_bin>, <minor_bin>, , <good_flag>,
<reprobe_flag>, <color>, <physical_bin>
[, <over_on_flag>]);}
```

**运行期选 multibin：GUI 要求 ↔ L2 API**（`02.07.04.01.212`）：

> A multibin icon inserted in the fail branch of the test suite, see the Multibin
> section in Inserting a bin into the testflow.

> This API is used to set the multi-bin information of the testflow.

读 / 复位同族（`02.07.04.01.91`、`02.07.04.01.188`、`02.07.04.01.80`）：

> Gets the software bin number and hardware bin number of the multibin.

> Resets the multibin information of the testflow.

> This API retrieves the bin information.

**CPI 的 `SetMultiBin` 也是对着 multibin 节点**（`02.09.01.08.05.04.34`）：

> These functions set the software bin number and hardware bin number for the
> multibin. When a device reaches a multibin node in the testflow, it will be binned to the bin
> specified by this function or to the otherwise bin if the bin is not found.

**变量：GUI 页 → 文件 `declarations` → L2 变量 API**（`02.08.04.32.02.01.12.01`、`02.08.04.32.02.01.12.03`、`02.08.04.32.03.05`、`02.07.03.08.05`）：

> You must create a variable on the Variables page before using it in the
> testflow.

> Use Assign Value nodes in the testflow (described below). This changes the current value of
> a variable.

文件侧（BNF 原文）：

```
<declaration> := {@<var_name> = <expression> |
@<var_name> = <string> }
```

L2 侧：

> To set the testflow variables such as user flags, string variables, and double
> variables, you can use the following APIs:

**Flag：GUI 名 ↔ 文件关键字 ↔ API 值**（`02.08.04.32.01.02.07.01`）：

> The upper value is the name that is shown in the Flags page or in
> the Test suite properties view of the Testflow Tool.

> The lower value is the keyword as it is stored in the Testflow file.

> These values correspond to 1 and 0 in
> the testflow file or APIs.

四类 flag 的文件段落也逐条写明（`02.08.04.32.01.02.07.02`、`.03`、`.04`、`.05`）：

> The testflow flags are stored in the flags section of the Testflow file.

> The data logging flags are stored in the flags section of the Testflow file.

> The test suite flags are stored in the test_suites section of the
> Testflow file.

> The site control flags are stored in the test_suites section of the Testflow file.

L2 / L3 入口（`02.08.04.32.01.02.07.02`）：

> You can also set this flag using SET_TESTFLOW_FLAG API (test method), or
> SetTestflowFlag API (CI_CPI).

另外两类 flag 的 L2 入口（`02.07.04.01.216`、`02.07.04.01.219`）：

> This API sets the specified system flag to a particular value.

> This API sets the specified testsuite flag to a particular value.

`Test suite control API reference` 把 L3 的能力面写成（`02.09.01.14.02`）：

> attach to a SmarTest session and an active testflow

> retrieve and change the settings and flags of test suites

**Setups 页 ↔ 文件 `context` 段**（`02.08.04.32.03.01.07`、`02.08.04.32.02.01.03`、`02.08.04.32.03.05`）：

> This page displays the primary setup files used in the currenct testflow.

> On the Setups page of the Flow Data Editor, double-click the
> File column of the Pin Configuration row to
> enter the cell editing mode.

文件侧（BNF 原文）：

```
context <setup_section> end
```

```
<setup_section> := context_config_file = <string>;
context_analog_control_file = <string>;
context_attrib_file = <string>;
context_channel_attrib_file = <string>;
context_config_file = <string>;
context_levels_file = <string>;
context_mixsgl_file = <string>;
context_protocols = <string>;
context_routing_file = <string>;
context_testtable_file = <string>;
context_timing_file = <string>;
context_vector_file = <string>;
context_waveform_file = <string>;
```

**运行 testflow：GUI ↔ CPI / HVM**（`02.08.04.32.02.03`、`02.09.01.08.05.04.20`、`02.09.01.10.03.02.02.22`）：

> The Testflow tool allows you to directly run the entire testflow or one or more
> individual test suites from it, which is useful when debugging the testflow, or when integrating
> new test suites into the testflow.

> The ExecTestFlow and ExecTestFlowSync
> functions execute the testflow currently loaded in the Test Program Explorer that is the same
> function as the execute all option in the TestFlow Editor.

> This command tries to execute a test flow that has been downloaded to the test
> system.

**单步调试只有 Debug view 的操作说明**（`02.08.04.32.02.04.01`）：

> On the Debug view, you can control the debugging process by pausing
> (Suspend) the execution at any test suite, continue debugging by executing
> the next test suite(s) one by one (Step Over) or by executing the entire
> testflow with no interruption (Resume).

**HRE：GUI 模式 ↔ 响应文件 ↔ CPI 入口**（`02.08.04.32.02.06.02`、`02.08.04.32.02.06.03`、`02.09.01.08.05.04.20`）：

> In the Response Emulator area, select the
> Enable checkpoint to enable the Response Emulator.

> Select Import mode.

> The file name of each hardware response file is determined by the related test suite
> and test method API name:

CPI 的 Import / Store 入口：

> The ExecTestFlowImport and ExecTestFlowSyncImport
> functions execute the testflow currently loaded in the Test Program Explorer and start the
> Hardware Response Emulator for importing a hardware response data file for testmethod-based
> testsuites.

**合并 testflow 是 source 元素复制到 target**（`02.08.04.32.02.05`）：

> Select one or more testflow elements in the source testflow. Copy them and paste them into
> the target testflow.

**CSV 导入 / 导出**（`02.08.04.32.02.01.15`、`02.08.04.32.02.01.16`）：

> The testflow tool lets you import a testflow from a CSV file.

> The testflow tool lets you export a testflow to a CSV file.

**母文件 ↔ `smartest_mfh`**（`02.08.04.32.03.06`、`01.01.07.02.02.04.03`）：

> The testflow can be organized as one single file, or its parts can be be stored in
> separate files.

> The first line of a testflow master file must
> be:

```
hp93000,testflow_master_file,0.1
```

> Note that individual test suites or
> bins cannot be stored in separate files. Therefore, all top level objects must be groups.

`smartest_mfh` 是这条链路的命令行入口：

> The program file of the Setup Management tool has the name smartest_mfh
> and is located in the directory /opt/hp93000/soc/com/SETUP_MAN.

> Merges the subfiles specified in the master file of the
> master_file parameter and downloads the resulting setup file.

`file_type` 的取值包含 `testflow`：

> level, timing, analog_control,
> waveform, routing, testflow,
> testtable

**下载 testflow**（`02.09.01.10.03.02.02.19`、`02.09.01.11.03.06.01`）：

> This remote control command tries to download a specified test flow to the tester.

> Downloading a test flow involves downloading of all setup files used in the test flow.

> This API downloads testflow setup files in a synchronous way.

**Information 页 ↔ 文件 `information` 段 ↔ L3 查询**（`02.08.04.32.03.01.08`、`02.08.04.32.03.05`、`02.09.01.11.03.12.03`、`02.09.01.09.17`）：

> The information page provides general information about the testflow, which you can use,
> for example, to edit the application model file accordingly.

文件侧（BNF 原文）：

```
<infospec> := {description = "<description_string>"; |
device_name = "<device_name>"; |
device_revision = "<device_revision>"; |
test_revision = "<test_revision>"; }
```

`GetTestflowInformation` 的参数字段直接点名 Information 页：

> The Device Name from the Information page of the Flow Data
> Editor.

> This function parses a testflow file and acquires the critical descriptive information
> for the testflow.

`GET_TEST_INFO` 也读同一组 information 字段（`02.09.01.02.05.02.36`）：

> dev_name: device name from the testflow's information screen

> test_desc: test description from the testflow's information screen

`GetLoadedTestflowName` 返回当前载入的名字（`02.09.01.09.12`）：

> This function returns the name of the testflow which is currently loaded.

**运行期改 spec：GUI 向导 ↔ 固件 `SVLR` ↔ L2 `LEVEL_SPEC` / `TIMING_SPEC`**（`02.08.04.32.02.01.12.05`、`02.06.05.02.24`、`02.07.04.01.124`、`02.07.04.01.249`）：

> Level and timing spec values can change at run time using the firmware command SVLR or in the New Assign Level Spec Wizard and
> New Assign Timing Spec Wizard windows in the Flow Sequence
> Editor.

> The SVLR command sets a base (spec) variable to the supplied value and
> recalculates the timing or levels.

SVLR 篇把 L2 API 与固件命令并列为两条改值路径，并警告不要混用：

> Never mix the LEVEL_SPEC or
> TIMING_SPEC API and firmware commands modifying values for other
> reasons than debugging purposes (see note below)!

`LEVEL_SPEC` 的能力清单里逐项写着：

> Change the value of a spec

`TIMING_SPEC` 的定位（`02.07.04.01.249`）：

> The TIMING_SPEC API accesses the data container holding the contents of an existing timing equation and spec set.

**Site 控制：GUI ↔ 文件 `site_control` ↔ `PACT` ↔ L3**（`02.08.04.32.03.04`、`02.08.04.32.03.05`、`02.06.03.02.16`、`02.09.01.14.02.14`）：

> Site Control
> Controls the multi-site test sequence of this test suite.

文件侧（BNF 原文）：

```
site_match = {0 | 1}; |
site_control = "<site_control_info>";}
```

> The PACT command allows you to mask or activate specific sites. It is
> used by the Site Control window, and also during testflow execution if the test suite is requested
> to run serially, or if after a branch, some sites follow a different execution path.

`setActiveSites` 是 L3 侧改 active sites 的入口：

> This API sets the active sites.

**floating suite：GUI 页 ↔ L3 创建/删除/执行**（`02.08.04.32.03.01.01`、`02.08.04.32.02.01.04.03`、`02.09.01.14.02.08`、`02.09.01.14`）：

> On the Test Suites page, you can add or delete special test suites and floating test
> suites.

> You can add a test suite on the Test suites page of the Flow Data editor as a Floating test suite.

> This API creates a floating test suite with the specified name to the current test
> flow.

`Test suite control API` 的定位：

> Test suite control API is used to directly control the test suites outside of the testflow
> tool.

`02.09.01.14.02` 的能力清单还列了：

> create, setup, execute and delete a floating test suite

## ② 文档之间有链接

**本页没有只用 `②` 支撑的格子。** 文档互链只作 ① 的旁证，例如：

- `02.08.04.32.01.02.07.01` 链回 `Flags page`、`Testflow file`，是把 GUI 名、文件关键字与 API 值并排的同一篇表；
- `02.09.01.11.03.12.03` 的参数字段链到 `Information page`，证明该 API 读的就是这个页面；
- `02.07.04.01.212` 的 Requirements 链到 `Inserting a bin into the testflow`，证明 `SET_MULTIBIN` 要求先有 fail 分支的 multibin 节点；
- `02.09.01.14.02` 链到 `TestsuiteProxy`，只证明「该去看成员表」，不单独证明某个成员与某个 GUI 控件等价。

**已按 `schema-pages.md` §9 剔除跨章重复投放**：`SVLR` 同一篇在 `02.06.02.02.252`、`02.06.05.02.24`、`02.06.06.02.31`、`02.08.04.34.02.02.31` 四处投放；`PACT` 同一篇在 `02.06.02.02.171`、`02.06.03.02.16`、`03.02.03.04.05` 三处投放。本页各只取一条 canonical rel（`02.06.05.02.24`、`02.06.03.02.16`），不把重复投放计成多篇独立证据。

## ③ 只有单侧材料的格子

以下所有 `?` 都是「文档没写」或「本次没找到」，不是 `—`。分条说明：

- **新建 testflow 的 L1 / L2 / L3**：文档只给 New Testflow 窗口与文件落点；没有创建 testflow 的固件命令、test method API 或外部接口。Test Suite Control 只 `attach to a SmarTest session and an active testflow`，不是创建。
- **插入 test suite / flow control 节点的 L1 / L2 / L3**：文档只给编辑器操作与文件语句。L3 的 Test Suite Control 能建 floating suite，但没有「插入 Run / Run and Branch 节点」或「改 testflow 序列」的成员；[[testflow]] §L2 也写明未找到结构编辑 API。
- **bin 的 L1**：文档未给插入 bin 的固件命令；`SET_MULTIBIN` / `SetMultiBin` 是运行期选 bin，不是插入节点。
- **变量的 L1 / L3**：文档未给设变量的固件命令；`TestsuiteProxy` 的成员表里没有 testflow 变量成员（`02.09.01.14.02.01`）。
- **flag 的 L1**：四类 flag 都由文件关键字与 API 名字表达；本页没找到用 `02.06` 固件命令设置它们的入口。
- **选择 / 加载 primary setup 文件的 L1 / L2 / L3**：文档只给 Setups 页与文件 `context` 段；没有选文件或 load 的命令/API。`LoadTestflowSync` 可以指定替代 setup 元素，但不改 Setups 页的选择，故不填进这一格。
- **运行 testflow 的文件 / L1 / L2**：运行本身不写 testflow 配置；文档未给「执行 testflow」的固件命令或 test method API。执行结果与 datalog 归 results 阶段，不在本页。
- **单步调试的文件 / L1 / L2 / L3**：文档只写 Debug view 的 Suspend / Step Over / Resume / Terminate；未找到外部单步接口或单步文件产物。文档还明确不推荐用 hold flag 代替单步，因为 `Hold flags in a testflow changes its content.`（`02.08.04.32.02.04.01`）。
- **HRE 的 L1 / L2**：文档未给控制 HRE 的固件命令或 test method API；HRE 模拟的是 test method API 的返回值，本身不是一层 API。
- **合并 testflow 的文件 / L1 / L2 / L3**：文档只给 Flow Sequence Editor 与 ASCII Interface 两种 GUI 级工具；未找到合并命令/API，也没有合并专用文件格式。`ASCII Interface` 的调用方式本次材料未给。
- **CSV 的 L1 / L2 / L3**：文档只给 Test Program Explorer 的 Import / Export 路径。
- **母文件的 GUI**：文档只说可从 Test Program Explorer 管理母文件（`02.08.04.32.03.06`），未给拆分/组装页面；命令行入口是 `smartest_mfh`。
- **下载 testflow 的 GUI / L1 / L2**：文档只给 HVM `DownloadTestflow` 与 BLC `DownloadTestflowSync`；未找到 GUI 下载按钮、固件命令或 test method API。
- **查询身份/版本的 L1 / L2**：文档只给 Information 页与 L3 查询函数；未找到固件命令或 test method API。
- **运行期改 spec 的文件**：`02.08.04.32.03.05` 的 `<statement>` 备选里没有 assign level/timing 语句，本次没找到该节点的专用文件写法。**L3**：`TestsuiteProxy.setEquationBasedLevel` / `setEquationBasedTiming` 改的是 equation-based level/timing 设置，不是 spec 值，故不填。
- **site 控制的 L2**：未找到控制 site 执行的 test method API；`PACT` 是 L1，`setActiveSites` 是 L3。
- **floating suite 的文件**：`test_suites` 段存 suite，但 BNF 没有 floating 的专用标记；本次没找到「floating suite 在文件里如何区分」的说明。

**本页没有任何 `—` 格。** 所有空白都是 `?`；写 `—` 需要能证明该层不存在这个对应物，本页没有这种结论。

## 参数级对应：62 个 flag 字段名的三种写法

`02.08.04.32.01.02.07.01` 的字母序表把三种写法并排：GUI 名、文件关键字、文件/API 的整数值（on/off ↔ 1/0）。按「有没有 L1 对应」分组时，**本页没有找到任何由 `02.06` 固件命令设置这些 flag 的入口**，L1 格统一写 `?`。下面按可写入口分组，列出 `02.08.04.32.01.02.07.02`–`.05` 的全部 flag 名（文件名即关键字；GUI 显示名不同的项按 `02.08.04.32.01.02.07.01` 的 Name in GUI / Keyword 两列，例如 `Allow Parallel` ↔ `force_serial`、`#1 … #n` ↔ `site_control`）。

| 组 | 数量 | 全部 flag（文件关键字 / API 名） | 文件段落 | L2 入口 | L3 入口 |
|---|---|---|---|---|---|
| Testflow flags（`07.02`） | 21 | `buffer_testflow_log`、`check_testmethod_api`、`debug_analog`、`debug_mode`、`global_hold`、`global_overon`、`hold_on_fail`、`limits_enable`、`log_cycles_after`、`log_cycles_before`、`multibin_mode`、`parallel_mode`、`set_bypass_level`、`set_fail_level`、`set_pass_level`、`site_match_mode`、`sqst_mode`、`test_number_enable`、`test_number_inc`、`unburst_mode`、`warn_as_fail` | `flags` | `SET_TESTFLOW_FLAG` / `GET_TESTFLOW_FLAG` | `SetTestflowFlag` / `GetTestflowFlag`（CPI） |
| Data logging / system flags（`07.03`） | 14 | `calib_age_monitor`、`current_monitor`、`datalog_formatter`、`datalog_sample_size`、`diag_monitor`、`graphic_result_display`、`hidden_datalog_mode`、`ink_wafer`、`log_events_enable`、`max_reprobes`、`print_wafermap`、`state_display`、`temp_monitor`、`tm_crash_as_fatal` | `flags` | `SET_SYSTEM_FLAG` / `GET_SYSTEM_FLAG` | `SetSystemFlag` / `GetSystemFlag`（CPI） |
| Test suite flags（`07.04`） | 21 | `bypass`、`fail_per_label`、`value_on_fail`、`ffc_enable`、`ffv_enable`、`frg_enable`、`frg_single_shot`、`ffc_on_fail`、`hold`、`hold_on_fail`、`mx_waves_enable`、`output_on_fail`、`output_on_pass`、`value_on_pass`、`per_pin_on_fail`、`per_pin_on_pass`、`set_fail`、`set_pass`、`site_match`、`test_level`、`override_test_number` | `test_suites` | `SET_TESTSUITE_FLAG` / `GET_TESTSUITE_FLAG` | `TestsuiteProxy.setTestsuiteFlag` / `getTestsuiteFlag`（`02.09.01.14.02.01.33`、`02.09.01.14.02.01.17`） |
| Site control flags（`07.05`） | 6 | `force_serial`（GUI `Allow Parallel` 的反向）、`site_control`、`size` / `cycle`（SEMIPARALLEL 用）、`#1 … #n`（OTHER 的顺序）、`site_match` | `test_suites` | `?` | `?` |

**读法**：62 个字段名（site control 把 `size` / `cycle` 分开计，`#1 … #n` 是 `site_control` 的序列信息）都能在 testflow 文件找到对应项；56 个有 L2 入口（testflow 21 + system 14 + test suite 21），site control 的 6 项本页只找到 GUI/文件入口。`02.09.01.08.05.04` 的 CPI 与 `02.08.04.32.01.02.07.02` 的「SetTestflowFlag API (CI_CPI)」是同一组 L3 入口，不另算一套参数。

## 相关

- 单层细节：[[testflow]]
- 格式样板：[[mapping-project]]
