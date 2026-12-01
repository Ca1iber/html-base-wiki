---
type: concept
title: Timing Setup Commands（时序命令族的层次组织）
tags: [concept, timing, command, eqsp, fixed-timing, specset, runtime]
related:
  - "[[timing]]"
  - "[[mapping-timing]]"
  - "[[timing-file]]"
  - "[[timing-master-file]]"
  - "[[timing-equation-set]]"
  - "[[wavetable]]"
  - "[[timing-specification]]"
  - "[[eqfs]]"
  - "[[eqsp]]"
  - "[[sprm]]"
  - "[[aprm]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.06_Timing_Setup_Commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01_Concepts_of_timing_setup.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.01_Waveform_Shapes_and_Edge_Delays.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.02_Data_organization_of_equation_based_timing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.02.01_Timing_equation_set_reference.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.03_Defining_waveform_shapes.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.03.04_Handling_waveform_definitions_at_the_firmware_level.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.04_Setting_delays_and_periods.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.04.01_Specifying_the_period.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.04.02_Setting_the_edge_delays.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.05_Defining_the_timing_specification.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.05.01_Consistency_checks_for_edge_delays.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.05.02_Changing_the_runtime_values_of_base_variables.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.05.03_Multiport_timing_specifications.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.06_Dealing_with_rounding_problems_in_multiport_setups.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.07_Fixed_timing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.07.01_Data_organization_of_fixed_timing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.07.02_Defining_waveform_shapes.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.07.03_Defining_the_period.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.01.07.04_Defining_the_Edge_Delays.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02_List_of_timing_setup_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.01_APRM_-__Activate_PRiMary_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.02_BWDF__BWDF__-__Break_Waveform_DeFinition.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.03_BWDS__BWDS__-__Break_Waveform_Definition_String.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.04_CDCP__-__Cycle_Device_Cycle_Parameter.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.05_CLKR__CLKR__-__CLocK_Resolution.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.06_DCDT__DCDT__-__Device_Cycle_DefaulT.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.07_DCUD_-__Device_Cycle_UnDefine.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.08_DFCR__DFCR__-__DeFine_Clock_Routing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.09_DPRT__DPRT__-__Default_PRimary_Timing_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.10_DSCP__DSCP__-__Define_System_Control_Parameter.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.11_EDDC__-__EDge_in_Device_Cycle.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.12_EDSP__EDSP__-__EDge_SPecification.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.13_EQFS_-__EQuation_FileS_command_transfer.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.14_EQSP__EQSP__-__EQuation_SPecification_transfer.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.15_ETDS__ETDS__-__Edge_Timing_Definition_String.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.16_ETIM__ETIM__-__Edge_TIMing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.17_EUDS__-__Edge_Usage_Definition_String.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.18_EVCK__-__EVent_ClocK.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.19_FTCG__FTCG__-__Functional_Test_ConfiGure.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.20_PCLK__PCLK__-__Pin_CLocK.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.21_PDIV__-__Period_DIVider.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.22_RCLK__-__Reference_CLocK_source.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.23_RSET_-__ReSET.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.24_SCLK__-__System_CLocK_query.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.25_SDSC__-__Set_number_DeSCriptions.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.26_SPCP__-__SPeCification_Port_list.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.27_SPEC__-__SPECification.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.28_SPRM__SPRM__-__Set_PRiMary_sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.29_SPST__-__SPecset_STatus.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.30_STRS__-__Spec_TRansition_Search.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.31_SVLR__SVLR__-__Spec_VaLues_at_Runtime.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.32_TSUS__TSUS__-__Timing_Sets_USed.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.33_TSUX__TSUX__-__Timing_Sets_Used_eXtended.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.34_UPTD__UPTD__-__UP_To_Date.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.35_VCLK__-__Verify_CLocK.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.36_VDCG__-__Verify_Device_Cycle_for_Group.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.37_VTIM__-__Verify_TIMing.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.38_VWFG__-__Verify_WaveForms_in_Groups.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.39_VWFS__-__Verify_WaveForm_Sets.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.40_WAVE__WAVE__-__WAVEform.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.41_WFDF__WFDF__-__WaveForm_DeFinition.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.42_WFDS__WFDS__-__WaveForm_Definition_String.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.43_WFUD_-__WaveForm_UnDefine.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.44_WRST_-__Waveform_ReSeT.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.45_WSDM__WSDM__-__Waveform_Set_Display_Mode.htm
  - 02_System_reference/02.06_Command_Reference/02.06.06.02.46_WSUS__WSUS__-__Waveform_Sets_USed.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Timing Setup Commands（时序命令族的层次组织）

