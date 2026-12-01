---
type: concept
title: Controlling Multiple Sites（多 Site 控制）
tags: [concept, multisite, site-state, setup-focus, query-focus, parallel, result-cache]
related:
  - "[[testmethod]]"
  - "[[run]]"
  - "[[site-control-window]]"
  - "[[on-first-invocation-begin]]"
  - "[[on-first-invocation-end]]"
  - "[[for-each-site-begin]]"
  - "[[for-each-site-end]]"
  - "[[site-focus-required-before-command]]"
  - "[[search-requires-active-sites]]"
  - "[[primary-status]]"
  - "[[psfc]]"
  - "[[pqfc]]"
  - "[[results]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13_Controlling_Multiple_Sites.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.01_Parallel_Execution.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.02_Measurement_Data_Management.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.03_Site-Specific_Setup.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.03.01_Controlling_the_Setup_Query-Focus_Automatically.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.03.01.01_Sharing_Channels_Between_Several_Sites.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.03.02_Controlling_the_Setup-Focus_Manually.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.04_Getting_the_Site_Numbers.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.05_Accessing_Site-Specific_Flags_and_User_Variables.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.06_Site_States_and_Test_Method_Programs.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.07_API_Behavior_on_Multisite_Testing.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.08_Important_Points_on_Multisite_Programming.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.09_Multi-site_Test_Example.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.13.10_How_to_execute_separate_patterns_per_site__Label_per_site.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Controlling Multiple Sites（多 Site 控制）

> 多 site 测试不是「同一段测试程序在每个 site 各跑一遍」：哪些 site 被 setup、哪些被执行、结果从哪个 site 取，由 site 状态和 focus 在每一刻决定。把 first-invocation block 当成每个 site 都会执行，或把 Result API 放进条件分支，都会拿到错数据而不一定报错。

## 语法 / 参数

本概念由一组成对的 L2 API 界定作用域（下表均出自 `02.07.03.13` 的 API 列表）：

| API | 作用域 / 作用 |
|---|---|
| `ON_FIRST_INVOCATION_BEGIN()` — `ON_FIRST_INVOCATION_END()` | first-invocation block：程序第一次被调用时，对所有 site 并行执行 setup 与 test。 |
| `FOR_EACH_SITE_BEGIN()` — `FOR_EACH_SITE_END()` | each site loop block：在 first-invocation block 内，对每个 active site 串行重复 setup。 |
| `FOR_EACH_SITE_BEGIN_WITH_QUERY()` — `FOR_EACH_SITE_END()` | 同上，并允许在循环内串行执行 query（Result API）。 |
| `FOR_SEMI_PARALLEL_TEST_BEGIN()` — `FOR_SEMI_PARALLEL_TEST_END()` | 半并行测试块；半并行分组由 `SEMI_PARALLEL_CONFIG()` 定义。 |
| `SET_TEST_FOCUS()` / `UNSET_TEST_FOCUS()` / `GET_TEST_FOCUS()` | 手工设置 / 取消 / 查询 setup focus（只对有限 API 生效）。 |
| `GET_CONFIGURED_SITES()` / `GET_ENABLED_SITES()` / `GET_ACTIVE_SITES()` | 返回配置 / 启用 / 激活 site 的数量与编号。 |
| `CURRENT_SITE_NUMBER()` | 当前正在执行的 site 编号（单 site 语义，设计用于 each site loop 或 block 外）。 |
| `ON_LAST_INVOCATION_BEGIN()` / `ON_LAST_INVOCATION_END()` | 只在相关页列出；本页所据文本未给行为说明（文档未覆盖）。 |

**文档事实**：除 `GET_TEST_FOCUS`、`GET_CONFIGURED_SITES`、`GET_ENABLED_SITES`、`GET_ACTIVE_SITES`、`CURRENT_SITE_NUMBER` 外，上表的多 site API 在单 site 测试中被忽略——这正是同一份测试方法可以同时兼容单 site 与多 site 的原因。

## 是什么

