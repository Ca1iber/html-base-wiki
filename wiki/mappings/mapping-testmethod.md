---
type: mapping
title: Test Method / 测试方法 — 跨层映射
tags: [mapping, testmethod, utm, test-method-api, parameters, limits, testflow-file]
layer: n/a
stage: testmethod
related:
  - "[[testmethod]]"
sources:
  - 01_Getting_started/01.06_Test_methods/01.06.01_Test_Method_Introduction.htm
  - 01_Getting_started/01.06_Test_methods/01.06.02.01_1._Create_a_Test_Method_Project.htm
  - 01_Getting_started/01.06_Test_methods/01.06.02.02_2._Create_a_Test_Method_Class.htm
  - 01_Getting_started/01.06_Test_methods/01.06.02.04_4._Build_the_project_to_get_the_universal_test_method_library.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.03.06_Executing_firmware_commands_from_within_a_program.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.01.01_Test_Method_Program_Introduction.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.01_Universal_test_method_concept.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.01.01_Test_method_executor.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.01_How_to_create_a_universal_test_method_project.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.02_How_to_create_a_universal_test_method_class.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.03_How_to_create_and_execute_a_universal-test-method-based_testflow.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.04_How_to_debug_a_universal_test_method.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.03_Managing_the_universal_test_method_libraries.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.03.01_How_to_install_a_universal_test_method_library_for_system_wide_usage.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.09_How_to_use_test_method_snippets_in_the_programming.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.03.04_Executing_an_AC_Test.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.03.06_Judging_Test_Results.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.03.07_Logging_Data.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.10_Executing_Firmware_Commands.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.12_Controlling_sequencer_status.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.19_tmm_console.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.02_addLimit.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.03_addParameter.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.77_FW_TASK.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.174_PUT_DATALOG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.181_REGISTER_TESTMETHOD.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.241_TEST.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.244_TESTSET.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.250_TMLimits.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.02.16_TestMethodParameterProxy.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.02.01.04_Inserting_a_test_suite_into_the_testflow.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.02_Parameters_page.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.03_Tests_page.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.04_Testflow_Properties_view.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.05_Testflow_file.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.21_HpFwTask.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.01_How_to_use_the_test_suite_control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01_TestsuiteProxy.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.01_TestsuiteProxy.attachTestmethod.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.02_TestsuiteProxy.executeActiveSites.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.03_TestsuiteProxy.executeSiteInFocus.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.10_selectTestmethodExecutor.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.12_TestsuiteProxy.getTestmethodLimitValue.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.14_TestsuiteProxy.getTestmethodParameterNames.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.15_TestsuiteProxy.getTestmethodParameterValue.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.16_TestsuiteProxy.getTestmethodUserDefinedLimitNames.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.23_TestsuiteProxy.isPass.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.31_TestsuiteProxy.setTestmethodLimits.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.32_TestsuiteProxy.setTestmethodParameterValues.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.01_Generating_test_numbers_from_the_SmarTest_GUI.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.01.03_Saving_test_numbers_as_TMLimits_CSV_files.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.01.03.01_Structure_of_a_TMLimits_CSV_file.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Test Method / 测试方法 — 跨层映射

> 同一件事在 GUI、文件、L1 命令、L2 API、L3 接口上各有说法。本页只负责把它们对齐；
> 单层的完整说明在 [[testmethod]]，不在这里重复。

**读法。** `?` = 本页没找到证据；`—` = 这一层不存在这个对应物（本页没有使用 `—` 档）。
所有结论均为文档事实或明确标注的推断，不据文档推断机台行为。

