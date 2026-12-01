---
type: concept
title: Command Reference（Firmware 命令参考的组织与语法约定）
tags: [concept, firmware, command, syntax, query, setup]
related:
  - "[[project]]"
  - "[[dscp]]"
  - "[[fw-task]]"
  - "[[site-focus-required-before-command]]"
  - "[[pin-config-locked-during-test]]"
  - "[[level]]"
  - "[[timing]]"
  - "[[pattern]]"
  - "[[pin]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06_Command_Reference.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01_Introduction_to_firmware_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.01_V93000_Firmware_Overview.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.02_Firmware_view.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.03_Executing_commands_in_a_shell_window_using_the_hpt_utility.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.04_System_preparation_by_firmware_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.05_Site_dependent_firmware_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.06_Syntax_of_the_firmware_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02_Commands_in_alphabetical_order.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02_List_of_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03_Pin_configuration_setup_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.01_Concepts_of_Configuration_setup.htm
  - 02_System_reference/02.06_Command_Reference/02.06.04_Routing_Setup_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05_Level_Setup_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.05_Data_Organization_of_Fixed_Levels.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06_Timing_Setup_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01_Concepts_of_timing_setup.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07_Vector_Setup_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.06_Overview_of_firmware_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.06.01_Low_level_and_high_level__edit__commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.08_Relays_and_Control_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.09_AC_Testing_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.10_DC_Measurement_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.11_Test_Result_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.12_Utility_Line_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.13_Commands_for_the_TMU_per_pin.htm
  - 02_System_reference/02.06_Command_Reference/02.06.14_Commands_for_Processing_Results_of_Source_Synchronous_Testing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.15_Commands_for_the_protocol_engine_per_pin.htm
  - 02_System_reference/02.06_Command_Reference/02.06.16_Commands_for_jitter_injection.htm
  - 02_System_reference/02.06_Command_Reference/02.06.17_Commands_for_PRBS_per_pin_tests_and_loopback_tests.htm
  - 02_System_reference/02.06_Command_Reference/02.06.18_Calibration_and_Attributes_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.03.04_Storing_and_Retrieving_Binary_Data.htm
  - 02_System_reference/02.06_Command_Reference/02.06.01.03.05_Using_the_Trace_Function.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Command Reference（Firmware 命令参考的组织与语法约定）

> 把命令参考当成「按字母抄命令」的清单，最容易踩三个坑：把 `?` 查询当成写命令的装饰、把
> optional 与 extra 参数的空逗号记反、把各章重复出现的命令当成不同命令。它实际是一套
> **两层索引**（字母序命令条目 + setup 领域章）加一套**位置参数语法**。

## 语法 / 参数

firmware command 的通用语法约定（不是某一条命令的参数表）：

| 约定 | 含义 |
|---|---|
| 4 字母 mnemonic | 每条命令的名字，如 `FTSM`、`DSCP`。 |
| `?` 后缀 | 查询变体，读取当前设置；与写命令成对出现，但并非每条都有。 |
| 位置参数 | 逗号分隔，参数由**位置**而非名字识别。 |
| `{...}` | 必选（mandatory）参数；花括号本身不属于调用。 |
| `[...]` | 可选（optional）或附加（extra）参数；方括号本身不属于调用。 |
| `[... ,]` / `[, ...]` | extra 参数，用于版本兼容。 |
| `(...)` | tester resource（pin/port/channel）值列表；**属于调用**，即使只有一项也要写。 |
| `"..."` | 变量字符串（variable string）；常量关键字（keyword）反而**不加引号**。 |
| `\|` | 互斥枚举（exclusive OR）。 |
| `$` 前缀 | 让命令以二进制模式返回数据（Firmware view）。 |
| `;` | 同一行输入多条命令时的分隔符（Firmware view）。 |

**文档事实**，命令与查询的关系：

> Every firmware command is represented by a 4 letter mnemonic. Most firmware commands come in two variants, a command proper which serves to write data to the test system, and a query which serves to retrieve the current settings of these data. The query is identified by a question mark after the mnemonic. Observe that some commands can only be used as a query, and that some have no associated query.

