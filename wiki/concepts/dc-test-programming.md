---
type: concept
title: DC Test Programming（直流测试编程）
tags: [concept, dc, ppmu, dps, dc-set, measurement-set, flex-dc]
related:
  - "[[testmethod]]"
  - "[[task-list]]"
  - "[[dps-task]]"
  - "[[primary-status]]"
  - "[[dc-result-accessor]]"
  - "[[level]]"
  - "[[mapping-level]]"
  - "[[test-requires-primary-sets]]"
sources:
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02_DC_Test_Programming.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.01_Flex_DC.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.01.01_FlexDC_APIs.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.02_DC_Test_Programming_with_PPMU.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.02.01_PPMU_voltage_clamp_on_Pin_Scale_systems.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.03_Direct_DMM_high-accuracy_voltage_measurements_via_utility_pogo_block.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.04_DC_test_programming_with_DPS.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.05_Setting_up_DC_Connection_for_Analog_Pin.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.06_DC_Test_Methods__DC_Sets__and_Measurement_Sets.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.06.01_DC_set_management.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.06.02_Using_DC_Sets_Economically__DC_Sets_and_Measurement_Sets.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.06.03_Managing_DC_Tests_with_Variable_Parameters.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.06.04_Note_on_cache_management.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.07_Executing_PPMU_tests_from_a_pattern.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.08_Per_Pin_PMU.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.08.01_Availability_and_Relay_Matrix_of_PMUs.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.08.02_Per_Pin_PMU__Theory_of_Operation.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.08.02.03_Ambiguity_of_PPMU_Results.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.08.02.04_Execution_Speed_of_the_PPMU.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.08.03_PMU_Settling_Times.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.03.02.09_Miscellaneous_Considerations_for_DC_tests.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# DC Test Programming（直流测试编程）

> DC 测试编程写的不是「一个 API 调用」，而是一条数据流：参数先被组织成 **measurement set**、装进
> 编号的 **DC set**、由 `TASK_LIST` 下载进 firmware，再由 sequencer 执行。把这条流理解错，会写出
> 取不到值（模式不匹配）、电源电压不受控（改错 primary）或 DC set 溢出的程序。

## 语法 / 参数

本页不重复各 API 的逐字语法（见 `PPMU_SETTING`、`PPMU_RELAY`、`PPMU_MEASURE`、`PPMU_CLAMP`、
`DPS_TASK`、`TASK_LIST` 的 object 页）；但**下面这些容量参数会直接决定配置是否成立**：

| 项 | 文档值 |
|---|---|
| DC set 的标识 | 一个数字；PPMU 测试共享同一个 DC set pool，池存于 Sequencer Memory。相同编号即指向同一对象。 |
| 一个 DC set 的容量 | 最多 **10 个 measurement set**。 |
| 一个 DC set pool 的 DC set 数上限 | **256**；超过后第 257 个起的参数落回 DC set 1（以及 2）。 |
| 一个 pool 内所有 DC set 的 action 总数上限 | `.technology` 的 `m_sets`；**默认 1028，最大 12800**。 |

逐字出处（`02.06.01`）：

> This maximum is specified with the m_sets parameter of the .technology file, which is located in the main directory of the device. If this maximum is exceeded, testflow execution is canceled. ... By default, m_sets is set to 1028. The maximum value that can be specified is 12800.

**文档不一致（并列记录）**：`.technology` 参数表（见 [[project]]）写 `m_sets` 默认 **1024**、最大 12800；本页所据文档写默认 **1028**。两处都照录，实际值以 `DSCP?` / `m_sets` 回读为准。

> The maximum number of DC sets that can be created in this way for one DC set pool is 256. If a testflow contains more than 256 DC sets that use the same pool, the parameters for the 257th and all following DC sets of the respective type are stored in DC set 1 (and 2, if available) according to the first method.

## 是什么

**1. DC 测试在结构上是「定义」与「执行」分离的两段。**

> A DC test comprises two main parts,
> definition of the measurement parameters, and
> test execution with subsequent retrieval of the results.
> （`02.07.03.02.06`）

**文档事实**：参数定义与下载「rather time consuming」，所以系统允许把定义只做一次、在 testflow 的
后续 loop 里复用。文档描述的未优化情形，是每次 loop 都重新定义同一批测量参数。这个「定义一次、
复用多次」的模型，是后面所有 DC set / measurement set 规则的出发点。

**2. 参数真正的容器是 DC set，API 对象只是构造器＋结果句柄。**

