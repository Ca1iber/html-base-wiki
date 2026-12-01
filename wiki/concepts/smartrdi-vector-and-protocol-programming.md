---
type: concept
title: SmartRDI Vector and Protocol Programming（SmartRDI 的矢量与协议波形编程）
tags: [concept, smartrdi, smartvec, pattern, vector, xmode, pmode, protocol]
related:
  - "[[smartrdi]]"
  - "[[pattern]]"
  - "[[mapping-pattern]]"
  - "[[wavetable]]"
  - "[[match-loops]]"
  - "[[digital-capture-test]]"
  - "[[error-map]]"
  - "[[rdi-configure-file]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24_SmartRDI__Vector_and_protocol_programming.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.01_Relationship_between_bits_and_device_cycles.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.02_bitLength.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.03_burstLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.04_burstUpload.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.05_comment.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.06_copyLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.07_defaultBit.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.09_download.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.10_emapLocation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.11_enPassFail.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.14_failCount.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.15_failCyc.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.16_failNode.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.17_FFC.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.21_insertSub.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.22_label.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.23_labelName.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.24_multiFFC.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.25_passNode.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.26_pMode.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.27_pModeStrobe.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.28_readBit.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.29_readData.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.30_rdi.smartVec__.readMode.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.31_repeat.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.32_repeatSub.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.33_rdi.smartVec__.vecEditMode.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.34_vecLength.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.35_writeBit.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.36_writeData.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.37_writeDataBurst.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.38_writeParData.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.39_writeParDataBurst.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.40_writePat.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.41_writeVec.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.42_xMode.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.43_getFailCount.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.44_getFailCyc.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.45_getFFC.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.47_getReadBit.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.48_getReadData.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.49_Match_loop_support.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.10_SmartRDI__d2s-like_protocol_test_setup.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# SmartRDI Vector and Protocol Programming（SmartRDI 的矢量与协议波形编程）

> `smartVec` 看起来只是「往 pattern 里写数据」，实际上同一段 pattern 有三套坐标（data block / bit stream / vector），每个 pin 还要在 tester cycle 与 device cycle 之间换算。坐标层选错、xMode 与 wavetable 不匹配，都会生成表面正常、结果却错位的 pattern。

## 语法 / 参数

`smartVec` 的 API 按数据层分三类：

| 层 | 数据单位 | 典型 API | 位置 / 长度参数 |
|---|---|---|---|
| Data block layer | 整数或数组，自动展开为 bit | `writeData()` / `expectData()` / `readData()`；`writeDataBurst()`；`writeParData()` / `writeParDataBurst()` | `startBit`、`bitLength`（bit 位置） |
| Bit stream layer | bit（0/1/2 三态编码） | `writeBit()` / `fillBit()` / `defaultBit()` / `expectBit()` / `readBit()` | `startBit`、`bitLength` |
| Vector layer | device cycle 字符串或 wavetable physical index | `writeVec()` / `fillVec()` / `defaultVec()` / `writePat()` | `startVec`、`vecLength` |

与 cycle 换算、编辑方式、结果取回相关的开关：

```
xMode(int Xmode);                 // 每个 tester cycle 含几个 device cycle
pMode(int Pmode);                 // 每个 device cycle 占几个 tester cycle
pModeStrobe(int strobePos);       // pMode 窗口内的 strobe 位置

rdi.smartVec().vecEditMode(TA::VECD | TA::VTT);
rdi.smartVec().readMode(TA::EMAP | TA::DIGCAP);
```

**文档事实**：`readMode()` 必须放在 `RDI_BEGIN()/RDI_END()` 之外；`vecEditMode()` 自 SmartRDI 2.4.4 起可在 `RDI_BEGIN()/RDI_END()` 块内切换。

## 是什么

**核心分层**：`smartVec` 不是单一 API，而是按数据粒度分成三层的矢量生成器。种子页的原话是：

> The vector generation class provides APIs and commands for different "layers": Vector layer, stream layer and data block layer.

- **Data block layer**：输入是一个整数/数组加 bit 长度，文档说 data 会被自动转成 bit（`writeData()` 的 "data will be automatically converted into bits"）。所以 `startBit` 是 bit 偏移，不是 vector 偏移。
- **Bit stream layer**：输入直接是 bit 序列，bit 的取值是 SmartRDI 的三态编码 0/1/2，而不是二进制位。
- **Vector layer**：输入是 device cycle（DVC）字符串或 wavetable 的 physical index，`startVec` 是 vector 偏移。

