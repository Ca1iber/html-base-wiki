---
type: concept
title: Flag 机制（作用域、存放位置与生效时机）
tags: [concept, flag, testflow, test-suite, system-flag, scope]
related:
  - "[[mapping-testflow]]"
  - "[[testflow-file]]"
  - "[[alphabetical-list-of-flags]]"
  - "[[flags-page]]"
  - "[[test-suite]]"
  - "[[testflow-tool]]"
  - "[[data-logging-profiles]]"
  - "[[testmethod]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07_Flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.01_Alphabetical_list_of_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.02_Testflow_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.03_Testflow_flags_for_data_logging.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.04_Test_suite_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.05_Site_control_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.06_Flag_priority.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.05_Testflow_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.03.01.06_Flags_page.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.04.02_Setting_up_Flags_for_Debugging.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.08.07_Setting_Flags.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.08.08_Obtaining_Status_of_Flags.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.05_Accessing_Site-Specific_Flags_and_User_Variables.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.100_GET_TESTSUITE_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.216_SET_SYSTEM_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.217_SET_TESTFLOW_FLAG.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.219_SET_TESTSUITE_FLAG.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.06.02.01_Setting_User_Flags.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.05.13.01_Parameter__flag_check_interval.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.02.01_Flags_and_data_logging_profiles.htm
  - 02_System_reference/02.10_Data_Logging/02.10.02.09_Handling_of_test_suite_flags_by_the_Event_Formatter.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Flag 机制（作用域、存放位置与生效时机）

> flag 是测试程序运行期行为的开关，但“开关”不等于“随时可改、立即生效”。多数 flag 只在
> test suite 边界等特定检查点被读取，而且最终值可能被 data logging profile 覆盖。
> 把 flag 当成普通运行时变量，就会写出“设了却没反应”的 test method。

## 语法 / 参数

Testflow Tool 把 flag 分成四类（种子页原文 `The Testflow Tool provides four types of flags for debugging and controlling the execution of a test.`）；另有第五类 **user flags**，不在 Tool 的四类里，由 `user` 关键字定义：

| 类别（`Area`） | 作用域 | testflow 文件中的位置 | 主要读写入口 |
|---|---|---|---|
| Testflow flags | 每个 testflow | `flags` 段，`<flag_name> = <value>;` | `SET_TESTFLOW_FLAG` / `GET_TESTFLOW_FLAG`；[[flags-page]] |
| Data logging flags（文档称 system flags） | 每个 testflow | `flags` 段，同一套 `<flag_name> = <value>;` | `SET_SYSTEM_FLAG` / `GET_SYSTEM_FLAG`；[[flags-page]] |
| Test suite flags | 每个 test suite | `test_suites` 段，`local_flags = <ts_flag> [, ...];` | `SET_TESTSUITE_FLAG` / `GET_TESTSUITE_FLAG`；Test Suite Flags tool |
| Site control flags | 每个 test suite | `test_suites` 段（`local_flags` / `site_match` / `site_control`） | Test Suite Flags tool；部分经 `SET_TESTSUITE_FLAG` |
| User flags | 每 site / 每 testflow | `flags` 段，`user <user_flag_name> = <flag_value>;` | `SET_USER_FLAG` / `GET_USER_FLAG`；User Flags window |

`02.08.04.32.03.05` 的 BNF 把文件结构写得最清楚：

```
<flags_section> := <flags_section> [<flag_spec>]

<flag_spec> := {<flag_name> = <flag_value>; |
user <user_flag_name> = <flag_value>;}

<flag_name> := {<tflow_flag> | <system_flag> }

<test_suite_entry> := <test_suite>:
{... | local_flags = <ts_flag> [, ...]; | ... | site_match = {0 | 1}; |
site_control = "<site_control_info>"; }

<ts_flag> := {bypass | set_pass | set_fail | hold | hold_on_fail |
output_on_pass | output_on_fail | value_on_pass | value_on_fail |
per_pin_on_pass | per_pin_on_fail }
```

**文档事实**：GUI 的 `on` / `off` 对应 testflow file 或 API 中的 `1` / `0`；其他下拉标签同样以整数表示，括号里的整数就是文件/API 使用的值（`02.08.04.32.01.02.07.01`）。

