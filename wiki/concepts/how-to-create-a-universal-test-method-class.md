---
type: concept
title: Universal Test Method Class（UTM 类的结构与生命周期）
tags: [concept, testmethod, utm, cpp, initialize, run, register-testmethod, lifecycle]
related:
  - "[[testmethod]]"
  - "[[mapping-testmethod]]"
  - "[[context-pins]]"
  - "[[test-method-class]]"
  - "[[universal-test-method-library]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.02_How_to_create_a_universal_test_method_class.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.01_Universal_test_method_concept.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.01.01_Test_method_executor.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.01_How_to_create_a_universal_test_method_project.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.03_How_to_create_and_execute_a_universal-test-method-based_testflow.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.02.01_Working_with_Content_Assist.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.02.02.02.02_Working_with_Test_Method_Panel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.181_REGISTER_TESTMETHOD.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.03_addParameter.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.02_addLimit.htm
  - 01_Getting_started/01.06_Test_methods/01.06.02.03_3._Add_the_source_code.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Universal Test Method Class（UTM 类的结构与生命周期）

> UTM 类不是「写一个测量函数」就完事：它是一个 C++ 类，成员函数固定、注册宏固定、
> 每个成员在什么时刻被调用也是固定的。把 `initialize()` 和 `run()` 的职责或调用频率搞混，
> 参数接口就会对不上，site 之间的状态就会串。

## 语法 / 参数

类的固定成员与注册宏（`02.07.02.01`、`02.07.04.01.181`）：

| 成员 | 是否必需 | 文档给出的形式 | 职责 |
|---|---|---|---|
| `initialize()` | 是 | 只给函数名，未给完整 C++ 签名 | 定义 test method 的参数与 limit 接口 |
| `run()` | 是 | 只给函数名，未给完整 C++ 签名 | 定义测试设置与测量 |
| `postParameterChange()` | 否 | `postParameterChange(const std::string& parameterIdentifier)` | 参数值变化后的自定义检查 |
| `getComment()` | 是（按 “always contains” 表述） | 只给函数名 | 返回 test method 类的注释 |
| `REGISTER_TESTMETHOD` | 是 | `REGISTER_TESTMETHOD("identifier", class);` | 让类在 testflow 中以 `identifier` 出现 |

**文档事实**：`REGISTER_TESTMETHOD` 放在类定义末尾，类必须派生自 `testmethod::TestMethod`：

> This API makes a universal test method class visible in the testflow. It is used at the end of a test method class.

> The REGISTER_TESTMETHOD("identifier", class) makes the C++ class class (which must be derived from base class testmethod::TestMethod) visible in the testflow under the name identifier.

`identifier` 里可以带 `.`，testflow 编辑器的选择对话框会把它解释成层级分隔符（`02.07.04.01.181`）。

参数与 limit 的声明 API 只能出现在 `initialize()` 里（`02.07.04.01.03`、`02.07.04.01.02`）：

```
TestMethodParameterProxy addParameter("parameterIdentifier","parameterType", &pValueObject,
const TmParameterMode mode = TM_PARAMETER_INPUT)
.function1().function2()...;
```

```
TestMethodLimitProxy& addLimit(const std::string& testName)
```

**文档事实**：`addParameter` 声明的参数类型可以是 `int`、`double`、`string`、`PinString`、`SpecVariable`、`SpecValue`、`ContextPins`、`OptionList`、`FileString`（`02.07.02.02.02`）。其中 `ContextPins` 只用于并发测试框架的 focused pins，细节归 `context-pins` 页，本页不展开。`addLimit` 只声明 test name，limit 值默认 `NA`，必须在 testflow 里填（`02.07.04.01.02`）。

## 是什么

**工程形态**：一个 UTM 项目是纯 C++ 项目，与具体 device 无关；一个 test method 类是该项目的 C++ class implementation file：

> A test method project is a pure C++ project. The project is independent of all devices. You can use the test method in multiple devices by making reference to it.

> A test method class is a C++ class implementation file. This is the test method source file. It always contains the following methods:

构建产物不是可执行程序，而是共享库：

> The universal test method library is a plain C++ shared library.

所以「类」和「库」是两层（以下为推断）：类写对了，还要编译进 `lib<ProjectName>.so`（`02.07.02.02.01`、`02.07.02.01`），再由 testflow 通过注册名引用。**错在这里**：把 UTM 类当成 device 内的脚本，或期望类名和库名可以随意起。文档要求类名首字母大写（否则向导报错）、不同 UTM 项目避免同名类（要复用就放进不同子目录），项目名不能含 `.`，库名由项目名派生。

向导提供三种模板，选错模板会决定类的骨架和后续实现方式（`02.07.02.02.02`）：

- `Normal test method class` —— 普通 test method；
- `Concurrent test method class` —— CTF-based test method；
- `Customized shmoo test method class` —— 自定义 shmoo test method。