种子页还列出 "Creation of big patterns for a series of pattern creation commands"：pattern 可以由多条 smartVec 生成命令逐步拼大，而不必一次生成；`readBit()` / `readData()` 的结果则分别用 `getReadBit()` / `getReadData()` 取回。

**错在哪**：位置和长度参数属于哪一层，必须与所用 API 一致。最典型的陷阱是长度溢出时两层的行为相反（逐字引）：

> If the pattern contents exceed the length defined by the bitLength() parameter, the length of the generated pattern refers to the actual contents' length.

> If the pattern contents exceed the length defined by the vecLength() parameter, the length of the generated pattern refers to the value of the vecLength() parameter. The overhang will be cut off.

即 `bitLength()` 超出时按实际内容延长，`vecLength()` 超出时按设定值截断。把二者当成同一种「期望长度」来互推，pattern 长度就会与预期不符。

**bit 到 DVC 的映射随 write / compare 而不同**。这是第二个容易写错的地方：

> SmartRDI allows the bit values 0, 1, and 2 specified by some APIs to match with 0, 1, Z or L, H, X device cycles (DVC) defined in your wavetable.

对 write 类命令：

> For the "write" type of commands, ... bits 0, 1, and 2 in the specified value are converted to 0, 1, and Z for corresponding with DVCs. That means SmartRDI always deals with 0, 1, and 2 for "0", "1", and "Z".

对 compare 类命令：

> For the "compare" type of commands, such as expectBit(), bits 0, 1, and 2 are converted to L, H, and X for corresponding with DVCs. That means for "compare" APIs, SmartRDI always deals with 0, 1, and 2 for "L", "H", and "X".

在 Xn 模式下，一个 bit 位置对应的是多字符 DVC 串：write 的 `0101` → `"0101"`、`0112` → `"011Z"`；compare 的 `0101` → `"LHLH"`、`0112` → `"LHHX"`。所以 wavetable 的波形定义不是随便排的：

> In the corresponding wavetable, waveform definitions must consecutive, ranging from "00...0" to "11...1".

compare 侧对应 "LL...L" 到 "HH...H"；含 `Z` 或 `X` 的波形（如 `10Z1`、`LHXL`）可以放在任意 physical index。**错在哪**：如果 wavetable 的连续 DVC 顺序与 SmartRDI 期望的 0/1/Z 或 L/H/X 顺序不一致，写进去的 bit 会被映射到错误的波形；把 2 当成二进制位、在 compare 命令里期望 `Z` 而不是 `X`，同样会错。

**tester cycle 与 device cycle 的换算**是第三个核心。两个参数方向相反：

> X-mode is an operating mode of a tester in which a tester cycle contains multiple device cycles.

> If one device cycle extends over multiple tester cycles, this is called a 1/x mode or padding mode, also known as pMode.

从定义看，`xMode(n)` 是「一个 tester cycle 里塞 n 个 device cycle」，`pMode(n)` 是「一个 device cycle 拉成 n 个 tester cycle」（推断：两者是同一比例的两个方向）。默认值都是 1。

它们的后果不同，文档特别点明了位置单位：

> The parameter specified in the function, such as startCyc and cycRange, is about user cycles (edge), not tester cycles. This setting is critical when xMode is set to be greater than 1.

> The fail count and fail position are about "compare edge" (not tester cycle). So they supports xMode directly.

**错在哪**：当 `xMode > 1` 时，如果把 `startCyc` / `cycRange` 当成 tester cycle 来算，位置会整体偏移；fail count / fail position 本身按 compare edge 计，可以直接配合 xMode。文档还明确说：

> The xMode parameter for a pin must be correct, otherwise the result for the pin will not be correct.

> For one pin, the xMode must remain the same in different labels in burst; otherwise the results might be wrong.

并且同一 pin 在同一个 `RDI_BEGIN/RDI_END` block 内，无论 SmartRDI 命令还是 user pattern，xMode 都必须一致，否则 error map 取不正确。wavetable 侧也要配合：

> In the wavetable, the length of the device cycle name must align with the xMode() value. ... Even the dvc of the physical index f, which normal value is "." with SmartRDI, must be ".." for xMode(2). Otherwise SmarTest cannot recognize the correct xMode value from pattern.

