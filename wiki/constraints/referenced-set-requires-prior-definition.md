---
type: constraint
title: 被引用的 set 必须先用对应命令定义
layer: L1
stage: pattern
tags: [constraint, spec-value-set, dc-set, search-set, dsvs, dcch, dcvh, dpsr]
related:
  - "[[bsve-requires-bsvr]]"
  - "[[exsr-requires-rssr-query]]"
  - "[[search-requires-active-sites]]"
  - "[[spec-value]]"
  - "[[spec-set]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.11_BSVE_-__Bulk_Set_Value_Evaluation.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.12_BSVR__BSVR___Bulk_Set_Value_at_Runtime.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.92_DSVS__DSVS__-__Define_Spec_Value_Set.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.45_DCRE__-__DC_set_REsult.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.50_DCST__-__DC_SeT.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.121_EXSR_-__EXecute_SeaRch.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.86_DPSR__DPSR__-__Define_Parallel_SeaRch.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.40_DCCH_-__DC_Current_measurement_High_precision_pmu.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.52_DCVH_-__DC_Voltage_measurement_High_precision_pmu.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 被引用的 set 必须先用对应命令定义

## 约束是什么

**文档事实**：A = 引用某个 set 的命令——`BSVR` / `BSVE` 引用 spec value set，`DCRE?` / `DCST?` / `DCEX` 引用 DC set，`EXSR` 引用 search set；B = 该 set 已由对应的定义命令建立——spec value set 用 `DSVS`，DC set 用 `DCCH` 或 `DCVH`，search set 用 `DPSR`。条件：在引用命令执行之前，set 必须已经存在；否则引用命令找不到目标。

## 在什么条件下成立

- **文档事实**：这条前置在文档中以 `Predependencies` 段落逐命令写出，分成三个互不相同的 set 命名空间：

  **spec value set（DSVS → BSVR/BSVE）**
  - **文档事实**：`BSVE` 的 Predependencies 写「The spec value set must have been defined with the DSVS command, and the values must have been assigned with the BSVR command.」——除了定义，还要求值已由 `BSVR` 赋过。
  - **文档事实**：`BSVR` 的 `spec_value_set_no` 参数写「The set must have been defined with DSVS.」

  **DC set（DCCH/DCVH → DCEX/DCRE?/DCST?）**
  - **文档事实**：`DCST?` 的 Predependencies 写「The DC set must have been defined by DCCH and DCVH.」
  - **文档事实**：`DCRE?` 的 Predependencies 写「The DC set must have been defined using DCCH or DCVH and must have been executed by DCEX.」——DCRE? 比 DCST? 多一层“已执行”前置。
  - **文档事实**：`DCEX` 的 Errors 写「An error is returned if the specified DC Set number has not been defined yet.」
  - **文档事实**：`DCCH` 规定每个 DC set 对同一条 channel 只存在一次，且只属于包含该 channel 的一个 pin；`setNr` 已被同 channel 的另一 pin 使用时生成错误。

  **search set（DPSR → EXSR）**
  - **文档事实**：`EXSR` 的 Predependencies 写「The search set must have been defined with DPSR.」
  - **文档事实**：`DPSR` 在 set 不存在时会创建它——「If a search set with this number does not yet exist, DPSR will create it.」；set 已存在时把 condition 追加到既有集合。因此“定义”由首次 `DPSR` 写入完成，`DPSR` 本身不要求 set 预先存在。

- **推断**：形态介于 D1 与 D2——文档要求“已定义”（`must have been defined`），既体现为命令顺序（先 `DSVS`/`DCCH`/`DCVH`/`DPSR`，后 `BSVR`/`BSVE`/`DCEX`/`DCRE?`/`DCST?`/`EXSR`），也体现为运行期存在性（引用时必须能找到该编号）。本页按“先定义、后引用”处理。
- **建议**：按族组织命令顺序——`DSVS` → `BSVR` → `BSVE`；`DCCH`/`DCVH` → `DCEX` → `DCRE?`；`DPSR` → `EXSR`。
- **文档事实**：`BSVR` 只检查 set 是否存在，不检查 set 中的变量是否在 equation set 中声明；该检查由 `BSVE` 执行（`BSVR` 的 `spec_name` 参数原文「this is not checked by BSVR, but only by BSVE」）。
- **文档事实（重定义例外）**：`DSVS` 不允许用同一编号重复定义——Errors 写「The spec value set already exists.」；要改变 set 关联的 specification，必须先删除该 set（示例 `DSVS 1,,,,`，原文「you must delete the set before you can change the specification」）。
- **文档未覆盖**：set 的作用域边界（同一 setup / 同一 testflow / 跨 session 是否共享）；文档只写“已定义”或“不存在”。