> Every DC test stores its measurement parameters in a DC set, which is identified by a number. All those DC tests that (can) define a PPMU test use a common pool of DC sets, which are stored in the Sequencer Memory: if the firmware commands they issue specify the same DC set number, they refer to the same object.
> （`02.06.01`）

PPMU 的四个 DC task API 把四类设置各实现为 DC set 内的一个 **measurement set**：

> The DC task API's PPMU_SETTING PPMU_RELAY PPMU_MEASURE PPMU_CLAMP implement each of these tasks (in this order) as a measurement set within a DC set. One DC set can contain up to 10 measurement sets.
> （`02.06.02`）

四类设置分别是：测量参数（测量类型、判定限）、继电器、结果类型（global PASS/FAIL 或 value）、
PPMU 电压 clamp（仅 Pin Scale 系统需要）。真正把 measurement set 下发并执行的是 `TASK_LIST`：

> In order to download and execute the measurement sets, you must define a class object of the TASK_LIST API, add the class objects of the DC task API's to it, and then call the TASK_LIST member function execute().
> （`02.06.02`）

**推断**：因此 `setting.pin("PIO").vForce(...)` 这类调用只是往对象里填定义；在 `TASK_LIST.execute()`
之前不会产生硬件动作。把「定义」误当成「执行」，就会得到没上电、没测量却看似正常的程序。反过来，
`TASK_LIST.setup()` 只下载、不测量：

> The setup() function creates a new measurement set if no set with exactly these values exists, but it does not execute the measurement.
> （`02.06.03`）

**3. measurement set 会被去重和复用，这是省 DC set 的机制，也是写错变量的地方。**

**文档事实**：新 DC set 只在上一个已满（含 10 个 task）时才创建；如果某个 API 的输入参数形成的
measurement set 已存在于某个 DC set，则直接复用——而且这个去重范围是**整个 testflow 内所有用这些
API 定义的 PPMU 测试**，不限于一个 test method（`02.06.02`）。

变量参数会破坏这个模型：每个 loop 的变量值不同 → 看起来是新的 measurement set → 新建 DC set。
文档的规避方式是：先做一个**用 dummy 值、不含变量**的原始定义，`setup()` 下载它但不执行，再用
变量覆盖同一 measurement set，最后 `execute()`：

> The following definitions are regarded as temporary modifications. They will be written into the same measurement set that holds the parameters of the first definition (and will override the original). But after termination of the test method, the modifications will be canceled, so that the measurement set will contain the original definition again at the next testflow execution.
> （`02.06.03`）

两个易错点（**文档事实**）：

> You cannot introduce new pins with the later modifications. You can only modify the parameters of the pins that occur in the original definition.

- 多 site 时，dummy 原值是在「first invocation 的第一个 site 结束时」还原，不一定等于 testflow 结束。
- 把 API 对象声明成 `static` / `global` 会让临时修改不再还原；若同时发生 cache 清除，testflow 可能崩溃
  （`02.06.04`）。PPMU 文档也明确要求 Flex DC API 对象定义在 test method 的 `run()` 内。

**4. PPMU / DPS / DMM 是按「测什么、精度要求」分工的，不是可互换的。**

- **PPMU（per-pin PMU）**：每个数字 pin 一个，面向量产吞吐。

  > Every digital pin is equipped with a Pin PMU to achieve highest throughput in DC measurements (production).
  > （`02.07.03.02.08`）

  > This per pin PMU can either force currents and compare against voltage limits or force voltages and compare against current limits.
  > （`02.08.02`）

  PPMU 可工作在四个象限（正/负压下 source 或 sink 电流）。pass/fail 由 PPMU 自身判定；若要模拟读数，
  信号要经过 ADC——而 ADC 不是 per-pin 的：

  > However taking analog readings is not optimized for highest throughput, 16 channels share the analog to digital conversion unit
  > （`02.08.02`）

  安全前提：PPMU 不能把被测量钳在最大/最小值，量程与 force 值选错可能造成 DUT 过压（current force
  mode）或热损坏（voltage force mode）。Pin Scale 板另有一路电压 clamp 电路，用 precharge ±100 mV 设
  high/low clamp，仅用于抑制电流 force/电压测量过程中的尖峰与过压（`02.02.01`）。