**文档事实**，参数是位置参数：

> The command parameters are positional parameters, that is, they are identified by their position in a comma separated list which follows the mnemonic. There are three types of parameters, mandatory, optional, and extra parameters. Both optional and extra parameters can be omitted. If they are, the current value of the parameter is (usually) retained.

**文档事实**，optional 与 extra 的差别就在逗号：

> The comma before an optional parameter must be entered in the call even if the parameter is omitted. In contrast, if an extra parameter is omitted, then the comma before it (or after it if it comes first in the parameter list) must also be omitted. Extra parameters serve to maintain downward compatibility when a new parameter is added to a command.

**文档事实**，括号/花括号属于语法语言，圆括号属于命令语言：

> Both braces and brackets are part of the syntax language and must be omitted in the actual command calls. In contrast, parentheses are part of the command language and must be specified in the call whenever they occur in the general syntax description.

原文给出的 `FTSM` 语法与正确调用（`02.06.01.06`）：

```
FTSM {SET|CLEAR}, [run_to], [mask_before], [mask_after] [,(ref_port)]

FTSM SET,,25,50
FTSM SET,55,,,(port1)
FTSM?
```

第一条调用里 `run_to` 省略但保留了它前面的逗号；第三条把 extra 参数 `ref_port` 省略，连同它前面的逗号一起省掉。

## 是什么

### 两层索引：字母序定义一次，领域章重新组合

**文档事实**：`02.06.02` 是全部命令的字母序清单，每条命令描述固定包含：

> This chapter contains all commands in alphabetical order. Each command description contains the following information: a short description, the syntax, the parameters, applications of the command, errors, warnings, examples.

并且：

> Note that errors and warnings are not present for all commands.

`02.06.03`–`02.06.18` 则是按 setup 领域组织的章。**文档事实**（取自各章目录）：这些章统一采用
「`Concepts of ...`（原理）+ `List of ... commands`（命令清单）」两段式；少数章在两者之间再加
overview / how-to（如 `02.06.15`、`02.06.17`）。**推断**：因此领域章不是第二套命令定义，而是
「先讲这个 setup 对象的概念，再列出会用到哪些命令」，命令条目的正文仍回到字母序章。

**语料事实**：同一条命令会在多个章重复投放，内容相同。例如 `DSCP, DSCP?` 同时出现在字母序
（`02.06.02.02.90`）、pin configuration（`02.06.03.02.13`）、routing（`02.06.04.02.01`）、
timing（`02.06.06.02.10`）和 Setup and Result Tools（`02.08.04.34.02.02.10`）中；通用语法页
也在 `02.06.01.06` 与 `02.06.02.01` 各投放一次。**错在哪**：按链接数或章内出现次数统计命令会
重复计数；引用时要以命令条目本身为准，而不是「它在几章里出现过」。

### 写命令与查询是同一命令的两个变体

`?` 不是可选装饰。**文档事实**：写变体把数据写入测试系统，查询变体读取当前设置；有的命令只能
查询（如 `CHER?`、`CHFA?`），有的没有查询。**推断**：调试时先发写命令、再用同一 mnemonic 的
查询回读，是核对「省略的可选参数是否保留了当前值」的唯一文档化手段；因为省略 optional / extra
参数时，原值通常被保留。

### 值列表必须用圆括号包住

**文档事实**：resource 参数常接受逗号分隔的值列表；为了让这些逗号与外层参数分隔逗号可区分，
必须把值列表放进圆括号：

> Note that the parentheses must be entered even if the list contains only one item. This use of parentheses has been generalized so that tester resources must be enclosed by them even if the respective parameter accepts only one pin or port.

**文档事实**，关键字与变量字符串的引号规则相反：

> Constants (keywords) must be specified without quotes. This is in contrast to variable strings, which have to be enclosed by quotes.

**错在哪**：把 `SET` 写成 `"SET"`、把 label 名不加引号、把单 pin 写成 `pin1` 而不是 `(pin1)`，
都会改变命令的解析，而不是「风格问题」。