**文档事实（且是一个缺口）**：BNF 的 `<ts_flag>` 只列 11 个，而 Test suite flags 页列举的 flag 多于这 11 个（还含 `mx_waves_enable`、`fail_per_label`、`ffc_*`、`ffv_*`、`frg_*`、`site_match` 等）。两者为何不一致、多余项是否仍走 `local_flags`，**文档未覆盖**。改 testflow 文件时不要假设 `local_flags` 能承载全部 test suite flag。

逐项 flag（名字、Area、默认值）见 [[alphabetical-list-of-flags]]；GUI 名 ↔ 文件关键字 ↔ API ↔ L1/L2/L3 的逐项对应见 [[mapping-testflow]]，本页不复述清单。

## 是什么

### flag 的“值”是什么

flag 不是 test method 的局部变量，而是一份**由 testflow 持有、跨 test suite 存在的配置状态**。所有 flag 的状态都落在统一的位置，加载时校验：

> The state of all flags is stored in the Testflow file. SmarTest performs a range check of parameters when loading the file.

testflow 在加载时被解析；遇到未定义或非法的 testflow flag 会打印警告（`02.08.04.32.01.02.07.02`），例如：

```
Warning: Invalid flag statement encountered in testflow file,
in the "flags" section:
The flag "<bad_flag_name>" is not defined.
Use the "user" keyword to define a user flag.
```

最后一句点明了第五类 flag 的来源：自定义名字必须用 `user` 关键字声明，否则加载期就报“未定义”。

### 作用域有三个维度

**1）per testflow** —— testflow flags 与 data logging flags：

> The testflow flags are primarily used for debugging the testflow. The flags are available per testflow.

> The data logging flags (sometimes referred to as system flags) constitute an additional set of tools that allow you to control the test program. They define global information, relevant to the whole test. The flags are available per testflow.

这里有个命名陷阱：**“system flag”不是 testflow flag 之外的另一套东西，而是 data logging flag 的别名**（`02.08.04.32.01.02.07.03` 原文 `sometimes referred to as system flags`）。所以 `SET_SYSTEM_FLAG` 操作的是 `flags` 段里那一组 datalog / monitor 类 flag（`datalog_formatter`、`datalog_sample_size`、`calib_age_monitor` 等），与 `SET_TESTFLOW_FLAG` 共用同一个文件段但走不同 API。

**2）per test suite** —— test suite flags 与 site control flags：

> The test suite flags are used to control the output of the test suite. ... The test suite flags are available per test suite.

> Site control flags allow to modify the focus on one specific site or change from parallel to serial execution. The site control flags are available per test suite.

test suite flags 不只是“记录什么”，它直接改变执行方式：

> The flags directly influence how a test suite is executed, for example, whether per pin measurements of values are made.

因此它影响执行时间：`As the test suite results to be acquired have a significant impact on the execution time, if shorter test execution times are important, only check the necessary flags.`（同一份文档给出的建议。）

**3）per site** —— 同一个 flag 在 multisite 下可以按 site 取不同值：

> You can use the flags site specific in your individual test method. In general they are not, per definition, restricted to a site. SmarTest sets the flags automatically for all sites if you do not specify a condition, for example, for failed sites or a specific site.

> In multisite testing, these APIs can access the states of the flags and user variables on the current site under execution (single site) only.

**文档事实**：CPI 层为此提供 `GetTestsuiteFlagOfSite` / `GetSystemFlagOfSite` / `GetUserFlagOfSite`（`02.09.01.08.05.04.01`、`.03`、`.04`）；不带 `OfSite` 的版本取“当前 focus 的 site”。**推断**：test suite flag 存在 testflow 文件的 `test_suites` 段是 per-suite 的，per-site 差异如何落盘，文档没有给出对应的 BNF 语法，**文档未覆盖**。

### 存放在哪：两个文件段

四条存储声明是判断“改哪里”的关键（分别来自 `.02`、`.03`、`.04`、`.05`）：

> The testflow flags are stored in the flags section of the Testflow file.

> The data logging flags are stored in the flags section of the Testflow file.

