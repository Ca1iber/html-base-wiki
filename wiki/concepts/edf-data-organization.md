---
type: concept
title: EDF Data Organization（EDF 数据组织：事件流 / 事件记录 / 属性记录）
tags: [concept, edf, edl, event, attribute, record, site, datalog]
related:
  - "[[results]]"
  - "[[mapping-results]]"
  - "[[data-retrieval-library]]"
  - "[[edl-file]]"
  - "[[event-formatter]]"
  - "[[smartest-data-formatter]]"
  - "[[data-logging-profiles]]"
  - "[[timestamp-attr-type]]"
  - "[[controlling-multiple-sites]]"
  - "[[stdf]]"
sources:
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.01_EDF_data_organization.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.01.02_Event_concept.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.01.03_How_event_data_logging_works.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.04_Data_Retrieval_Library.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.04.02.17_DRLEventMask.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.05.01_Recommended_implementation_structure.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.02_EDF_data_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03_Event_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03.06_BinReachedEventType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03.12_TestEventType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03.14_TestFlowStartEventType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03.15_TestFunctionEndEventType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03.16_TestFunctionStartEventType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03.19_TestSuiteEndEventType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.03.20_TestSuiteStartEventType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05_Attribute_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.02_AppModelLevelAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.49_SiteIdAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.50_SiteSetAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.63_TestSuiteListAttrType.htm
  - 03_Use_cases_and_application_papers/03.14_Application_Papers/03.14.10.04_The_V93000_Data_Logging_Architecture.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# EDF Data Organization（EDF 数据组织）

> 把 EDL 当成一张固定表、按固定偏移读，或按「每个 site 一个文件」去找数据，都会读错：
> 它是按事件发生顺序追加的二进制事件流，层与层之间靠 length 字段跳转；一条事件记录带哪些属性，
> 取决于事件类型、数据是否可得和测试套件标志；site 只是属性里的值，不是流的分区。

## 语法 / 参数

本概念没有命令语法；可直接引用的是记录与字段的结构。**文档事实**（`02.10.01.06.01`）：

| 记录 | 头部 | 体 |
|---|---|---|
| 事件记录（event record） | `Record Length`（4 字节，事件记录**体**的长度）+ `Event Type`（2 字节，事件类型；符号名定义在 `dcl_drl.h`） | 一组属性记录 |
| 属性记录（attribute record） | `Record Length`（4 字节，属性记录**体**的长度）+ `Attribute Type`（2 字节，如 `DeviceAttrType`） | 按属性类型解释的数据 |

> The Record Length element is a field four bytes long that holds the length of the event record body. This is needed to find the beginning of the next event record.

> The Record Length element is a field four bytes long that holds the length of the attribute record body. This is needed to find the beginning of the next attribute record in the event record body.

> The Event Type element is a field two bytes long that holds the symbolic name of the event as defined in the header file dcl_drl.h.

> The Attribute Type element is a field two bytes long that holds the type of the attribute, for example, DeviceAttrType.

**文档事实**：字节序为 little-endian（最低有效字节在前，Intel x86 原生序）；事件与属性类型定义在 `/opt/hp93000/soc/com/include/dcl_drl.h`。数值类型（`char` / `short` / `int` / `real` / `string` 等）的宽度见 `edf-data-types`，本页不重复。

**文档差异（照录，不自行改）**：`DeviceAttrType` 是 `02.10.01.06.01` 原文举的例子；`02.10.01.06.05` 的属性类型总表里没有这个确切名字，只有 `DeviceIdAttrType`、`DeviceDirectoryAttrType` 等。

## 是什么

**文档事实**：这些组织信息是给「编写访问 data log stream 的自建 data logging 工具」用的背景（`02.10.01.06.01`）：

> This section describes how event and attribute data is organized. This background information is helpful for writing your own data logging tools that access the data stored in the data log stream.

### 三层：流 → 事件记录 → 属性记录

**文档事实**：一次生产测试运行中，每发生一个新事件，就向 data log stream 写入一条新的事件记录；整条流因此是一串事件记录：

> Whenever a new event occurs during the execution of a production test, a new event record (which holds the complete data for that event) is written to the data log stream. The data log stream thus consists of a series of event records. As every event is characterized by a number of attributes, every event record contains a set of attribute records.

**文档事实**：事件记录是属性记录的容器，属性记录才是真正的信息容器（应用论文 `03.14.10.04`）：

