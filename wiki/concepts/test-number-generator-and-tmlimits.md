---
type: concept
title: Test Number Generator and TMLimits（测试编号生成与 TMLimits）
tags: [concept, test-number, tmlimits, test-table, data-logging, stdf, testflow]
related:
  - "[[tmlimits]]"
  - "[[structure-of-a-tmlimits-csv-file]]"
  - "[[limit]]"
  - "[[testset-testname]]"
  - "[[results]]"
  - "[[testflow]]"
  - "[[testname-requires-matching-limits]]"
sources:
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01_Test_Number_Generator_and_TMLimits.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08_Managing_Test_Numbers.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.01_Generating_test_numbers_from_the_SmarTest_GUI.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.01.02_Test_Numbering_preferences_page.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.02_Generating_test_numbers_from_a_test_method.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.03_Using_TMLimits_to_manage_test_numbers.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.01.03_Saving_test_numbers_as_TMLimits_CSV_files.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.01.01.03.01_Structure_of_a_TMLimits_CSV_file.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.08.04_Generating_per-pin_test_numbers.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.243_TestNumGen.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.245_TestTable.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.250_TMLimits.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.01_Alphabetical_list_of_flags.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.32.01.02.07.02_Testflow_flags.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.244.25_TESTSET__.testnumber.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Test Number Generator and TMLimits（测试编号生成与 TMLimits）

> test number 决定一条测试结果在数据里的身份，limits 决定它的判定；TMLimits 把两者放在同一行，
> 但这一行的键默认是 Suite/Test（可加 Pins），不是 test number。把“编号”和“行键”当成一回事，
> 就会写出重复编号、取错 limits，或让整条 test suite 因编号校验被判 fail。

## 语法 / 参数

编号生成的设置分三层：GUI 的 Test Numbering preferences、Test-method API、testflow flags。

| 设置 | GUI 名称 | Test-method API | 作用 |
|---|---|---|---|
| 起始编号 | `First test number` | `TestNumGen::setStartNum()` | 赋给第一个被编号 test 的号。 |
| 编号步长 | `Increment size` | `setNumIncrement()` | 当前号加多少得到下一个 test 的号。 |
| 覆盖模式 | `Overwrite existing test numbers during generation` | `setOverwriteMode()` | `false` 只给空格填号；`true` 全部重编。 |
| testflow 循环增量 | `Use global testflow loop settings` + `Testflow loop increment` | `setTestFlowLoopIncrement()` / `applyGlobalLoopSettings()` | testflow loop 每轮把起始号额外加多少。 |
| test method 循环增量 | `Use global test method loop settings` + `Test method loop increment` | `setTestMethodLoopIncrement()` | 同上，作用域为 test method 内的 loop。 |
| 运行期循环增量 | testflow flag `test_number_inc` | — | 执行 loop 时自动加；默认 1，范围 0–9999。 |
| 编号日志/校验 | testflow flag `test_number_enable` | `setTestNumEnableFlag()` | off(0) / on(1) / on + validity check(2)。 |
| 单个 test suite 的编号 | test suite 属性 `Test Number`（`override_test_number`） | `TESTSET().testnumber(...)` | 为空由软件生成；只在 `test_number_enable` 为 on 时启用。 |
| 每 pin 编号 | testflow 变量 `PerPinTestNumberAutoGenEnable`、`PerPinTestNumberIncNum` | — | 以 test table 里的 base test number 为起点，按 pin 递增。 |

TMLimits 一侧的可配置项是 CSV 结构：最小可用列通常为标识列（`Suite name` + `Test name`）、`Test number`、`Lsl`、`Usl`、`Units`；从 test method 使用时还要 `using namespace V93kLimits;`。完整列定义见 [[structure-of-a-tmlimits-csv-file]]。

## 是什么

### 为什么 test number 必须唯一且是数值

**文档事实**：数据日志里的每条结果都要能单独追溯，因此每个测试测量都要有唯一标识；这个标识还必须是数值，因为 STDF 要求 4-byte unsigned integer（`02.10.01.08`）：

> Because each test evaluates a different aspect of the DUT, test results must be individually identifiable and traceable. This requires that each and every test measurement is assigned a unique identifier.

> In accordance with relevant industry standard, this identifier must be numeric, to ensure compatibility of the data with other tools used in the production process. (One example is the STDF standard, which requires a 4-byte unsigned integer.)

**文档事实**：loop 让“唯一”变得更难——同一段 test 在不同条件下执行多次，每轮结果都必须能区分，所以每轮的 test number 必须不同：

> The results from each iteration of the loops must be independently identifiable because of the condition sets being evaluated. This requires the results from each loop to have different test numbers.

