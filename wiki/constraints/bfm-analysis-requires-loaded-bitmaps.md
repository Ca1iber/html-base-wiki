---
type: constraint
title: BFM analysis requires loaded bit fail maps
layer: gui
stage: run
tags: [bfm-viewer, bit-fail-map, memory-test, analysis]
related: []
sources:
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04.03_Specifying_an_analysis_area.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04.04_Marking_and_unmarking_cells.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04_Analyzing_bit_fail_maps.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.03_Loading_bit_fail_maps_into_the_BFM_Viewer.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# BFM analysis requires loaded bit fail maps

## 约束是什么

**文档事实**：在 BFM Viewer 中执行 bit fail map 的分析类操作之前，**bit fail maps 必须已经加载**。A = BFM Viewer 的分析类操作（分析 bit fail maps、指定 analysis area、标记/取消标记 cells）；B = 已加载的 bit fail maps；条件 = 执行这些操作之前。这是数据状态前提型（D2）约束。

**文档事实**：三个任务页的 “Before you begin” 均逐字写作：*“The bit fail maps must have been loaded, as described in Loading bit fail maps into the BFM Viewer.”* 三页分别是 `Analyzing bit fail maps`、`Specifying an analysis area`、`Marking and unmarking cells`。

**文档事实**：父任务页把同一条链写成：*“Once you have loaded the bit fail maps, you can analyze them in a variety of ways.”*；加载页则写：*“Loading the bit fail maps is the first step in analyzing them.”*

## 在什么条件下成立

**文档事实**：适用于 BFM Viewer（文档集为 Memory Test Plus 7.10.2）的三类操作：整体分析 bit fail map、把统计限制到某个 analysis area、对 cell 做标记/取消标记（以及隐藏/重新显示标记）。

**文档事实**：“已加载”指 bit fail map 被装入 BFM Viewer 的 working memory，而不只是文件存在于磁盘。加载页写明：bit fail map 文件必须位于 device directory 下的 `mts/bitmap/bitmap_data/`（device directory 在启动 BFM Viewer 或后续配置时指定）；在 Bit Fail Maps 页把 map 分配到 A 到 G 的某一 layer，点击 Apply 后：*“This loads the chosen bit fail maps into the working memory of the BFM Viewer.”* 加载完成后，BFM States 列表显示 active layers 及其包含的 maps。

**文档事实**：一个 layer 可以放多个 bit fail maps；分析时 BFM Viewer 用 logical OR 合并它们（只要至少一个 map 在该 cell 为 fail，该 layer 就显示 fail）。

**文档事实（例外/分支）**：若 Autoload Mode 被激活，bit fail maps 会自动加载，且不能手动加载；手动加载流程要求先在 Extras 菜单确认 Autoload Mode 已停用。若对单个 map 使用 Fast View，该 map 会自动加载，并从 BFM Layer Assignment 列表中移除其他所有 bit fail maps。

**文档事实（会话范围）**：analysis area 的设定属于 session，session 关闭时丢失（例如切换 device 或退出 BFM Viewer）；要保留必须保存 session。标记了哪些 cells 也属于 session 范围，session 关闭时丢失，除非保存 session。这两点是操作结果的保存条件，不是“必须先加载”的替代条件。

**文档事实**：四个相关页均记 Introduced before SmarTest 6.3.2。

**推断**：该约束的“加载”边界是 BFM Viewer 的 working memory，因此仅把 bitmap 文件放进 `mts/bitmap/bitmap_data/` 并不等于满足前置；文档要求完成 layer assignment 并 Apply。

## 违反了会怎样

**文档事实**：三个任务页只写 “The bit fail maps must have been loaded”，没有给出未加载时的报错文本、错误码或具体失败行为。就此约束的直接后果而言，`文档未覆盖`。

**推断**：若未加载 bit fail maps，分析、指定 analysis area、标记 cells 都没有可作用的数据对象；界面可能显示空列表或无 map 可分析，但文档未描述具体表现，不能据文档断言。

**文档事实**：与“违反前置”不同，文档明确描述了另一种数据丢失：session 关闭后 analysis area 与 marking 信息会丢失，除非保存 session。不要把这条保存要求误写成“未加载 bit fail maps”的后果。

## 出处

- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04_Analyzing_bit_fail_maps.htm`——Before you begin 的逐字前置句； “Once you have loaded ...” 表述；分析动作清单。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04.03_Specifying_an_analysis_area.htm`——同一 Before you begin 前置句；analysis area 属于 session、关闭即丢失。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04.04_Marking_and_unmarking_cells.htm`——同一 Before you begin 前置句；标记信息 session-specific、关闭即丢失。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.03_Loading_bit_fail_maps_into_the_BFM_Viewer.htm`——加载文件路径 `mts/bitmap/bitmap_data/`、layer A–G 分配、Apply 装入 working memory、BFM States 完成标志、Autoload/Fast View 例外、多 map 的 logical OR。

## 相关约束

- **文档事实**：`Loading bit fail maps into the BFM Viewer` 自称是分析的第一步，且分析页把加载写成 Before you begin；这是同一前置链上的顺序要求（D1），当前 wiki 无对应页，记作 `loading-bit-fail-maps-into-the-bfm-viewer`。
- **文档事实**：analysis area 与 marked cells 都必须在 session 关闭前保存，否则丢失；这是另一条独立的保存约束，记作 `bfm-session-must-be-saved-to-preserve-analysis-state`，不要与本页的加载前置混为一条。
- **文档事实**：Autoload Mode 激活时 bit fail maps 自动加载、无法手动加载；手动加载与自动加载在流程上互斥。记作 `bfm-autoload-mode-prevents-manual-load`。
- **文档事实**：三个任务页都属于 BFM Viewer；当前 wiki 没有 `bfm-viewer` 或 `bit-fail-map` 对象页，故相关对象暂用反引号。
