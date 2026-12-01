---
type: concept
title: Context Pins（CCF 上下文管脚 / ContextPins）
tags: [concept, testmethod, ccf, cct, contextpins, focused-pins]
related:
  - "[[testmethod]]"
  - "[[how-to-create-a-universal-test-method-class]]"
  - "[[test-suite]]"
  - "[[testflow-properties-view]]"
  - "[[pin-string]]"
  - "[[option-list]]"
  - "[[ctxt]]"
  - "[[gctx]]"
  - "[[constraint-level-mode-context-match]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.02_How_to_create_a_universal_test_method_class.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.03_addParameter.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.08.04_Test_method_parameters.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.08_Concurrent_test_framework.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.08.01_CCF-ISR_mode.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.08.02_Merging_the_setups.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.08.05_Testflow_variables.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.12.02_How_to_create_a_CCF_block_in_the_testflow.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.14.32_CCTsetContextPins.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.14.08_CCTgetContextPins.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.20.01_CCTestMethod_SYNC.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.20.02_CCTestMethod_ISR.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.03.01_Mode_contexts.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.08.05.03.02.03_Using_execution_contexts.htm
  - 99_Unlisted_or_Unreferenced/99.0123_119762.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Context Pins（CCF 上下文管脚 / ContextPins）

> 93K 文档里的 "context" 至少有三个意思。本页的 context 不是 pin 的 IO 模式（`CTXT`），也不是 `SQEC` 的 execution context，而是 CCF 并发测试里「这个测试套件用哪些 pin/port、跑在哪个 sequencer」的那一组。`ContextPins` 就是为它准备的参数类型；选错或选不齐，CCF 合并 timing / level / pattern 的范围就会跟着错。

## 语法 / 参数

| 名字 | 文档写法 | 说明 |
|---|---|---|
| UTM 参数类型 | `ContextPins` | 建类向导与 `addParameter` 的 `parameterType`。 |
| CCF 测试方法参数 | `CCF_ContextType` | 取值 `Synchronized` 或 `Independent`；由 concurrent test method template 提供。 |
| CCF 测试方法参数 | `CCF_FocusedPins` | 值可为 pin name、pin group name、digital pin 的 port name、DPS pin name。 |
| CCF API | `void CCTsetContextPins(const string &s_contextPins);` | 声明于 `/opt/hp93000/soc/testmethod/include/CCTestMethod.hpp`。 |
| CCF API | `string CCTgetContextPins();` | 同一头文件。 |

**文档事实（类型与参数的绑定）。** 建类向导与 `addParameter` 对 `ContextPins` 的说明完全相同：

> ContextPins is used to define the parameter CCF_FocusedPins in the concurrent test framework.

**文档事实（并发模板自带参数）。**

> Besides the parameters you defined with addParameter(), the following test method parameters are provided in the concurrent test method template.

其中 `CCF_ContextType` 的定义是：

> The parameter controls whether this test suite will be executed on the synchronous sequencer or on the independent sequencer by the concurrent test framework.

`CCF_FocusedPins` 的定义是：

> The focused pins of the test suite. Its value can be pin name(s), pin group name(s), port name(s) of digital pins, DPS pin names.

## 是什么

### 三个 "context" 必须先分开

**1. mode context（pin 的 IO 类型与工作模式）。** 文档的定义是：

> A context is a way to indicate which settings can be used together. It applies to: Level equation sets / Timing equation sets / Wavetables / Vector labels (via the wavetable definition). These settings can only be used together if all have the same context.

它由 pin configuration 里的 `CTXT` 建立，默认是 `DEFAULT`；level、timing、vector setup 各自选择 mode context，且三者必须一致（`02.06.03.01.03.01`）。这是 [[ctxt]] / [[gctx]] 和 [[constraint-level-mode-context-match]] 管的 context，**不是**本页的 context pins。

**2. execution context（`SQEC` 的 port 子集）。** 文档的定义是：

> Execution contexts allow you to run subsets of one or even more than one multiport burst independently and in parallel. Such an execution context consists of a port list that is associated with a name.