> 把 timing 命令当成一排平铺的编辑命令，就会用错层：equation-based 的 setup 是整块数据，
> firmware 命令通常只能查询或改 runtime 值；能用命令“改”的，多数并不会写回 setup 文件。

## 是什么

**文档事实**：这一族命令的覆盖范围由种子页定义：

> The timing setup for a device defines the waveforms that can be sent to the pins of the DUT during a test, and the possible period lengths, that is, the possible lengths of the tester cycle, which is the time span used for executing one waveform.

**文档事实**：SmarTest 的标准 timing 是 equation based，但存在另一种组织形式：

> The standard timing setup of SmarTest is equation based. This means that you can use variables in the definitions of edge positions and period lengths, which considerably enhances the flexibility of the setup. It is also possible to define a fixed timing where edge positions and period length are defined as constants.

两种形式的根本差别不在功能多少，而在**定义数据的粒度**：

> With fixed timing, each setup element is defined by calling a firmware command. With equation based timing, the setup elements are part of larger data blocks that are downloaded to the tester as a whole.

**文档事实**：equation-based 的“整块”指三类数据集合——equation set（timing set 与变量定义）、wavetable（波形形状）、timing specification 里的 spec set（变量值）。`02.06.06.01.02` 把边界写得很硬：

> The data collections are downloaded with the EQFS and EQSP commands. The collections themselves cannot be edited with firmware commands. But you can query their content with firmware commands, and also change definitions at runtime.

**文档事实**：fixed timing 是另一种数据模型。数据按波形集（waveform set）编号组织，一个波形集含一套波形形状（logical/physical waveform、device cycle）和一个或多个 timing set；文档直接给出对应命令：

> Waveform sets can be created and maintained with firmware commands that define the different types of data within the waveform set. Thus, you can define logical waveforms with the WFDS command, physical waveforms with the WAVE command, edge delays with the ETDS command, and periods with the PCLK command.

### 命令族与数据层的对应

下表按“命令管哪一层”分组。具体语法、参数与报错条件在各自的 object 页；这里只给层与边界。

| 命令族 | 代表命令 | 管哪一层 | 明确不管什么 |
|---|---|---|---|
| 整块传输 | [[eqfs]] / [[eqsp]] | 把 equation-based 的 equation set / wavetable / spec set 作为集合 load、save、下载或回读 | `EQSP?` 只回读 binary collection；不能借它逐条编辑集合内容 |
| 波形形状（fixed） | [[wfds]] / `WFDF` / [[wave]] / [[bwds]] / `BWDF` / `WFUD` / `WRST` | waveform set 内的 logical waveform、physical waveform、break waveform | 形状本身不含边沿位置；边沿位置属于 timing set |
| 周期与边沿 | [[pclk]] / [[etds]] / [[etim]] | 某 waveform set /  specification 的某 timing set 的 period 与 edge delay，按 pin 范围生效 | 不改波形形状；在 equation-based 下 `ETDS` 只改 runtime 值 |
| device cycle 表 | [[dcdt]] / `DCUD` | waveform set 的 device cycle 名称：默认名、从表中删除 | `DCUD` 对 waveform table 与 physical waveform table 无影响；equation-based 的 device cycle 定义在 wavetable 里 |
| 容量与内存 | [[dscp]] / [[wsus]] / [[tsus]] / [[tsux]] | 各类参数集实例上限、Sequencer Memory 预留、waveform set / timing set 数量 | 不定义任何 timing 内容；`DSCP` 会清空 Sequencer Memory |
| 时钟与分辨率 | [[clkr]] / [[pclk]] / [[pdiv]] / `SCLK?` / `RCLK?` / `EVCK?` / `DFCR` / `VCLK?` | 请求的 period 如何落到硬件时钟、周期分辨率、port 的事件时钟 | 不改 equation set 里的 period 表达式；`CLKR` 只改 runtime 分辨率 |
| primary set | [[sprm]] / [[aprm]] / [[dprt]] / `FTCG` | 一组 timing / level / waveform / DPS 的选择、激活时机与工具定位 | `SPRM` 不把 set 激活到硬件；`APRM` 不定义集合 |
| 运行时改值 | [[svlr]] / [[etds]] / [[wfds]]+[[wave]] / [[clkr]] | 当前 spec 变量值、runtime 的边沿、波形定义、周期分辨率 | 不修改 setup 文件；生效点是下一次 functional test 或下一次计算，不是持久配置 |
| 查询与校验 | [[vtim]] / [[vwfg]] / [[vwfs]] / [[vdcg]] / `EUDS?` / `EDDC?` / `CDCP?` / [[spst]] / `SPEC?` / `SDSC?` / `SPCP?` / [[uptd]] | 判断 pin 间 period/edge 是否一致、波形集是否兼容、device cycle 是否齐全、set 是否 up-to-date | 只读或返回状态，不改 timing 数据 |
| 搜索辅助 | [[edsp]] / [[strs]] | `EDSP` 指定 timing search 的 leading/trailing 边；`STRS?` 扫描 spec 值找 PASS/FAIL 转变 | 不定义常规 timing |