> Event records themselves are containers for attribute records. The attribute records, such as value result attributes or time stamp attributes, are the actual information containers.

**文档事实**：写入是追加且按时间顺序的；记录一写入就转发给已注册的读端：

> Whenever an event occurs during the production test, an event record is immediately written to the data log stream. The data log stream thus holds the event records in the order in which the events occurred.

> As soon as an event record has been written to the data log stream, it is forwarded to clients that have registered to receive data logging events.

**文档事实**：之所以用二进制而不是文本，是为了性能和紧凑：

> For performance reasons, the data log information is written to the data log stream in a binary format. This allows fast and compact data logging.

**为什么用「类型 + 长度」头**：这不是随意的格式选择。论文说明，头里的类型和长度使新事件类型、新属性类型可以加进格式而不破坏已有客户端——客户端遇到不认识的记录就按长度跳过：

> Event records and attribute records consist of a header with type and length information and a body carrying the binary-encoded data. This format allows the introduction of new event and attribute types without interfering with the implementation of a client; the client will just skip unknown event and attribute records.

由此得到读法的核心（**推断**，直接由结构推出）：文档只给出「按记录长度走到下一条」的方式，没有描述可依赖的全局索引或固定槽位；从第一条记录起，用「头长 + Record Length（体长）」走到下一条，逐层下钻。事件体里再逐条属性记录同样处理。

**「块」在文档里的位置**：`02.10.01.06.01` 没有把 block 定义成流与事件记录之间的独立层级。文档出现 block 的地方是属性体内部的重复字段组：

- `TestSuiteListAttrType` 的 `count` 字段「determines how often the block formed by the following four fields is repeated」——块重复次数由显式 count 给出（`02.10.01.06.05.63`）。
- `SiteSetAttrType` 的 site 号列表没有 count 字段：「One number for each site in the list, the number of sites is implicitly specified by the length field.」——块大小由外层长度隐式给出（`02.10.01.06.05.50`）。
- `TestSuiteEndEventType` 的属性「once for each site that was involved in the test suite execution」——同一组属性按 site 重复（`02.10.01.06.03.19`）。

**推断**：因此一个属性体既可能是定长值，也可能是「count 控制的重复块」或「长度控制的重复块」；读块必须先拿到 count 或外层长度，不能按固定条数取。

### 事件类型决定属性集合

**文档事实**：属性记录的**数量和类型**不是固定的，而是由事件类型决定：

> The number and the types of attribute records depend on the type of the event.

**文档事实**：即使同一事件类型，也不是每次都有全部属性——数据不可得或测试套件标志没打开时，属性不出现；某些属性还会重复：

> Note that attributes of some of the listed types will only appear with the event if: The required data is available. The test suite flags that trigger the output of that data are set.

> Some attributes may also appear more than once. For example, a TestEventType event can have many FailingCycleAttrType attributes.

**文档事实**：`TestEventType` 明写属性顺序不作保证：

> The attributes appear in unspecific order.

**推断（错在哪）**：若按位置取属性（「第 3 个属性是 pass/fail」），遇到属性缺失、重复或顺序变化就会把值配到错的语义上。正确做法是先看事件类型，再按属性类型查找；不知道的类型按长度跳过。文档只对 `TestEventType` 明写顺序不确定；其它事件类型没有承诺顺序，也不应依赖。

### 事件按执行任务分层，而不是一张平表

**文档事实**：事件的概念来自 application model 的任务层次：每个任务——无论高层还是低层——都算一个事件：

> In order to understand the event concept, it is important to remember that every production test run consists of a series of individually executed tasks. The application model imposes a hierarchical level structure onto the production test and also on the tasks. Thus, there are high-level tasks (like the start of an application model level), and low-level tasks (like the execution of one test function for one device). Each task forms one step in the execution of a production test.

> In the event concept, each such task (be it high- or low-level) is regarded as one event.

> The event concept allows a production test run to be fully logged by listing every event occurrence together with all data necessary to fully describe the event. In the event concept, every piece of such data is called an attribute.

**文档事实**：事件类型就是按这个执行层次命名的，包括 `AppModelLevelStart/End/Loop`、`TestProgramStart/End`、`TestFlowStart/End`、`TestSuiteStart/End`、`TestFunctionStart/End`、`Test`、`BinReached`、`UserProcedure`、`Action`、`Assignment` 等（`02.10.01.06.03`）。`AppModelLevelAttrType` 的 level 类型为 `DRLUserAppLevel`、`DRLWaferAppLevel`、`DRLDeviceAppLevel`、`DRLPauseAppLevel`（`02.10.01.06.05.02`）。