它是运行期用来并行启动 port 子集的命名列表，本 wiki 的 `execution-context` 页讲它。CCF-ISR 会「create the sequence context according to the specified port name(s)」，即借用了这一机制，但两者不是同一个参数。

**3. CCF 的 context（本页）。** 最接近定义的句子来自 `CCTsetContextPins`：

> Sets the pins or ports to be executed on the synchronous or independent sequencer.

**本页归纳（非文档原句）：** 一个 CCF context 由两部分共同确定——**跑在哪个 sequencer**（`CCF_ContextType`）与**用哪些 pin/port**（`CCF_FocusedPins`，即 context pins）。`Independent` 的套件是「independent test suite / inner test suite」，`Synchronized` 的套件是「synchronized test suite / outer test suite」（`02.07.08`）。

### 为什么需要 context pins

CCF 要做的事是把多个独立测试「组合成一次并发执行，同时保持每个测试的结构」（`02.07.08`）。组合的方式是按 pin/port 合并 setup，所以框架必须先知道每个测试套件**只对哪些 pin/port 负责**，否则会把不属于它的 port 也卷进来。

- **pattern 合并**：文档说 CCF 把 synchronized 测试套件的 pattern 合并成一个 multiport burst label；参与合并的 port 由 `CCF_FocusedPins` 指定：

  > only the ports defined in the parameter will be merged and the other ports will be ignored. If the CCF_FocusedPins is left blank, all ports in the original pattern will be merged.

- **level 合并**：只有 `CCF_FocusedPins` 里列出的 pin/port 的 level 会被合并；**一个都没列时 level setup 完全不合并**：

  > The level equations of the pin(s)/port(s) not included in the CCF_FocusedPins of any test suite will not be merged. If no pins/ports are specified for the parameter CCF_FocusedPins in the CCF block, the level setups used in the CCF block will not be merged.

- **timing 合并**：文档说 timing 合并「similar to the process of merging patterns」，即同样以 focused pin/port 为范围（`02.07.08.02`）。
- **CCF-ISR 的 primaries 作用范围**：独立套件可以有自己的 digital primaries，但 CCF 只把它应用到 focused port 里的 pin 上：

  > The CCF will apply the digital primaries only to the pins in the assigned focused ports.

- **sequence context 的生成**：

  > CCF will create the sequence context according to the specified port name(s) for the CCF-ISR mode.

**推断（非文档原话）：** `ContextPins` 作为 UTM 参数类型的价值，是让同一个 test method class 通过参数接收不同的 context pin 集合，而不必为每个 context 复制一份代码、重新编译。文档没有把这条写成设计意图。

### 错用会错在哪

1. **同一 sequencer 上的套件必须用同一组 context pins。** 建 CCF block 的步骤对 synchronized 与 independent 各写了一遍：

   > The value must be the same for all the test suites running on the synchronous sequencer.

   > The value must be the same for all the test suites running on the independent sequencer.

   **文档未覆盖**不一致时的具体报错。**推断：** 合并范围是按每个套件各自的 `CCF_FocusedPins` 计算的；值不同则每个套件贡献的 port 集合不同，合并出的 burst / level 方程组不会覆盖你预期的整组 port。

2. **留空不等于「全部」这件事只对 pattern 成立。** pattern 留空会合并原 pattern 的所有 port，但 level 留空是「不合并」。想得到合并后的 level set，必须显式列出 pin/port（`02.07.08.02`）。这是本页最容易踩的坑。

3. **合并只在 development 类模式下发生。** `CCF_DevelopMode` 在 concurrent 模式下控制 setup 文件是否合并与生成；`0 (production)` 时「The setup files will not be merged and generated」，timing 与 pattern 直接从已有 setup file 载入（`02.07.08.05`）。所以 `CCF_FocusedPins` 写对但没在开发模式跑过，生产模式并不会替你重新合并出结果。

4. **Independent 的 port 数量有硬限制。** 建 CCF block 的 Note 写「Only ONE port can be run on independent sequencer.」；CCF-ISR 页写「Currently, only one group of independent ports supported in a CCF block. The patterns used in the independent test suites must be for the same ports.」两处措辞（one port / one group of ports）不完全一致，**文档未统一解释**。另外 CCF-ISR 只支持 SmartScale 数字卡（PS1600 与 PS9G）（`02.07.08`）。

