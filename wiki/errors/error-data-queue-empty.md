---
type: error
title: 执行 memory pattern 报 Data Queue Empty
tags: [error, mtp, data-queue, expansion-size, vector-memory]
related:
  - "[[pin-mapping-file]]"
  - "[[pin-configuration-file]]"
  - "[[report-window]]"
  - "[[pattern]]"
sources:
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.05.02.01_Data_Queue_Empty_error.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.09_Managing_the_data_queue.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.09.03_How_to_prevent_the_data_queue_from_running_empty.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.02.05_Using_the_MTL_compiler_from_the_command_line.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.02.05.01_apgc_command_syntax.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.02.04.01_MTL_Compiler_Control_dialog.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.03.06.01_Pin_mapping_file_syntax.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 执行 memory pattern 报 Data Queue Empty

> 症状页：memory pattern 在机台上执行时，某个 pin/channel 的 per-pin processor 队列供应不上，报 Data Queue Empty；按受影响 pin 的范围调整 expansion size。

## 症状

文档没有给出独立的报错字符串或错误码，只用名称 `Data Queue Empty` 和一句定义描述症状（`02.12.03.05.02.01`）：

> Data Queue Empty is a situation where the per-pin processor runs out of vectors in the
> queue. If the queue for the processor cannot be filled in a timely manner, the Data Queue Empty
> execution erroroccurs. The higher the base rate, the greater the risk of Data Queue Empty
> errors.

原文如此：`erroroccurs` 是连写的（`error` 与 `occurs` 之间缺空格），不是两个词。

文档事实：

- 这是 **execution error**，发生在 memory pattern **执行**期间（`02.12.03.05.02.01`）；`02.12.03.02.05.01` 的 `-e` 说明也写 `data queue empty error during the memory test pattern execution`。
- 受影响的是**单个 pin/channel 的队列**；报错时可以在 SmarTest 的 report window 里看到受影响的 channels，再据此到 Pin configuration file 找对应 pins（`02.12.03.05.02.01` 的 Note）。
- 文档没有说明报错在 report window 里的确切文字格式，也没有错误码。

## 可能原因

文档事实（`02.12.03.05.02.01`）：

- per-pin processor 的队列**不能及时被填满**，队列里的 vector 用尽。
- **base rate 越高，Data Queue Empty 的风险越大**（原文：`The higher the base rate, the greater the risk of Data Queue Empty errors.`）。
- `expansion size` 偏小与该错误相关：文档明确说该错误 **can usually be eliminated by increasing the expansion size**，但没有给出「小于多少就一定会报」的阈值。

文档事实（`02.06.07.01.09.03`，sequencer 层）：

> The data queues can run empty when instruction density is very high and the length of
> the vector generating instructions very small. In this case, the system issues an error.

同一篇把以下用法列为容易把队列耗尽的情形（原文是规则，不是因果表）：

- 子程序调用嵌套太深（`STVA` / `RSUB` 指令处理特别耗时）。
- 产生向量的指令长度太短。
- 用计数循环 `LBGN`/`LEND` 代替 `RPTV`；文档说 `LBGN`/`LEND` 内部按子程序处理，和 `STVA`/`RSUB` 一样耗时。
- 没有尽量用 `RPTV` 代替 `GENV`（`RPTV` 写队列更快）。

文档事实（`02.06.07.01.09.03`，仅限 Pin Scale 系统）：

- 队列大小为 `832 = 104 * 8` 个 vector instance。
- 队列填充最快为 0.625 ns 一个 instance。
- 异步的内存维护例程期间 sequencer 不能写队列，例程约耗时 0.5 µs；在 2.5 ns 的 user period 下大约会耗尽 200 个 vector。文档据此要求队列始终存有足以跨过 0.5 µs 的 vector。

## 排查步骤

文档给出的是「先定位 pin，再选全局还是单 pin」的顺序（`02.12.03.05.02.01`）：

1. **记受影响 channel**：在 SmarTest 的 report window 里记下报错涉及的 channels。
2. **channel 对 pin**：到 Pin configuration file 里查出对应的 pins。
3. **判断影响面**：
   - 错误发生在**很多 pin** 上 → 用全局 expansion size（`-e` 或 GUI 的 Expansion Size）。
   - 错误只发生在**一个或少数 pin** 上 → 用 `exps` pin attribute。
4. **每次改完 expansion size 都要重新编译 memory pattern**（原文：`Recompile your memory pattern after each change of the expansion size setting.`）。
5. **按推荐序列逐个试**，每改一次重编一次：`100, 250, 500, 1,000, 10,000, 50,000, 100,000, 500,000, 1,000,000`（`02.12.03.05.02.01`）。
6. **确认内存没超**：用 `-v` 编译可以看到内存消耗，文档要求确认 sequencer memory 消耗不超过上限（`02.12.03.02.05.01`）。

改完不生效时另查一处（文档事实，`02.12.03.02.05.01`、`02.12.03.02.04.01`）：

- 如果 APG pattern file 里有 `:options:` 关键字，**命令行/GUI 中与命令行等价的设置会被忽略**，改用文件内选项。GUI 文档的原文是：`all dialog settings that have a command-line equivalent are ignored and the internal options of the file are used instead.`

文档另给的 sequencer 级检查手段（`02.06.07.01.09.03`）：

- `DQUE?` firmware query 返回上一次 sequencer run 期间数据队列的**最低水位**，必须在 sequencer run **之后**发出；文档说它可用于优化 `FLQU` 的使用、并检查 0.5 µs 的余量条件。
- **文档未覆盖**：在 MTP 的编译/执行流程中如何接入 `DQUE?`。

## 解决 / 绕过

