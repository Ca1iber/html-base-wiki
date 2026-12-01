---
type: mapping
title: 运行与调试 — 跨层映射
tags: [mapping, run, testflow, debug, flags, site-control, connect, disconnect, hwre, hvm]
layer: n/a
stage: run
related:
  - "[[run]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.03_Running_a_testflow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.03.01_Loop_configuration_settings.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.03.02_Using_the_Overon_feature_while_running_a_testflow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.03.03_Checking_the_execution_flow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.03.04_Measuring_the_test_time.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.03.05_Adding_user_defined_testflows_to_the_Run_menu.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.04.01_Single_step_testflow_debugging.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.01_Alphabetical_list_of_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.02_Testflow_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.04_Test_suite_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.05_Site_control_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.06_Flags_page.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.05_Testflow_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.27_Site_Control_Window.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.27.01_The_states_of_the_sites.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.28_Site_Select_view.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.31_Test_Program.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.31.02_Executing_a_Test_Program.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.09_Execution_Input.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.09.01_Selecting_an_Execution_Input.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.06.03_Hardware_response_files.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.06.04_Supported_test_suites_and_test_method_APIs.htm
  - 02_System_reference/02.06_Command_Reference/02.06.08.01.04_DPS_Control__User_Defined_Connect___Disconnect.htm
  - 02_System_reference/02.06_Command_Reference/02.06.08.01.04.01_Defining_connect_disconnect_sequences.htm
  - 02_System_reference/02.06_Command_Reference/02.06.12.01_Accessing_Utility_Lines.htm
  - 02_System_reference/02.06_Command_Reference/02.06.12.02.13_UTST__UTST__-__UTility_line_STate.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.31_SVLR__SVLR__-__Spec_VaLues_at_Runtime.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.25_FTST__-__Functional_TeST.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.02.29_SQSL__SQSL__-__SeQuencer_Start_Label.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.04.01_Connect.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.04.02_Disconnect.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.205_SET_ACTIVE_SITES.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.209_SET_ENABLED_SITES.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.79_GET_ACTIVE_SITES.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.100_GET_TESTSUITE_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.217_SET_TESTFLOW_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.219_SET_TESTSUITE_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.235_START_TEST.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.65_EXECUTE_TEST.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.271_WAIT_TEST_DONE.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.01_ABORT_TEST.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01_TestsuiteProxy.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.02_TestsuiteProxy.executeActiveSites.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.03_TestsuiteProxy.executeSiteInFocus.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.33_TestsuiteProxy.setTestsuiteFlag.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.12_setSiteInFocus.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.14_setActiveSites.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.15_getActiveSites.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.01_HVM_API_Introduction.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02_Test_Execution_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.02_AbortTestFLow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.22_ExecTestflow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.23_ExecTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.25_GetLastEvent.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.27_GetSmarTestExecStatus.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.51_PauseTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.53_ResumeTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05_Command_Set_Programming_Interface.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04_Miscellaneous.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.01_Test_suite_Flag.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.02_Testflow_Flag.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.20_Execute_a_TestFlow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.21_Execute_a_test_program.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.28_Setting_the_Testsuite_Flag_of_All_Sites_in_Test.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.08.05.04.29_Setting_the_Testsuite_Flag_of_All_Testsuites_in_List.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.07_Controlling_a_Production_Run.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.07.01_Aborting_a_Production_Run.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.07.04_Pausing_a_Production_Run.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.05.05.01_Executing_a_workorder_from_the_operation_control_panel.htm
  - 02_System_reference/02.15_SmartShell/02.15_SmartShell.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 运行与调试 — 跨层映射

> 同一件事在 GUI、文件、L1 命令、L2 API、L3 接口上各有说法。本页只负责把它们对齐；
> 单层的完整说明在 [[run]]，不在这里重复。
>
> 说明：「目的」行的归并是本页做的整理（推断）；每格引文本身是文档事实。