5. **别把 mode context 当成 context pins。** 两者都叫 context，但前者管 level/timing/vector 能否一起用，后者管 CCF 合并哪些 port；文档没有说二者联动，**文档未覆盖**它们之间的约束关系。

### 与 `PinString` 的区别

文档对 `PinString` 的说明是「used for pins, pin lists or pin groups」；对 `ContextPins` 的说明只有一句「used to define the parameter CCF_FocusedPins in the concurrent test framework」。`CCF_FocusedPins` 的取值允许 digital pin 的 **port name** 与 **DPS pin name**，这超出了文档给 `PinString` 列出的范围。**推断：** 普通 pin 选择用 [[pin-string]]，要参与 CCF context 的参数才用 `ContextPins`。文档没有写 `ContextPins` 绑定到 C++ 成员变量时的具体类型，也没有写两者的取值校验差异（**文档未覆盖**）。

## 典型用法

**普通 UTM 类（建类向导）。** 在 `Parameters` 区添加参数，`Type` 选 `ContextPins`。文档只写到该类型用于定义 `CCF_FocusedPins`；**建议**把参数 Identifier 直接命名为 `CCF_FocusedPins`，便于与 CCF 模板里的同名参数对齐，但这只是命名建议，文档没有要求。

**并发测试方法（CCF 模板）。** `CCF_ContextType` 与 `CCF_FocusedPins` 由模板自带，不需要再用 `addParameter` 声明（`02.07.08.04`）。建 CCF block 时：

- synchronized 套件：`CCF_ContextType` = `Synchronized`，`CCF_FocusedPins` 填「pins and ports to be run on the synchronous sequencer」，且整组相同；
- independent 套件：`CCF_ContextType` = `Independent`，`CCF_FocusedPins` 填「pins and ports to be run on the independent sequencer」，且整组相同、只能一组 port；
- 块的最后一个测试套件用 `ccf_tml.CCExecution` / `CCFExecutionMultiGroup`，在那里设 `CCF_LabelName`、`CCF_TimingSpecSetName`（`02.07.02.12.02`）。

**读取 / 设置 context pins 的 API。** 两个 API 页各给了一行示例（逐字摘录，原文如此）：

```
STRING contextPins;
contextPins = CCTgetContextPins();
```

```
STRING contextPins;
CCTsetContextPins(contextPins);
```

**文档事实。** `CCTsetContextPins` 的参数说明是「The pins to be executed on the specific sequencer.」，`CCTgetContextPins` 的返回说明是「The pins and ports defined specified to be run on the synchronous or independent sequencer are returned.」。`02.07.08.06` 把 `CCTsetContextPins` 列在「API to configure the concurrent test framework」一组，并说这组「usually used in the init() function」。**文档未覆盖**该 API 与 `CCF_FocusedPins` 参数的优先级或覆盖关系。

**SmartRDI 的两个扩展模板**对 `CCF_FocusedPins` 有更具体的填法：`CCTestMethod_SYNC` 要求「Specify this parameter to the ports defined in port() and burstRun()」；`CCTestMethod_ISR` 要求「Specify this parameter to all the ports defined in port() and isrRun()」（`02.07.13.20.01`、`02.07.13.20.02`）。这是文档事实。

## 和谁有关

- **[[testmethod]]** —— UTM 与 CCF 所属的 stage；本页只讲 context pins，test method class 的结构、`addParameter` / `run()` 生命周期留给 `how-to-create-a-universal-test-method-class`。
- **[[test-suite]]** —— `CCF_ContextType` / `CCF_FocusedPins` 是测试套件级参数值；「same value for all test suites」这条约束就是套件之间的关系。
- **[[testflow-properties-view]]** —— 参数值在测试套件的 Properties view 里设置与查看（`02.07.02.02.02` 的 `Options` 说明：值「are displayed when you try to change the parameter value in the test suite view」）。
- **[[pin-string]]** —— 普通 pin/pin list/pin group 参数类型；与 `ContextPins` 的用途不同。
- **[[option-list]]** —— 与 `ContextPins` 同在 SmarTest 7.2.0 引入的参数类型。
- **[[ctxt]] / [[gctx]] / [[constraint-level-mode-context-match]]** —— 另一个 context（mode context）；看错名字时从这里纠正。
- **`execution-context`** —— 第三个近名概念（`SQEC` 的 port 子集）。CCF-ISR 会按 focused port name 生成 sequence context，但本页不展开该页内容（按建页计划不与 `execution-context` 互链）。

