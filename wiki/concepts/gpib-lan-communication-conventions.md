---
type: concept
title: GPIB/LAN Communication Conventions（GPIB/LAN 通信记号约定）
tags: [concept, gpib, lan, handler, prober, srq, notation]
related:
  - "[[project]]"
sources:
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.04_Conventions_for_GPIB_LAN_communication.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.05.02.03_GPIB_communication_flow_for_Advantest_handlers.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.05.02.03.01_Handler_status_and_setup.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.05.02.03.02_Waiting_for_device_and_binning_device.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.05.02.03.03_Thermal_alarm.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.05.02.03.04_Status_query.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.05.02.03.05_Status_settings.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.13.01_LAN_communication_flow_for_OSAI_handlers.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.01.07.01_LAN_communication_flow_for_ASM_handlers.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.06.02.04.03_GPIB_communication_flow_for_TEL_probers.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.01.02.01_Principles_of_GPIB_communication.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.03.01_Communication_between_Equipment_and_System_controller.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# GPIB/LAN Communication Conventions（GPIB/LAN 通信记号约定）

> 这是读 handler/prober 驱动文档用的**记号法**，不是要发给设备的协议串。把 `0x..`、`<...>`、`|` 当字面量，或以为 LAN 链路上也有 SRQ，都会把驱动配置和排障方向带偏。

## 语法 / 参数

种子原文：

> The conventions in the table below are used in this chapter to describe GPIB/LAN communication:

| 记号 | 文档定义（逐字） | 读法 |
|---|---|---|
| `a_word:` | Defines an action name. | 动作名，如 `Lot start:`、`Bin device:`；是分段标题，不是命令串。 |
| `<a_word>` | Placeholder for a sub-action as defined later. | 后文才展开的子动作，如 `<lot start> \| <lot restart>`。 |
| `0x..` | Answer SRQ code from the handler, sent as hex value. | handler 返回的应答 SRQ 码（十六进制）；只用于 GPIB。 |
| `[0x..]` | An optional (ignored) answer SRQ code from the handler. | 可选且**被忽略**的应答 SRQ 码；不是必收项。 |
| `\|` | OR sign (for alternatives). | 二选一。 |
| `string` | A command or answer string. | 命令或应答串本身。 |
| `.` | An arbitrary character. | 单个任意字符。 |
| *Italic letters* | A placeholder for variables, such as binning, positions an so on.（`s` = site，`b` = binning data） | 变量占位符。 |
| `(...)` | A sub-expression. | 子表达式。 |
| `+` | The previous expression may be generated several times, but is generated at least once (1-n). | 前一个表达式重复 1–n 次。 |
| `*` | The previous expression may be generated several times, or it may not occur (0-n). | 前一个表达式重复 0–n 次。 |

种子另有一条关键限制：

> Note The SRQ related conventions are not available for the LAN communication.

即 `0x..` / `[0x..]` 这两条只属于 GPIB 侧。

## 是什么

**这是一层文档记号，不是线上协议。** 流程表通常三列：`Message from driver`、`Message from handler`、`Description`（prober 流程的最后一列有时叫 `Comments`）。前两列是线上字符串或 SRQ，第三列解释语义。**推断**：用一套紧凑的 EBNF 式记号，就能在同一章里描述各家 handler/prober 各不相同的命令序列，而不必为每种设备定义正式语法。

**动作名与子动作是两级结构。** `Handler status and setup` 先给动作清单：

```
The initiation actions are:

<communication test>

<check handler status>

<handler setup>
```

随后表里以 `Communication test:`、`Check handler status:`、`Handler setup:` 分段，段内才是真实字符串 `FR?`、`FRn`、`SRQMASK nn`。所以 `<a_word>` 是「后文才定义」的占位，`a_word:` 是「定义处」的分段标题；两者都不是要发送的内容。**常见错法**：把 `Communication test` 或 `Lot start` 当 GPIB 命令发出去——表里它们没有问号、没有参数，只是动作名。

**文档事实**：SRQ 相关记号只在 GPIB 侧有效，且方向是 handler → driver。定义写的是 `Answer SRQ code from the handler`。`Waiting for device and binning device` 的 lot start 段说明了实际交互：

> The handler sends the special SRQ.

> The driver asks for the SRQ kind.

> The handler returns a lot start or lot restart signal.

