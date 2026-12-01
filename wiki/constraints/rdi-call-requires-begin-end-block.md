---
type: constraint
title: copyLabel() 调用必须位于 RDI_BEGIN()/RDI_END() 块内
layer: L1
stage: testmethod
tags: [constraint, smartrdi, testmethod, pattern, rdi-begin, rdi-end, copylabel]
related:
  - "[[on-first-invocation-begin]]"
  - "[[pattern]]"
  - "[[testmethod]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.01.01.04_copyLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.13.08_copyLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.01.02.03_copyLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.05_copyLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.21.08_rdi.tmu__.label__.copyLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.06_copyLabel.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.08.01.04_RDI_BEGIN.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.13.24.09_download.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# copyLabel() 调用必须位于 RDI_BEGIN()/RDI_END() 块内

## 约束是什么

**文档事实**：A = SmartRDI 的 `copyLabel()` 调用（写作 `label("Label").copyLabel(boolVar)`，跟随一个 `label()` 命令）；B = 包围该调用的 `RDI_BEGIN()` / `RDI_END()` 块。条件：`copyLabel()` 必须写在块内部；原文「It must be used inside a RDI_BEGIN()/RDI_END() block.」形态是 D4 位置归属。

## 在什么条件下成立

- **文档事实**：适用范围覆盖六个 SmartRDI 子系统的 `copyLabel()` 文档——PPMU（`rdi.dc()`）、Board ADC（`rdi.dc()`）、DC Scale pins（`rdi.dc()`）、Digital capture（`rdi.digCap()`）、TMU（`rdi.tmu()`）、smartVec（`rdi.smartVec()`）。每篇示例都把调用夹在 `RDI_BEGIN(); ... RDI_END();` 之间。
- **文档事实**：`copyLabel()` 跟随 `label()` 命令，作用是编辑已有 pattern 或从已有 pattern 复制一份再编辑（"One purpose is to save vector memory."）。`boolVar` 为 `true`（默认）时复制已有 pattern 并编辑副本；为 `false` 时直接编辑已有 pattern。
- **文档事实**：`RDI_BEGIN()` 与 `RDI_END()` 定义并包围一个 RDI block；两者 intended to be used in the `ON_FIRST_INVOCATION` block and must always be implemented together。
- **文档事实**：RDI block 内的代码只在 build 后的第一次运行执行（用于生成 pattern 内容），后续运行会跳过；原文警告「DO NOT put any code that you would like to run in EACH execution into RDI_BEGIN()/RDI_END().」
- **文档事实（反向对照）**：`download()` 明确「cannot be put into RDI_BEGIN/RDI_END()」，因为它只能编辑 vector data、不能执行 vectors，且不支持 `insertSub()`；这说明“是否必须在 block 内”是按函数逐一规定的，不能把本页规则外推到所有 RDI 函数。
- **文档未覆盖**：`copyLabel()` 在 block 外调用时的行为或报错；六篇 `copyLabel()` 文档均未写这一情形。
- **文档未覆盖**：`RDI_BEGIN()`/`RDI_END()` 是否允许嵌套、是否允许一个 block 内多次调用 `copyLabel()`；文档示例只给单层块。
- **建议**：把 `copyLabel()` 与其所属的 `RDI_BEGIN()`/`RDI_END()` 作为一个整体编写，不要只把调用拆到块外。

## 违反了会怎样

- **文档未覆盖**：六篇 `copyLabel()` 文档没有为“放在 RDI_BEGIN()/RDI_END() 之外”列任何错误、失败或数据后果。
- **推断**：RDI_BEGIN()/RDI_END() 定义 RDI block 的边界，块外调用不属于该 block，因而不会被当作 block 内容处理；具体表现需按 SmartRDI 实现确认，文档没有描述。
- **文档事实**：block 本身的执行语义是“首次运行生成 pattern、后续运行跳过”，因此把需要每次执行的代码放进 block 会得不到每次执行；这是 `RDI_BEGIN()` 页的警告，不是块外调用 `copyLabel()` 的后果。

## 出处

- `02_System_reference/02.07_Test_Method_Reference/02.07.13.12.01.01.04_copyLabel.htm` — 主源（PPMU 场景）：原文「must be used inside a RDI_BEGIN()/RDI_END() block」、`boolVar` 选项、示例。
- `02_System_reference/02.07_Test_Method_Reference/02.07.13.13.08_copyLabel.htm` — Digital capture 场景的同句与 `rdi.digCap()` 示例。
- `02_System_reference/02.07_Test_Method_Reference/02.07.13.12.01.02.03_copyLabel.htm` — Board ADC 场景的同句与 `rdi.dc()` 示例。
- `02_System_reference/02.07_Test_Method_Reference/02.07.13.12.02.05_copyLabel.htm` — DC Scale pins 场景的同句与 `rdi.dc()` 示例。
- `02_System_reference/02.07_Test_Method_Reference/02.07.13.21.08_rdi.tmu__.label__.copyLabel.htm` — TMU 场景的 `rdi.tmu().label().copyLabel()` 同句与示例。
- `02_System_reference/02.07_Test_Method_Reference/02.07.13.24.06_copyLabel.htm` — smartVec 场景的 `rdi.smartVec()` 示例与同句。
- `02_System_reference/02.07_Test_Method_Reference/02.07.13.08.01.04_RDI_BEGIN.htm` — RDI block 的定义、与 `ON_FIRST_INVOCATION` 的关系、首次/后续运行语义、禁止放每次执行代码的警告。
- `02_System_reference/02.07_Test_Method_Reference/02.07.13.24.09_download.htm` — 反向对照：`download()` 不能放进 RDI_BEGIN/RDI_END。

## 相关约束

- **文档事实**：`download()` 的位置规则与本页相反——它不能放在 `RDI_BEGIN()`/`RDI_END()` 内，只能处理 runtime data 且不能执行 vectors（见 `02.07.13.24.09`）。
- [[on-first-invocation-begin]] — `RDI_BEGIN()`/`RDI_END()` 应放在 `ON_FIRST_INVOCATION` 块内，且两者必须成对实现（**文档事实**，见 `RDI_BEGIN()` 页）。
- [[pattern]] — `copyLabel()` 的 `true/false` 直接决定复制还是直接编辑已有 pattern（**文档事实**，见 `copyLabel()` 参数表）。
- [[testmethod]] — `RDI_BEGIN()`/`RDI_END()` 应放在 Test Method 的 `ON_FIRST_INVOCATION` 块内（**文档事实**，见 `RDI_BEGIN()` 页）。