**总纲**（`02.07.03.13.06`）：

> SmarTest controls which sites are addressed by Setup, Execution, and Result APIs, for achieving multisite testing with maximum performance.

多 site 的核心不是「复制程序」，而是**在执行位置的每个时刻，动态决定 Setup / Execution / Result API 分别作用于哪些 site**。理解错这套寻址规则，配置就会写到错的 site 上，或者从错的 site 取结果。

### site 是分层的状态，不是「存在 / 不存在」

文档定义了以下状态（`02.07.03.13.06`）：

> Configured sites: sites that are configured in the Pin Configuration. They may be called all sites simply.

> Enabled sites: sites that are intended for multisite testing. For the enabled sites only, you can connect or disconnect the devices to the test system resources such as the drivers, analog modules, and so on in a test flow. Especially, the sites where the devices are connected to the test system resources are called connected sites.

> Active sites: sites that are intended for the execution of the test method program currently.

> Setup-focused sites: sites that are addressed by Setup APIs.

> Query-focused site: single site that are addressed by Result APIs.

层次关系是 **configured ⊇ enabled ⊇ connected**，active 是从 enabled 中选出来跑测试方法的那部分：

- **configured** 是 pin configuration 里配过的所有 site，Setup API 的默认兜底范围。
- **enabled** 才允许 connect / disconnect 器件；其中真正连上资源的是 **connected**。
- **binned** 的 site 在 testflow 中被 disable，即不再是 enabled site。
- **active** 是当前要执行测试方法的 site。并行执行时 active 一般等于 enabled；**在 first-invocation block 之外，只有调用测试方法的那个 site 是 active**；串行（serial）执行时同样只有调用者是 active，enabled site 被逐个激活。
- 被 deactivate 的 site 也叫 **masked site**。

**关键陷阱**：enabled 但非 active 的 site，测试方法不会执行，但**数字 pattern 仍然可见**，因为 relay 仍闭合：

> Note that for "enabled" but not "active" sites, the test method is not performed, however, the digital patterns for the devices in the "enabled" sites are, visible, because the relays are still closed.

site 编号可用 `GET_CONFIGURED_SITES()` / `GET_ENABLED_SITES()` / `GET_ACTIVE_SITES()` 取；执行中的 site 用 `CURRENT_SITE_NUMBER()`。这些状态也可以在 Site Control window 中指定（见 [[site-control-window]]）。

### 并行执行模型：first-invocation block 的「一次」语义

多 site 能并行的是 **setup 与 test**；**取结果、计算、判定等 post-test processing 仍是逐 site 串行**的（`02.07.03.13`）。实现方式是把 setup / execution API 包进 first-invocation block：

> In the multi-site test, you can define a block for parallel execution, called the first-invocation block. This block is executed for all sites when the program is run for the first tested site.

> In multisite testing, the system generates the setup conditions for additional sites based on the primary setups, and they are downloaded automatically.

> If you modify any condition of the setup data in the first-invocation block, the condition data for all sites will be overridden as well, and then activated.

「一次」是字面意思：

> The first-invocation block will be executed once only at the first execution of the program.

因此 block 内赋的变量、发出的仪器命令、取的查询结果，**不会**在后续 site 的调用里重放；需要跨调用保留的东西必须放到 block 外（见下文数据隔离）。可以定义多个 first-invocation block，每个都只在首次执行时跑一次。

放在 block **外**的 setup 修改同样对所有 site 生效，但每次调用都串行执行一遍，只是拖慢速度：

> Note that any modification of the setup condition outside the first-invocation block is also valid for all sites. However, the modification is executed sequentially each time the program is executed for all sites. That is, all it does is slow down the execution of the testmethod-based testsuite.

**并行能力的边界**（`02.07.03.13.01`）：