## 对照表

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 建 UTM 工程 | C/C++ perspective → Project Explorer 右键 `New > Test Method Project`；默认名 `act299_tml`（`01.06.02.01`、`02.07.02.02.01`） | 工程目录（默认与 device 目录同级），含 `.project`、`.cproject`（`02.07.02.02.01`、`02.07.02.01`） | `?` | `?` | `?` |
| 实现 test method 类 | `New > Test Method Class` 向导；类名须大写开头；在 Parameters/Limits 区加参数与限值名（`02.07.02.02.02`） | C++ class implementation file（`.cpp`，可选 `.h`）（`02.07.02.01`、`02.07.02.02.02`） | `?` | `initialize()` / `run()` 等类成员；`addParameter`/`addLimit` 只能在 `initialize()`，其余 API 只能在 `run()`（`02.07.02.01`） | `?` |
| 构建 UTM library | 工程右键 `Build Project`（`02.07.02.02.02`；`01.06.02.04` 同一步） | `Debug/lib<ProjectName>.so`（示例 `/home/demo/devices/act299_tml/Debug/`）（`02.07.02.01`、`02.07.02.02.02`） | `?` | `?` | `?` |
| 注册 / 绑定到测试套件 | Testflow Editor 双击 test method 名 → `...` → `Select Test Method` 对话框（`02.07.02.02.03`） | 源码里的 `REGISTER_TESTMETHOD`；testflow 文件 `testmethods` 节的 `testmethod_class = "..."`（`02.07.04.01.181`、`02.08.04.32.03.05`） | `?` | `REGISTER_TESTMETHOD("identifier", class)`（`02.07.04.01.181`） | `TestsuiteProxy.attachTestmethod()`（`02.09.01.14.02.01.01`） |
| 定义输入/输出参数 | 建类向导的 Parameters 区；测试套件 `Parameters page` / Properties view 改值（`02.07.02.02.02`、`02.08.04.32.03.01.02`） | testflow 文件 `testmethodparameters` 节（保存每个 `tm_N` 的参数值）（`02.08.04.32.03.05`） | `?` | `addParameter()`（仅 `initialize()`）；`getParameter()` / `setValueAsString()` / `TestMethodParameterProxy`（`02.07.04.01.03`） | `getTestmethodParameterNames()` / `getTestmethodParameterValue()` / `setTestmethodParameterValues()`（`02.09.01.14.02.01.14`、`.15`、`.32`） |
| 定义限值 | 向导 Limits 区只加名字；值在 `Tests page` / Properties view 填（`02.07.02.02.02`、`02.08.04.32.03.01.03`） | testflow 文件 `testmethodlimits` 节（`02.08.04.32.03.05`） | `?` | `addLimit()`（默认 `NA`）；`LIMIT` / `TMLimits`；`TEST()` 按 `testname` 取限值（`02.07.04.01.02`、`02.07.04.01.241`） | `getTestmethodDefaultLimitNames()` / `getTestmethodUserDefinedLimitNames()` / `getTestmethodLimitValue()` / `setTestmethodLimits()`（`02.09.01.14.02.01.11`、`.16`、`.12`、`.31`） |
| 外部 CSV 限值与 test number | Test Program Explorer → `Device Information > <Test Table>` → `New`，存到 `testtable/`（`02.10.01.08.01.01.03`） | `<device_dir>/testtable/*.csv`（两行表头 + 每 test 一行）（`02.10.01.08.01.01.03`、`.03.01`） | `?` | `TMLimits::load()` / `setTestMode()`（`02.07.04.01.250`） | `?` |
| 执行测试 | Flow Sequence/Data Editor 右键 `Run Testflow`，或 Test Program Explorer 右键 `Run`（`02.07.02.02.03`） | `?` | `?` | `EXECUTE_TEST` 或 `START_TEST`+`WAIT_TEST_DONE`；`DIGITAL_CAPTURE_TEST`；`FUNCTIONAL_TEST`（`02.07.03.03.04`） | `TestsuiteProxy.executeActiveSites()` / `executeSiteInFocus()`（`02.09.01.14.02.01.02`、`.03`） |
| 判定 pass/fail | `?` | `?` | `?` | `TEST()`；`TESTSET` 的 judgeAndLog 系列（`02.07.04.01.241`、`02.07.04.01.244`） | `TestsuiteProxy.isPass(site)`（`02.09.01.14.02.01.23`） |
| 写 event data log | 开 `log_events_enable`，测试套件 flag `output_on_pass`/`output_on_fail`，报告器选 `EventFormatter`（`02.07.03.03.07`） | `?` | `?` | `TEST()` / `PUT_DATALOG()` / `WAVE_LOG`（`02.07.03.03.07`、`02.07.04.01.174`） | `?` |
| 从程序执行 firmware command | `?` | `?` | `DFCM`、`PTST?`（示例）；`SQGB`/`SQGB?`（`02.07.03.10`、`02.07.03.12`） | `FW_TASK()`；`BEGIN_EXTENSION()` / `END_EXTENSION()`；或 `SEQUENCER_STATUS`（`02.06.01.03.06`、`02.07.04.01.77`） | `HpFwTask()`（user procedure / TPI）（`02.06.01.03.06`、`02.09.01.09.21`） |
| 查看 / 终止 executor | `Run > Terminate Test Method Execution`；`Project > Build All`（`02.07.02.01.01`） | `?` | `?` | `?` | `tmm_console -e stopAll` / `pid` / `list types` / `dump types` / `dumpTimeLogger`（`02.07.03.19`） |
| 调试 test method | Debug perspective；`Start Test Method Debug`；断点；Console `p variable1`；Preferences > Testflow Tool 勾选第二 executor（`02.07.02.02.04`、`02.07.02.01.01`） | `?` | `?` | `?` | `selectTestmethodExecutor(2)`（debug purpose）（`02.09.01.14.02.10`） |
| 插入 test method 代码片段 | `Window > Preferences > C/C++ > Editor > Templates`；编辑器里打前缀 + `Ctrl+Space`（`02.07.02.09`） | `/opt/hp93000/soc/testmethod/library/testmethodsnippet.xml`（`02.07.02.01`；另一路径写法见 `02.07.02.09`） | `?` | `?` | `?` |