### 错误在多个 pin 上：全局 expansion size

- 命令行（`02.12.03.02.05.01`）：`-e <number>`（长写 `--exps`），示例原文 `apgc -e 500 apgfile.apg`。
  - 有效范围 **60 到 1,000,000**；**不指定 `-e` 时默认值是 60**。
  - 文档说明：expansion size 控制 for 循环展开的程度；数值越高，DQE 概率越低，但 pattern 占用的内存越多。
- GUI（`02.12.03.02.04.01`）：MTL Compiler Control 对话框的 **Expansion Size** 选项，对应 `-e`。原文：`Higher settings reduce the probability of data queue empty errors but increase memory consumption.`

### 错误只在一个/少数 pin 上：`exps` pin attribute

- 在 Pin mapping file 里给对应 pin 设置 `exps` pin attribute（`02.12.03.03.06.01`）：
  - 它就是该 pin 的 expansion size，范围和全局一致（60 到 1,000,000），取值与 loop 长度成比例。
  - 设置后**覆盖该 pin 的 `-e` 开关**（原文：`If this attribute is set, it overrides the -e compiler switch ... for this pin.`）。
- 语法位置见 `[[pin-mapping-file]]`。

### expansion size 为什么有用（文档事实，`02.12.03.05.02.01`）

- expansion size 控制 loop body 的最大长度；调大后 MTL 编译器把循环展开，loop body 里指令更多、循环迭代次数更少，因此更不容易出现队列跑空。
- 代价是需要更多 vector memory。文档只承诺 `can usually be eliminated`，**没有承诺所有情况都能消除**。

### sequencer 级绕过（`02.06.07.01.09.03`，范围需注意）

- 若队列仍然跑空，可在**指令密度很高的测试段**加入 `FLQU`（FilL QUeue）指令，把 wavetable 里 `brk` 定义的 fill break vectors 放进队列。
  - 文档提醒：这些 break vectors **不会被记入 Error Map**；`FLQU` **只应用于较小的 user period**。
- 上节列出的规则性做法（不要深嵌套、加长向量指令、用 `RPTV` 代替 `GENV`/`LBGN`）也是同一篇给出的规避手段。
- **文档未覆盖**：这些是 sequencer/APG 层指令；在 MTP 由编译器生成 pattern 的流程里如何落地 `FLQU`/`RPTV` 等，文档没有说明。

## 适用边界

- 语料是 `02.12_Memory_Test_Plus_7.10.2` 文档；`Functional changes` 写 `Introduced before SmarTest 6.3.2`（`02.12.03.05.02.01`）。
- expansion size 有效范围 60–1,000,000，默认 60；`exps` 可按 pin 覆盖 `-e`（`02.12.03.05.02.01`、`02.12.03.02.05.01`、`02.12.03.03.06.01`）。
- base rate 越高风险越大，这是文档给出的趋势，不是阈值（`02.12.03.05.02.01`）。
- 队列容量、0.625 ns 填充率、0.5 µs 维护例程、2.5 ns 下约 200 vector 等数字，文档明确写在 **「Queue behavior of the Pin Scale systems」** 一节，仅对 Pin Scale 系统成立（`02.06.07.01.09.03`）。
- 文档没有给出 DQE 的独立报错字符串/错误码，也没有给出「等待」「清缓存」「重启服务」「复位 sequencer」之类的处理步骤；本页不补这类操作。
- **文档未覆盖**：`expansion size` 调到上限后仍报错时该怎么办；不同 pin/卡型的具体 sequencer memory 上限。
- 文档现象有一处需要用原文核对：编译器的命令行文档在「编译期间或之后 result window 出现 error messages」处把读者引到本页（`02.12.03.02.05`），而本页把 DQE 定义为 execution error（`02.12.03.05.02.01`）。文档没有解释这两个时机的边界。
- 改了 expansion size 不生效时，先排除 APG pattern file 的 `:options:` 覆盖（`02.12.03.02.05.01`、`02.12.03.02.04.01`）。

## 出处

- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.05.02.01_Data_Queue_Empty_error.htm` —— 症状定义、风险趋势、pin 定位、两条修复路径、推荐取值序列、recompile 要求、取值范围。
- `02_System_reference/02.06_Command_Reference/02.06.07.01.09_Managing_the_data_queue.htm` —— 数据队列的作用（sequencer 解码指令时仍向 pin 供应连续波形）及本页两个关键子主题入口。
- `02_System_reference/02.06_Command_Reference/02.06.07.01.09.03_How_to_prevent_the_data_queue_from_running_empty.htm` —— 队列跑空的条件、规则性做法、`FLQU`、`DQUE?`、Pin Scale 队列参数。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.02.05_Using_the_MTL_compiler_from_the_command_line.htm` —— 命令行运行 MTL 编译器；把编译期 result window 的 error messages 引向本页。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.02.05.01_apgc_command_syntax.htm` —— `-e/--exps` 的范围、默认 60、示例、`-v` 查内存、`:options:` 覆盖、`exps` 覆盖 `-e`。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.02.04.01_MTL_Compiler_Control_dialog.htm` —— GUI 的 Expansion Size 选项、与 `-e` 的对应关系、`:options:` 覆盖 GUI 设置。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.03.06.01_Pin_mapping_file_syntax.htm` —— `exps` pin attribute 的定义与覆盖语义。

## 相关

- `exps` 写在 Pin mapping file 里：[[pin-mapping-file]]
- 用 channel 查对应 pin 的目标文件：[[pin-configuration-file]]
- 受影响的 channels 在 SmarTest 的 report window 里显示：[[report-window]]
- memory pattern 的编译与 vector/pattern 配置上下文：[[pattern]]
