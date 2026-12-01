---
type: error
title: External utility power supply 的输出未使能
tags: [error, utility-power-supply, dut-board, diagnostics]
related:
  - "[[utility-power-supplies]]"
  - "[[model-file]]"
  - "[[utility-line-assignments]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.05.06.03_External_utility_power_supply_-_Installation__diagnostics__troubleshooti.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.05.06.01_External_utility_power_supply_-_Capabilities_and_behavior.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.05.06.02_External_utility_power_supply_-_Configuration_and_DUT_board_design.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.05.06_External_utility_power_supply__V93000_systems.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# External utility power supply 的输出未使能

> 症状页：外部 utility 电源的 +5 V / +3.3 V / -5 V 输出未使能/没有输出，或 UTIL 诊断失败/日志显示该电源未被测试时，按本文对号。

## 症状

文档用一句话给出症状与处理入口（`02.03.05.06.03`，`Troubleshooting`）：

```
In case, the power outputs of the external utility power supply are not enabled, do the following:
```

与之相关的诊断现象：

```
The UTIL - Utility connectivity test checks the correct functioning of the external utility power supply.
```

```
When the diagnostic fails or when the external utility power supply is not tested at all you have to check the power supply and the cabling.
```

即：电源的三路输出没有使能；或者跑 UTIL 连通性诊断时失败，日志里根本看不到外部 utility 电源被测试。

## 可能原因

**文档事实**，按 `02.03.05.06.03` 的 Troubleshooting 顺序：

- **电源线未接或电源未打开**：
  > Ensure that the external utility power supply has its power cord connected.
  > Ensure that the external utility power supply is turned on: There is a small switch near the AC input terminal.
- **model file / tester.model 未按实际 wiring board 配置**：
  > Ensure that the model file of SmarTest 7 or the tester.model file of SmarTest 8 is configured for active wiring board; one line should look similar to the following one: utility_lines = ..., type=sequencer_controlled, pogo_size=32
- **DUT 板的 `DSC` / `POG4R` pogo pin 未接到 UGND**，这是打开该电源的前提：
  > Pogo pins "DSC" and "POG4R" of the utility pogo blocks must be connected to UGND. These pins indicate that the DUT board is connected and that 4-row pogo blocks are used that is a prerequisite to turning on the power supply.
  配置文档进一步给出两脚含义：`DSC` 低电平表示 DUT 板已连接，`POG4R` 低电平表示 4-row utility block；每个 utility block 的 `DSC`、`POG4R` 都必须接 UGND（`02.03.05.06.02`）。

**文档事实**，按 `02.03.05.06.01` 的 `Behavior`：以下事件会关断外部 utility 电源；若输出在事件之后没有恢复，这是文档列出的解释。

- `Device is changed in SmarTest 7 or a test program is activated in SmarTest 8`
- `Test Method API UTILITY_POWER_STATUS or the UPOW firmware command of SmarTest 7 or Device Test API IUtilityPower of SmarTest 8 are used to switch it off`
- `The DUT board is undocked`
- `The mode "16 utility lines per pogo block" is selected`
- `Start, normal shutdown, or unexpected shutdown of SmarTest`
- `Power cycle of the test system`
- `Overcurrent condition for more than 100 ms`

**文档事实**：该电源不会因 DUT 板 dock 而自动上电；必须由软件使能（`02.03.05.06.01`）：

```
The supply does not power up on docking the DUT board (you have to do this via the software).
```

**文档事实**：诊断本身可能测不到该电源。外部 utility 电源不在 model file 中配置，诊断先测输出阻抗，只有阻抗测量识别到电源后才做输出电压测试（`02.03.05.06.03`）：

```
The external utility power supply is not configured in the model file. Diagnostics measures therefore the impedance of the supply outputs. The actual tests of the output voltage are performed only if the supply has been detected by the impedance measurements.
```

另：只有 E7010F 诊断互连板能测外部 utility 电源；`E7010E` 及更老的板子测不到（`02.03.05.06.03`，见排查步骤）。

## 排查步骤

1. **查电源线**：确认外部 utility 电源的电源线已连接（`02.03.05.06.03`）。
2. **查电源开关**：确认已打开；AC 输入端子附近有一个小开关（`02.03.05.06.03`）。
3. **查 model file / tester.model**：确认按实际 wiring board 配置，`utility_lines` 行应类似
   `utility_lines = ..., type=sequencer_controlled, pogo_size=32`（`02.03.05.06.03`）。
4. **查风扇自检**：打开 test head 时，外部 utility 电源的风扇应先短暂转动，随后停止（`02.03.05.06.03`）。
5. **装载 32 utility lines/block 的 device**：启动软件并加载使用每 block 32 条 utility line 的 device；文档说明这是用全部 4-row utility block 特性跑诊断的前提（`02.03.05.06.03`）。
6. **用 E7010F 跑诊断**：至少跑 utility line test，诊断互连板用 E7010F；不同版本的 E7010F 都应可用，`E7010E` 及更老的互连板不会测试外部 utility 电源（`02.03.05.06.03`）。文档另注明跑该测试必须 dock E7010F 互连板：
   > To run the test you must dock the E7010F interconnection board.
