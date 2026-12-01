---
type: mapping
title: Results / 数据与判定 — 跨层映射
tags: [mapping, results, error-map, datalog, edl, stdf]
layer: n/a
stage: results
related:
  - "[[results]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.01_Error_Map.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.02_Using_the_Error_Map_Tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.03.02.03_Error_map_tabs.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.04_Result_Configuration.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.04.01_Result_Mode.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.04.02_Execution_Mode.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.04.03_Advanced.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.05.01_Hiding_the_upload_of_the_error_map.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.08.06_Print_Error_Map_Data.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.06_Datalog_Control_Tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.06.01.01_Setting_the_data_log_general_information_in_the_Datalog_Control_tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.06.01.02_Setting_the_data_log_output_information_in_the_Datalog_Control_tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.13.01_Principles_of_operation_of_the_Integrated_Result_Tool.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.104_EMBS__Error_Map_Block_Size.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.207_RRDF_-__Result_Retention_area_DeFinition.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.208_RRSC_-__Result_Retention_area_Select_for_Capture.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.209_RRUD_-__Result_Retention_area_UnDefine.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.212_RRSU___Result_Retention_area_Select_for_Upload.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.01.02.01.02.05_Possible_combinations_of_CYRM__CYRP__and_DCRM.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.01.02.01.02.06_Location_of_the_detailed_Error_Map.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.01.02.01.04_Configuration_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.01.02.01.05_Dealing_with_storage_problems_on_Smart_Scale_systems.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.01.02.02.01_Retrieving_edge_information_by_repeating_the_test.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.01.02.01.06_Result_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.02_CHER__-__CHeck_ERrors.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.05_CYRM__CYRM__-__CYcle_Resolution_Mode.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.06_CYRP__-__CYcle_Resolution_Parameter.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.10_DCRM__DCRM__-__Digital_Compare_Result_Mode.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.13_DCRT__DCRT__-__Digital_Compare_Result_Target.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.18_EMAP__-__Error_MAP.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.22_ERMP__-__ERror_MaP.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.25_FTST__-__Functional_TeST.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.30_PASS__-__PASS_or_fail_result.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11.02.32_SQIB__SQIB__-__SeQuencer_Interrupt_Behavior.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.62_ERROR_MAP_TEST.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.62.01_PIN_ERROR_MAP_TEST.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.88_GET_FUNCTIONAL_RESULT.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.174_PUT_DATALOG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.189_RESULT_AREA_CONFIG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.191_RESULT_CONFIGURATION.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.231.29_SMC_PUT_DATALOG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.244.09_TESTSET__.judgeAndLog_FunctionalTest.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12_Offline_Result_Emulation.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.01_HVM_API_Introduction.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.08_EDL_logging_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.08.01_IssueEDLEvent.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.08.02_MoveEDLStream.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.10_Test_result_display_update_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.10.01_UpdateResultDisplay.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.02_TestsuiteProxy.executeActiveSites.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.23_TestsuiteProxy.isPass.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.16.02_How_to_capture_the_test_result_in_real_time.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.02_Data_Logging_Profiles.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.02.02_Loading_a_data_logging_profile.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.02.06_Profile_Editor.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.02.08_Data_logging_profile_API.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.01.03_How_event_data_logging_works.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.04_Data_Retrieval_Library.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.10_Appendix_B__The_DRLDump_Tool.htm
  - 02_System_reference/02.10_Data_Logging/02.10.02_Event_Formatter.htm
  - 02_System_reference/02.10_Data_Logging/02.10.02.11_Running_report_formatters_as_standalone_tools.htm
  - 02_System_reference/02.10_Data_Logging/02.10.03.02.01_Starting_the_formatter.htm
  - 02_System_reference/02.10_Data_Logging/02.10.03.02.03_Generating_STDF_from_the_Testflow_Editor.htm
  - 02_System_reference/02.10_Data_Logging/02.10.03.04.01_Configuring_the_STDF_file_locations.htm
  - 02_System_reference/02.10_Data_Logging/02.10.03.06.01_Checking_the_contents_of_an_STDF_file.htm
  - 01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.01.01_Device_directory_structure.htm
  - 02_System_reference/02.15_SmartShell/02.15_SmartShell.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Results / 数据与判定 — 跨层映射

> 同一件事在 GUI、文件、L1 命令、L2 API、L3 接口上各有说法。本页只负责把它们对齐；
> 单层的完整说明在 [[results]]，不在这里重复。

**读法**：带 `>` 的英文引文是文档事实；「本次未找到」是检索结论，不是「文档不提供」；「推断」只在明确标注处出现。

## 对照表