### 命令的三种执行通道，以及推荐的选择层级

**文档事实**，`02.06.01` 列出三种下发方式：

> issue firmware commands using the /opt/hp93000/soc/pws/bin/hpt or /opt/hp93000/soc/fw/bin/hpt utility.

> include firmware commands within test methods (with the FW_TASK API).

> issue firmware commands directly in the SmarTest Work Center's Firmware view.

两个 hpt 版本主要差别在二进制数据的回复格式（`02.06.01.03.04`）。Firmware view 另有两条规则：
`$` 前缀让回复按 ASCII `1`/`0` 显示二进制，多条命令用 `;` 分隔；但

> The Firmware view does not support downloading binary data to the tester.

**文档事实**，命令不是首选接口：

> ...it is recommended to use instead SmartRDI Testmethod API when possible, and in that order, and only work with firmware commands if none of these meets your need.

**错在哪**：把 firmware command 当作日常测试的开发接口，会绕开文档推荐的 SmartRDI / Testmethod
API 层级；firmware 应留给它们覆盖不到的低层控制（原文举的例是 `CHFA?`、`CHER?` 这类 pin 级结果查询）。

### 命令生效的前提：site focus、DSCP 重置、测试运行中

**文档事实**，查询只报告当前 focus 的 site：

> Any firmware queries report setup and results for the site currently in focus only.

site-dependent 命令必须先设 focus：

> This topic lists the firmware commands, which make use of the site focus. That means you have to set the site focus before you can execute the command.

**文档事实**，`DSCP` 会清掉已有 setup：

> When you execute DSCP, all sequencer instructions and all existing sets are reset to the power-on defaults.

**文档事实**，测试运行期间不接受 pin configuration 更改：

> The firmware does not accept any configuration changes while a test is running.

**错在哪**：多 site 下不确认 focus 就查询，会看到别的 site 的 setup/结果；在建好的工程上重发
`DSCP`，会把 parameter sets 和 sequencer 指令一起打回开机默认值。

### 领域章覆盖哪些 setup 领域

**文档事实**（各章标题与引文）：

| 分类号 | 领域 | 章内特征 |
|---|---|---|
| `02.06.01` | 引论：firmware overview、Firmware view、hpt、system preparation、site focus、语法 | 先读这一章 |
| `02.06.02` | 全部命令的字母序清单 + 通用语法 | 命令条目正文的 canonical 位置 |
| `02.06.03` | Pin configuration setup | `Concepts of Configuration setup` + 命令清单 |
| `02.06.04` | Routing setup（`DSCP`、`SRPR`、`UDRS`） | concepts + list |
| `02.06.05` | Level setup | concepts + list；fixed 与 equation-based 并存 |
| `02.06.06` | Timing setup | concepts + list；含 fixed timing 子页 |
| `02.06.07` | Vector setup（label、sequencer 指令、vector 下载） | concepts + list；再分 low level / edit 命令 |
| `02.06.08` | Relays and control（connect / disconnect、DPS 控制） | 按功能分段 |
| `02.06.09` | AC testing | concepts + list |
| `02.06.10` | DC measurement | concepts + list |
| `02.06.11` | Test result | concepts + list；分 global / Error Map / subsidiary |
| `02.06.12` | Utility line | `Accessing Utility Lines` + list |
| `02.06.13` | TMU per pin | concepts + list |
| `02.06.14` | Source-synchronous 结果处理 | concepts + list |
| `02.06.15` | Protocol engine per pin | overview + how-to + list |
| `02.06.16` | Jitter injection | principles + list |
| `02.06.17` | PRBS per pin / loopback | overview + how-to + list |
| `02.06.18` | Calibration and attributes | concepts + list |

**文档事实**：`02.06.03` 是 setup 的起点——「Configuring pins is the first step you must take when
preparing a test. It is impossible to define level, timing, or vector parameters without the pin
configuration.」**推断**：这也解释了章序为什么是 pin → routing → level → timing → vector。

