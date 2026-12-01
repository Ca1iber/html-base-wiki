---
type: constraint
title: APDV 追加向量前，目标指令必须是 GENV/RPTV/MRPT
layer: L1
stage: pattern
tags: [apdv, genv, rptv, mrpt, sequencer, tstl, pattern]
related:
  - "[[pattern-tool]]"
  - "[[sequencer]]"
  - "[[pattern]]"
  - "[[label-edit-requires-tstl-selection]]"
  - "[[apdv-requires-vdcp]]"
  - "[[apts-requires-vector-generation]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# APDV 追加向量前，目标指令必须是 GENV/RPTV/MRPT

## 约束是什么

**文档事实**：对某个 sequencer construct 执行 `APDV` 追加向量之前，该 construct 的指令必须是 `GENV`、`RPTV` 或 `MRPT`；`APDV` 的 `cmd_No` 指向的正是这条指令。A 是 `APDV` 的追加动作，B 是被追加的那个 construct 的指令类型；条件是这个 construct 位于 `TSTL` 选中的 label 内。

**文档事实**：原文："The instruction of the construct must be GENV, RPTV, or MRPT." 并且 "The APDV command can only be issued after a label has been selected for editing with the TSTL command."。

## 在什么条件下成立

**形态：D2（状态前提）+ 一条 D1（顺序前置）**。主体规矩是 D2：`APDV` 只在目标 construct 的指令已经是 `GENV`/`RPTV`/`MRPT` 时成立；另有一条 D1：必须先 `TSTL` 选中 label。两条都写在同一 `Predependencies` 段，但作用不同。

**文档事实（目标指令）**：`APDV` 的 `cmd_No` 是 "A number that identifies the command within the sequencer area of the port to which the label belongs. Enter the command number of a GENV or RPTV instruction within the selected label." 参数表只列 `GENV` / `RPTV`。

**文档事实（三处说法）**：`Predependencies` 写 `GENV`、`RPTV`、`MRPT`；参数表 `cmd_No` 写 `GENV` 或 `RPTV`；`Errors` 段写 "The specified command number refers to a sequencer instruction other than GENV, RPTV, or MRPT"。

**推断**：参数表 `cmd_No` 漏写了 `MRPT`；应以 `Predependencies` 与 `Errors` 的三项 `GENV` / `RPTV` / `MRPT` 为准。这是对同一篇内三处措辞的取舍，不是文档直接给出的结论。

**文档事实（TSTL 顺序前置）**：`APDV` 只能 "after a label has been selected for editing with the TSTL command" 发出。

**文档事实（作用范围）**：`APDV` "appends vectors at the end of a sequencer construct."；`cmd_No` 属于 "the sequencer area of the port to which the label belongs"。

**文档事实（成立后的行为）**：如果新增的 active vectors 能放进 label 的 vector area segment 里现有的 inactive vectors，"the total length of this segment need not be increased"；否则命令会扩展各 pin 的 vector areas，并更新使用后续 vector area segment 的 label 的 `STVA` 指令。

**文档事实（参数范围）**：`vect_length` 是 "The number of vectors you wish to append. Enter an integer in the range 0 to the maximum vector length."。

**例外**：文档未覆盖。`Predependencies` 没有列出任何可以不满足 `GENV`/`RPTV`/`MRPT` 的例外。

**版本**：`Functional changes` 段写 "Introduced before SmarTest 6.3.2"。

## 违反了会怎样

**文档事实**：`APDV` 的 `Errors` 段列出以下错误（"An error is generated if:"）：

- 目标指令类型不对："The specified command number refers to a sequencer instruction other than GENV, RPTV, or MRPT, see the command SQPG, SQPG? - (SeQuencer ProGramming)."
- 没有选中 label："No label has been activated for editing."
- 指令号越界："The specified command number is out of range."
- 向量长度为负："You specify a negative vector length."
- 通道内存不足："There is insufficient channel memory."
- 离线操作磁盘空间不足："There is insufficient disk space (offline operation only)."

**说明**：前两条分别对应本页的两条规矩（目标指令类型、`TSTL` 选中 label）；其余四条是 `APDV` 自身的通用错误条件，不是本约束的违反后果，列在此处以免漏项。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm` — `Predependencies`、`Parameters`、`Mode of operation`、`Errors`、`Functional changes`。

## 相关约束

- **文档事实**：[[label-edit-requires-tstl-selection]] — 编辑 label 之前必须用 `TSTL` 选中；`APDV` 也在这条约束的适用命令清单里。本页只把它作为 `APDV` 的第二条前置提及，完整取证与报错见该页。
- **文档事实**：[[apdv-requires-vdcp]] — 同一篇的 `Postdependencies`：`APDV` 之后必须用 `VDCP` 把追加的向量覆写成 physical waveform DC/DC power units。
- **文档事实**：[[apts-requires-vector-generation]] — `APTS` 建 label 后必须插入 vector generating instructions（例如 `GENV`）；`APDV` 则要求目标 construct 已经是指定指令。**推断**：两者合起来说明 `GENV` 不能只靠 `APDV` 得到；两篇文档没有互相引用，这一关联是本页的推断。
- **文档事实**：编辑入口与所属阶段为 [[pattern-tool]]（`Application` 写 "Edit command in Pattern Tool."）、[[sequencer]]、[[pattern]]。
- **文档事实**：`SQPG` 暂无对象页，按反引号记名；`SQPG` 的来源见该篇 `Errors`。