- **DPS**：电源轨。`DPS_TASK` 的 `min/max` 是**测量判定限**，不是强制电压；强制电压来自 primary：

  > The DPS_TASK API forces the voltage defined in the primary DPS set or primary level spec/equation sets and performs the current measurement. If you need to modify the force voltage values for the DPS, change the level-related primaries, (primary level spec/equation sets or primary DPS set). To make these changes, use the PRIMARY_STATUS API or modify the level specification values with the LEVEL_SPEC API.
  > （`02.07.03.02`）

  **文档事实**：`DPS_TASK` 支持单 site / 多 site 并行测量、不同种类 DPS 测量并行、外部或软件触发；
  但 auto-ranging 与 `preAction("NPRM")` 不支持。需要 auto-ranging，或要在 DPS 测量中抑制 Testsuite
  dialog 里指定的 level/timing primaries 生效时，必须改用 `DPS_VFIM`；其余情况建议 `DPS_TASK` /
  `DPS_PIN_TASK`（`02.07.03.02`）。

- **DMM**：高精度电压测量走外部 Keysight 3458A，不经过 PPMU/DPS：

  > This allows connecting the Keysight 3458A Digital Multimeter (DMM) to the V93000 and doing high-accuracy voltage measurements through utility pogo pins.
  > （`02.07.03.02.03`）

  前提是 model file 里有 `GLOBAL` 的 `hpib_interface` 和 `DMM` 段、定义 Utility DC pin，然后用
  `DVM_TASK` + `FLEX_RELAY` 连接/断开 utility pogo（`02.07.03.02.03`）。

- **模拟 pin**：DUT 的 analog I/O pin 要通过 `ROUTING_STATUS` 的 `trigger()` 复用为 SYNC_CLK 触发输入，
  再用 `FLUSH()` 下发，随后 DC API 以对应的**数字 pin 名**（示例 `Ana_trig`）操作；直接用模拟 pin 名
  会指向错误的资源（`02.07.03.02.05`）。

**5. 测量值与 PASS/FAIL 是两条路径，来源、误差与耗时都不同。**

> there are two measurement modes available with the PPMU. The two modes are the pass/fail measurement and the value measurements. The results are derived from two independent measurement units (PPMU and Board ADC), which both have a unique and independent error term.
> （`02.08.02.03`）

> Consequently there will be a certain range of ambiguity when the reading takes place very close to the pass/fail limit.
> （`02.08.02.03`）

**建议（文档原意）**：在 pass/fail 限附近留 guard band。另有一个配置层面的硬约束——结果类型必须在
执行时就选定，事后不能换：

> Note that you can retrieve only the data specified with the mode parameter of the execute member function of the TASK_LIST API. For example, to retrieve data with getValue, the measurement must be done with TM::PVAL mode.
> （`02.07.03.02`）

取 analog value 的代价是串行 ADC 采样，所以 Flex DC 文档把「要不要 value」当成首要的设计问题：

> If you do not measure a value, the per board (pin) ADC is not required and, hence, the time is shorter. Acquiring a measured value results in a serial operation per pin.
> （`02.07.03.02.01`）

文档给的量产对比：SPMU 80 ms、PPMU Flex DC 带 value 42 ms、PPMU Flex DC 不带 value 12 ms。
Flex DC API 可替代 `PMU_IFVM`、`PMU_VFIM`、`DPS_VFIM`、`PMU_AUTORANGE`，以获得最大并行度
（`02.07.03.02.01`、`02.01.01`）。此外，PPMU 测量期间会生成 break vector，period 越慢测量越慢，
文档建议 DC 测试用尽量小的 period（`02.08.02.04`）。

**6. 测量结束不等于资源断开；这是 DC 程序最常见的遗留状态。**

> After the measurement finishes, the pin PMU remains connected to the pin and continues to output.
> （`02.07.03.02`）

DPS 同理："After the measurement finishes, the DPS keeps the connection to the pin and continue to
output the voltage. If you want to stop the DPS outputs, perform the DISCONNECT sequence."
（`02.07.03.02`）

**文档事实**：PPMU 的 relay 打开/闭合时间与闭合后的 PMU settling 时间随卡不同（PS1600 4.0 ms、
PS9G 2.8 ms、pin scale 1.0 ms 为 settling；relay 本身 0.32/0.58/0.40 ms），所以 `wait()` 必须按卡选。
PMU 自身还有一个**不可修改**的内部 settling time，用户只能叠加额外 settling（`02.08.03`）。

**7. 除了 `TASK_LIST.execute()`，DC 测试还能作为 pattern 中的 `MEAS` 指令执行。**

