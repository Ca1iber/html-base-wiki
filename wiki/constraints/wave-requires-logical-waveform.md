---
type: constraint
title: WAVE 定义 physical waveform 前必须先用 WFDS/WFDF 定义 logical waveform
layer: L1
stage: timing
tags: [wave, wfdf, wfds, logical-waveform, physical-waveform, timing]
related:
  - "[[wave]]"
  - "[[wfds]]"
  - "[[wavetable]]"
  - "[[timing]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.333_WAVE__WAVE__-__WAVEform.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.334_WFDF__WFDF__-__WaveForm_DeFinition.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.335_WFDS__WFDS__-__WaveForm_Definition_String.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.338_WFUD_-__WaveForm_UnDefine.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# WAVE 定义 physical waveform 前必须先用 WFDS/WFDF 定义 logical waveform

## 约束是什么

**文档事实** 使用 WAVE 为某个 logical waveform 创建 physical waveform 之前，该 logical waveform 必须已经用 WFDS（WaveForm Definition String）或 WFDF（WaveForm DeFinition）定义。即 A = WAVE 命令（physical waveform 定义），B = WFDS/WFDF 定义的同一 `wfIndex` 的 logical waveform，条件是「发出 WAVE 之前」。

**文档事实** 同一对关系还有反向要求：每个 logical waveform 至少要发出一条 WAVE 命令，即使它不含任何 data parameter；因为只有 physical waveforms 会被下载并由 sequencer 执行。

**文档事实** 源文原句：`The logical waveform for which physical waveforms are to be created must have been defined with WFDS or WFDF.` 以及 `Therefore at least one WAVE command must be issued for every logical waveform, even those that do not contain any data parameter.`

## 在什么条件下成立

- **文档事实** WAVE 的 `wfIndex` 是 logical waveform index；`DD1`、`DD2`、`ED1`、`ED2` 的取值必须与这个 logical waveform 的格式一致。
- **推断** 主规则是 D1（先 WFDS/WFDF 定义 logical，再 WAVE 定义 physical）；页内附加的 C/D 同质、fixed action 匹配属 D3（一致/匹配），不是同一条规矩。
- **文档事实** 只有 physical waveforms 会被下载到硬件并由 sequencer 执行；这是上一条反向要求的依据。
- **文档事实** 若 logical waveform 不含 data parameter，WAVE 的 `DD1` 到 `ED2` 必须留空。
- **文档事实** fixed timing 与 equation based timing 的差别：WAVE 加 `ALLOW_EQ` 可为 equation based timing 创建 runtime 的 physical waveform 定义；它只影响 runtime 设置，不改变 wavetable 中的定义。
- **文档事实** `ALLOW_EQ` 下的 runtime 变更会影响所有使用相应 wavetable 的 specifications；由于每个 specification 都要重新评估并下载新 waveform，变更通常较慢；runtime 定义不做一致性检查，由用户自行保证。
- **文档事实** 附加的一致性规则（同一 logical waveform 的多次 WAVE）：同一个 Expected Data 参数在不同 WAVE 实例中的取值必须同质——要么全部、要么全不设为 `C` 或 `D`；不能一处设 `C`、另一处设 `F1`。
- **文档事实** 使用 `C` / `D` 做 selective digital capture 时，一个 waveform 不能包含多于一个 compare action；若给 `ED1` 或 `ED2` 之一指定 `C`/`D`，就不能再给另一个 Expected Data 参数指定值。
- **文档事实** 固定动作必须匹配 data parameter 的形态，例如 `D11`/`D22`/`C11`/`C22` 只能配 `F10`、`F1Z`、`F00`、`F0Z`；`D1N`/`D2N` 只能配 `F0N`、`F1N`；`DN1`/`DN1` 只能配 `FN0`、`FNZ`；`EE1`/`EE2` 可配 `F0`、`F1`、`FI`、`FU`、`FX`、`C`、`D`；`WE1`/`WE2` 可配 `F0`、`F1`、`FI`、`FU`、`FX`。
- **文档事实** WFDF 的 data-dependent drive action 决定使用哪种 formatter：`D1N`/`D2N`/`C1N`/`C2N` 只用 driver formatter，`DN1`/`DN2` 只用 tri-state formatter，`D11`/`C11`/`D22`/`C22` 两者都用；WFDF 原文要求给 WAVE 分配参数时考虑这一点。
- **文档事实** 对用于 selective digital capture 的 waveform，WFDF 要求恰好含一个 compare action；WAVE 的表述是「不能多于一个 compare action」。**推断** 两处合起来即只能有一个。
- **文档事实** 若试图重定义某个 waveform 的 physical waveform，源文 Errors 要求先用 WFUD 删除该 waveform 及其关联的 physical waveforms。**推断** 同页 Example 对同一 logical waveform 用不同 `pwfIndex` 连续定义两条 physical waveforms，属于新增而非重定义，因此不受此条限制。
- **文档事实** 反向依赖：WFDF 若 `wfIndex` 已在用，会覆盖旧定义，并使该 logical waveform 之前所有 physical waveforms 失效；修改后的 logical waveform 必须用 WAVE 全部重新定义。WFDS 的 Mode of operation 也有同一句说明。
- **文档事实** WAVE 的 Errors 给出的索引范围：`wfIndex` 为 0–31（P/C/Ce 系统）或 0–255（Pin Scale 系统）；`pwfIndex` 为 0–31（Pin Scale Digital 卡为 0–255）。
- **文档事实** 该前提写在 WAVE 命令的 Prerequisites 段，未提 WAVE? 查询；WAVE? 返回指定或隐含 wavetable / waveform set 的 physical waveform 定义。