7. **查日志确认电源确实被测过**：若诊断失败，或外部 utility 电源完全未被测试，文档要求检查电源与线缆（`02.03.05.06.03`）。
8. **诊断通过后再查 DUT 板**：确认 utility pogo block 的 `DSC` 与 `POG4R` 接到 UGND（`02.03.05.06.03`；引脚定义见 `02.03.05.06.02`）。

**文档事实（诊断时的限制）**：`E7010F` dock 着的时候，该电源不容易被使能；`DSC` 和 `POG4R` 的连通性也由诊断测试，而且这些线默认不是低电平（`02.03.05.06.03`）：

```
cannot be easily activated when the E7010F Diagnostics Interconnect board is docked
```

```
The connectivity of the "DSC" and "POG4R" pogo pins is also tested by the diagnostic and these lines are not at low level by default!
```

## 解决 / 绕过

- **电源线/开关**：接好电源线，打开 AC 输入端子附近的小开关（`02.03.05.06.03`）。
- **配置**：把 model file（SmarTest 7）或 tester.model（SmarTest 8）的 `utility_lines` 配成 `type=sequencer_controlled, pogo_size=32` 这类与实际 wiring board 一致的值（`02.03.05.06.03`）。
- **诊断**：加载使用 32 utility lines/block 的 device，用 E7010F（不要用 E7010E 或更老的互连板）跑 utility line test，并在日志中确认外部 utility 电源被测试（`02.03.05.06.03`）。
- **DUT 板**：把每个 utility block 的 `DSC`、`POG4R` 接到 UGND，使系统识别为已连接 DUT 板的 4-row utility block（`02.03.05.06.02`、`02.03.05.06.03`）。
- **软件使能**：该电源不会在 dock 时自动上电。SmarTest 7 用 Test Method API `UTILITY_POWER_STATUS` 或 `UPOW` firmware command，SmarTest 8 用 Device Test API `IUtilityPower` 打开（`02.03.05.06.01`）。使能前提是已安装 DUT 板且 `DSC`/`POG4R` 接到 UGND（`02.03.05.06.01`）。
- **避免文档列出的关断条件**：不要选 `16 utility lines per pogo block` 模式；避免在需要输出时经历 device 切换/测试程序激活、SmarTest 启停、系统 power cycle、DUT 板 undock、过流超过 100 ms（`02.03.05.06.01`）。
- **E7010F dock 状态下使能困难**：文档只说明该限制，未给出在 E7010F dock 时强制使能的具体办法——**文档未覆盖**。
- 文档没有给出清缓存、重启服务、等待超时后重试之类的操作；本页不补。

## 适用边界

- **适用系统**：种子文档的 Supported V93000 systems 表列为 `Smart Scale`、`Pin Scale`、`HSM`（`02.03.05.06.03`、`02.03.05.06`）。
- **版本**：`Introduced in SmarTest 7.2.0`（`02.03.05.06.03`、`02.03.05.06`）。SmarTest 7 用 model file，SmarTest 8 用 tester.model（`02.03.05.06.03`、`02.03.05.06.02`）。
- **接口前提**：外部 utility 电源位于 4-row utility pogo block 的 row C，提供 +5.0 V / +3.3 V / -5.0 V 三路；使用时必须启用 4-row pogo block（`02.03.05.06.01`、`02.03.05.06.02`）。
- **诊断工具**：必须用 E7010F 互连板；`E7010E` 及更老的板子不会测试该电源（`02.03.05.06.03`）。
- **电气限制（文档事实）**：+5.0 V 8 A、+3.3 V 6 A、-5.0 V 6 A；每 pogo pin 最大 1 A；过流持续超过 100 ms 时三路一起关断（`02.03.05.06.01`）。`02.03.05.06.03` 没有名为 `Limits` 的段。
- **主题范围**：种子属于 `External utility power supply (V93000 systems)`；父主题注明在 EXA Scale 系统上外部 utility 电源总是包含在 Utility Board 中（`02.03.05.06`）。本页只复述该文档事实，不据此推断具体机台配置。

## 出处

- `02_System_reference/02.03_DUT_board_design_reference/02.03.05.06.03_External_utility_power_supply_-_Installation__diagnostics__troubleshooti.htm` —— 症状原句、UTIL 诊断说明、Troubleshooting 全流程、E7010F/E7010E 说明、model file 行样例、DSC/POG4R 前置条件、E7010F dock 限制。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.05.06.01_External_utility_power_supply_-_Capabilities_and_behavior.htm` —— 三路输出规格、过流/100 ms 关断、上电与关断触发条件、软件使能接口、DSC/POG4R 上电前提。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.05.06.02_External_utility_power_supply_-_Configuration_and_DUT_board_design.htm` —— 4-row block 配置要求、`DSC` / `POG4R` 的低电平含义与接到 UGND 的要求。
- `02_System_reference/02.03_DUT_board_design_reference/02.03.05.06_External_utility_power_supply__V93000_systems.htm` —— Supported systems、三路输出、EXA Scale 上包含于 Utility Board、Introduced in SmarTest 7.2.0。

## 相关

- external utility power supply 所属的 utility 电源总览、通断行为与 API：[[utility-power-supplies]]
- `utility_lines` 所在的 model file / GLOBAL section：[[model-file]]
- 4-row utility pogo block 的位置与引脚分配：[[utility-line-assignments]]
