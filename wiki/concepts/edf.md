---
type: concept
title: Event Data Logging Format（EDF，事件数据日志格式）
tags: [concept, data-logging, edf, event-record, binary-format]
related:
  - "[[results]]"
  - "[[event-formatter]]"
  - "[[data-retrieval-library]]"
  - "[[data-logging-profiles]]"
  - "[[timestamp-attr-type]]"
  - "[[edl-file]]"
sources:
  - 02_System_reference/02.10_Data_Logging/02.10.01.06_Event_Data_Logging_Format__EDF.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.01_EDF_data_organization.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.02_EDF_data_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03_Event_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.04_Creating_your_own_custom_events_with_the_DCL_library.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05_Attribute_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.01.01_Introduction.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.01.02_Event_concept.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.01.03_How_event_data_logging_works.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.02_Data_Logging_Profiles.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.03_Time_Stamps.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.11.03.08.01_IssueEDLEvent.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Event Data Logging Format（EDF，事件数据日志格式）

> EDF 不是一份按固定偏移切开的文本日志，而是「按事件追加、由长度字段自定界」的二进制记录流。
> 把它当文本读、或假设每条事件字段固定，是最典型的读错方式；反过来，若不知道属性会随事件类型和
> flag 变化，就会在产生端误以为「开了日志就一定有某个数据」。

## 语法 / 参数

EDF 没有命令行式语法；它的「语法」就是二进制记录布局。两层记录同构：

| 记录层 | header | body |
|---|---|---|
| event record | Record Length（4 字节）+ Event Type（2 字节） | attribute record 列表 |
| attribute record | Record Length（4 字节）+ Attribute Type（2 字节） | 该属性的数据 |

两个长度字段的作用相同——让读取者能跳到下一条记录：

> The Record Length element is a field four bytes long that holds the length of the event record body. This is needed to find the beginning of the next event record.

> The Record Length element is a field four bytes long that holds the length of the attribute record body. This is needed to find the beginning of the next attribute record in the event record body.

两个类型字段决定 body 怎么解释：

> The Event Type element is a field two bytes long that holds the symbolic name of the event as defined in the header file dcl_drl.h.

> The Attribute Type element is a field two bytes long that holds the type of the attribute, for example, DeviceAttrType.

**文档事实**：字节序为 little-endian——「little-endian byte order is used, that is, the least significant byte is stored first, which is the native Intel x86 byte order」（`02.10.01.06.01`）。

## 是什么

**先说明材料边界**：EDF 的种子页只有标题和子话题清单，语料里**没有**一句
「EDF is …」式的定义句。下面的事实来自它的父级 Event Data Logging Concepts 和子话题
（data organization / event types / attribute types），不是从种子页正文读出的。

**1. 事件是日志的基本单位。** 生产测试被 application model 分成一层层大小任务，事件概念把
每个任务都当成一个 event：

> In the event concept, each such task (be it high- or low-level) is regarded as one event.

> In the event concept, every piece of such data is called an attribute.

因此一条 EDF 记录对应「发生了一件事」，例如 test program 开始、一个 test suite 被执行、
一个器件被 binning（`02.10.01.06.03`）；事件可粗到 application model level 的起止，也可细到
「一个器件执行一次 test function」。

**2. 流 = 按发生顺序追加的事件记录序列。** 记录不是批量攒起来再写，而是事件一发生就写：

> Whenever an event occurs during the production test, an event record is immediately written to the data log stream. The data log stream thus holds the event records in the order in which the events occurred.

> Whenever a new event occurs during the execution of a production test, a new event record (which holds the complete data for that event) is written to the data log stream. The data log stream thus consists of a series of event records.

**推断**：既然是按发生顺序的追加流、且没有全流目录，任何「跳到第 N 个事件」的读取都必须沿
Record Length 走一遍前面的记录；随机访问要靠额外建索引，文档没有提供这种索引。

