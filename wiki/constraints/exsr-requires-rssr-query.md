---
type: constraint
title: EXSR 的 search 结果必须由 RSSR? 查询取回
layer: L1
stage: run
tags: [exsr, rssr, dpsr, search-set, search-result, parallel-search]
related:
  - "[[pact]]"
  - "[[pqfc]]"
  - "[[run]]"
  - "[[search-requires-active-sites]]"
sources:
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.121_EXSR_-__EXecute_SeaRch.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.211_RSSR__-__Retrieve_Spec_Search_Results.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.86_DPSR__DPSR__-__Define_Parallel_SeaRch.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# EXSR 的 search 结果必须由 RSSR? 查询取回

## 约束是什么

**文档事实** EXSR（EXecute SeaRch）执行后，每个 search condition 的结果必须用 RSSR?（Retrieve Spec Search Results）查询取回；结果按 search set 编号、按 site 的 query focus 读取。即 A = EXSR 产生的 search 结果，B = RSSR? 查询，条件是「EXSR 之后」。

**文档事实** 源文原句（EXSR 的 Postdependencies）：`The search results must be retrieved with the RSSR? query.` 这是后置依赖，不是执行 EXSR 之前的前置条件。

## 在什么条件下成立

- **文档事实** 该后置依赖约束 EXSR 的结果读取；RSSR? 返回的是「由 EXSR 先前执行的 parallel search」的结果，搜索由 search set number 标识。
- **推断** 形态是后置依赖（D1 的反向）：不是 EXSR 之前要满足 RSSR?，而是 EXSR 之后必须用 RSSR? 读取；EXSR 自身另有 DPSR 定义与 start label 的 D1/D2 前置。
- **文档事实** RSSR? 返回 query focus site 的结果；query focus 由 PQFC 设置。省略 `setup_pinlist` 时，返回所有存在有效结果的 search conditions。
- **文档事实** EXSR 自身的前置（同一页 Predependencies）：search set 必须已经用 DPSR 定义；Errors 还写 `No start label has been defined`。
- **文档事实** 若至少一个 search condition 使用 spec variable，该搜索的 timing 必须 equation based；若所有条件都只用硬件资源（edges），timing 也可以是 fixed。
- **文档事实** primary port：若 spec variable 影响其 period，primary port 必须已由 DPSR 设置；该功能自 SmarTest 7.1.0 起，且 SmarTest 在每次 EXSR 调用结束时恢复原来的 primary port。
- **文档事实** 不同 search set 的结果存放位置不同、互不覆盖：执行 `EXSR 2` 之后，search set 1 的结果仍然存在。
- **文档事实** EXSR 的 active sites 是最后一次 PACT 命令激活的 sites；默认只有第一个 site 是 active。
- **文档事实** offline 模式下，EXSR 为 search set 中的每个 condition 建一个虚构的 transition point，位置在该 condition 的 start 与 stop 值之间 10% 处。

## 违反了会怎样

- **文档未覆盖** 执行 EXSR 后不调用 RSSR?：源文没有把「不取回」写成报错，只写了后置依赖。**推断** 结果仍保留在系统内，但调用方拿不到。
- **文档事实** RSSR? 的 `search_result` 值 `E` 表示 `No result found for the specified pins. Search was not executed or had errors.`；即 EXSR 未执行或出错时，RSSR? 会返回 E。
- **文档事实** RSSR? 的 `pass_value` / `fail_value`：PASS/FAIL 转换中，`pass_value` 是最后一个通过值、`fail_value` 是第一个失败值；FAIL/PASS 转换中顺序相反。只返回 pass 值表示一直通过，只返回 fail 值表示一直失败。
- **文档事实** EXSR 的 Errors：指定的 search set 不存在；没有定义 start label；spec type 为 TIM 或 LEV 且 timing/level setup 不是 equation based，或 spec variables 配置不正确。
- **文档事实** RSSR? 的 Errors：指定的 pin 未配置；某个 selected pin 没有定义 search condition；search set number 缺失或大于 128。

## 出处

- `02_System_reference/02.06_Command_Reference/02.06.02.02.121_EXSR_-__EXecute_SeaRch.htm` — 主源：intro、Predependencies、Postdependencies、Setting the primary port、Errors、Example。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.211_RSSR__-__Retrieve_Spec_Search_Results.htm` — 结果的读取方式、query focus、返回值 P/F/E、Errors。
- `02_System_reference/02.06_Command_Reference/02.06.02.02.86_DPSR__DPSR__-__Define_Parallel_SeaRch.htm` — search set 的定义、编号上限、primary port 的选择规则。

## 相关约束

- **文档事实** EXSR 的前置是 search set 已由 DPSR 定义；DPSR 在指定编号的 search set 不存在时会创建它，上限为 128。
- **文档事实** RSSR? 的结果按 query focus site 返回，focus 由 PQFC 设置，见 [[pqfc]]。
- **文档事实** EXSR 的 active sites 由最后一次 PACT 决定，默认只有第一个 site，见 [[pact]]；同样依赖 PACT active site 状态的约束见 [[search-requires-active-sites]]（该页约束的是 TORN?）。
- **文档事实** RSSR? 只读 EXSR 的结果；它与 EXSR 是 execute / retrieve 的配对。
- **推断** 本页按建页计划归入运行 / 调试阶段，见 [[run]]。