## 对照表

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 执行整条 testflow | Run dialog 选 `Testflow (Full)`；或 Flow Sequence Editor 右键 `Run Testflow`（`02.08.04.32.02.03`） | `<device_dir>/testflow` 下的 testflow 文件（`02.08.04.32.03.05`） | `?` | `?` | HVM `ExecTestflow`；CPI `ExecTestFlow` / `ExecTestFlowSync`（`02.09.01.10.03.02.02.22`、`02.09.01.08.05.04.20`） |
| 执行选中的 test suite（窄选 / 宽选） | Flow Sequence Editor 右键 `Run Selected`；Run dialog 选 `Testflow (Selection)`（`02.08.04.32.02.03`） | `?` | `?` | `?` | Test suite control API 的 `TestsuiteProxy.executeActiveSites()` / `executeSiteInFocus()`（`02.09.01.14.02.01.02`、`.03`） |
| 循环执行 testflow / test suite | Run dialog 的 Loop area：`Enable`、`Count`、`Loop Indefinitely`、`Stop on Fail`、`Stop on Pass`、`Log Loop Number`、`Pause between loops`（`02.08.04.32.02.03.01`） | `?` | `?` | `?` | `?` |
| 单步调试 | Run dialog 勾 `Enable 'single step' execution mode`；Debug view 的 `Suspend` / `Step Over` / `Resume` / `Terminate`（`02.08.04.32.02.03`、`02.08.04.32.02.04.01`） | `?` | `?` | `?` | `?` |
| 在 test method 内执行 functional test | `?` | `?` | `FTST?`（执行 functional test 并返回 P/F）；`SQSL` 指定 start label（`02.06.11.02.25`、`02.06.07.02.29`） | `START_TEST` / `EXECUTE_TEST` / `WAIT_TEST_DONE` / `ABORT_TEST`（`02.07.04.01.235`、`.65`、`.271`、`.01`） | `?` |
| 设置 testflow flag | Flags page；如 `debug_mode`、`global_overon`（`02.08.04.32.02.03`、`02.08.04.32.02.03.02`） | testflow 文件的 `flags` 段（`02.08.04.32.01.02.07.02`） | `?` | `SET_TESTFLOW_FLAG`（`02.07.04.01.217`） | CPI `SetTestflowFlag`（`02.09.01.08.05.04.02`） |
| 设置 test suite flag | Test Suite Flags tool；或 testflow editor 右键 `Test Flags`（`02.08.04.32.01.02.07.04`） | testflow 文件的 `test_suites` 段（`02.08.04.32.01.02.07.04`） | `?` | `SET_TESTSUITE_FLAG`（`02.07.04.01.219`） | `TestsuiteProxy.setTestsuiteFlag`（`02.09.01.14.02.01.33`）；CPI `SetTestsuiteFlagOfAll` / `SetTestsuiteFlagOfList`（`02.09.01.08.05.04.28`、`.29`） |
| 设置 site 状态（Enable / Active / Focus） | Site Control window（`93000 > System > Site Control`）；Site Select view 批量选择（`02.08.04.27`、`02.08.04.27.01`、`02.08.04.28`） | `?` | `?` | `SET_ACTIVE_SITES` / `SET_ENABLED_SITES`；`GET_ACTIVE_SITES` / `GET_ENABLED_SITES` / `GET_CONFIGURED_SITES`（`02.07.04.01.205`、`.209`、`.79`） | `setActiveSites` / `setSiteInFocus` / `getActiveSites`（`02.09.01.14.02.14`、`.12`、`.15`） |
| 连接 / 断开 DUT | `?` | `<device>/testfunc/connect.user_def`、`disconnect.user_def`（`02.06.08.01.04`） | `RLYC` / `PSST` / `CNCT` / `SQST` 等标准序列（`02.06.08.01.04.01`） | `Connect` / `Disconnect` test method（`02.07.05.04.01`、`02.07.05.04.02`） | `?` |
| 控制 utility line | `?` | `?` | `UTST` / `UPST` / `FLSH` / `WSDN` 等（`02.06.12.01`、`02.06.12.02.13`） | `?` | `?` |
| 运行期修改 spec 值（Assign Value 节点） | testflow 的 Assign Value 节点（`02.06.06.02.31` 的 `Application` 段） | `?` | `SVLR` / `SVLR?`（`02.06.06.02.31`） | `LEVEL_SPEC` / `TIMING_SPEC`（同页 CAUTION） | `?` |
| 中止 / 复位 / 暂停执行 | Operation Control window 的 `ABORT` / `RESET` / `ABORT TESTFLOW` / `PAUSE`（`02.09.01.07`） | `?` | `?` | `?` | HVM `AbortTestFLow` / `PauseTestprogram` / `ResumeTestprogram` / `GetSmarTestExecStatus`（`02.09.01.10.03.02.02.02`、`.51`、`.53`、`.27`） |
| 用 Hardware Response Emulator 取数 | Run dialog 的 Response Emulator area（`02.08.04.32.02.03`） | hardware response file（`Testsuite;MAPI; call#; site#`）（`02.08.04.32.02.06.03`） | `?` | 被仿真的 test method API 清单（`02.08.04.32.02.06.04`） | CPI `ExecTestFlowImport` / `ExecTestFlowStore`（`02.09.01.08.05.04.20`） |
| 执行 test program | Test Program Editor 右键 `Test Program` → `Run`（`02.08.04.31.02`） | test program = testflow + test environment definition（`02.08.04.31`） | `?` | `?` | HVM `ExecTestprogram`；CPI `ExecTestProgram`；DataManager `dm_testprog`（`02.09.01.10.03.02.02.23`、`02.09.01.08.05.04.21`、`02.09.01.09.02`） |
| 加载 Execution Input | Test Program Explorer 右键 `Execution Input` → `Load...`（`02.08.04.09.01`） | execution input 文件（`02.08.04.09.01`） | `?` | `?` | DataManager `dm_procdata`（execution input command set）（`02.09.01.09.02`） |
| 执行 workorder | Operation Control window 的 `Execute Workorder`（`02.09.01.05.05.01`） | 用户 home 目录下的 workorder 目录（`02.09.01.05.05.01`） | `?` | `?` | `?` |