**pMode 的限制**：`pMode()` 可以在同一个 `.execute()` 内按 pin 设不同值，但同一 pin 不能变化：

> pMode() can be set to different values per pin within an .execute() command.

> pMode() cannot vary for the same pin within an .execute() command.

pMode 只支持 bit stream / data block / burst 函数（`writeBit()`、`defaultBit()`、`fillBit()`、`expectBit()`、`readBit()`、`writeData()`、`expectData()`、`readData()`、`writeDataBurst()`、`writeParDataBurst()`），不支持 `writeVec()`、`fillVec()`、`defaultVec()`、`writePat()`。`pModeStrobe()` 用于定义 pMode 窗口内的 strobe 位置，默认在中间；2.3.0 起 expect/read 在 pMode 下把 strobe 放在中间。

**结果取回**分两条路。`readMode()` 指定后续 RDI block 的读方式：

> The error map as the read mode. In this mode, for each pin, the ERROR_MAP_TEST API is used to get all failed positions. A post processing is done afterward.

> The digital capture as the read mode. In this mode, a dummy pattern with a digital capture variable is created. It cannot be mixed with the digCap() class inside a burstUpload-begin()/end() block.

默认读方式由 `RDI_Configure` 的 `DEFAULT_SMV_READ_MODE` 决定；该关键字未设时默认是 DIGCAP。EMAP 不能与 label 内的 match loop 同用：

> The option TA::EMAP cannot be used together with a match loop in label.

EMAP 的存放位置由 `emapLocation()` 指定：`TA::TP`（卡上 test processor，默认）或 `TA::RAM`（tester 上未使用的 vector memory）。

多个读命令用 `burstUpload()` 合并上传：

> If you have multiple smartVec read commands for the same pins, burstUpload will help to reduce the result uploading time. The results of multiple smartVec read commands within one burstUpload().begin()/burstUpload().end() block will be combined and uploaded together.

**错在哪**：64 bit 的 `readData(64, ...)` 用 `getReadData()` 取回时，bit 64 为 1 会因 long integer 范围变成负数；文档还说明 `smartVec` 不支持 `pfMap()`，应改用 `readBit()` 取等价结果。另外，EMAP 与 DIGCAP 两种 read mode 下 `getReadData()` 返回的 `ARRAY_LL` 相同；用 `label()` 指定基 pattern 时，EMAP 要求该 label 在 smartVec 命令生效位置之前只有 flat vectors，且不能有 RPTV 之类指令。fail 类结果另有 `failCount()` / `failCyc()` / `FFC()` / `multiFFC()` 负责采集，再用 `getFailCount()` / `getFailCyc()` / `getFFC()` / `getMultiFFC()` 取回；pass/fail 粒度由 label 决定，`enPassFail()` 取的是 `.label()` 指定 pattern 的结果，而 `burstLabel()` 会把多个单 label 合成一个公共 burst label：

> The usage of burstlabel() converts several single labels to one common label. Thus the granularity of pass/fail results is limited to the common burstlabel.

因此 `expectBit()`、`expectData()`、`enPassFail()` 不能在 `burstLabel()` 内带 id 使用；`burstLabel()` 内要插 compare vector 得用 `writeVec()`、`fillVec()`、`writePat()`；`burstUpload` 也不能嵌在 `burstLabel` 里（burstLabel 本身已按 burstUpload 模式上传全部结果）。

**运行期改写**有两套机制：`vecEditMode(TA::VECD)` 走 VECD firmware command，`vecEditMode(TA::VTT)` 走 VEC_TRANSFER_TASK API；默认可在 `RDI_Configure` 的 `VEC_EDIT_MODE` 中全局指定。局部覆盖时：

> When copyLabel() is used and different vectors in the same label are to be edited, only the VTT mode can be used to edit vectors.

`download()` 是另一条路，只改 vector 数据、不执行矢量：

> This function can only work with runtime data. It cannot be put into RDI_BEGIN/RDI_END() because it can only edit vector data and cannot execute vectors. It does not support insertSub().

它与 `NON_BLOCKING` 执行结合时称为 Hidden Vector Download (HVD)；使用特定 id 时需配合 `copyLabel(false)`，避免结果上传与 pattern 生成并发。若前一个 block 用过 `dc()` 或 `hwRelay`，NON_BLOCKING 动作会从第二次运行才开始，因为 HVD 会打断 MSET 和 DC event 下载。

