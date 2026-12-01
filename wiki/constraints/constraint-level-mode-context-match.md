---
type: constraint
title: Level 侧 mode context 必须与 timing/vector setup 一致
layer: L1
stage: level
tags: [mode-context, level, timing, pattern, consistency]
related:
  - "[[gctx]]"
  - "[[ctxt]]"
  - "[[conf]]"
  - "[[level-setup-tool]]"
  - "[[timing-setup-tool]]"
  - "[[wavetable]]"
  - "[[timing-equation-set]]"
  - "[[level-spec]]"
  - "[[timing-spec]]"
  - "[[constraint-timing-mode-context-match]]"
  - "[[execution-context-requires-firmware-definition]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.03.01_Mode_contexts.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.04.02.02_Mode_context_in_level_setup.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.129_GCTX__-__Get_ConTeXt.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Level 侧 mode context 必须与 timing/vector setup 一致

## 约束是什么

**文档事实**：A = 一个 test 在 **level setup** 中所选用的 mode context；B = 同一 test 在 **timing setup** 与 **vector setup** 中所选用的 mode context。条件：该 test 的 setup 使用了模式上下文时，A 与 B 必须相同——文档原句「The selected context must be the same for all setup components.」（`02.06.03.01.03.01`）。

**文档事实**：模式上下文不是全局只有一个；「Which of these contexts is to be used in a test, must be specified separately for the level, the timing and the vector setup.」即 level、timing、vector 三处分别指定，再要求三处取值一致。

## 在什么条件下成立

- **文档事实**：适用于使用用户自定义 mode context 的 test/setup；未指定时系统假定 `DEFAULT` context（"The DEFAULT context is assumed when no user defined mode context is specified."）。
- **文档事实**：level 侧的 context 用关键字 `MODECONTEXT "context name"` 指定，该行必须紧跟在 `EQNSET` 行之后；定义后会显示在 Level Setup editor 的 Context 字段（`02.06.05.01.04.02.02`）。
- **文档事实**：若 pin configuration 与 level setup 使用用户自定义 context，则也必须为这些 context 定义 timing（"If you use user defined mode contexts in the pin configuration and level setup, you must also define the timing for these contexts."）（`02.06.05.01.04.02.02`）。
- **文档事实**：timing 侧要求在 wavetable 和 equation set 两处指定 context，且二者相同；vector 侧 label（pattern）的 context 由 `SQLA` 命令的 `PARA_MCTX` 属性定义（`02.06.03.01.03.01`）。
- **文档事实**：用户自定义 context 在 pin configuration 中用 `CTXT` 创建，新 context 是 `DEFAULT` 的副本，随后可用 `CONF` 修改；同一 pin configuration 可定义多个 context（`02.06.03.01.03.01`）。
- **文档事实**：可用 `GCTX?` 查询单个 setup component 的 context（`TIM`/`LEV`/`WAVE`/`LBL`/`SPCF`），或用 `GCTX? CURR` 查询当前 primary sets 与 current start label 的 context（`02.06.02.02.129`）。
- **文档事实**：`GCTX? CURR` 的 context「只有在所有 primary sets（`SPRM` 定义）与 current start label（`SQSL` 定义）都关联同一 mode context 时才正确」；若存在 primary multi-port specification，还要求该 specification 所有 port 的 context 相同（`02.06.02.02.129`）。
- **推断**：这是跨组件的**值匹配（D3）**，不是书写顺序；文档把保证责任交给用户，未描述系统自动同步或自动改写其它组件的 context。

## 违反了会怎样

- **文档事实**：文档未给出针对 level/timing/vector context 不一致的专门报错，只写「It is up to the user to ensure that this condition is met.」（`02.06.03.01.03.01`）。
- **文档事实**：`GCTX? CURR` 在 context 不正确（各组件未关联同一 context）时返回空字符串（"GCTX? returns an empty string"）（`02.06.02.02.129`）。
- **文档未覆盖**：context 不一致时 test 结果或硬件行为的具体说明。
- **建议**：发 test 前用 `GCTX? CURR` 做总检查，或按 `GCTX? LEV`、`GCTX? TIM`、`GCTX? WAVE`、`GCTX? LBL` 分项比对。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.03.01.03.01_Mode_contexts.htm`（总述：三处分别指定且必须相同，`PARA_MCTX`）
- `02_System_reference/02.06_Command_Reference/02.06.05.01.04.02.02_Mode_context_in_level_setup.htm`（level 侧 `MODECONTEXT` 位置与用户 context 的 timing 要求）
- `02_System_reference/02.06_Command_Reference/02.06.02.02.129_GCTX__-__Get_ConTeXt.htm`（查询手段与 `CURR` 的正确性判据）

## 相关约束

- **文档事实**：[[constraint-timing-mode-context-match]] 是 timing 内部更具体的一条——wavetable 与 timing equation set 必须同一 context。
- **文档事实**：[[gctx]] 提供本约束的查询手段；[[ctxt]] 创建用户 context；[[conf]] 在 context 内配置 pin 类型与操作模式。
- **推断**：[[execution-context-requires-firmware-definition]] 名字相近但对象不同——mode context 属于 setup 数据，execution context 属于 sequencer 运行期，二者不可混用。
