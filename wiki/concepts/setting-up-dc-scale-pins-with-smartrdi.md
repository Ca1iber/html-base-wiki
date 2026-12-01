---
type: concept
title: Setting up DC Scale Pins with SmartRDI（SmartRDI 下 DC Scale 引脚的配置模型）
tags: [concept, smartrdi, dc-scale, pin, operating-mode, code-based, pattern-based]
related:
  - "[[smartrdi]]"
  - "[[dps-pins-editor]]"
  - "[[connect]]"
  - "[[disconnect]]"
  - "[[xps256-programming-dps-operating-mode]]"
  - "[[xps256-pmu-operating-mode]]"
  - "[[equation-based-level-setup]]"
  - "[[ganging]]"
  - "[[rdi-call-requires-begin-end-block]]"
  - "[[level]]"
  - "[[testmethod]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02_Setting_up_DC_Scale_pins_with_SmartRDI.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12_SmartRDI__DC_test_setup.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.01_DC_test_with_digital_channels.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.30_pin.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.16_iForce.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.41_vForce.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.18_iMeas.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.43_vMeas.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.17_iForceRange.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.42_vForceRange.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.35_restoreRange.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.01_average.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.29_measWait.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.32_preCharge.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.01.03.03_connect.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.01.03.04_disconnect.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.08.01.02_execute.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.05.04_DPS_operating_mode_of_DC_Scale_cards.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.05.05_PMU_operating_mode_of_DC_Scale_cards.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.03_DPS_Pins_editor.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Setting up DC Scale Pins with SmartRDI（SmartRDI 下 DC Scale 引脚的配置模型）

> 把 DC Scale pin 当成一个「链式写什么就先做什么」的普通仪器，是最常见的错法。
> 它的行为由三层正交选择决定：pin 在编辑器里被配成哪种 operating mode、
> 代码跑在 code-based 还是 pattern-based 模式、以及一条命令内参数按什么固定顺序施加。

## 语法 / 参数

一条 DC Scale 配置命令的形态是 `rdi.dc()` 上的方法链，`pin()` 切分不同引脚，`execute()` 收尾：

```
rdi.dc().pin("DCS_PIN").vForce(1.3 V).clamp(-195 mA).iMeasRange(200 mA).average(8).iMeas().measWait(0.5*1 ms).execute();
```

**文档事实**：`pin()` 之后函数的书写顺序可以任意，SmartRDI 内部始终按固定顺序施加：

> These functions can be arranged in an arbitrary order after pin(), but SmartRDI always follows its own order of setting parameters as follows:

| 顺序 | Parameter setup category | Corresponding functions |
|---|---|---|
| 1 | force mode | `mode()` |
| 2 | force range | `iForceRange()`、`vForceRange()` |
| 3 | force / clamp | `vClamp()`、`iClamp()`、`vForce()`、`iForce()` |
| 4 | meas range | `vMeasRange()`、`iMeasRange()` |
| 5 | meas wait | `measWait()` |
| 6 | meas | `meas_waveform()`、`measure/compare()` |
| 7 | restore range | `restoreRange()` |

`mode()` 只在这张表里被列出，文档没有给它单独的语法页（**文档未覆盖**其签名与取值）。

`pin()` 的语法为 `pin(const string& sPin);`，`sPin` 可以是 pin、pin group、作为 pin group 的 port 名、逗号分隔的多个 pin/group，或 all pins（`02.07.13.12.02.30`）。

## 是什么

### 第一层：operating mode 在编辑器里定，不在代码里定

同一张 DC Scale 卡有两种 operating mode，区别是 pin 被当作什么资源：

> For DPS mode specify the pin type as DPS+. In DPS mode you can use the DC Scale cards like a DPS-slot DPS, to supply devices with power during the execution of a test flow.

> For PMU operating mode specify the pin type as SIG. In PMU operating mode you can use DC Scale cards like a standard PMU to temporarily supply power in a single testsuite or for a group of testsuites.

**文档事实**：模式是在 **DPS Pins editor**（DPS 模式）或对应引脚编辑器（SIG 模式）里配的，代码侧只是按配置行事。这个选择直接改变「连接」的语义：