### 四层数据模型

把上表压成结构，timing 数据实际分四层，混层就是最常见的写错来源：

1. **形状层**：wavetable（equation-based）或 waveform set 里的 logical/physical waveform（fixed）。只回答“这个周期里信号做什么动作”。
2. **位置层**：equation set 里的 timing set 或 fixed timing set。只回答“每个 edge 在周期里的 delay、周期多长”。
3. **值层**：timing specification 里的 spec set，给 base variable 赋值。equation set 只声明 `SPECS`，不赋值。
4. **绑定/选择层**：timing specification 把 wavetable、equation set、spec set 绑成完整 timing；primary set 再决定某个 test 用哪一套。

**文档事实**：形状与位置相互独立：

> SmarTest supports the separation between the shape of a waveform and its edge positions, which are usually called edge delays (relative to the start of the test system cycle). Shape and edge delays of a waveform are defined independently of each other in the timing setup.

**文档事实**：边沿位置是**按 pin**定义的，不是按波形定义的：

> Edge delays are defined for pins, not for individual waveforms. This implies that for a given pin, the position of an edge is the same in every waveform definition where the edge is used.

**文档事实**：值层与 equation set 是分开的；spec set 只存在于某个 specification 内：

> Note that specification sets only exist within a specification. If two different specifications point to the same equation set, their specification sets must have a different specification set number. Due to this, every pair of equation set and specification set numbers uniquely identifies the wavetable of the specification, so that timing specifications can be identified by their equation set number and specification set number.

firmware 用 `specset_id` 指代这套绑定，公式是：

```
(equation_set_nr * 100) + specification_set_nr
```

多 port 时这个数字对换成 specification 名，且必须覆盖全部已配置 pin：

> If the multiport timing specification does not contain all configured pins, the system may crash.

### 容易写错的地方

- **把 `EQSP` 当成“逐条命令”的替代品。** 文档事实：集合本身不能用 firmware 命令编辑，只能查询或改 runtime 定义。改完 runtime 不等于改了 timing setup file。
- **把 runtime 修改当持久配置。** `SVLR` 的“new values are activated at the start of the next functional test”且“does not change the setup value”；`ETDS`“only changes the runtime values, not the setup values specified in the timing set”；`CLKR`“only changes the runtime value of the period resolution”。文档还警告不要混用 `TIMING_SPEC` API 与 firmware 改值命令（前者为 `.restore()` 缓存，后者没有该缓存）。
- **以为 fixed 命令只能用于 fixed timing。** 定义类确有边界：`BWDS` 的“can only be used for fixed timing”（query 可用于 equation-based）。但 `WFDS`/`WAVE`/`WFUD` 在 equation-based 下可改 runtime 波形定义，条件是带 `ALLOW_EQ`；且 `WFDS ALLOW_EQ` 会删掉关联的 physical waveform，必须再用 `WAVE ALLOW_EQ` 补回。
- **把 `SPRM` 当成下载/激活。** 文档事实：`SPRM`“does not activate primary sets in the hardware”，`APRM` 才“activates primary sets in the hardware which were made known to the firmware by the SPRM”。激活还发生在 connect sequence 或 functional test 开始时，`FTCG` 改的是这个激活行为。
- **混淆标识符类型。** fixed 用 waveform set 号；equation-based 用 `specset_id`、wavetable 名或 multiport specification 名。`WSDM` 的文档说明：equation-based 下“you must identify a wavetable instead of a waveform set”，可由名字或 `specset_id` 换算。
- **忽略容量约束。** `WSUS` 的 waveform set 默认 16、最大 16；`TSUS` 的所有 waveform set 合计 timing set 最大 512、默认 256，单个 waveform set 最大 256。`DSCP` 每次调用都清空 Sequencer Memory，必须重新 load device setup。

## 典型用法

下面是**层次顺序示意，不是可执行语法**（具体参数点各 object 页；建议按此顺序核对，而不是照抄）：

