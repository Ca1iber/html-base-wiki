---
type: concept
title: Shmoo Test Setup（Shmoo 测试的轴扫描与判定）
tags: [concept, shmoo, results, test-mode, axis, spec-variable, test-suite]
related:
  - "[[shmoo-tool]]"
  - "[[results]]"
  - "[[testmethod]]"
  - "[[equation-based-level-setup]]"
  - "[[test-suite]]"
  - "[[integrated-result-tool]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.03.02_Setting_up_a_shmoo_test_with_the_Shmoo_Tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.03.01_Shmoo_tests_in_the_Shmoo_Tool.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.03.02.01_The_parameters_for_the_x_y-axis_setups_for_a_shmoo_test.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.03.02.02_Test_modes.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.01.09_Shmoo.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.03.04.01_Colors_in_shmoo_plots.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.03.04.04_Viewing_different_types_of_results_on_a_shmoo_plot.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.04.02_Commands_in_the_menu_bar_and_the_shortcuts_in_the_toolbar.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.02_The_interface_of_the_Shmoo_Tool.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Shmoo Test Setup（Shmoo 测试的轴扫描与判定）

> shmoo 的每一格不是「一个测量值」，而是「在 (x, y) 这组参数下把被测对象重跑一次的结果」。
> 轴只负责铺网格，`testMode` 负责每格显示什么；两者混为一谈，就会选错轴参数类型或结果模式。

## 语法 / 参数

设置入口是 shmoo page 的 Properties view（`02.08.04.25.02`）。下表字段名以设置页为准；test method 参数表里的拼写差异在表内并列。

### 测试级参数

| 字段 | 文档事实 |
|---|---|
| `Testmethod` | 选 shmoo 测试方法：`ac_tml.AcTest.Shmoo`（默认；functional shmoo 与 test suite shmoo）、已创建的自定义 shmoo 测试方法、或仅 MTP 可用的 `MTP_FailBitCountShmoo.Execute`。 |
| `shmooTestSuite` | 要 shmoo 的 test suite 名；多个用 `;` 分隔。functional shmoo 与 MTP fail bit count 留空。多个 suite 必须具有相同 primaries。 |
| `title` | shmoo 图标题，默认 `"shmoo"`；执行后显示在 shmoo plot 上。 |
| `testName` | shmoo 测试名，默认 `Shmoo`；若要使用 test table / testflow limits 里的 limits，输入的名字必须在其中已定义。 |
| `testMode`（GUI 标签 `Testmode`） | 决定图上每格显示什么，默认 `pass/fail`；MTP fail bit count 默认 `fail bit count on device`。可多选。 |
| `resultPins` | 参与 shmoo 结果的 pin，默认 `@`（全部 pin）；只用于 functional shmoo 与 MTP fail bit count。 |
| `perPinResult` | 默认 OFF；只用于 functional shmoo。ON 看每个 result pin 各自的图，OFF 看所有 result pin 叠加的图。 |
| `isYAxisFirst` / `isYAxisFast` | 默认 OFF：OFF 为 X-first（先变 x），ON 为 Y-first（先变 y）。设置页写 `isYAxisFirst`，`02.07.05.01.09` 的参数表写 `isYAxisFast`，两处都描述同一语义。 |

### 轴参数（x 与 y 相同）

| 字段 | 文档事实 |
|---|---|
| `x` / `y` | ON/OFF，默认 ON；OFF 时该轴不出现在 shmoo plot 上，图变成一维 shmoo plot。 |
| `start` / `stop` | 起始值 / 终止值。 |
| `step` | `start` 与 `stop` 之间的间隔数（一个间隔 = 一个步宽），默认 `#10`；写法见下。 |
| `scale` | `Linear` 或 `Logarithmic`，默认 `Linear`。 |
| `parameterType` | `SpecVariable`（默认）、`Hardware Resources`、`Test Method Parameter`；`Test Method Parameter` 仅在 `shmooTestSuite` 选了 suite 名时可见。 |
| `setupPins` | 默认 `@`（全部 pin）；指定被变动的 spec variable 或 hardware resource 作用于哪些 pin；`Test Method Parameter` 类型下不显示。 |
| `spec` | 仅 `SpecVariable` 时可见；从所用 timing set 或 level set 中选一个 spec variable；它只在 `setupPins` 选中的 pin 上变化。 |
| `resourceName` / `unit` | 仅 `Hardware Resource` 时可见；可选 drive/receive edge、level resource（drive/receive high/low voltage 等）、HX instrument、HX resource。 |
| `tmParameter` / `unit` | 仅 `Test Method Parameter` 时可见；选被测 suite 中 `int` 或 `double` 类型的 test method parameter。 |

