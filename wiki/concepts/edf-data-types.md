---
type: concept
title: EDF Data Types（EDF 数据类型：宽度、字节序与字段对应）
tags: [concept, edf, data-type, little-endian, binary, precision]
related:
  - "[[edf]]"
  - "[[edf-data-organization]]"
  - "[[data-retrieval-library]]"
  - "[[timestamp-attr-type]]"
  - "[[stdf]]"
  - "[[event-formatter]]"
  - "[[mapping-results]]"
sources:
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.02_EDF_data_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.01_EDF_data_organization.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05_Attribute_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.07_CycleAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.09_DeviceIdAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.10_ErrorMapAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.11_ErrorOverviewAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.13_FailingCycleAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.15_GenericDataFieldAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.19_LevelsAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.23_MeasuredRangeAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.46_ShmooTestAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.49_SiteIdAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.50_SiteSetAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.54_TestConditionAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.65_TimeStampAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.67_UIDAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.69_ValueResultAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.06.05.72_VectorResultAttrType_VectorResultLongNameAttrType.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.04.02_DRL_data_types.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.04.02.12_DRLCycleNumber.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.04.02.99_DRLTimeStampAttr.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.04.02.105_DRLVectorResultAttr.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.01.01_Introduction.htm
  - 02_System_reference/02.10_Data_Logging/02.10.01.01.03_How_event_data_logging_works.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# EDF Data Types（EDF 数据类型：宽度、字节序与字段对应）

> EDF 的字段宽度是写死在格式里的，不是本机 C 的 `sizeof`。按 ABI 的 `long`/`double`
> 去猜宽度、把 `char` 当无符号、或把字符串当定长，都会从第一个出错的字段起连锁错位；
> 反过来，属性表里出现的 `double`、`long` 又不在类型表里，必须先弄清它们的来源再写解析器。

## 语法 / 参数

种子页给出的就是一张封闭的类型表。**文档事实**，原文：

> The table below describes the data types used for event data logging.
>
> Little-endian byte order is used; the least significant byte is stored first.

| Type | Description（逐字） |
|---|---|
| `char` | one-byte signed integer |
| `short` | two-byte signed integer |
| `int` | four-byte signed integer |
| `long long` | eight-byte signed integer |
| `unsigned char` | one-byte unsigned integer |
| `unsigned short` | two-byte unsigned integer |
| `unsigned int` | four-byte unsigned integer |
| `real` | eight-byte floating point number in the IEEE 754 format |
| `string` | null-terminated string |

表里没有 `long`、`float`、`bool`、`unsigned long long`，也没有「定长字符串 / 字符数组」。
这不是省略——**文档事实**：这就是事件数据日志使用的全部类型。

## 是什么

**1. 这是一份「线上字节」契约，不是 C ABI 的转载。** 九个类型每个都写明固定宽度（1/2/4/8 字节），
没有任何「取决于平台」的类型；多字节字段一律 little-endian。**推断**：固定宽度意味着解析与产生平台的
C ABI 无关，因此不能按本机的 `sizeof(long)`、`sizeof(int)` 读——C 的 `long` 宽度本身随 ABI 变。

**2. 为什么要这套类型。** **文档事实**（`02.10.01.01.01`）：日志以二进制写，读出来直接就是 C 数据类型：

> Logged data is available in C data types. This allows for immediate further processing; no additional parsing of output data is necessary.

**推断**：类型名刻意沿用 C 的基本类型名，正是为了「读出来即可用」；但「名字像 C」不等于
「宽度随 C 编译器」。两者冲突时，以宽度表为准。

**3. 编码与精度**（宽度取自表；括号内值域是本页按位宽计算，非文档原句）：

- `char` 1 字节有符号：−128…127。`unsigned char`：0…255。
- `short` 2 字节有符号：−32,768…32,767。`unsigned short`：0…65,535。
- `int` 4 字节有符号：−2,147,483,648…2,147,483,647。`unsigned int`：0…4,294,967,295。
- `long long` 8 字节有符号：约 ±9.22×10¹⁸。
- `real` 8 字节 IEEE 754（即 binary64）：约 15–17 位有效十进制数字；**推断**：整数仅在 |n| ≤ 2⁵³
  时可精确表示，超过后相邻可表示整数间隔大于 1。