**文档事实**：事件类型与属性类型的命名不是随意的——文档说明类型名按其描述的事件/数据命名（`02.10.01.06.03`）。

**推断**：所以事件流记录的是「执行到了哪一步」，不是「每个测试一行结果」。要重建一次测试的上下文，必须顺着事件类型之间的层次关系看，而不能只筛 `TestEventType`。

**术语**：参考文档的章节名是 EDF（Event Data Logging Format）；应用论文把记录编码称为 EDL（Event Data Log）格式，并说 `DataCollection file` 与 `EDL file` 在实践中同义（`03.14.10.04`）。本页用「data log stream / EDL 流」指承载这些记录的运行时流，用「EDL / DataCollection 文件」指其可保存的离线形式。

### site、device 与测试/事件的关系

site 不是流的分区，而是属性里的值；而且**不同层级的事件用不同的 site 表达方式**。**文档事实**：

| 事件 | site 相关属性 | 文档原文/含义 |
|---|---|---|
| `TestSuiteStartEventType` | `SiteSetAttrType`（一个 site 列表） | 「Holds a list of all sites which are involved in the test suite execution.」 |
| `TestFunctionStartEventType` / `TestFunctionEndEventType` | `SiteIdAttrType` | 事件「executed for one of the sites involved in the test」 |
| `TestEventType` | `SiteIdAttrType` | 每个 individual test 的执行；7.1.3 起带 `SiteIdAttrType` |
| `BinReachedEventType` | `SiteIdAttrType` | 「Holds the ID of the site for which the tested device was binned.」 |
| `TestSuiteEndEventType` | `SiteIdAttrType`（逐 site 重复） | 属性「once for each site that was involved in the test suite execution」 |

**文档事实**：site 编号从 1 开始——`SiteIdAttrType` 的 `site_no` 写「Site number (ID), the first site is site number 1」（`02.10.01.06.05.49`）。`SiteSetAttrType` 是「a list of sites」，一个 site 一个号，个数由长度字段隐式给出（`02.10.01.06.05.50`）。

**文档事实**：device 身份和 site 身份是两个属性，不要混用。`TestFlowStartEventType` 带的是 `DeviceIdAttrType`，它「contains information about how the device stream is organized (wafer or package) and, in the case of a wafer test, holds the die position」（`02.10.01.06.03.14`）。

**文档事实**：事件掩码按**事件类型**索引，不是按 site：

> The event of type <EventType> is masked if the member event_mask[<EventType>] is not zero; it is unmasked if event_mask[<EventType>] is zero.

（`02.10.01.04.02.17`）

**推断（错在哪）**：若想只看某个 site，事件掩码帮不上忙——它是事件类型过滤器。必须读事件、再用 `SiteIdAttrType`（单 site）或 `SiteSetAttrType`（多 site）筛。也不要期待「每个 site 一段连续记录」：流按时间追加，多个 site 的事件会交错；`TestSuiteEndEventType` 更是在**一条事件记录里**按 site 重复同一组属性，只取第一组就会丢其它 site。后一点是从「once for each site」推出的读法，文档没有给出逐字节示例。

### 常见误解与后果（推断汇总）

- **按固定偏移/固定槽位解析**：记录长度、属性数量、属性类型都随事件变化，下一步会错位，之后整条流读串。必须用 `Record Length` 跳转。
- **假设属性齐全**：测试套件标志（如 per-pin、value 输出）没开时，相应属性不写；只看某条记录就断言「这个测试没有结果」是错的。
- **假设属性顺序固定**：`TestEventType` 明写 unspecified；应按类型查找。
- **假设 site 是文件或流的分区**：EDF 没有 per-site 流；用 SiteId / SiteSet 过滤。
- **假设时间戳在记录头**：头只有长度和类型；时间戳是 `TimeStampAttrType` 属性，不是每条事件都必有（见 [[timestamp-attr-type]]）。
- **手写解析器而不使用 DRL**：little-endian、对齐、未知类型跳过都由 DRL 处理；论文还警告，formatter 期待事件以一定顺序和内容出现，直接构造/写坏事件流可能让 formatter 崩溃并丢数据。

