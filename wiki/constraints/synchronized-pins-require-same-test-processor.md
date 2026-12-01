---
type: constraint
title: Synchronized DUT pins must be on the same test processor
layer: L1
stage: pin
tags: [fast-sync, fast-match, test-processor, dut-board]
related: [match-loops, sqst]
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.01_AVI64_pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.02_DPS128___DPS64_pogo_cable_assemblies_and_pogo_pin_assignments.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.04_FVI16_pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.05_PVI8_pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.07_XPS256_pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.03.03_PS1600_pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.03.05_PS5000_pogo_pin_assignment.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.06.03.06_PS9G_pogo_cable_assembly__pogo_pin_layout_and_model_file_configuration.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.06_Pin_assignment_for_Fast_Sync___Fast_Match.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.08.04.03.03.01_How_to_use_Fast_Sync.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Synchronized DUT pins must be on the same test processor

## 约束是什么

**文档事实**：做 Fast Sync / Fast Match 的本地同步（fast local synchronization）时，被同步的 DUT pins 必须分配到同一组 channel，也就是同一个 test processor（TP）上。原文逐字为：*“For fast local synchronization, the synchronized DUT pins must be assigned to the same group of channels respectively to the same test processor.”* 即：A = 被同步的 DUT pins；B = 同一个 test processor；条件 = 这些 pin 用于 Fast Sync / Fast Match 的本地同步。这是归属/位置型（D4）的匹配要求，不是“先设某个状态”的顺序要求。

**文档事实**：这里的 “test processor” 指 test processor package，不是单个 core。原文：*“Each test processor package contains eight test processor cores, each of which controls one channel.”* 因此约束的实际粒度是“同一个 8-channel TP package 内的 channel 组”。

**文档事实**：同一族规矩在 match loop 语境下的写法是：*“For pins of a DUT belonging to a match loop, they need to be located on the same test processor.”*；How-to 文档写成：*“Make sure the device pins, which belong to a mach loop, are located on the same test processor.”*（原文拼作 mach）。

## 在什么条件下成立

**文档事实**：适用于 Fast Sync / Fast Match 功能。`Pin assignment for Fast Sync / Fast Match` 列出支持的 Smart Scale 卡：SmarTest 7 为 AVI64、DPS128、FVI16、PS1600、PS9G、PVI8；SmarTest 8 为 AVI64、PS1600、PS5000、PS9G、XPS256。每个 test processor 支持 1 到 8 个 local synchronization。

**文档事实**：How to use Fast Sync 明确要求 SmarTest 7.4.0 或更高版本；Pin assignment 页记该主题 Introduced in SmarTest 7.6.1 / 8.4.1。

**文档事实**：约束落在 DUT board / pogo pin 分配阶段：8 张卡各自的 pogo pin assignment 页都把该句放在 “Specific design rules” 或等价的设计规则位置。pogo block 按 8-channel 组划分，例如 HD 的 `1 ... 8, 9 ... 16`、SD/HD/VHD 的 `A1 ... A8, A9 ... A16`（VHD 还可有 B/C/D 组）；PS9G 的组按差分对（`1+/1- ... 2+/2-` 等）或单端（`1 ... 4, 5 ... 8, ...`）给出。具体到每张卡的组表，以各页原表为准。

**文档事实**：同一 test processor 内应尽量减少 independent match loop 的数量（“For best throughput, try to minimize the number of independent match loops on a test processor.”）。这是吞吐建议，不改变“必须同一 TP”的硬要求。

**推断**：该约束是板级 channel 分配约束，不是运行期可切换的设置；一旦 pogo/channel 分配到不同 TP，运行时无法靠软件参数把被同步 pin “移回”同一 TP。

## 违反了会怎样

**文档事实**：上述 8 张卡页、Pin assignment 页与 How-to 页都只陈述“必须同一 TP”，没有给出违反时的具体报错、错误码或降级行为。此处「文档未覆盖」。

**推断**：若被同步的 DUT pins 跨不同 test processor，Fast Sync / Fast Match 的本地同步无法按文档定义的方式工作。文档未说明是直接报错、静默失效还是回退到较慢的 site-scaling 同步，因此不能据文档断言具体表现。

## 出处

- `02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.01_AVI64_pogo_pin_assignment.htm`——AVI64 设计规则段给出逐字约束句。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.02_DPS128___DPS64_pogo_cable_assemblies_and_pogo_pin_assignments.htm`——DPS128/DPS64 页给出同一句。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.04_FVI16_pogo_pin_assignment.htm`——FVI16 页给出同一句。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.05_PVI8_pogo_pin_assignment.htm`——PVI8 页给出同一句。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.06.02.07_XPS256_pogo_pin_assignment.htm`——XPS256 页给出“same group of eight channels ... same test processor”的写法。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.06.03.03_PS1600_pogo_pin_assignment.htm`——PS1600 页给出同一句，并另列 loopback pin 的 same-TP 规则。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.06.03.05_PS5000_pogo_pin_assignment.htm`——PS5000 页给出同一句。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.06.03.06_PS9G_pogo_cable_assembly__pogo_pin_layout_and_model_file_configuration.htm`——PS9G 页给出同一句，并另列 loopback pin 的 same-TP 规则。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.07.06_Pin_assignment_for_Fast_Sync___Fast_Match.htm`——定义 test processor package、支持卡列表、match-loop 写法、各卡 pogo block 的 8-channel 组表。
- `02_System_reference/02.06_Command_Reference/02.06.07.01.08.04.03.03.01_How_to_use_Fast_Sync.htm`——Before you begin 给出 “device pins ... located on the same test processor”，并要求 SmarTest 7.4.0+。

## 相关约束

- **文档事实**：PS1600 与 PS9G 页另有 `Loopback pins must belong to the same test processor (TP).` 这是同一谓语下的**另一条**约束（主语是 loopback pins，不是被同步的 DUT pins），不能与本节合并；当前无对应 constraint 页，暂记作 `loopback-pins-require-same-test-processor`。
- **文档事实**：XPS256 页另有 `memory pooling ... groups of eight channels respectively within the same test processor`，同样是独立约束；暂记作 `xps256-memory-pooling-requires-same-test-processor`。
- **文档事实**：match loop 的 pin 也要求同一 TP；本页已收录该写法。相关对象见 [[match-loops]]。
- **文档事实**：How to use Fast Sync 的配置流程要求先在 disconnected 模式用 [[sqst]]（`SQST OFF`）与 `NIFE` 命令定义每个 test processor 的 max match ports；这是 Fast Sync 的启用前置，不是本页的同-TP 约束本身。