**3. 记录是自定界的，结构随事件类型变化。** 两层记录的 header 都同时给「类型」和「body 长度」，
body 前不需要分隔符：

> The body section consists of a list of attribute records. These attribute records hold all the data that comes with the event. The number and the types of attribute records depend on the type of the event.

**为什么这样设计（文档事实 + 推断）**：事件类型多、每类带的属性不同（`02.10.01.06.03` 列了 22 类事件，
`02.10.01.06.05` 列了 70 余种属性），不可能用一张固定表。类型码给语义、长度码给边界，读取器遇到
不认识的类型可以整段跳过，不必解析。**错用**：按固定字节偏移或按分隔符切记录，一旦遇到不同事件类型
或可变长属性（如失败 cycle 列表）就会错位，后面全部读错。

**4. 属性不是「必有」，也不保证唯一。** 事件类型页明确说，列出的属性只有在以下条件成立时才出现：

> The required data is available.
>
> The test suite flags that trigger the output of that data are set.

而且同一属性可能重复：

> Some attributes may also appear more than once. For example, a TestEventType event can have many FailingCycleAttrType attributes.

**错用**：写读取器时假设每条测试事件都有某个 attribute、或每种 attribute 只有一条，会在
抽样/未开对应 test suite flag 的生产日志上崩溃或漏读。反过来，配置端若期待某数据却没开 flag，
EDF 里就是没有——这不是格式丢数据。哪些 flag/采样生效由 data logging profile 决定（`02.10.01.02`）。

**5. 二进制是为性能，类型码的含义在头文件里。** 文档给的理由：

> For performance reasons, the data log information is written to the data log stream in a binary format. This allows fast and compact data logging.

**文档事实**：事件类型与属性类型的符号名定义在 `/opt/hp93000/soc/com/include/dcl_drl.h`；日志里存的是
两字节类型码，不是字符串。**推断**：读日志的程序必须使用与该日志版本匹配的 `dcl_drl.h`；拿错版本
头文件，类型码会被解释成另一种属性。日志数据最终以 C 数据类型提供（`02.10.01.01.01`），无需再解析文本。

**6. 写与读分属两个库。** Event Data Logger 由两个主库组成：

> The Event Data Logger consists of two main libraries, the Data Collection Library (DCL) and the Data Retrieval Library (DRL). The DCL Library provides an API to create all events logged to the event data log stream.

预定义事件由系统在测试过程中隐式产生；预定义事件不够用时，才用 DCL 造 custom event
（`02.10.01.06.04`）。读侧统一走 DRL，它运行在 Linux 上（`02.10.01.06.01`）。

**7. 与 EDL、GDF 的关系。** **文档事实**：EDL 即 event data log——「This API generates the EDL
(event data log) events for the specified SmarTest session.」（`IssueEDLEvent`）。**推断**：EDF 是
这条 EDL 事件流的二进制格式名；语料没有一句把「EDF」与「EDL 文件」显式等同。另据
`02.10.01.01.01`，event data logging「co-exists with earlier provided data logging mechanisms which
produce GDF output」——**推断**：GDF 是更早的输出格式，不能拿 EDF 的记录布局去读 GDF。

字段级细节（两层记录的完整布局）、各数据类型的宽度与值域，分别留给 `edf-data-organization` 和
`edf-data-types`，本页不展开。

## 典型用法

**读取（文档推荐路线）**：不要手写 parser，用 DRL 读取 data log stream 或已保存的日志文件，DRL 负责
把事件记录拆成 C 数据类型；Event Formatter / Line Formatter 就是建在 DRL 上的工具
（`02.10.01.01.03`）。**建议**：只有 DRL 不可用的离线场景才自己解析。

**手写解析的示意（伪代码，非文档示例）**——关键是「先读长度再读 body」和「小端」：