这就是 test number increment 存在的理由：编号不是给“一条语句”编一个号，而是给“每个执行实例”编一个号。

### 编号在两个时刻发生

**文档事实**：生成工具的目标是“可重复”的编号，而不是每次运行临时算一个：

> Test numbering with TestNumGen does not vary across multiple runs of a testflow or when the same testflow is run on multiple testers. This makes aggregating and comparing the event data logs from multiple test easy.

**文档事实**：编号先在生成阶段分配（起始号 + 步长，并为 loop 预留增量），执行阶段再由 testflow flag 补上 loop 偏移：

> SmarTest automatically increases the test number by this value when the test is executed in a loop (except for the execution in the first loop iteration). This applies to loops in the test method as well as to loops in the testflow and to all methods of assigning test numbers (test suite properties, test method code, test tables).

`test_number_inc` 是**运行期**的增量（`02.08.04.32.01.02.07.02` 的示例：值为 3 时，起始号 14 依次变 14、17、20、23）。因此生成阶段必须给每个 test 留出足够宽的号段：相邻 test 的号若挨得太近，前一个 test 的 loop 迭代就会撞上后一个 test 的号。文档给出的验证方式是运行 testflow：有问题的单元格以红色虚线边框标出，撞号就调大相应的 loop increment（`02.10.01.08.01.01`）。

**文档事实**：`test_number_inc` 自 SmarTest 7.1.4 起也适用于 test table 编号（`02.10.01.08.01.02`）。**推断**：这意味着“表格里看到的号”和“运行后实际记入 EDL 的号”可能不同，表格号只是 loop 第一轮的号。

### TMLimits 里的 test number 是什么角色

**文档事实**：Test Number Generator 生成的是 test table，而 test table 存在 TMLimits 文件里；表里除编号和 limits 外还可以有任意信息（种子页）：

> The Test Number Generator is a software module that can be used either from the SmarTest GUI or by calling its APIs from a user-written test method to consistently number tests for data logging and evaluation purposes.

> The test tables generated by it are stored in TMLimits files. Test tables can contain arbitrary information in addition to test numbers and limits.

**文档事实**：TMLimits 类是这套 CSV 的运行时入口，既能控制 limits，也能控制 test numbering；它还能按 test mode 切换“limits 与 test numbers 的集合”：

> The TMLimits class lets you control limits and test numbering in your testflow with data from a CSV file.

> You can activate and switch between sets of limits and test numbers using the TMLimits class.

**文档事实**：CSV 是“两行 header + 每个 test 一行”，`Test number` 只是其中一列；未填时 `-1`：

> A TMLimits CSV file contains two header rows plus one row for each test.

> If no test number is specified, -1 is assigned as the test number.

关键在于**行的身份**由 key columns 决定，而不是由 test number 决定。key 组合按优先级取第一个存在的（`02.10.01.08.01.01.03.01`）：

1. `Suite name`, `Test name`, `Pins`
2. `Suite name`, `Test name` —— 推荐；SmarTest 自己创建 TMLimits CSV 时用这组
3. `Limit key`, `Pins`
4. `Limit key`

> a combination is evaluated only if none of the combinations listed above it is present

> If you create a TMLimits CSV file in SmarTest, this combination is used to identify tests.

**文档事实**：test number 默认不参与查找；只有在 lookup API 显式要求时才作为匹配条件：

> This parameter is optional. If you omit it, the test number is not considered for finding the test limits.

**推断**：所以 TMLimits 里的 test number 是“身份行的附带数据”。改编号本身不改变行的身份；但一旦用 `setLookupKey("Test number")` 或把 test number 传给 `judgeAndLog_ParametricTest()`，它就从数据变成了查找键，必须唯一且与调用侧一致。

### 错配会怎样

**文档事实（编号为 0、缺失、重复）**：`test_number_enable` 的第三档 `on + validity check (2)` 会在执行 `judgeAndLog...` / `TEST()` / `SMC_TEST()` 时检查：

> SmarTest checks whether a test executed with any of the judgeAndLog... functions (or through the TEST() or SMC_TEST() APIs) has the test number 0, a missing test number, or a test number that has already been assigned to another test. If any of these conditions occur, the test suite is stopped with a fail result.

**文档事实（编号没被记录）**：`test_number_enable` 为 off 时，test number 不参与数据日志；`TESTSET().testnumber(int)` 也只在 flag 为 on 时把号写进 EDL 的 TestId。编号设了但日志开关没开，结果里就没有这个号。

