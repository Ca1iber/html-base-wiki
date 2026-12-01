---
type: constraint
title: testName requires matching limits
layer: L1
stage: testmethod
tags: [testmethod, limits, testname, test-table, testflow-limits]
related: [tmlimits, limit, testset-testname, testflow]
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.03.01_Continuity.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.03.02_DpsConnectivity.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.03.04_GeneralPMU.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.03.05_Leakage.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.03.06_OperatingCurrent.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.03.07_OutputDC.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.03.08_ProductionIddq.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.250_TMLimits.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# testName requires matching limits

## 约束是什么

**文档事实**：如果 test method 的 `testName` 参数里定义**新的 test names**，就必须在 test suite 里添加**同名（same test name）的 limits**。原文逐字为：*“If you define new test names in the parameter testName, you need to add limits to the test suite with the same test name.”* 即：A = `testName` 参数中使用的 test name；B = test suite 中同名 limits；条件 = 该 test name 是新定义的（不在已有 test table / testflow limits 里）。

**文档事实**：GeneralPMU 把 `testName` 的用法拆成两条互斥分支：一是直接使用 test table 或 testflow limits 中已有的名字（此时这些名字必须出现在 test table 的 `Test name` 列，或 Flow Data Editor 的 Tests 页 `Test Name` 列）；二是定义新的 test names，此时“After that you need to add the defined test names (limits) to the test suite.” 本页约束针对第二条分支。

**文档事实**：这是名称一致/匹配型（D3）约束，不是顺序前置：limits 必须与 `testName` 用同一个名字，测试方法才能按该名字取到判定限值。

## 在什么条件下成立

**文档事实**：适用于带 `testName` 参数、并在文档中设有 `Limits` 小节的 DC test methods。逐篇核对到 7 个方法页使用完全相同的 “same test name” 句子：Continuity、DpsConnectivity、GeneralPMU、Leakage、OperatingCurrent、OutputDC、ProductionIddq。

**文档事实**：limits 的存放位置有两种：test table 与 testflow limits。Continuity 页写明可以在一个 testflow 中同时使用 test table 和 testflow limits；若同一个 test name 在两处都定义，则使用 test table 中定义的值（test table 优先级更高）。两种存放方式都必须保持 test name 与 `testName` 参数一致。

**文档事实**：Continuity 页另注明：该 test method 支持 test table，但 test names 需要手工输入到参数中；若要用 test table 或 testflow limits 中的名字，必须手工键入。

**文档事实**：引用页为 GUI 操作：`Adding a limit in the Properties view` 与 `Adding a limit on the Tests page`。

**文档事实**：版本信息（取自 Continuity 页）：该 test method Introduced in SmarTest 6.5.4；SmarTest 7.1.1 起，一个 testflow 中混合使用 test table 与 testflow limits 受 TML 2.1.1 支持。

**推断**：该约束在 test suite 组装/参数填写阶段生效，属于“名字必须对上”的静态一致性检查；不是运行期由 sequencer 或硬件状态触发。

## 违反了会怎样

**文档事实**：这 7 个 test method 页只写“需要添加同名 limits”，没有为“未添加”或“名字不一致”给出专门的报错文本、错误码或失败行为。就本约束本身而言，「文档未覆盖」。

**推断**：若 `testName` 中的名字在 test suite 里没有同名 limit，该测试结果就没有对应的判定限值可比对；具体是判失败、跳过判定还是抛出异常，文档未写明，不能据文档断言。

**文档事实（相邻机制，非本约束的直接后果）**：`TMLimits` 类文档在“按 pin 查找 limit”的场景写明，如果 limits 里有 `Pins` 列但没有任何 test 匹配该 pin，执行会报 `Error: no limit found for testsuite=..., testname=..., pin=..., testnumber=...`。这是 TMLimits 查找 API 的行为，不能直接等同于上述 7 个 test method 的 `testName` 规则。

## 出处

- `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.01_Continuity.htm`——`Limits` 节给出逐字约束句；正文给出 test table / testflow limits 混用与优先级；Functional changes 给出版本。
- `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.02_DpsConnectivity.htm`——`Limits` 节给出同一约束句，并指向 Properties view / Tests page 两个加 limit 的操作页。
- `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.04_GeneralPMU.htm`——`testName` 参数说明给出“已有名字必须在 Test name 列 / Tests 页”与“定义新名字后须把 limits 加到 test suite”两条分支；`Limits` 节给出同一约束句。
- `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.05_Leakage.htm`——`Limits` 节给出同一约束句。
- `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.06_OperatingCurrent.htm`——`Limits` 节给出同一约束句。
- `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.07_OutputDC.htm`——`Limits` 节给出同一约束句。
- `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.08_ProductionIddq.htm`——`Limits` 节给出同一约束句。
- `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.250_TMLimits.htm`——相邻机制的 `no limit found for testsuite=..., testname=..., pin=..., testnumber=...` 报错原文。

## 相关约束

- **文档事实**：`test table` 与 `testflow limits` 同名时 test table 优先（Continuity 页）。这不是“必须匹配”的又一条，而是同一名字在两个来源冲突时的取值规则；相关对象见 [[testflow]] 与 [[limit]]。
- **文档事实**：[[tmlimits]] 是测试方法读取 limit 对象的 API；它的“找不到 limit”报错属于查找机制，与本页 `testName` 与 test suite 同名 limit 的约束是相邻但不同的两条规矩（主语与条件不同）。
- **推断**：[[testset-testname]] 涉及 test name 写入 EDL，但该 API 文档未把“必须有同名 limit”写为其依赖；本页不把二者合并。
- **文档事实**：加 limit 的 GUI 路径是 `Adding a limit in the Properties view` 与 `Adding a limit on the Tests page`；当前 wiki 尚无对应页面，暂用反引号记名。
