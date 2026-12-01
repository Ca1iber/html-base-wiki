---
type: constraint
title: HVM load/download APIs require a loaded device
layer: L3
stage: project
tags: [hvm-api, device, download, load, test-program]
related: [hvm-api-requires-online-session]
sources:
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.01.03_GetFlexLMLicenseState.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.19_DownloadTestflow.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.30_LoadTestflowSync.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.31_LoadTestprogramSync.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# HVM load/download APIs require a loaded device

## 约束是什么

**文档事实**：调用 HVM 的下载/加载类 API（以及 FlexLM license 查询）之前，SmarTest session 中必须已经**设置/加载了 device**。A = API（`DownloadTestflow`、`DownloadTestprogram`、`LoadTestflowSync`、`LoadTestprogramSync`、`GetFlexLMLicenseState`）；B = session 中已加载/已设置的 device；条件 = 调用该 API 之前。这是状态前提型（D2）约束。

**文档事实**：五页的 Dependency 逐字为：
- `GetFlexLMLicenseState`：*“A device is already loaded in the Smartest session.”*
- `DownloadTestflow`：*“A device is already set for the SmarTest session.”*
- `DownloadTestprogram`：*“A device is already set for SmarTest.”*
- `LoadTestflowSync`：*“A device is already set (loaded) for SmarTest.”*
- `LoadTestprogramSync`：*“A device is already loaded in SmarTest.”*

**文档事实**：这里的“device”是 SmarTest session 的 device 上下文，不是 testflow/testprogram 本身；这些 API 分别负责把 testflow、testprogram 或 setups 下载/加载到 tester。

## 在什么条件下成立

**文档事实**：适用于上述 5 条 HVM API。它们都通过 `SESSION_ID` 指定 SmarTest session。

**文档事实**：`GetFlexLMLicenseState` 页正文另有说明：*“It can be used anytime after the Smartest is started. It's generally used after receiving the DEVICE_CHANGE_COMPLETED event.”* 这与该页 Dependency 的“device 已加载”存在措辞张力：正文说启动后任意时刻可用，Dependency 却要求 device 已加载。本页按 Dependency 记录约束，并原样保留这处不一致。

**文档事实**：`DownloadTestflow` 还有一条次级前置：若没有指定 `TESTFLOW_NAME`，应先调用 `LoadTestflowSync` / `LoadTestprogramSync`，或者 SmarTest 中已经 pre-loaded 一个 testflow；若指定了 testflow name，则下载该 testflow 中指定的 setups。

**文档事实**：`DownloadTestprogram` 同样注明：若没有指定 test program，应先调用 `LoadTestprogramSync`，或者 SmarTest 中已经 pre-loaded 一个 test program。

**文档事实**：`LoadTestprogramSync` 的 alternative test program element value 必须位于当前 device directory 中（“The specified files must be in the current device directory.”）。这是“device 已加载”之上的附加路径条件。

**文档事实**：版本：`GetFlexLMLicenseState` Introduced in SmarTest 6.5.3；`LoadTestflowSync` 与 `LoadTestprogramSync` 为 6.5.2；`DownloadTestflow` 与 `DownloadTestprogram` 为 before SmarTest 6.3.2。

**推断**：该约束针对的是“device 上下文是否存在”，而不是“device 是否 online”或“test program 是否已下载”；文档把它们分在不同 API 的 Dependency 段，不能合并成同一条状态。

## 违反了会怎样

**文档事实**：`DownloadTestprogram` —— `PARAMETER_EXCEPTION` 中列有 *“No device has been installed, please change device.”*，Severity `RECOVERABLE`。

**文档事实**：`LoadTestflowSync` —— `ILLEGAL_OPERATION` 中列有 *“No device has been installed, please change device”*，Severity `RECOVERABLE`。

**文档事实**：`LoadTestprogramSync` —— `PARAMETER_EXCEPTION` 中列有 *“No device has been installed, please change device.”*，Severity `RECOVERABLE`。

**文档事实**：`DownloadTestflow` 的错误表列出的 `PARAMETER_EXCEPTION` 是 `TESTFLOW_NAME` 为空且没有 pre-loaded testflow；没有“no device”专门条目。`GetFlexLMLicenseState` 页没有错误表。因此这两条 API 在缺少 device 时的具体报错，`文档未覆盖`。

**文档事实**：所有相关页都采用统一返回机制：成功返回 SUCCESS，否则返回带 error code、description、severity 的 error object。

## 出处

- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.01.03_GetFlexLMLicenseState.htm`——Dependency “A device is already loaded in the Smartest session.”；正文 “anytime after the Smartest is started” 与 DEVICE_CHANGE_COMPLETED 用法说明；无错误表。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.19_DownloadTestflow.htm`——Dependency “A device is already set for the SmarTest session.”；未指定 TESTFLOW_NAME 时的前置与错误表。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm`——Dependency “A device is already set for SmarTest.”；`No device has been installed, please change device.` 错误；未指定 test program 时的前置。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.30_LoadTestflowSync.htm`——Dependency “A device is already set (loaded) for SmarTest.”；`No device has been installed, please change device` 错误。
- `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.31_LoadTestprogramSync.htm`——Dependency “A device is already loaded in SmarTest.”；`No device has been installed, please change device.` 错误；alternative elements 须在当前 device directory。

## 相关约束

- **文档事实**：HVM 的 session 类 API 另有“online session 正在运行”的独立状态前提，见 [[hvm-api-requires-online-session]]；本页 5 条 API 的 Dependency 只谈 device，未谈 online，两者不是同一条约束。
- **文档事实**：`DownloadTestflow` / `DownloadTestprogram` 在未指定名字时，要求先调用 `LoadTestflowSync` / `LoadTestprogramSync`，或已有 pre-loaded 对象；这是一条独立的顺序前置（D1），与“device 已加载”并列。
- **文档事实**：`GetFlexLMLicenseState` 页把 DEVICE_CHANGE_COMPLETED 事件列为常见调用时机；事件与 device 切换相关，但该页没有把事件写成硬前置。