- 用 PMU 做 DC 测量时，只有 **Pin PMU 的 global pass/fail** 能真正并行；per-pin pass/fail、值测量、system PMU 测量都不能并行。即使把这些 API 写进 first-invocation block，系统也会自动改为对 active site 串行执行。
- **testflow 的优化不影响测试方法程序的并行**：`Note Optimizing the testflow has no effect on the parallel execution of the test method program. It only affects the DC measurements in the test method program.`
- 硬件资源不足以让所有 site 真正并行时，用半并行（semi-parallel）：`FOR_SEMI_PARALLEL_TEST_BEGIN/END` 限定测试块，`SEMI_PARALLEL_CONFIG()` 定义分组。

**`TEST` API 的行为也随执行次序变化**（`02.07.03.13.07`）：首次执行时，即使测试 fail 且 `continue` 参数为 FALSE，程序也不会立刻返回 testflow 层；后续执行 fail 时会立即转到下一个 site 的测试；最后一次执行 fail 时立即返回 testflow 层。**推断**：这意味着「首个 site 失败就停」的直觉在多 site 下不成立，判错/停测逻辑要按这个次序设计。

### focus：Setup API 写给谁，Result API 读谁

site-specific setup 依靠 **setup focus**；site-specific 取数依靠 **query focus**（`02.07.03.13.03`）：

> The setup-focus state is for performing the site-specific setup, and the query-focus state is for performing the site-specific retrieve.

自动切换发生在 each site loop block 中。文档明确说这是「为做 site-specific setup 才需要理解」的概念：

> To achieve the site-specific setup, the system switches a site in the active sites serially in the each site loop block automatically. This is called "change the setup-focused site". You need to understand this concept for the site-specific setup only.

> Therefore, in the each site loop block, setup APIs are executed for the setup-focused site only. Note that the enable and active states of the sites are not changed even if the setup-focused site is changed.

> Result APIs in the each site loop block are executed for the site as same as the setup-focused site. In this case, it is called the query-focused site.

**寻址规则汇总**（文档事实，`02.07.03.13.06`）：

| 代码位置 | Setup（除 CONNECT / DISCONNECT / routing） | CONNECT / DISCONNECT / routing | Execution | Result |
|---|---|---|---|---|
| first-invocation block | 所有 configured site（对 binned site 也有效） | 所有 enabled site | 所有 connected site | active site 中编号最小者（first tested site） |
| each site loop block | 对 active site 逐个串行；每次一个 setup focus | 所有 enabled site | 所有 connected site | 随 setup focus 逐个切换的 query focus |
| first-invocation block 外 | 所有 configured site，每次调用都执行 | 所有 enabled site，每次调用都执行 | 所有 connected site，每次调用都执行 | 当前调用程序的 site |

**手工 focus**（`02.07.03.13.03.02`）：`SET_TEST_FOCUS()` / `UNSET_TEST_FOCUS()` 可在 first-invocation block 内（each site loop 之外）改变 focus；`GET_TEST_FOCUS()` 取当前 setup-focused site。但手工 focus **只对有限的一组 API 生效**：`Primary.getLevelSpec()`、`Primary.getTimingSpec()`、`Analog.AWG()`、`Analog.DGT()`、`Analog.TIA()`、`Vector()`。其他 API 的 site-specific 设置必须用 each site loop block 或 semi-parallel block。focus 改动在测试方法程序执行结束时自动取消。**建议**：按文档示例，先 `GET_TEST_FOCUS(sites)` 保存原状，改完再用 `SET_TEST_FOCUS(sites)` 恢复，避免影响同一 test suite 中后续代码。

first-invocation block 之外没有 each site loop 的自动切换，query focus 就是当前调用程序的 site；`PUT_DEBUG` 只对 Site Control window 中指定的 focus site 生效（`02.07.03.13.07`）。

L1 侧有同一语义的 firmware 命令 `PSFC` / `PQFC`（并行 setup focus / query focus），见 [[psfc]]、[[pqfc]] 与 [[site-focus-required-before-command]]。

### 数据隔离之一：Result 缓存以 site 为键，必须无条件读取

Result API 的多 site 行为是**先对全部 site 缓存、再按 site 取**（`02.07.03.13.02`）：