> The test suite flags are stored in the test_suites section of the Testflow file.

> The site control flags are stored in the test_suites section of the Testflow file.

即：**testflow / system（data logging）→ `flags` 段；test suite / site control → `test_suites` 段**。`flags` 段还额外承载 `user` 定义的 user flag。文件语法细节见 [[testflow-file]]。

### 谁在什么时候读：为什么在 test method 里设 flag 不一定立刻生效

文档把这层说得很直接（`02.07.03.13.05`）：

> Note It is NOT recommended to set the system, testflow, and testsuite flags in the test method program because the flags are only checked at certain point in time during the execution. The flag value you set may not take effect immediately. When the flag value is queried is different from flag to flag.

**文档事实**：三个设置 API 的说明都给了同一个时间粒度：

> Change of any flag state will be valid when the next testsuite is executed. Use this API with this point in mind.

（`SET_SYSTEM_FLAG`、`SET_TESTSUITE_FLAG` 的 Note；`02.07.03.08.07` 的总述也重复了这句。）

> Note Changing the flag state will be valid at the execution of the next test suite.

（`SET_TESTFLOW_FLAG` 的 Note。）

**推断**：因此“在 test method 里设 flag”影响的是**下一个 test suite**，不是当前 test suite 的剩余语句。当前 test suite 在开始时已经按旧值解析完自己的行为（比如是否做 per-pin 采集），中途改值不会回头改变它；真正的生效点是 suite 边界。文档还补了一句 `When the flag value is queried is different from flag to flag`——**每个 flag 的具体读取点并不统一**，不能把“下一个 test suite 开始”推广成对每个 flag 都精确成立的时刻。

另一个与“立即生效”有关的文档事实是驱动侧轮询（`02.09.01.03.05.13.01`，handler/prober 参数 `flag_check_interval`）：

> While waiting, the driver repeatedly checks for changed SmarTest system flags to allow a reasonable reaction time on user interactions (for example, PAUSE or ABORT pressed while the driver is waiting for parts).

> Reasonable values for this parameter lie between 2000 and 7000 milliseconds.

这是操作员级操作（PAUSE / ABORT）被驱动感知的延迟上限来源，与 test method API 的“next test suite”是两套不同的时机，不要混为一谈。

### 谁还能改你的 flag：working copy、profile、优先级

**GUI 改动先落在内存工作副本，不在文件里**（`02.08.04.32.01.02.07.04`）：

> The changes made from the Test Suite Flags tool only apply to the settings of the changed run in memory (working copy of the test flow). No configuration file is changed until the test flow is saved.

> Note If you change a flag from Production Settings, all current flag values are written to the working copy of the test flow. The associated testflow is marked as changed. Saving the testflow overwrites the original testflow with the working copy and the current values become the new initial values of the testflow.

即“改 flag”与“改初始值”是两件事：不保存就只影响本次运行；一旦保存，当前值变成下次运行的初始值。

**data logging profile 优先级最高，执行时覆盖手改**（`02.10.01.02.01`）：

> Data logging profiles contain definitions of how system flags, testflow flags and user flags are set.

> When a data logging profile is loaded, some flags are set immediately and some are not set until test execution.

> When a data logging profile has been loaded, the flag definitions it contains have the highest priority. ... when the test is executed all flags will be overwritten with the values from the data logging profile.

带 context selector（Group / Test method / Test name, number or bin）的 flag 规则，要到 test execution 才开始才设值——这是“flag 设了没反应”的另一个常见来源。profile 见 [[data-logging-profiles]]。

**Event Formatter 的 trigger mode 也会改 test suite flags**（`02.10.02.09`）：它按 Report Dialog 的需要临时改 flag，并且 `the test suite states, as set by the Report Dialog, will also be saved if the testflow is saved`。所以“谁最后改的 flag”可能不是开发者的 test method。

**取值冲突有两条固定规则**（`02.08.04.32.01.02.07.06`）：

> There are two rules:
>
> Should a pass level and fail level in the testflow flags be in conflict, the pass level has priority.
>
> The individual test suite flags, Set pass, Set fail and Bypass have priority over the global testflow flags.