## 典型用法

**文档事实**：写自己的读取程序时，文档推荐的结构是（`02.10.01.05.01`）：

1. `DRLStart` 初始化；
2. `DRLSetEventMask` 设事件掩码（按事件类型选择要读的事件）；
3. 检查循环反复调用 `DRLEventAvailable`；
4. 有事件时 `DRLGetNextUnmaskedEvent`，再用 `DRLEventGetType` 取事件类型；
5. 按事件类型分派处理，用 `DRLEventGetAttribute` 逐条读属性（属性条数可用 `DRLEventGetNoOfAttributes`）；
6. `DRLStop` 结束。

**文档事实**：DRL 还能把完整 data log stream 保存成文件，之后用同样的方式做离线分析；`DRL` 只在 Linux 上运行（`02.10.01.01.03`、`02.10.01.04`）。

**推断**：若为了理解格式而手写遍历，骨架如下。偏移 `6 = 4（Record Length）+ 2（类型）` 是按文档字段宽度相加得到的，文档没有给 padding/对齐规则；实际读取请优先用 DRL，不要把它当成受支持的解析器。

```
# 推断：按字段宽度写出的结构骨架，不是文档提供的代码
pos = 0
while pos < len(stream):
    n    = le32(stream[pos:pos+4])        # Record Length：事件体长度
    t    = le16(stream[pos+4:pos+6])      # Event Type
    body = stream[pos+6:pos+6+n]
    apos = 0
    while apos < len(body):
        m     = le32(body[apos:apos+4])   # Record Length：属性体长度
        at    = le16(body[apos+4:apos+6]) # Attribute Type
        adata = body[apos+6:apos+6+m]
        # 按 at 解释 adata；未知类型直接跳过 m 字节
        apos += 6 + m
    pos += 6 + n
```

**建议**：处理 site 时，不要把「流」和「site」建立一一对应；先按事件类型重建层次（program → flow → suite → function → test），再在每条事件上用 SiteId/SiteSet 归到 site。**这是读法建议，不是文档规定的 API 用法。**

## 和谁有关

- **[[results]]** —— 本页所属阶段：EDL / STDF 数据日志、Event Formatter、Datalog Control 的入口都在那里；本页只讲底层记录如何组织。
- **[[mapping-results]]** —— 把「写 data log stream / 读 EDL / 生成 STDF」映射到 GUI、L1、L2、L3；本页是其中一条链路的格式原理。
- `edf` —— EDF 的总述页（尚未建）；本页不重复 EDF 的整体定义。
- `edf-data-types` —— 字段的数值类型与宽度；本页只讲记录层次与 site 语义。
- **[[data-retrieval-library]]** —— 官方读取接口：`DRLStart` / `DRLEventAvailable` / `DRLGetNextUnmaskedEvent` / `DRLEventGetAttribute` 等；只在 Linux 运行，头文件 `/opt/hp93000/soc/com/include/drl.h`。
- **[[event-formatter]]** —— 基于 DRL 的 report 格式化工具，是事件流的消费者之一。
- **[[smartest-data-formatter]]**、**[[stdf]]** —— 把 EDL 转成 STDF；论文指出 STDF 映射不全，EDL 才是 93000 特有数据的最终来源（`03.14.10.04`）。
- **[[data-logging-profiles]]** —— 决定哪些数据被记录（系统/测试流程/测试套件标志与 profile），因而直接决定事件里哪些属性会出现。
- **[[edl-file]]** —— DataCollection / EDL 文件与数据日志架构论文的对象页；本页与其同用 `03.14.10.04`，但本页只取记录组织这一段。
- **[[timestamp-attr-type]]** —— 例子：时间戳是属性记录，不属于事件记录头。
- **[[controlling-multiple-sites]]** —— site 的状态与编号背景；EDF 里的 `SiteIdAttrType` 就是那个 site 号，从 1 开始。

## 版本

