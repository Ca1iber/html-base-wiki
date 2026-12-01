---
type: constraint
title: BSVE 需要先用 BSVR 赋值（spec value set）
layer: L1
stage: level
tags: [constraint, level, timing, spec-value-set, dsvs, bsvr, bsve]
related:
  - "[[level]]"
  - "[[timing]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.11_BSVE_-__Bulk_Set_Value_Evaluation.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.12_BSVR__BSVR___Bulk_Set_Value_at_Runtime.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.92_DSVS__DSVS__-__Define_Spec_Value_Set.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# BSVE 需要先用 BSVR 赋值（spec value set）

## 约束是什么

**文档事实**：约束的两个东西是 **A：`BSVE` 用 spec value set 的值重算方程系统** 和 **B：已经由 `BSVR` 写入、挂在 `DSVS` 所定义集合上的赋值**；条件是在 `BSVE` 执行之前，集合必须已由 `DSVS` 定义，且要改的值必须已由 `BSVR` 赋好。

## 在什么条件下成立

- **推断**：形态是 D1 顺序前置，链为 `DSVS` → `BSVR` → `BSVE`；推断依据是 `DSVS` 的 Postdependencies 所写的先后。
- **文档事实**：`DSVS` 的 Postdependencies 写明先 "Define its value assignments with the BSVR command."，再 "Trigger recalculation of the equation system with the BSVE command."。
- **文档事实**：适用于 timing 或 level specification 的 spec value set；`DSVS` 的 `spec_type` 取 `TIM`（timing specification）或 `LEV`（level specification），`BSVR` 改的是该 specification 的 spec (base) variable。
- **文档事实**：`BSVR` 一次给一个 spec variable 赋值，可以连续执行多次；`BSVE` 在所有赋值完成后统一重算一次，这正是 spec value set 的用途。
- **文档事实**：`BSVR` 作用于拥有 setup focus 的 site。
- **建议**：多 site 下先确认 setup focus，再执行 `BSVR` 赋值。
- **文档事实**：`DSVS`、`BSVR`、`BSVE` 均 Introduced in SmarTest 6.5.3，文档未给出本条约束的版本例外。
- **文档未覆盖**：集合已由 `DSVS` 定义、但一次 `BSVR` 都未执行时，`BSVE` 是否接受空赋值集合。

## 违反了会怎样

- **文档事实**：`BSVE` 的 Errors 段列两种报错：spec value set number does not exist；以及 spec value set 中给了值的 variable 未在 specification 的 equation set 中声明。
- **文档事实**：变量是否在 equation set 中声明 **不由 `BSVR` 检查，只由 `BSVE` 检查**。`BSVR` 的 `spec_name` 参数说明写明 "this is not checked by BSVR, but only by BSVE."；因此 `BSVR` 可以先写入未声明变量而不报错，错误推迟到 `BSVE` 才出现。
- **推断**：漏掉 `DSVS` 时，`BSVE` 因找不到该集合编号而命中 "The spec value set number does not exist."。
- **文档未覆盖**：漏掉 `BSVR` 赋值、直接执行 `BSVE` 时报什么错或得到什么结果；文档只把赋值写成前置，没有为这一种情况列错误。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.11_BSVE_-__Bulk_Set_Value_Evaluation.htm` — 主源：Predependencies、Errors、Example、Functional changes。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.12_BSVR__BSVR___Bulk_Set_Value_at_Runtime.htm` — `spec_name` 参数（"this is not checked by BSVR, but only by BSVE"）、Postdependencies、setup focus 段。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.92_DSVS__DSVS__-__Define_Spec_Value_Set.htm` — Postdependencies（BSVR → BSVE）、`spec_type`、Functional changes。

## 相关约束

- `bsvr-requires-dsvs` — `BSVR` 自身的前置：集合必须先由 `DSVS` 定义；这是本页顺序链的上游（**文档事实**，见 BSVR Predependencies）。
- `bsve-requires-declared-variables` — 变量必须在目标 specification 的 equation set 中声明，且这项检查只在 `BSVE` 发生（**文档事实**，见 BSVE Errors 与 BSVR `spec_name` 参数）。
- **文档事实**：spec value set 服务于 [[level]] 与 [[timing]]；运行期改值的整体做法见 `02_System_reference/02.06_Command_Reference/02.06.06.01.05.02_Changing_the_runtime_values_of_base_variables.htm`。