> **`tmm_console` 的层归属**：[[testmethod]] 的对象表把它记作 L2（那里的 L2 指 test method 运行时/工具链，
> UTM executor 也在同一组）；本表按「外部命令行入口」把它放进 L3。
> 两处不矛盾，是「所属工具链」与「接口层」两个维度。

## 证据分档（逐格）

`①` = 文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，另一侧写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 建 UTM 工程 | ① | ① | ③ | ③ | ③ |
| 实现 test method 类 | ① | ① | ③ | ① | ③ |
| 构建 UTM library | ① | ① | ③ | ③ | ③ |
| 注册 / 绑定到测试套件 | ① | ① | ③ | ① | ① |
| 定义输入/输出参数 | ① | ① | ③ | ① | ① |
| 定义限值 | ① | ① | ③ | ① | ① |
| 外部 CSV 限值与 test number | ① | ① | ③ | ① | ③ |
| 执行测试 | ① | ③ | ③ | ① | ① |
| 判定 pass/fail | ③ | ③ | ③ | ① | ① |
| 写 event data log | ① | ③ | ③ | ① | ③ |
| 从程序执行 firmware command | ③ | ③ | ① | ① | ① |
| 查看 / 终止 executor | ① | ③ | ③ | ③ | ① |
| 调试 test method | ① | ③ | ③ | ③ | ① |
| 插入 test method 代码片段 | ① | ① | ③ | ③ | ③ |

**总数：14 行；① 38 格、② 0 格、③ 32 格。**

## ① 文档明说对应

**1. 建 UTM 工程 → 工程目录与 `.project` / `.cproject`**（`01.06.02.01`、`02.07.02.02.01`、`02.07.02.01`）

> In the C++ perspective, right-click in the Project Explorer and select New > Test Method Project from the shortcut menu.

> The default location of the project is in the same directory with the device directory.

> This directory contains two project files .project and .cproject.

> A universal test method project directory must be outside of any device directory and any Eclipse project directory.

**2. 建类向导 → C++ class implementation file → `initialize()` / `run()` 的限制**（`02.07.02.02.02`、`02.07.02.01`）

> In the C/C++ perspective, right-click the test method project and select New > Test Method Class.

> A test method class is a C++ class implementation file. This is the test method source file. It always contains the following methods:

> The APIs addParameter() and addLimit() are used in the method to define parameters and limits for the test method. Other test method APIs for setup, execution, and result calculation cannot be used in this function.

**3. `Build Project` → `Debug/` 下的 UTM library**（`02.07.02.02.02`、`02.07.02.01`、`01.06.02.04`）

> To build the project, right-click the test method project in the C/C++ perspective and select Build Project.

> When you build a test method project, a Debug directory, which holds the test method library and the compilation related files, will be created in the test method project directory.

