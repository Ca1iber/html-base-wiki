---
type: constraint
title: HVM session APIs require a running online SmarTest session
layer: L3
stage: run
tags: [hvm-api, smartest-session, online, calibration]
related: [hvm-api-requires-device-loaded]
sources:
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.01.04_GetOnlineSmartestSessionID.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.04.01_ExecDCUpdateCal.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.04.02_GetCalStatus.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# HVM session APIs require a running online SmarTest session

## 约束是什么

**文档事实**：调用 HVM 的 online-session 类 API 时，目标 SmarTest session 必须是一个正在运行的 online session。A = API（本页取证的三条：`GetOnlineSmartestSessionID`、`ExecDCUpdateCal`、`GetCalStatus`）；B = 正在运行的 online SmarTest session（对后两条是 SESSION_ID 指定的那个 session）；条件 = 在调用该 API 之前。

**文档事实**：原文依赖句分别为：
- `GetOnlineSmartestSessionID`：*“Dependency: An online session is running.”*
- `ExecDCUpdateCal`：*“Dependency: The specified SmarTest session is an running online session.”*
- `GetCalStatus`：*“Dependency: The specified session is running.”*（原文只写 running，未像前两条那样明写 online，见下节）。

**文档事实**：这是状态前提型（D2）约束：不是书写顺序问题，而是调用时目标 session 必须已经处于该状态。

## 在什么条件下成立

**文档事实**：`GetOnlineSmartestSessionID` 是 data query，用来取得 online SmarTest session 的 session ID；文档明确“Only one online session is allowable to one test system.” 该命令本身不带 SESSION_ID 输入，返回 `SESSION_ID`。

**文档事实**：`ExecDCUpdateCal` 是 synchronous control command，通过 `SESSION_ID` 指定 session，执行 DC update calibration 并返回校准结果。依赖要求“指定的 SmarTest session 是正在运行的 online session”。

**文档事实**：`GetCalStatus` 是 data query，通过 `SESSION_ID` 指定要查询的 session；其 Dependency 只写“The specified session is running.”，没有明写“online”。因此“必须 online”这一点在 `GetCalStatus` 页上只能算**推断**（同属 SmarTest session management API 且参数名为 online session 语境），不能写成该页的逐字文档事实。

**文档事实**：错误表把“session ID 不存在”和“不是 online session ID”并列为 `ExecDCUpdateCal` 的 `ILLEGAL_OPERATION` 情形，说明文档确实区分“存在但不是 online”的情况。

**文档事实**：版本：`ExecDCUpdateCal` 与 `GetCalStatus` 均为 Introduced in SmarTest 6.5.0；`GetOnlineSmartestSessionID` 页没有 Functional changes 段。

**文档事实**：`ExecDCUpdateCal` 页注明该命令在 SmarTest 7.10 中仅为兼容保留，且“will always return SUCCESS”，其 `CAL_EXEC_STATUS` 在 7.10 中“will always be FAIL”。

## 违反了会怎样

**文档事实**：`GetOnlineSmartestSessionID` —— `ILLEGAL_OPERATION`，描述 *“There is no online session.”*，Severity `RECOVERABLE`。

**文档事实**：`ExecDCUpdateCal` —— `ILLEGAL_OPERATION`，描述 *“The designated session ID "XXX" does not exist.”* 或 *“The designated session ID "XXX" is not online session ID.”*，Severity `RECOVERABLE`。

**文档事实**：`GetCalStatus` —— `ILLEGAL_OPERATION`，描述 *“The designated session ID "XXX" does not exist.”* 或 *“The designated calibration type "XXX" is not supported.”*，Severity `RECOVERABLE`。该页没有“不是 online session”的专门错误文本。

**文档事实**：三者都写明：成功时返回 SUCCESS，否则返回带 error code、description、severity 的 error object。

## 出处

- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.01.04_GetOnlineSmartestSessionID.htm`——Dependency “An online session is running.”、唯一 online session 限制、`There is no online session.` 错误。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.04.01_ExecDCUpdateCal.htm`——Dependency “running online session”、SESSION_ID 参数、`does not exist` / `is not online session ID` 错误、7.10 兼容行为。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.04.02_GetCalStatus.htm`——Dependency “The specified session is running.”、SESSION_ID 参数、错误表。

## 相关约束

- **文档事实**：HVM 下载/加载类 API 另有“device 已加载”的独立状态前提，见 [[hvm-api-requires-device-loaded]]；两者由不同文档的 Dependency 段分别陈述，不能互相替代。
- **文档事实**：`GetOnlineSmartestSessionID` 的 Related information 指向 `ListSmartestSessionIDs`；两页都用于取得/列出 session ID，但本页只对前者取证。
- **文档事实**：`GetOnlineSmartestSessionID` 通过 `query(...)` 调用，`ExecDCUpdateCal` 通过 `syncOperation(...)` 调用，`GetCalStatus` 通过 `query(...)` 调用；调用形态不同，但状态前提同属“session 必须在运行”。
- **推断**：`GetCalStatus` 的 Dependency 未写 online，若把它也归入“online session API”，需要以同族页的上下文补足；这一点已在「在什么条件下成立」中标为推断。
