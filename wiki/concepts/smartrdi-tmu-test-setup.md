---
type: concept
title: SmartRDI TMU Test Setup（SmartRDI 时间测量单元配置）
tags: [concept, smartrdi, tmu, time-measurement, pattern, rdi]
related:
  - "[[smartrdi]]"
  - "[[testmethod]]"
  - "[[pattern]]"
  - "[[digital-capture-test]]"
  - "[[rdi-call-requires-begin-end-block]]"
  - "[[equation-based-level-setup]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21_SmartRDI__TMU_test_setup.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13_SmartRDI.htm
  - 02_System_reference/02.06_Command_Reference/02.06.13.01.01_TMU_per_Pin_overview.htm
  - 02_System_reference/02.06_Command_Reference/02.06.13.01.02_Starting_a_TMU_measurement.htm
  - 02_System_reference/02.06_Command_Reference/02.06.13.01.05_Dealing_with_very_high_data_rates.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.01_rdi.tmu__.dataRate.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.02_rdi.tmu__.disable.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.03_rdi.tmu__.enPassFail.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.04_rdi.tmu__.initDiscard.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.05_rdi.tmu__.insertVec.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.06_rdi.tmu__.interSkip.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.07_rdi.tmu__.label.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.08_rdi.tmu__.label__.copyLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.09_rdi.tmu__.measMode.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.10_rdi.tmu__.measNum.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.11_rdi.tmu__.pin.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.12_rdi.tmu__.preScaler.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.13_rdi.tmu__.samples.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.14_rdi.id__.getArm.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.15_rdi.id__.getInterSkip.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.16_rdi.id__.getMultiArm.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.17_rdi.id__.getPreScaler.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.18_rdi.id__.getPassFail.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.19_rdi.id__.getPropDelay.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.20_rdi.id__.getStamp.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.21_rdi.id__.getTmuErrorState.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.22_rdi.id__.getTmuFinished.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# SmartRDI TMU Test Setup（SmartRDI 时间测量单元配置）

> TMU 测的是「从 arming 时刻起，某个边沿跨过阈值的时间戳」，不是电压；而 SmartRDI 的
> `rdi.tmu()` 也不是「调用即测一次」，它生成的是 pattern burst。把这两点搞混，就会写出
> 没有 arming 事件、同一块内参数互相覆盖、或没等够采样时间的配置。

## 语法 / 参数

`rdi.tmu()` 是一条链式配置，按 `pin()` 分段：每出现一次 `pin()`，上一 pin 的 setup 结束、
指定 pin 的 setup 开始。主要方法及其限制：

| 方法 | 作用 | 关键限制（文档事实） |
|---|---|---|
| `rdi.tmu(id)` / `.pin(sPin)` | 选结果 ID 与 pin；`sPin` 可为 pin、pin group、port、逗号列表或 all pins。 | 「Do not specify different types of pins in the same function pin().」不同类型 pin 要分成多次 `pin()` 调用。 |
| `.measMode(mode)` | 设事件/测量模式。digital pin 用 `TA::TMU_EDGE_MODE`（`TA::RISE`、`TA::FALL`、`TA::RISE_FALL`）；DC Scale PMU 模式用 `TA::TMU_MEAS_MODE`（示例见 `TA::RISE_TIME`、`TA::PULSE_HIGH`）。 | `RISE_FALL` 要求 prescaler `> 1` 且 `< 17`，event discard 为偶数（含 0），且要求信号边沿干净。 |
| `.vth(...)` | 指定事件电压阈值。 | 不指定时取 primary level setup 的 `vth`/`voh`；两者都没有才用 `vol`。 |
| `.samples(n)` | 每次测量的样本数。 | 与 `measNum(n)` 相乘决定 `getStamp()` 返回数组长度。 |
| `.measNum(n)` | 已有 pattern 中的 arming 事件数（只用于 digital pin）。 | 必须与 pattern 里实际 arm 事件数一致；偏大影响本次执行，偏小影响后续执行。 |
| `.dataRate(rate)` / `.preScaler(n)` | 高层数据率 / 低层预分频。 | 「cannot be used together for the same pin in one rdi ... execute() block」；`dataRate()` 会自动算出 prescaler 与 interSkip。 |
| `.initDiscard(n)` / `.interSkip(n)` | 首个样本前 / 样本间丢弃的事件数。 | DC Scale pin 不支持：必须省略或设 0。 |
| `.label(s)` / `.insertVec(n)` / `.copyLabel(bool)` | 往已有 pattern 插 TMU 事件。 | 必须是 `label()` 后跟 `insertVec()`；`copyLabel()` 默认 `true`（复制 pattern 再改），`false` 表示直接改原 pattern。 |
| `.disable()` | 指定 TMU disable 事件在 burst 中的位置。 | 不调用时，disable 事件仍会被放到生成的 pattern burst 末尾。 |
| `.enPassFail()` | 允许事后读取该 pattern 的功能测试 pass/fail。 | 配合 `label()`/`insertVec()` 使用。 |
| `.execute()` | 提交本段 setup。 | 种子原文：measurement 在块内下一个 event 发生，见下文。 |