> You will find the test method library in the Debug sub-directory of the test method project directory. The test method library is located in the directory /home/demo/devices/act299_tml/Debug/.

**4. 注册 / 绑定到测试套件：Select Test Method 对话框、testflow `testmethods`、`REGISTER_TESTMETHOD`、`TestsuiteProxy.attachTestmethod()`**（`02.07.02.02.03`、`02.07.04.01.181`、`02.08.04.32.03.05`、`02.09.01.14.02.01.01`）

> To select another test method for the test suite, double click the test method name and click the ... button on its right side. The Select Test Method dialog box will be displayed.

> This API makes a universal test method class visible in the testflow. It is used at the end of a test method class.

示例代码（`02.07.04.01.181`）：

```
REGISTER_TESTMETHOD("AcTest.FunctionalTest",FunctionalTest);
```

> In the test method project ac_tml, the above code is to make the test method class FunctionalTest visible in the testflow.

testflow 文件的 `testmethods` 节：

```
testmethods
tm_1:
testmethod_class = "ac_tml.AcTest.FunctionalTest";
```

`TestsuiteProxy.attachTestmethod()` 的参数表把同一个全名写成：

> The full name of the test method like "ac_tml.AcTest.FunctionalTest".

> This function attaches a test method to the test suite. All defined parameters with their default values and all defined limits with empty values will be attached to the test flow in their definition order.

**5. 参数：向导 / Parameters page → testflow `testmethodparameters` → `addParameter()` → `TestsuiteProxy` 参数成员**（`02.07.02.02.02`、`02.08.04.32.03.01.02`、`02.08.04.32.03.05`、`02.07.04.01.03`、`02.09.01.14.02.01.14`、`.32`）

> To add input parameters to the test method click Add on the right side of the Parameters area.

> The Parameters page contains the parameter setup information for test methods.

testflow 文件的 `testmethodparameters` 节（保存每个 `tm_N` 的值）：

```
testmethodparameters
tm_1:
"testName" = "Functional";
"output" = "ReportUI";
```

> This API is used within the initialize() function of a test method class to define test method parameters.

> This function gets all the parameter names of the attached test method. The parameters are returned in the order of definition.

> This function sets values to the test method parameters. Only the specified parameters will be changed.

**6. 限值：向导 / Tests page → testflow `testmethodlimits` → `addLimit()` / `TEST()` → `TestsuiteProxy` 限值成员**（`02.07.02.02.02`、`02.08.04.32.03.01.03`、`02.08.04.32.03.05`、`02.07.04.01.02`、`02.09.01.14.02.01.11`、`.12`、`.16`、`.31`）

> Only limit names can be specified here. The limit values are set and modified in the tabular testflow editor.

> The Tests page shows result limit ranges for the tests defined in the test method.

> The content of the Test Name column is taken from the testname parameter of the TEST API, displaying the test to which the limit applies.

testflow 文件的 `testmethodlimits` 节：

```
testmethodlimits
tm_1:
"Functional" = "":"NA":"":"NA":"":"":"";
tm_2:
"passVolt_mV" = "200":"GE":"800":"LE":"":"":"0";
```

> This API adds a limit to the test method. The default values ('NA') will be added to the limit.

> This function gets all used default limit names from the testflow.

> This function gets all limit names defined in the test methods of the test flow.

> This function gets the value of a test method limit. The returned value is in LimitValue struct. LimitValue includes low limit value, low limit symbol, high limit value, high limit symbol, unit and test number offset.

> This function sets values for the limits and test numbers defined in test method, test method API and test suite view.

**7. 外部 CSV：Test Program Explorer 的 `<Test Table>` → `testtable/*.csv` → `TMLimits::load()`**（`02.10.01.08.01.01.03`、`02.10.01.08.01.01.03.01`、`02.07.04.01.250`）

> In the test program explorer, right-click the Device Information > <Test Table> entry. From the shortcut menu, choose New.

> Enter a name for the file and save it in the testtable/ directory inside the active device directory.

> A TMLimits CSV file is a standard CSV file with a specified column structure.

> A TMLimits CSV file contains two header rows plus one row for each test.

> The TMLimits class lets you control limits and test numbering in your testflow with data from a CSV file.

