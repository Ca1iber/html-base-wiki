---
type: constraint
title: JSWF? 需要先用 JSCF 定义 jitter waveform
layer: L1
stage: timing
tags: [constraint, timing, jitter, jsdf, jscf, jswf]
related:
  - "[[jscf]]"
  - "[[jswf]]"
  - "[[timing]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.151_JSWF__-__Jitter_Set_WaveForm.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.147_JSCF__JSCF__-__Jitter_Set_ConFiguration.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.148_JSDF__JSDF__-__Jitter_Set_DeFinition.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# JSWF? 需要先用 JSCF 定义 jitter waveform

## 约束是什么

**文档事实**：约束的两个东西是 **A：`JSWF?` 按指定 clock resolution 计算 jitter waveform 的 offset sequence** 和 **B：已经用 `JSCF` 为该 pin 定义好的 jitter waveform**；条件是在 `JSWF?` 之前，`JSCF` 的 waveform 定义必须已经存在，若用的是 predefined waveform，还必须已经定义 amplitude 和 period。

## 在什么条件下成立

- **推断**：形态是 D1 顺序前置；推断依据是 `JSWF?` 的 Predependencies 把 JSCF 定义写成先行动作。
- **文档事实**：`JSWF?` 的 Predependencies 原文为 "A jitter waveform must have been defined with JSCF. In the case of a predefined waveform, amplitude and period must also have been defined."
- **文档事实**：完整链是 `JSDF`（建 jitter set 名）→ `JSCF`（设 waveform）→ `JSWF?`。`JSWF?` 的 `jitter_set_name` 参数写明该集合 `must have been defined with JSDF`；`JSCF` 的同一参数也有同样要求。
- **文档事实**：predefined waveform 由 `JSCF` 的 `WAVEFORM` 属性选择，取值为 `SINUSOIDAL`、`RECTANGLE` 或 `TRIANGLE`；`AMPLITUDE` 与 `PERIOD` 描述的是 predefined waveform 的幅度与周期，对 Smart Scale STDDIFF pin 的 user defined waveform 不适用。
- **文档事实**：`JSCF` 与 `JSWF?` 都按 site 工作；`JSCF` 配置拥有 setup focus 的 site，`JSWF?` 只返回当前 focus site 的信息。
- **文档事实**：`JSCF`、`JSDF`、`JSWF?` 均 Introduced in SmarTest 7.0.1；`JSCF` 的 `WAVEFORM` 值 `SINUS` 在 SmarTest 7.1.1 改为 `SINUSOIDAL`，`MODULATION_SETS` 属性在 7.3.0 加入。

## 违反了会怎样

- **文档未覆盖**：`JSWF?` 文档没有 Errors 段，没有写明违反 JSCF 前置时的报错或回退行为。
- **文档事实**：上游 `JSCF` 文档规定，若指定名称的 jitter set 不存在则报错（"An error is generated if no jitter set with the specified name exists."）；这是 `JSCF` 的报错，不是 `JSWF?` 的报错。
- **文档事实**：predefined waveform 的 `AMPLITUDE` 有默认值 100 ps；文档未给出 `PERIOD` 的默认值。
- **推断**：既然 `AMPLITUDE` 有默认值，前置条件里 `AMPLITUDE`/`PERIOD` 必须已定义这一要求应理解为要求显式定义，而不是因为缺少参数值；推断依据是 JSCF 的 `AMPLITUDE` 默认值说明与 JSWF 的 Predependencies 并读。
- **文档未覆盖**：predefined waveform 只定义了 waveform 而漏掉 `AMPLITUDE`/`PERIOD` 时，`JSWF?` 是报错、取默认值还是拒绝计算。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.151_JSWF__-__Jitter_Set_WaveForm.htm` — 主源：Predependencies、`jitter_set_name` 参数、setup focus 段、Functional changes。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.147_JSCF__JSCF__-__Jitter_Set_ConFiguration.htm` — `WAVEFORM`/`AMPLITUDE`/`PERIOD` 属性、Errors、Functional changes。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.148_JSDF__JSDF__-__Jitter_Set_DeFinition.htm` — jitter set 的创建与命名、Errors、Functional changes。

## 相关约束

- `jscf-requires-jsdf` — `JSCF` 自己要求 jitter set 先由 `JSDF` 定义；本页顺序链的上游（**文档事实**，见 JSCF 引言、参数表与 Errors）。
- `jscf-modulation-sets-excludes-other-properties` — `JSCF` 文档写明 `MODULATION_SETS` 排除除 `MODE` 以外的所有其他属性；使用该属性时不能同时配置 `WAVEFORM` 等属性（**文档事实**）。
- **推断**：对象页见 [[jscf]] 与 [[jswf]]；jitter injection 在流程里最近落在 [[timing]]。