> To easily manage the test methods, it is not recommended to put normal test methods and concurrent test methods in one project.

**两段式职责划分**：`initialize()` 只负责「声明接口」，`run()` 负责「干活」。这不是风格问题，是 API 的硬边界：

> The APIs addParameter() and addLimit() are used in the method to define parameters and limits for the test method. Other test method APIs for setup, execution, and result calculation cannot be used in this function.

> The test method APIs except for addParameter() and addLimit() can only be used in the run() method.

**错在这里**：在 `initialize()` 里读参数、连 tester、下发 setup，或在 `run()` 里临时 `addParameter()`——前者被文档明确禁止；后者不在 `initialize()` 中声明，testflow 的参数接口就无从建立（推断）。参数必须在 `initialize()` 中声明，testflow 编辑器才能看到它并保存值；而且声明顺序有语义：

> The sequence of the parameters definition is important. When you change the parameter values outside the test method class, these values will take effect sequentially according to the definition sequence in the initialize() method. The parameters will also be displayed in the Properties view in the definition sequence.

**调用频率模型**：这是最容易理解错的部分。同一个类里，`initialize()` 按 test suite 计一次，`run()` 按「test suite × active site」计：

> The function is called once when the testflow is opened or when a new test method is added.

> The function is called once when an already loaded test method is changed and recompiled.

> At run-time, the function is called for each run of the testflow once at the beginning of each test suite.

> The function is called once in each test suite for each active site during the test suite execution.

`initialize()` 的循环语义还有三条例外，文档逐条写明：

> When looping the testflow, the function is called only for the first iteration once at the beginning of each test suite.

> When looping a single test suite, the function is called for each iteration at the beginning of the test suite.

> For the first run of a looped testflow, the function is called for bypassed test suites as well.

**错在这里**：把 site 相关的 setup 写成「每个 test suite 只做一次」的假设，放进 `initialize()` 或静态变量；`initialize()` 不是每个 site 调一次。反过来，`run()` 里也不能假设参数值会保留到下一个 site 或下一个 test suite：

> Although the initialize() function is called only once at the beginning of each test suite, SmarTest initializes the parameters to the default value for each invocation of the run() function and therefore for each active site.

如果 `run()` 里没有 site 特定的设置或结果处理，文档给出 `setStopSiteLoop()` 来关掉后续 site 的调用以省测试时间（`02.07.02.01`）。另一个边界是：**不能在一个 test method 里调用另一个 test method**，但可以调用自己的 C/C++ 函数（`02.07.02.01`）。

**`postParameterChange()` 的双次调用**：这个可选钩子定义参数被改写后要做什么，但它的调用点不止一处：

> The function is called once when the testflow is opened or when a new test method is added.

> At run-time, the function is called if a parameter is changed by getParameter(...).setValueAsString(...) in the run() function.

> At run-time, the function is called for each testflow run at the beginning of each test suite for each parameter that has been defined in the initialize() function. This is done after SmarTest has reset the parameters to the default values.

> Note that the function is called twice by the initialize() function. The first call initializes the parameter to the default value defined by the addParameter function. The second call sets the parameter to the value defined on the Parameters page or via the Test suite properties view.

**错在这里**：以为每个参数只回调一次，进而在里面做「只在最终值上才该做」的动作；或者在 `postParameterChange()` 里调用 test method API——文档明说 `Do not use the test method APIs in this function.`

**进程生命周期**：test method 跑在哪，和 testflow 是否结束无关。`02.07.02.01.01` 描述了两个 executor 进程，第一个用于生产执行，testflow 结束后**不退出**：

> The executor will not be terminated after the testflow execution. As a result, if there are any global or static variables used in UTM programming, they will not be re-initialized next time you run the testflow.

**错在这里**：用全局/静态变量当「每次运行都从零开始」的计数器或缓存。文档给的补救方式是在 testflow 里插入 initialize 或 download **special test suite** 来重置这些对象——注意这里的 “initialize special test suite” 是 testflow 的特殊 test suite，不是类的 `initialize()` 成员函数，名字相同但层级不同。调试时 UTM Debugger 始终挂第一个 executor；被断点阻塞时若还要跑单 suite 或 Shmoo，用第二个 executor，两者的全局/静态状态不会自动同步（`02.07.02.01.01`）。

**接口同步**：改了类里的参数/limit 之后，已存在的 testflow 文件不会失效（这是 UTM 的设计收益，`02.07.02.01`），但界面上的参数视图会与代码不一致：

> After you add or remove the parameters and rebuild the test method project, open the Properties view for the test suite using this test method, you will see that this view is grayed because the parameters displayed in this view are not consistent with those in the test method code.

要点 `Inconsistency Check` 让视图按代码更新。**错在这里**：改完参数直接构建就去 testflow 里找新参数，看到 Properties 灰掉就以为类写错了。