下文 `row N` 按本表从上到下的顺序编号（row 1 = 读取 / 分析 Error Map 内容）。

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 读取 / 分析 Error Map 内容 | Error Map Tool：`93000 > Results > Error Map`，Overview / Cycles / Edges / Per Pin 四个 tab（`02.08.04.08.02`、`.03.02.03`） | `?` | `EMAP?` / `ERMP?`（`02.06.11.02.18`、`.22`） | `ERROR_MAP_TEST` / `PIN_ERROR_MAP_TEST`（`02.07.04.01.62`、`.62.01`） | `?` |
| 设定 detailed Error Map 的粒度 / 位宽 / 存储位置 | Result Configuration > Result Mode（`02.08.04.08.04.01`） | `?` | `DCRM` / `DCRT` / `DCEL`（`02.06.11.01.02.01.02.05`、`.02.06`、`02.06.11.01.02.01.05`） | `RESULT_CONFIGURATION`（`02.07.04.01.191`） | `?` |
| 开关 edge 级结果 / 重复执行 / 例外 pin | Result Configuration > Execution Mode（`02.08.04.08.04.02`） | `?` | `DCRM` / `CYRM` / `CYRP` / `FTST?`（`02.08.04.08.04.02`、`02.06.11.02.05`、`.06`） | `RESULT_CONFIGURATION::setMultipleExecutions()` / `setResultGranularity()` / `setResultGranularityExceptionPinList()`（`02.07.04.01.191`） | `?` |
| 定义 recording abort 后的行为 | Result Configuration > Advanced（`02.08.04.08.04.03`） | `?` | `SQIB`（`02.06.11.02.32`；链接见 `02.06.11.01.02.01.05`） | `RESULT_CONFIGURATION::setResultStorageIncompleteBehavior()`（`02.07.04.01.191`） | `?` |
| 分配结果区 / hidden upload | `?` | `?`（结果区是内存） | `RRDF` / `RRSC` / `RRSU` / `RRUD`、`EMBS`、`DCGM` / `DCRP` / `DCRM` / `DCRT`、`EMAP?`（`02.06.02.02.207`、`.208`、`.209`、`.212`、`.104`、`02.08.04.08.05.01`） | `RESULT_AREA_CONFIG` / `ERROR_MAP_TEST` / `FW_TASK`（`02.07.04.01.189`、`.62`、`02.08.04.08.05.01`） | `?` |
| 打印 / 导出 Error Map 数据 | Error Map Tool > `File > Print Error Map Data`（`02.08.04.08.06`） | `/device/report`（`02.08.04.08.06`） | `?` | `?` | `?` |
| 执行功能测试并取 pass/fail | Error Map Tool > `Result > Execute`（`02.08.04.08.02`） | `?` | `FTST?` / `PASS?` / `CHER?`（`02.06.11.02.25`、`.30`、`.02`） | `GET_FUNCTIONAL_RESULT()` / `TESTSET().judgeAndLog_FunctionalTest()`（`02.07.04.01.88`、`.244.09`） | `?` |
| 执行 test suite 并取 pass/fail（外部程序） | `?` | `?` | `?` | `?` | `TestsuiteProxy.executeActiveSites()` / `isPass()`（`02.09.01.14.02.01.02`、`.23`） |
| 在测试方法内设定 Error Map 位置 / 记录模式 | `?` | `?` | `DCRT` / `DCRM`（`02.07.04.01.62.01`） | `PIN_ERROR_MAP_TEST::setLocation()` / `setRecordingMode()`（`02.07.04.01.62.01`） | `?` |
| 把测试结果写入数据日志流 | `?` | data log stream（可保存为 EDL 文件）（`02.10.01.04`） | `?` | `PUT_DATALOG` / `SMC_PUT_DATALOG`（`02.07.04.01.174`、`.231.29`） | `?` |
| 外部程序向 EDL 流写事件 / 落盘 | `?` | EDL data collection file（`02.10.03.02.01`） | `?` | `?` | `IssueEDLEvent()` / `MoveEDLStream()`（`02.09.01.11.03.08`、`.08.01`、`.08.02`） |
| 选择 / 加载 data logging profile | Test Program Explorer `<Profile> > Load`；Operation Control 的 Profile list box；Datalog Control 的 Setup tab；Profile Editor（`02.10.01.02.02`、`.06`、`02.08.04.06.01.01`） | `datalog_OFF.prf` / `datalog_ON.prf`；`<device>/profiles/`（`02.10.01.02`） | `?` | `ProfileMgr` / `Profile` / `Rule` / `Property`（`02.10.01.02.08`）；`PUT_DATALOG` 受 profile 控制（`02.07.04.01.174`） | `?` |
| 配置数据日志输出文件 | Datalog Control > File tab（`02.08.04.06.01.02`） | EDL / STDF / text / custom data log / lot summary（`02.08.04.06.01.02`） | `?` | `?` | `?` |
| 按事件读取数据日志流（实时 / 已存文件） | Event Formatter（Report Dialog）（`02.10.02`、`02.09.01.16.02`） | 已存 data log stream / EDL（`02.10.01.04`） | `?` | `?` | `DRL` / `DRLtoASCII`（`02.10.01.04`、`02.10.02.11`） |
| 生成 STDF 文件 | Testflow Editor 执行测试时生成 STDF（`02.10.03.02.03`） | STDF（`$HOME/stdf`、`$HOME/stdf/summary`；`generateStdf` 默认 False）（`02.10.03.04.01`） | `?` | `?` | `dataformatter -d <EDL>`（`02.10.03.02.01`） |
| 核对已存 EDL / STDF 内容 | Integrated Result Tool 加载 EDL / STDF（`02.08.04.13.01`） | EDL / STDF（`02.10.01.10`、`02.10.03.06.01`） | `?` | `?` | `DRLDump` / `STDFreader`（`02.10.01.10`、`02.10.03.06.01`） |
| 更新 test result display | 换 wafer / package 时清空并更新 header / sub-header（`02.09.01.11.03.10.01`） | `?` | `?` | `?` | `UpdateResultDisplay()`（`02.09.01.11.03.10`、`.10.01`） |
| Error Map / report 文件的 load / save / print | Test Program Explorer（`02.09.01.09.02` 说编程接口是交互界面的镜像） | `error map` / `report` 文件（`02.09.01.09.02`） | `?` | `?` | `DataManager`：`dm_emap` / `dm_report`（`02.09.01.09.02`） |

