---
type: concept
title: Offline Result Emulation（离线结果仿真）
tags: [concept, offline, emulation, ore, result, debug]
related:
  - "[[results]]"
  - "[[testmethod]]"
  - "[[testflow]]"
  - "[[hardware-response-emulator]]"
  - "[[result-configuration]]"
  - "[[dps-task]]"
  - "[[spmu-task]]"
  - "[[task-list]]"
  - "[[smartcalc-framework]]"
  - "[[flow-sequence-editor]]"
  - "[[test-suite]]"
  - "[[on-first-invocation-begin]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12_Offline_Result_Emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.01_Pre-silicon_and_emulation_workflow.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.02_Concept_of_offline_result_emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.03_Test_program_requirements_for_offline_result_emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.04_Configuration_API_for_the_offline_result_emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.04.01_OfflineResultEmulationConfig.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.04.02_Activation_and_deactivation_of_the_offline_result_emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.04.03_Activating_offline_result_emulation_in_the_testflow.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.05_Offline_result_emulation_setup_file.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.05.01_Setup_file__mapping_to_SmarTest_concepts.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06_Examples_on_how_to_use_offline_result_emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.01_Digital_offline_result_emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.01.01_Processing_a_setup_file_for__digital__offline_result_emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.02_Parametric_offline_result_emulation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.02.01_Offline_result_emulation_for_the_FlexDC_API.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.02.03_Sample_code_for_FlexDC_API_usage_-_with_ORE.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.02.04_Offline_result_emulation_for_TMUs.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.03_Offline_result_emulation_for_the_analog_API.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.03.04_Sample_setup_file_for_digital_capture__ORE.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.12.06.03.08_Offline_result_emulation_for_Class_RESULT_AREA_CONFIG.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Offline Result Emulation（离线结果仿真）

> ORE 不是回放录制数据，也不是直接伪造 pass/fail 或 bin。它把用户按 device spec 编好的
> **原始数值、波形、X-cycle 失败**注入结果链的固定层级；把「注入口」当成「判定口」，
> 就会写出根本无法生效的 setup file。

## 语法 / 参数

**全局开关**是一个单例类（`02.07.12.04.01`），头文件
`/opt/hp93000/soc/prod_com/include/MAPI/OfflineResultEmulationConfig.h`：

| 成员 | 作用 |
|---|---|
| `instance()` | 取得保存全局 ORE 配置的单例引用。 |
| `load(const STRING& configFile)` | 加载 ORE setup file。路径可相对 device 目录或绝对路径。**替换**之前已加载的 setup 数据，且**不会**自动启用 ORE。 |
| `unload()` | 卸载先前 `load()` 的 setup 数据。 |
| `enable()` | 启用全局 ORE 模式。 |
| `disable()` | 停用全局 ORE 模式；已加载的配置数据保留不动。 |

**setup file** 是 XML，根元素 `<offlineResultEmulation>`。文档给出的 XML 元素 → SmarTest 概念映射（`02.07.12.05.01`，该表按 Digital / Parametric / Analog / Digital capture 分列，含跨列合并）：

| XML element.attribute | 对应的 SmarTest 概念 |
|---|---|
| `pattern.name` | Pattern |
| `measurement.name` | Named FlexDC task execution / Result handle / Result area |
| `waveform.id` | Capture ID（可选） |
| `waveform.file` | 波形文件名 |
| `value.val` | FlexDC task 结果 |
| `pin.name` | Pin 名 |
| `site.number` | Site 号（可选） |
| `testSuite.name` | Test Suite 名（可选，仅 DC 或 analog 测试使用） |

**文档事实**：ORE 需要 **S&S_TOOLS_PACKAGE** 软件许可，许可缺失时 ORE 被禁用（`02.07.12`、`02.07.12.03`、`02.07.12.04.02`）。

## 是什么

### 它补的是「离线执行没有真实响应」这个坑

SmarTest 在离线模式下，器件响应本来是没有的。没有 ORE 时系统返回硬编码值；有 ORE 时由用户提供结果。文档的准确定义：