**文档未覆盖**：类的构造函数/析构函数何时被调用、类对象是否在多个 test suite 之间复用、向导生成模板的具体代码，文档均未说明。本页只写文档明确给出的调用时机，不据此推断机台内部实现。

## 典型用法

文档未给出完整的类模板原文（向导生成），下面的骨架只组合了有出处的最小片段，**是示意，不是文档逐字代码**：

```cpp
class MyTest : public testmethod::TestMethod {   // 基类要求见 REGISTER_TESTMETHOD
    void initialize() {
        // 只能在这里声明参数与 limit
        addParameter("pinList", "PinString", &mPinList);   // mPinList 由向导生成的成员承载
        addLimit("limit");                                  // 只声明名字，值在 testflow 里填
    }

    void run() {
        // 其余所有 test method API 只能在这里用
    }
};

REGISTER_TESTMETHOD("MyTest", MyTest);   // 放在类末尾，使类在 testflow 中可见
```

**读法**：`initialize()` → 只放 `addParameter` / `addLimit`；`run()` → 放测量、判定、datalog；类末尾 → `REGISTER_TESTMETHOD`。参数被删改后要重新构建，并在 testflow 的 Properties 视图点 `Inconsistency Check`。`run()` 内的具体测量写法（`TEST`、`CONNECT`、`ON_FIRST_INVOCATION_BEGIN/END` 等）见 `01.06.02.03` 的示例，本页不重复。

## 和谁有关

- **[[testmethod]]** —— test method 阶段的完整操作流（建项目、建类、构建、绑定 testflow）与产物清单。
- **[[mapping-testmethod]]** —— 同一件事在 GUI、文件、L2 API、L3 接口上的对应，包括 `REGISTER_TESTMETHOD` 与 testflow 文件的 `testmethod_class`。
- **[[test-method-class]]** —— object 页，建类向导的字段与操作步骤。
- **[[universal-test-method-library]]** —— 类编译后的共享库、目录位置与分发方式。
- **[[test-suite]]** —— 调用频率的计数单位：一个 test suite 对应一次 `initialize()`，其每个 active site 对应一次 `run()`。
- **[[testflow]]** —— test suite 的调度与 loop 语义，决定 `initialize()` 的循环特例。
- **[[pin-string]]**、**[[spec-variable]]**、**[[spec-value]]**、**[[option-list]]**、**[[file-string]]** —— 参数类型各自的格式。
- **[[on-first-invocation-begin]]** / **[[on-first-invocation-end]]** —— `run()` 里按 site 调用时可用的首调用标记，常与 site loop 一起出现。
- `context-pins`（待建）—— `ContextPins` 参数在并发框架中的含义，本页不展开。

## 版本

- UTM 整体：`Introduced before SmarTest 6.3.2`（`02.07.02.02.02`、`02.07.04.01.181`）。
- 项目向导：SmarTest 6.5.2 新增（`02.07.02.02.01`）；test method executor：SmarTest 6.5.0 引入，6.5.3 默认执行器改为第一个（`02.07.02.01.01`）。
- 类相关参数类型：6.5.0 `PinString` / `SpecVariable`；6.5.2 `SpecValue`；7.2.0 `ContextPins` / `OptionList`；7.2.1 `FileString`（`02.07.02.02.02`）。
- 类向导：7.1.3 支持选择模板；7.2.0 新增 `Customized shmoo test method class`（`02.07.02.02.02`）。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.07.02.02.02_How_to_create_a_universal_test_method_class.htm` —— 种子：建类向导、三种模板、类名规则、参数/limit 定义。
- `02.07.02.01_Universal_test_method_concept.htm` —— 核心：类的固定成员、`initialize()` / `run()` / `postParameterChange()` / `getComment()` 的调用时机与 API 限制。
- `02.07.02.01.01_Test_method_executor.htm` —— 两个 executor 进程、不退出导致的全局/静态变量语义。
- `02.07.02.02.01_How_to_create_a_universal_test_method_project.htm` —— 纯 C++ 项目、`.project` / `.cproject`、库名派生规则。
- `02.07.02.02.03_How_to_create_and_execute_a_universal-test-method-based_testflow.htm` —— 类如何被 testflow 选中执行、executor 不重置的 Note。
- `02.07.02.02.02.01_Working_with_Content_Assist.htm` —— 类代码里插入 API 语句的方式之一。
- `02.07.02.02.02.02_Working_with_Test_Method_Panel.htm` —— 按 class/function 类型插入 API 语句的面板。
- `02.07.04.01.181_REGISTER_TESTMETHOD.htm` —— 注册宏语法、基类要求、`identifier` 层级。
- `02.07.04.01.03_addParameter.htm` —— 参数声明语法与类型表。
- `02.07.04.01.02_addLimit.htm` —— limit 只声明名字、默认 `NA`。
- `01.06.02.03_3._Add_the_source_code.htm` —— `initialize()` / `run()` 中最小的 `addLimit`、`TEST`、`ON_FIRST_INVOCATION` 用法示例。