**结构化 pattern 与 "protocol"**：`smartVec` 不只写扁平矢量，还能生成 sequencer 结构——`repeat()` 生成 RPTV 循环、`insertSub()` 生成 JSUB 子程序、`repeatSub()` 生成 RPTJ 重复调用、`insertJmpe()` 插入条件跳转，`passNode()` / `failNode()` 定义其 pass/fail 分支；`label()` / `labelName()` / `copyLabel()` / `burstLabel()` 控制 label 边界，`comment()` 插入矢量注释。这些结构与 `xMode` 叠加时，`startCyc` 的「user cycle」语义尤其要在 label / burst 边界上核对（推断：结构化指令会改变 pattern 的 cycle 组织，扁平矢量数与 user cycle 数不再一一对应）。

本节标题里的 "protocol" 对应的文档事实，是 burst API 的典型用途：

> Inserts a series of data into the pattern for specified pins. The typical applications are: serial DAC pattern or some digital baseband interface.

> Inserts a series of parallel data with multiple pins into the pattern. The typical applications are: DAC pattern creation or parallel protocol interface.

即用 data/bit/vector 层 API 拼出串行或并行的协议波形（地址、数据、burst 序列），而不是协议状态机。**推断**：SmartRDI 另有 `protocol()` 类的 d2s-like protocol test setup（`02.07.13.10`，含 `pname()` / `read()` / `write()` / `writeBurst()` 等 pattern-based 协议测试函数），它与本节 `smartVec` 是两套 API；文档没有说明两者的组合用法，不要把 `protocol()` 的 register 语义套到 `smartVec` 的 bit 位置语义上。**文档未覆盖**：本节正文没有给 `protocol()` 与 `smartVec` 的混用示例。

## 典型用法

三层 API 并排的最小片段：

```
rdi.smartVec().readMode(TA::EMAP);   // 必须在 RDI_BEGIN()/RDI_END() 之外

RDI_BEGIN();
rdi.smartVec().pin("DATA1").writeData(0x54, 8, 0).execute();              // data block
rdi.smartVec().pin("DATA2").fillBit(1, 4, 0).execute();                   // bit stream
rdi.smartVec().pin("DATA3").writePat("0,1,Z", 0).execute();               // vector / DVC
rdi.smartVec().pin("DATA4").writeDataBurst(serialData, 8).execute();      // serial burst
rdi.smartVec().pin("DATA5,DATA6").writeParDataBurst(parData, 2, 0).execute(); // parallel burst
rdi.smartVec("result").pin("DATA7").readData(8, 0).execute();
RDI_END();

ARRAY_LL d = rdi.id("result").getReadData("DATA7");
```

`xMode` 与 `pMode` 的对照示例（逐字取自文档；注意同一组函数分别用两种 cycle 模式）：

```
// xMode：一个 tester cycle 含多个 device cycle
RDI_BEGIN();
rdi.smartVec().pin("DATA1").fillBit(1,4,2).xMode(2).execute();
rdi.smartVec().pin("DATA3").readBit(4,2).xMode(2).execute();
rdi.smartVec().pin("DATA5").writeData(0x54,8,4).xMode(4).execute();
rdi.smartVec().pin("DATA7").readData(8,4).xMode(4).execute();
RDI_END();

// pMode：一个 device cycle 占多个 tester cycle
RDI_BEGIN();
rdi.smartVec().pin("DATA1").fillBit(1,4,2).pMode(2).execute();
rdi.smartVec().pin("DATA3").readBit(4,2).pMode(2).execute();
rdi.smartVec().pin("DATA5").writeData(0x54,8,4).pMode(4).execute();
rdi.smartVec().pin("DATA7").readData(8,4).pMode(4).execute();
RDI_END();
```

xMode 的 wavetable 前提（`02.07.13.24.01` 的 x8 示例骨架）：

```
PhyIndex Action   DevCyc
0        "d1...d8" 00000000
1        "d1...d8" 00000001
...      ...       ...
ff       "d1...d8" 11111111
```

**配置校核顺序（建议，不是文档规定的流程）**：