**文档事实（TMLimits 加载时重复）**：`load()` 默认会输出 duplicate keys 和 duplicate test numbers 的警告；可用 `LIMIT_NO_DUPLICATE_KEY_WARNING` / `LIMIT_NO_DUPLICATE_TEST_WARNING` 抑制为只报一次，或用 `LIMIT_NO_WARNING` 全部关闭（`02.07.04.01.250`）。

**文档事实（重复 key 取哪一行）**：按 key 查找返回第一个匹配项，后面的同名行不会被这条引用取到：

> The referenced LimitInfo object holds the data for the first test that matches all specified criteria.

**文档事实（按名称查找时名字必须对上）**：`getLimitObj()` 的 test suite 名由调用上下文决定，必须与表里一致：

> the test suite name is derived from the function call itself and must therefore also match. Otherwise the test defined by limitParamName will not been found in the limit table.

**文档事实（按 pin 找不到）**：limits 有 `Pins` 列但没有匹配项时，执行会报：

> Error: no limit found for testsuite=..., testname=..., pin=..., testnumber=...

**文档事实（每 pin 编号冲突）**：per-pin 生成时若与已有号冲突，report window 报：

> Error: Duplicate testnumber '$number' detected in $testsuite_name.

**文档事实（写回 testflow 的 key 要求）**：`TestTable::writeTestflow()` 要求表里的 test keys 与目标 testflow 文件一致，因此改名前必须先 `readTestflow()` 导入：

> This requires the test keys in the TestTable object to match those in the specified testflow file.

**文档事实（导出方式的坑）**：不能用 Export 快捷命令生成 TMLimits 文件，产物与 TMLimits 类不兼容：

> Do not use the Export shortcut menu command to create a TMLimits file. The files this command creates are not compatible with the TMLimits class.

**文档事实（生成工具的开关前提）**：`TestNumGen` 只在 `test_num_enabled` flag（flags 列表里的 `test_number_enable`）置位时工作，且 `test_num_mgr_enabled` 必须关闭：

> The Test Number Generator works properly only if the flag is set.

> For working with the Test Number Generator, this flag must be disabled.

**文档未覆盖**：
- SmarTest 是否在加载 TMLimits 时自动比对 testflow 里的 test number 与 CSV 的 `Test number` 列；文档只描述了按名称/pin 的查找和重复号警告，没有写这种全局一致性检查。
- 若名称命中但 CSV 的 `Test number` 与 testflow 当前编号不同，最终记录哪一个号由调用方式决定还是由系统决定；文档未写，不能断言。
- `-1`（未指定编号）在 `test_number_enable=2` 的校验中算“missing”还是有效值，文档未写。

## 典型用法

**文档事实（GUI 顺序，`02.10.01.08.01.01`）**：在 tabular testflow editor 的 Tests 页打开 `Test Numbering Preferences`，设 `First test number` / `Increment size` / 是否覆盖 / 是否使用全局 testflow 与 test method loop 设置；选中 Test Number 列的单元格，执行 `Generate Test Numbers`；保存 testflow；再运行 testflow，检查红色虚线边框的冲突单元格并调大 loop increment。已有号只有在勾选 `Overwrite existing test numbers during generation` 时才会被覆盖。

**文档事实（test method 顺序，`02.10.01.08.01.02`）**：建 `TestTable` 对象 → 建 `TestNumGen` 对象 → 用 `setStartNum()`、`setNumIncrement()`、`setSquentialMode()`、`setDuplicateNumsInLoop()`、`setTestFlowLoopIncrement()`、`setTestMethodLoopIncrement()` 设定 → 调 `TestNumGen::generate()` 并传入 `TestTable` 与编号列位置（可选起止范围）→ 用 `getValue()` 读号、`writeCsvFile()` 导出、`writeTestflow()` 写回。`applyGlobalLoopSettings()` 只把 loop 设置写进 testflow 文件，不能写进 CSV。

**文档事实（表行形态，`02.10.01.08.01.01.03.01`）**：

```
"Suite name", "Test name", "Test number", "Units", "Lsl", "Usl", "Test_remarks"
"Test mode", "", "", "QA", "QA", "QA", ""
"Continuity2", "DC_CONT_P", "555", "UNIT", "-0.1", "0.1", "WalkZP"
```

第一行是列名，第二行是每列的 test mode，第三行起一个 test 一行：`Continuity2 / DC_CONT_P` 这个身份绑定号 555 和 `-0.1..0.1` 的 limits。读这张表时，test number 与 limits 是同一身份下的两份数据，不是两套独立的键。

## 和谁有关

