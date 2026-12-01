---
type: error
title: 启动时 model file 被拒（model file / IOCHANNEL 错误）
tags: [error, model-file, startup, iochannel, license]
related:
  - "[[model-file]]"
  - "[[report-window]]"
  - "[[error-flexlm-license-codes]]"
sources:
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09_Error_handling.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01_Model_file_error_messages.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01.01_Parser_syntax_error.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01.02_Feature_dependency_error.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01.03_Hardware_error.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01.04_License_number_error.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 启动时 model file 被拒（model file / IOCHANNEL 错误）

> 症状页：启动 SmarTest、装载 model file 时弹出 model file error 或 IOCHANNEL error，SmarTest 起不来；先在下面四类里对号。

## 症状

`02.04.05.09.01` 说明这些报错也叫 IOCHANNEL error messages，共四类（逐字）：

> Model file error messages, also called IOCHANNEL error messages, belong to one of four types:
> parser syntax error
> feature dependency error
> hardware compatibility error
> license number error

四类的表现并不相同：

- **Parser syntax error**（`02.04.05.09.01.01`）：
  > If a required feature is not defined in the model file - if the entry is left blank - a parser syntax error message will be displayed and SmarTest will not start.
- **Feature dependency error**（`02.04.05.09.01.02`）：
  > If incompatible features are detected, a model file error window will be displayed and SmarTest will not start.
- **Hardware error**（`02.04.05.09.01.03`）：报错出现在 report window，
  > The error message, which will appear in the report window, tells you specifically which installed hardware is incompatible with your request.
- **License number error**（`02.04.05.09.01.04`）：**不阻止启动**，系统降级运行：
  > When a license number error occurs the license check-out process for that type is canceled. All licenses of that type, for example, all speed licenses, are returned to the server, and the system starts with reduced capabilities.

license number error 的报错内容是 required / acquired / missing 计数，文档示例（逐字）：

```
License type | Required | Acquired | Missing
-------------------------------+----------+------------+------------
Digital_E7945_0_50Mbps | 32 | 14( 7) | 18
Digital_E7945_50_100Mbps | 32 | 14( 7) | 18
Digital_Shared_mem_32_64MB | 32 | 14( 0) | 18
```

## 可能原因

- **Parser syntax error**：model file 的语法或 mandatory settings 不对；某个 required feature 在文件里为空（`02.04.05.09.01.01`）。
  > A parser syntax error indicates that the model file does not have the correct syntax and mandatory settings.
  文档举例：`Speed` 是 mandatory，`differential` 是 optional。
- **Feature dependency error**：model file 中的参数彼此不兼容（`02.04.05.09.01.02`）。示例原因是 timing bundle：
  > Since the same timing bundle configuration must be used for all channels in a model file, a feature dependency error will occur if different timing bundle configurations are entered in the model file.
- **Hardware error**（`02.04.05.09.01.03`）：
  > A hardware error indicates one of three possible problems: the requested hardware is not present, the wrong hardware is installed, or the model file contains an incorrect hardware description.
- **License number error**（`02.04.05.09.01.04`）：
  > License availability may be affected by several factors:
  > Licenses have been checked out for use elsewhere.
  > Not enough licenses were purchased for your addressed tests.
  > The license server is not running.
  > A problem with the network connection to the license server.

## 排查步骤

- **Parser syntax error**（`02.04.05.09.01.01` 的 Procedure）：找出 model file 中错误语法或未定义参数 → 改正并保存 → 重启 SmarTest。
- **Feature dependency error**（`02.04.05.09.01.02` 的 Procedure）：
  > Examine the IOCHANNEL parameters in the model file to identify where an inconsistency exists between hardware, speed, memory, and timing bundle parameters.
  然后重新填写并保存 → 重启 SmarTest。
- **Hardware error**（`02.04.05.09.01.03`）：先读 report window 的消息，文档说明消息会区分三种情况——
  > If the hardware is incompatible, the message names the installed hardware versus the requested hardware.
  > If the capabilities or speed are insufficient, the message says how much memory or speed you need.
  > If hardware is missing, the message says which hardware is missing and which hardware needs to be installed.
- **License number error**（`02.04.05.09.01.04`）：看消息里的 required / acquired / missing；Acquired 括号内数字表示通过 device specific licensing（DSL）取得的 license，Missing 表示缺的标准 InstaPin license。文档未给逐条检查命令。

## 解决 / 绕过

- **Parser syntax error**：改正语法、保存 model file、重启 SmarTest（`02.04.05.09.01.01`）。
- **Feature dependency error**：重新填入正确信息、保存、重启 SmarTest（`02.04.05.09.01.02`）。
- **Hardware error**（`02.04.05.09.01.03` 的 Procedure，三选一）：
  > Change the description in the IOCHANNEL or CARD_CONFIGURATION section of the model file.
  > Replace the hardware (if the wrong hardware is installed).
  > Install the correct hardware (if the hardware is missing).
  改过 model file 就保存。
- **License number error**（`02.04.05.09.01.04` 的 Procedure，四选一）：改 model license 缩小测试规模（消息会说明可用数量）→ 等 license 释放 → 购买更多 license → 若是 server/网络问题则修硬件或连接。
- 四类之外的通用修复手段：**文档未覆盖**。

## 适用边界

- 四个子页与 `02.04.05.09`、`02.04.05.09.01` 的 `Functional changes` 均为 `Introduced before SmarTest 6.3.2`，本 wiki 面向 7.10.3。
- **Hardware error 不适用于 offline mode**（`02.04.05.09.01.03`）：
  > Hardware errors do not apply in offline mode. Offline mode is a simulation mode and accepts all hardware assignments.
  文档另提醒：offline 下保留的 hardware settings 转到 online 可能出问题——
  > User-defined parameters are accepted automatically in offline mode, but are checked against actual hardware parameters in online mode.
- **License number error 不停机**，只降级；`02.04.05.09.01.04` 的 Functional changes 记 `SmarTest 7.0.1: Report window lists the number of licenses acquired through device specific licensing (DSL)`；DSL 未启用时只显示括号外第一个数字。
- **本页与 FlexLM 数字错误码不同**：本页是 model file 装载期的四类错误，license number error 报计数而非 `-1`/`-15` 这类 FlexLM 码；后者见 [[error-flexlm-license-codes]]。
- 文档未给出这四类错误的具体报错字符串模板或错误码。

## 出处

- `02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09_Error_handling.htm` —— 种子页；model file errors 与 FlexNet 的划分、指向子页。
- `02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01_Model_file_error_messages.htm` —— IOCHANNEL error 的四种类型定义。
- `02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01.01_Parser_syntax_error.htm` —— mandatory/optional feature、空白项导致不启动、三步修复。
- `02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01.02_Feature_dependency_error.htm` —— 参数不兼容、IOCHANNEL 检查、timing bundle 示例。
- `02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01.03_Hardware_error.htm` —— report window 消息、三种 hardware 问题、offline mode 边界。
- `02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09.01.04_License_number_error.htm` —— required/acquired/missing、降级运行、DSL 括号数字、示例表。

## 相关

- model file 的语法、编辑与硬件段落：[[model-file]]
- hardware error 消息所在的 report window：[[report-window]]
- FlexLM/FLEXnet 数字错误码（license file、server、hostid 等）：[[error-flexlm-license-codes]]