## 证据分档（逐格）

`①` = 本层文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，另一侧写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 读取 / 分析 Error Map 内容 | ① | ③ | ① | ① | ③ |
| 设定 detailed Error Map 的粒度 / 位宽 / 存储位置 | ① | ③ | ② | ① | ③ |
| 开关 edge 级结果 / 重复执行 / 例外 pin | ① | ③ | ② | ① | ③ |
| 定义 recording abort 后的行为 | ① | ③ | ② | ① | ③ |
| 分配结果区 / hidden upload | ③ | ③ | ① | ① | ③ |
| 打印 / 导出 Error Map 数据 | ① | ① | ③ | ③ | ③ |
| 执行功能测试并取 pass/fail | ① | ③ | ① | ① | ③ |
| 执行 test suite 并取 pass/fail（外部程序） | ③ | ③ | ③ | ③ | ① |
| 在测试方法内设定 Error Map 位置 / 记录模式 | ③ | ③ | ① | ① | ③ |
| 把测试结果写入数据日志流 | ③ | ① | ③ | ① | ③ |
| 外部程序向 EDL 流写事件 / 落盘 | ③ | ① | ③ | ③ | ① |
| 选择 / 加载 data logging profile | ① | ① | ③ | ① | ③ |
| 配置数据日志输出文件 | ① | ① | ③ | ③ | ③ |
| 按事件读取数据日志流（实时 / 已存文件） | ① | ① | ③ | ③ | ① |
| 生成 STDF 文件 | ① | ① | ③ | ③ | ① |
| 核对已存 EDL / STDF 内容 | ① | ① | ③ | ③ | ① |
| 更新 test result display | ① | ③ | ③ | ③ | ① |
| Error Map / report 文件的 load / save / print | ① | ① | ③ | ③ | ① |

**总说明**：本页的 `①` 指该格在本层有逐字引文（见 §①），不表示两个格由同一句话绑定；
真正一句跨层绑定的地方另在 §① 和 §② 点明。`②` 只有 3 格（row 2 的 L1、row 3 的 L1 里的
`CYRM` / `CYRP`、row 4 的 L1），其链接强度见 §②。`③` 的 `?` 原因见 §③。本页没有 `—` 格。

## ① 文档明说对应

**1. 读取 / 分析 Error Map 内容**

- GUI（`02.08.04.08.03.02.03`）：
  > The error map tabs present the errors of a particular test setup on a different level of detail.
- 同阶段总述（`02.08.04.08.01`）：
  > All result analysis tools (Error Map Tool, Timing Diagram etc.) use the error map to generate different views to the results you obtain when performing tests.
- L1（`02.06.11.02.18`）：
  > The EMAP? query returns binary data from the detailed Error Map (which contains the error information of the last test execution) in a variety of formats.
- L2（`02.07.04.01.62`）：
  > In conjunction with the PIN_ERROR_MAP_TEST API, this API provides detailed access to functional test results like error counter and fail cycles stored in test processor resources like hardware error counter and error map.

**2. 设定 detailed Error Map 的粒度 / 位宽 / 存储位置**

- GUI（`02.08.04.08.04.01`）：
  > Result Width refers to the resolution of the error code (H/I/L stands for High / Intermediate / Low), Number of Results/Cycle to the result granularity, Edge to Result Mapping to the sub-cycles or result combinations, and Result Storage Location to the selection of the error map location.