结果读取走 `rdi.id(id)`：`getStamp()`、`getArm()`、`getMultiArm()`、`getPassFail()`、
`getTmuErrorState()`、`getTmuFinished()`、`getPropDelay()`，以及回读实际配置的
`getInterSkip()`、`getPreScaler()`。

## 是什么

**TMU 是时间/边沿测量，不是 DC 电压测量。** `TMU per Pin overview` 的定义：

> The TMU measures the distance of a certain type of event from the point in time when the TMU is armed (activated). Events are defined by a slope (rising or falling) of the DUT signal to be measured, and by a voltage threshold. The event occurs whenever a slope of the selected type crosses the specified voltage threshold.

它覆盖的测量对象是：

> It provides a fast and easy way to accurately measure the period (frequency), jitter, pulse width, and rise/fall time of periodic and non-periodic output signals.

所以每次结果本质上是一串「相对 arming 的时间戳」；`getArm()` 取的就是 arming 位置相对
pattern 起点的参考时间。要算周期、脉冲宽度或传播延迟，是在这些时间戳上做运算
（`getPropDelay()` 就是自动算出 drive pin 到 receive pin 的时间差）。

**每个通道有独立 TMU，可并行、可不同配置。** 原文：

> Since every channel has its own TMU, it is possible to make TMU measurements on several pins in parallel. These parallel measurements can be different from pin to pin.

这意味着不能假设「一个全局 TMU 设置」；同一 burst 里不同 pin 完全可以量不同的东西。
但同一 pin 在同一个 `RDI_BEGIN()/RDI_END()` 块内又受参数一致性约束（见下）。

**arming 由 pattern 驱动，SmartRDI 生成的就是 pattern。** 原文说：

> The activation (arming) of the TMU is controlled from the pattern by special waveforms

arming waveform 在 wavetable 里以 `ARM` 动作表示，延迟由 active timing set 的 receive edge
（如 `r7`）决定。关键限制（`Starting a TMU measurement`）：每个 pin 的 wavetable 只能有一个
执行 arming 的 waveform，且该 waveform 不能在一次执行中 arm 多次；arming 只能用 r1–r7，
并且该 wavetable 不能含 window compare 或用于 protocol engine。PRBS/SmartLoop 测试则改用
sequencer 指令 `TMUA` 来 arm。

**`execute()` 的语义是「开始测量」，不是「测量完成」。** 种子原文：

> The execute() here means the start of the TMU measurement. The TMU measurement takes place in the next event within this RDI_BEGIN/END() block.

因此 `execute()` 之后必须留出足够的等待/事件，否则采样抓不全。种子明确要求：

> After the TMU execution, you must set a wait time long enough for the TMU to capture all samples.

默认 sequencer timeout 是 900 s；长序列要用 `SQTO` 调整。`disable()` 的例子把生成顺序
展开为「TMU arm → threshold/measurement mode/samples → wait → TMU disable → wait」，
说明这些配置最终是一串 pattern 事件，而不是立即返回的测量函数。

**两种组织方式：独立测量 vs 插入已有 pattern。**

1. **独立 TMU 测量**：不写 `label()`，`rdi.tmu(...)` 自建 burst（burst pattern 名为
   `_rdi_burst_` + test suite 名 + 块号）。
