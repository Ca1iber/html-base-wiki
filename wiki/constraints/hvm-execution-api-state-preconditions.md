---
type: constraint
title: HVM 执行控制 API 的状态前提
layer: L3
stage: run
tags: [hvm, test-execution-api, state, testflow, test-program]
related:
  - "[[run]]"
  - "[[testflow]]"
  - "[[test-suite-control-api]]"
  - "[[hvm-api-requires-device-loaded]]"
  - "[[hvm-api-requires-online-session]]"
  - "[[blc-commands-require-execution-state]]"
sources:
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.02_AbortTestFLow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.22_ExecTestflow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.23_ExecTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.03_AbortTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.51_PauseTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.53_ResumeTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.27_GetSmarTestExecStatus.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.12_ChangeDevice.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# HVM 执行控制 API 的状态前提

## 约束是什么

**文档事实**：调用 HVM Test Execution API 的执行控制命令之前，SmarTest 会话的执行状态必须是该命令要求的那个状态。A 是 `ExecTestflow` / `ExecTestprogram` / `AbortTestFLow` / `AbortTestprogram` / `PauseTestprogram` / `ResumeTestprogram` 中的一次调用，B 是「目标 test program/testflow 已下载、正在执行或已暂停」这一执行状态；条件随命令不同而不同：启动类要求已下载且没有 test program/testflow 在执行，中止/暂停类要求对应的 test program/testflow 正在执行，恢复类要求 test program 已暂停。

**文档事实（拼写）**：`AbortTestFLow` 篇的标题写作 `AbortTestFLow`，其 `Prototype` 写作 `command("AbortTestflow", ParamList(), sessionId);`；两处大小写不一致，本页按篇名记录，原文如此。

**文档事实**：每一种命令自己的 `Dependency` 或 `Dependency and Constraints` 段都写明了它要求的状态，不是从别的命令推出来的。

## 在什么条件下成立

**形态：D2（状态前提）**——不是「按顺序写就对了」，而是调用时必须「它已经在那儿了」；只对 Test Execution API 的控制类命令成立。

**文档事实**：各命令的依赖原文见下表。

| 命令 | 文档写明的状态前提 | 出处 |
|---|---|---|
| `ExecTestflow` | "There should be a testflow downloaded."；"The test program or the testflow is not in the execution." | `02.09.01.10.03.02.02.22` |
| `ExecTestprogram` | "The test program is already downloaded."；"During the execution of a test program, the testflow is automatically executed. You cannot use this API when a test program or testflow is in execution." | `02.09.01.10.03.02.02.23` |
| `AbortTestFLow` | "A testflow is in the execution." | `02.09.01.10.03.02.02.02` |
| `AbortTestprogram` | "The test program is in execution." | `02.09.01.10.03.02.02.03` |
| `PauseTestprogram` | "The test program is in execution."；错误表另列已暂停为非法："The test program is already paused." | `02.09.01.10.03.02.02.51` |
| `ResumeTestprogram` | "The test program is paused." | `02.09.01.10.03.02.02.53` |

**文档事实**：所有命令都要求 `SESSION_ID` 指定的会话存在；否则返回 `ILLEGAL_OPERATION`，描述为 `The designated session ID "XXX" does not exist.`。

**文档事实**：`GetSmarTestExecStatus` 可查询会话执行状态，`EXEC_STATUS` 取值为 `IDLE` / `DOWNLOADING` / `WAITING` / `TESTING` / `STOPPED`。文档定义：`IDLE` 是 "SmarTest is ready for operation. No operation is being performed."；`DOWNLOADING` 是 "The setup files are being downloaded to the test system."；`WAITING` 是 "SmarTest is waiting for external interaction in the test program execution."；`TESTING` 是 "The test flow is in execution."；`STOPPED` 是 "An unrecoverable alarm occurred or the HOLD flag in the test flow execution is set."。

**推断**：可以用 `GetSmarTestExecStatus` 的 `EXEC_STATUS` 判断上表前提，但文档没有给出「`EXEC_STATUS` 五个值 → 六条命令前提」的逐项对应表；除 `TESTING` 的 "The test flow is in execution." 是文档定义外，其余对应关系属于按状态名称做的推断，不能当作文档事实。

**文档事实（同一篇内的两种说法）**：`ResumeTestprogram` 正文说 "If the test program has not been paused, this command has no impact on the test program execution."，但同一篇的错误表列出未暂停时的 `ILLEGAL_OPERATION`："Cannot resume the test program execution because there is no test program currently paused."。本页并列记录，不自行选定一个。

