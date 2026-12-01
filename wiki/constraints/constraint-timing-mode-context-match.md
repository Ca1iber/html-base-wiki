---
type: constraint
title: Wavetable 与 timing equation set 的 mode context 必须相同
layer: L1
stage: timing
tags: [mode-context, timing, wavetable, equation-set, consistency]
related:
  - "[[timing-equation-set]]"
  - "[[wavetable]]"
  - "[[timing-spec]]"
  - "[[timing-setup-tool]]"
  - "[[gctx]]"
  - "[[constraint-level-mode-context-match]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.03.01_Mode_contexts.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.05_Mode_context_in_timing_setup.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Wavetable 与 timing equation set 的 mode context 必须相同

## 约束是什么

**文档事实**：A = timing setup 中 **wavetable** 的 mode context；B = 与之配对的 **timing equation set** 的 mode context。条件：二者组成一个 primary timing setup 时，A 与 B 必须相同。原文「The mode context for the timing must be specified in both the wavetable and the equation set, and must of course be identical in both.」（`02.06.03.01.03.01`）以及「the wavetable and the timing equation set must be associated with the same mode context (timing context).」（`02.08.04.34.05`）

## 在什么条件下成立

- **文档事实**：每个 timing equation set 与每个 wavetable 都关联一个 mode context；二者都用关键字 `MODECONTEXT "name"` 指定，该行必须紧跟在 `EQNSET` 行之后，并分别加到 timing equation set 与 wavetable 中（`02.08.04.34.05`）。
- **文档事实**：primary timing setup 的 specification 必须指向**同一 mode context** 的 timing equation set 与 base wavetable；「You cannot define a specification pointing to a wavetable and an equation set of different mode contexts.」（`02.08.04.34.05`）。
- **文档事实**：primary timing setup 的整体 mode context（timing context）由 timing equation set 的 context 属性决定并继承；该属性必须与 base wavetable 的 context 相同（`02.08.04.34.05`）。
- **文档事实**：未显式指定 context 时使用 `DEFAULT`；`DEFAULT` 的 timing 由 timing equation set、timing set 与 wavetable 共同定义，适用于 `mode = std`（非 FAST）的 pin（`02.08.04.34.05`）。
- **文档事实**：multiport timing 中，可在 `DEFINES` 端口定义之后的下一行加 `MODECONTEXT "..."`；此场景同样要求 equation set 与 wavetable 的 context 一致（`02.08.04.34.05`）。
- **文档事实**：一个 timing setup 可组合多个 timing equation set 与多个 wavetable，不同 equation set、不同 wavetable 可属于不同 context；但每个 equation set 与其 base wavetable 必须同 context（`02.08.04.34.05`）。
- **推断**：这是值匹配（D3）；文档没有规定 equation set 与 wavetable 的书写先后，只规定二者的 context 取值必须相同。

## 违反了会怎样

- **文档事实**：文档明确禁止定义指向不同 mode context 的 wavetable 与 equation set 的 specification（"You cannot define a specification pointing to a wavetable and an equation set of different mode contexts."）（`02.08.04.34.05`）。
- **文档未覆盖**：违反时具体的报错文本或运行期结果；文档只写「不能定义」，未给出错误码或失败描述。
- **文档事实**：总述还要求同一 test 的 level/timing/vector context 一致，并把保证责任交给用户（"It is up to the user to ensure..."）（`02.06.03.01.03.01`）。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.03.01.03.01_Mode_contexts.htm`（timing context 必须在 wavetable 与 equation set 两处指定且相同）
- `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.34.05_Mode_context_in_timing_setup.htm`（`MODECONTEXT` 位置、primary timing spec 的一致性要求、multiport 写法）

## 相关约束

- **文档事实**：[[constraint-level-mode-context-match]] 是更高一层的跨组件一致性（level/timing/vector），本页是它在 timing 内部的落地。
- **文档事实**：[[timing-equation-set]] 与 [[wavetable]] 是被约束的两个对象；[[timing-spec]] 的 specification 指向二者。
- **文档事实**：[[gctx]] 可用 `GCTX? TIM` / `GCTX? WAVE` 分别取出 equation set 与 wavetable 的 context 做比对。