> Function connect() is to be used only for DC Scale pins that are configured for the DPS operating mode in the DPS Pins editor.

> There is no connect() function for DC Scale signal pins in the PMU (SIG) operating mode. Use iForce() or vForce() to connect a pin.

**错在哪**：对着 SIG 模式的 pin 写 `connect()` 不会得到预期的连接；反过来，PMU 模式下即使调用标准 connect/disconnect 序列也不起作用——

> In PMU operating mode, signal pins of a DC Scale card will not be connected during connect and not disconnected during disconnect.

`disconnect()` 则是两种模式都管：它打开 Force/Sense relay，且只能在 code-based 模式用。

### 第二层：code-based 与 pattern-based 是两套执行模型

种子页开宗明义：

> SmartRDI supports both static and dynamic DC tests with DC Scale cards. Both the PMU (SIG) operating mode and the DPS operating mode are supported.

两种模式的产物不同：

> In the static code-based mode, the level setting is changed.

> In the dynamic pattern-based mode, test points will be created in the pattern.

`execute()` 的语义随之不同（`02.07.13.08.01.02`）：

> In the code-based mode, the setups will be executed immediately. In the pattern-based mode, it will create the label for the specified setups. The burst pattern and the analog set will be generated and the burst pattern will be executed when RDI_END() is executed.

最关键的一条限制是 **pattern-based 模式不切 relay**：

> Relays cannot be switched in the pattern-based mode. So make sure the relay connection is programmed in the code-based mode and is correct before the burst execution of the pattern-based mode.

**错在哪**：把 `connect()` / `disconnect()` 放进 `RDI_BEGIN()` / `RDI_END()` 里，期待每个 test point 前后切继电器——文档明确说 pattern-based 模式不改 relay，连接必须事先在 code-based 侧建好。两部分可用函数也不同：`relay()`、`preCharge()`、`ungang()`、`connect()`、`disconnect()` 只列在 code-based 侧；`preCharge()` 文档还限定为「DC Scale pins in the PMU operating mode and used only in the code-based mode」。

### 第三层：固定参数顺序 + 每条 `.execute()` 重置默认值

参数顺序表（见上节）意味着：把 `.clamp()` 写在 `.iForce()` 之前、把 `.measWait()` 写在 `.iMeas()` 之后，效果不变——**语义只取决于命令里出现了哪些函数**。这是**文档事实**；至于「为什么这样设计」，文档未说明（**推断**：这样允许用户按可读顺序组织链式调用，同时保证硬件下发序列唯一）。

真正容易踩的是 **code-based 的默认值作用域**：

> Code-based commands can contain default settings if the related parameters have not been specified. The default settings are applied in each separate command (.execute()).

`02.07.13.12` 给出的 DPS128 例子：`vForce(1 V).iForceRange(150 mA)` 得到 `range=200mA, iClamp=150mA, min/max=150mA`；先 `disconnect()`，再只写 `vForce(1 V)`，则变成 `range=1000mA, iClamp=500mA, min/max=500mA`。**同一行里没写的参数不会沿用上一条命令的值**。文档给的建议是：

> If you are not to use default values for parameters used for connecting pins, specify all the relevant parameters in code-based commands.

> Use code-based commands only for connection or disconnection of pins and put all other commands inside an RDI_BEGIN/RDI_END block.

### 连接与首次测量：PMU (SIG) 的特有陷阱

SIG 模式的 pin 靠 `iForce()` / `vForce()` 连接（`iForce()`：「For the pin in the signal mode, the function in code‑based mode also closes the relay to output the current.」）。连接后 pin 保持连接到 `disconnect()` 为止，但**第一次 code-based 测量必须与那次连接用不同的 RDI 命令行**：

> The first code-based measurement must be separated from the initial iForce() or vForce() that connects the pin or the pin will be disconnected immediately after the measurement: The initial force function and the code-based measurement must be placed in separate RDI command lines, each terminated with function execute().