**文档事实**，vector 领域章内部还按复杂度分层：

> ...there are low level commands that modify or affect one area type, but do not change the other one in any way, and there are high level commands, the so-called edit commands, which combine the functions of several low level commands and modify both area types in a synchronized way.

并且大多数 edit 命令要求先用 `TSTL` 把对应 label 置为编辑状态。**错在哪**：把 edit 命令当 low
level 命令混用，会同时改动 sequencer area 与 vector area，超出只想改一侧的预期。

## 典型用法

查一条不熟悉的命令的阅读顺序（**建议**，不是文档规定的强制流程）：

1. 先在 `02.06.02.02` 按 mnemonic 找到字母序条目，把它当作唯一正文。
2. 读 `Parameters`：确认每个位置是 mandatory / optional / extra，尤其注意省略时逗号保不保留。
3. 需要背景时再回到对应领域章的 `Concepts of ...`，理解这条命令改的是哪个 setup 对象。
4. 下发后用同 mnemonic 的 `?` 查询回读当前值。

文档自带的 `FTSM` 读法可以作为模板：

```
FTSM {SET|CLEAR}, [run_to], [mask_before], [mask_after] [,(ref_port)]

FTSM SET,,25,50      # 第 2 个位置省略，但保留逗号
FTSM SET,55,,,(port1) # 前三个可选位置省略，extra 的 ref_port 带逗号给出
FTSM?                 # 查询；可能的回复形如 FTSM SET,55,,,(port1)
```

**推断**：查询回复本身也是位置参数串，所以可以用「回复里逗号的位置」反推哪些参数被保留、哪些
被清空；原文示例里 `FTSM?` 返回 `FTSM CLEAR,,,`，就是把其余位置一并省略的形态。

## 和谁有关

- **[[project]]** —— 建工程时的 setup 顺序、`DSCP` 的 parameter set 上限、以及各 setup 组件的文件组织。
- **[[pin]] / [[level]] / [[timing]] / [[pattern]]** —— 对应的 setup 领域章（`02.06.03`/`05`/`06`/`07`）在 stage 页里的操作流程；具体命令条目的语法/参数看这些 stage 下的 object 页（如 [[dfpn]]、[[conf]]、[[ctxt]]、[[eqfs]]、[[eqsp]]、[[svlr]]、[[timing-equation-set]]、[[sequencer]]）。
- **[[dscp]]** —— `DSCP` 的语法与 parameter set 默认值/上限。
- **[[fw-task]]** —— 在 test method 内嵌 firmware 命令的 L2 API。
- **[[site-focus-required-before-command]]** —— site-dependent 命令与 setup/query focus 的约束。
- **[[pin-config-locked-during-test]]** —— 测试运行期间 pin configuration 不可改。
- **[[equation-based-level-setup]]** —— level 章里 fixed 与 equation-based 两种做法；fixed level setup 自 SmarTest 7.4.1T 停止支持。
- **[[results]] / [[utility-lines]] / [[connect]] / [[disconnect]]** —— `02.06.11`/`12`/`08` 对应的结果、utility line、继电器控制领域。
- **[[mapping-level]] / [[mapping-timing]] / [[mapping-pattern]]** —— 同一批 L1 命令在 GUI/文件/各层的对应关系。

## 版本

