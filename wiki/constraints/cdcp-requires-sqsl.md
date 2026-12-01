---
type: constraint
title: CDCP? 查询前必须用 SQSL 激活要分析的 test
layer: L1
stage: testflow
tags: [cdcp, sqsl, start-label, test-activation, device-cycle, testflow]
related:
  - "[[sqst]]"
  - "[[testflow]]"
  - "[[test-requires-primary-sets]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.15_CDCP__-__Cycle_Device_Cycle_Parameter.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.240_SQSL__SQSL__-__SeQuencer_Start_Label.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# CDCP? 查询前必须用 SQSL 激活要分析的 test

## 约束是什么

**文档事实** 使用 CDCP?（Cycle Device Cycle Parameter）查询之前，必须先用 SQSL（SeQuencer Start Label）把要分析的 test 激活为当前 start label；否则系统不返回任何内容。即 A = CDCP? 查询，B = 由 SQSL 激活的 test / start label，条件是「使用该查询之前」。

**文档事实** 源文原句：`Make sure you activate the test you are interested in with the command SQSL, SQSL? - (SeQuencer Start Label) prior to using this query. Otherwise the system returns nothing.`

## 在什么条件下成立

- **文档事实** 只约束 CDCP? 查询；它查询的是 currently activated test 的 cycle range，返回每个 cycle 执行的 device cycle 名称与 waveform 数据参数。
- **推断** 形态属 D2（状态前提）：不是在同一次脚本里先写 SQSL 再写 CDCP? 即可，而是查询时系统必须已有激活的 start label。
- **文档事实** SQSL 只能激活已由 SQLB 定义过的现成 label；可激活的类型只有 MAIN、BRST（burst）与 MPBU（multi-port burst）三种。MAIN label 只有关联默认 port `@`（包含所有 pins）时才可用 SQSL 激活。
- **文档事实** SQSL 命令不带 site 参数时，指定 label 会成为所有 site 的 start label，不受 PSFC 设置的 setup focus 限制；SQSL? 查询则会考虑 PSFC 的 query focus。
- **文档事实** 同一 Predependencies 段还有第二条前置：primary sets 必须已由 SPRM 定义，见 [[test-requires-primary-sets]]。
- **文档事实** 空结果不只由未激活造成：若请求的 cycle range 内没有 device cycle，系统同样不返回内容（`This also happens if no device cycle is found in the requested range.`）。
- **文档事实** cycle range 的取值取决于分析模式：Start Analysis（默认）用 0 到 248 的正数，从 test 的第一个 cycle 向前计数；Stop Analysis 用 -248 到 -1 的负数，从 test 末尾的 -1 cycle 向后计数，供 Stop-on-Error 测试使用。
- **文档事实** `no_of_cycles` 的范围是 0 到 1000；`strt_disp` 用于从一个不一定落在 device cycle 边界上的起点做正确重建。
- **文档事实** CDCP? 使用 primary waveform set 或 wavetable 完成所需的翻译，并为范围内每个 cycle 生成单独答案。

## 违反了会怎样

- **文档事实** 未用 SQSL 先激活：系统 `returns nothing`，即不返回数据；源文没有把它写成一条报错。
- **文档事实** 已激活但请求范围内没有 device cycle：同样不返回任何内容。
- **文档事实** 在 sequencer 运行时发出查询：报错，且 `There is then no result data available.`（没有结果数据）。
- **文档事实** 输入无效的 cycle range：报错。
- **文档事实** 若 cycles 含不一致数据、无法重建：受影响的 cycles 不返回数据；返回数据流可能出现 gap，或报告 `UC`（Unclear）状态。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.15_CDCP__-__Cycle_Device_Cycle_Parameter.htm` — 主源：intro、Predependencies、Mode of operation、Syntax、Parameters、Application、Errors、Example。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.240_SQSL__SQSL__-__SeQuencer_Start_Label.htm` — SQSL 激活的 label 类型、默认 port 条件、site 语义与 Errors。

## 相关约束

- **文档事实** 同一 Predependencies 段的第二条前置：primary sets 必须由 SPRM 定义，见 [[test-requires-primary-sets]]。
- **文档事实** CDCP? 不能在 sequencer 正在运行时查询；sequencer 状态由 SQST 控制，见 [[sqst]]。
- **文档事实** SQSL 的激活对象必须是 SQLB 定义过的 label，且不能是任意 label 类型；这是 SQSL 自身的 Errors / 说明。
- **文档事实** CDCP? 的 Application 指向 Test Result Commands；**推断** 本页按建页计划归入 testflow 阶段，见 [[testflow]]。