> Code-based measurements and the force functions can be combined in one RDI command line if the pin is already connected.

**错在哪**：`vForce(...).iMeas().execute()` 作为连接后的第一条命令，测量完 pin 就会被断开，后续步骤看到的是未连接的 pin。

### 量程、钳位与 XPS256 的顺序约束

量程不指定时由 RDI 自动选：

> If the range is not specified, RDI will choose the minimum range that fits the specified current. To avoid the unnecessary changing of the current rage, you can specify the range explicitly with iForceRange().

对 **XPS256**，量程可以在不 disconnect 的情况下改；但在 pattern-based 模式里，同一个 RDI 命令内的「设量程」和「设值」会生成两个 pattern，且**总是先设量程、后设值**，与书写顺序无关。文档因此要求升高量程时先单独发设量程命令、降低量程时先单独发设值命令，两步放在不同 RDI 命令里，避免 range overflow warning。对 **其他 DC Scale 卡**，量程函数只能 code-based，且必须 disconnect 后才能改量程。

### pin() 的边界语义

> Specifies the pins for the following DC actions. It indicates the ending of the setups for the previous pin and the start of the setups for the specified pin.

同一条命令里可以多次 `pin()`，但**同一次 `pin()` 不能混不同类型**：

> Do not specify different types of pins in the same function pin(). To set up different types of pins in the same line of code, specify different types of pins in separate functions of pin() with the same execute().

`02.07.13.12` 补充了并行/串行规则：同一命令中两个 pin 同类型则并行动作，不同类型（如 DC Scale pin 与 digital channel）则按串行顺序。

## 典型用法

**PMU (SIG) operating mode**（逐字取自种子页）——注意连接/断开在 RDI 块外，且首次测量与连接分开：

```
rdi.dc().pin("DCS_SIG").vForce(2 V).vForceRange(25 V).iForceRange(100 uA).execute();

RDI_BEGIN();

rdi.dc().pin("DCS_SIG").iMeasRange(100 uA).execute();
rdi.dc().pin("DCS_SIG").vForce(10 V).execute();
rdi.dc().pin("DCS_SIG").iMeas().execute();
rdi.dc().pin("DCS_SIG").vForce(8 V).execute();
rdi.dc().pin("DCS_SIG").iMeas().execute();

RDI_END();

rdi.dc().pin("DCS_SIG").disconnect().execute();
```

**DPS operating mode**——用 `connect()` 建连接：

```
rdi.dc().pin("DCS_DPS").connect().execute();

RDI_BEGIN();

rdi.dc().pin("DCS_DPS").vForce(10 V).execute();
rdi.dc().pin("DCS_DPS").iMeas().execute();
rdi.dc().pin("DCS_DPS").vForce(8 V).execute();
rdi.dc().pin("DCS_DPS").iMeas().execute();

RDI_END();

rdi.dc().pin("DCS_DPS").disconnect().execute();
```

值也可以来自 level setup 的 spec 变量（`vForce("VDD",TA::LEVEL_SPEC)`、`iForce("I",TA::LEVEL_SPEC)`），与 [[equation-based-level-setup]] 对接；这是文档写明的函数重载，不是本页的推断。

## 和谁有关

- **[[smartrdi]]** —— SmartRDI 的 `rdi.dc()` / `RDI_BEGIN` / `RDI_END` / `execute()` 总体模型。
- **[[dps-pins-editor]]** —— DPS operating mode 在这里配置；SIG 模式对应另的引脚编辑器。
- **[[connect]] / [[disconnect]]** —— `connect()` 仅 DPS 模式；`disconnect()` 两种模式都开 Force/Sense relay。成组 pin 的 `disconnect(min, max)` 见 [[ganging]]。
- **[[xps256-programming-dps-operating-mode]] / [[xps256-pmu-operating-mode]]** —— 同一张卡在两种模式下的 level-setup 编程面；本页讲的是 SmartRDI 侧。
- **[[equation-based-level-setup]]** —— `vForce` / `iForce` / 量程函数可接收 `TA::LEVEL_SPEC` spec 变量。
- **[[rdi-call-requires-begin-end-block]]** —— 哪些调用必须放进 RDI 块。
- **[[level]] / [[testmethod]]** —— 所属阶段；`preCharge()` 等属于 PMU 模式 code-based 的流程细节。
- **`pin()` / `average()` / `measWait()` / `restoreRange()`** —— 本页未逐一展开的函数，文档各自有页；`restoreRange()` 只用于 pattern-based，恢复 `RDI_BEGIN` 块里最初设定的电流测量量程。

