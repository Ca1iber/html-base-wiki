---
type: constraint
title: 跑 test 之前必须先用 SPRM 定义 primary sets
layer: L1
stage: testflow
tags: [sprm, primary-sets, cdcp, device-cycle, test-run, testflow]
related:
  - "[[sprm]]"
  - "[[aprm]]"
  - "[[testflow]]"
  - "[[cdcp-requires-sqsl]]"
  - "[[wave-requires-logical-waveform]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.15_CDCP__-__Cycle_Device_Cycle_Parameter.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.228_SPRM__SPRM__-__Set_PRiMary_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.03_APRM_-__Activate_PRiMary_sets.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 跑 test 之前必须先用 SPRM 定义 primary sets

## 约束是什么

**文档事实** 运行 test（并随后用 CDCP? 重建 device cycle）之前，必须先用 SPRM（Set PRiMary sets）定义 primary sets；否则 device cycle reconstruction 不可能，系统视为没有选中任何 test。即 A = 运行 test / CDCP? 的 device cycle reconstruction，B = SPRM 定义的 primary sets，条件是「prior to running your test」。

**文档事实** 源文原句：`Ensure also that you have defined the primary sets with SPRM, SPRM? - (Set PRiMary sets) prior to running your test, otherwise device cycle reconstruction is not possible. No test is selected in such a case.`

## 在什么条件下成立

- **文档事实** 该要求写在 CDCP? 的 Predependencies 段，与「先用 SQSL 激活 test」并列，是 CDCP? 的第二条前置。
- **推断** 形态兼具 D1（顺序前置：先定义再跑）与 D2（运行期状态：primary sets 必须已经存在）；仅按顺序写 SPRM 不等于所引用的 set 一定存在。
- **文档事实** primary sets 包括：timing equation set 与 spec set（equation based testing）；multi-port specification（multiport setup）；waveform set（非 equation based testing）；timing set，或 multiport setup 下的 timing set list；level equation set、level spec set 与 level set（equation based testing）；level set（非 equation based testing）；DPS set。
- **文档事实** CDCP? 使用 primary waveform set 或 wavetable 做翻译。**推断** 因此 device cycle 重建依赖这些 primary sets 的内容。
- **文档事实** SPRM 只把 primary sets 告知 firmware，并不在硬件中激活它们；硬件激活由 APRM 负责。APRM 文档也明确：APRM 激活的是「由 SPRM 告知 firmware 的 primary sets」。
- **文档事实** CDCP? 文档只要求 SPRM，没有要求先执行 APRM；APRM 文档列出的「无需事先 APRM」命令中也不含 CDCP?。
- **文档事实** SPRM 若发现指定的某些 set 不存在，可能发出错误消息，但它始终会存储传给它的值，即使它已检测到这些值并不指向已存在的 set。
- **推断** 因此「发出过 SPRM」不等于被引用的 set 真实存在；reconstruction 能否成功仍取决于这些 set 是否有效。文档没有把这一点写成 CDCP? 的额外前提。
- **文档事实** 版本：CDCP? 在 SmarTest 6.3.2 之前引入；SPRM 的 Functional changes 也只有同一版本记录。

## 违反了会怎样

- **文档事实** device cycle reconstruction 不可能；源文写 `No test is selected in such a case.`（系统视为没有选中 test）。
- **文档事实** CDCP? 在 cycles 数据不一致、无法重建时，受影响的 cycles 不返回数据；返回流可能出现 gap，或报告 `UC`（Unclear）状态。
- **文档未覆盖** 未定义 primary sets 时是否产生一条明确的报错文本；源文只写结果（不能重建 / no test selected），没有给出错误码或报错句。
- **推断** 此时 CDCP? 的返回会缺失或无有效 test 可分析，但具体表现（空返回还是报错）文档未写。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.15_CDCP__-__Cycle_Device_Cycle_Parameter.htm` — 主源：Predependencies、Mode of operation、Errors。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.228_SPRM__SPRM__-__Set_PRiMary_sets.htm` — primary sets 的组成、SPRM 不激活硬件、set 不存在仍存储值。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.03_APRM_-__Activate_PRiMary_sets.htm` — APRM 激活由 SPRM 告知 firmware 的 primary sets，以及无需 APRM 的命令清单。

## 相关约束

- **文档事实** CDCP? 的另一条前置（同一 Predependencies 段）：先用 SQSL 激活要分析的 test，见 [[cdcp-requires-sqsl]]。
- **文档事实** SPRM 与 APRM 的分工：SPRM 定义、APRM 在硬件中激活；参见 [[sprm]]、[[aprm]]。
- **文档事实** CDCP? 的翻译使用 primary waveform set 或 wavetable。**推断** 这些 waveform set / wavetable 内 physical waveform 的定义受 [[wave-requires-logical-waveform]] 约束。
- **文档事实** APRM 文档指出 FTST?、RCLS?、SQST RUN、PSST 会自行完成激活、无需事先执行 APRM；CDCP? 不在该清单中，CDCP? 文档本身也未写 APRM。**推断** 文档没有规定 CDCP? 必须或不必先执行 APRM，不能据此清单反推机台行为。
