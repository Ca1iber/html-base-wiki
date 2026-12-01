---
type: constraint
title: Site-dependent firmware 命令执行前必须设定 site focus
layer: L1
stage: run
tags: [constraint, run, site-focus, setup-focus, query-focus, psfc, pqfc, multisite]
related:
  - "[[pqfc]]"
  - "[[psfc]]"
  - "[[site-control-window]]"
  - "[[pals]]"
  - "[[pals-before-other-setup]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.01.05_Site_dependent_firmware_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.191_PSFC__PSFC__-__Parallel_Setup_FoCus.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.180_PQFC__PQFC__-__Parallel_Query_FoCus.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.27.01_The_states_of_the_sites.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Site-dependent firmware 命令执行前必须设定 site focus

## 约束是什么

**文档事实**：A = 执行 site-dependent firmware 命令（02.06.01.05 表格所列、会使用 site focus 的命令）；B = 目标 site 已处于相应的 site focus 中——命令侧的 setup focus 和/或查询侧的 query focus。条件：执行命令前必须先设定 site focus；原文「This topic lists the firmware commands, which make use of the site focus. That means you have to set the site focus before you can execute the command.」

## 在什么条件下成立

- **文档事实**：site focus 有两种用途，02.06.01.05 的表格按两列逐命令标 Yes/No：
  - **Command site focus（setup focus）**：命令配置“拥有 setup focus 的 sites”的 setup。setup focus 由 `PSFC` 设置或取消；默认所有 sites 都有 setup focus。
  - **Query site focus（query focus）**：命令只检索/显示当前 focus 的 site 的 setup 与 results；同一时刻只有一个 site 在 focus。query focus 由 `PQFC` 定义。
- **文档事实**：表格中的命令并非都需要两种 focus。例如 `DCCH`、`DCVH`、`DFCT` 的 Command site focus 为 Yes、Query site focus 为空白；`CHER?`、`CHFA?`、`CTST?`、`CYCI?`、`DCRE?`、`DCRS?`、`DCST?` 的 Command site focus 为空白、Query site focus 为 Yes；`BSVR`、`CFCF`、`CLMP`、`DCEL`、`DFSP`、`DFTD`、`DPSE`、`DPSR` 两列都是 Yes。完整逐命令清单以 02.06.01.05 的表格为准。
- **文档事实（setup focus 的例外）**：部分 setup 命令不理会 setup focus，始终改所有 sites 的 setup data。遵守 setup focus 的是 timing 与 level setup 命令；多数 vector setup 命令不遵守（但 `VECD` 与 `VECC` 例外）。
- **文档事实（query focus 的默认值）**：pin configuration 加载后，query focus 设为第一个可用 site，可能不是 site 1。"The states of the sites" 页把默认描述为“第一个在 MCDIgnore 文件中没有列出通道的 site”。
- **文档事实（不可用 site）**：因 pin configuration 有缺陷而不可用的 site，不能被 enable、activate，也不能接收 result focus；只能对 available sites 设置状态。
- **文档事实（设置方式的 CAUTION）**：`PQFC` 实现 multisite 的 tpi interface，应使用 tpi call 而不是 `PQFC` firmware command。直接使用 `PSFC` 可能使 Site Control window 显示不正确的 active 信息，导致以为 inactive 的 sites 被 site control FW 命令更新，产生不良结果甚至 damage；site control 应通过 Site Control window 或 test method APIs 完成。
- **推断**：因此“设定 site focus”不一定要显式下发 `PSFC`/`PQFC`：默认 focus 已覆盖目标 site 时条件已满足，只有目标 site 不在 focus 时才需要改 focus。
- **建议**：多 site 测试时，在 site-dependent 命令前确认目标 site 在相应 focus；不确定默认值时用 `PSFC?` 查 setup focus、用 `PQFC?` 查 query focus，再决定是否改 focus。
- **文档未覆盖**：focus 与 enable/active 状态的完整交互；文档把 Enable、Active、Focus 分节，本页只取 Focus 相关句，未展开 enable/active 的联动。

## 违反了会怎样

- **文档未覆盖**：02.06.01.05 与 Focus 节没有写“未设定 site focus 就执行命令”会报什么错、得到什么结果。
- **文档事实（设置 focus 本身的失败路径，不是命令执行）**：`PQFC` 对不可用 site 返回 warning，且 query focus 不变；若该 site 的 pins 未全部由 `PALS` 分配通道，`PQFC` 生成 error。
- **文档事实（PSFC 直接使用的风险）**：可能造成 Site Control 显示与真实 active 状态不一致，使本应 inactive 的 sites 被更新，产生不良结果甚至 damage。
- **推断**：focus 错时最可能的表现是命令作用到非目标 site、或查询读到非目标 site 的数据，而不是报错；文档没有把这一点写成错误条件。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.01.05_Site_dependent_firmware_commands.htm` — 主源：site-dependent 命令定义、必须设定 site focus 的原句、Command/Query site focus 逐命令表格。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.191_PSFC__PSFC__-__Parallel_Setup_FoCus.htm` — setup focus 由 `PSFC` 设置/取消、默认所有 sites、timing/level 与 vector setup 命令的遵守差异、PSFC CAUTION。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.180_PQFC__PQFC__-__Parallel_Query_FoCus.htm` — query focus 由 `PQFC` 定义、只有一个 site、pin configuration 加载后的默认、tpi CAUTION、warning/error。
- `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.27.01_The_states_of_the_sites.htm` — Focus 节：只有一个 site 在 focus、默认 site 的 MCDIgnore 判据、不可用 site 不能接收 result focus。

## 相关约束

- [[pqfc]] — query focus 的命令页；`PQFC` 设置 query focus、`PQFC?` 查询当前 query focus（**文档事实**）。
- [[psfc]] — setup focus 的命令页；timing/level 与 vector setup 命令是否遵守 setup focus 的例外在 `PSFC` 页（**文档事实**）。
- [[site-control-window]] — site focus 的 GUI 入口；文档建议 site control 通过 Site Control window 或 test method APIs 完成（**文档事实**，见 `PSFC` CAUTION）。
- [[pals]] — `PQFC` 的 error 条件要求该 site 的 pins 已全部由 `PALS` 分配通道（**文档事实**，见 PQFC Errors）。
- [[pals-before-other-setup]] — `PALS` 在其它 setup 之前的前置页；与本页的 PALS→PQFC 关系方向一致（**文档事实**）。