> Access the CSV file from your test methods using the TMLimits API calls.

**8. 执行：`Run Testflow` → 执行 API → `TestsuiteProxy` 执行成员**（`02.07.02.02.03`、`02.07.03.03.04`、`02.09.01.14.02.01.02`、`.03`）

> To execute the testflow, right-click in the Flow Sequence Editor or Flow Data Editor and select Run Testflow.

> To execute an AC test, use the following APIs according to the test type.

该页表格把 AC measurement / digital capture / digital functional 分别对到 `EXECUTE_TEST`（或 `START_TEST`+`WAIT_TEST_DONE`）、`DIGITAL_CAPTURE_TEST`、`FUNCTIONAL_TEST`（`02.07.03.03.04`）。

> This function executes this test suite on the active sites.

> This function executes the test suite on the site in focus.

**9. 判定：`TEST()` / `TESTSET` → `TestsuiteProxy.isPass()`**（`02.07.04.01.241`、`02.09.01.14.02.01.23`）

> This API judges the test data as pass/fail and logs it.

> The judgeAndLog APIs replace the existing TEST APIs for improved usability. It is recommended that you use the judgeAndLog APIs. The TEST APIs are reserved for backward compatibility and may be removed from a future release.

> This function gets the pass/fail result of the test suite execution. True is returned when the execution passed or the set_pass flag is on. False is returned when the execution failed, the set_fail flag is on or the test suite is not executed.

**10. event data log：GUI flags → `TEST()` / `PUT_DATALOG()`**（`02.07.03.03.07`、`02.07.04.01.174`）

> A testmethod-based testsuite performs the event data logging at the execution of the TEST and PUT_DATALOG API.

> To enable the event data logging, set the log_events_enable system flag to "on", set either output_on_pass or output_on_fail testsuite flag to "on".

> Further, you should set the report formatter to the "EventFormatter" which retrieves the event record in the data log stream and display the formatted data in the report window.

> This API logs array data such as an analog waveform data with captions that is held in the class object created by the WAVE_LOG and SCATTER_LOG APIs at the certain condition.

**11. 从程序执行 firmware command：L1 命令 ↔ `FW_TASK` ↔ `HpFwTask`**（`02.06.01.03.06`、`02.07.03.10`、`02.07.03.12`、`02.07.04.01.77`、`02.09.01.09.21`）

> You can execute a firmware command from a test method with the FW_TASK API.

> From a user procedure, you can execute firmware commands with the HpFwTask function.

> The FW_TASK API executes a firmware command, and receives the firmware output if the firmware command returns it.

`02.07.03.10` 的示例同时给出 firmware command 字符串与 `FW_TASK` 调用：

```
STRING dfcm("DFCM 1,4000,50,-1.0,1.00,4000,5,NGNG,(CP)\n");
STRING ptstq("PTST? 1,NONE,CVAL\n");
```

sequencer 控制也给了两种写法：

> you can control the sequencer status explicitly with the test method API SEQUENCER_STATUS-(Sequencer) or with the firmware command SQGB, SQGB? - (SeQuencer GloBal).

> This procedure allows direct access from a C program to the system hardware at firmware level, but will not automatically handle site focus as test method APIs do.

**12. 查看 / 终止 executor：GUI 菜单 ↔ `tmm_console`**（`02.07.02.01.01`、`02.07.03.19`）

> To terminate a test method executor, in SmarTest Eclipse Workcenter you can click Run > Terminate Test Method Execution or you can click Project > Build All.

> You can also terminate both executors from command line with $ /opt/hp93000/soc/testmethod/bin/tmm_console -e stopAll.

> tmm_console can be used to get the information from the test method executor shared memory or perform certain simple operation on the test method executors.

`02.07.03.19` 的常用参数表把 `stopAll` 对到「终止两个 executor」、`pid` 对到当前 executor 进程号、`list types` 对到本 device 的可用 test method、`dump types` 对到全部可用 test method 的详细信息、`dumpTimeLogger` 对到执行时间日志。

**13. 调试：Debug perspective ↔ 第二 executor 的 L3 选择**（`02.07.02.02.04`、`02.07.02.01.01`、`02.09.01.14.02.10`）

> The debugging of universal test methods is done in the Debug perspective of SmarTest.