> You can run predefined PPMU tests from within a pattern with the sequencer instruction MEAS.
> （`02.07.03.02.07`）

用途是让某个 port 的 PPMU 测试与其他 port 的数字测试并行，或在不重启 sequencer 的情况下交替数字与
DC 测试。配置约束（**文档事实**）：DC pattern 必须是不含 vector 或其他 sequencer 指令的 subpattern；
多 port 时要由目标 port 的 main pattern 调用，再组成 multi-port burst。`MEAS` 执行时被测量 port 的
pin 由 break vector 驱动，耗时约为 `n × 8 × period_length + wait_time`，其中 n 是 measurement set
里的 action 数（`02.07.03.02.07`）。

## 典型用法

最小 PPMU 数据流（参数对象 → task list → 按模式取结果）：

```
PPMU_SETTING setting1;
PPMU_RELAY   relay_on, relay_off;
PPMU_MEASURE meas1;

setting1.pin("I/O1").vForce(0 V).iRange(1 uA).max(1 uA).min(-1 uA);
relay_on.pin("I/O1").status("PPMU_ON");
relay_on.wait(1.3 ms);
relay_off.pin("I/O1").status("ALL_OFF");
meas1.pin("I/O1").execMode(TM::PVAL);

TASK_LIST task1;
task1.add(setting1).add(relay_on).add(meas1).add(relay_off);
task1.execute();

double v = meas1.getValue("I/O1");   // 只有执行时用 PVAL 才能这样取
```

DPS 测试：`min/max` 只做判定，强制电压由 primary 决定。

```
DPS_TASK dps;
dps.pin("Vcc").min(0 A).max(0.1 A);
dps.execMode(TM::GPF);
dps.trigMode(TM::INTERNAL);
dps.execute();
// 要改 Vcc 的 force 电压：改 primary DPS set / level spec，而不是改 min/max
```

变量参数的标准写法（dummy 定义 + `setup()` + 覆盖 + `execute()`）：

```
t1.setup();                         // 用 dummy 值建立/复用 measurement set，不执行
FOR_EACH_SITE_BEGIN();
  s1.pin("IN1").iForce(var);        // 只能改原定义中已存在的 pin
FOR_EACH_SITE_END();
t1.execute();                       // 临时修改在测试方法结束后被还原
```

## 和谁有关

- **[[testmethod]]** —— DC 测试编程属于 test method；文档要求测试前先执行 CONNECT，continuity 测试前
  先执行 DISCONNECT（种子 `02.07.03.02` 的 Note）。
- **[[task-list]]** —— 把 DC task 对象组成序列、`execute()` / `setup()` 的容器；本页数据流的核心。
- **[[dps-task]]** —— DPS 侧 API；`min/max` 与 primary DPS set / level 的关系。
- **[[spmu-task]]** —— 另一种 PMU 任务 API；Flex DC 的耗时对比里出现 SPMU。
- **[[primary-status]]** —— 修改 DPS 强制电压时要改的 primary。
- **[[level-spec]]** —— 用 `LEVEL_SPEC` 改 level specification 值，是改 DPS force 电压的另一入口。
- **[[level]]** / **[[mapping-level]]** —— primary DPS set、level spec/equation set 的来源与配置层。
- **[[test-requires-primary-sets]]** —— 运行前必须定义 primary sets；DPS 的 force 电压依赖它们。
- **[[dc-result-accessor]]** —— DC 测量结果的取回接口。
- **[[flex-relay]]** —— DMM 通过 utility pogo 测量时，用 `FLEX_RELAY` 切换连接。
- **[[pattern-controller]]** / **[[pattern]]** —— 用 `MEAS` 指令在 pattern 中执行预定义 PPMU 测试。
- **[[dpspins-resources]]** —— DPS pin 资源定义，是 primary DPS set 作用的对象。
- **[[testset]]** —— `judgeAndLog_PpmuMeasure()` / `judgeAndLog_Dps()` 做判定与 datalog。

## 版本

- 主体内容（PPMU、DPS、Flex DC、DC set 管理、Per Pin PMU 理论）均记为 **Introduced before SmarTest 6.3.2**。
- 种子 `02.07.03.02`：SmarTest **7.1.3** 增加 HV pin 引用。
- **Per Pin PMU** 页：Introduced in SmarTest **7.10.0**。
- **直接 DMM 测量**：Introduced in SmarTest **7.3.2**；SmarTest **7.10.2** 增加 EXA Scale 支持。
- **DC set 管理**：SmarTest **7.0.0** 起每 pool 支持 256 个 DC set；**7.0.3** 记
  "Standard test functions are not supported"（文档原句）。
