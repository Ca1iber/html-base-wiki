---
type: constraint
title: BCMT 只能在 LOAD / APP 操作模式下发出
layer: L1
stage: pattern
tags: [bcmt, saof, operation-mode, pattern, vector-comment, load, app]
related:
  - "[[pattern]]"
  - "[[sequencer]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.08_BCMT__BCMT__-__Binary_CoMmenT.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.216_SAOF__SAOF__-__Set_Alternating_Operation_Features.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# BCMT 只能在 LOAD / APP 操作模式下发出

## 约束是什么

**文档事实** 发出 BCMT（Binary CoMmenT，以二进制格式下载指定 vector range 的注释）之前，测试系统必须处于 LOAD 或 APP 操作模式，不能处于默认的 EDIT 模式；操作模式由 SAOF 命令设置。即 A = BCMT 命令，B = 由 SAOF 设置的 LOAD/APP 操作模式，条件是「发出 BCMT 之前」。

**文档事实** 源文原句：`BCMT can only be issued in the LOAD or APP operation modes, not in the default EDIT operation mode. The operation mode is set with the SAOF command.`

## 在什么条件下成立

- **文档事实** 只约束 BCMT 命令本身；同页 Predependencies 未提 BCMT? 查询。
- **推断** 形态属 D2（状态前提）：不是把 BCMT 写在某个位置就行，而是发出时系统必须已处于 LOAD/APP 模式；模式由 SAOF 在此之前设置。
- **文档事实** SAOF 的模式值包括 ZERO（编辑模式，默认）、APP（向 sequencer / vector 区域追加数据）、LOAD（load vectors，提升 vector download 性能）、TMLD（load timing 和/或 pin attributes）与 EGRP（edit group definitions）。BCMT 只接受 LOAD 与 APP。
- **推断** BCMT 文档所说的默认 EDIT 模式即 SAOF 的 ZERO（编辑模式、默认状态），因为两者都指默认编辑状态；文档没有直接写出这一等号。
- **文档事实** APP 模式追加数据前必须先由 DMAS 为相应区域分配内存；在 APP 模式下 DMAS 扩展现有区域，而在编辑模式下 DMAS 从地址 0 定义区域大小。
- **文档事实** APP 模式的内存扩展不能迭代：若第二次在 APP 模式分配内存，第一次扩展会被重定义；要继续扩展须先再次发出 `SAOF APP`。
- **文档事实** SAOF 文档要求完成替代模式下的任务后尽快切回标准编辑模式（ZERO），因为许多 firmware 命令在替代模式下不能正常工作。
- **文档事实** 另一条与模式无关的前提：若注释要设在超过 2 GB 的 vector 地址，还须在 `.technology file` 中使用 `himem:on`。
- **文档事实** 版本：BCMT 在 SmarTest 6.3.2 之前引入；SmarTest 6.5.3 将最大注释长度从 40 增至 250。

## 违反了会怎样

**文档未覆盖** 源文只写 BCMT 不能在其他模式下发出，未给在 EDIT 模式发出时的具体报错文本。**推断** 命令会被系统拒绝、不执行下载。

**文档事实** BCMT 的 Errors 段列出的报错与模式无关：地址超过系统允许的最大 vector 地址、vector length 为负、参数越界、数据传输失败或被中止、磁盘空间不足（仅 offline 操作）、二进制注释未按顺序给出（例如第 10 行的注释排在第 20 行之后）。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.08_BCMT__BCMT__-__Binary_CoMmenT.htm` — 主源：intro、Predependencies、Parameters、Errors、Example、Functional changes。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.216_SAOF__SAOF__-__Set_Alternating_Operation_Features.htm` — 模式定义（ZERO/APP/LOAD/TMLD/EGRP）、APP 的 DMAS 前提、切回 ZERO 的要求。

## 相关约束

- **文档事实** APP 模式要求先由 DMAS 分配内存，否则不能追加数据；见 SAOF 文档。
- **文档事实** 使用替代模式后应尽快回到 ZERO，否则许多 firmware 命令不能正常工作；这是 SAOF 文档单列的要求。
- **文档事实** BCMT 的 Application 是在 Pattern Tool 中下载注释，对应阶段见 [[pattern]]；APP 模式直接操作 sequencer / vector 区域，见 [[sequencer]]。
