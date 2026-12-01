---
type: constraint
title: Pin configuration 在测试运行期间不可更改
layer: L1
stage: pin
tags: [constraint, pin, pin-configuration, firmware, test-running, dfpn, conf]
related:
  - "[[pin-configuration-file]]"
  - "[[dfpn]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.03_Pin_configuration_setup_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.11_Errors.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Pin configuration 在测试运行期间不可更改

## 约束是什么

**文档事实**：A = 对 pin configuration 的配置更改（02.06.03 所列的 digital pin、mode context、DPS pin、DC Scale pin、utility line、utility DC pin、pin group/port、pin alias、multi-site 各命令组）；B = firmware 当前没有测试在运行（test not running）。条件：只有在测试未运行时，firmware 才接受这些配置更改；原文 Note「The firmware does not accept any configuration changes while a test is running.」

## 在什么条件下成立

- **文档事实**：形态是 D2 状态前提——不是把命令按顺序写对就行，而是在下发配置命令前必须确认 firmware 已不在 test running 状态。
- **文档事实**：适用范围是 02.06.03 汇总的全部配置命令组：
  - digital pins：`DFPN`、`CONF`、`UDEF`；
  - mode contexts：`CTXT`、`CONF`；
  - DPS pins：`DFPS`、`UDPS`；
  - DC Scale pins：`DFPN`、`UDEF`、`DFPS`、`UDPS`、`PSSL`；
  - utility lines：`DFUT`、`UDUT`、`DFUP`、`UPAS`、`UDUP`；
  - utility DC pins：`CONF`、`DFPN`、`PALS`；
  - pin groups and ports：`DFGP`、`UDGP`、`DFPT`、`UDPT`；
  - pin alias：`DFPR`、`UDPR`；
  - multi-site setups：`PACT`、`PALS`、`PQFC`、`PSFC`、`PSTE`、`STME`。
- **文档事实**：同一 Errors 页的完整清单为：a test is running、the programmed resources are not installed、the programmed resources are already in use、there is no device power supply installed in the system、the sequencer is not in the OFF state、the resistive divider value is out of range。其中只有第一项 "a test is running" 属于本页约束。
- **推断**：因此配置命令的典型下发时机是测试尚未启动或已经停止；文档没有给出「暂停/中断中的测试」是否算 running 的判据。
- **建议**：把 pin configuration 的建立与修改放在测试开始前的 setup 阶段完成，避免在 test running 时下发而被 firmware 拒绝。
- **文档未覆盖**：query（例如 `DFPN?`、`CHIN?`）是否也受 "configuration changes" 限制；原文只写 configuration changes，没有区分 set 命令与 query。
- **文档未覆盖**：哪些具体命令算 "configuration change" 的逐条清单；02.06.03 给出的是命令分组，没有为这条 Note 单独列白名单。

## 违反了会怎样

- **文档事实**：Errors 页写明「An error will be generated if: a test is running」——测试运行期间提交配置更改会生成错误。
- **文档未覆盖**：具体错误文本与错误码；也没有写固件是整条命令拒绝，还是部分参数已生效。
- **推断**：Note 说 firmware "does not accept"，违反时不会静默接受配置；但已下发配置的状态文档未描述。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.03_Pin_configuration_setup_commands.htm` — 主源：Note 原句、全部命令分组、pin configuration 是 level/timing/vector 前置的说明。
- `02_System_reference/02.06_Command_Reference/02.06.03.01.11_Errors.htm` — Errors 清单："a test is running" 等六项。

## 相关约束

- `pin-config-requires-sequencer-off` — 同一 Errors 清单与 `DFPN` 页给出的另一条状态前提：sequencer 必须为 OFF（**文档事实**）。
- [[dfpn]] — 本约束覆盖的配置命令之一；`DFPN` 自身另带 sequencer OFF 前提（**文档事实**）。
- [[pin-configuration-file]] — pin configuration 文件页；02.06.03 指向的 Pin Configuration Example 是该文件形式的示例（**文档事实**）。
- **文档事实**：02.06.03 同页写明 pin configuration 是定义 level、timing、vector 参数的前置（"It is impossible to define level, timing, or vector parameters without the pin configuration."）；这是另一条约束，不与本页的 test-running 条件混用。
