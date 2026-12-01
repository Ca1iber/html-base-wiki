---
type: constraint
title: 编辑 label 之前必须用 TSTL 选中
layer: L1
stage: pattern
tags: [tstl, label, sequencer, vector, edit, pattern-tool]
related:
  - "[[sequencer]]"
  - "[[pattern-tool]]"
  - "[[execution-context]]"
  - "[[execution-context-requires-firmware-definition]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.28_CMVC_-__Clear_and_MoVe_Comments.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.30_CNGV_-__CoNnect_Generate_Vectors.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.32_CPYV_-__CopY_Vectors.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.55_DELI_-__DELete_Instruction.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.56_DELV_-__DELete_Vectors.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.281_TSTL__TSTL__-__TeST_Label.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.04_APTS_-__APpend_TeSt.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.07.01.02_Creating_a_label_with_edit_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.07.03.01_Inserting_a_sequencer_instruction.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 编辑 label 之前必须用 TSTL 选中

## 约束是什么

**文档事实**：A = 修改某个 label 的 sequencer program 或 vector area 的编辑命令（`APDV`、`CMVC`、`CNGV`、`CPYV`、`DELI`、`DELV` 等）；B = 该 label 已被 `TSTL` 命令激活/选中为编辑对象（当前 active label）。条件：发出 A 之前，B 必须成立。原文（APDV）「The APDV command can only be issued after a label has been selected for editing with the TSTL command.」；TSTL 页总述「Many commands that modify the sequencer or the vector areas of a label require that the label has been activated with TSTL.」（`02.06.02.02.02`、`02.06.02.02.281`）

## 在什么条件下成立

- **文档事实**：适用于修改 label 的 sequencer/vector 数据的编辑命令；各命令 Predependencies 分别写明：
  - `APDV`：label 已用 TSTL 选中编辑（`02.06.02.02.02`）；
  - `CNGV`：label 已用 TSTL 选中编辑（`02.06.02.02.30`）；
  - `CMVC`：待编辑 label 已用 TSTL 激活（`02.06.02.02.28`）；
  - `CPYV`：sequencer construct 所属 label 已用 TSTL 激活（`02.06.02.02.32`）；
  - `DELI`：指令所属 label 已用 TSTL 选中（`02.06.02.02.55`）；
  - `DELV`：construct 所属 label 已用 TSTL 激活（`02.06.02.02.56`）。
- **文档事实**：`TSTL "label", [(port)]` 激活指定 label；用空串 `""` 可停用当前选中 label；`TSTL?` 返回当前 active label 及其 port；`port` 参数在命令中被忽略（`02.06.02.02.281`）。
- **文档事实**：`TSTL` 本身在指定 label 不存在、label 名过长、test table 或 sequencer 损坏、波形首空闲地址与 sequencer program 不一致时报错（`02.06.02.02.281`）。
- **文档事实（例外/相关）**：`APTS` 可直接创建 label 并生成基础 sequencer program，这一步不需要先选 label；但其 Postdependencies 要求之后插入向量生成指令时，仍须先「Activate the label for editing with the TSTL command」，再发 `INGV`（`02.06.02.02.04`）。`APTS` 支持的 label 类型两处口径不同——APTS 对象页写 MAIN/SVEC/DSRC，`Creating a label with edit commands` 原文只写 MAIN 和 SVEC（`02.06.02.02.04`、`02.06.07.01.07.01.02`）。
- **文档事实**：`Creating a label with edit commands` 的流程在 `APTS` 之后明确要求「you must activate the new label for editing with the TSTL command if you want to apply any edit command」，再执行 `INGV`（`02.06.07.01.07.01.02`）。
- **文档事实**：插入 sequencer 指令的流程也以「Activate the label for editing with the TSTL command.」为第一步，随后才发 `INSI` 或用 `SQPG` 覆写（`02.06.07.01.07.03.01`）。
- **推断**：TSTL 建立的是「当前活动 label」状态；文档未明说同一时刻只能有一个 active label，但提供空串停用与 `TSTL?` 查询当前 label，暗示编辑命令作用于该活动对象。

## 违反了会怎样

- **文档事实**：各命令 Errors 明确写：
  - `APDV`：「No label has been activated for editing.」（`02.06.02.02.02`）
  - `CNGV`：「No label has been activated for editing.」（`02.06.02.02.30`）
  - `DELV`：「No label has been activated for editing.」（`02.06.02.02.56`）
  - `CPYV`：「No label has been selected for editing.」（`02.06.02.02.32`）
  - `DELI`：「No label has been selected for editing.」（`02.06.02.02.55`）
  - `CMVC`：Errors 只列「The logical vector addresses are out of range.」，未列 label 未选中——文档未覆盖该情形（`02.06.02.02.28`）。
- **文档未覆盖**：`CMVC` 在未选中 label 时的报错文本。
- **文档事实**：`CPYV` 另会在「所指定 pin 不属于 selected label 的 port」时报错——前提是已有 selected label（`02.06.02.02.32`）。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm`（主源：Predependencies 与 "No label has been activated"）
- `02_System_reference/02.06_Command_Reference/02.06.02.02.28_CMVC_-__Clear_and_MoVe_Comments.htm`
- `02_System_reference/02.06_Command_Reference/02.06.02.02.30_CNGV_-__CoNnect_Generate_Vectors.htm`
- `02_System_reference/02.06_Command_Reference/02.06.02.02.32_CPYV_-__CopY_Vectors.htm`
- `02_System_reference/02.06_Command_Reference/02.06.02.02.55_DELI_-__DELete_Instruction.htm`
- `02_System_reference/02.06_Command_Reference/02.06.02.02.56_DELV_-__DELete_Vectors.htm`
- `02_System_reference/02.06_Command_Reference/02.06.02.02.281_TSTL__TSTL__-__TeST_Label.htm`（TSTL 语法、停用/查询、自身报错）
- `02_System_reference/02.06_Command_Reference/02.06.02.02.04_APTS_-__APpend_TeSt.htm`（APTS 之后仍须 TSTL 才能编辑）
- `02_System_reference/02.06_Command_Reference/02.06.07.01.07.01.02_Creating_a_label_with_edit_commands.htm`（完整工作流）
- `02_System_reference/02.06_Command_Reference/02.06.07.01.07.03.01_Inserting_a_sequencer_instruction.htm`（`INSI` 前也须 TSTL 激活 label）

## 相关约束

- **文档事实**：`APDV` 另有独立前置「目标 construct 的指令必须是 GENV、RPTV 或 MRPT」，与本页的 TSTL 前置是两条不同规矩（`02.06.02.02.02`）。
- **文档事实**：`APDV` 之后必须用 `VDCP` 覆写追加向量才能生成有用数据（`02.06.02.02.02`）——这是 Postdependency，不是本页前置。
- **文档事实**：[[sequencer]] 与 [[pattern-tool]] 提供 label 编辑的背景；TSTL 文档标注其为 Pattern Tool 的编辑/下载命令。
- **推断**：[[execution-context-requires-firmware-definition]] 也属运行/编辑前置，但对象是 execution context 而非 label 选中，两者不可混用。