## 证据分档（逐格）

`①` = 文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，另一侧写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 执行整条 testflow | ① | ① | ③ | ③ | ① |
| 执行选中的 test suite（窄选 / 宽选） | ① | ③ | ③ | ③ | ① |
| 循环执行 testflow / test suite | ① | ③ | ③ | ③ | ③ |
| 单步调试 | ① | ③ | ③ | ③ | ③ |
| 在 test method 内执行 functional test | ③ | ③ | ① | ① | ③ |
| 设置 testflow flag | ① | ① | ③ | ① | ① |
| 设置 test suite flag | ① | ① | ③ | ① | ① |
| 设置 site 状态（Enable / Active / Focus） | ① | ③ | ③ | ① | ① |
| 连接 / 断开 DUT | ③ | ① | ① | ① | ③ |
| 控制 utility line | ③ | ③ | ① | ③ | ③ |
| 运行期修改 spec 值（Assign Value 节点） | ① | ③ | ① | ① | ③ |
| 中止 / 复位 / 暂停执行 | ① | ③ | ③ | ③ | ① |
| 用 Hardware Response Emulator 取数 | ① | ① | ③ | ① | ① |
| 执行 test program | ① | ① | ③ | ③ | ① |
| 加载 Execution Input | ① | ① | ③ | ③ | ① |
| 执行 workorder | ① | ① | ③ | ③ | ③ |

## ① 文档明说对应

以下引文均取自原文；括号内是 `sources:` 里的 rel 分类号。

本页把 CPI（Command Set Programming Interface）记在 L3：`02.09.01.08.05` 原文写「The CPI also includes TPI (Test Programming Interface) functions.」

**完整 testflow 的执行入口**（`02.08.04.32.02.03`）：

> The Testflow tool allows you to directly run the entire testflow or one or more individual test suites from it, which is useful when debugging the testflow, or when integrating new test suites into the testflow.

> To run the entire current testflow, right-click the Flow Sequence Editor and select Run Testflow.

testflow 文件的落点（`02.08.04.32.03.05`）：

> The testflow tool stores the data in the testflow file located in the directory <device_dir>/testflow

L3 侧（`02.09.01.10.03.02.02.22`）：

> This command tries to execute a test flow that has been downloaded to the test system.

CPI 侧（`02.09.01.08.05.04.20`）：

> The ExecTestFlow and ExecTestFlowSync functions execute the testflow currently loaded in the Test Program Explorer that is the same function as the execute all option in the TestFlow Editor.