```text
# 先定容量与内存（否则后面的编号可能越界）
DSCP / WSUS / TSUS

# equation-based：文件里组装，整块下发
EQNSET + SPECS + EQUATIONS + TIMINGSET   # 位置层与值声明
WAVETBL                                  # 形状层
SPECIFICATION / SPECSET                  # 绑定层：wavetable + equation set + 变量值
CLKR                                     # 可选：显式定周期分辨率
EQSP                                     # 下载 collection

# fixed：逐元素定义
WFDF|WFDS -> WAVE -> BWDS                # 形状层
PCLK                                     # 周期
ETDS                                     # 边沿（CLKR 可显式定分辨率）

# 两层共用的选择/激活
SPRM specset_id 或 waveform_set, timing_set
APRM                                     # 或由下一次 functional test / connect sequence 自动激活

# 只在需要时：runtime 覆盖，不落盘
SVLR / ETDS / WFDS+WAVE(ALLOW_EQ) / CLKR
```

**读法**：`EQSP` 之前的所有行是 setup file 的内容；`SVLR` 等最后一行只改当前运行值。把 runtime 行写回文件是两件不同的事，本子树命令表里没有“由 runtime 反写 setup file”的命令。

## 和谁有关

- **[[timing]]** —— 本阶段的操作流程、Timing Setup Tool / Spec Tool 的 GUI 入口与 46 条 L1 命令的逐条覆盖；本页只给层次地图，不重复流程。
- **[[mapping-timing]]** —— 同一套 timing 数据在 GUI、文件、L1/L2/L3 上的对应关系。
- **[[timing-file]] / [[timing-master-file]]** —— setup file 与多人并行编辑时的拆分/组装。
- **[[timing-equation-set]] / [[wavetable]] / [[timing-specification]]** —— 位置层、形状层、绑定层的文件结构。
- **[[eqfs]] / [[eqsp]]** —— 整块传输层。
- **[[sprm]] / [[aprm]]** —— primary set 的定义与硬件激活；`DPRT` 只用于工具定位，文档明说“for use by the system, not the user”。
- **[[svlr]] / [[etds]] / [[clkr]]** —— runtime 覆盖层及其不落盘的性质。
- **[[dscp]] / [[wsus]] / [[tsus]] / [[tsux]]** —— 容量与 Sequencer Memory；`TSUX` 只服务于 Test Flow Optimizer。
- **[[vtim]] / [[vwfg]] / [[vwfs]] / [[vdcg]] / [[spst]] / [[uptd]]** —— 一致性查询与状态回读。
- **[[constraint-timing-mode-context-match]]** —— equation set 与 base wavetable 必须同 mode context，属于绑定层的约束。
- **[[wave-requires-logical-waveform]]** —— fixed timing 下 `WAVE` 必须先有 logical waveform；`WFDF` 的 Postrequisites 也要求 `WAVE`。
- **[[cdcp-requires-sqsl]]** —— `CDCP?` 回读执行过的 device cycle 前必须先 `SQSL` 并定义 primary sets。

## 版本

- 本命令族各概念页的 `Functional changes` 普遍写 **Introduced before SmarTest 6.3.2**。
- **SmarTest 6.5.2**：`02.06.06.01.01` 与 `02.06.06.01.03` 的 `Functional changes` 都写 “Logical waveforms are no longer supported.” 但 `01.03.04` 与多条命令页仍按 logical/physical waveform 二元组描述 firmware 内部模型；两处并存，文档未解释。
- **ETIM 被 ETDS 取代**：`ETDS` 页写 “supersedes the command ETIM from release 2.0 for waveforms with more than 6 edges”；`ETIM` 页写 “replaced ... from release 2.1 onwards when 14-edge setups are used”。两页的版本号与边沿数不一致。
- **BWDF 被 BWDS 取代**：`BWDF` 页写 “replaced by BWDS from release 2.1 onwards when 14-edge setups are used”，且 pin/waveform set 超过 6 个 edge 时定义命令被禁用，`BWDF?` 最多返回前 6 条。
- **DSCP** 取代旧命令 `CNTR`；SmarTest 7.10 中 master clock 固定（375 MHz），master clock period 固定，多 clock domain 应使用不同 `period_res`。
- **7.0.3** 引入 pin exclusion；**7.2.0** 废弃 `soc_mts` 关键字（`02.06.06.01.02.01`）。
- 文档未写 fixed timing 被废弃；本 wiki 面向 SmarTest 7.10.3，未在机台上验证。

## 出处