> Offline result emulation (ORE) enables user defined test and measurements results for offline verification, debugging and regression testing of test flows, test methods, and DSP routines before the device is available, without needing recorded data.

> On the basis of the device specification you define different kinds of failures that your test programs shall detect. With ORE you can start evaluating the test programs before the first device is available and complement the pre-silicon evaluation of the production process.

三种运行状态（`02.07.12.02`，逐字）：

> SmarTest runs in offline mode and offline result emulation is disabled: Hard coded values will be returned for parametric measurements and captured waveforms (typically 0.0). Digital patterns will always pass.

> SmarTest runs in offline mode and offline result emulation is enabled: Parametric values and captured waveforms are taken from the ORE setup data configuration file which has an XML based data format. For digital patterns, failing cycles are specified in this file.

> SmarTest runs in online mode: offline result emulation has no effect, no matter if enabled or not.

**为什么容易理解错**：离线 + 未启用 ORE 时，view 里看到的是 0.0 和「全 pass」。这看起来像「测试程序没问题」，实际上 fail 分支、binning、DSP 后处理从未被走到。ORE 的意义正是制造出这些 fail，让离线运行的 testflow 真的进入 fail 分支。**文档事实**：在线模式下无论开关如何，ORE 都不起作用——它不是在线数据通路的一部分。

### 注入层级：ORE 给的是「DUT 响应/测得数据」，不是「判定结果」

这是本页最核心的原理：

> It is important to note that parametric results and captured waveforms are injected at the lowest level of the result chain, whereas digital cycle failures are injected at the test level.

> It is not possible to directly specify the digital DUT response on the lowest level, directly inject test results for parametric measurements or captured waveforms, and directly inject test suite results or test flow results.

由此可以推出（**推断**，但由上面两句直接支撑）：parametric 值与 capture 波形进入后，仍由 test method 里的 `TEST()` 语句/limits 判 pass/fail；digital 则把指定 cycle 标成 failure，pattern 结果据此变化。test suite 的 pass/fail 分支和 binning 是这些中间结果的下游，**不能**在 setup file 里写死。

三句因果的边界：

- 不能只写「这个 pattern 失败」而不写哪个 cycle / 哪个 pin 失败——digital 失败必须落到 pin 的 X-cycle；
- 不能直接写「我的测量结果是 pass」——只能给数值，让 limits 去判；
- 不能写「这个 test suite 走 fail 分支」或「出哪个 bin」——文档明确说不能直接注入 test suite result / test flow result。

**文档表述不一致（记录，不合并）**：`02.07.12.02` 说 parametric/capture 注入在 "the lowest level of the result chain"、digital cycle failures 注入在 "the test level"；`02.07.12.05` 则写：

> SmarTest injects emulation waveforms and parametric values on test method level and digital fails on the firmware level. The injection on the firmware level implies that the digital fails are visible on the test method API level as well.

两篇对同一注入点用了不同的层级措辞（lowest level / test method level；test level / firmware level）。本页不推断哪一组更精确，只保留原文。对配置者的实际提示是：**注入的是数据源，不是 verdict**。

### Digital 路径：X-cycle → receive edge → result mode

digital ORE 的失败单位是 **X-cycle**，不是 vector 名、也不是「pattern 整体 pass/fail」。机制（`02.07.12.06.01.01`）：

> The result emulation determines the x-mode of the pattern, that is, the number of X-cycles that make up one tester cycle, by looking up the base wavetable of this pattern. If a STATEMAP section is present in the wavetable, this STATEMAP section defines the ratio of X-cycles to tester cycles. If no STATEMAP section exists, this ratio is determined by an analysis of the device cycle names.

> The offline result emulation associates every X-cycle within one tester cycle with one receive edge. The result mode (which is set in the Result Configuration window) determines which edges are used.

所以 setup file 里的 `xmode_cycle="4"` 落在哪个 receive edge，取决于 **Result Configuration 的 result mode**：文档要求 `P/F of the Result Width` 设成 one bit codes，并在 `Edge to Result Relation` 子窗口里一 edge 一 result 地定义。失败 X-cycle 对应的 edge 会被置为 FAILED。