对应表里是 `0xC0` → `SRQKIND?` → `SRQKIND 02 | SRQKINGD 04`（原文如此，第二处拼作 `SRQKINGD`）。即 SRQ 由设备主动发起，驱动随后用查询命令取回 SRQ 码；`0x..` 是设备回来的那个码，不是驱动发出去的值。**错在哪**：把 SRQ 当成驱动可以主动发的命令，或驱动不去查 `SRQKIND?` 就直接等下一个动作，状态机就会错位。

**LAN 流程没有 SRQ 这一层。** 种子 Note 已明确 SRQ 相关约定不适用于 LAN；该章的 LAN 流程（OSAI、ASM）都是命令—回显—确认式，例如 OSAI 的 `n|START` → `n|START=OK`，ASM 的 `RUN` → `START RANGE` → `RESULT ...` → `ACK`，表中不出现 `0x..` 码。**错在哪**：把 GPIB 的「等 SRQ → 查 SRQKIND」状态机照搬到 LAN handler，会永远等不到服务请求。文档只否定了 SRQ 约定，**不能据此推断 LAN 完全没有异步事件**——文档未覆盖 LAN 的事件通知机制。

**`[0x..]` 是「可选且被忽略」，不是「必须收到」。** 定义同时用了 optional 和 ignored。TEL prober 的 GPIB 流程里可见成组写法 `[0x52|0x70|0x60|0x4c|0x48|0x62]0x46`：方括号内是可出现的若干 SRQ 码，方括号外的 `0x46` 才是要处理的那个。**错在哪**：为方括号里的码建等待分支，或对它们报错，都会把驱动卡在本该忽略的 SRQ 上。

**变量占位的斜体并不总是落实。** 约定说「Italic letters」是变量占位；但流程表里变量常以正体出现（如 Advantest 的 `FULLSITES n`），ASM 表里的 `x`、`y`、`stripID` 又确实是斜体。**推断**：读表时不能只靠斜体判断变量，应以该行 `Description` 的说明为准。

**`+` / `*` / `(...)` 只描述报文形状。** 它们表示重复次数和分组，不是线上字符。种子只给了定义，本章流程中没有可明确判定为 `+` / `*` 的实例（文档未覆盖实例）。

**同一字形在 LAN 报文里可能另有含义（推断）。** OSAI 的每条消息都带 `n|` 前缀（`n|SOL`、`n|TESTSITES=...`），若按 `|` = OR 去读会拆成两段，但它明显是整条消息的固定前缀；ASM 的 `RESULT r0 r1 r2 ... rn-1` 里的 `...` 是列表省略号，而不是 `.` 约定的「三个任意字符」。判断依据是上下文：OR 两侧通常是两个完整候选（如 `0x48 | 0x49`），而 `n|` 出现在每条消息上、`...` 出现在序列中间。**文档未覆盖** `n|` 前缀与 `...` 省略号在约定表中的定义。

## 典型用法

以 Advantest GPIB 的 lot 管理段为例，种子约定的实际使用如下（`02.09.01.03.06.01.05.02.03.02`）。文档先给动作结构：

```
<lot start> | <lot restart>

<wait for device>

<lot end> | <final lot end>
```

逐项读法：

- `<lot start> | <lot restart>` —— 两个子动作二选一，定义在后文；尖括号不是要发送的字符。
- `0xC0` —— `0x..`，handler 发来的十六进制 SRQ 码。
- `SRQKIND?` —— 驱动发出的查询命令串（`string`）；`?` 是这条命令本身的写法，不是约定表里的符号。
- `SRQKIND 02 | SRQKINGD 04` —— `|` 二选一，两种完整应答（对应 lot start 或 lot restart；原文第二处拼作 `SRQKINGD`，文档未逐码对应）。
- `FULLSITES n` —— 一条应答串；`n` 是变量位，含义看该行 Description（设备装载条件），不要照抄字母 `n`。
- `LOTORDER 0`、`FULLSITES?` —— 字面命令串。

LAN 侧对照（OSAI）：

```
handler → driver : n|SOL
driver  → handler: n|SOL=Lot_ID=1...
handler → driver : n|ASK_START=LotID:1...
driver  → handler: n|ASK_START=OK
```

同一套流程表格式，但没有 `0x..`；`n|` 与 `...` 的读法见上一节。