1. wavetable 侧：该 pin 的 DVC 是否覆盖所需的 0/1/Z 或 L/H/X；Xn 模式下 DVC 名长度是否等于 xMode，SmartRDI 的默认 dvc `.` 是否写成对应长度的点串。
2. cycle 侧：确定用 xMode（一个 tester cycle 塞多个 DVC）还是 pMode（一个 DVC 拉成多个 tester cycle），并核对 `startCyc` / `cycRange` 按 user cycle 解释。
3. 数据侧：选 data block / bit stream / vector 层，对应 `bitLength` 或 `vecLength`，注意两者溢出语义相反。
4. 结果侧：选 EMAP 或 DIGCAP，决定是否用 `burstUpload` 合并上传、用哪个 id 取结果。
5. 运行期改写：先定 `vecEditMode`；用 `download()` 时放在 RDI block 外。

per-site 形式还有额外约束（文档事实）：`writeBit()` 的各 site bit stream 长度必须相同；`writeData()` / `writeParData()` 的各 site 值必须互不相同，且不能在 runtime 修改。

## 和谁有关

- **[[smartrdi]]** —— 本阶段的上层对象：`RDI_BEGIN()/RDI_END()`、id、`runTimeVal()`、`RDI_Configure` 等；本页只讲 `smartVec` 的矢量/协议波形原理。
- **[[pattern]]** —— pattern/vector setup 的通用概念（label、burst、vector、DVC）；`smartVec` 是在 test method 里生成/改写这些对象。
- **[[mapping-pattern]]** —— pattern 配置在 GUI、文件、L1/L2/L3 之间的对应；本页是 testmethod 侧 API 的坐标层说明。
- **[[wavetable]]** —— DVC 的定义处；xMode 的连续波形要求与 DVC 名长度都在这里落地。
- **[[match-loops]]** —— `smartVec` 支持插入 MACT/MRPT 并取回 match 结果（`02.07.13.24.49`）；`readMode(TA::EMAP)` 不能与 label 内的 match loop 同用。
- **[[digital-capture-test]]** / **[[error-map]]** —— `readMode` 的 DIGCAP 与 EMAP 两条结果路径。
- **[[rdi-configure-file]]** —— `VEC_EDIT_MODE`、`DEFAULT_SMV_READ_MODE`、`DEFAULT_STATUS_INDEX` 等默认值来源。
- **`protocol()` 类** —— d2s-like protocol test setup（`02.07.13.10`），与 `smartVec` 并列的另一套协议测试 API；文档未覆盖两者的组合用法。

## 版本

- `smartVec` 相关 API 多数标注 **Introduced in SmartRDI 2.3.0**（种子页、`xMode()`、`pMode()`、`readMode()`、`writeData()`、`writeParData()` 等）。
- `pModeStrobe()`、`burstUpload()` 合并多个读结果、`burstLabel()` 支持 `repeat()`/`wait()` 与 pass/fail：SmartRDI 2.3.1。
- match loop support：SmartRDI 2.4.0。
- `xMode()` 支持跨 device cycle 的 read/expect 数据与 string：SmartRDI 2.4.3；`vecEditMode()`：2.4.3，块内切换：2.4.4。
- `label()` / `copyLabel()` / `repeatSub()`：SmartRDI 2.4.4。
- `writeData()` per-site：SmartRDI 2.5.0；`writeParData()` per-site：2.5.1。
- `download()`：SmartRDI 7.5.2（与上面的 2.x 编号不是同一序列；文档未说明两者的对应关系）。
- 本 wiki 面向 SmarTest 7.10.3；以上版本号按文档原样保留，未在机台上验证。

## 出处