**选中 test suite 的执行**（`02.08.04.32.02.03`）：

> To run the selected test suites, right-click the Flow Sequence Editor and select Run Selected.

L3 的对应是另一个入口（`02.09.01.14`、`02.09.01.14.02.01.02`）：

> Test suite control API is used to directly control the test suites outside of the testflow tool.

> This function executes this test suite on the active sites.

**注意**：这两句说明 L3 与 `Run Selected` 是同一目的（执行选中的 test suite），但入口在 testflow 之外，不能写成「同一个按钮的 API 版本」。

**循环执行**（`02.08.04.32.02.03.01`）：

> The test loop is set by the parameters in the Loop area of the Run dialog.

> If this option is chosen, the testflow or test suite is executed until you give an Abort command, or until the Stop on Fail or Stop on Pass conditions are met.

**单步调试**（`02.08.04.32.02.04.01`）：

> On the Debug view, you can control the debugging process by pausing (Suspend) the execution at any test suite, continue debugging by executing the next test suite(s) one by one (Step Over) or by executing the entire testflow with no interruption (Resume).

**在 test method 内执行 functional test**（`02.06.11.02.25`）：

> The FTST? (Functional TeST) query executes a functional test and returns either a pass or a fail result.

`SQSL` 与 `FTST?` 的配套关系（`02.06.07.02.29`）：

> The SQSL (SeQuencer Start Label) command activates an existing label for execution with the FTST? query.

L2 侧（`02.07.04.01.235`）：

> Starts the digital sequencer at the specified start label, then changes the state of the digital sequencer from "BRK" to "RUN".

`EXECUTE_TEST` 的等待语义（`02.07.04.01.65`）：

> This API starts the digital sequencer from the specified start label, then changes the state of the digital sequencer from "BRK" to "RUN". Program execution waits until the digital and analog sequencers stop (except AWG sequencers) or until the specified timeout time.

**testflow flag**（`02.08.04.32.01.02.07.02`）：

> The testflow flags are stored in the flags section of the Testflow file.

GUI 的一例（`02.08.04.32.02.03`）：

> To output the result to the report window, set the debug_mode testflow flag to any value except off on the Flags page.

L2（`02.07.04.01.217`）：

> Sets the specified testflow flag to a particular value.

L3 的桥接句（`02.08.04.32.01.02.07.02`）：

> You can also set this flag using SET_TESTFLOW_FLAG API (test method), or SetTestflowFlag API (CI_CPI).

CPI 的 `SetTestflowFlag`（`02.09.01.08.05.04.02`）：

> Sets the value of the testflow flag named `*flag` with the value value.

**test suite flag**（`02.08.04.32.01.02.07.04`）：

> The test suite flags are stored in the test_suites section of the Testflow file.

> The Test Suite Flags tool is used to visualize and control the state of the test suite flags.

L2（`02.07.04.01.219`）：

> This API sets the specified testsuite flag to a particular value.

L3（`02.09.01.14.02.01.33`）：

> This function sets a value to a test suite flag.

**site 状态**（`02.08.04.27.01`）：

> The Site Control window shows the states of the individual site.

L2（`02.07.04.01.205`）：

> Activates and deactivates sites when testing multisite and updates the test method internal cache.

L3（`02.09.01.14.02.14`、`02.09.01.14.02.12`）：

> This API sets the active sites.

> This API sets the focused site.

**连接 / 断开 DUT** — 文件（`02.06.08.01.04`）：

> This can be done by creating two command files in the testfunc directory of the device that you are testing.

同一页给出固定文件名 `connect.user_def`、`disconnect.user_def`。L1 的标准序列（`02.06.08.01.04.01`）：

> The standard connect/disconnect sequence, which can be used as model for your own sequences, is as follows:

```
RLYC CNCT,OFF,(@)
PSST ON
CNCT ON,(@)
SQST BRK
```

L2（`02.07.05.04.01`、`02.07.05.04.02`）：

> This test method connects the test system to the DUT.

> This test method disconnects the test system resources from the DUT and sets the test system to the DISCONNECT state independent of the current test system state.

**utility line**（`02.06.12.01`、`02.06.12.02.13`）：

> The UTST command sets or reads the output (desired) state of the specified utility lines.

