---
type: error
title: FlexLM 许可证错误码（-1 至 -26）
tags: [error, license, flexlm, flexnet, license-server]
related:
  - "[[model-file]]"
  - "[[error-model-file-rejected-at-startup]]"
sources:
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09_Error_handling.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.06.09.01_FLEXlm_license_error_messages.htm
  - 02_System_reference/02.04_Model_File_and_Licensing/02.04.06.09.03_Using_the_FLEXlm_debug_log.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# FlexLM 许可证错误码（-1 至 -26）

> 症状页：运行 device tests 时，SmarTest 或 license server 报出 FlexNet/FLEXlm 的数字错误码，需要按码对号。

## 症状

`02.04.05.09` 把 licensing 报错分成三类（逐字）：

> FlexNet licensing errors
> These are either license server, license client, or license file errors. FlexNet provides error messages that can help guide you in diagnosing the problem.

`02.04.06.09.01` 说明同一数字码在 FLEXlm 与 FLEXnet 下含义相同：

> Note that FLEXlm and FLEXnet errors with the same numerical code are identical.

该页给出「some of the more common」错误码表，逐行照录如下：

| Error Code | FLEXlm License Error Description |
|---|---|
| -1 | Cannot find license file. |
| -2 | Invalid license file syntax. |
| -3 | No server for this feature. |
| -4 | Licensed number of users already reached. |
| -5 | No such feature exists. |
| -8 | Invalid (inconsistent) license key or signature. The license key/signature and data for the feature do not match. This usually happens when a license file has been altered. |
| -9 | Invalid host. The hostid of this system does not match the hostid specified in the license file. |
| -10 | Feature has expired. |
| -11 | Invalid date format in license file. |
| -13 | No SERVER lines in license file. |
| -14 | Cannot find SERVER host name in network database. The lookup for the host name on the SERVER line in then license file failed. This often happens when the host file, or NIS, or DNS is incorrect. Workaround: Use IP address (for example, 123.456.789.123) instead |
| -15 | Cannot connect to license server. The server (lmgrd) has not been started yet, or the wrong port@host or license file is being used |
| -16 | Cannot read data from license server |
| -18 | License server does not support this feature |
| -21 | Reports FLEXlm license version |
| -26 | Request for more licenses than this feature supports |

出现时机：文档将这些归为运行 device tests 时可见的 error message（`02.04.05.09`）；表中未逐条标注触发时机。

## 可能原因

文档只给每码一句 description，没有另列「原因」段。以下分组是本页对描述的归纳（**推断，非原文**）：

- **license file 本身**：`-1` 找不到文件；`-2` 语法无效；`-11` 日期格式无效；`-13` 没有 SERVER 行。
- **license server / 网络**：`-3` 该 feature 无 server；`-15` 连不上 server（lmgrd 未启动、port@host 或 license file 不对）；`-16` 读不到 server 数据；`-18` server 不支持该 feature。
- **授权数量 / 期限**：`-4` 并发用户数已满；`-5` 无此 feature；`-10` feature 过期；`-26` 请求数超出该 feature 支持数。
- **key/signature 与主机绑定**：`-8` key/signature 与 feature 数据不匹配（通常因 license file 被改过）；`-9` 本机 hostid 与 license file 中的 hostid 不一致。
- **信息性**：`-21` 报告 FLEXlm license 版本。

## 排查步骤

文档给出的检查手段（非逐码步骤）：

1. **按数字码查表**：在 `02.04.06.09.01` 的表中找到对应 description；同码在 FLEXlm/FLEXnet 下一致。
2. **license server 问题看 debug log**（`02.04.06.09.03`）：
   > In case of problems with the license server, the status and error messages of the FLEXlm debug log will be useful.
   > When starting the license server (lmgrd), you can direct any lmgrd text output into a debug log, so you can examine the log if a problem arises.
3. **查完整列表**：本表只是常见项；完整列表见 FLEXnet Licensing End User Guide 的 Appendix E，debug log 消息见该 Guide 的 Appendix G（`02.04.06.09.01`、`02.04.06.09.03`）。

逐码的排查顺序、检查命令：**文档未覆盖**。

## 解决 / 绕过

- 文档只对 `-14` 给出 workaround（原文）：
  > Workaround: Use IP address (for example, 123.456.789.123) instead
- 其余各码的修复步骤（补 license、改 server、修 host 文件等）在本节所引文档中：**文档未覆盖**。本页不补写。

## 适用边界

- `02.04.05.09`、`02.04.06.09.01`、`02.04.06.09.03` 的 `Functional changes` 均为 `Introduced before SmarTest 6.3.2`；本 wiki 面向 7.10.3，在适用范围内。
- 表中是「some of the more common」错误码，不是完整清单；完整清单在外部 Guide 的 Appendix E（文档指向 Advantest Web Site）。
- debug log 针对 **license server** 侧；文档没有说明 client 侧另有独立日志。
- 文档未给出版本、卡型与各错误码的对应限制。

## 出处

- `02_System_reference/02.04_Model_File_and_Licensing/02.04.05.09_Error_handling.htm` —— 种子页；licensing 报错的三类划分、指向本表与 debug log 的入口。
- `02_System_reference/02.04_Model_File_and_Licensing/02.04.06.09.01_FLEXlm_license_error_messages.htm` —— 错误码表原文、同码一致说明、`-14` workaround、Appendix E 指引。
- `02_System_reference/02.04_Model_File_and_Licensing/02.04.06.09.03_Using_the_FLEXlm_debug_log.htm` —— lmgrd debug log 的用途与捕获方式、Appendix G 指引。

## 相关

- model file 与 licensing 的整体位置：[[model-file]]
- model file 自身的 license number error（required/acquired/missing，不是 FLEXlm 数字码）：[[error-model-file-rejected-at-startup]]