### `step` 的写法

- `number` —— 步宽，例如 `0.1`。
- `#number` —— 总间隔数，例如 `#10`；`#10` 是 10 个间隔，不是「步宽 = 10」。
- `#<number1>/<number2>` —— `number1` 是总间隔数，结果每 `number2` 个间隔显示一次；`number2` 只能是 2 的幂（1、2、4、8、16、…）。
- `f#number` —— 等价于 `#<number>/<4>`，例如 `f#96` = `#<96>/<4>`。文档明确它与 Fast Run Shmoo 不同：后者等价于 `#<number>/<2>`。

**文档事实**：Fast Run Shmoo（`Run Fast Shmoo`）只在 `step` 填 `#number` 或 `number` 时生效；填 `#<number1>/<number2>` 或 `f#number` 时该命令不起作用。按文档字面，这两者改变的是结果的显示密度；文档没有把它们描述成扫描算法。

### `testMode` 的取值

| 取值 | 显示 | 适用对象 |
|---|---|---|
| `pass/fail` | 每格 PASS 或 FAIL；默认。 | `ac_tml.AcTest.Shmoo` 的 functional / suite / 多 suite；多 suite 必须用。 |
| `first failing cycle` | 每格第一个失败 cycle 号。 | 仅 functional test。 |
| `first failing vector` | 每格第一个失败 vector 号。 | 仅 functional test。 |
| `cycle error count` | 每格失败 cycle 总数。 | 仅 functional test。 |
| `edge error count` | 每格失败 edge 总数。 | 仅 functional test。 |
| `user defined measurement` | 每格显示被测 suite 的一个结果值。 | 仅 shmoo over test suite 与 customized shmoo；结果需在 suite 代码里用 `judgeAndLog` 或 `SHMOO_RESULT` 定义。 |
| `fail bit count on device` | 每格整个 memory DUT 的失败 bit 数。 | MTP fail bit count；默认。 |
| `fail bit count per bank` | 每格某个 bank 的失败 bit 数。 | MTP fail bit count；可切换查看各 bank。 |
| `fail bit count per dq` | 每格某个 dq pin 的失败 bit 数。 | MTP fail bit count；可切换查看各 dq。 |

**文档事实**：可以同时选多个 test mode；执行后在同一张图上按 test mode 切换查看对应结果。`ac_tml.AcTest.Shmoo` 与 `MTP_FailBitCountShmoo.Execute` 的 test mode 集合不同。

## 是什么

### 一、shmoo 是二维参数网格上的重跑

> The shmoo test method gradually increases the values of two parameters of a test and run the test at certain values of these two parameters simultaneously. The result of a shmoo test is a two-dimensional plot where the x-axis and y-axis represent the two parameters respectively. In the shmoo plot, every cell at a (x, y) pair displays a test result of the shmooed test by using colors or texts.

轴上的每个位置是一个参数值；一个 cell 是 `(x, y)` 这组值下重跑被测对象的结果。因此配置 shmoo 实际是在配置两组互不相干的字段：轴决定网格怎么铺，`testMode` 决定每格记录什么。轴上的参数值不是「测量目标」，而是「测试条件」。

### 二、轴只定义「变什么、变哪些 pin、变多大范围」

`parameterType` 决定轴上的值指向哪一层资源：

