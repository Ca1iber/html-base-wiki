---
type: constraint
title: 结果查询前必须已经执行过 pattern
layer: L1
stage: results
tags: [results, query, test-point-pattern, dc-pattern, dc-scale]
related:
  - "[[results]]"
  - "[[pattern]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.115_ERRE__-__Expected_and_Received_Results_of_Events.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.111_ERCE__-__Expected_and_Received_Cycle_data_of_Events.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.280_TSST__-__TeSt_STatus.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.317_VALR__-__VALid_Range.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.133_GETN__-__GEt_Testdata_Name.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 结果查询前必须已经执行过 pattern

## 约束是什么

**文档事实**：请求结果数据之前，对应 pin 上必须先执行过 pattern：DC Scale pin 要先执行过 test point pattern，digital pin 要先执行过 DC pattern。A 是结果查询（`ERRE?`、`ERCE?`、`TSST?`、`VALR?`、`GETN?`），B 是「已经执行过的 pattern」这一状态；条件随查询命令与 pin 类型变化，见下表。

**文档事实**：`ERRE?` 的原文是 "If result data are requested, a test point pattern must have been executed for DC Scale pins, or a DC pattern for digital pins."；`ERRE?` 返回的是 "measurement values that were generated from a pattern of the previously performed test."。

## 在什么条件下成立

**形态：D2（状态前提）**——查询读取的是「已经执行过」的结果；只按顺序写查询语句不够，必须确认测试已经跑过。

**文档事实**：五条查询的 `Predependencies` 与适用范围见下表。

| 查询 | 文档写明的 Predependencies | 适用范围 / 例外 | 出处 |
|---|---|---|---|
| `ERRE?` | "If result data are requested, a test point pattern must have been executed for DC Scale pins, or a DC pattern for digital pins." | `EXP` / `ALL` 只允许 test point pattern，不允许 DC pattern；DC pattern 的结果只在 Pin Scale 9G 卡上可返回；不能返回 DC pattern 的 Pass/Fail | `02.06.02.02.115` |
| `ERCE?` | "If result data are requested, a test point pattern must have been executed for DC Scale pins." | `RCV` / `ALL` 只在 test point pattern 已执行时可请求；没有 digital pin 的 DC pattern 路径 | `02.06.02.02.111` |
| `TSST?` | "A test point pattern must have been executed for DC Scale pins." | 返回 "results of the last executed test" | `02.06.02.02.280` |
| `VALR?` | "A test point pattern must have been executed for DC scale pins, or a DC pattern for digital pins." | 返回 error map 中记录的 test point 或 DC pattern 测量数 | `02.06.02.02.317` |
| `GETN?` | "A test point pattern must have been executed for DC Scale pins. This pattern must also be the current start label." | 只统计 DC Scale pin；比其它查询多一条「必须是当前 start label」 | `02.06.02.02.133` |

**文档事实（`ERRE?` 的细节）**：

- 测量必须由 DC Scale pin 的 test point pattern、DC event，或 digital pin 的 DC pattern 内 `MEAS` 指令产生："The measurements must have been executed for DC Scale pins from a test point pattern, by a DC event or, for digital pins, by a MEAS instruction within a DC pattern"。
- 不产生结果的事件/`MEAS`（例如 `setMeasureRange`）不会报告："Events (or MEAS instructions) that do not generate a result (for example, setMeasureRange) are not reported."
- `type` 的三个值各有前提：`RCV` "Can only be requested if a test point pattern has been executed for DC Scale pins, or a DC pattern was executed for digital pins."；`EXP` "This type is only allowed for test point patterns, not for DC patterns."；`ALL` 同样 "This type is only allowed for test point patterns, not for DC patterns."。
- `resultIndex` 只数产生结果的 test point 操作（`MEAS`），从 0 开始："Only test point operations (MEAS instructions) that provide a result are counted, starting from 0."
- `gang_index` 还有一条连接状态前提："If this parameter is used, the connect_state (set with PSLR) must be hdig or norm_hdig."，且 "This only applies to test point measurements."。
- 查询是 site 相关的："With this command you can retrieve site specific information (only one site can be in focus at a time)."