文档例子：pass level = 4、fail level = 2 时，test level 2、3 的 suite 判 fail，4 及以上判 pass；但若某 suite 自己开了 `set_fail`，`the test suite will always be set to fail, irrespective of its own test level or the testflow flags.`

**不是所有 flag 都能写**（`02.07.04.01.100`）：

> The following are read-only flags which cannot be set by using the SET_TESTSUITE_FLAG API.
>
> force_serial
>
> executed
>
> passed

`executed` / `passed` 是运行结果而非配置；把它们当“可设置的开关”是配置错误。同一文档还警告 `Do not use this in a SMC_backgroundProcessing() method.`

### 错用会错在哪（本页结论）

- **把 test suite flag 当全局开关**：在某个 test method 里设一次，期望整条 testflow 都变——实际它按 suite 存放，且只对后续 suite 生效。
- **以为改完立刻改变当前 suite 的行为**：当前 suite 已按旧值解析，效果落在下一个 suite。
- **以为 GUI 改了就写进文件**：只是工作副本；未保存则丢失，保存则永久成为初始值。
- **以为手改能压过 profile**：profile 加载后优先级最高，执行时覆盖。
- **以为 `set_fail_level` 全局最大**：单个 suite 的 `set_fail` / `set_pass` / `bypass` 优先于全局 testflow flag；pass level 与 fail level 冲突时 pass level 优先。
- **把 `force_serial` / `executed` / `passed` 当可写 flag**。

## 典型用法

按“要控制什么、该放哪一类”来选（这是机制层面的选择，不是操作步骤）：

| 目的 | 用哪类 | 关键点 |
|---|---|---|
| 调 testflow 本身 | testflow flags（`debug_mode`、`global_hold` 等） | 文档建议 testflow 调试优先用 single step 而非 `global_hold`。 |
| 控制某 suite 采什么结果 | test suite flags | 按 suite 生效；直接影响执行时间，只开必要的。 |
| 多 site 串/并行、site 顺序 | site control flags（`force_serial`、`site_match`、`site_control`） | suite 含 user procedure、依赖前一 suite 的同步状态或错误信息时，必须串行（`02.08.04.32.01.02.07.05`）。 |
| 数据记录/监视 | data logging（system）flags + profile | profile 加载后覆盖手改。 |
| test method 里动态改 | 三个 `SET_*_FLAG` | 文档明确不建议；必须用时按“下一个 test suite”设计。 |

最小示意（`02.07.04.01.219` 的示例，附上文档给出的时机）：

```cpp
SET_TESTSUITE_FLAG("SampleTest", "set_pass", 1);
// 文档事实：Change of any flag state will be valid when the next testsuite is executed.
```

读值的配套 API：`GET_TESTFLOW_FLAG` / `GET_SYSTEM_FLAG` / `GET_TESTSUITE_FLAG`（`02.07.03.08.08`）。若要在 multisite 下读非当前 site 的值，用 CPI 的 `Get*FlagOfSite` 系列，而不是 `GET_*`。

## 和谁有关

- **[[mapping-testflow]]** —— 逐项 flag 的 GUI 名 ↔ 文件关键字 ↔ API ↔ L1/L2/L3 对照表；本页只讲机制，清单不在本页重复。
- **[[testflow-file]]** —— `flags` / `test_suites` 段、BNF、加载时的 range check；flag 的物理存放处。
- **[[alphabetical-list-of-flags]]** —— 按 `Area` 分类的逐项参考（含默认值）。
- **[[flags-page]]** —— 设置 system flags 与 testflow flags 的 GUI；文档强调改 flag 需把窗口置于 Testflow settings mode，而非 Production settings mode（`02.08.04.32.03.01.06`）。
- **[[test-suite]]** —— test suite flags / site control flags 的作用单元，也是“下一个 test suite”生效粒度的单位。
- **[[testflow-tool]]** —— Test Suite Flags tool 与 Test suite properties view 的入口。
- **[[data-logging-profiles]]** —— 加载后以最高优先级覆盖 system/testflow/user flags。
- **[[testmethod]]** —— `SET_*_FLAG` / `GET_*_FLAG` 的使用者与调用时机。
- **[[testflow]]**（stage）与 **[[run]]**（stage）—— 调试/量产执行时 flag 的实际使用场景。