```
open stream
while not EOF:
    rec_len, event_type = read(4 bytes), read(2 bytes)   # little-endian
    body = read(rec_len)                                # 事件 body
    while body not exhausted:
        attr_len, attr_type = read(4 bytes), read(2 bytes)
        attr_data = read(attr_len)
        dispatch(attr_type, attr_data)                  # 类型码查 dcl_drl.h
```

**产生端**：正常测试不需要写代码，预定义事件随执行产生；要记录预定义事件表达不了的数据时，用 DCL
建 event 后 `DCLStart` / `DCLLogEvent` / `DCLStop`（`02.10.01.06.04`）。**建议**：自定义事件也遵守
「事件 + 属性」模型，不要往属性 body 里塞未分类型的大块数据。

## 和谁有关

- **[[results]]** —— 本阶段的总流程：`log_events_enable`、test suite flags、Datalog Control 选
  EDL/STDF/text 输出；这些决定 EDF 流是否产生、哪些属性存在。
- **[[data-retrieval-library]]** —— 官方读取 API（`drl.h`），EDF 的使用入口。
- **[[event-formatter]]** —— 把 EDF 事件流落成人读报告的工具，建在 DRL 之上。
- **[[data-logging-profiles]]** —— 用 flag 组合与采样控制「记什么」，是 EDF 内容的产生侧开关，
  不属于格式本身。
- **[[timestamp-attr-type]]** —— 每条事件都带时间戳；所有事件都有 time stamp，test method 还可用
  `START_TIMER` / `STOP_TIMER` / `LOG_TIMER` 产生带 tag 的 action event（`02.10.01.03`）。
- **[[edl-file]]** —— data logging 架构/文件层面的入口；EDL 文件名与 EDF 格式名的对应关系文档未明说。
- `edf-data-organization`、`edf-data-types` —— 本页的两篇细化页（记录布局、字段类型）。

## 版本

- EDF 的 data organization / data types / event types / attribute types 各页均写
  `Introduced before SmarTest 6.3.2`；EDF 种子索引页本身没有 `Functional changes` 段。
- **SmarTest 7.2.0：字节序改为 little-endian**（`02.10.01.06.01`、`02.10.01.06.02`）。**推断**：
  7.2.0 之前的日志不能按现在的小端约定硬读；跨版本解析必须先确认日志产生版本。
- 时间戳函数 `START_TIMER` / `STOP_TIMER` / `LOG_TIMER` 引入于 **SmarTest 6.5.3**（`02.10.01.03`）。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.10.01.06_Event_Data_Logging_Format__EDF.htm` —— 种子；仅标题与 5 个子话题索引，无定义句。
- `02.10.01.06.01_EDF_data_organization.htm` —— 流的构成、两层记录 header/body、长度字段、二进制理由、little-endian、DRL 入口。
- `02.10.01.06.02_EDF_data_types.htm` —— 字段数据类型与 little-endian 说明（细节见 types 页）。
- `02.10.01.06.03_Event_types.htm` —— 事件类型清单、属性随事件类型/数据可用性/flag 变化、同属性可重复。
- `02.10.01.06.04_Creating_your_own_custom_events_with_the_DCL_library.htm` —— DCL/DRL 分工、custom event 的产生方式。
- `02.10.01.06.05_Attribute_types.htm` —— attribute record 与事件类型的关系、属性类型清单。
- `02.10.01.01.01_Introduction.htm` —— 事件日志特性、C 数据类型、与 GDF 并存。
- `02.10.01.01.02_Event_concept.htm` —— task 即 event、attribute 的定义。
- `02.10.01.01.03_How_event_data_logging_works.htm` —— 立即写流、按发生顺序、向订阅者转发、DRL 角色。
- `02.10.01.02_Data_Logging_Profiles.htm` —— profile/flag 控制记录内容。
- `02.10.01.03_Time_Stamps.htm` —— 所有事件带时间戳、三个 timer 函数。
- `02.09.01.11.03.08.01_IssueEDLEvent.htm` —— EDL = event data log 的原文说法。