- `string` 以 NUL 结尾、不存长度；字符编码文档未说明（**文档未覆盖**）。

**4. 和事件字段的对应。** 两层记录的头部字段也是按这套类型定义的：`Record Length` 是 4 字节
（`int`），`Event Type` / `Attribute Type` 是 2 字节（`short`）——这与 `02.10.01.06.05` 绝大多数
属性参考页的头两行一致。**文档事实（例外）**：`ShmooTestAttrType` 的表里 `type` 一行写成 `string`，
与其它页的 `short`（Attribute type）不符；文档没有解释，**推断**为参考页笔误，解析时不应据此改变
头字段宽度。属性 body 再按属性类型逐字段使用上表类型。记录层次本身见 [[edf-data-organization]]，
这里只看类型出现在哪些字段：

| 类型 | 属性字段中的实例（均见对应属性参考页） |
|---|---|
| `char` | `SiteIdAttrType.site_no`、`ErrorMapAttrType.state_char` / `received`、`VectorResultAttrType` 的 `sequencer_cmd` / `label_type` |
| `short` | 每个属性头的 `type`；`LevelsAttrType.level_set` / `dps_set` / `eq_set` / `spec_set`；`FailingCycleAttrType.pin_index` |
| `int` | 每个属性头的 `length`；`TimeStampAttrType.secs` / `usecs`；`ErrorMapAttrType.instance_id` |
| `long long` | `ErrorMapAttrType.cycle_number` / `offset`；`ErrorOverviewAttrType.cycle_count` / `failure_count` |
| `unsigned char` | `GenericDataFieldAttrType.data_type`（STDF 类型码） |
| `unsigned short` | `GenericDataFieldAttrType.data_length`；`TestConditionAttrType.conditionCount` |
| `unsigned int` | `ErrorMapAttrType.mode` / `failure_count` |
| `real` | **本页核对**：`02.10.01.06.05` 下的字段表没有用 `real`；同类值写作 `double`（见下） |
| `string` | `UIDAttrType.user_id`、`ValueResultAttrType.unit` / `description`、`DeviceIdAttrType.device_id` |

**5. 属性表里的 `double` 与 `long` 不在类型表内（文档事实 + 文档未覆盖）。** 属性参考页的
Data Type 列大量写作 `double`：例如 `CycleAttrType.cycle_number`、`FailingCycleAttrType.cycle_number`、
`ValueResultAttrType.value`、`MeasuredRangeAttrType.min_value` / `max_value`。
本页核对：同一批参考页中 `real` 一次也未出现。**推断**：字段表的 `double` 就是类型表的 `real`
（8 字节 IEEE 754），但**文档没有给出这句对应关系**。

`long` 只在 `VectorResultAttrType` 的 `vector_number` 出现一次。类型表既没有 `long`，也没有说明
它按几字节算；**文档未覆盖**，不能想当然按 4 字节或 8 字节读。

**6. 同名字段可以是不同类型，精度随之不同。** **文档事实**：同一个 `cycle_number`，
`CycleAttrType` 与 `FailingCycleAttrType` 写作 `double`，而 `ErrorMapAttrType` 写作 `long long`
（`offset` 同样是 `long long`）。**推断**：按字段名写死「cycle 一定是 double」会读错；而且这两类的
可表示范围不同（2⁵³ 与 2⁶³ 量级），极长 pattern 的 cycle 数在 `double` 字段里可能先丢精度。
文档没有解释为什么同类语义用两种类型。

**7. 另一套「同名不同型」：DRL 结构体 vs 字段表（文档事实）。** DRL 提供读取侧的内存类型，
其 typedef 与属性字段表的写法并不总是一致：

- `TimeStampAttrType` 字段表：`secs` `int`、`usecs` `int`；`DRLTimeStampAttr` 却是
  `unsigned long seconds; long microseconds;`。