> In the C/C++ perspective, click the button Start Test Method Debug

> p variable1 prints the value of variable1 and p testmethod_api executes the testmethod_api and prints the execution returned value.

> In Window > Preferences > Advantest V93000 > Testflow Tool, there is an option Execute selected UTM Test Method as separate process (to avoid blocking).

> To use the second executor, check this option.

> 2: the second executor for debug purpose and non-production execution.

**14. 代码片段：Templates 页 ↔ XML 文件**（`02.07.02.09`、`02.07.02.01`）

> The test method snippets are used and managed via the EWC C/C++ Templates feature. This feature can be accessed in the EWC through Window > Preferences > C/C++ > Editor > Templates.

> The system-provided test method snippets are imported automatically in the current workspace from the file /opt/hp93000/soc/segements/tml/testmethodSnipptets.xml.

> In the test method editor, type in the first several letters of the snippet and press the key Ctrl + Space.

> These snippets are included in the snippet file /opt/hp93000/soc/testmethod/library/testmethodsnippet.xml.

## ② 文档之间有链接

**本页没有只用 ② 支撑的格子。** 以下链接只作旁证，不单独填格：

- `02.07.04.01.02` 的 `Related information` 链到 Limits tab 与 Properties view，但该页正文已明说限值要在那里填，因此第 6 行的 GUI 是 ①，不是 ②。
- `02.06.01.03.06` 链到 `HpFwTask` 与 `FW_TASK`，但该页正文同时写明两种情况，因此第 11 行的 L2/L3 是 ①。
- `02.07.02.02.03` 链到 Testflow Tool、special test suite；这些只证明「该去看那一篇」，不证明层级等价。
- `02.09.01.14.02.10` 链到 how-to 与 `getTestmethodExecutorIndex()`；同为导航链接。

**跨章重复投放已剔除。** `SpecVariable`、`SpecValue`、`OptionList`、`FileString`、`TestMethodParameterProxy` 在 `02.07.02.13.*` 与 `02.07.04.02.*` 各有一个字节数相同的副本（例如两个 `TestMethodParameterProxy` 都是 19240B），副本之间互链。这类链接是同一篇文档的两处投放，不是跨层证据，本页未用。1.06 的四步教程与 `02.07.02.02.*` 的对应步骤是同一主题的两处投放，互链同样只作导航。

## ③ 只有单侧材料的格子

以下逐条说明 `?` 的原因；`?` 一律表示「本页没找到证据」，不表示「这一层不存在」。

- **建 UTM 工程（L1 / L2 / L3）**：L1 是本次没找到——`02.06` 命令章没有建工程命令；L2/L3 是文档没写——工程由向导创建，没有对应的 test method API 或外部控制接口。
- **实现 test method 类（L1 / L3）**：L1 本次没找到类定义/成员函数的 firmware 命令；L3 文档没写，类实现不是外部控制对象。
- **构建 UTM library（L1 / L2 / L3）**：L1 本次没找到；L2/L3 文档没写，构建是 IDE 动作。
- **注册 / 绑定到测试套件（L1）**：本次没找到把 test method 绑定到测试套件的 firmware 命令；`02.06.01.03.06` 只讲从程序里执行命令。
- **定义输入/输出参数（L1）**：本次没找到参数定义或赋值的 firmware 命令。
- **定义限值（L1）**：本次没找到限值的 firmware 命令。
- **外部 CSV 限值与 test number（L1 / L3）**：L1 本次没找到；L3 本次没找到直接 load CSV 的 `TestsuiteProxy` 成员——它能读写已定义的限值，不能选 CSV 文件。
- **执行测试（文件 / L1）**：文件列本次没找到 testmethod 阶段的执行产物（结果与数据流属 results）；L1 本次没找到「执行 test method」的 firmware 命令，执行由 testflow / executor 触发。
- **判定 pass/fail（GUI / 文件 / L1）**：GUI 只有 Properties view 的 `Results(Site in Focus)` 显示结果，没有判定操作（本次没找到）；文件本次没找到判定产物；L1 本次没找到判定命令。
- **写 event data log（文件 / L1 / L3）**：文件列本次没找到 testmethod 阶段的日志文件（data log stream / report 属 results）；L1 本次没找到；L3 本次没找到外部控制日志的接口。
- **从程序执行 firmware command（GUI / 文件）**：GUI 文档没写，该操作在源码里；文件列本次没找到专属产物——命令字符串写在 `.cpp` 里，不算本阶段的产物文件。
- **查看 / 终止 executor（文件 / L1 / L2）**：文件本次没找到；L1 本次没找到；L2 文档没写，executor 是进程，不是 test method API。
- **调试 test method（文件 / L1 / L2）**：文件本次没找到（调试不产生产物文件）；L1 本次没找到；L2 文档没写（调试器不是 API）。
- **插入 test method 代码片段（L1 / L2 / L3）**：L1 本次没找到；L2 文档没写（片段是源码文本，不是 API）；L3 本次没找到。