- **Firmware view**：Introduced in SmarTest 6.5.2（`02.06.01.02`）。
- **Site dependent firmware commands** 清单：Introduced in SmarTest 7.2.2（`02.06.01.05`）。
- **V93000 Firmware Overview**、**Pin configuration setup commands**、**vector 的 low level / edit 命令**均写 Introduced before SmarTest 6.3.2。
- Pin configuration 章的增量：`DFPR` / `UDPR` 于 SmarTest 6.5.2 新增，`PSSL` 于 SmarTest 7.2.1 新增（`02.06.03.01.01` 的 Functional changes）。
- **文档未覆盖**：种子章 `02.06_Command_Reference` 与通用语法页 `02.06.01.06` 没有 Functional changes 段，未给出各自引入版本。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.06_Command_Reference.htm` —— 章索引：18 个子章、firmware 作为最后手段的推荐顺序、查询只报告 focus site。
- `02.06.01_Introduction_to_firmware_commands.htm` —— firmware 命令的三种下发方式与本章组织。
- `02.06.01.01_V93000_Firmware_Overview.htm` —— MCD 如何把 firmware 命令转成硬件动作。
- `02.06.01.02_Firmware_view.htm` —— Firmware view 的 `$` 前缀、`;` 分隔、不能下载二进制。
- `02.06.01.03_Executing_commands_in_a_shell_window_using_the_hpt_utility.htm` —— pws-hpt / fw-hpt 两种版本。
- `02.06.01.04_System_preparation_by_firmware_commands.htm` —— `DSCP` 的 parameter set 默认值与重置行为。
- `02.06.01.05_Site_dependent_firmware_commands.htm` —— site focus 要求与逐命令表。
- `02.06.01.06_Syntax_of_the_firmware_commands.htm` —— 4 字母 mnemonic、命令/查询、位置参数、括号与引号规则、`FTSM` 示例。
- `02.06.02_Commands_in_alphabetical_order.htm` —— 字母序章的组织、命令描述包含的信息、`>`/`<` 记号。
- `02.06.02.02_List_of_commands.htm` —— 全部命令条目的索引。
- `02.06.03_Pin_configuration_setup_commands.htm` —— pin configuration 的命令分组与「测试运行中不改配置」。
- `02.06.03.01_Concepts_of_Configuration_setup.htm` —— pin configuration 的概念子页结构。
- `02.06.04_Routing_Setup_Commands.htm` —— routing 领域章（`DSCP` / `SRPR` / `UDRS`）。
- `02.06.05_Level_Setup_Commands.htm` —— level 领域章：fixed 与 equation-based 并存。
- `02.06.05.01.05_Data_Organization_of_Fixed_Levels.htm` —— fixed level setup 与 7.4.1T 停止支持的 Note。
- `02.06.06_Timing_Setup_Commands.htm` —— timing 领域章的范围。
- `02.06.06.01_Concepts_of_timing_setup.htm` —— timing 概念子页结构（含 fixed timing）。
- `02.06.07_Vector_Setup_Commands.htm` —— vector setup 的 label 定义。
- `02.06.07.01.06_Overview_of_firmware_commands.htm` —— vector 命令按功能与复杂度分组。
- `02.06.07.01.06.01_Low_level_and_high_level__edit__commands.htm` —— low level 与 edit 命令的差别、`TSTL` 前提。
- `02.06.08_Relays_and_Control_Commands.htm` —— 继电器与 connect/disconnect 控制。
- `02.06.09_AC_Testing_Commands.htm` / `02.06.10_DC_Measurement_Commands.htm` —— AC / DC 测量章。
- `02.06.11_Test_Result_Commands.htm` —— 结果章的三类命令分组。
- `02.06.12_Utility_Line_Commands.htm` —— utility line 命令与电气特性。
- `02.06.13_Commands_for_the_TMU_per_pin.htm` —— TMU per pin 章。
- `02.06.14_Commands_for_Processing_Results_of_Source_Synchronous_Testing.htm` —— source-synchronous 结果处理。
- `02.06.15_Commands_for_the_protocol_engine_per_pin.htm` —— protocol engine 章（overview + how-to + list）。
- `02.06.16_Commands_for_jitter_injection.htm` —— jitter injection 章。
- `02.06.17_Commands_for_PRBS_per_pin_tests_and_loopback_tests.htm` —— PRBS / loopback 章。
- `02.06.18_Calibration_and_Attributes_Commands.htm` —— calibration / attributes 章。
- `02.06.01.03.04_Storing_and_Retrieving_Binary_Data.htm` —— pws-hpt 与 fw-hpt 的二进制回复差异。
- `02.06.01.03.05_Using_the_Trace_Function.htm` —— hpt 的 MCDLog trace 与 `NOOP` 标记。