- **[[tmlimits]]** —— CSV 的运行时 API：`load()`、`getLimit()` / `getLimitRef()`、`setLookupKey()`、`LimitInfo.TestNumber`。
- **[[structure-of-a-tmlimits-csv-file]]** —— `Test number` 列、`-1` 默认值、key columns 的优先级与 test mode 限制。
- **[[limit]]** —— 判定限值对象；`TESTSET().testnumber()` 与 `TEST()` / `judgeAndLog...` 把编号和 limit 一起作用到结果。
- **[[testset-testname]]** —— test name 写入 EDL 的 `TestName` 属性；test name 与 test number 共同构成 STDF 侧可读的测试身份。
- **[[results]]** —— 数据日志 / EDL / STDF 的结果阶段；编号重复最终影响的是这里的数据聚合。
- **[[testflow]]** —— `test_number_enable`、`test_number_inc`、test suite 的 `Test Number` 属性与 loop 结构都在这一层。
- **[[testname-requires-matching-limits]]** —— 相邻但不同的规矩：test method 的 `testName` 必须与 limits 同名；本页讲的是编号与表行身份。
- `TestNumGen` / `TestTable` —— 两个类页当前不在 wiki 中，按反引号记名；TestTable 负责读写 testflow/CSV，TestNumGen 负责编号算法。

## 版本

- Test Number Generator：SmarTest 6.5.0 引入；SmarTest 7.0.3 移除 test number manager（种子页、`02.07.04.01.243`、`02.10.01.08`）。
- 编号 API：SmarTest 6.5.0 引入；7.1.4 起 `test_number_inc` 也作用于 test table 编号（`02.10.01.08.01.02`）。
- 每 pin 编号：SmarTest 7.3.3 引入（`02.10.01.08.04`）。
- TMLimits 文件：SmarTest 6.3.2 之前已有；6.5.0 起可从 GUI 加载（`02.10.01.08.01.03`）。TMLimits 类：6.5.0 引入；7.1.4 增加 `getLimitRef()` / `setLookupKey()` / `setDefaultLookupKeys()` / `getLookupKey()` / `loadOnDemandAndReturnStatus()`；7.3.4 为 `load()` 增加 `LIMIT_WARNING_LEVEL`（[[tmlimits]]）。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.10.01.08.01_Test_Number_Generator_and_TMLimits.htm` —— 种子：模块定义、生成表存入 TMLimits、三个子话题与版本。
- `02.10.01.08_Managing_Test_Numbers.htm` —— 唯一性、数值化（STDF 4-byte）、loop 迭代需要不同编号。
- `02.10.01.08.01.01_Generating_test_numbers_from_the_SmarTest_GUI.htm` —— GUI 生成顺序、覆盖行为、红色虚线冲突检查。
- `02.10.01.08.01.01.02_Test_Numbering_preferences_page.htm` —— 起始号、步长、覆盖、testflow/test method loop increment 字段定义。
- `02.10.01.08.01.02_Generating_test_numbers_from_a_test_method.htm` —— TestTable/TestNumGen 流程、`test_number_inc` 对全部编号方式生效、7.1.4 变更。
- `02.10.01.08.01.03_Using_TMLimits_to_manage_test_numbers.htm` —— TMLimits 加载与切换 limits/test numbers、三种 `load()` 形式。
- `02.10.01.08.01.01.03_Saving_test_numbers_as_TMLimits_CSV_files.htm` —— 从 testflow 导出 TMLimits CSV 与 Export 命令不兼容的 Note。
- `02.10.01.08.01.01.03.01_Structure_of_a_TMLimits_CSV_file.htm` —— 两行 header、`Test number` 的 `-1` 默认、key columns 优先级与 test mode 规则。
- `02.10.01.08.04_Generating_per-pin_test_numbers.htm` —— 每 pin 编号、base number、重复号报错文本。
- `02.07.04.01.243_TestNumGen.htm` —— 编号可重复性、set/get 函数、flag 前提、版本。
- `02.07.04.01.245_TestTable.htm` —— testflow/CSV 读写、`writeTestflow()` 的 key 一致性要求、索引与 key 定义。
- `02.07.04.01.250_TMLimits.htm` —— `LimitInfo.TestNumber`、lookup key、重复警告级别、`getLimitRef()` 首匹配、`getLimitObj()` 名称匹配要求。
- `02.08.04.32.01.02.07.01_Alphabetical_list_of_flags.htm` —— `test_number_enable` 三档含义、`test_number_inc` 范围、`override_test_number` 属性。
- `02.08.04.32.01.02.07.02_Testflow_flags.htm` —— `test_number_inc` 的逐轮递增示例与作用范围。
- `02.07.04.01.244.25_TESTSET__.testnumber.htm` —— test number 写入 EDL 的三种形式、仅在 `test_number_enable` 开启时记录。