**错点**（文档明说）：

> The offline result emulation takes no account of the edges that are actually used in the waveforms. These come into play only when the injected results are displayed in the expanded mode of the Pattern Debug Tool. This can lead to a discrepancy between the failure injection file and the actual results if the result mode is not defined according to the actual waveform definitions.

文档的示例把后果写得很直白：result mode 选成 `r3` / `r4`，而波形里只用了 `r1` / `r2` / `r7` / `r8` 时，被置 FAILED 的 edge 不在波形中，波形里真正用到的 edge 又没被置 FAILED——

> only X-cycles 0 and 1 of tester cycle 0 fail, and judging only from the SC (State Character) column, tester cycle 1 even passes.

也就是说：**failure 注入文件本身没错，result mode 配错会让失败「消失」或错位**。

其它 digital 规则（`02.07.12.06.01`）：

- 失败按名字绑定 pattern 与 pin / pin group，两者都必须给；`<site>` 可选，省略则该 pattern 的任何 site、任何一次执行都生效。
- 同一 pattern 在 burst 里被调用多次时，每次的失败相同。
- 可用单 cycle、cycle 区间（`to=`）、或 `<failAll/>`。
- **指定 X-cycle 需要带 STATEMAP 的 wavetable，或合适的 device cycle 名**（Note）。
- ORE 支持每个 port 不同的 x-mode；**match loops 永远 pass**。
- 粒度只能是 1、2、4、6、8；x-mode 不是 2 的幂时，取「大于 x-mode 的最小粒度」。
- timing x-mode > 4 时不能自选要记录的 edge：必须记 6 或 8 个结果，即使选 6 个，也总是**前 6 个 edge**。

### Parametric / capture 路径：靠「名字」把数据接到代码上

parametric ORE 不改变 test method 的结构，而是靠命名关联（`02.07.12.06.02`）：

> Measurements are linked to FlexDC task objects by name (and optionally name of the calling test suite)

> The name is an additional parameter for the execute() member functions

> Measurement names in the external setup file need to match names in the test method code

也就是说：setup file 里的 `<measurement name="...">` 必须与代码里 `task.execute("...")` / `tasks.add(task, "...")` 用的标识一致；`getValue()` 从外部存储返回值（`02.07.12.06.02.03`）。名字对不上，就没有数据可注入——这是最常见的「配置没错却拿不到值」。

支持范围（`02.07.12.06.02.01`）：能力只提供在 FlexDC API 的 `PPMU_MEASURE` / `PPMU_PIN_MEASURE`、`DPS_TASK` / `DPS_PIN_TASK`、`SPMU_TASK` / `SPMU_PIN_TASK`、`TASK_LIST` 这几个类上；文档原话只承诺对 **DPS、SPMU、PPMU** 的 parametric 测量提供该能力。TMU 另有专门支持（`02.07.12.06.02.04`，SmarTest 7.2.0 起）：可仿真 raw results、周期计算、统计量（`MAX` / `MIN` / `MEAN` / `MEDIAN` / `MINMAX` / `STDEV`）以及 TMU 错误码（`type="ERROR"`，值为若干 `TMU::ERROR_TYPE` 枚举之和）。

Capture 侧：

- **analog**：波形按 SmartCalc 的结果句柄关联；用 SmartCalc 的 test method 无需改动，也覆盖 Burst upload（`02.07.12.06.03`）。
- **digital capture**：波形由 result area + site 唯一确定，`RESULT_AREA_CONFIG::appendArea()` 建 result area 是**强制**的（`02.07.12.06.03.08`）：

> Digital capture waveforms are unambiguously identified by the result area and the site number. The creation of a result area with the member function appendArea() of the class RESULT_AREA_CONFIG is mandatory for offline result emulation as it is used to associate the result array with the offline data.

  文档的 digital capture 示例 setup 里**没有 `<pin>` 元素**（`02.07.12.06.03.04`），只有 `<measurement name="...">` 和 `<site><waveform file="..."/></site>`。
- 波形文件是 ASCII，每行一个值，**没有 header**；整数或浮点都行（`02.07.12.06.03`）。