- `02.06.06_Timing_Setup_Commands.htm` —— 种子；timing setup 的范围、equation-based 与 fixed 的总体差别。
- `02.06.06.01_Concepts_of_timing_setup.htm` —— 原理子树索引（7 个子话题）。
- `02.06.06.01.01_Waveform_Shapes_and_Edge_Delays.htm` —— shape 与 edge delay 分离、wavetable/timing set 分工。
- `02.06.06.01.02_Data_organization_of_equation_based_timing.htm` —— 三类数据集合、EQFS/EQSP 下载、集合不可用 firmware 编辑、`specset_id` 公式。
- `02.06.06.01.02.01_Timing_equation_set_reference.htm` —— equation set 结构、容量、关键字、timing set 格式。
- `02.06.06.01.03_Defining_waveform_shapes.htm` —— waveform shape 的存储与格式、differential 处理。
- `02.06.06.01.03.04_Handling_waveform_definitions_at_the_firmware_level.htm` —— firmware 内部的 logical/physical/device cycle 三元组与 `ALLOW_EQ` 两步改法。
- `02.06.06.01.04_Setting_delays_and_periods.htm` —— period/edge 属于 timing set，`CTIM` 运行期切换。
- `02.06.06.01.04.01_Specifying_the_period.htm` —— 全局与 pin 专用 period、multiport 限制。
- `02.06.06.01.04.02_Setting_the_edge_delays.htm` —— edge delay 按 pin 而非 waveform。
- `02.06.06.01.05_Defining_the_timing_specification.htm` —— specification 的组合内容、`SVLR` 相关命令入口。
- `02.06.06.01.05.01_Consistency_checks_for_edge_delays.htm` —— `CHECK` 的 edge distance / edge order 检查。
- `02.06.06.01.05.02_Changing_the_runtime_values_of_base_variables.htm` —— 单变量 `SVLR` 与多变量 spec value set（`DSVS`/`BSVR`/`BSVE`，后者不在本子树命令表）的两步法。
- `02.06.06.01.05.03_Multiport_timing_specifications.htm` —— multiport spec 按名标识、必须覆盖全部 pin。
- `02.06.06.01.06_Dealing_with_rounding_problems_in_multiport_setups.htm` —— period 分数导致的 SCLK 溢出与比例失真。
- `02.06.06.01.07_Fixed_timing.htm` —— fixed timing 的常量约束与逐元素命令模型。
- `02.06.06.01.07.01`–`.04` —— fixed timing 的 waveform set 结构、`WFDS`/`WAVE`/`BWDS`、`PCLK`、`ETDS` 示例。
- `02.06.06.02_List_of_timing_setup_commands.htm` —— 46 条命令的完整索引。
- `02.06.06.02.01`/`.02`/`.03` —— `APRM`、`BWDF`、`BWDS`：激活语义、break waveform、fixed/equation 的可用边界。
- `02.06.06.02.04`/`.06`/`.07`/`.11` —— `CDCP?`、`DCDT`、`DCUD`、`EDDC?`：device cycle 的回读、默认名、删除与 edge 查询。
- `02.06.06.02.05`/`.08`/`.10`/`.18`/`.21`/`.22`/`.24`/`.35` —— `CLKR`、`DFCR`、`DSCP`、`EVCK?`、`PDIV?`、`RCLK?`、`SCLK?`、`VCLK?`：时钟、分辨率、容量层。
- `02.06.06.02.09`/`.19`/`.28` —— `DPRT`、`FTCG`、`SPRM`：primary set 的定位、激活行为、定义。
- `02.06.06.02.12`/`.30` —— `EDSP`、`STRS?`：搜索边与 spec 转变搜索。
- `02.06.06.02.13`/`.14` —— `EQFS`、`EQSP`：临时文件 load/save 与 binary collection 下载/回读。
- `02.06.06.02.15`/`.16` —— `ETDS`、`ETIM`：running 值修改与旧命令替代关系。
- `02.06.06.02.17`/`.25`/`.26`/`.27`/`.29`/`.34` —— `EUDS?`、`SDSC?`、`SPCP?`、`SPEC?`、`SPST?`、`UPTD`：查询/状态层。
- `02.06.06.02.20`/`.32`/`.33`/`.46` —— `PCLK`、`TSUS`、`TSUX`、`WSUS`：周期与集合容量。
- `02.06.06.02.23` —— `RSET`：按文件类型恢复 power-on 默认。
- `02.06.06.02.31` —— `SVLR`：runtime spec 值、`TIMING_SPEC` API 混用警告。
- `02.06.06.02.36`–`.39` —— `VDCG?`、`VTIM?`、`VWFG?`、`VWFS?`：四类一致性校验。
- `02.06.06.02.40`–`.45` —— `WAVE`、`WFDF`、`WFDS`、`WFUD`、`WRST`、`WSDM`：fixed 波形定义、运行期改法、标识符换算法。
