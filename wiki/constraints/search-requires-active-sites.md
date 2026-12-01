---
type: constraint
title: TORN? 多 site 搜索需要目标 site 为 ACTIVE
layer: L1
stage: run
tags: [constraint, run, multi-site, site-control, pact, torn]
related:
  - "[[pact]]"
  - "[[psfc]]"
  - "[[site-control-window]]"
  - "[[run]]"
  - "[[torn-requires-tocf]]"
  - "[[pals-before-other-setup]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.263_TORN__-__Timing_level_Offset_search_RuN.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.171_PACT__PACT__-__Parallel_ACTivities_control.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# TORN? 多 site 搜索需要目标 site 为 ACTIVE

## 约束是什么

**文档事实**：约束的两个东西是 **A：`TORN?` 在多 site setup 下按 site 执行 embedded timing/level offset search** 和 **B：目标 site 的 ACTIVE 状态（由 `PACT` 控制）**；条件是只有 multi-site setup 才成立——搜索要覆盖的每个 site 都必须处于 active 状态。

## 在什么条件下成立

- **推断**：形态是 D2 状态前提，且只适用于 multi-site setup；推断依据是 `TORN?` 文档将 active-site 要求限定在 "With a multi-site setup"。
- **文档事实**：`TORN?` 文档写明 "In a multi-site setup, the search will be executed for all active sites."，Predependencies 又写明 "ensure that all sites on which the search is to be executed are active (controlled with PACT)."。
- **文档事实**：`PACT` 用 `ACTIVE` / `MASKED` 控制 site。ACTIVE site 接收全部测试数据并产生结果；MASKED site 也接收测试数据，但接收器被禁用、没有结果信息。
- **文档事实**：`TORN?` 文档中可见的链接文字是 `PACT`，但该超链接实际指向 `02_System_reference/02.06_Command_Reference/02.06.02.02.191_PSFC__PSFC__-__Parallel_Setup_FoCus.htm`；`PACT` 自身的文档是 `02_System_reference/02.06_Command_Reference/02.06.02.02.171_PACT__PACT__-__Parallel_ACTivities_control.htm`。
- **推断**：按可见文字，控制 active 状态的命令应取 `PACT`；源文档的超链接目标是 PSFC，这是文档内部的链接不一致，不能据此把本约束改成 PSFC focus 约束。
- **文档事实**：每执行一次 `PACT` 都会复位所有 site 的结果，即使命令只指定了一个 site。
- **文档事实**：`PACT` 文档注明 "This command implements the tpi interface for multisite testing. Use the tpi call instead of this firmware command."
- **文档事实**：`PACT` 在所有 pin 的 channel 尚未由 `PALS` 分配时报错。
- **文档事实**：`PACT` Introduced before SmarTest 6.3.2；`TORN?` Introduced in SmarTest 7.0.3。

## 违反了会怎样

- **文档事实**：`TORN?` 的搜索只覆盖 active sites；状态 `SUCCEEDED` 的定义是 "The search was successfully finished for all active sites."
- **推断**：MASKED site 不会被搜索，也不会进入 `SUCCEEDED` 所定义的 "all active sites" 判定范围；文档没有为某个 site 被漏激活单列错误或 `FAILED`。
- **文档未覆盖**：目标 site 处于 MASKED 时，`TORN?` 是否给出 warning、error 或静默跳过；文档未写。
- **文档未覆盖**：没有任何 site 处于 active 时，`TORN?` 返回什么状态；文档只定义了有 active sites 时的语义。
- **文档事实**：`PACT` 未满足 `PALS` 前置时会报错，site 无法按预期激活；这是执行本约束前置动作时的失败点。
- **建议**：执行 `PACT` 激活 site 前先保存已有结果，因为每次 `PACT` 都会复位所有 site 的结果（**文档事实** 见上，建议据此提出）。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.263_TORN__-__Timing_level_Offset_search_RuN.htm` — 主源：引言、Predependencies、status 表、Functional changes。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.171_PACT__PACT__-__Parallel_ACTivities_control.htm` — `ACTIVE`/`MASKED` 定义、复位结果说明、TPI 说明、Errors、Functional changes。

## 相关约束

- [[torn-requires-tocf]] — 同一篇 `TORN?` 文档的另一条前置：搜索必须先由 `TOCF` 配置（**文档事实**，见 TORN Predependencies）。
- `pact-requires-pals-channel-assignment` — `PACT` 要求 site 的所有 pin 已由 `PALS` 分配 channel，否则报错（**文档事实**，见 PACT Errors）。
- [[pals-before-other-setup]] — `PALS` 必须先于其它 setup 命令；`PACT` 又要求先由 `PALS` 完成通道分配，因此 `PALS` 是激活 site 的上游（**文档事实** 两项；**推断** 为 `PALS → PACT → TORN?` 的先后）。
- **文档事实**：每次 `PACT` 都复位所有 site 结果；这是执行 `PACT` 的副作用，不是本页的前置约束。
- **推断**：相关对象与阶段见 [[pact]]、[[psfc]]、[[site-control-window]]、[[run]]。