**本页没有任何 `—` 格。** 所有空白都是 `?`——「本页没找到证据」；`—` 表示这一层不存在这个对应物，本页没有足够结论去写 `—`。

## 参数级对应：`addParameter` 的参数类型（9 项）

本阶段没有像 `.technology` 那样的固定参数**名**清单——参数名由用户在向导或 `addParameter()` 里定义；可枚举的是参数**类型**。按「有没有 L1 对应」分组：

| 组 | 数量 | 类型（GUI Type 字段 ↔ `addParameter` 的 `parameterType`） |
|---|---|---|
| 有 L1 对应 | 0 | 无 |
| 无 L1 对应 | 9 | `int`、`double`、`string`、`PinString`、`SpecVariable`、`SpecValue`、`ContextPins`、`OptionList`、`FileString` |

**读法。** 9 个类型都只在 GUI 与 L2 之间对应（建类向导的 Type 字段 ↔ `addParameter` 的字符串参数），没有任何类型对应到 firmware 命令参数。向导列 `FileString`，而 `addParameter` 页的类型表不含它——这是源文档自身的不一致，已在 [[testmethod]] 的「文档内不一致」记录，不自行选一个当答案。

**推断（不升级为①）：** `getTestmethodLimitValue()` 返回的 `LimitValue` 字段（low value/symbol、high value/symbol、unit、test number offset）与 testflow 文件 `testmethodlimits` 的 7 段元组（如 `"200":"GE":"800":"LE":"":"":"0"`）看起来同构；文档没有把两者并排说明，因此只作观察。

## 不写进本页的对应

- **Test Suite Control API 的适用范围**：`02.09.01.14` 明说「Only UTM-based test suites are supported with these APIs. This is a set of independent APIs. They cannot be used in test method programming and also cannot be used in parallel with HVM API and BLC API by the same client process.」因此它只作为 L3 列里的 `TestsuiteProxy` 成员出现，不单列一行。
- **TPI `DataManager` 没有 `dm_testmethod`**：`02.09.01.09.02` 的 Fid 表列出 `dm_testflow`（testflow file）与 `dm_testprog`（test program），没有 test method 库文件的 File ID；因此 `DataManager` 不是管理 UTM 库的 L3 入口。
- **系统级安装是文件拷贝**：`02.07.02.03.01` 只有「Copy the test method shared library (*.so) to the directory /var/opt/hp93000/soc/testmethod/.」这一步，没有专属 API 或控制命令，故不进六列表。
- **外部 C/C++ 库 preload**：`02.07.02.01` 只说外部库可在 test method library 之前按 `preload` 机制加载，并给出三个 preload 目录；这是文件层机制，没有 GUI / L1 / L2 / L3 入口，不单列行。
- **HVM / BLC**：本次按标题与首段检索 `02.09.01.10`（HVM）与 `02.09.01.11`（BLC），只命中 BLC 的 `Variable access API`（外部程序访问 application model 变量），没有 test method 控制成员。这是检索结果，不是「不提供」的全称断言。
- **纯 L2 子框架**：`02.07.08`–`.13`（CCF、d2s、SmartCalc、ORE、PAT、SmartRDI）与 274 个顶层 API 没有独立的 GUI / 文件 / L1 / L3 对应物，本页不逐条展开；单层细节见 [[testmethod]]。

## 相关

- 单层细节：[[testmethod]]
- 格式样板：[[mapping-project]]