> In contrast to UTOT, UTST and UPST do not download their settings directly to the hardware. They only define the data to be downloaded. The actual activation must be done with the FLSH command.

**运行期修改 spec 值** — GUI 与 L1 的桥接（`02.06.06.02.31` 的 `Application` 段）：

> The assign value node in the testflow.

> Each site in a multisite environment can set its own value.

L1（同页）：

> The SVLR command sets a base (spec) variable to the supplied value and recalculates the timing or levels.

L2（同页 CAUTION）：

> Never mix the LEVEL_SPEC or TIMING_SPEC API and firmware commands modifying values for other reasons than debugging purposes

**中止 / 复位 / 暂停执行**（`02.09.01.07`）：

> In test execution mode, the Operation Control window shows four extra toggle buttons providing the following control functions: ABORT RESET ABORT TESTFLOW PAUSE

L3（`02.09.01.10.03.02.02.02`、`02.09.01.10.03.02.02.51`）：

> This remote control command tries to abort the execution of a test flow.

> This remote control command tries to pause the execution of a test program.

**Hardware Response Emulator** — GUI（`02.08.04.32.02.03`）：

> If you use Response Emulator, set the options in the Response Emulator area.

文件（`02.08.04.32.02.06.03`）：

> The hardware response file is created in the directory that is specified for a particular testflow as described in Preparing Hardware Response files.

L2（`02.08.04.32.02.06.04`）：

> The emulator can emulate the result of the test suite and the following test method APIs:

L3（`02.09.01.08.05.04.20`）：

> The ExecTestFlowImport and ExecTestFlowSyncImport functions execute the testflow currently loaded in the Test Program Explorer and start the Hardware Response Emulator for importing a hardware response data file for testmethod-based testsuites.

**执行 test program** — GUI（`02.08.04.31.02`）：

> In the Test Program Editor view highlight the item Test Program.

> Right-click and select Run.

文件（`02.08.04.31`）：

> The test program is the combination of the testflow and the test environment definition. A test program does not need all the individual components, but must have at least a testflow and an application file.

L3（`02.09.01.10.03.02.02.23`）：

> The remote control command tries to execute the test program that has been downloaded to the tester.

**加载 Execution Input**（`02.08.04.09.01`）：

> In the Test Program Explorer highlight the item Execution Input.

> Right-click and select Load... . All available execution input files appear in a browser window.

L3 的文件类型（`02.09.01.09.02` 的 `Fid` 表）：

> dm_procdata
>
> execution input command set

**执行 workorder**（`02.09.01.05.05.01`）：

> Workorders are assigned to individual users and are listed in the workorder directories of their respective home directories for execution.

> click Execute Workorder.

## ② 文档之间有链接

**本页没有只用②支撑的格子。**

本页出现的文档间链接只作①的旁证，不单独填格：

- `02.08.04.32.01.02.07.04`（Test suite flags）链到 `02.07.04.01.100`（GET_TESTSUITE_FLAG）与 `02.07.04.01.219`（SET_TESTSUITE_FLAG）；该页同时直接点名这两个 API，所以 L2 格是①。
- `02.08.04.32.01.02.07.02`（Testflow flags）链到 `02.07.04.01.217`，并在正文里直接写出 `SET_TESTFLOW_FLAG` / `SetTestflowFlag`，所以 L2/L3 格是①。
- `02.09.01.14.02.01`（TestsuiteProxy）的成员清单链到 `executeActiveSites` / `executeSiteInFocus` / `setTestsuiteFlag`；成员页自身有动作描述，所以是①。
- `02.06.06.02.31`（SVLR）提到 `PSFC`、`SPST?` 等命令；这些关联只说明相关命令，不构成「运行期改值」的跨层对应。

本页没有把同一篇文档的跨章重复投放当作独立证据；因此不存在需要剔除的②格。

## ③ 只有单侧材料的格子

以下逐条说明 `?` 是「文档没写」还是「本次没找到」。本页没有任何 `—` 格。

