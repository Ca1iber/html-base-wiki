---
type: constraint
title: 执行上下文必须先定义到 firmware（SQEC 或 SEQUENCER_CONTEXT + apply）
layer: L1
stage: pattern
tags: [execution-context, firmware, sqec, sequencer-context, non-blocking, digital-capture]
related:
  - "[[execution-context]]"
  - "[[sequencer]]"
  - "[[digital-capture-test]]"
  - "[[sequencer-status]]"
  - "[[constraint-level-mode-context-match]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.135_NB_DIGITAL_CAPTURE_START.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.134_NB_DIGITAL_CAPTURE_END.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.08.05.03.02.03_Using_execution_contexts.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.231_SQEC__SQEC__-__SeQuencer_Execution_Context.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.238_SQRC_-__SeQuencer_Remove_execution_Context.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.201_SEQUENCER_CONTEXT.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.202_SEQUENCER_CONTEXT_ITEM.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.118_INDEPENDENT_TEST.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 执行上下文必须先定义到 firmware

## 约束是什么

**文档事实**：A = 传给 API 的 execution context 名字（如 `NB_DIGITAL_CAPTURE_START` / `NB_DIGITAL_CAPTURE_END` 的 `exec_context` / `context` 参数，或 `INDEPENDENT_TEST` 的 context 名）；B = 已存在于 **firmware 层**的同名 execution context 定义。条件：A 被显式传入时，B 必须事先成立——要么由 `SQEC` 命令定义，要么作为 `SEQUENCER_CONTEXT_ITEM` 对象加入 `SEQUENCER_CONTEXT` 并经其 `apply()` 下载到 firmware。原文「The context must have been defined on the firmware level (with the SQEC command), or as a SEQUENCER_CONTEXT_ITEM object. In the latter case this object must have been included in a SEQUENCER_CONTEXT object, and must also have been activated on the firmware level with the apply() function of this SEQUENCER_CONTEXT object.」（`02.07.04.01.135`）

## 在什么条件下成立

- **文档事实**：适用于带 `exec_context` / `context` 参数的 API；`NB_DIGITAL_CAPTURE_START` 与 `NB_DIGITAL_CAPTURE_END` 的该参数描述使用同一段约束文本（`02.07.04.01.135`、`02.07.04.01.134`）。
- **文档事实**：若通过 `SEQUENCER_CONTEXT_ITEM` 定义，必须使用该对象 `name` 参数指定的名字；`SEQUENCER_CONTEXT_ITEM` 本身只在 test method 层创建 context（`02.07.04.01.135`、`02.07.04.01.202`）。
- **文档事实**：`SEQUENCER_CONTEXT` 必须 `add()` 该 item 并调用 `apply()`，才会把 context 下载到 firmware；`erase()` 只从 context 移除 item，仍须再 `apply()` 才更新 firmware 定义（`02.07.04.01.201`）。
- **文档事实**：`SQEC` 定义 execution context；若同名 context 已存在，先前定义会被覆盖；`SQRC` 删除一个或全部 context（`02.06.02.02.231`、`02.06.02.02.238`）。
- **文档事实**：context 的 ports 必须是 current start label（必须是 multiport burst）所包含的 port 的子集（"The ports of the context must be included in the current start label (which must be a multiport burst)"）（`02.07.04.01.135`）。
- **文档事实**：protocol port 是例外——不允许出现在 start label 中，即使它被包含在 context 里（`02.06.07.01.08.05.03.02.03`）。
- **文档事实**：`INDEPENDENT_TEST` 的 context 也必须「defined either as an SEQUENCER_CONTEXT_ITEM object or on the firmware level」；前者必须已集成进 `SEQUENCER_CONTEXT` 对象（`02.07.04.01.118`）。
- **文档事实**：context 定义后，执行时把其名字加在 `FTST?` 或 `SQST RUN` 等命令上；`SQLC?`/`SQSC?` 可查询最近启动的 context（`02.06.07.01.08.05.03.02.03`）。
- **推断**：该约束是**状态前提（D2）**——调用 API 前要确认 context 已在 firmware 里，而不是照调用顺序写就自动满足。

## 违反了会怎样

- **文档事实**：`SQRC` 在指定 context 不存在时报错（"The specified context does not exist."）（`02.06.02.02.238`）。
- **文档未覆盖**：`NB_DIGITAL_CAPTURE_START` / `NB_DIGITAL_CAPTURE_END` 或 `INDEPENDENT_TEST` 在 context 未定义时返回的具体错误或失败文本。
- **文档事实**：execution context 还有并行运行限制（两 context 不得共享 channel、含 DC Scale 通道的两个 context 不能并行、第一个 context 须以 `SQST RUN`/`START_TEST` 启动等）；违反时文档写明会发 error message 且第二个 context 不启动（`02.06.07.01.08.05.03.02.03`）——但这些是并行条件，不是「定义存在」条件。

## 出处

- `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.135_NB_DIGITAL_CAPTURE_START.htm`（主源：firmware 层定义或 SEQUENCER_CONTEXT_ITEM + apply）
- `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.134_NB_DIGITAL_CAPTURE_END.htm`（同一 context 参数与相同约束）
- `02_System_reference/02.06_Command_Reference/02.06.07.01.08.05.03.02.03_Using_execution_contexts.htm`（SQEC/SQRC、启动方式、protocol port 例外、并行限制）
- `02_System_reference/02.06_Command_Reference/02.06.02.02.231_SQEC__SQEC__-__SeQuencer_Execution_Context.htm`（SQEC 定义/覆盖）
- `02_System_reference/02.06_Command_Reference/02.06.02.02.238_SQRC_-__SeQuencer_Remove_execution_Context.htm`（SQRC 删除与不存在报错）
- `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.201_SEQUENCER_CONTEXT.htm`（add/apply/erase 与 firmware 下载）
- `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.202_SEQUENCER_CONTEXT_ITEM.htm`（item 仅在 test method 层，需集成）
- `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.118_INDEPENDENT_TEST.htm`（另一处同一前置）

## 相关约束

- **文档事实**：[[execution-context]] 是概念页，[[sequencer]] 与 [[sequencer-status]] 提供运行期背景，[[digital-capture-test]] 是 `NB_DIGITAL_CAPTURE_*` 的典型用例。
- **文档事实**：context 的 port 必须包含在当前 start label 内，且该 label 必须是 multiport burst；这与 start label 的选择（`SQSL`）相关。
- **推断**：[[constraint-level-mode-context-match]] 的 mode context 是 setup 数据，本页的 execution context 是 sequencer 运行期定义，两者不同，不应合并。