## 版本

- 四类 flag 文档、Flag priority、testflow file、各 flag API 均标 **Introduced before SmarTest 6.3.2**。
- 已移除的 flag（文档 `Functional changes`）：`rf_cal_interp`（6.5.3）、`rf_dembedCal_enable`（6.5.4）、`rf_cal_enable`（7.1.2）、`optimized_mode`（7.1.3）、`use_hw_dsp` / `dsp_file_enable`（7.1.4）、FFC scan info enable 与 Hardware DSP disable（7.1.0，Test suite flags 页）；data logging 侧：`OOC_watch` / `OOC_sample_size`（7.1.0）、`report_to_file` / `report_to_printer` / `datalog_to_file` / `datalog_to_printer` / `datalog_to_report_win`（7.2.0）、`stdf_generation`（7.4.5）。
- 新增：`hidden_datalog_mode`（7.1.3）；**SmarTest 7.5.1: Restructure of the flag listings**（`02.08.04.32.01.02.07.03`）。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.08.04.32.01.02.07_Flags.htm` —— 种子索引；“four types of flags”总述与子话题。
- `02.08.04.32.01.02.07.01_Alphabetical_list_of_flags.htm` —— `Area` 列、GUI 名/关键字双名、`on/off` 与 `1/0`、默认值。
- `02.08.04.32.01.02.07.02_Testflow_flags.htm` —— testflow flag 定义、存 `flags` 段、加载警告、`check_testmethod_api` / `global_hold` / `test_number_inc`。
- `02.08.04.32.01.02.07.03_Testflow_flags_for_data_logging.htm` —— “system flags”别名、per testflow、存 `flags` 段、列表。
- `02.08.04.32.01.02.07.04_Test_suite_flags.htm` —— per suite、默认全关、影响执行、working copy、存 `test_suites` 段。
- `02.08.04.32.01.02.07.05_Site_control_flags.htm` —— per suite、`force_serial` 何时必须串行、存 `test_suites` 段。
- `02.08.04.32.01.02.07.06_Flag_priority.htm` —— pass level 优先、单 suite flag 抗全局。
- `02.08.04.32.03.05_Testflow_file.htm` —— `flags` / `test_suites` 段 BNF、`user` 关键字、`local_flags`、range check。
- `02.08.04.32.03.01.06_Flags_page.htm` —— Flags page 与 settings mode 限制。
- `02.07.02.02.04.02_Setting_up_Flags_for_Debugging.htm` —— testflow/system/testsuite flag 在调试中的分工与组合。
- `02.07.03.08.07_Setting_Flags.htm` —— “next testsuite”总述。
- `02.07.03.08.08_Obtaining_Status_of_Flags.htm` —— 三个 GET API 的对应。
- `02.07.03.13.05_Accessing_Site-Specific_Flags_and_User_Variables.htm` —— 核心 Note：不建议在 test method 设 flag、查询点因 flag 而异；per-site 语义。
- `02.07.04.01.100_GET_TESTSUITE_FLAG.htm` —— 可读 flag 名单、read-only（`force_serial` / `executed` / `passed`）、禁止在 `SMC_backgroundProcessing` 用。
- `02.07.04.01.216_SET_SYSTEM_FLAG.htm` / `02.07.04.01.217_SET_TESTFLOW_FLAG.htm` / `02.07.04.01.219_SET_TESTSUITE_FLAG.htm` —— 三个设置 API 的时机 Note。
- `02.09.01.06.02.01_Setting_User_Flags.htm` —— User Flags window、按 site 设置、`All` 与 `--`。
- `02.09.01.03.05.13.01_Parameter__flag_check_interval.htm` —— 驱动轮询 system flags 的间隔。
- `02.10.01.02.01_Flags_and_data_logging_profiles.htm` —— profile 最高优先级、部分 flag 到执行时才设。
- `02.10.02.09_Handling_of_test_suite_flags_by_the_Event_Formatter.htm` —— Event Formatter trigger mode 改 test suite flags 并会被保存。