**建议的读法顺序**（建议，不是文档要求）：先看列头确定消息方向 → 把 `a_word:` 行当分段标题 → 展开 `<a_word>` 到后文定义 → GPIB 流程才检查 `0x..` / `[0x..]` → LAN 流程只按命令/回显/确认读，不套 SRQ。

## 和谁有关

- [[project]] —— 记号所在章节属于 02.09 Test Program Management 下的 Plug-In and Default Configuration Files / General Handler Driver、General Prober Driver；本 wiki 把 handler/prober 驱动资料归在 project 阶段。
- `ph_lot_start()`、`ph_lot_done()`、`ph_device_start()`、`ph_get_status()`、`ph_set_status()` —— 流程对应的驱动函数入口（02.09.01.03.08.01 / 02.09.01.03.08.04）；本 wiki 暂无独立 object 页。
- `PROB_HND_CALL()` —— Advantest GPIB 通信流程页的 Related information（02.07.04.01.168）；暂无独立页。
- GPIB 物理/网关层 —— `02.09.01.03.01.02`：E2078A GPIB 卡或 E7032A/E5810A LAN-to-GPIB 网关；这是链路层，与本页的记号层是两件事。
- 设备接口总览 —— `02.09.01.03.01`：GPIO、GPIB、LAN (TCP/IP) 三种接口。

## 版本

- 种子 `Functional changes`：**Introduced in SmarTest 7.0.4**；**SmarTest 7.2.3: LAN supported**。
- `02.09.01.03.01` 的接口总述给同一组版本（7.0.4 引入，7.2.3 支持 LAN）。
- 各 handler/prober 流程页的引入版本不同（Advantest GPIB flow 7.2.3、OSAI 7.5.0、ASM 7.5.3），那是流程内容的版本，不是记号表本身的版本。
- 本 wiki 面向 SmarTest 7.10.3；本页按文档整理，未在机台上验证。

## 出处

- `02.09.01.03.06.01.04_Conventions_for_GPIB_LAN_communication.htm` —— 种子：11 条记号定义、SRQ/LAN Note、版本。
- `02.09.01.03.06.01.05.02.03_GPIB_communication_flow_for_Advantest_handlers.htm` —— 说明流程表语法引用本页。
- `02.09.01.03.06.01.05.02.03.01_Handler_status_and_setup.htm` —— `<a_word>` 动作清单与 `a_word:` 分段实例（`FR?` / `FRn` / `SRQMASK nn`）。
- `02.09.01.03.06.01.05.02.03.02_Waiting_for_device_and_binning_device.htm` —— `0xC0` → `SRQKIND?` → `SRQKIND 02 | SRQKINGD 04` 的 SRQ 交互、`FULLSITES n`。
- `02.09.01.03.06.01.05.02.03.03_Thermal_alarm.htm` —— `0x48 | 0x49` 热报警 SRQ 与动作名清单。
- `02.09.01.03.06.01.05.02.03.04_Status_query.htm` —— 变长应答字段的写法。
- `02.09.01.03.06.01.05.02.03.05_Status_settings.htm` —— `SETTINGOK | SETTINGNG`、`ACMCLEARED | SETTINGNG` 等二选一实例。
- `02.09.01.03.06.01.13.01_LAN_communication_flow_for_OSAI_handlers.htm` —— LAN 的 `n|...` 消息格式，无 SRQ。
- `02.09.01.03.06.01.07.01_LAN_communication_flow_for_ASM_handlers.htm` —— `RUN` / `START RANGE` / `RESULT` / `ACK`，`x` / `y` 斜体占位，`...` 省略。
- `02.09.01.03.06.02.04.03_GPIB_communication_flow_for_TEL_probers.htm` —— `[0x52|0x70|0x60|0x4c|0x48|0x62]0x46` 的方括号 SRQ 码用法。
- `02.09.01.03.01.02.01_Principles_of_GPIB_communication.htm` —— GPIB 是基于消息的接口。
- `02.09.01.03.01_Communication_between_Equipment_and_System_controller.htm` —— GPIO/GPIB/LAN 三种接口与版本。
- 注：同一篇 `Conventions for GPIB/LAN communication` 另投放于 `02.09.01.03.06.02.03`，内容相同，属跨章重复投放，不另计证据。
