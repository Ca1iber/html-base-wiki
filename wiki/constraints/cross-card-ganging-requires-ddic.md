---
type: constraint
title: 跨卡 ganging 之前必须先用 DDIC 使能连接
layer: L1
stage: pin
tags: [ganging, ddic, dfps, pals, dc-scale, uhc4t, dps]
related:
  - "[[dfps]]"
  - "[[pals]]"
  - "[[dc-scale-uhc4t-card]]"
  - "[[pin-configuration-file]]"
  - "[[dps-pins-editor]]"
  - "[[pals-before-other-setup]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.65_DFPS__DFPS__-__DeFine_Power_Supply.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.54_DDIC__DDIC__-__Define_DUT_Interface_Connection.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.173_PALS__PALS__-__Pin_ALlocation_for_multiple_Sites.htm
  - 02_System_reference/02.05_Test_Head_Cards/02.05.05.02.05_UHC4T_specific_setup_tasks.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 跨卡 ganging 之前必须先用 DDIC 使能连接

## 约束是什么

**文档事实**：A = 用 `DFPS`（或在 `PALS` 的 DC Scale 列表中）定义**跨卡/跨板**的 DC Scale UHC4/UHC4T ganging group；B = 已由 `DDIC` 命令在 DUT board 上定义并使之可用的 ganging 连接。条件：仅当 ganging 跨卡（cross-card / between boards）时，A 之前必须满足 B。原文「Before cross-card ganging can be used, the connection must be enabled by command DDIC.」（`02.06.02.02.65`）以及「First the DDIC command must define, which connections are available on the DUT board, then the gang can be defined by the DFPS command.」（`02.05.05.02.05`）

## 在什么条件下成立

- **文档事实**：`DFPS` 的 `DC_scale_channel_list`：DPS128/64 可在卡内 gang 任意连续通道，但**不能跨卡**；UHC4/UHC4T 可在卡内及同一 test head 内任意多卡 gang；同一 ganging group 内 UHC4 与 UHC4T 不可混用；每卡最大电流不可超（`02.06.02.02.65`）。
- **文档事实**：DPS128/64 的 ganged 通道必须同类型（HC 或 HV）；每个 DPS128/64 的 ganging group 数最多为通道数的一半（`02.06.02.02.65`）。
- **文档事实**：XPS256 只能 gang 同一 HLA 上的通道；`DDIC` 不适用于 XPS256——XPS256 跨卡 ganging 由内部数据路径控制，无需单独定义（`02.06.02.02.54`）。
- **文档事实**：`PALS` 的 DC Scale 列表同样要求：UHC4/UHC4T 通道须在同一板上物理相邻，或为一块板的第 4 通道与下一块板的第 1 通道；不可在 UHC4 与 UHC4T 板之间 gang；「Before ganging between boards can be used, the connection must be enabled by DDIC.」（`02.06.02.02.173`）
- **文档事实**：`DDIC CONN` 需要给出一个 GANG_IN（`pppGI`）pogo 和一个 GANG_OUT（`pppGO`）pogo；`connectionSet` 是可选字符串参数，未使用或空串时为 default connection set，一个 DC Scale pin 只能属于一个 default connection set（`02.06.02.02.54`）。
- **文档事实**：UHC4T setup 强调 DDIC 位于 pin configuration file 开头，先由 DDIC 定义板上可用连接，再由 DFPS 定义 gang（`02.05.05.02.05`）。
- **推断**：卡内 ganging（同一卡内连续通道）不要求 DDIC；DDIC 前置句只限定 cross-card / between boards，由原句的限定词直接推得。

## 违反了会怎样

- **文档事实**：`DFPS` 的 Errors 列表（超额分配、通道已占用/未安装/编号无效、pin 已定义、在 connected 状态分配 DPS 通道）中**没有**「未用 DDIC 使能跨卡连接」一项；`DDIC`、`PALS`、UHC4T 文档也未写该情形下的报错文本。
- **文档未覆盖**：未先执行 `DDIC` 就做跨卡 ganging 时的具体报错或结果。
- **文档事实**：`DFPS` 在 connected 状态下分配 DPS 通道会报错（"You try to assign DPS channels in the connected state."）——这是同一命令的另一条状态前提，与本约束不同。
- **建议**：在 pin configuration file 开头先写 `DDIC CONN,(...GO,...GI)`，再接 `DFPS (...),POS,(pin)`；文档示例即 `DDIC CONN,(230GO,227GI)` 后接 `DFPS (23004,22701),POS,(VDDCI)`（`02.05.05.02.05`）。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.65_DFPS__DFPS__-__DeFine_Power_Supply.htm`（跨卡 ganging 前须 DDIC；各卡型 ganging 条件）
- `02_System_reference/02.06_Command_Reference/02.06.02.02.54_DDIC__DDIC__-__Define_DUT_Interface_Connection.htm`（DDIC 定义连接；XPS256 例外；CONN/connectionSet）
- `02_System_reference/02.06_Command_Reference/02.06.02.02.173_PALS__PALS__-__Pin_ALlocation_for_multiple_Sites.htm`（跨板 ganging 同样要求 DDIC）
- `02_System_reference/02.05_Test_Head_Cards/02.05.05.02.05_UHC4T_specific_setup_tasks.htm`（先 DDIC 后 DFPS 的顺序与示例）

## 相关约束

- **文档事实**：[[pals-before-other-setup]]——`PALS` 必须先于其它 setup 命令，且其 DC Scale ganging 同样带出 DDIC 前置。
- **文档事实**：[[dfps]]、[[pals]] 是被约束的命令；[[dc-scale-uhc4t-card]] 是 DDIC 适用的卡型；[[pin-configuration-file]] 是 DDIC/DFPS 的书写位置。
- **文档事实**：[[dps-pins-editor]] 也可定义 ganging group；同一卡内用 `-`、跨卡用 `,` 分隔通道范围（`02.05.05.02.05`）。