> The following Result APIs store the measurement data of all sites into the cache temporarily at the first execution. They can read the measurement data of each site from the cache each time the Result APIs are executed for the particular site.

缓存数据的身份由多个维度共同确定：

> The result data in the cache is identified by site number, used memory area in resource, kind of resource, order of measurement (n-th measurement), and so on.

因此出现了一条硬性编程规则：

> Therefore, do not call the Result APIs conditionally in the test method program, because if a certain Result API is not executed from the result of a conditional branch at the first execution, the cache does not have any corresponding measurement data of all sites, and the Result API will get unknown data at subsequent executions.

受这条规则约束的 Result API（`02.07.03.13.02`）：

- `Analog.DGT(pin).getWaveform()`
- `Analog.TIA(pin).getResult()` / `.getMean()` / `.getMin()` / `.getMax()` / `.getJitter()`
- `ANALOG(set).DGT(pin).getWaveform()`，以及 `ANALOG(set).TIA(pin)` 的上述五种取数函数
- `Vector(variable).getVector()`
- `GET_FUNCTIONAL_RESULT(pin)`（对象页见 [[get-functional-result]]）

**文档事实**：`SPEC_SEARCH(specName, specType).execute()` 将废弃，替换为 `SEARCH_FUNC_TASK`；`DPS_VFIM(pin).execute()` 不支持 DC Scale 卡，改用 `DPS_TASK`。

**错在哪**：如果在首次执行时某个 Result API 被 `if` 跳过，后续 site 的该次取数没有缓存可读，返回的是 unknown data——程序不一定会报错。正确做法是**结果语义上无条件取，之后再用条件判断怎么用**。**推断**：这也是把多 site 架构描述为「并行 setup+test、串行后处理」的直接原因——缓存先在一次并行执行中填满，之后每个 site 的取数才能互不干扰。

### 数据隔离之二：普通变量不 per-site，first-invocation 里的赋值不跨调用

first-invocation block 内声明的局部变量在后续调用中不存在（`02.07.03.13.08`）：

> Do not access any variable values assigned in the first-invocation block outside the block. This is because the values assigned in the first-invocation block are never stored for subsequent executions. Hence, unknown values are assigned to the variables at later executions.

文档给出的正误对照：在 block 内写 `DOUBLE clockFrequency = 10 MHz;`、block 外再用 `clockFrequency` 会编译失败；应改为在 block 外声明（全局或 `static`），在 block 内赋值，block 外只读。反过来，**block 之前**赋的变量值可以在 block 内读取。

要按 site 区分普通数据，用「按 `CURRENT_SITE_NUMBER() - 1` 索引的数组」，数组在 block 外填充（`02.07.03.13.04`、`02.07.03.13.08`）。`MAX_NR_OF_SITE` 是系统宏，定义在 `SiteControl.h`；也可用 `GET_CONFIGURED_SITES()` 的返回值决定数组大小。

**flags 和 user variables 是 site-specific 的**（`02.07.03.13.05`）：`GET_/SET_SYSTEM_FLAG`、`GET_/SET_TESTFLOW_FLAG`、`GET_/SET_TESTSUITE_FLAG`、`GET_/SET_USER_FLAG`、`GET_/SET_USER_DOUBLE`、`GET_/SET_USER_STRING` 在多 site 下只能访问**当前执行 site** 的状态。但 flag 本身按定义并不绑定 site——未指定条件时 SmarTest 会自动对所有 site 设置。**文档建议**：不要在测试方法里设置 system / testflow / testsuite flag，因为这些 flag 只在特定时刻被检查，设置值不一定立刻生效。

### 资源隔离之一：能 per-site 的 setup 参数是有限集合

并非任意 setup 参数都能按 site 分开写。文档列出 site-specific setup 的有效参数（`02.07.03.13.03`）：

- Level spec value
- Timing spec value
- All setup parameters of AWG
- All setup parameters of digitizer / sampler
- All setup parameters of TIA
- All setup parameters of Digital Capture

