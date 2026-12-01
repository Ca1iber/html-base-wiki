---
type: constraint
title: PALS 必须先于其它 setup 命令
layer: L1
stage: pin
tags: [pals, multi-site, pin-allocation, pin-configuration, setup-order]
related:
  - "[[pals]]"
  - "[[dfpn]]"
  - "[[conf]]"
  - "[[pin-configuration-file]]"
  - "[[pin-configuration-tool]]"
  - "[[cross-card-ganging-requires-ddic]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.173_PALS__PALS__-__Pin_ALlocation_for_multiple_Sites.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# PALS 必须先于其它 setup 命令

## 约束是什么

**文档事实**：A = `PALS`（为 site 1 以外的 site 定义 pin 的通道号）；B = 同一 pin configuration 中的任何其它 setup 命令（明确包括 `CONF`）。条件：只要使用 `PALS`，就必须在任何其它 setup 命令之前使用它。原文「Note that PALS must be used before any other setup command (including CONF).」（`02.06.02.02.173`）

## 在什么条件下成立

- **文档事实**：`PALS` 的 `site` 必须是大于 1 的整数；site 1 的通道由 `DFPN` 定义（`02.06.02.02.173`）。
- **文档事实**：`PALS` 定义 site 2 及以上的 pin 通道分配；`PALS?` 返回当前设置，`site` 可用 `ALL` 读取所有 site，用 `PEND` 读取 pending 分配（`02.06.02.02.173`）。
- **文档事实**：`DC_scale_channels_list` 可定义 DC Scale 通道的 master/slave 配置，第一个通道为 master；UHC4/UHC4T 通道须同板物理相邻，或为一块板的第 4 通道与下一块板的第 1 通道；不可在 UHC4 与 UHC4T 板间 gang；跨板 ganging 前连接须由 `DDIC` 使能（`02.06.02.02.173`）。
- **文档事实**：`PALS` 的 Errors：指定通道号无效、通道未安装、pin 名已被用作 group name、sequencer 处于 RUN 或 BREAK 模式（`02.06.02.02.173`）。
- **文档事实**：语法写作 `[channel_2]` 且文档称「currently not used」；Functional changes 又记 SmarTest 7.5.0「New extra parameter channel_3 for stacked FVI16 channels」——两处口径不一致（`02.06.02.02.173`）。
- **推断**：这是**顺序前置（D1）**而非运行期状态前提；目的可能是在其它 setup 命令建立 pin/context 状态之前，先把多 site 的通道分配铺好。
- **推断**：`PALS` 与 `DFPN` 的分工是 site 1 vs 其它 site，因此多 site 配置通常需二者配合；但文档未规定 `DFPN` 与 `PALS` 二者的先后。

## 违反了会怎样

- **文档事实**：`PALS` 的 Errors 列出四类错误，但**没有**「已有其它 setup 命令先于 PALS 发出」这一项（`02.06.02.02.173`）。
- **文档未覆盖**：`PALS` 晚于其它 setup 命令发出时的具体报错或结果。
- **文档事实**：`PALS` 在 sequencer 处于 RUN 或 BREAK 模式时会报错；查询不存在的 pinlist 时系统不返回内容（"the system returns nothing"）（`02.06.02.02.173`）。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.173_PALS__PALS__-__Pin_ALlocation_for_multiple_Sites.htm`（主源：顺序前提、site 规则、DC Scale ganging、Errors）

## 相关约束

- **文档事实**：[[cross-card-ganging-requires-ddic]]——`PALS` 的 DC Scale 列表也要求跨板 ganging 先由 `DDIC` 使能。
- **文档事实**：[[pals]] 是本约束的命令对象；[[dfpn]] 定义 site 1 的通道；[[conf]] 是原文点名必须排在其后的 setup 命令之一。
- **文档事实**：[[pin-configuration-file]] 与 [[pin-configuration-tool]] 是 `PALS` 的书写与配置位置。