- **DC Test Methods, DC Sets, and Measurement Sets**：SmarTest **7.1.0** 记
  "Testflow optimization function removed"（该页未进一步说明它与自动复用机制的关系）。
- Pattern 中执行 PPMU 测试、模拟 pin 的 DC 连接、cache 管理、Miscellaneous Considerations 四页
  未给 Functional changes：**文档未覆盖**。
- 本 wiki 面向 SmarTest 7.10.3；以上按文档原样抄录，未在机台上验证。

## 出处

- `02_System_reference/02.07_Test_Method_Reference/02.07.03.02_DC_Test_Programming.htm` —— 种子：DC 测试分为 PPMU / DPS 两类资源、对应 API、CONNECT/DISCONNECT 前置、DPS 的 primary 电压来源。
- `.../02.07.03.02.01_Flex_DC.htm` —— Flex DC 并行、value 与耗时对比（80/42/12 ms）。
- `.../02.07.03.02.01.01_FlexDC_APIs.htm` —— Flex DC 可替代的 API 清单与并行能力。
- `.../02.07.03.02.02_DC_Test_Programming_with_PPMU.htm` —— PPMU 任务对象、task list、结果取回模式、clamp 与 relay wait。
- `.../02.07.03.02.02.01_PPMU_voltage_clamp_on_Pin_Scale_systems.htm` —— Pin Scale 的电压 clamp 与 precharge ±100 mV。
- `.../02.07.03.02.03_Direct_DMM_high-accuracy_voltage_measurements_via_utility_pogo_block.htm` —— 3458A DMM、model file 集成、`DVM_TASK`。
- `.../02.07.03.02.04_DC_test_programming_with_DPS.htm` —— DPS 任务对象、`execute()`、结果取回、`judgeAndLog_Dps`。
- `.../02.07.03.02.05_Setting_up_DC_Connection_for_Analog_Pin.htm` —— 模拟 pin 经 `ROUTING_STATUS.trigger()` 接到 SYNC_CLK 的机制。
- `.../02.07.03.02.06_DC_Test_Methods__DC_Sets__and_Measurement_Sets.htm` —— DC 测试两段式结构、loop 复用、多 site 结果取回。
- `.../02.07.03.02.06.01_DC_set_management.htm` —— DC set 编号与 Sequencer Memory、`m_sets`、256 DC set 上限。
- `.../02.07.03.02.06.02_Using_DC_Sets_Economically__DC_Sets_and_Measurement_Sets.htm` —— 四类设置与四个 API、measurement set、10 个上限、去重。
- `.../02.07.03.02.06.03_Managing_DC_Tests_with_Variable_Parameters.htm` —— 临时修改与还原、dummy + `setup()` 模式、不能新增 pin。
- `.../02.07.03.02.06.04_Note_on_cache_management.htm` —— cache 清除、static/global 对象的崩溃与错误数据风险。
- `.../02.07.03.02.07_Executing_PPMU_tests_from_a_pattern.htm` —— `MEAS` 指令执行预定义 PPMU 测试、DC subpattern 约束与耗时公式。
- `.../02.07.03.02.08_Per_Pin_PMU.htm` —— 每个数字 pin 一个 Pin PMU 的总述。
- `.../02.07.03.02.08.01_Availability_and_Relay_Matrix_of_PMUs.htm` —— Pin PMU 的可用性与 relay matrix。
- `.../02.07.03.02.08.02_Per_Pin_PMU__Theory_of_Operation.htm` —— 四象限、force/compare 模式、16 通道共享 ADC、无测量参数 clamp 的安全警告。
- `.../02.07.03.02.08.02.03_Ambiguity_of_PPMU_Results.htm` —— pass/fail 与 value 来自两个独立单元、限值附近的歧义、guard band。
- `.../02.07.03.02.08.02.04_Execution_Speed_of_the_PPMU.htm` —— break vector、period 对 PPMU 速度的影响。
- `.../02.07.03.02.08.03_PMU_Settling_Times.htm` —— 不可修改的内部 settling + 用户额外 settling。
- `.../02.07.03.02.09_Miscellaneous_Considerations_for_DC_tests.htm` —— DUT 信号稳定性、DC rail 预充电、分压器、active load 的子话题入口（本页未展开）。