对应的 API 是 `Primary.getLevelSpec().change(param)` / `.restore()`、`Primary.getTimingSpec().change(param)` / `.restore()`，以及 `Analog.AWG(pin)`、`Analog.DGT(pin)`、`Analog.TIA(pin)`、`Vector(variable)` 的设置成员。

**错在哪**：把上述集合之外的 setup 写进 each site loop 并且以为只影响一个 site，是错的；手工 `SET_TEST_FOCUS` 的支持范围同样只到这些 API。文档没有给出「任意 API 都能被 focus 限制」的说法。

### 资源隔离之二：共享 channel 的 setup 会互相覆盖

如果同一个 pin 在多个 site 上接到同一条 channel，per-site setup 的数据在硬件里落在**同一位置**（`02.07.03.13.03.01.01`）：

> For in this case the setup data for the different sites are stored at the same location in the same measurement sets, so that the settings for the subsequent site will overwrite those of the previous one.

因此 `FOR_EACH_SITE` 的通常用法（循环里只下载 setup，循环外并行测量）在共享 channel 上不成立：**下载和基于该 setup 的测量都必须放进 `FOR_EACH_SITE` 内**，每次改完立刻测。文档示例用 PPMU 的 `TASK_LIST` 在循环内 `t1.execute()` 演示这一点；示例中同一 pin `IN1` 在所有 site 上共用一条 channel。

**Label per Site 下的共享 channel**（`02.07.03.13.10`）：两个 site 用不同起始 label 却把同一 pin 分到同一 channel 时，共享 channel 上只能执行其中一个起始 label；**默认是高编号 site 的那个 label**。可用 `PRIMARY_STATUS::assignPinToCurrentSite()` 改变分配。这个机制**与 site 的选中状态无关**——即使该 site 被 disable，它的起始 label 仍会在共享 channel 上执行。Error Map 对输入 / 输出 pin 的处理不同：共享输入 pin 时假定用户知道后果，两个 site 都给结果；共享输出 pin 时只给与共享 channel 关联的 site 结果。

### Pattern per Site（Label per Site）的隔离边界

当不同 site 需要跑不同 pattern（trim / fuse burn、repair、异构 multi-site、binary set search 等），用 Pattern per Site（也叫 Label per Site）在并行中实现（`02.07.03.13.10`）。它本质上是把并行粒度从「同一 pattern」放宽到「每 site 一个起始 label」，但有一组明确的资源边界：

- **只在 test suite flag `allow parallel` 打开时正确工作。**
- **最多支持 256 个 site。**
- 不支持 per-site Digital Capture（见 [[digital-capture-test]]）。
- 不支持 per-site Error Map mode（见 [[error-map]]）。
- 所有 site 的 multiport configuration 必须相同。
- 不支持 per-site Master-Clock（文档写明它是共享资源）。
- 不能独立启动 sequencer（模拟 sequencer 可以独立启动）。
- 不能执行 protocol-aware 测试。
- 不同 site 的 level / timing 可以靠 spec variables 和 sequencer 指令 `CTIM` / `CLEV` 做出差异；**但若 level 或 timing 在不同 site 上不同，必须把 Site Match test flow flag 打开，否则系统可能挂起**；全 site 相同则不需要。

文档中的用法是 `Primary.label()` 选全局默认 label，`FOR_EACH_SITE_BEGIN/END` 内用 `Primary.assignLabelToCurrentSite(label[site])` 逐 site 指定，再用 `FUNCTIONAL_TEST()` 执行；共享 pin 用 `Primary.assignPinToCurrentSite(pin[site])`，之后在循环外用空参数的 `Primary.assignPinToCurrentSite()` 恢复，并 `FLUSH(TM::APRM)`。**文档建议**：测试方法结束时恢复 site 分配，以便多组 test suite 复用。

### 模拟资源的 site 绑定：TIA 默认 core

