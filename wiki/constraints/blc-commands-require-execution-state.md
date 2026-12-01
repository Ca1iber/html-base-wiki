---
type: constraint
title: BLC commands require matching BLC execution state
layer: L2
stage: testmethod
tags: [blc, batch-lot-control, hvm-api, state]
related: []
sources:
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.01_AbortBLC.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.50_PauseBLC.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.52_ResumeBLC.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# BLC commands require matching BLC execution state

## 约束是什么

**文档事实**：BLC（Batch/Lot Control）控制命令各有对应的执行状态前提：
- `AbortBLC` / `PauseBLC` 要求 **BLC 正在执行**（BLC is in execution）；
- `ResumeBLC` 要求 **BLC 处于 paused 状态**（BLC is paused）。

即：A = 要发出的 BLC 命令；B = 该命令要求的 BLC 状态；条件 = 命令发出时 BLC 客户端已处于该状态。这是状态前提型（D2）约束，不是“按顺序写就行”的书写顺序问题。

**文档事实**：逐字依赖句为：
- `AbortBLC`：*“Dependency: The BLC is in execution and it could react to the ABORT operation.”*
- `PauseBLC`：*“Dependency: The BLC is in execution.”*
- `ResumeBLC`：*“Dependency: The BLC is paused.”*

**文档事实**：除状态外还有一个程序侧条件：BLC 程序必须被设计成能对相应操作作出反应，否则 API 不起作用。原文分别写作：Abort——*“The BLC program must be designed to be able to react to the ABORT operation. Otherwise, this API will take no effect.”*；Pause——对 PAUSE 的同义句；Resume——对 RESUME 的同义句。

## 在什么条件下成立

**文档事实**：适用于 HVM 的三条 BLC remote control 命令，均以 `SESSION_ID` 指定要操作的 session。

**文档事实**：`AbortBLC` 用于中止 BLC 客户端执行；其依赖不仅要求“正在执行”，还要求 BLC 程序“could react to the ABORT operation”。

**文档事实**：`PauseBLC` 用于暂停 BLC 客户端执行；其错误表额外列出 *“The BLC has already been paused.”* 为 `ILLEGAL_OPERATION`。

**推断**：结合 Dependency 与错误表，Pause 的完整前提应理解为：BLC 正在执行，且尚未处于 paused。

**文档事实**：`ResumeBLC` 用于恢复一个当前处于 pause 的 BLC；其错误表同时列出 *“There is no BLC being executed.”* 与 *“There is no BLC being paused.”*。

**推断**：由这两条错误可知，Resume 既要求存在正在执行的 BLC，也要求它确实处于 paused。

**文档事实**：三条命令均为 Introduced in SmarTest 6.5.0。

**推断**：由三条命令的依赖与错误表可整理出状态链：BLC executing →（Pause）→ paused →（Resume）→ executing；Abort 从 executing 状态发起。文档没有画出正式状态机图，这条链是由三页依赖句合并得出。

## 违反了会怎样

**文档事实**：`AbortBLC` —— `ILLEGAL_OPERATION`，描述 *“The designated session ID "XXX" does not exist.”* 或 *“There is no BLC being executed.”*，Severity `RECOVERABLE`。若 BLC 程序未设计为能反应 ABORT，则 *“this API will take no effect.”*

**文档事实**：`PauseBLC` —— `ILLEGAL_OPERATION`，描述 *“The designated session ID "XXX" does not exist.”*、*“There is no BLC being executed.”* 或 *“The BLC has already been paused.”*，Severity `RECOVERABLE`。若程序不能反应 PAUSE，API 不起作用。

**文档事实**：`ResumeBLC` —— `ILLEGAL_OPERATION`，描述 *“The designated session ID "XXX" does not exist.”*、*“There is no BLC being executed.”* 或 *“There is no BLC being paused.”*，Severity `RECOVERABLE`。若程序不能反应 RESUME，API 不起作用。

**文档事实**：三页均写明：无错误时返回 SUCCESS，否则返回带 error code、description、severity 的 error object。

## 出处

- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.01_AbortBLC.htm`——Dependency “BLC is in execution and it could react to the ABORT operation”、`There is no BLC being executed.` 错误、程序须能反应 ABORT 的条件。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.50_PauseBLC.htm`——Dependency “BLC is in execution”、`already been paused` 错误、程序须能反应 PAUSE 的条件。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.52_ResumeBLC.htm`——Dependency “BLC is paused”、`no BLC being executed` / `no BLC being paused` 错误、程序须能反应 RESUME 的条件。

## 相关约束

- **文档事实**：`AbortBLC` 与 `PauseBLC` 的 Related information 都指向 `ExecBLC`；BLC 必须先由执行类命令启动，才可能满足 “BLC is in execution”。当前 wiki 无 `ExecBLC` 页，记作 `execblc`。
- **文档事实**：本页三条命令都带 `SESSION_ID`；但三页的 Dependency 只约束 BLC 状态，没有像 HVM 校准 API 那样明写“online session 正在运行”。因此不把 [[hvm-api-requires-online-session]] 的 online 前提套到本约束上；两者是否叠加，文档未覆盖。
- **文档事实**：BLC 程序“能被设计成反应 ABORT/PAUSE/RESUME”是 API 生效的附加条件；不满足时文档明确说 API 取 no effect，而不是报错。这是与本状态约束并列的第二条条件，不能省略。