- 同页还说明这些参数的作用域：
  > All these parameters are defined on the port level.
- L2（`02.08.04.08.04`）：
  > If you want to store the result configuration, you must create a test method from the RESULT_CONFIGURATION test method API. The following table indicates which member functions of this API correspond to the individual settings of the Result Configuration interface.

同页表格把 `Result Mode` 的 5 个字段分别对到 `setResultWidth()`、`setNumberOfResultsPerCycle()`、`setEdgeToResultMapping()`、`setResultStorageLocation()`、`setResultStorageLocationExceptionPinList()`（`02.08.04.08.04`）。L1 侧的 `DCRM` / `DCRT` / `DCEL` 只能靠链接支撑，见 §②。

**3. 开关 edge 级结果 / 重复执行 / 例外 pin**

- GUI（`02.08.04.08.04.02`）：
  > You activate gathering of two bit codes for all 8 edges by repetition of the test if two bit codes and one result per cycle are requested in the Result Mode tab, and the test fails.
- 同页直接点名 DCRM 与 FTST?：
  > You require the sub-cycle definitions of DCRM to satisfy the conditions for edge retrieval

  > If these conditions are not satisfied, FTST? will quit with an error message.
- L2（`02.08.04.08.04`）：同 row 2 的 `RESULT_CONFIGURATION` 对应句；表格的 `Execution Mode` 三行是 `Multiple Executions` → `setMultipleExecutions()`、`Result Granularity` → `setResultGranularity()`、`Exception list` → `setResultGranularityExceptionPinList()`。

`CYRM` / `CYRP` 只能经链接追到，见 §②。

**4. 定义 recording abort 后的行为**

- GUI（`02.08.04.08.04.03`）：
  > This tab allows you to define how the system is to react to a recording abort when the error map is located in the external memory.
- L2（`02.08.04.08.04`）：同 row 2 的对应句；表格的 `Advanced` 行是 `Behavior when Result Storage was Incomplete` → `setResultStorageIncompleteBehavior()`。
- L1 的 `SQIB` 只能经链接追到，见 §②。

**5. 分配结果区 / hidden upload**

- L1 + L2 在同一段 C++ 例里并置（`02.08.04.08.05.01`）：
  ```cpp
  FW_TASK(
  "DCGM FAIL,STRT,NONE\n"
  "DCRP 102400,(@)\n"
  "DCRM EMAP,8,PF,(@@)\n"
  "DCRT RAM,(@@)\n"
  "RRSC \"EmapArea_100k\"\n" // Select area for result recording
  );
  ```
- L2 侧（`02.08.04.08.05.01`）：
  > The following test method allocates three result areas for the error map data named: EmapArea100k, EmapArea200k and EmapArea300k.

  同段代码使用 `RESULT_AREA_CONFIG resConf("@");`（`02.08.04.08.05.01`）。
- `RESULT_AREA_CONFIG` 的用途（`02.07.04.01.189`）：
  > The RESULT_AREA_CONFIG API specifies the number and size of result areas used for digital hidden upload.
- `RRSC` 与 `DCRT` 的关系（`02.06.02.02.208`）：
  > Recording non-(digital capture), that is, error map results requires DCRT to be configured for RAM.
- 其余保留区命令（依次为 `RRDF` / `RRSU` / `RRUD`，`02.06.02.02.207`、`.212`、`.209`）：
  > Adds an additional result retention area for the given pinlist to the given configuration.

  > Selects the result retention area to be used as upload source area for all subsequent errormap result queries (ERMP? and EMAP?).

  > Removes all previously defined result retention areas.

**6. 打印 / 导出 Error Map 数据**

- GUI（`02.08.04.08.06`）：
  > This window is used to write error map data to a file or to print them directly.

  > On the Error Map Tool menu, click File > Print Error Map Data.

- 文件（`02.08.04.08.06`）：
  > The file is saved in the /device/report directory.

**7. 执行功能测试并取 pass/fail**

- GUI（`02.08.04.08.02`）：
  > To perform the test, on the menu select Result > Execute.
- L1（`02.06.11.02.25`）：
  > The FTST? (Functional TeST) query executes a functional test and returns either a pass or a fail result.
- L1（`02.06.11.02.30`）：
  > The PASS? (Pass or Fail result) query returns a single pass/fail result for the last test performed on the specified pins.
- L1（`02.06.11.02.02`）：
  > The CHER? query indicates if the last test performed passed or failed on the specified pins. A result is returned for each individual pin.
- L2（`02.07.04.01.88`）：
  > Returns the pass/fail result of the last measurement. The measurement can be either a functional test, PPMU, SPMU or DPS measurement.
- L2（`02.07.04.01.244.09`）：
  > This member function of TESTSET performs a pass/fail judgment of a functional test and logs the results.