- `VectorResultAttrType` 字段表：`vector_number` 为 `long`；`DRLVectorResultAttr` 里是
  `int vector_number;`。
- `CycleAttrType.cycle_number` 为 `double`，对应的 `DRLCycleNumber` 也是 `typedef double`，
  这一对倒是一致。

**文档未解释**这些差异，也**没说**字段表就是线上字节布局、DRL 结构体只是读侧视图。**建议**：
用 DRL 读时不要拿字段表逐字节套 C 结构体；自己解析时以字段表的类型名为准，并把上两处标为待核实。

**8. 错在哪（读/解析时最典型的五处）：**

1. **按本机 C 宽度读。** `int` 不是「C 的 int」，`long long` 也不是「本机 long」；表里只有 1/2/4/8。
   宽度算错一个字段，后面的定界和重复块全部错位。
2. **把 `char` 当无符号。** 表明确写 signed；`site_no`、`state_char`、`received` 这类值是字符语义，
   按有符号读时 0x80–0xFF 会变成负数，比较/打印都会错。
3. **把 `string` 当「带长度的串」或定长字段。** 它只以 NUL 结尾；必须扫到 NUL，并**推断**以属性
   `length` 作上界，否则会吃掉下一个字段。字符编码未说明，不要假定 UTF-8。
4. **以为重复字段都有 count。** 大多数重复块（`FailingCycleAttrType.pin_index`、`SiteSetAttrType.site_no`、
   `LevelsAttrType` 的块）的数量是从 `length` **隐式**推出的；只有少数有显式计数字段
   （`GenericDataFieldAttrType.data_length`、`TestConditionAttrType.conditionCount`）。若把某个普通字段
   误当 count，重复块长度就全错。
5. **跨版本按同一字节序读。** 7.2.0 起才是 little-endian（见「版本」）；旧日志的字节序不能按现约定硬读。

## 典型用法

读一个属性 body 的最小顺序（以 `TimeStampAttrType` 为例，字段名与类型取自 `02.10.01.06.05.65`）：

```
# 推断的读取顺序，不是文档示例
length = read_le(4, signed=True)   # int   : 属性 body 长度
atype  = read_le(2, signed=True)   # short : 属性类型码
secs   = read_le(4, signed=True)   # int   : 自 1970-01-01 起的秒
usecs  = read_le(4, signed=True)   # int   : 微秒
```

**注意（文档未覆盖）**：文档只给字段顺序和宽度，没有给字段间的 padding / 对齐规则。上面的逐字段
读取隐含「紧排」假设；**建议**用 DRL 的 `DRLEventGetAttribute` 等函数取数据，让库处理布局，只有
离线、无 DRL 时才手写解析。若手写，发现逐字段累计长度与 `length` 不符时，先怀疑对齐假设，不要
强行继续读。

**选类型的顺序（建议）**：先按属性类型码查 `02.10.01.06.05` 的字段表拿到字段名与类型名；再把
`double` 按 `real`、其余按同名类型处理；`long` 与两处文档不一致处单独核实；最后用 `length` 校验
本次读取的字节数。

## 和谁有关

- **[[edf]]** —— EDF 总述：记录流按事件追加、二进制与 little-endian 的理由；本页只补「字段类型」。
- **[[edf-data-organization]]** —— 事件记录 / 属性记录的两层结构与 length 跳转；类型的落点是它的 body。
- **[[data-retrieval-library]]** —— 官方读取侧：DRL 函数把线上字节装进 DRL 数据类型；本页第 7 条列的
  typedef 差异就发生在这层。
- **[[timestamp-attr-type]]** —— 本页「典型用法」用的 `int` 字段实例；也是 DRL typedef 不一致的一例。
- **[[stdf]]** —— `GenericDataFieldAttrType` 用 `unsigned char data_type` 携带 STDF 类型码（含 4 字节 real），
  是把 EDF 值转成 STDF 时的另一套类型系统；单位还会转 SI（`02.10.01.06.05.69` 的 Note）。