- **`SpecVariable`（默认）**：`spec` 只能从「所用的 timing set 或 level set」里选，并且只在 `setupPins` 选中的 pin 上变化。**推断**：文档把可选范围限定在 used set，范围外的 spec 不会出现在可选列表里。
- **`Hardware Resources`**：直接指向 timing resource、level resource、HX instrument 或 HX resource。文档列出的是 drive/receive edge、各种 level resource、HX instrument、HX resource。
- **`Test Method Parameter`**：指向被测 suite 里 `int` 或 `double` 类型的 test method parameter。文档限定它只在 `shmooTestSuite` 选了 suite 名时可见；**推断** 因为 functional shmoo 没有「test suite 参数」这一层可指。

`setupPins` 默认是 `@`（全部 pin）。**推断**：不显式收窄时，spec 或 hardware resource 的变化会落到所有 pin 上，图和预期可能不符。

`x` / `y` 的 ON/OFF 决定维度：OFF 时该轴不出现在图上，图变成一维 shmoo plot。`start` / `stop` 定范围，`step` 定间隔。`step` 的 `#number` 是「间隔数」而不是「步宽」；`#<n1>/<n2>` 的 `number2` 只能是 2 的幂，这一条是硬语法。`scale` 选 Linear 或 Logarithmic，默认 Linear。

`isYAxisFirst`（或 `isYAxisFast`）描述的是扫描顺序：OFF 先变 x，ON 先变 y。**文档未覆盖** 它是否会改变网格点集合；文档只描述顺序。

### 三、判定（`testMode`）与轴正交

> The modes selected here determine what kinds of test results will be displayed on the shmoo plot, such as pass/fail, error numbers, or measured values.

同一组 `start` / `stop` / `step` 可以渲染成 PASS/FAIL、错误号或测量值；改 `testMode` 不需要改轴。反过来，轴参数类型也不决定图上显示什么。轴和判定是两条独立的配置线。

`pass/fail` 的语义随 shmoo 对象变化。对 functional test，它是该 `(x, y)` 下 pattern 执行结果的 pass/fail；对多个 test suite，它是聚合判定：

> Pass indicates all test suites are pass at this cell. Fail indicates at least one test suite is failed at this cell.

**文档事实**：多 suite 必须选 `pass/fail`。**推断** 因为一个 cell 要汇总多个 suite 的判定，而 `first failing cycle` / `first failing vector` / cycle / edge error count 描述的是单个 functional 执行内部细节，不是多 suite 的聚合结果。

`user defined measurement` 需要 suite 代码用 `judgeAndLog` 或 `SHMOO_RESULT` 发布结果；**推断** 没有发布就没有值可显示。MTP 的判定是 fail bit 数；`resultPins` 不含 dq pin 时，图上不会出现数字。

判定结果的显示：PASS 为绿、FAIL 为红、无数据为白；值结果模式用多个 color bin 表示 cell 失败率，最多 20 种颜色，bin 数可调 2–20。**文档事实**：`02.08.04.25.03.04.01` 同时写 `The Shmoo Tool does not support color customizations.` 和 user defined measurement 的 color bin 可定制；**推断** 前者指 PASS/FAIL 固定色，后者指值模式的 bin 映射。

### 四、shmoo 的对象决定基础 setup 和字段是否生效

文档把 shmoo 测试分成五类，并写明它们 setup 基本相同：

> The setups for the above shmoo tests are the same except for a few parameters.

差异集中在基础 setup 从哪来、结果字段是否适用：

- **Functional test**：执行后图上显示与 pass/fail 相关的 pattern 执行结果，可显示 pass/fail、first failing cycle、first failing vector、总错误数、edge error count。Primaries 必须选 Timing、Level、Context；Pattern 必选。
- **单个 test suite**：图上显示该 suite 的 pass/fail 或测量值。填了 suite 名后，Properties view 里的 Primaries 组消失，shmoo test 自动使用被测 suite 的 primaries。
- **多个 test suite**：一个一个地 shmoo，最后生成一张 pass/fail 图；每个 cell 只有 Pass 或 Fail。各 suite 必须有相同 primaries，否则 `you cannot shmoo`。
- **Customized shmoo**：只有现成的 suite shmoo 做法满足不了需求时才用；必须先创建自定义 shmoo 测试方法。Pattern 是否必选取决于该方法是否用 pattern；Analog 只在自定义方法有 analog 设置时才设。
- **MTP fail bit count**：仅 MTP 可用，用来在图上显示失败 bit 数；要求安装 MTP 软件。Pattern 必选；`resultPins` 必须包含 dq pin；`setupPins` 必须只能是 `@`，否则文档明确会出错。