**注意**：这一行的 L1 / L2 都是 **functional test 级**；L3 的 `isPass()` 是 **test suite 级**，本页不把它填进这一行（见 row 8 与 §③）。

**8. 执行 test suite 并取 pass/fail（外部程序）**

- L3（`02.09.01.14.02.01.02`）：
  > This function executes this test suite on the active sites.
- L3（`02.09.01.14.02.01.23`）：
  > This function gets the pass/fail result of the test suite execution.

  > True is returned when the execution passed or the set_pass flag is on. False is returned when the execution failed, the set_fail flag is on or the test suite is not executed.

**9. 在测试方法内设定 Error Map 位置 / 记录模式**

- L2 → L1（`02.07.04.01.62.01`）：
  > This is similar to the DCRT firmware command.

  > This function calls the DCRM firmware command.
- L2 的用途（`02.07.04.01.62.01`）：
  > This API gives in conjunction with the API ERROR_MAP_TEST detailed access to functional test results like error counter and fail cycles stored in the respective test processor resources like hardware error counter and error map.

**10. 把测试结果写入数据日志流**

- L2（`02.07.04.01.174`）：
  > This API also logs a specified string in the data log stream.
- L2（`02.07.04.01.231.29`）：
  > Logs a specified string into the data log stream by buffering the data log values and executing them as soon as the synchronization point (SMC_SYNCHRONIZE()) is reached.
- 文件（`02.10.01.04`）：
  > For offline analysis of logged data, you can save the data log stream to a file and later access this file in the same way as the data log stream itself.

**11. 外部程序向 EDL 流写事件 / 落盘**

- 文件（`02.10.03.02.01`）：
  > The saved EDL stream can be found in the data collection file located at /var/opt/hp93000/soc/tmp/93k.xxxxx/, where 93k.xxxxx is the session name.
- L3（`02.09.01.11.03.08`）：
  > Two BLC APIs are defined for EDL logging.
- L3（`02.09.01.11.03.08.01`）：
  > This API generates the EDL (event data log) events for the specified SmarTest session. The execution of this API will result in an EDL event created and appended to the system EDL data stream.
- L3（`02.09.01.11.03.08.02`）：
  > This API saves the EDL data collection file located in the SmarTest temp directory to a specified file. If no destination file is specified, the data collection file will be cleared.

**12. 选择 / 加载 data logging profile**

- GUI（`02.10.01.02.02`）：
  > You can load a data logging profile either from the Test Program Explorer, which is part of the Setup perspective or from the operation control window.
- GUI（`02.10.01.02.06`）：
  > With the Profile Editor, you can create your own custom data logging profiles or modify existing profiles.
- 文件（`02.10.01.02`）：
  > A data logging profile is a set of data logging rules that determine which data is logged within the test system and how.

  同页给出两个默认 profile 文件名 `datalog_OFF.prf` 与 `datalog_ON.prf`，并说明可放到 `<device directory>/profiles/`（`02.10.01.02`）。
- L2（`02.10.01.02.08`）：
  > With the data logging profile API you can create and handle data logging profile and their rules and properties.
- L2 → 文件（`02.10.01.02.08`）：
  > Alternatively, a profile can be created and automatically populated when a profile already exists on the file system as follows:
- L2 与 profile 的关系（`02.07.04.01.174`）：
  > You can control the execution of PUT_DATALOG through data logging profiles

**13. 配置数据日志输出文件**

- GUI + 文件（`02.08.04.06.01.02`）：
  > The data log can be output to an EDL file, a STDF file, a text file, a custom data log file or the data log console. The lot summary file or partial lot summary file can be generated.
- GUI 的入口（`02.08.04.06.01.02`）：
  > This is done in the File tab of Datalog Control tool.
- 执行结果（`02.08.04.06.01`）：
  > The data log files and the lot summary file you specified are generated.

**14. 按事件读取数据日志流（实时 / 已存文件）**

- GUI（`02.09.01.16.02`）：
  > To capture the test result in real-time from the data log stream, you can use the Event Formatter or create your own data retrieval routine.
- GUI（`02.10.02`）：
  > The Event Formatter is a report generating tool that is used for interactive debugging.
- 文件（`02.10.01.04`）：
  > For offline analysis of logged data, you can save the data log stream to a file and later access this file in the same way as the data log stream itself.
- L3（`02.10.01.01.03`）：
  > The Event Formatter and the Line Formatter are flexible data retrieval tools based on the Data Retrieval Library.
- L3（`02.10.02.11`）：
  > User-written report formatters and the Event Formatter can be run as stand-alone tools using the DRLtoASCII utility.

**15. 生成 STDF 文件**

- GUI（`02.10.03.02.03`）：
  > If you are running a test from the Testflow Editor and you want to generate STDF, be certain that the following conditions are met:
- 文件（`02.10.03.04.01`）：
  > If generateStdf is set to true, then STDF will be generated according to the settings in the formatter.stdf.main.conf file.

  同页表格写明 `formatter.stdf.generateStdf` 的默认值是 `False (default)`，即不生成 STDF（`02.10.03.04.01`）。
- L3（`02.10.03.02.01`）：
  > To process a saved EDL stream, the formatter can be called from a command line as follows:

  ```
  %dataformatter -d <EDL filename>
  ```

  > The -d option is required and allows you to specify the name of the EDL file to be processed into STDF.

**16. 核对已存 EDL / STDF 内容**

- GUI（`02.08.04.13.01`）：
  > To work with data from an STDF or EDL data log file in the Integrated Result Tool, you first load the file into the tool's Data Log Explorer.
- 文件（`02.10.03.06.01`）：
  > The reader reads an STDF file and writes a list of all records, and of the data stored in all fields of the records, to stdout.
- L3（`02.10.03.06.01`）：
  > The executable of the STDF reader is named STDFreader.
- L3（`02.10.01.10`）：
  > The DRLDump tool is a a simple tool to read the contents of a binary data log stream and print it in a readable format.

**17. 更新 test result display**

- GUI（`02.09.01.11.03.10`）：
  > The purpose of this API is to clear and update the test result display window.
- L3（`02.09.01.11.03.10.01`）：
  > For wafer sort, this API clears the wafer sort result display before a new wafer is started and updates the header/sub-header of the test result.

**18. Error Map / report 文件的 load / save / print**

- GUI + L3（`02.09.01.09.02`）：
  > This procedure allows access from within a program to the SmarTest Test Program Explorer (successor of the Data Manager). The programming interface is the mirror image of the interactive interface.
- 文件 + L3（`02.09.01.09.02`）：同页 `Fid` 表的两行是 `dm_emap` — `error map`、`dm_report` — `report`；`Opc` 表给出 `dm_load`、`dm_save`、`dm_print`。

## ② 文档之间有链接

本页只有 3 格靠 `②` 支撑：

- **row 2 的 L1（`DCRM` / `DCRT` / `DCEL`）**：`02.08.04.08.04.01` 在讲 Result Mode 的允许组合与存储位置时，链到 `02.06.11.01.02.01.02.05`（Possible combinations of CYRM, CYRP, and DCRM）、`02.06.11.01.02.01.02.06`（Location of the detailed Error Map）以及 `02.06.11.01.02.01.05`（storage problems）。前者点名 `DCRM` / `CYRM` / `CYRP`，中者点名 `DCRT` / `DCRS?`，后者点名 `DCEL`。**这些链接只证明「GUI 文档认为读者该去看那几篇」，不证明 GUI 字段与命令参数逐项等价。** 逐项对应请用 §参数级对应 里的 `②` 表。
- **row 3 的 L1 里的 `CYRM` / `CYRP`**：`02.08.04.08.04.02` 直接点名 `DCRM` 与 `FTST?`，但没有点名 `CYRM` / `CYRP`；它链到 `02.06.11.01.02.02.01`（Retrieving edge information by repeating the test），该页才写 `CYRM` 与 `CYRP` 的作用。**这条链接只说明「重复执行 / 例外 pin 的细节要看那一篇」，不证明 Execution Mode tab 的每个选项就是 `CYRM` / `CYRP` 的参数。** 该 cell 因此记 `②`，不是 `①`。
- **row 4 的 L1（`SQIB`）**：`02.08.04.08.04.03` 只写 For more information see Dealing with storage problems on Smart Scale systems，没有点名 `SQIB`；该页（`02.06.11.01.02.01.05`）才写：
  > You can configure with the SQIB command what the system will do thereafter.

  链接本身只说明「Advanced tab 的行为要参考这一篇」，不证明 Advanced tab 的每个选项就是 `SQIB` 的参数。

**去重检查**：上面三条链的两端分别是 `02.08.04.08.04.*`（GUI 工具章）与 `02.06.11.01.02.01.*` / `02.06.11.01.02.02.01`（命令概念章），`source_topic` 不同、正文主题不同，不是同一篇的 `_2` / `_3` 重复投放（判据见 `schema-pages.md` §9）。

其余链接只作旁证，不单独支撑一格：`02.06.11.01.02.01.06` 链到 Error Map Tool；`02.10.01.02` 链到 Profile Editor。它们都只说明「该去看那一篇」，不证明两边等价。

## ③ 只有单侧材料的格子

以下 `?` 都是「本页没找到证据」，不是「这一层不存在这个对应物」。