### 全局开关：启用是独立动作，且要放对位置

`load()` 与 `enable()` 分离，是 ORE 最容易漏的一步：

> This function does not automatically enable the offline result emulation. To enable it call separately the enable() function.

`load()` 会**替换**先前加载的 setup 数据。`enable()` 应放在 testflow 开头，`disable()` 放在所有测试结束之后：

> It should be called at the beginning of the testflow to avoid unwanted side effects.

> The function should by called at the end of the testflow, after all tests have been concluded.

程序侧的要求（`02.07.12.03`）：**setup file + 读它的 activation test method 在任何用例下都必需**；parametric 用例需要改 test method；用 analog / digital capture 的 test method 若还没用 SmartCalc，需要改为使用 SmartCalc API。

## 典型用法

**最小 setup file**（把 digital 与 parametric 放进同一个文件；`02.07.12.05` 说一个文件可含全部注入数据）：

```xml
<offlineResultEmulation>
  <pattern name="testPattern1">
    <site number="1">
      <pin name="Q0">
        <fail xmode_cycle="4" to="7"/>
      </pin>
    </site>
  </pattern>
  <measurement name="myMeasurement1">
    <pin name="Q4">
      <value val="1.25"/>
    </pin>
  </measurement>
</offlineResultEmulation>
```

**activation test method 里的开关**（`02.07.12.04.02`，放在 `ON_FIRST_INVOCATION_BEGIN()` / `END()` 之间，见 [[on-first-invocation-begin]]）：

```cpp
OfflineResultEmulationConfig& oreConfig = OfflineResultEmulationConfig::instance();
oreConfig.load("ore/oresetup.xml");
oreConfig.enable();
// ... testflow ...
oreConfig.disable();
oreConfig.unload();
```

文档还给出「仅在离线模式自动激活」的写法：用 `GET_SYSTEM_FLAG("offline", &isOffline)` 判断后决定 load+enable 还是 disable+unload（`02.07.12.04.02` 的 `Init_ORE.cpp` 示例）。

**testflow 位置**：在 Flow Sequence Editor 里把读 setup file 的 activation test suite 插到 testflow **最前面**（`02.07.12.04.03`）：

> Note that inserting the ORE-enabling test suite anywhere except at the beginning of the testflow may cause unwanted effects.

**建议**（非文档要求）：digital 用例先确认 pattern 的 base wavetable 有没有 STATEMAP，再按实际 waveform 里的 edge 顺序配 result mode；否则失败会落在波形里不存在的 edge 上（见上文错点）。

## 和谁有关

- **[[results]]** —— **文档事实**：ORE 被 results stage 页列为「离线结果」；它产出的是模拟结果，不是机台真实结果（`02.07.12`）。
- **[[testmethod]]** —— **文档事实**：`02.07.12` 属 test method 章；ORE 的配置接口、FlexDC/TMU 支持、示例都在 test method API 文档树里。
- **[[testflow]]** —— **文档事实**：activation test suite 要插在 testflow 开头，否则可能产生 unwanted effects（`02.07.12.04.03`）。
- **[[hardware-response-emulator]]** —— **文档事实**：两者互链，同列在 pre-silicon / emulation workflow；HWRE 用按调用命名的响应文件（`Testsuite;MAPI;call#;site#`）与 Import/Store 模式，ORE 用单个 XML setup file + 全局开关。**推断**：二者是两套独立机制，所读文档未说明能否同时使用。
- **[[result-configuration]]** —— **文档事实**：digital 失败注入依赖 result mode（one bit codes + Edge to Result Relation）与 granularity 1/2/4/6/8；配错会让失败 edge 与波形不符（`02.07.12.06.01.01`）。
- **[[dps-task]]**、**[[spmu-task]]**、**[[task-list]]** —— **文档事实**：parametric ORE 支持的 FlexDC 类；measurement 名要匹配代码里的任务标识（`02.07.12.06.02.01`）。
- **[[smartcalc-framework]]** —— **文档事实**：analog / digital capture 的 ORE 通过 SmartCalc 结果句柄关联；已用 SmartCalc 的 test method 无需改动（`02.07.12.06.03`）。
- **[[flow-sequence-editor]]** —— **文档事实**：插 activation test suite 的 GUI 入口（`02.07.12.04.03`）。
- **[[test-suite]]** —— **文档事实**：`<testSuite name="...">` 是可选绑定，仅 DC / analog 测试使用；activation 也以一个 test suite 的形式存在（`02.07.12.05.01`、`02.07.12.04.03`）。