- `02.07.13.24_SmartRDI__Vector_and_protocol_programming.htm` —— 种子页：smartVec 功能清单、三层 API、xMode/1/x mode 的总体说明。
- `02.07.13.24.01_Relationship_between_bits_and_device_cycles.htm` —— write/compare 的 0/1/2 到 DVC 映射、X1/Xn 差异、wavetable 连续波形要求。
- `02.07.13.24.02_bitLength.htm` —— bitLength 定义及溢出时按实际内容长度。
- `02.07.13.24.03_burstLabel.htm` —— burstLabel 合并 label、pass/fail 粒度、内部限制。
- `02.07.13.24.04_burstUpload.htm` —— 多读命令合并上传与单 id 取结果。
- `02.07.13.24.05_comment.htm` —— 在 vector 位置插入注释。
- `02.07.13.24.06_copyLabel.htm` —— copyLabel(true/false) 与编辑已有 pattern。
- `02.07.13.24.07_defaultBit.htm` —— 未覆盖 bit 的填充值、默认 `f` / `DEFAULT_STATUS_INDEX`。
- `02.07.13.24.09_download.htm` —— 运行期下载、限制、HVD、NON_BLOCKING 第二次运行。
- `02.07.13.24.10_emapLocation.htm` —— EMAP 存放位置 `TA::TP` / `TA::RAM`。
- `02.07.13.24.11_enPassFail.htm` —— label 级 pass/fail 采集与 `getPassFail()`。
- `02.07.13.24.14_failCount.htm` —— 按 cycle 范围采集 fail count。
- `02.07.13.24.15_failCyc.htm` —— 采集 fail cycle 位置。
- `02.07.13.24.16_failNode.htm` —— insertJmpe 的 fail 分支。
- `02.07.13.24.17_FFC.htm` —— 采集 first failing cycle。
- `02.07.13.24.21_insertSub.htm` —— 插入 JSUB 子程序及与 read 命令的规则。
- `02.07.13.24.22_label.htm` —— label 指定基 pattern；EMAP 下须为 flat vectors 且无 RPTV。
- `02.07.13.24.23_labelName.htm` —— 生成 label 的命名与 MD5 选项。
- `02.07.13.24.24_multiFFC.htm` —— 限定数量地采集 failing cycles。
- `02.07.13.24.25_passNode.htm` —— insertJmpe 的 pass 分支。
- `02.07.13.24.26_pMode.htm` —— 1/x mode 定义、按 pin 设置、同 pin 不可变、支持函数范围。
- `02.07.13.24.27_pModeStrobe.htm` —— pMode 内 strobe 位置。
- `02.07.13.24.28_readBit.htm` —— 读指定长度 bit。
- `02.07.13.24.29_readData.htm` —— 读最多 64 bit 的数据。
- `02.07.13.24.30_rdi.smartVec__.readMode.htm` —— EMAP / DIGCAP、默认值与 EMAP+match loop 限制。
- `02.07.13.24.31_repeat.htm` —— RPTV 循环、节省 vector memory。
- `02.07.13.24.32_repeatSub.htm` —— RPTJ 重复调用子程序。
- `02.07.13.24.33_rdi.smartVec__.vecEditMode.htm` —— VECD / VTT、全局与局部切换、copyLabel 必须 VTT。
- `02.07.13.24.34_vecLength.htm` —— vecLength 定义及溢出截断。
- `02.07.13.24.35_writeBit.htm` —— bit stream 写入、per-site 长度一致约束。
- `02.07.13.24.36_writeData.htm` —— data block 写入、自动转 bit、per-site 约束。
- `02.07.13.24.37_writeDataBurst.htm` —— 串行 burst（serial DAC / digital baseband）。
- `02.07.13.24.38_writeParData.htm` —— 多 pin 并行数据、runtime 与 per-site。
- `02.07.13.24.39_writeParDataBurst.htm` —— 并行 burst（parallel protocol interface）。
- `02.07.13.24.40_writePat.htm` —— 写 DVC 或 wavetable index。
- `02.07.13.24.41_writeVec.htm` —— 按 vector 写 DVC 列表或 physical index。
- `02.07.13.24.42_xMode.htm` —— xMode 定义、user cycle 位置语义、同 pin 一致性、DVC 名长度。
- `02.07.13.24.43_getFailCount.htm` —— 取回 fail count。
- `02.07.13.24.44_getFailCyc.htm` —— 取回全部 failing cycle 位置。
- `02.07.13.24.45_getFFC.htm` —— 取回 first failing cycle。
- `02.07.13.24.47_getReadBit.htm` —— 取回 readBit 结果。
- `02.07.13.24.48_getReadData.htm` —— 取回 readData 结果、64 bit 符号问题、两种 read mode 结果一致。
- `02.07.13.24.49_Match_loop_support.htm` —— smartVec 的 match loop 支持范围。
- `02.07.13.10_SmartRDI__d2s-like_protocol_test_setup.htm` —— 另一套 `protocol()` 类协议测试 API，用于区分 "protocol" 的含义。