- **row 1 文件**：`02.08.04.08.01` 明说两张 Error Map 默认在 test processor 内，detailed 也可放外部 RDRAM；device 目录虽有 `error_map` 子目录（`01.07.01.01.01`），但没有一句说 detailed Error Map 默认写进该目录的文件。
- **row 1 L3**：本次未找到 L3 直接返回 Error Map 内容的接口；Test Suite Control API 只到 `isPass()` 级，TPI 只有文件级 `dm_emap`。
- **row 2 / 3 / 4 / 9 文件**：文档没有给 Result Configuration 的独立配置文件；`02.08.04.08.04` 说要把配置存下来必须写成 `RESULT_CONFIGURATION` 的 test method，文件位置本次未找到。
- **row 2 / 3 / 4 / 9 L3**：本次未找到外部接口直接配置这些 recording 参数的入口。
- **row 3 文件 / L3**：同上。
- **row 5 GUI**：hidden upload 由 test method / testflow 组织，`02.08.04.08.05.01` 没有 GUI 步骤。
- **row 5 文件**：结果区是 test processor / RDRAM 里的内存区域，不是文件。
- **row 5 L3**：本次未找到外部接口直接分配 result area 的入口。
- **row 6 L1 / L2 / L3**：`02.08.04.08.06` 只说 Print Error Map Data 写文件到 `/device/report`，没有说它调用 `EMAP?` / `ERMP?`，也没有给 API 或外部接口。
- **row 7 文件**：功能测试结果先留在硬件 Error Map / 内存，不是自动落盘文件（`02.08.04.08.01`）。
- **row 7 L3**：`isPass()` 是 test suite 级，不是 functional test / Error Map 级；文档没有声明它等价于 `FTST?` / `PASS?` / `CHER?`（`02.09.01.14.02.01.23`）。
- **row 8 GUI / 文件 / L1 / L2**：`TestsuiteProxy` 只出现在 Test Suite Control API（`02.09.01.14`）；本次未找到它在 GUI 页面、文件或 firmware 命令层的对应物。
- **row 9 GUI / 文件 / L3**：`PIN_ERROR_MAP_TEST` 在 test method 内使用，没有 GUI 步骤，也没有独立文件或外部接口。
- **row 10 GUI / L1 / L3**：写数据日志流发生在 test method 内；`log_events_enable` / `output_on_pass` / `output_on_fail` 是 flag，不是 firmware 命令；本次未找到 L3 直接写同一个流的 test-result 接口（BLC 的 EDL 事件是 row 11）。
- **row 11 GUI / L1 / L2**：`IssueEDLEvent()` / `MoveEDLStream()` 是 BLC 的 L3 API；本次未找到它们的 GUI 步骤、firmware 命令或 Test Method API。
- **row 12 L1 / L3**：data logging profile 是规则/flag 的集合，不是 firmware 命令；本次未找到 L3 直接加载 profile 的接口。
- **row 13 L1 / L2 / L3**：Datalog Control 是 GUI；本次未找到配置这四个输出文件的 firmware 命令、Test Method API 或命令行等价物。
- **row 14 L1 / L2**：`DRL` 是 C 库（L3）；本次未找到 Test Method API 读取 data log stream 的入口。
- **row 15 L1 / L2**：STDF 生成由 `global.conf` + Data Formatter 控制；本次未找到 firmware 命令或 Test Method API 直接生成 STDF。
- **row 16 L1 / L2**：`DRLDump` / `STDFreader` / IRT 都是工具；本次未找到 firmware 命令或 Test Method API 读已存 STDF。
- **row 17 文件 / L1 / L2**：`UpdateResultDisplay()` 只更新显示（`02.09.01.11.03.10`），不改结果数据；本次未找到它的文件、firmware 或 Test Method API 对应物。
- **row 18 L1 / L2**：`DataManager` 是 TPI 的文件级接口；本次未找到 firmware 命令或 Test Method API 直接 load/save/print error map / report 文件。

**本页没有任何 `—` 格。** 所有空白都是 `?`。`—` 需要证明「这一层不存在这个对应物」；本页的材料不足以做这个结论。

## 参数级对应：Result Configuration 的 9 个字段

`02.08.04.08.04` 的同页表格把 GUI 的 9 个字段逐项对到 `RESULT_CONFIGURATION` 的 9 个 member function；这是本页唯一的逐项对应表。L1 侧另有一张「Parameter → Command」表（`02.06.11.01.02.01.04`，6 项）：

> The following table shows which firmware commands control which recording parameters:

两表没有逐项并置；下面按「有没有能逐字追到的 L1 对应」分组。