- **[[event-formatter]]** —— 把上述二进制值渲染成人读报告；类型读错会直接体现为报告里的错值。
- **[[mapping-results]]** —— 结果阶段里 EDL / STDF / 文本输出的位置与命令入口。

## 版本

- **文档事实**：本页类型表 `Introduced before SmarTest 6.3.2`。
- **文档事实**：`SmarTest 7.2.0: Changed byte order to little-endian`。**推断**：7.2.0 之前的日志
  不能按现在的小端约定直接解析，跨版本必须先确认日志产生版本。
- `ErrorMapAttrType` / `ErrorOverviewAttrType` 写 `Introduced in SmarTest 6.5.0`，它们是 `long long`
  字段的实例；但**不能**据此说 `long long` 是 6.5.0 才引入——类型表本身早于 6.3.2。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02_System_reference/02.10_Data_Logging/02.10.01.06.02_EDF_data_types.htm` —— 种子；9 种类型、宽度、little-endian、两条 Functional changes。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.01_EDF_data_organization.htm` —— 记录头宽度、little-endian 的 x86 原生序、DRL 数据类型说明。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05_Attribute_types.htm` —— 属性参考页总览与字段表入口。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.07_CycleAttrType.htm` —— `cycle_number` 为 `double`。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.09_DeviceIdAttrType.htm` —— `site_no` 为 `char`、`device_id` 为 `string`。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.10_ErrorMapAttrType.htm` —— `long long` 的 cycle/offset、`unsigned int` 的 mode/failure_count、`char` 的 state_char。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.11_ErrorOverviewAttrType.htm` —— `long long` 的 cycle_count/failure_count。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.13_FailingCycleAttrType.htm` —— 同为 `cycle_number` 却用 `double`，以及隐式计数的 `pin_index`。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.15_GenericDataFieldAttrType.htm` —— `unsigned char` 的 STDF data_type、`unsigned short` 的 data_length 与 STDF 类型码表。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.19_LevelsAttrType.htm` —— `short` 字段组成的隐式重复块。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.23_MeasuredRangeAttrType.htm` —— `min_value` / `max_value` 为 `double`。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.46_ShmooTestAttrType.htm` —— `type` 写成 `string` 的例外页、`resultResolution` 为 `double`。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.49_SiteIdAttrType.htm` —— `site_no` 为 `char`。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.50_SiteSetAttrType.htm` —— 数量由 length 隐式推出的 `char` 列表。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.54_TestConditionAttrType.htm` —— 显式计数 `conditionCount`（`unsigned short`）。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.65_TimeStampAttrType.htm` —— `secs`/`usecs` 为 `int`；本页示例来源。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.67_UIDAttrType.htm` —— `string` 字段实例。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.69_ValueResultAttrType.htm` —— `double value` 与 `string unit/description`；STDF 单位转 SI。
- `02_System_reference/02.10_Data_Logging/02.10.01.06.05.72_VectorResultAttrType_VectorResultLongNameAttrType.htm` —— 唯一一处 `long` 字段。
- `02_System_reference/02.10_Data_Logging/02.10.01.04.02_DRL_data_types.htm` —— DRL 数据类型总览（读侧结构）。
- `02_System_reference/02.10_Data_Logging/02.10.01.04.02.12_DRLCycleNumber.htm` —— `typedef double DRLCycleNumber`。
- `02_System_reference/02.10_Data_Logging/02.10.01.04.02.99_DRLTimeStampAttr.htm` —— `unsigned long` / `long` 的时间戳 typedef，与字段表 `int` 不一致。
- `02_System_reference/02.10_Data_Logging/02.10.01.04.02.105_DRLVectorResultAttr.htm` —— `int vector_number`，与字段表 `long` 不一致。
- `02_System_reference/02.10_Data_Logging/02.10.01.01.01_Introduction.htm` —— 日志数据以 C 数据类型提供、无需再解析的设计目的。
- `02_System_reference/02.10_Data_Logging/02.10.01.01.03_How_event_data_logging_works.htm` —— DRL 作为读取接口、函数与数据类型的分工。
