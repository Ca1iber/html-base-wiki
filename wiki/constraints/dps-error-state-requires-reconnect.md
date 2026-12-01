---
type: constraint
title: DPS 错误状态需要重连 DUT / DPS
layer: L1
stage: run
tags: [constraint, run, dps, dpsstatus, reconnect]
related:
  - "[[run]]"
  - "[[testmethod]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.02.03_DpsStatus.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# DPS 错误状态需要重连 DUT / DPS

## 约束是什么

**文档事实**：约束的两个东西是 **A：在 DPS 进入特定错误/保护状态后要继续操作（恢复正常 DPS 运行或继续 testflow）** 和 **B：先 disconnect、再 connect 的重连动作**；条件由具体状态决定：通道被强制到 High-Z 或处于 overvoltage 时要重连 DUT，发生 Power-On、programming 或 overtemperature error 时要重连 DPSs。

## 在什么条件下成立

- **推断**：形态是 D2 状态前提；推断依据是文档检查运行后状态、再要求按状态重连，而不是规定书写顺序。
- **文档事实**：`DpsStatus` 在功能测试执行后检查 DPS 通道状态并返回 pass/fail；需要重连的是检查发现的状态，而不是执行 `DpsStatus` 这个动作本身。
- **文档事实**：`DpsStatus` 可检查的状态参数是 `constantCurrent`、`unregulated`、`overVoltage`、`overPowerTemp`（overpower/overtemperature），以及仅 UHC4T 支持的 `protect`。
- **文档事实**（情形一）：文档称 "Some states force the DPS channels to High-Z."；要恢复正常 DPS 操作，必须 disconnect 再 connect DUT。
- **文档事实**（情形二）：在 overvoltage 状态，DPS 通道已断开且未初始化；继续之前必须 disconnect 再 connect DUT。
- **文档事实**（情形三）：发生 Power-On、programming 或 overtemperature error 时，继续之前必须 disconnect 再 connect DPSs（原文写的是 "the DPSs"）。
- **文档事实**（unregulated）：DPS 状态变为 unregulated 时，正在执行的 testflow 会停止；文档没有在这一句里要求重连。
- **文档事实**：`DpsStatus` 的 Implementation pseudo code 只有 "IF not already connected THEN connect DUT"、检查状态、记录结果三步；它不包含错误后的 disconnect/connect，因此重连是使用者的后续动作，不是该 test method 自动完成的。
- **文档事实**：`protect` 参数自 SmarTest 7.3.2 起支持，且仅 UHC4T；test table 自 7.1.1 起支持；`DpsStatus` 本身 Introduced before SmarTest 6.3.2。
- **文档未覆盖**：情形一里的 "Some states" 具体指哪些状态，文档没有把这句与五个可检查状态一一对应。

## 违反了会怎样

- **文档事实**：unregulated 状态下，任何正在执行的 testflow 会停止（"any testflow currently being executed stops"）。
- **推断**：overvoltage 状态下通道已 `disconnected and not initialized`；不先重连就继续，DPS 会保持在这个未初始化状态。推断依据是该句与 "Before continuing, you must disconnect and then connect the DUT." 并读。
- **文档未覆盖**：跳过重连直接继续时，除 unregulated 停止 testflow 外，是否还有具体报错、错误码或后续测试失败模式；文档没有列出。
- **文档未覆盖**：重连是否能清除列出的全部状态，尤其是 unregulated；文档只对 overvoltage 和三类 error 写了重连要求。

## 出处

- `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.03_DpsStatus.htm` — 主源：引言（功能测试后检查状态）、Dependencies、Parameters（`protect`）、Implementation pseudo code、Functional changes。

## 相关约束

- **文档事实**：pseudo code 在检查状态前先 "IF not already connected THEN connect DUT"；连接 DUT 由 test method 自己处理，不是调用者要另行满足的前置。
- **文档事实**：unregulated 状态会停止当前 testflow；这是状态后果，不是 A 之前必须先 B 形式的前置约束，文档也没有把它写成重连可解决的问题。
- **文档事实**：`DpsStatus` 属于 dc_tml 测试方法库（[[testmethod]] 的库表列出其成员），运行期位置见 [[run]]。