GP-TIA / HP-TIA 的一个 front-end module 接两个 TIA core、且这两个 core 分给两个 site 做 multi-site 时，调用 `ANALOG().TIA()`、`Analog.TIA()`、`Routing.pin().connect()` 需要选一个特殊的 core 标识符 **default core**。文档定义：

> The default core means a TIA that was assigned to each site. The default core of the TIA is defined in the pin configuration.

**文档事实**：本页所据材料只说明 default core 在 pin configuration 中定义、在这三个 API 中选择；更细的 core 选择语义未展开。

### 本页所据文档未覆盖

- site 到 channel / 模块的硬件映射细节：除「共享 channel」外，文档未给出接线层面的通用规则。
- 并行执行的实际加速比：文档只有示意图，抽取文本未保留图形内容。
- `SEMI_PARALLEL_CONFIG()` 的分组参数细节：种子文档只给出半并行块与分组入口，具体参数见该 API 自身页面（本页所据范围未覆盖）。
- Site Control window 的操作步骤：属于 GUI 工具页，见 [[site-control-window]]。
- 除 Pin PMU global pass/fail 之外，DC 测量并行的更细粒度：文档只说其他测量不能并行、会自动改为串行。

## 典型用法

文档的多 site 示例（`02.07.03.13.09`）相对单 site 版本只多了一对 first-invocation API；另一段典型代码（`02.07.03.13.04`）展示 per-site AWG offset。合并其骨架如下（**示意，不是完整可编译程序**）：

```
DOUBLE vOffsetPerSite[MAX_NR_OF_SITE];   // 跨调用保留：必须全局 / static

// 填充 per-site 值；也可用 GET_CONFIGURED_SITES() 决定数组大小
vOffsetPerSite[0] = 0.25 V;
vOffsetPerSite[1] = 0.28 V;

ON_FIRST_INVOCATION_BEGIN();
{
  // 全局 setup：对所有 site 并行
  Routing.pin("dgt_pin").connect(TM::SINGLE);
  Analog.DGT("dgt_pin").enable();

  // 只对某些 site 不同的 setup：逐 site 串行
  FOR_EACH_SITE_BEGIN();
  {
    AWG("AWG").vOffset(vOffsetPerSite[CURRENT_SITE_NUMBER() - 1]);
    FLUSH();
  }
  FOR_EACH_SITE_END();

  // 并行测试（共享 channel 且 setup 不同 site 时，测量也要放进上面的循环）
  EXECUTE_TEST(0.1 sec);

  Analog.DGT("dgt_pin").disable();
  Routing.pin("dgt_pin").disconnect();
  FLUSH();
}
ON_FIRST_INVOCATION_END();

// 后处理：逐 site 串行，Result API 无条件调用
AnaWave = Analog.DGT(dgt_pin).getWaveform();
DSP_THD(AnaWave, &thd_result, 1, 3, DB, NULL);
TEST(dgt_pin, "THD", thd_result.thd, TRUE);
```

**组织原则（建议，依据见上文机制）**：

1. 全局 setup + 并行 execution → first-invocation block。
2. 只有 level spec / timing spec / AWG / digitizer / TIA / Digital Capture 的差异 → each site loop（或手工 focus，且同样限于这组 API）。
3. 取结果、运算、判定 → block 外逐 site 执行；Result API 不放进条件分支。
4. 跨 site 或跨调用使用的普通变量 → 全局 / `static`，按 `CURRENT_SITE_NUMBER() - 1` 索引。
5. 同一 pin 在多个 site 共享 channel → setup 与测量都放进 `FOR_EACH_SITE`。
6. 不同 site 跑不同 pattern → Label per Site，并先确认 `allow parallel`、Site Match、256 site 上限和上述不支持项。

## 和谁有关