**文档事实（卡型限制）**："Note that ERRE? can return the values produced by a DC pattern only on Pin Scale 9G cards."；"Observe also that ERRE? cannot return Pass/Fail results of a DC pattern (as required with measurement mode PMUM, see the MSET command)."

**文档事实（`GETN?` 的附加状态）**：除了执行过 test point pattern，pattern 还必须是当前 start label："This pattern must also be the current start label."。

**例外**：文档未覆盖。五篇都没有给出不执行 pattern 也能取结果的例外；`ERRE?` 的 `EXP` / `ALL` 对 DC pattern 的排除是文档写明的范围限制，不是例外。

**版本**：`ERRE?`、`TSST?`、`VALR?` 的 `Functional changes` 写 "Introduced before SmarTest 6.3.2"；`ERCE?`、`GETN?` 写 "Introduced in SmarTest 6.5.2"。这是各命令的引入版本，不是本约束本身按版本变化。

## 违反了会怎样

**文档事实（`ERRE?`）**：没有执行过的 pin 会被忽略，而不是报错："DC Scale pins for which no test point pattern has been executed and digital pins for which no DC pattern has been executed will be ignored." `ERCE?` 的 `pinlist` 只考虑 DC Scale pin："Only DC Scale pins are considered."；`GETN?` 的 `pinlist` 也只统计 DC Scale pin："Only DC Scale pins are taken into account."

**文档事实（`VALR?` 的返回值）**：`map_state` 为 `INVL` 时是 "Invalid - no error map details are available. (The setup has been changed, but no functional test has been performed.)"；为 `INCS` 时是 "Inconsistent - the contents of the error map are inconsistent with the current setup."；为 `CONS` 时是 "Consistent - a functional test has been performed and the contents of the error map are consistent with the current setup."

**文档未覆盖**：`ERRE?`、`ERCE?`、`TSST?`、`VALR?`、`GETN?` 五篇都没有 `Errors` 段，因此没有写明「未执行 pattern 就查询」会返回哪个错误码、或是否报错。

**推断**：文档实际写出的后果是「pin 被忽略」或 `VALR?` 返回 `INVL`/`INCS` 这类状态，而不是硬错误；除此之外是否返回空数据或其它错误，文档未覆盖。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.115_ERRE__-__Expected_and_Received_Results_of_Events.htm` — `Predependencies`、`type`、`gang_index`、pinlist 忽略规则。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.111_ERCE__-__Expected_and_Received_Cycle_data_of_Events.htm` — `Predependencies` 与 `RCV` / `ALL` 前提。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.280_TSST__-__TeSt_STatus.htm` — `Predependencies` 与 "last executed test"。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.317_VALR__-__VALid_Range.htm` — `Predependencies` 与 `map_state` 三态。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.133_GETN__-__GEt_Testdata_Name.htm` — `Predependencies` 与 start label 附加要求。

## 相关约束

- **文档事实**：结果读取的阶段背景见 [[results]]；被执行的 pattern 属于 [[pattern]] 阶段。
- **文档事实**：`ERRE?` 对 DC Scale pin 是 `EMAP?` 的对应物："For DC Scale pins, ERRE? is the counterpart to EMAP?."；本 wiki 暂无 `EMAP?` 的 L1 对象页。
- **文档事实**：`ERRE?` 的 `gang_index` 还依赖 `PSLR` 设置的 `connect_state` 为 `hdig` 或 `norm_hdig`；这是该参数自己的前置，不是「已执行 pattern」这条约束的一部分。
- **文档事实**：本 wiki 暂无与「已执行 pattern」相关的其它 constraint 页；`VALR?` 的 `INVL` / `INCS` / `CONS` 在 [[results]] 中也有记录。