| GUI 字段（Tab） | L2 member function | L1 命令 / 参数 | L1 依据 |
|---|---|---|---|
| Result Width（Result Mode） | `setResultWidth()` | `DCRM` 的 bits（Resolution of error code） | ②（`.04.01` → Possible combinations 页；`02.06.11.01.02.01.04` 把 Resolution of error code 对到 DCRM） |
| Number of Results/Cycle（Result Mode） | `setNumberOfResultsPerCycle()` | `DCRM` 的 result granularity | ②（同上） |
| Edge to Result Mapping（Result Mode） | `setEdgeToResultMapping()` | `DCRM` 的 `sub_cycles` | ②（`.04.01` 定义字段为 sub-cycles；`.04.02` 同属 Result Configuration 子树，明说 DCRM sub-cycle definitions） |
| Result Storage Location（Result Mode） | `setResultStorageLocation()` | `DCRT` | ②（`.04.01` → Location 页；该页明说 DCRT） |
| Exception List（Result Mode） | `setResultStorageLocationExceptionPinList()` | `DCEL` | ②（`.04.01` → storage problems 页；该页明说 DCEL） |
| Multiple Executions（Execution Mode） | `setMultipleExecutions()` | `CYRP` 的 shots（`ONE` / `MULT`） | ②（`.04.02` → Retrieving edge 页；该页明说 CYRP） |
| Result Granularity（Execution Mode） | `setResultGranularity()` | `DCRM` | ①（`.04.02` 直说 sub-cycle definitions of DCRM，并点名 FTST?） |
| Exception list（Execution Mode） | `setResultGranularityExceptionPinList()` | `CYRM` 的 `resolution_mode`（`EDGE` / `CYCL`） | ②（`.04.02` → Retrieving edge 页；该页明说 CYRM） |
| Behavior when Result Storage was Incomplete（Advanced） | `setResultStorageIncompleteBehavior()` | `SQIB` | ②（`.04.03` → storage problems 页；该页明说 SQIB） |

表中短名：`Possible combinations 页` = `02.06.11.01.02.01.02.05`；`Location 页` = `02.06.11.01.02.01.02.06`；`storage problems 页` = `02.06.11.01.02.01.05`；`Retrieving edge 页` = `02.06.11.01.02.02.01`；`.04.01` / `.04.02` / `.04.03` 指 `02.08.04.08.04.01` / `.04.02` / `.04.03`。命令语法本身见 `02.06.11.02.10`（`DCRM`）与 `02.06.11.02.13`（`DCRT`）。

**读法**：9 个字段的 GUI ↔ L2 对应全部来自 `02.08.04.08.04` 的同页表格；L1 侧只有 `Result Granularity` 一项能在同一 GUI 页（`.04.02`）里找到直接点名 `DCRM` 的句子，其余 8 项靠链接或同子树页面到命名该命令的概念页。这些 `②` 都是两跳链：GUI 页 → 命令概念页 → 具体命令/参数；没有任何一句把 GUI 字段与命令参数直接并置。**这是「文档没有逐项并置」，不是「没有对应」。**

## 不写进本页的对应

- **SmartShell**：`02.15` 写明 `Introduced in SmarTest 8.2.5`。**推断**：本 wiki 面向 7.10.3，因此不能作为本阶段的 L3 入口。
- **HVM API**：`02.09.01.10.01` 对 Test Execution API 的说明是：
  > These commands set a device and test program, control the execution of the test program, test flow and BLC, generate the related event and notify the event to SmarTest.

  本次未找到该分类下的结果读取函数。要外部实时取结果，文档指向 DRL（`02.09.01.16.02`）。
- **Offline Result Emulation（ORE）**：`02.07.12` 的定义是：
  > Offline result emulation (ORE) enables user defined test and measurements results for offline verification, debugging and regression testing of test flows, test methods, and DSP routines before the device is available, without needing recorded data.

  产出是伪结果，不是机台真实结果；本页不把它当结果产物映射。
- **`dm_bitmap` / `dm_fam` 不是 `dm_emap`**：`02.09.01.09.02` 的 `Fid` 表分别写 `memory test - bitmap` / `memory test - fail memory`，它们不是 Error Map；同形陷阱见 [[results]]。
- **`isPass()` 不是 Error Map 查询**：它给 test suite 级 P/F，不给 cycle/edge 细节（`02.09.01.14.02.01.23`）。
- **`UpdateResultDisplay()` 不是结果上传**：它只更新显示（`02.09.01.11.03.10.01`）。
- **`dm_report` 不是 STDF / EDL**：`dm_report` 是 `report` 文件类型；STDF/EDL 由 Data Formatter / Datalog Control 产生（`02.09.01.09.02`、`02.10.03.02.01`）。
- **Test Suite Control API 的边界**：`02.09.01.14` 写明：
  > Test suite control API is used to directly control the test suites outside of the testflow tool. Only UTM-based test suites are supported with these APIs.

  > They cannot be used in test method programming and also cannot be used in parallel with HVM API and BLC API by the same client process.

  因此 row 8 的 L3 入口不能放进 test method，也不能与 HVM/BLC 并行；它是独立的 test suite 控制接口，不是 test method API。

## 相关

- 单层细节：[[results]]
- 格式样板：[[mapping-project]]