## 版本

- **CCF**：Introduced in SmarTest 6.5.4（`02.07.08`、`02.07.08.04`）。
- **`ContextPins` 参数类型**：SmarTest 7.2.0（`02.07.02.02.02` 的 Functional changes：「New parameter types: ContextPins, OptionList」；`02.07.04.01.03` 同）。
- **`CCTsetContextPins` / `CCTgetContextPins`**：SmarTest 7.2.0 引入；7.2.1 把 API 从 `CCT_setContextPins` / `CCT_getContextPins` 改名（两页的 Functional changes）。
- **CCF-ISR 模式**：SmarTest 7.2.0 引入；`CCF_ParallelISR` 于 7.3.2 引入（`02.07.08.01`）。
- **`CCF_FocusedPins` / `CCF_ContextType` 本身的单独引入版本**：文档未覆盖。`02.07.08.04` 整篇标注 Introduced in SmarTest 6.5.4，但 Functional changes 只点名 `CCF_TimingSpecSetName`（7.1.3）等后加参数，没有给这两个参数单独版本。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.07.02.02.02_How_to_create_a_universal_test_method_class.htm` —— 种子；建类向导的参数类型清单、`ContextPins` 的一句话定义、版本变更。
- `02.07.04.01.03_addParameter.htm` —— `ContextPins` 作为 `addParameter` 参数类型的同一句定义、7.2.0 引入。
- `02.07.08.04_Test_method_parameters.htm` —— `CCF_ContextType` / `CCF_FocusedPins` 的定义与取值、sequence context 生成、模板自带参数。
- `02.07.08_Concurrent_test_framework.htm` —— CCF 概念、CCF-Burst / CCF-ISR 的差别、按 port 合并 setup、ISR 只支持 SmartScale PS1600/PS9G。
- `02.07.08.01_CCF-ISR_mode.htm` —— focused port 上才应用 digital primaries、一个 independent port 组、CCF-ISR 版本。
- `02.07.08.02_Merging_the_setups.htm` —— pattern / level / timing 合并以 `CCF_FocusedPins` 为范围；留空的两种不同后果。
- `02.07.08.05_Testflow_variables.htm` —— `CCF_DevelopMode` 各档对合并与生成的控制。
- `02.07.02.12.02_How_to_create_a_CCF_block_in_the_testflow.htm` —— 同一 sequencer 组内 `CCF_FocusedPins` 必须相同、independent 只能一个 port。
- `02.07.04.01.14.32_CCTsetContextPins.htm` —— 设置 API 的语法、参数、头文件、版本与改名。
- `02.07.04.01.14.08_CCTgetContextPins.htm` —— 查询 API 的语法、返回值、版本与改名。
- `02.07.13.20.01_CCTestMethod_SYNC.htm` —— SmartRDI SYNC 模板要求 `CCF_FocusedPins` 填 `port()`/`burstRun()` 中的 port。
- `02.07.13.20.02_CCTestMethod_ISR.htm` —— SmartRDI ISR 模板要求填 `port()`/`isrRun()` 中的全部 port。
- `02.06.03.01.03.01_Mode_contexts.htm` —— mode context 由 `CTXT` 建立、level/timing/vector 必须选同一 context。
- `02.06.07.01.08.05.03.02.03_Using_execution_contexts.htm` —— execution context 是「a port list that is associated with a name」。
- `99_Unlisted_or_Unreferenced/99.0123_119762.htm` —— 「A context is a way to indicate which settings can be used together」的逐字定义，用于术语辨析。