## 版本

- 种子页 `Functional changes`：**Introduced in SmartRDI 2.1.0**。
- 2.2.0 新增 `preCharge()`；2.4.2 新增 `iFilter()` / `vFilter()` / `iSlewRate()` / `vSlewRate()`，以及 `mode()` / `refPin()` / `measFilter()` / `vClamp()`；7.5.0 新增 `forceSenseLink()` / `vCompliance()` / `forceDropMax()` / `returnDropMax()` 与 `vMeasBattery()` / `vMeasForceDrop()` / `vMeasReturnDrop()`；7.5.1 新增 `dcPowerBudget()` / `pulseEnergyBudget()`。
- **SmartRDI 7.5.2**：AVI64 与 FVI16 的测量 settling time 由 1 us 变为 `maximum (1 us, 8 cycles)`；`vForce`/`iForce` 间切换的 force mode change 由 0 us 变为 10 us。
- 量程函数 `iForceRange()` / `vForceRange()` 的 `SmarTest 7.10.1: XPS256 added`；PMU operating mode 的 SmarTest 启动行为在 **7.2.3** 改变（`02.05.05.05`）。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.07.13.12.02_Setting_up_DC_Scale_pins_with_SmartRDI.htm` —— 种子页：两种执行模式、参数顺序表、connect 的模式限制、首次测量分离、7.5.2 时序。
- `02.07.13.12_SmartRDI__DC_test_setup.htm` —— code-based 默认值按 `.execute()` 重置、其示例与建议、同/异类型 pin 的并行/串行规则。
- `02.07.13.12.01_DC_test_with_digital_channels.htm` —— `pin(..., TA::PPMU/BADC/SPMU)` 区分仪器类型（与 DC Scale operating mode 不是同一维度）。
- `02.07.13.12.02.30_pin.htm` —— `pin()` 的边界语义与 sPin 取值。
- `02.07.13.12.02.16_iForce.htm` —— SIG 模式连接、量程自动选择。
- `02.07.13.12.02.41_vForce.htm` —— code-based 下 PMU (SIG) 的连接作用。
- `02.07.13.12.02.18_iMeas.htm` / `02.07.13.12.02.43_vMeas.htm` —— 两种模式都支持测量。
- `02.07.13.12.02.17_iForceRange.htm` / `02.07.13.12.02.42_vForceRange.htm` —— XPS256 与其他卡的量程改变约束、pattern-based 先量程后值。
- `02.07.13.12.02.35_restoreRange.htm` —— pattern-based 恢复最初电流测量量程。
- `02.07.13.12.02.01_average.htm` —— 采样数默认 1；非 XPS256 的 DC Scale 通道要求 2 的幂。
- `02.07.13.12.02.29_measWait.htm` —— 测量等待，须与测量函数配合。
- `02.07.13.12.02.32_preCharge.htm` —— 仅 PMU 模式、仅 code-based。
- `02.07.13.12.01.03.03_connect.htm` / `02.07.13.12.01.03.04_disconnect.htm` —— connect 仅 DPS；disconnect 两模式通用。
- `02.07.13.08.01.02_execute.htm` —— 两种模式下 `execute()` 的语义。
- `02.05.05.04_DPS_operating_mode_of_DC_Scale_cards.htm` —— DPS+ pin 类型与用途。
- `02.05.05.05_PMU_operating_mode_of_DC_Scale_cards.htm` —— SIG pin 类型、不参与标准 connect/disconnect。
- `02.08.04.18.03.01.03_DPS_Pins_editor.htm` —— DPS 模式 pin 的编辑器入口。
