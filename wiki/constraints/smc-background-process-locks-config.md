---
type: constraint
title: SMC background process armed/running 期间不得更改或重载 TMLimits 表
layer: L1
stage: run
tags: [constraint, run, smc, smartcalc, tmlimits, background-processing, smc-arm]
related:
  - "[[tmlimits]]"
  - "[[smc-synchronize]]"
  - "[[hidden-upload]]"
  - "[[smc-test]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.231.01_SMC_ARM.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.250_TMLimits.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.10.05_SmartCalc_recommendations.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.10.04.09_Hidden_data_logging.htm
  - 03_Use_cases_and_application_papers/03.01_Performance_Cookbook__How_to_reduce_test_times/03.01.05.05_Hidden_data_logging.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.10.02.02_Thread_safety.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# SMC background process armed/running 期间不得更改或重载 TMLimits 表

## 约束是什么

**文档事实**：A = 更改或重新加载 TMLimits 表（change or reload a TMLimits table）；B = 一个 SMC background process 已经 armed 或正在 running。条件：在 B 成立期间不得执行 A；原文 CAUTION「You must not change or reload a TMLimits table while an SMC background process is armed or running.」

## 在什么条件下成立

- **文档事实**：适用范围是「在 SMC framework 中结合 background processing 使用 TMLimits」的场景；TMLimits 页把这条规则放在 "TMLimits within the SMC framework" 节。
- **文档事实**：同一节给出三条相关规则：
  1. TMLimits 表必须在调用 `SMC_ARM()` 之前载入内存；示例 `tmLimits.load("tmuVerify_limits.csv"); SMC_ARM(XXX);`。
  2. 「Ensure that all required settings are done before an SMC background process is armed.」
  3. 「You must not change or reload a TMLimits table while an SMC background process is armed or running.」
- **文档事实**：同样的 CAUTION 逐字出现在三篇正文：TMLimits、SmartCalc recommendations、Hidden data logging；Performance Cookbook 另有一篇同文副本 `03.01.05.05_Hidden_data_logging.htm`。
- **文档事实**：`getLimit()`、`getLimitRef()`、`getLimitObj()` 从 TMLimits 表取数是 thread-safe 的；被禁止的是 change/reload，不是读取。
- **文档事实**：`SMC_ARM()` arms `SMC_backgroundProcessing()` 并把最多 8 个参数传给它；`SMC_ARM()` 与 `SMC_backgroundProcessing()` 的参数个数和类型必须一致。
- **文档事实**：`SMC_backgroundProcessing()` 只能包含 thread-safe API，如 `SMC_...`、`DSP_...`、`TESTSET` 与 Wave class API，以保证 SmartCalc framework 正常工作。
- **推断**：armed 与 running 都指 background process 尚未结束的状态；文档没有给出两者的精确边界，也没有给出查询该状态的 API。
- **建议**：把所有 `tmLimits.load(...)` 与 settings 放在 `SMC_ARM()` 之前完成；armed 后只通过 `getLimit()`/`getLimitRef()`/`getLimitObj()` 读取，不再 change/reload。
- **文档未覆盖**：`change` 是否包括 `setTestMode()`、`clear()`、无参 `load()` 等所有 TMLimits 写 API；文档只写 "change or reload a TMLimits table"，未逐 API 列举。
- **文档未覆盖**：armed/running 的精确状态定义与检测方法。

## 违反了会怎样

- **文档事实**：CAUTION 明写「Violating this rule may result in invalid data or the crash of the test method.」
- **文档未覆盖**：具体错误码/报错文本；原文用 "may"，未写是否必然出现 invalid data 或必然 crash。
- **文档未覆盖**：若违反后仅部分线程读到旧表，结果应如何判定；文档只给 invalid data / crash 两种可能后果。

## 出处

- `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.231.01_SMC_ARM.htm` — `SMC_ARM()` 的定义（arms `SMC_backgroundProcessing()`）、最多 8 个参数、参数个数/类型必须一致。
- `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.250_TMLimits.htm` — 主源：TMLimits within the SMC framework 的三条规则、thread-safe getters、CAUTION 原句。
- `02_System_reference/02.07_Test_Method_Reference/02.07.10.05_SmartCalc_recommendations.htm` — 逐字重复三条规则与 CAUTION；`SMC_SYNCHRONIZE()` 的收尾说明。
- `02_System_reference/02.07_Test_Method_Reference/02.07.10.04.09_Hidden_data_logging.htm` — 逐字重复三条规则与 CAUTION。
- `03_Use_cases_and_application_papers/03.01_Performance_Cookbook__How_to_reduce_test_times/03.01.05.05_Hidden_data_logging.htm` — Hidden data logging 的 Performance Cookbook 同文副本，逐字重复三条规则与 CAUTION。
- `02_System_reference/02.07_Test_Method_Reference/02.07.10.02.02_Thread_safety.htm` — background process 只能使用 thread-safe API 的规则。

## 相关约束

- [[tmlimits]] — TMLimits 对象页；`load()`、`getLimit*()` 等成员函数与表的结构在对象页展开（**文档事实**）。
- [[smc-synchronize]] — 等待 background 计算结束的同步路径；`SMC_SYNCHRONIZE()` 执行 queued `SMC_TEST()` 并做 binning/data logging（**文档事实**，见 SmartCalc recommendations）。
- [[hidden-upload]] — background process 的 hidden upload 机制；TMLimits 页说明每个 SMC background thread 有自己的 internal LIMIT object（**文档事实**）。
- [[smc-test]] — background 中常用的 `SMC_TEST()`；TMLimits 页的 SMC 示例把 `tmLimits` 作为 `SMC_TEST()` 的实参传入（**文档事实**）。
- **文档事实**：`SMC_ARM()` 页只描述 arm 动作，没有给出解除 armed 的 API。
- **推断**：armed 状态的结束由 background process 结束或 `SMC_SYNCHRONIZE()` 同步流程完成；文档没有把“同步完成即解除 armed”写成原句。
