---
type: constraint
title: APDV 之后必须用 VDCP 覆写追加向量
layer: L1
stage: pattern
tags: [apdv, vdcp, vector, device-cycle, pattern]
related:
  - "[[wave]]"
  - "[[wavetable]]"
  - "[[pattern-tool]]"
  - "[[pattern]]"
  - "[[apdv-requires-genv-rptv-mrpt]]"
  - "[[label-edit-requires-tstl-selection]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.323_VDCP__VDCP___Vector_Device_Cycle_Parameter.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# APDV 之后必须用 VDCP 覆写追加向量

## 约束是什么

**文档事实**：`APDV` 在 sequencer construct 末尾追加向量之后，必须用 `VDCP` 把追加的向量覆写成适当的 physical waveform DC/DC power units，才能为该 construct 生成有用数据。A 是 `APDV` 追加出来的那些向量，B 是 `VDCP` 写入的 physical waveform DC/DC power units；条件是要让 sequencer construct 产生有用数据。

**文档事实**：原文是 "To generate useful data for the sequencer construct, you must overwrite the appended vectors with appropriate physical waveform DC/DC power units. You can do this with the command VDCP, VDCP? (Vector Device Cycle Parameter)."（`APDV` 篇 `Postdependencies`）

## 在什么条件下成立

**形态：D1（顺序前置，且方向是后置）**——`APDV` 追加向量之后才需要 `VDCP` 覆写；它不是「调用 `VDCP` 之前需要什么状态」，而是「`APDV` 之后不能停在只追加、不写数据的状态」。

**文档事实（`APDV` 侧）**：`APDV` "appends vectors at the end of a sequencer construct."；`Postdependencies` 用条件式措辞说明：要 generate useful data，就必须覆写追加的向量。

**文档事实（`VDCP` 的作用）**："The VDCP (Vector Device Cycle Parameter) command performs a high level transfer of vector data. It accepts a device cycle name and values for the data parameters, translates these data into physical waveform DC/DC power units, using the base waveform set / wavetable, and stores the DC/DC power units at a position that is specified by a logical vector number."

**文档事实（`VDCP` 自身的 label 前提）**："The VDCP command can only be issued on a label that has been selected with TSTL, TSTL? - (TeST Label)."（`APDV` 同样要求先 `TSTL` 选中 label。）

**文档事实（覆写位置）**：`vec_no` 参数 "For the command, it determines the first active vector that will be overwritten."。

**文档事实（pin 范围）**："Pins that do not belong to the port of the label are ignored."

**文档事实（数据参数）**：`VDCP` 的数据参数与 `WAVE` 相同："The data parameters are the same as those used in the command WAVE, WAVE? - (WAVEform)."；四个 direction parameters 必须全部给出："You must specify all four direction parameters for the device cycle; if some parameters are not used, you must specify this too - see below."。

**推断**：`APDV` 与 `VDCP` 都要求先用 `TSTL` 选中 label，且 `VDCP` 的 `vec_no` 是「the selected label」内的逻辑向量号；因此实践中两者应作用于同一个被选中的 label。文档没有单独写「必须是同一个 label」，这是从两条 `TSTL` 前提与参数定义推出的。

**例外**：文档未覆盖。`APDV` 的 `Postdependencies` 没有列出可以不覆写的例外。

**版本**：`APDV` 篇写 "Introduced before SmarTest 6.3.2"；`VDCP` 篇也写 "Introduced before SmarTest 6.3.2"。

## 违反了会怎样

**文档未覆盖**：`APDV` 与 `VDCP` 都没有写明「只执行 `APDV`、不执行 `VDCP`」时会报什么错、返回什么状态或产生什么校验失败。

**推断**：`Postdependencies` 的措辞 "To generate useful data for the sequencer construct, you must overwrite the appended vectors" 表示不覆写则追加的向量不能生成有用数据；文档只写「要生成有用数据必须覆写」，没有写会报错。不要把这条推断写成「会报错」。

**文档事实（`VDCP` 自身的错误，不是本约束的违反后果）**：`VDCP` 的 `Errors` 段列出 "For some pins in pinlist, no device cycles are specified."、"No label has been selected for editing."、"You enter an invalid vector number."、"The specified device cycle length lies outside the allowed length of 1 to 16 test system cycles." 等；这些是调用 `VDCP` 时可能出的错，不能证明「不调用 `VDCP`」的后果。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm` — `Postdependencies` 与 `APDV` 的作用、`TSTL` 前提。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.323_VDCP__VDCP___Vector_Device_Cycle_Parameter.htm` — `VDCP` 的作用、`TSTL` 前提、`vec_no`、`pinlist`、方向参数与 `Errors`。

## 相关约束

- **文档事实**：[[apdv-requires-genv-rptv-mrpt]] — `APDV` 之前目标 construct 必须是 `GENV`/`RPTV`/`MRPT`；本页是 `APDV` 之后的数据覆写。两页同出 `APDV` 篇的 `Predependencies` / `Postdependencies`。
- **文档事实**：[[label-edit-requires-tstl-selection]] — `APDV` 与 `VDCP` 都要求先用 `TSTL` 选中 label；完整取证见该页。
- **文档事实**：[[wave]] — `VDCP` 的数据参数与 `WAVE` 相同；`VDCP` 的 base waveform set / wavetable 来源见 [[wavetable]]。
- **文档事实**：编辑入口与所属阶段为 [[pattern-tool]]、[[pattern]]。
- **文档事实**：`TSTL` 暂无对象页，按反引号记名；其 `TSTL` 前提见上述两篇原文。
