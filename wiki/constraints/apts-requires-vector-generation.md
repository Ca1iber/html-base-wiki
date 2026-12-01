---
type: constraint
title: APTS 建 label 后必须插入 vector generating instructions
layer: L1
stage: pattern
tags: [apts, ingv, genv, label, sequencer, pattern]
related:
  - "[[pattern-tool]]"
  - "[[sequencer]]"
  - "[[pattern]]"
  - "[[apdv-requires-genv-rptv-mrpt]]"
  - "[[apdv-requires-vdcp]]"
  - "[[label-edit-requires-tstl-selection]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.04_APTS_-__APpend_TeSt.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# APTS 建 label 后必须插入 vector generating instructions

## 约束是什么

**文档事实**：用 `APTS` 创建 label 之后，必须再向该 label 的 sequencer program 插入 vector generating instructions（例如 `GENV`）。A 是 `APTS` 创建出来的 label 及其 rudimentary sequencer program，B 是之后要插入的 vector generating instructions；条件是该 label 已经由 `APTS` 创建（`Postdependencies` 的适用时点）。

**文档事实**：`Postdependencies` 原文："After having created the label, you must insert vector generating instructions into the sequencer program"；紧接着以 `GENV` 为例，给出「先用 `TSTL` 激活 label，再发 `INGV`」的步骤。

## 在什么条件下成立

**形态：D1（顺序前置，且方向是后置）**——`APTS` 先创建 label 与骨架程序，之后必须再插入向量生成指令；这是 `APTS` 的 `Postdependencies`，不是 `APTS` 之前的状态。

**文档事实（`APTS` 做什么）**："APTS defines a label (name, type, command line segment, base wavetable, and port) and creates a rudimentary sequencer program for it at the end of the sequencer area for the specified port."

**文档事实（支持的 label 类型有限）**："It does not support all label types, but only MAIN, SVEC, DSRC."

**文档事实（骨架内容按类型不同）**：

- `MAIN`："For type MAIN, it consists of the STVA and STSA address instructions and of the STOP instruction."
- `SVEC`："For type SVEC, it consists of the STVA and the RSUB instructions."
- `DSRC`："For type DSRC, it consists of the SSRC and SRCV instructions."

**文档事实（插入步骤）**：`APTS` 篇给出的示例步骤是：(1) "Activate the label for editing with the TSTL command."；(2) "Issue the INGV command."。

**推断**：上述三种骨架都只含地址、控制或停止/子程序指令（`STVA`、`STSA`、`STOP`、`RSUB`、`SSRC`、`SRCV`），都没有 `GENV` 这类向量生成指令；因此这条 postdependency 对 `MAIN`、`SVEC`、`DSRC` 都适用。文档只对 `MAIN` 给出了 `INGV` 示例，没有逐类型列插入命令。

**文档事实（`APTS` 相对 `SQLB` 的两点差别）**：

- "APTS expands the sequencer area automatically. In contrast, you can call SQLB only after having done this manually with the DMAS command."
- "APTS adjusts the address of the STVA instruction to the end of the vector areas (if the pins of the port have vector areas of different size, the end of the largest area is taken). In contrast, SQLB sets the address to 0, and you must adjust it manually afterwards with the SQPG command."

**例外**：文档未覆盖。`Postdependencies` 没有列出可以不插入 vector generating instructions 的 label 类型或场景。

**版本**：`Functional changes` 段写 "Introduced before SmarTest 6.3.2"。

## 违反了会怎样

**文档未覆盖**：`APTS` 篇没有写明「创建 label 后不插入 vector generating instructions」会报什么错、或 sequencer 会如何表现。

**文档事实（`APTS` 自身的 `Errors`，不是本约束的违反后果）**：`Errors` 段列出 "There is insufficient channel memory."、"There is insufficient disk space (offline operation only)."、"No label is defined."、"The specified label already exists."、"No more labels can be defined."、"You specify an invalid label."、"The specified waveform set number is out of range of used waveform sets."、"wavetable does not reference a defined wavetable."。这些是 `APTS` 命令失败的条件，不是「缺少向量生成指令」的后果。

**推断**：不插入 vector generating instructions 时，label 的 sequencer program 只含骨架里的地址/控制/停止指令，不会产生向量；文档没有写这种状态的报错或 sequencer 行为，因此不要把它写成「会报错」。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.04_APTS_-__APpend_TeSt.htm` — `Mode of operation`、`Postdependencies`、`Parameters`、`Errors`、`Examples`、`Functional changes`。

## 相关约束

- **文档事实**：[[apdv-requires-genv-rptv-mrpt]] — `APDV` 要求目标 construct 已经是 `GENV`/`RPTV`/`MRPT`。**推断**：`APTS` 的三种骨架都不含 `GENV`，所以要让 `APDV` 可用，`GENV` 需另用 `INGV` 插入；两篇文档没有互相引用，这一关联是本页的推断。
- **文档事实**：[[apdv-requires-vdcp]] — `APDV` 追加向量后还要用 `VDCP` 覆写；本页只到「插入向量生成指令」为止。
- **文档事实**：[[label-edit-requires-tstl-selection]] — `APTS` 之后插入 `INGV` 之前必须先 `TSTL` 选中 label；完整取证见该页。
- **文档事实**：编辑入口与所属阶段为 [[pattern-tool]]（`Application` 写 "Edit command in Pattern Tool."）、[[sequencer]]、[[pattern]]。
- **文档事实**：`TSTL`、`INGV`、`SQLB`、`DMAS`、`SQPG` 暂无对象页，按反引号记名；来源均在本篇 `Postdependencies` / `Mode of operation` / `Parameters`。