**文档事实（参数校验，非状态前提）**：`ExecTestflow` 的 `PARAMETER_EXCEPTION` 段列出：(1) `The value of the parameter "SITE_ID_FOR_SITES" is empty.`；(2) `The value of the parameter "SITE_ID_FOR_SITES" "XXX" is not valid.`；(3) `The value of the parameter "SITE_SETUP_FOR_SITES" is empty.`；(4) `The value of the parameter "SITE_SETUP_FOR_SITES" "XXX" is not valid; only "I" or "X" is allowed.`。错误表另在 `ILLEGAL_OPERATION` 下列 "The site setup for the site 4 is not specified."。这些是参数/站点校验，不是执行状态。

**例外**：文档未覆盖。各篇没有列出在状态不满足时可以先调用哪个补偿命令。

**版本**：本次按分类号逐篇查看的六篇执行控制命令页均没有 `Functional changes` 段，因此文档没有给出这些命令的引入版本；不要据此推断它们与别的 HVM 命令同版本。`ChangeDevice` 的 `Functional changes` 写 "SmarTest 7.3.2: Addsa new parameter DEVICE_LICENSE."（原文如此）。

## 违反了会怎样

**文档事实**：命令返回 error object（"an error object indicating the error code, description and severity"）；这些状态违规被列为 `ILLEGAL_OPERATION`，severity 为 `RECOVERABLE`。原文如下：

- `AbortTestFLow`："Can't abort the testflow execution because there is no testflow currently running."
- `ExecTestflow`："No testflow downloaded."；"The execution of testflow is still on running, cannot run a new testflow execution."；"There is test program on running, cannot run a new testflow execution."
- `ExecTestprogram`："There is no test program downloaded."；"The execution of test program is still on running, cannot run a new execution of test program."；"There is testflow on running, cannot execute the test program."
- `AbortTestprogram`："Cannott abort the test program execution because there is no test program currently running."（原文如此）
- `PauseTestprogram`："Cannot pause the test program execution because there is no test program currently running."；"The test program is already paused."
- `ResumeTestprogram`："Cannot resume the test program execution because there is no test program currently paused."
- 以上各篇还共同列出：`The designated session ID "XXX" does not exist.`

**文档事实**：`ExecTestflow` 另有 `PARAMETER_EXCEPTION`（`RECOVERABLE`）用于站点参数为空或非法；这不是执行状态违规，而是上节「参数校验」的后果。

## 出处

- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.02_AbortTestFLow.htm` — `Dependency` 与 `ILLEGAL_OPERATION`。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.22_ExecTestflow.htm` — `Dependency and Constraints`、参数与错误表。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.23_ExecTestprogram.htm` — `Dependency and Constraints` 与错误表。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.03_AbortTestprogram.htm` — `Dependency` 与错误表。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.51_PauseTestprogram.htm` — `Dependency` 与错误表。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.53_ResumeTestprogram.htm` — `Dependency`、正文与错误表。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.27_GetSmarTestExecStatus.htm` — 五个 `EXEC_STATUS` 的定义。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.12_ChangeDevice.htm` — `ChangeDevice` 的 session/设备切换状态前提。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.14_Test_Suite_Control_API.htm` — 下节互斥关系的出处。

## 相关约束

- **文档事实（互斥，不是状态前提）**：`Test Suite Control API` 不能与 HVM API、BLC API 由同一个 client process 并行使用："They cannot be used in test method programming and also cannot be used in parallel with HVM API and BLC API by the same client process."（`02.09.01.14`）见 [[test-suite-control-api]]。本 wiki 暂无这条互斥关系的 constraint 页。
- **文档事实（另一个执行 API 前提）**：`ChangeDevice` 的 `Constraints` 写 "The SmarTest session should be running. There is no other changing device operation in execution."；它约束设备切换，不是 testflow/testprogram 的执行状态（`02.09.01.10.03.02.02.12`）。
- **文档事实**：下载/加载命令（`DownloadTestflow`、`DownloadTestprogram`、`LoadTestflowSync`、`LoadTestprogramSync`）另有「device 已设置/已加载」的前提，见 [[hvm-api-requires-device-loaded]]；那是设备前提，不是执行状态，本页不把它并入本约束。
- **文档事实**：HVM 的 session 类 API 另有「online session 正在运行」的前提，见 [[hvm-api-requires-online-session]]；本篇六条执行控制命令的 `Dependency` 只写执行状态与 session ID 存在，本次阅读的六篇没有写 online，两者不能互相替代。
- **文档事实**：同一 Test Execution API 章下的 BLC 三命令（`AbortBLC` / `PauseBLC` / `ResumeBLC`）有同形的状态前提，见 [[blc-commands-require-execution-state]]；该页不在本篇的 `sources:` 取证范围内，本页不重复其原文。
- **文档事实**：执行阶段与 testflow 组装的背景见 [[run]]、[[testflow]]。
