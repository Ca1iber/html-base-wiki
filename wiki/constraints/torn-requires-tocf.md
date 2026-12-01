---
type: constraint
title: TORN? 需要先用 TOCF 配置 embedded search
layer: L1
stage: timing
tags: [constraint, timing, embedded-search, tocf, torn]
related:
  - "[[timing]]"
  - "[[psfc]]"
  - "[[execution-context]]"
  - "[[search-requires-active-sites]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.263_TORN__-__Timing_level_Offset_search_RuN.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.260_TOCF__TOCF__-__Timing_Level_Offset_search_ConFiguration.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# TORN? 需要先用 TOCF 配置 embedded search

## 约束是什么

**文档事实**：约束的两个东西是 **A：`TORN?` 执行的 embedded timing 或 level offset search** 和 **B：已经用 `TOCF` 为相关 pin 建立的搜索配置**；条件是在 `TORN?` 之前，这条 timing/level search 必须已经由 `TOCF` 配置好。

## 在什么条件下成立

- **推断**：形态是 D1 顺序前置；推断依据是 `TORN?` 的 Predependencies 把 TOCF 配置写成先行动作。
- **文档事实**：`TORN?` 的 Predependencies 原文为 "The timing or level search must have been configured with TOCF."
- **文档事实**：`TOCF` 配置的内容包括 `search_type`（`EYE`/`LB`/`RB`）、`resource_type`（timing 的 `R`/`F`/`S`/`D`，或 level 的 `VIH`/`VIL`/`VISWING`/`VOH`/`VOL`/`VIOFFSET`/`VOOFFSET`/`VTH`/`VOSWING`）、`start`、`number_of_steps`、`step_width`、`resolution` 以及 `setup_pinlist` 等；`TORN?` 按这些条件、用当前 primary timing 和 level 执行。
- **文档事实**：显式给出 pinlist 时，这些 pin 关联的所有 channel 必须同时满足两点：具备 embedded timing/level search 能力，且已经用 `TOCF` 配置；否则 `TORN?` 返回 `FAILED`。
- **文档事实**：pinlist 用 `@` 时，不满足上述两点的 channel 会被直接忽略，不会因此返回 `FAILED`。
- **文档事实**：`TORN?` 的 Predependencies 还有并列的第二条：multi-site setup 下，搜索要覆盖的每个 site 必须处于 active 状态（由 `PACT` 控制）。这是另一条状态约束，本页不展开，见 [[search-requires-active-sites]]。
- **文档事实**：`TOCF` 遵循由 `PSFC` 定义的 multi-site setup focus，`TOCF?` 返回由 `PQFC` 定义的 query focus 的配置；搜索配置是 focus 相关的。
- **文档事实**：`TORN?` 还有可选的 `exec_context` 参数，用于指定 execution context；见 `execution-context` 对象页。
- **文档事实**：`TORN?` 与 `TOCF` 均 Introduced in SmarTest 7.0.3；TOCF 的 histogram search 在 7.1.0 加入，FASTSTOP 在 7.2.0，level offset 配置在 7.2.1 加入。
- **推断**：本页 `stage: timing` 取 `最近段落`，不是归属。这条搜索会改动当前 primary timing/level 的 offset 并在每一步后执行功能测试，不是 timing setup 本身。

## 违反了会怎样

- **文档事实**：显式 pinlist 中任一所关联 channel 不具备 embedded search 能力或未用 `TOCF` 配置，`TORN?` 返回 `FAILED`。
- **文档事实**：状态 `FAILED` 的定义是 "The search failed for at least one channel."；`SUCCEEDED` 的定义是搜索在所有 active sites 上成功完成；`ABORTED` 是用户取消。
- **文档事实**：用 `@` 时，不满足条件的 channel 被忽略，因此不会触发上述 `FAILED`；这是 pinlist 写法的例外。
- **文档未覆盖**：用 `@` 且没有任何 channel 满足能力与 `TOCF` 条件时，`TORN?` 返回什么状态；文档只定义了忽略不合格 channel。
- **文档未覆盖**：`TOCF` 配置不完整或参数非法时的报错；`TOCF` 文档没有 Errors 段，`TORN?` 文档也没有把配置无效列为独立错误。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.263_TORN__-__Timing_level_Offset_search_RuN.htm` — 主源：Predependencies、`pinlist` 参数说明、status 表、Functional changes。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.260_TOCF__TOCF__-__Timing_Level_Offset_search_ConFiguration.htm` — 搜索配置的定义、参数、PSFC/PQFC focus 段、Functional changes。

## 相关约束

- [[search-requires-active-sites]] — 同一篇 `TORN?` 文档的另一条前置：multi-site 下搜索要覆盖的每个 site 必须 active（由 `PACT` 控制）（**文档事实**，见 TORN Predependencies）。
- `torn-pinlist-requires-search-capable-channels` — 显式 pinlist 的每个 channel 必须同时具备 embedded search 能力并已 `TOCF` 配置；否则 `FAILED`（**文档事实**，见 `pinlist` 参数）。
- **文档事实**：`TOCF` 按 `PSFC` 的 setup focus 生效，`TOCF?` 按 `PQFC` 的 query focus 查询；这是配置的作用域，不是独立的前置约束。
- **推断**：相关对象与阶段见 [[psfc]]、[[execution-context]]、[[timing]]。