- **执行整条 testflow 的 L1 / L2**：文档只给 GUI、HVM 与 CPI 入口；本次未找到「执行整条 testflow」的 firmware 命令或 C++ test method API。`START_TEST` / `EXECUTE_TEST` 只启动 sequencer（`02.07.04.01.235`、`.65`），不是 testflow 级执行。这是「本次没找到」，不是文档声明不存在。
- **执行选中 test suite 的文件 / L1 / L2**：文档只给 Flow Sequence Editor、Run dialog 与 Test Suite Control API；未找到选中 test suite 的文件表示或 L1/L2 入口。L3 入口在 testflow 之外，已在①说明。
- **循环执行的非 GUI 层**：Loop 参数只在 Run dialog 文档里出现；未找到对应的文件键、firmware 命令、test method API 或外部接口。
- **单步调试的非 GUI 层**：`02.08.04.32.02.04.01` 只描述 Debug view 的 GUI 操作；未找到其它层入口。
- **在 test method 内执行 functional test 的 GUI / 文件 / L3**：文档只从 L1（`FTST?` / `SQLB` / `SQSL`）与 L2（`START_TEST` / `EXECUTE_TEST` / `WAIT_TEST_DONE` / `ABORT_TEST`）描述；未找到 GUI 控件、文件表示或外部接口。
- **testflow flag 的 L1**：文档未给设置 testflow flag 的 firmware 命令；flag 是 UI / testflow 文件 / API 层概念（`02.08.04.32.01.02.07.02`）。
- **test suite flag 的 L1**：同上；文档未给设置 test suite flag 的 firmware 命令（`02.08.04.32.01.02.07.04`）。
- **site 状态的文件 / L1**：文档未说 Enable / Active / Focus 存在哪个文件；未找到设置这三种状态的 firmware 命令。`GET_CONFIGURED_SITES` 只说明 configured sites 来自 pin configuration（`02.07.04.01.81`），不是 site 状态文件。
- **连接 / 断开 DUT 的 GUI / L3**：文档把连接序列描述为 testflow 执行的一部分、标准序列或 `Connect` / `Disconnect` test method；未找到单独的 GUI 按钮或 TPI/HVM 命令。启动时 SmarTest 总会先做一次标准 disconnect（`02.06.08.01.04.01`）。
- **控制 utility line 的 GUI / 文件 / L2 / L3**：文档只给 firmware 命令（`02.06.12.01`、`02.06.12.02.13`）；未找到 GUI 控件、文件表示、C++ test method API 或外部接口。
- **运行期修改 spec 值的文件 / L3**：文档说 Assign Value 节点在 testflow（`02.06.06.02.31`），但未给该节点在 testflow 文件中的具体段或键，所以文件格写 `?` 而不是猜 `test_flow` 段；未找到 L3 修改 runtime spec 的入口。
- **中止 / 复位 / 暂停执行的文件 / L1 / L2**：Operation Control 文档只给 GUI，并明确四个按钮的行为由 application model 决定（`02.09.01.07`）；未找到对应的文件或 L1 命令。`ABORT_TEST` 只中止 analog / digital sequencer 与 AWG（`02.07.04.01.01`），不是 production run 的 ABORT / RESET / PAUSE，不能填进 L2 格。
- **HWRE 的 L1**：文档把 HWRE 描述为 GUI + 文件 + test method API + CPI；`FW_TASK` 是被仿真的 test method API 类型（`02.08.04.32.02.06.04`），不是 L1 命令。
- **执行 test program 的 L1 / L2**：未找到整条 test program 执行的 firmware 命令或 C++ test method API；L3 有 HVM、CPI 与 `DataManager` 的 `dm_testprog`。
- **加载 Execution Input 的 L1 / L2**：未找到加载 execution input 的 firmware 命令或 C++ test method API；`DataManager` 的 `dm_procdata` 只在 TPI/CPI 文件操作侧（`02.09.01.09.02`）。
- **执行 workorder 的 L1 / L2 / L3**：文档只描述 Operation Control GUI 与各用户 home 目录下的 workorder 文件（`02.09.01.05.05.01`）；本次未找到程序化执行 workorder 的接口。

## 参数级对应：flag 名

`02.08.04.32.01.02.07.01` 把 GUI 名、文件关键字与 API 取值并排说明：

> Values on and off in the description are for the GUI. These values correspond to 1 and 0 in the testflow file or APIs.

