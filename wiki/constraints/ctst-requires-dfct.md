---
type: constraint
title: CTST? 执行 continuity test 前必须先用 DFCT 定义
layer: L1
stage: testmethod
tags: [ctst, dfct, continuity-test, pinlist, sequencer-state]
related:
  - "[[sqst]]"
  - "[[testmethod]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.34_CTST__-__Continuity_TeST.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.58_DFCT_-__DeFine_Continuity_Test.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.241_SQST__SQST__-__SeQuencer_STate.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# CTST? 执行 continuity test 前必须先用 DFCT 定义

## 约束是什么

**文档事实** 执行 CTST?（Continuity TeST）之前，continuity test 必须已经用 DFCT（DeFine Continuity Test）定义；CTST? 的 pinlist 也必须只包含 DFCT 已定义过的 pins。即 A = CTST? 查询，B = DFCT 定义好的 continuity test 与 pinlist，条件是「执行 CTST? 之前」。

**文档事实** 源文原句：`The continuity test must have already been defined with the DFCT command.` 以及参数表：`Must contain the names of pins previously defined by the DFCT command.`

## 在什么条件下成立

- **文档事实** CTST? 用 active load（programmable load）产生 force current、用 comparator 产生结果；DFCT 负责设置 force current、commutation voltage、pass 电压范围、polarity 与 pinlist。
- **文档事实** DFCT 的 Postdependencies 明确：用 DFCT 定义参数之后，用 CTST? 执行 continuity test。
- **推断** 主规则是 D1（DFCT 先于 CTST?）；同页的 sequencer OFF 是另一条 D2 状态前提，二者须分开看。
- **文档事实** CTST? 的返回结果形态由 DFCT 选择的 mode 决定：SPOL（single polarity）按指定极性执行；BPOL（both polarities）先做一次，只有第一次通过才用相反极性重做，两次都通过才返回 pass。
- **文档事实** CTST? 一次只能有一个 site 处于 focus，firmware 查询只报告当前 focus site 的 setup 与 results。
- **文档事实** 附加状态前提（与 DFCT 无关，但同写在 CTST? 的 Errors 段）：启动测试时 sequencer state 必须是 OFF；状态由 SQST 控制，见 [[sqst]]。
- **文档事实** 适用范围限制：CTST? 不支持处于 HV mode 的 pins；DFCT 文档也写了同样的限制。
- **文档事实** DFCT 的 pinlist 可以包含配置为 O、I、IO 或 DC pin 类型的 pins；`@` 可用于指定所有相关 pins。
- **文档事实** 版本：CTST? 与 DFCT 均在 SmarTest 6.3.2 之前引入，之后没有其他 Functional changes 记录。

## 违反了会怎样

- **文档未覆盖** 未先用 DFCT 定义 continuity test 就发出 CTST? 时，源文只写 `must have already been defined`，Errors 段没有列出这一项，也没有给出报错文本。**推断** 此时无法得到有效的连续性测试结果。
- **文档未覆盖** pinlist 含非 DFCT 定义的 pin 时，源文只写 `Must contain ... previously defined`，未写具体报错。
- **文档事实** 启动测试时 sequencer state 不是 OFF：报错。
- **文档事实** 测试执行过程中发生 timeout：报错。
- **文档事实** CTST? 不支持处于 HV mode 的 pins；源文未给报错文本。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.34_CTST__-__Continuity_TeST.htm` — 主源：intro、Predependencies、Mode of operation、Parameters、Application、Errors、Example。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.58_DFCT_-__DeFine_Continuity_Test.htm` — DFCT 的参数、Postdependencies、pin 类型与 HV mode 限制。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.241_SQST__SQST__-__SeQuencer_STate.htm` — 确认 sequencer 状态由 SQST 控制，OFF 的含义见该页。

## 相关约束

- **文档事实** 启动 CTST? 时 sequencer 必须为 OFF；这是同一 Errors 段列出的状态前提，控制命令为 SQST，见 [[sqst]]。
- **文档事实** DFCT 与 CTST? 是 setup / execute 的配对关系（DFCT Postdependencies 指向 CTST?）。
- **文档事实** CTST? 的 Results 与 Testflow Editor / result tools 的 site focus 显示相关；**推断** 本页按建页计划归入 [[testmethod]] 阶段。