- **[[testmethod]]** —— 测试方法程序的 L2 API 所属阶段；本页所有 API 都在该阶段使用。
- **[[run]]** —— site 状态（Enable / Active / Focus）、并行 / 串行 / 半并行模式、Site Control window 的操作流程。
- **[[site-control-window]]** —— 指定 enabled / active / focus site 的 GUI 入口；也是 `PUT_DEBUG` 所依赖的 focus site 来源。
- **[[on-first-invocation-begin]]** / **[[on-first-invocation-end]]** —— 并行块的边界对象。
- **[[for-each-site-begin]]** / **[[for-each-site-end]]** —— 逐 site 设置块的对象页（`FOR_EACH_SITE_BEGIN_WITH_QUERY` 未单独建页，用反引号写）。
- **[[site-focus-required-before-command]]** —— L1 firmware 命令侧的同一 focus 约束。
- **[[search-requires-active-sites]]** —— 只有 active site 能被搜索/测试类操作寻址的约束。
- **[[psfc]]** / **[[pqfc]]** —— L1 的 Parallel Setup FoCus / Parallel Query FoCus 命令。
- **[[primary-status]]** —— `assignLabelToCurrentSite()` / `assignPinToCurrentSite()` 所属的 PRIMARY_STATUS API。
- **[[digital-capture-test]]** / **[[error-map]]** —— Label per Site 明确不支持的 per-site 功能。
- **[[get-functional-result]]** / **[[results]]** —— Result 取数 API 与结果阶段。

## 版本

- 种子页与 `13.01`–`13.09` 的全部子话题：`Introduced before SmarTest 6.3.2`。
- **Label per Site**（`02.07.03.13.10`）：`Introduced in SmarTest 6.5.3`；上限 256 site。
- 将被废弃 / 替换（`02.07.03.13.01`、`13.02` 的 Note）：`SPEC_SEARCH(specName, specType).execute()` → `SEARCH_FUNC_TASK`；`DPS_VFIM(pin).execute()` 不支持 DC Scale 卡 → `DPS_TASK`。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.07.03.13_Controlling_Multiple_Sites.htm` —— 总述、并行 / 串行模型、多 site 控制 API 清单与 TIA default core。
- `02.07.03.13.01_Parallel_Execution.htm` —— first-invocation block、setup 自动生成下载、PMU 并行边界、`TEST` 相关注意事项。
- `02.07.03.13.02_Measurement_Data_Management.htm` —— Result 缓存键、禁止条件调用、受影响的 Result API 列表。
- `02.07.03.13.03_Site-Specific_Setup.htm` —— 可 per-site 的 setup 参数集合与对应 API。
- `02.07.03.13.03.01_Controlling_the_Setup_Query-Focus_Automatically.htm` —— each site loop 自动切换 setup / query focus。
- `02.07.03.13.03.01.01_Sharing_Channels_Between_Several_Sites.htm` —— 共享 channel 时 setup 覆盖与「先下载再测量」的要求。
- `02.07.03.13.03.02_Controlling_the_Setup-Focus_Manually.htm` —— `SET/UNSET/GET_TEST_FOCUS`、支持范围与自动取消。
- `02.07.03.13.04_Getting_the_Site_Numbers.htm` —— `CURRENT_SITE_NUMBER`、`GET_CONFIGURED_SITES`、按 site 索引的数组示例。
- `02.07.03.13.05_Accessing_Site-Specific_Flags_and_User_Variables.htm` —— site-specific flags / user variables 的访问与注意事项。
- `02.07.03.13.06_Site_States_and_Test_Method_Programs.htm` —— 五种 site 状态定义与各代码位置下的 API 寻址表。
- `02.07.03.13.07_API_Behavior_on_Multisite_Testing.htm` —— `PUT_DEBUG`、单 site 忽略的 API、timeout / trigger 参数与 `TEST` 行为差异。
- `02.07.03.13.08_Important_Points_on_Multisite_Programming.htm` —— first-invocation 变量作用域、Result 条件调用错误、调试时的 API 执行要求。
- `02.07.03.13.09_Multi-site_Test_Example.htm` —— 由单 site 示例改成多 site 的最小示例。
- `02.07.03.13.10_How_to_execute_separate_patterns_per_site__Label_per_site.htm` —— Pattern per Site 的用途、共享 channel / label 规则、限制与示例。