## 版本

- **文档事实**：ORE 主体 **Introduced in SmarTest 7.1.3**（`02.07.12` 及 `.01`–`.06` 各页的 `Functional changes` 全部一致）。
- **文档事实**：TMU 的 parametric ORE **Introduced in SmarTest 7.2.0**；**SmarTest 7.5.1：TMU 错误码改用新的十六进制值**（`02.07.12.06.02.04`）。
- **文档未覆盖**：ORE setup file 格式、支持的类列表在各版本间的差异；未找到 ORE 的删除/废弃说明。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档集整理，未在机台上验证。

## 出处

- `02.07.12_Offline_Result_Emulation.htm` —— 总述、三种运行状态、许可、引入版本。
- `02.07.12.01_Pre-silicon_and_emulation_workflow.htm` —— ORE 与 HWRE 在预硅工作流中的位置。
- `02.07.12.02_Concept_of_offline_result_emulation.htm` —— 结果链、注入层级、不可注入项、三种模式逐字定义。
- `02.07.12.03_Test_program_requirements_for_offline_result_emulation.htm` —— setup file / activation test method / test method 改动的必需性。
- `02.07.12.04_Configuration_API_for_the_offline_result_emulation.htm` —— 配置 API 目录。
- `02.07.12.04.01_OfflineResultEmulationConfig.htm` —— 单例类的五个成员与 `load()` 不自动 enable。
- `02.07.12.04.02_Activation_and_deactivation_of_the_offline_result_emulation.htm` —— 激活/停用代码与按离线标志自动激活的示例。
- `02.07.12.04.03_Activating_offline_result_emulation_in_the_testflow.htm` —— activation test suite 必须放 testflow 开头。
- `02.07.12.05_Offline_result_emulation_setup_file.htm` —— setup file 可定义的四类数据、注入层级措辞。
- `02.07.12.05.01_Setup_file__mapping_to_SmarTest_concepts.htm` —— XML 元素到 SmarTest 概念的映射与 XML 示例。
- `02.07.12.06_Examples_on_how_to_use_offline_result_emulation.htm` —— digital / parametric / analog 示例索引。
- `02.07.12.06.01_Digital_offline_result_emulation.htm` —— pattern/pin 绑定、cycle/区间/`failAll`、site 可选、match loop 恒 pass。
- `02.07.12.06.01.01_Processing_a_setup_file_for__digital__offline_result_emulation.htm` —— x-mode 推断、X-cycle↔edge、result mode 错配后果、粒度规则。
- `02.07.12.06.02_Parametric_offline_result_emulation.htm` —— measurement 名绑定、可选 testSuite、XML 示例。
- `02.07.12.06.02.01_Offline_result_emulation_for_the_FlexDC_API.htm` —— 支持的 FlexDC 类范围。
- `02.07.12.06.02.03_Sample_code_for_FlexDC_API_usage_-_with_ORE.htm` —— `execute("name")` / `TASK_LIST.add()` 与 `getValue()` 取外部存储。
- `02.07.12.06.02.04_Offline_result_emulation_for_TMUs.htm` —— TMU 统计量、`shot`、错误码枚举与版本。
- `02.07.12.06.03_Offline_result_emulation_for_the_analog_API.htm` —— analog/capture 按 SmartCalc 句柄关联、ASCII 波形文件格式。
- `02.07.12.06.03.04_Sample_setup_file_for_digital_capture__ORE.htm` —— digital capture 示例无 `<pin>` 元素。
- `02.07.12.06.03.08_Offline_result_emulation_for_Class_RESULT_AREA_CONFIG.htm` —— `appendArea()` 对 digital capture ORE 的强制性。