这也是为什么某些字段会「消失」：不是文档省略，而是该对象不需要。例如 7.2.1 起，suite shmoo 的 Primaries 组消失，`resultPins` 与 `perPinResult` 对该类设置也不可见；suite 与 customized 的结果 pin 按 `Viewing the test results of a test suite on the shmoo plot` 的做法处理，不在本页展开。

### 五、扫描算法与执行语义

> In linear mode, the test method starts with values entered for x-start and y-start, and then repeats the measurement with specified increments along X-axis, continuing line by line along the Y-axis.

> When a linear shmoo runs, the parameter on X-axis is moved by step stepWidthX in every measurement. If its value is larger than stopX, it will be reset to startX and the parameter on the Y axis is moved by the step stepWidthY. When the resource on Y axis is larger than stopY, the shmoo measurement stops.

> When a binary shmoo runs, it first performs a linear shmoo. After the linear shmoo finishes, it reduces both the X-axis and Y-axis step width by half and do measurement on the points whose surrounding points' measured results are different to find out the pass/fail transition boundary. The binary shmoo stops when the step width for X-axis and Y-axis equal (stop_value-start_value)/total_step_number.

**文档事实**：`02.07.05.01.09` 介绍 linear 与 binary 两种算法，但 Shmoo Tool 的设置字段里没有算法选择项；**文档未覆盖** 在 Shmoo Tool 里怎样选 binary。`isYAxisFirst` 只定义先变 x 还是先变 y，文档没有把它描述成算法选择。

伪代码的首尾是 `save hardware and software status` 与 `restore hardware and software status`；**推断** 因此 shmoo 是运行期受控地临时改值，结束后恢复，不是永久改 setup。

多 site 行为是 test method 的属性：标准 `ac_tml.AcTest.Shmoo` 串行执行多个 site，文档明确没有参数可切成并行；要并行必须用 customized shmoo test method。**文档事实**。

最关键的一条解释性警告：

> The specs that are varied by the shmoo test are normally used in various equations, which are set up in the equation object. Therefore, other resources may depend on these specs and change as they are varied. These implicit dependencies must be taken into account when interpreting the results of a shmoo plot.

也就是说，轴上的 x/y 只标出被直接改变的那个 spec；通过 equation 依赖它的其它 resource 可能一起变化。**推断**：把图当成单变量扫描来读，会把 equation 带来的变化误判成「这个参数本身的效果」。

### 六、常见错配：错在哪

| 错配 | 后果 |
|---|---|
| `#10` 当成步宽 10 | **文档**：`#number` 是总间隔数；`#10` 是 10 个间隔，不是步宽 10。 |
| `#<n>/<3>` | **文档**：`number2` 只能是 2 的幂；3 不符合语法。 |
| `f#96` 当成 Fast Run Shmoo | **文档**：`f#96` = `#<96>/<4>`；Fast Run Shmoo = `#<n>/<2>`，且只在 `number` / `#number` 时生效。 |
| 选 `Test Method Parameter` 但 `shmooTestSuite` 为空 | **文档**：该类型只在选了 suite 名时可见/可用。 |
| `SpecVariable` 不在所用 timing/level set 中 | **推断**：文档把可选范围限定为 used set，范围外的 spec 不在可选列表里。 |
| 忘记设 `setupPins` | **推断**：默认 `@`，变化会落到所有 pin，而不是你以为的那几个。 |
| `resultPins=@` 同时 `perPinResult=ON` | **文档**：`If you select @, you cannot select ON in the perPinResult field.` |
| MTP 的 `setupPins` 不是 `@` | **文档**：`Otherwise, errors will occur.` |
| MTP 的 `resultPins` 不含 dq pin | **文档**：图上不会显示数字。 |
| 多个 suite 不选 `pass/fail` | **文档**：多 suite 必须选 `pass/fail`。 |
| 多个 suite 的 primaries 不同 | **文档**：`you cannot shmoo`。 |
| Functional / MTP 不选 Pattern | **文档**：这两种 shmoo 必须选 pattern；只有 customized 才视方法而定。 |
| 把只在某类对象可用的 `testMode` 用到另一类 | **文档**：first failing cycle/vector、cycle/edge error count 仅 functional；user defined measurement 仅 suite/custom；fail bit count 仅 MTP。 |
| `testName` 不在 test table / testflow limits | **文档**：若要用这些 limits，名字必须已定义；具体报错文本未覆盖。 |
| 只看轴上的 spec，忽略 equation 依赖 | **文档**：依赖该 spec 的其它 resource 可能一起变，解读时必须计入。 |