2. **插入已有 pattern**：`label("func1")` 指定目标，`insertVec(n)` 在第 n 行插 TMU 事件。
   `insertVec()` 的原文是「Creates TMU events in specified pattern.」，而 `label()` 与
   `insertVec()` 的先后顺序是被强制要求的：

   > The correct sequence of rdi.tmu().label() and .insertVec() must be strictly followed within the rdi ... execute() block if you want to insert TMU events into an already existing pattern.

   `copyLabel(true)`（默认）会复制原 pattern 再编辑，`false` 直接改原 pattern；文档给出
   的理由之一是省 vector memory。

3. **复用 pattern 里已有的 arming 事件**：如果目标 pattern 本来就有 arm 事件，不必
   `insertVec()`，用 `measNum(n)` 告诉 API 有多少个 arming 事件即可。文档举例：

   > If you set this function's value to 5 and the sample()'s value to 4, getStamp() will return an array which contains 20 results with time stamps.

**信号预处理链：prescaler 与 event discarding。** TMU 的采样率决定两个可测事件之间的
最小距离：

> The operation of the TMU is determined by its sample rate. This is the minimum distance that must exist between two samples, that is, measured events.

当事件太密时，先降频再丢事件：

> The prescaler reduces the frequency of the DUT signal by a user definable factor. The event discarding block can suppress a certain number of event occurrences, also user definable, between two samples, and also before the first sample.

对应到 SmartRDI：`initDiscard()` 是「首个样本前丢弃」，`interSkip()` 是「样本间丢弃」。
`dataRate()` 是高层入口，会反算出 prescaler 与 interSkip——`getPreScaler()` / `getInterSkip()`
返回的正是「设置值，或由 dataRate() 计算出的值」。因此**同一 pin 同一 execute 块里
`dataRate()` 与 `preScaler()` 不能并用**，否则等于给同一参数两套来源。

极高数据率还有一个物理下限（`Dealing with very high data rates`）：event discarding 要求
prescaler 选中的两事件间距大于 5.5 ns（PS SL / PS1600 ME 上要大于 6.75 ns 才能保证不出问题）。
不够时先加大 prescaler；prescaler 已到上限（RISE/FALL 为 17，其他为 16）就只能降低 data rate。
`TSVD?` 可检查 primary timing 与 primary TMU set 是否会触发该问题。

**事件阈值来自 level setup，改阈值会连带改功能测试电平。** 原文：

> By default, the TMU looks up the primary level setup to determine the event threshold. If one of the vth or voh resources is specified there, this voltage will be the threshold for the pins on which the TMU is run; the vol resource will only be used if none of the other two resources is present.

如果对 receive pin 另设 `vth` 并同时并行跑功能测试，功能测试也会用被改过的电平；系统在
测量后恢复原电平。这是「TMU setup 与 level setup 共享资源」的直接后果，见
[[equation-based-level-setup]]。

**核心易错点：同一 RDI 块内的参数一致性按 pin 类型分两套规则。** digital pin 最严：

> For a digital pin, all the parameters must be the same within one RDI_BEGIN() ... RDI_END() block.

DC Scale pin 则是「部分参数可不同、部分参数必须同」：

> For supported DC Scale pins, the initDiscard(), interSkip(), preScaler(), and dataRate() settings must be the same within one RDI_BEGIN() ... RDI_END() block.

并且 DC Scale 根本不支持 event discard：

> This functionality is not supported for DC Scale pins. The function must therefore be omitted or the programmed value must be set to 0.

**推断**：在同一个 `RDI_BEGIN()/RDI_END()` 里对同一 digital pin 用两个不同参数的
`execute()`，不会得到两套独立测量；后出现的配置与块内约束冲突。文档没有列出这种写法的
报错或具体行为，所以这里只把它当「不要这样写」处理。

**measMode 的文档不一致**：`measMode()` 与 `samples()` 页开头都写「only for Smart Scale
digital pins」「only in the pattern-based mode」，但同页语法又给出 DC Scale PMU 模式的
`dcScale_measMode`，示例也对 `PVI8_PMU_1` 用 `TA::RISE_TIME` / `TA::PULSE_HIGH`。
按示例，DC Scale 实际也被覆盖；以目标版本/机台为准。DC Scale 的完整 mode 选项表文档未列全。

**PS1600 绝对时间测量的 arming 现象（seed 的专门警告）**：用 PS1600 TMU 做 ABSOLUTE
timing 测量时，arming 开始后输入信号必须保持同一电平：

> When the arming of the TMU starts to be executed on pattern, the input signal through the TMU channel must always have the same level.

