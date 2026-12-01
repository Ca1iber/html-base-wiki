---
type: constraint
title: DFPN 要求 sequencer 处于 OFF 状态
layer: L1
stage: pin
tags: [constraint, pin, dfpn, sqst, sequencer, pin-configuration]
related:
  - "[[dfpn]]"
  - "[[sqst]]"
  - "[[sequencer-status]]"
  - "[[cross-card-ganging-requires-ddic]]"
  - "[[pin-config-locked-during-test]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.63_DFPN__DFPN__-__DeFine_Pin_Name.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.08_DFPN__DFPN__-__DeFine_Pin_Name.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.02_Assigning_a_pin_name_to_a_digital_channel.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.04_Assigning_a_pin_name_to_a_digital_or_DC_scale_channel.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.241_SQST__SQST__-__SeQuencer_STate.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.11_Errors.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# DFPN 要求 sequencer 处于 OFF 状态

## 约束是什么

**文档事实**：A = 执行 `DFPN` 命令（给 digital channel 或 DC Scale channel 分配 pin 名）；B = sequencer 状态为 OFF（状态由 `SQST` 查询、由 `SQST` 设置）。条件：在执行 `DFPN` 之前，sequencer 状态必须是 OFF；原文「before you can use the DFPN command the sequencer state must be OFF (see the SQST command)」。

## 在什么条件下成立

- **文档事实**：形态是 D2 状态前提——`DFPN` 的可用性取决于一个由别处（`SQST`）决定并维持的运行期状态，不是仅靠把命令写正确就能满足。
- **文档事实**：这条规则同时出现在命令页与两篇概念页：`DFPN` 页的 Note；"Assigning a pin name to a digital channel" 的「you can use the DFPN command only if the sequencer state is OFF (compare the SQST command)」；"Assigning a pin name to a digital or DC scale channel" 的同句。
- **文档事实**：`DFPN` 用于 digital pin 命名，也用于 DC Scale channel 的 PMU 模式命名（"The DC Scale channel will be in PMU mode by this allocation."）；DC Scale channel 若要作为 DPS 工作，必须用 `DFPS` 而不是 `DFPN`。
- **文档事实**：`SQST` 的 `seq_state` 参数表列出 OFF、HALT、BRK、ABRT、CBRK、RUN；文档同时说明 ABRT 与 CBRK 不是 sequencer state，而是指令。OFF 状态下 sequencer 与 clock 均关闭、所有 pin 进入 high-z；HALT 与 OFF 不能直接互转，必须经过 BRK。
- **文档事实**：`DFPN` 的 `connectionSet` 参数引入另一条并列前置：跨卡 ganging 使用前，连接必须由 `DDIC` 命令使能，且跨卡 ganging group 所需的 trace 必须有相同的 connectionSet。这不是本页的 sequencer 状态条件。
- **文档未覆盖**：`DFPN?` 查询是否也要求 OFF；原文只写 "use the DFPN command"，没有点名 query。
- **推断**：Note 要求状态 "must be OFF"，因此 HALT/BRK/RUN 等所有非 OFF 状态都不满足；错误清单只逐项点名 RUN 与 BREAK，未为 HALT 单列。
- **建议**：执行 `DFPN` 前先用 `SQST?` 确认当前状态为 OFF；若处于 HALT，按 `SQST` 的说明先经 BRK 再转到 OFF。

## 违反了会怎样

- **文档事实**：`DFPN` 的 Errors 段列「The sequencer is in RUN or BREAK state.」——sequencer 处于 RUN 或 BREAK 时执行 `DFPN` 会生成错误。
- **文档事实**：配置 setup 的 Errors 页也把「the sequencer is not in the OFF state」列为会生成错误的条件。
- **文档未覆盖**：HALT 状态下执行 `DFPN` 的具体错误文本；文档没有为 HALT 单列错误项。
- **推断**：HALT 不是 OFF，按 "must be OFF" 应同样不被接受；这是从状态定义推出的，不是错误清单的逐字项。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.63_DFPN__DFPN__-__DeFine_Pin_Name.htm` — 主源：Note 原句、Errors（RUN/BREAK）、`connectionSet` 与 `DDIC` 说明。
- `02_System_reference/02.06_Command_Reference/02.06.03.02.08_DFPN__DFPN__-__DeFine_Pin_Name.htm` — 同一 `DFPN` 文档在 Configuration commands 章的另一编目，Note 与 Errors 同文。
- `02_System_reference/02.06_Command_Reference/02.06.03.01.02_Assigning_a_pin_name_to_a_digital_channel.htm` — digital channel 命名页的「only if the sequencer state is OFF」。
- `02_System_reference/02.06_Command_Reference/02.06.03.01.04_Assigning_a_pin_name_to_a_digital_or_DC_scale_channel.htm` — digital/DC Scale channel 命名页的同句，以及 PMU/DPS 模式由命名命令决定。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.241_SQST__SQST__-__SeQuencer_STate.htm` — OFF/HALT/BRK/ABRT/CBRK/RUN 的状态定义，以及 HALT 与 OFF 不能直接互转。
- `02_System_reference/02.06_Command_Reference/02.06.03.01.11_Errors.htm` — 「the sequencer is not in the OFF state」错误项。

## 相关约束

- [[pin-config-locked-during-test]] — 另一条并列状态前提：测试运行期间 firmware 不接受任何配置更改（**文档事实**，见同一个配置文件 Errors 页）。
- [[cross-card-ganging-requires-ddic]] — `DFPN` 的 `connectionSet` 所涉及的跨卡 ganging 前置：必须先用 `DDIC` 使能连接（**文档事实**，见 `DFPN` 参数说明）。
- [[dfpn]] — 本约束的主对象页。
- [[sqst]] — 读取/切换 sequencer 状态的命令页。
- [[sequencer-status]] — 用 Test Method API 查询/控制 sequencer 状态的页（**文档事实**，见 `SQST` 对 `SEQUENCER_STATUS run()` 的引用）。
- `DDIC` 目前无独立页；其命令说明见 `02_System_reference/02.06_Command_Reference/02.06.02.02.54_DDIC__DDIC__-__Define_DUT_Interface_Connection.htm`（**文档事实**）。