## 违反了会怎样

- **文档事实** 对不存在的 logical waveform 定义 physical waveform：报错（`You try to define a physical waveform for which no logical waveform exists. Define the waveform first with WFDS.`）。
- **文档事实** logical waveform index 超出 0–31（P/C/Ce）或 0–255（Pin Scale）：报错。
- **文档事实** physical waveform index 超出 0–31（Pin Scale Digital 卡为 0–255）：报错。
- **文档事实** WFDF/WFDS 定义中的 data parameter 与 WAVE 指定的对应 fixed action 不匹配：报错。
- **文档事实** 试图重定义某个 waveform 的 physical waveform、却未先用 WFUD 删除：报错。
- **文档事实** `wvf_set` 超出 WSUS 允许的范围：报错。
- **文档事实** `specset_id` 无效（`equation_set_no` 或 `specset_no` 无效）、`specset_id` 不引用已定义的 wavetable、或 `wavetable_name` 不引用已定义的 wavetable：报错。
- **文档未覆盖** 完全没给某个 logical waveform 发过 WAVE 时的具体报错文本；源文只写「至少一条 WAVE」，没有把缺失 WAVE 列进 Errors。**推断** 由于只有 physical waveforms 会下载并执行，缺少 WAVE 时该 logical waveform 没有可执行内容。
- **文档未覆盖** logical waveform 无 data parameter 但 WAVE 未把 `DD1`–`ED2` 留空时的报错文本；源文只写「必须留空」。
- **文档事实** `ALLOW_EQ` 的 runtime 定义不检查一致性，由用户自行保证。**推断** 不一致的 runtime 定义不会因一致性检查而报错，但会带来数据失效风险。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.333_WAVE__WAVE__-__WAVEform.htm` — 主源：intro、Prerequisites、Mode of operation、Parameters、Application、Errors、Example、Functional changes。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.334_WFDF__WFDF__-__WaveForm_DeFinition.htm` — Postrequisites 与覆盖 / 重新定义规则。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.335_WFDS__WFDS__-__WaveForm_Definition_String.htm` — Postdependencies 与覆盖 / 重新定义规则。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.338_WFUD_-__WaveForm_UnDefine.htm` — WFUD 删除 logical waveform 及其全部关联 physical waveforms。

## 相关约束

- **文档事实** WFDF/WFDS 的 Postrequisites / Postdependencies 是这条约束的反向表述：定义 logical waveform 之后必须用 WAVE 指定 physical waveforms，即使没有 data parameter。
- **文档事实** 若 WFDF 或 WFDS 覆盖已有 `wfIndex`，先前为该 logical waveform 定义的 physical waveforms 全部失效，必须重新用 WAVE 定义；这是本条约束的常见触发点。
- **文档事实** 用 WAVE 重定义已有 physical waveform 前必须先用 WFUD 删除；WFUD 会删除 logical waveform（WFDF/WFDS 定义）及其全部关联 physical waveforms。
- **文档事实** WAVE 属于 timing setup 命令，见 [[timing]]；命令本身见 [[wave]]，logical waveform 定义见 [[wfds]]，wavetable 见 [[wavetable]]。