### 文档边界

- **文档未覆盖** Shmoo Tool 的 linear/binary 算法选择入口；`02.07.05.01.09` 只介绍算法本身。
- **文档未覆盖** `x` 与 `y` 同时为 OFF 时图的形态。
- **文档未覆盖** 多个 suite 时 `Test Method Parameter` 取哪个 suite 的参数。
- **文档未覆盖** `isYAxisFirst` / `isYAxisFast` 的最终拼写，以及它是否改变网格点集合（文档只写扫描顺序）。

## 典型用法

文档说五类 shmoo 的 setup 基本相同；把「对象 → 必配 → 结果侧」对齐，就能看出哪些字段在什么对象下才生效。

| shmoo 对象 | Testmethod | 基础 setup / 必选项 | 结果侧重点 |
|---|---|---|---|
| Functional test | `ac_tml.AcTest.Shmoo` | Primaries 的 Timing/Level/Context + Pattern；Analog 不用 | `pass/fail` 或 first failing cycle/vector、cycle/edge error count；`resultPins` / `perPinResult` 可用 |
| 单个 test suite | `ac_tml.AcTest.Shmoo` | `shmooTestSuite` 填 1 个 suite 名；Primaries 组消失，自动用 suite 的 primaries | `pass/fail` 或 `user defined measurement`；`resultPins` / `perPinResult` 不适用 |
| 多个 test suite | `ac_tml.AcTest.Shmoo` | `shmooTestSuite` 填 `A;B`；各 suite 必须同 primaries | 必须 `pass/fail`；一格全部 suite 通过才 PASS |
| Customized | 已创建的自定义 shmoo 方法 | `shmooTestSuite` 视方法而定；Pattern 可选；Analog 仅方法需要时设 | `user defined measurement` 等由方法决定 |
| MTP fail bit count | `MTP_FailBitCountShmoo.Execute` | 需 MTP 软件；Pattern 必选；`resultPins` 含 dq；`setupPins=@` | `fail bit count on device` / `per bank` / `per dq` |

**前置（文档事实）**：先在 SmarTest 打开 testflow 并 load full setups；MTP fail bit count 还要求已安装 MTP 软件。

**配置顺序（建议）**：

1. 先按对象定 `Testmethod` 与基础 setup：functional / MTP 设 Primaries 和 Pattern，suite 用 suite 自己的 primaries。
2. 再定 `x` / `y` 的 `parameterType` 与具体 spec / resource / tmParameter；这一步只回答「扫什么」。
3. 用 `start` / `stop` / `step` / `scale` 定网格；要一维图就关掉一个轴。
4. 最后定 `testMode`、`resultPins`、`perPinResult`；这一步只回答「每格记什么」。

**最小理解示例（示意）**：functional test，`Testmethod` 选 `ac_tml.AcTest.Shmoo`，`shmooTestSuite` 留空，Primaries 选 Timing/Level/Context/Pattern；两个轴都用 `SpecVariable`（例如一个取 level set 的 spec，一个取 timing set 的 spec），`step` 用默认 `#10`，`testMode=pass/fail`，`resultPins=@`。前四项决定网格，后两项决定判定；改 `testMode` 只改图的显示，不改网格。

## 和谁有关