否则可能出现 arming 工作不正常、测量值漂移或其他未定义行为。文档给的办法是在 pattern
末尾加一个 vector 让输入回到初始状态，保证下次 arming 时电平一致。**相对时间测量不受
此现象影响。**

**结果读取的单位与范围。** `getStamp(pin)` 上传并返回 `ARRAY_D` 时间戳；`getArm(pin)`
返回从 pattern 起点到 arming 位置的时间；`getMultiArm(pin)` 返回同一 ID 的多次 arming
时间，但「Multiple arming events are supported only by digital pins. Only one arming event
per pattern or pattern burst can be defined for the supported DC Scale pins.」；
`getTmuFinished()` 是 burst 级检查（未完成返回 FALSE，全部站点完成返回 TRUE）；
`getTmuErrorState(pin)` 返回错误状态，含义需查 `TMU_RESULTS.getPinErrorState()`。

## 典型用法

**独立测量**（种子示例，无 `label()`）：

```
RDI_BEGIN();

rdi.tmu("1").pin("PVI8_1")
.vth(3.0 V, 5.0 V)
.samples(4)
.measMode(TA::PULSE_HIGH)
.execute();

rdi.wait(1 ms);

RDI_END();
```

**插入已有 pattern**（种子示例；在 `func1` pattern 的副本里插事件）：

```
RDI_BEGIN();

rdi.tmu("id").label("func1").pin("DATA1")
.insertVec(200)
.vth(1.5 V)
.samples(2)
.measMode(TA::RISE_FALL)
.execute();

RDI_END();
```

**复用已有 arming 事件**：目标 pattern 已含 arm 事件时，以 `measNum(5)` + `samples(4)` 代替
`insertVec()`，结果数组为 20 个时间戳（`measNum()` 示例）。读结果时用 `rdi.id("id").getStamp("pin")`。

**配置顺序要点（文档事实）**：`pin()` 之前先定好 ID；`pin()` 之后紧跟该 pin 的
`measMode()`/`vth()`/`samples()`/丢弃参数；要插事件时 `label()` 必须先于 `insertVec()`；
`dataRate()` 与 `preScaler()` 二选一；DC Scale pin 不要写非 0 的 `initDiscard()`/`interSkip()`。

## 和谁有关

- **[[smartrdi]]** —— SmartRDI 总览与逐字语法；支持硬件为数字卡 PS1600/PS5000、DC Scale
  DPS128/UHC4T/XPS256，以及后续加入的 AVI64（2.4.2）、FVI16（7.5.0）。
- **[[testmethod]]** —— `rdi.tmu()` 的配置写在 test method 的 `RDI_BEGIN()/RDI_END()` 块里，
  burst pattern 在 `RDI_END()` 时执行。
- **[[pattern]]** —— TMU arming 来自 pattern 的 wavetable `ARM` waveform；`insertVec()` 把
  事件插进已有 pattern，`measNum()` 则面对已存在的 arm 事件。
- **[[digital-capture-test]]** —— 另一个按 pin 采集的 SmartRDI 类，同样依赖 RDI 块与 pattern，
  容易与 TMU 的「按 pin 取数据」混淆。
- **[[rdi-call-requires-begin-end-block]]** —— `rdi.tmu().label().copyLabel()` 也必须位于
  `RDI_BEGIN()/RDI_END()` 内。
- **[[equation-based-level-setup]]** —— 未显式给 `vth` 时，事件阈值取自 primary level
  setup 的 `vth`/`voh`；并行功能测试会被自定义阈值连带影响。
- `TMU per Pin overview`、`Starting a TMU measurement`、`Dealing with very high data rates`
  —— 本页原理引文的三篇底层文档，wiki 内暂无独立页。

## 版本

- **TMU per Pin**：SmarTest 7.1.0 引入；`TMUA`（PRBS/SmartLoop arm）为 7.1.3；极高数据率的
  脉冲宽度有效范围在 7.3.4 对 PS SL / 1600 ME 改为 5.5–6.75 ns。
- **SmartRDI TMU class**：SmartRDI 2.3.0 引入。
- **函数引入版本**：`disable()` 2.3.1；`enPassFail()` 2.4.0；`measNum()` 2.4.3；
  `copyLabel()` 2.4.4；`getTmuFinished()` 7.5.3；`getTmuErrorState()` 7.6.0；
  `getPropDelay()` 7.10.3。`getPassFail()` 标为 2.1.0（早于 TMU class 本身）。