- **文档事实**：`02.10.01.06.01` 的 `Functional changes` 写 `Introduced before SmarTest 6.3.2`；`SmarTest 7.2.0: Changed byte order to little-endian`。
- **文档事实**：`TestEventType` 在 `SmarTest 7.1.3` 增加 `TestSuiteNameAttrType` 和 `SiteIdAttrType`（`required by hidden data logging`）；`TestFunctionEndEventType` 在 `SmarTest 7.1.4` 增加这两个属性（`02.10.01.06.03.12`、`02.10.01.06.03.15`）。
- **论文（较早）**：`03.14.10.04` 描述 event stream / DCL / DRL 架构，并把 data logging profiles 称为 “introduced with SmarTest 6.2”，把 event stream server（ESS）说成将从 SmarTest 6.2 起替代文件实现。**推断**：论文写于 6.2 前后。本页只引用它的结构原理（流、记录、头/体、向前兼容），不把其中的文件实现细节（单文件、临时目录、ESS）当作 7.10.3 的现状；7.10.3 的参考文档只说 “data log stream”，未说明底层是文件还是服务。
- 本 wiki 面向 SmarTest 7.10.3；本页按文档整理，未在机台上验证。
- **文档未覆盖**：EDF/EDL 的精确引入版本（只写 “before 6.3.2”）；记录头是否存在 padding/对齐；block 是否有独立层级（文档只在属性体里提 block）；是否支持按 lot/wafer/site 切分文件（论文反而把「单个持续增长的文件」列为已知缺点）。

## 出处

- `02.10.01.06.01_EDF_data_organization.htm` —— 种子：事件记录 / 属性记录的 header + body 结构、长度字段用途、二进制原因、little-endian、DRL 与 `dcl_drl.h`。
- `02.10.01.01.02_Event_concept.htm` —— 事件 = application model 任务层次中的一步；属性是描述事件的数据。
- `02.10.01.01.03_How_event_data_logging_works.htm` —— 事件记录按发生顺序写入流、立即转发给订阅客户端、DRL 读取/保存离线流。
- `02.10.01.04_Data_Retrieval_Library.htm` —— DRL 是 data log stream 的 API，可读事件记录并解码属性。
- `02.10.01.04.02.17_DRLEventMask.htm` —— 事件掩码按 `event_mask[<EventType>]` 索引，是事件类型过滤而非 site 过滤。
- `02.10.01.05.01_Recommended_implementation_structure.htm` —— 推荐的 DRL 读取结构：Start / SetEventMask / EventAvailable / GetNextUnmaskedEvent / GetType / 属性处理 / Stop。
- `02.10.01.06.02_EDF_data_types.htm` —— EDL 数值类型与 little-endian（7.2.0）。
- `02.10.01.06.03_Event_types.htm` —— 事件类型总览；属性是否出现取决于数据可得性与测试套件标志；属性可重复。
- `02.10.01.06.03.06_BinReachedEventType.htm` —— 每次 device binning 一个事件，带被 bin 的 site ID。
- `02.10.01.06.03.12_TestEventType.htm` —— 每个 individual test 执行一个事件；属性顺序 unspecified；7.1.3 增加 SiteId。
- `02.10.01.06.03.14_TestFlowStartEventType.htm` —— DeviceId 区分 wafer/package 与 die 位置（device 身份，不是 site）。
- `02.10.01.06.03.15_TestFunctionEndEventType.htm` —— 每个参与 site 的 test function 结束事件；带 SiteId。
- `02.10.01.06.03.16_TestFunctionStartEventType.htm` —— 每个参与 site 的 test function 执行事件；带 SiteId。
- `02.10.01.06.03.19_TestSuiteEndEventType.htm` —— test suite 结束时属性按参与 site 逐个记录。
- `02.10.01.06.03.20_TestSuiteStartEventType.htm` —— suite 开始时用 SiteSet 列出所有参与 site。
- `02.10.01.06.05_Attribute_types.htm` —— 属性记录总览；属性数量/类型随事件类型变化；DRL 提供对应数据类型。
- `02.10.01.06.05.02_AppModelLevelAttrType.htm` —— application model level 的四种类型（User/Wafer/Device/Pause）。
- `02.10.01.06.05.49_SiteIdAttrType.htm` —— site 号，第一个 site 为 1。
- `02.10.01.06.05.50_SiteSetAttrType.htm` —— site 列表，site 个数由 length 隐式给出。
- `02.10.01.06.05.63_TestSuiteListAttrType.htm` —— count + 四字段重复 block 的结构例子。
- `03.14.10.04_The_V93000_Data_Logging_Architecture.htm` —— 应用论文：event stream、事件/属性记录容器关系、类型+长度头的向前兼容、DataCollection/EDL 文件同义、STDF 是 EDL 的损失性映射、错误事件流可能使 formatter 崩溃。