本阶段所有 flag 都没有 L1 命令对应；下表按「有没有 L2/L3 设置接口」分组（这是对简报「按 L1 分组」的补充说明，因为 L1 全为空）。

| 组 | 数量 | 参数 |
|---|---|---|
| testflow flags：有 `SET_TESTFLOW_FLAG`（L2）与 `SetTestflowFlag`（L3/CPI）按名设置 | 21 | `buffer_testflow_log`、`check_testmethod_api`、`debug_analog`、`debug_mode`、`global_hold`、`global_overon`、`hold_on_fail`、`limits_enable`、`log_cycles_after`、`log_cycles_before`、`multibin_mode`、`parallel_mode`、`set_bypass_level`、`set_fail_level`、`set_pass_level`、`site_match_mode`、`sqst_mode`、`test_number_enable`、`test_number_inc`、`unburst_mode`、`warn_as_fail` |
| test suite flags：有 `SET_TESTSUITE_FLAG`（L2）与 `TestsuiteProxy.setTestsuiteFlag` / CPI `SetTestsuiteFlagOf*`（L3）设置接口 | 19 | `bypass`、`fail_per_label`、`value_on_fail`、`ffc_enable`、`ffv_enable`、`frg_enable`、`frg_single_shot`、`ffc_on_fail`、`hold`、`hold_on_fail`、`mx_waves_enable`、`output_on_fail`、`output_on_pass`、`value_on_pass`、`per_pin_on_fail`、`per_pin_on_pass`、`set_fail`、`set_pass`、`site_match` |
| test suite flags：不在 `GET_TESTSUITE_FLAG` 名单，但有 L3 `TestsuiteProxy` 枚举 `TESTSUITEFLAG_TEST_LEVEL` | 1 | `test_level` |
| test suite flags：不在 `GET_TESTSUITE_FLAG` 名单，只有 GUI + 文件键 | 1 | `override_test_number` |
| site control flags：无 L1；`site_match` 另有 `TestsuiteProxy.setSiteMatch`，`force_serial` 为只读，其余只在 GUI / 文件 | 5 | `force_serial`（GUI `Allow Parallel`）、`site_control`、`size_cycle`（GUI `Size, Cycles`）、`site_sequence`（GUI `#1 … #n`）、`site_match` |

**读法**：testflow flag 的 21 项与 test suite flag 的 19 项都能用「flag 名 + 值」的通用 API 设置；`test_level` / `override_test_number` 在 07.04 有 GUI 与文件键，但 `GET_TESTSUITE_FLAG` 的名单未列，其中 `test_level` 另在 `TestsuiteProxy` 的 `TestsuiteFlag` 枚举中出现。`site_match` 同时出现在 test suite flags 与 site control flags，本表按两处原文各列一次。`GET_TESTSUITE_FLAG` 另列 3 个只读 flag `force_serial` / `executed` / `passed`，其中 `force_serial` 对应 GUI 的 `Allow Parallel`，不在 07.04 的 21 项表里（`02.07.04.01.100`、`02.08.04.32.01.02.07.05`）。

## 不写进本页的对应

- **Overon**：它是 testflow flag `global_overon` 加 bin 级 overon flag 的组合（`02.08.04.32.02.03.02`），不单独成行；flag 层已在「设置 testflow flag」行覆盖。
- **测量 test time**：`02.08.04.32.02.03.04` 是 GUI 操作流程（`debug_mode` 设 3/4、用 `sublevel_dialog` application model、从 supervisor mode 执行 workorder）；没有独立的 L1/L2/L3 对应物，不单列。
- **统计执行路径**：`02.08.04.32.02.03.03` 的做法是插入 Assign Value 节点并在 bin Description 里写 `path_1=@{path_1}, path_2=@{path_2}`，结果落到 data log 文件；这是 results 阶段的日志侧，不单列。
- **把用户自定义 testflow 加到 Run 菜单**：`02.08.04.32.02.03.05` 是 GUI 配置（Run dialog 的 Common 页），没有其它层对应，不单列。
- **SmartShell**：`02.15` 的 `Functional changes` 写 `Introduced in SmarTest 8.2.5`；本 wiki 面向 7.10.3，不能当作本阶段的 L3 入口。

## 相关

- 单层细节：[[run]]
- 格式样板：[[mapping-project]]