## 违反了会怎样

- **文档事实**：
  - `BSVE`：spec value set number does not exist；或 spec value set 中赋值的变量未在 specification 的 equation set 中声明。
  - `BSVR`：spec value set number does not exist（变量声明错误不在 `BSVR` 阶段报）。
  - `DCRE?`：DC set ID 尚未定义时返回 error。
  - `DCST?`：DC set 尚未定义时返回 error。
  - `DCEX`：DC Set number 尚未定义时返回 error。
  - `EXSR`：指定的 search set 不存在时生成错误（同页还列 no start label 等其它错误）。
  - `DSVS`：同一 spec value set 已存在时生成错误。
- **文档事实（DCRE? 的例外）**：DC set 已定义但尚未由 `DCEX` 执行时，`DCRE?` 不报错，而是生成 warning——结果值设为 0，并按该 DC set 的 compare mode 与 threshold（I/L/H）从 0 计算 pass/fail。
- **文档未覆盖**：各错误的具体错误文本/错误码；也未写 set 已定义但编号越界等边界情形。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.11_BSVE_-__Bulk_Set_Value_Evaluation.htm` — spec value set 的前置（DSVS + BSVR）、Errors。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.12_BSVR__BSVR___Bulk_Set_Value_at_Runtime.htm` — `spec_value_set_no` 的 DSVS 前置、Errors、变量声明检查归属。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.92_DSVS__DSVS__-__Define_Spec_Value_Set.htm` — 定义命令、已存在错误、删除后才能改 specification 的重定义规则。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.45_DCRE__-__DC_set_REsult.htm` — DC set 定义与 DCEX 执行前置、未定义 error、未执行 warning。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.50_DCST__-__DC_SeT.htm` — DC set 必须由 DCCH 与 DCVH 定义、未定义 error。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.121_EXSR_-__EXecute_SeaRch.htm` — search set 必须由 DPSR 定义、search set 不存在 error。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.86_DPSR__DPSR__-__Define_Parallel_SeaRch.htm` — DPSR 在 set 不存在时创建它、set 编号上限 128。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.40_DCCH_-__DC_Current_measurement_High_precision_pmu.htm` — DCCH 定义 DC set、同一 channel 上 set 唯一性错误。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.52_DCVH_-__DC_Voltage_measurement_High_precision_pmu.htm` — DCVH 定义 DC set（与 DCCH 并列的定义命令）。

## 相关约束

- [[bsve-requires-bsvr]] — 本页 spec value set 分支的下游规则：`BSVE` 还要求值已由 `BSVR` 赋好（**文档事实**，见 BSVE Predependencies）。
- `bsvr-requires-dsvs` — `BSVR` 自身的 `DSVS` 前置；目前无独立页（**文档事实**，见 BSVR 参数说明）。
- [[exsr-requires-rssr-query]] — `EXSR` 的后置方向：结果必须由 `RSSR?` 取回，与本页 `DPSR → EXSR` 的前置方向相反（**文档事实**）。
- [[search-requires-active-sites]] — `EXSR` 的另一条前置：搜索在 active sites 上并行执行（**文档事实**，见 EXSR 首段）。
- [[spec-value]]、[[spec-set]] — spec value set 关联的 timing/level specification 与 spec set 概念页（**文档事实**，见 DSVS 参数 `spec_type` / `equ_set_no` / `spec_set_no`）。
- `DCEX` 目前无独立页；其命令说明见 `02_System_reference/02.06_Command_Reference/02.06.02.02.43_DCEX_-__DC_set_EXecute.htm`（**文档事实**）。