- **硬件加入**：2.4.2 加 DC Scale AVI64 与 `compHyst()`/`compMode()`/`ith()`；7.5.0 加
  DC Scale FVI16；7.5.1 加 `holdOffTime()`。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.07.13.21_SmartRDI__TMU_test_setup.htm` —— 种子：TMU class 定义、独立/插入两种示例、
  `execute()` 语义、PS1600 绝对测量警告、等待时间、默认 900 s timeout、版本表。
- `02.07.13_SmartRDI.htm` —— SmartRDI 总览、`_rdi_burst_` 命名、RDI 块与单/生产模式、支持硬件。
- `02.06.13.01.01_TMU_per_Pin_overview.htm` —— TMU 测量定义、事件/阈值、采样率、prescaler 与
  event discarding、并行测量、阈值取自 primary level、周期/脉宽示例。
- `02.06.13.01.02_Starting_a_TMU_measurement.htm` —— arming waveform、`ARM`/`r1`–`r7` 限制、
  `TMUA` 用于 PRBS/SmartLoop。
- `02.06.13.01.05_Dealing_with_very_high_data_rates.htm` —— 5.5/6.75 ns 下限、加 prescaler 或降
  data rate、`TSVD?` 检查。
- `02.07.13.21.01_rdi.tmu__.dataRate.htm` —— dataRate 参数与 preScaler 互斥、DC Scale 参数同块一致性。
- `02.07.13.21.02_rdi.tmu__.disable.htm` —— disable 事件位置、缺省放 burst 末尾、事件序列。
- `02.07.13.21.03_rdi.tmu__.enPassFail.htm` —— 功能测试结果使能与 `getPassFail()` 配合。
- `02.07.13.21.04_rdi.tmu__.initDiscard.htm` —— 首样本前丢弃、DC Scale 不支持。
- `02.07.13.21.05_rdi.tmu__.insertVec.htm` —— 插入事件、`label()` 与 `insertVec()` 顺序。
- `02.07.13.21.06_rdi.tmu__.interSkip.htm` —— 样本间丢弃、与 dataRate 的关系、DC Scale 不支持。
- `02.07.13.21.07_rdi.tmu__.label.htm` —— 目标 pattern label。
- `02.07.13.21.08_rdi.tmu__.label__.copyLabel.htm` —— 复制/直接编辑 pattern、省 vector memory、块内约束。
- `02.07.13.21.09_rdi.tmu__.measMode.htm` —— digital/DC Scale 两套 mode、`RISE_FALL` 的 prescaler 与偶数丢弃。
- `02.07.13.21.10_rdi.tmu__.measNum.htm` —— 已有 arming 事件数、结果数 = measNum × samples。
- `02.07.13.21.11_rdi.tmu__.pin.htm` —— 按 pin 分段、不同 pin 类型不可混在同一 `pin()`。
- `02.07.13.21.12_rdi.tmu__.preScaler.htm` —— prescaler 参数与 dataRate 互斥。
- `02.07.13.21.13_rdi.tmu__.samples.htm` —— 每测量样本数。
- `02.07.13.21.14_rdi.id__.getArm.htm` —— arming 时间作为时间戳参考点。
- `02.07.13.21.15_rdi.id__.getInterSkip.htm` —— 回读设置值或 dataRate 计算值。
- `02.07.13.21.16_rdi.id__.getMultiArm.htm` —— 多次 arming，仅 digital pin 支持。
- `02.07.13.21.17_rdi.id__.getPreScaler.htm` —— 回读设置值或 dataRate 计算值。
- `02.07.13.21.18_rdi.id__.getPassFail.htm` —— 1=pass、0=fail。
- `02.07.13.21.19_rdi.id__.getPropDelay.htm` —— drive→receive 传播延迟自动计算。
- `02.07.13.21.20_rdi.id__.getStamp.htm` —— 上传时间戳到 `ARRAY_D`。
- `02.07.13.21.21_rdi.id__.getTmuErrorState.htm` —— 按 pin 取错误状态、支持按 site。
- `02.07.13.21.22_rdi.id__.getTmuFinished.htm` —— burst 级完成检查。
