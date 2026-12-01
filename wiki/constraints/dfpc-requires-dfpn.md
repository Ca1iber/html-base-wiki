---
type: constraint
title: DFPC 需要先用 DFPN 定义 pin
layer: L1
stage: pin
tags: [constraint, pin, pin-configuration, dfpn, dfpc]
related:
  - "[[dfpn]]"
  - "[[dfpc]]"
  - "[[pin]]"
  - "[[cross-card-ganging-requires-ddic]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.62_DFPC__DFPC__-__DeFine_Pin_Comment.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.63_DFPN__DFPN__-__DeFine_Pin_Name.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# DFPC 需要先用 DFPN 定义 pin

## 约束是什么

**文档事实**：约束的两个东西是 **A：`DFPC` 给 pin 加 comment（或 `DFPC?` 查询 comment）** 和 **B：已经由 `DFPN` 建立的 pin 定义**；条件是在 `DFPC` 或 `DFPC?` 之前，这个 pin 必须已经用 `DFPN` 定义。

## 在什么条件下成立

- **推断**：形态是 D1 顺序前置；推断依据是 `DFPC` 的 Predependencies 把 DFPN 定义写成先行动作。
- **文档事实**：`DFPC` 文档的 Predependencies 原文为 "The pin must have been defined with DFPN."；该段位于 `DFPC` 与 `DFPC?` 两个语法块之前，因此两者都受此约束。
- **文档事实**：`DFPN` 把 pin name 分配给 digital 或 DC Scale channel，DC Scale channel 由此进入 PMU 模式；`DFPC` 的 Application 是 "Pin configuration GUI."。
- **推断**：`DFPC` 的 Application 指向 pin configuration GUI，因此它属于 pin 配置阶段。
- **文档事实**：`DFPC?` 接受 pinlist，也可以用 `@` 查询所有 configured pins；对于已定义但没有 comment 的 pin，查询会忽略它，不返回空 comment。
- **文档事实**：`DFPC` Introduced in SmarTest 6.5.0；`DFPN` Introduced before SmarTest 6.3.2，并在 SmarTest 7.10.2 增加 utility DC pin 支持。
- **文档未覆盖**：`DFPN` 7.10.2 新增的 utility DC pin 是否同样能为 `DFPC`/`DFPC?` 用作 pin 目标；`DFPC` 文档没有按 pin 类型区分。

## 违反了会怎样

- **文档未覆盖**：`DFPC` 文档没有 Errors 段，没有写明对未由 `DFPN` 定义的 pin 执行 `DFPC` 时的报错、失败或数据后果。
- **文档事实**：对已由 `DFPN` 定义、但没有 comment 的 pin，`DFPC?` 会忽略它；这不是错误。
- **文档未覆盖**：`DFPC?` 查询一个从未由 `DFPN` 定义过的 pin 时，是像无 comment 的已定义 pin 一样忽略、返回空、还是报错；文档未写。
- **推断**：未由 `DFPN` 定义的 pin 不满足本页前置，但文档没有给出这个失败的可观察形式，因此不能从文档推断机台会报哪条错。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.62_DFPC__DFPC__-__DeFine_Pin_Comment.htm` — 主源：Predependencies、Parameters、Application、Example、Functional changes。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.63_DFPN__DFPN__-__DeFine_Pin_Name.htm` — pin name 分配、DC Scale/PMU、DFPN 的 Errors 与 Functional changes（用于上游链与版本判断）。

## 相关约束

- `dfpn-requires-sequencer-off` — `DFPN` 自身要求 sequencer 处于 OFF（`SQST`），且 RUN/BREAK 状态下 `DFPN` 会报错；`DFPC` 依赖的是 `DFPN` 的**结果**（pin 定义），所以这条前置在整条链的更上游（**文档事实** 见 DFPN 引言与 Errors；**推断** 为沿 `DFPC → DFPN → SQST OFF` 的传递）。
- [[cross-card-ganging-requires-ddic]] — 若 `DFPN` 定义的是跨卡 ganging 的 DC Scale channel，连接必须先由 `DDIC` 使能；这是 `DFPN` 那一侧的另一个前置（**文档事实**，见 DFPN 的 `DC_channel_list` 参数）。
- **推断**：相关对象页与阶段页见 [[dfpn]]、[[dfpc]]、[[pin]]。
