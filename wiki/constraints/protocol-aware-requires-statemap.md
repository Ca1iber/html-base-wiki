---
type: constraint
title: Protocol Aware 使用前，wavetable 必须定义 STATEMAP
layer: L2
stage: pattern
tags: [protocol-aware, statemap, protocol, wavetable, pattern]
related:
  - "[[protocol-editor]]"
  - "[[wavetable]]"
  - "[[pattern]]"
  - "[[pin]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.01_Defining_a_new_Protocol__MDIO.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.02_Using_a_predefined_protocol.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.03.05.01_Syntax_of_the_STATEMAP_section.htm
  - 03_Use_cases_and_application_papers/03.11_How_to_do_transaction_based_protocol_testing/03.11.01.04.01_Setting_up_the_protocol_definition.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Protocol Aware 使用前，wavetable 必须定义 STATEMAP

## 约束是什么

**文档事实**：使用 Protocol Aware 之前，protocol 所用的 base wavetable 中必须已经定义 `STATEMAP` 段。A 是 Protocol Aware 的使用（transaction 要映射到物理波形序列），B 是 wavetable 里的 `STATEMAP` 段；条件是该 protocol 在测试中被使用。原文为 "Protocol Aware requires the use of STATEMAP in the wavetable."

**文档事实**：`STATEMAP` 的作用是让 state map section 把 transaction 唯一映射到一串 physical waveform，或反向把 waveform 序列解释成 transaction words："The state map section in the wavetable allows to uniquely map a transaction to a sequence of physical waveforms respectively interpreting a waveform sequence as transaction words."

## 在什么条件下成立

**形态：D2（状态前提）**——wavetable 中必须「已经存在」`STATEMAP`，不是按书写顺序补一句就可以；`STATEMAP` 表内部另含一条 D3（一致/匹配）要求：transaction 与 physical waveform 序列的映射必须唯一。

**推断**：该约束横跨 L2（生成的 protocol wrapper `.cpp`/`.hpp` 被加入 UTM 的 test method class）与 file（base wavetable 中的 `STATEMAP` 段）；frontmatter 的 `layer: L2` 取最近的使用层，不是唯一层。

**文档事实**：需要可用的 license："Ensure you have the available license."

**文档事实**：protocol 用到的 pin 必须定义在专用 port 中："The pins used in a protocol need to be defined in a dedicated port." 每个 port 只能分配一个 protocol，但同一个 protocol 可用于多个 port："Each port can just get one protocol assigned, but the same protocol can be used for several ports."

**文档事实**：protocol 用到的 pin 不得属于更大的 pin 组："Pins used by a protocol may not be part of a larger group of pins."（`03.11.01.04.01`）

**文档事实**：`STATEMAP` 必须针对相应 pattern 的 base wavetable 中的每个 `PINS` block 分别定义："It must be defined separately for every PINS block in the base wavetable of the respective pattern."

**文档事实**：`STATEMAP` 描述 tester waveform 如何映射到 Pattern Debug tool 的 DUT view："The STATEMAP section describes how tester waveforms are to be mapped to DUT waveforms in the DUT view of the Pattern Debug tool."

**文档事实**：该前置条件同时出现在「从零创建 protocol」与「使用预定义 protocol」两条路径的 `Before you begin` 中（`02.08.04.22.11.01`、`02.08.04.22.11.02`）。

**推断**：`STATEMAP` 的每一行同时约束 waveform 索引序列、state character 序列与 x-mode；文档要求一个三元组不得重复两次，原文分别写作 "no triple of index sequence, x-mode, and selector must occur more than once" 与 "no triple of state character sequence, x-mode, and selector must occur more than once"，否则下载或上传方向的翻译不唯一（`02.06.06.01.03.05.01`）。这是把语法篇的唯一性要求用于本约束的适用范围，属于推断。

**例外**：文档未覆盖。两篇 protocol 任务页都没有列出可以不使用 `STATEMAP` 的例外。

**版本**：`02.08.04.22.11.01`、`02.08.04.22.11.02` 与 `03.11.01.04.01` 的 `Functional changes` 都写 "Introduced in SmarTest 7.1.0"；`STATEMAP` 语法篇（`02.06.06.01.03.05.01`）没有 `Functional changes` 段。

## 违反了会怎样

**文档未覆盖**：主源（`02.08.04.22.11.01`、`02.08.04.22.11.02`）与 `STATEMAP` 语法篇都没有写明缺少 `STATEMAP` 时的报错、警告或失败行为。

**推断**：没有 `STATEMAP` 就没有 state character 与 physical waveform 序列之间的映射，Protocol Aware 的 transaction 解释不成立；这是从 `STATEMAP` 的定义推出的，不是文档写明的报错。

## 出处

- `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.01_Defining_a_new_Protocol__MDIO.htm` — `Before you begin` 的原句；从零创建 protocol 的流程。
- `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.02_Using_a_predefined_protocol.htm` — 同一前置条件在预定义 protocol 路径下的复述。
- `02_System_reference/02.06_Command_Reference/02.06.06.01.03.05.01_Syntax_of_the_STATEMAP_section.htm` — `STATEMAP` 的语法、per-`PINS` 要求与唯一性要求。
- `03_Use_cases_and_application_papers/03.11_How_to_do_transaction_based_protocol_testing/03.11.01.04.01_Setting_up_the_protocol_definition.htm` — 专用 port 与 pin 不得属于更大 pin 组。

## 相关约束

- **文档事实**：专用 port 与「每个 port 只能一个 protocol」是同一 `Before you begin` 段里的另外两条前置；本页把它们写在「在什么条件下成立」，未单列 constraint 页（文档没有给它们单独的名字）。
- **文档事实**：`STATEMAP` 语法与 `PINS` block 的逐块定义见 `02.06.06.01.03.05.01`；本 wiki 暂无 `STATEMAP` 对象页。
- **文档事实**：使用位置与编辑入口为 [[protocol-editor]]、[[wavetable]]、[[pattern]]；pin/port 配置见 [[pin]]。