- **[[shmoo-tool]]** —— Shmoo Tool 的对象页：打开、shmoo page / Properties view、执行、查看、保存，以及转入 testflow。本页只讲 setup 背后的原理。
- **[[results]]** —— Shmoo Tool 属于 results 阶段；shmoo plot 是结果分析产物，可存 PNG / ASCII，suite 的 shmoo 图在 Integrated Result Tool 中查看。
- **[[testmethod]]** —— `ac_tml.AcTest.Shmoo` 与自定义 shmoo 方法都是 test method；`Test Method Parameter` 轴类型指向被测 suite 的 `int` / `double` 参数；多 site 串行/并行也是该方法的属性。
- **[[equation-based-level-setup]]** —— `SpecVariable` 轴取自所用 timing/level set 的 spec variable；spec 参与 equation 时，其它 resource 会随之变化，对应本页第五节的隐式依赖警告。
- **[[test-suite]]** —— `shmooTestSuite` 指向 test suite；多 suite 必须共享 primaries，suite shmoo 自动使用这些 primaries。
- **[[integrated-result-tool]]** —— 7.2.1 起，执行 suite 或 testflow 的 shmoo 后，shmoo plot 在 IRT 的 Shmoo view 查看，不再由 Shmoo Tool 显示。

## 版本

- Shmoo Tool 的 shmoo 设置：**SmarTest 7.2.0** 引入。**7.2.1** 移除 shmoo page 上的 setup panel，改用 Properties view；suite shmoo 的 Primaries 组消失，`resultPins` / `perPinResult` 不可见。**7.2.2** `shmooTestSuite` 接受多个 suite 名。
- x/y 轴参数：**7.2.0** 引入；**7.2.1** HX instrument / HX resource 并入 hardware resources。
- Test modes：**7.2.0** 引入；**7.2.2** 支持多 suite。
- Shmoo test method：**SmarTest 6.5.2** 引入；**7.2.0** 加入 `shmooTestSuite`、`isYAxisFast`、`perPinResult`、`x` / `y`、`tmParameter`、`Test Method Parameter`、user defined measurement 与 suite shmoo；**7.2.1** HX 并入硬件、suite/testflow 的图改在 IRT 查看；**7.2.2** 支持多 suite；**7.6.1** 修复 `setupPins` 对 DC pin 的支持。
- 颜色：**7.2.1** 引入；**7.3.3** 引入 customized color mapping。
- 本 wiki 面向 SmarTest 7.10.3；以上按文档整理，未在机台上验证。

## 出处

- `02.08.04.25.03.02_Setting_up_a_shmoo_test_with_the_Shmoo_Tool.htm` —— 设置流程、五类 shmoo、`title` / `shmooTestSuite` / `isYAxisFirst` / `testName` / `testMode` / `resultPins` / `perPinResult`、前置条件与 Functional changes。
- `02.08.04.25.03.01_Shmoo_tests_in_the_Shmoo_Tool.htm` —— 五类 shmoo 的对象定义与各 type 的结果含义。
- `02.08.04.25.03.02.01_The_parameters_for_the_x_y-axis_setups_for_a_shmoo_test.htm` —— x/y 轴参数：ON/OFF、start/stop/step、scale、parameterType、setupPins、spec、resource、tmParameter。
- `02.08.04.25.03.02.02_Test_modes.htm` —— 各 test mode 的定义、适用对象与多选。
- `02.07.05.01.09_Shmoo.htm` —— shmoo 定义、linear/binary 算法、多 site 串行/并行、equation 隐式依赖、完整参数表与版本。
- `02.08.04.25.03.04.01_Colors_in_shmoo_plots.htm` —— PASS/FAIL/无数据颜色、值结果模式的 color bin。
- `02.08.04.25.03.04.04_Viewing_different_types_of_results_on_a_shmoo_plot.htm` —— 多 test mode 可切换查看。
- `02.08.04.25.04.02_Commands_in_the_menu_bar_and_the_shortcuts_in_the_toolbar.htm` —— Fast Run Shmoo 的等价写法与生效条件。
- `02.08.04.25.02_The_interface_of_the_Shmoo_Tool.htm` —— shmoo page 与 Properties view 是 setup 入口；plot 轴上的箭头表示 primaries。
