---
type: concept
title: Equation Based Level Setup（基于方程的电平配置）
tags: [concept, level, equation, spec, eqnset, dps]
related:
  - "[[level]]"
  - "[[mapping-level]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02_Equation_based_level_setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.01_The_advantage_of_using_level_setup_file_to_store_all_the_level_sets.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.02_Elements_of_Equation_Based_Level_Setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.03_Structure_of_an_equation_based_level_setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.04_Equation_based_level_setup_example.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.02.05_Level_setup_master_file.htm
  - 02_System_reference/02.06_Command_Reference/02.06.05.01.05.07_Example_of_a_Fixed_Level_Setup_File.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Equation Based Level Setup（基于方程的电平配置）

> 电平不是一个个填死的数，而是由表达式算出来的。理解这一点，才能看懂 level 文件里的
> `SPECS` / `EQUATIONS` / `LEVELSET` 为什么要分三层，以及 Spec Tool 和 equation editor 各管什么。

## 语法 / 参数

level 文件的 equation-based 部分由这几个块组成（逐字关键字见 `02.08.04.14.02.03` 的子页）：

| 块 | 作用 |
|---|---|
| `EQNSET` | equation set 头；一个 equation set 的名字与范围。 |
| `SPECS` | 本 equation set 用到的 spec 变量声明；必须与 Level Specification Component 里的 level specs 对应。 |
| `EQUATIONS` | equation 定义（derived specs）；右侧可引用 `SPECS` 里的变量，作用域限于本 equation set。 |
| `DPSPINS` | 可选的 DPS set，定义所有 DPS pin 的电平，可被本 equation set 内所有 level set 使用。 |
| `LEVELSET` | 一个 level set；必须定义所有 I/O pin 的输入和/或输出电平。 |

**文档事实**：level set 不是在 equation set 里直接“创建”的，而是当 Spec Tool 里的某个 specset
引用某个 equation set 时生成的；数量由被引用 equation set 里定义的 level set 数决定：

> Level sets are created when a specset defined in the Level Specification Component references an equation set defined in the Level Equation Component. The number of level sets created is determined by the number of level sets defined within the referenced equation set.

单个 equation set 最多定义 99 个 level set（`02.08.04.14.02.03`）；系统级还要受 `.technology` / `DSCP` 的 `level_set` 上限约束，见 [[project]]。

## 是什么

**目标**：level setup 的任务是给 level resource 赋值——drive levels、compare levels、load currents、power supply voltage（`02.08.04.14.02`）。

**equation-based 的做法**：不直接写死每个 resource 的值，而是定义参数之间的依赖：

> Equation based level setup allows you to define dependencies between different parameters in a general form and provides more flexibility. With this setup, the levels are determined by expressions that are built up from variables (and constants) by arithmetic and logical operators.

表达式由三类元素构成（`02.08.04.14.02.02`）：

1. **Expressions** —— 给 level resource 赋值，例如 `vih = Vcc - 0.5`；`vih` 是 level resource，`Vcc` 是 equation variable 或 spec variable。
2. **Equation variables** —— 需要先在 equation editor 里建一个 equation system，由它决定这些变量的值。
3. **Spec variables（specs）** —— 需要在 Spec Tool 里给它们赋值。

**下载方式**：equation-based 的元素属于较大的 data block，整块下载到测试系统，而不是逐条命令下发：

> In equation based level setup, the setup elements are part of larger data blocks which are downloaded to the test system as a whole.

**为什么把多个 level set 放在同一个文件里**（`02.08.04.14.02.01`）：加载文件时，文件里所有 setup 一起进硬件；运行期换 level set 只是把硬件里已驻留的 A set 换成 B set，不需要重新编程或重载整个文件。文档列了三种用法：

- 用 sequencer 指令 `CLEV` 在 vector table 里切换 level set，例如一条 pattern 里连续做 Voh / Vol 测试；
- 每个 test label 关联不同的 **Primary DPS set**，换测试页就换电源轨；
- 不做复杂 reload 就能改电平。

**与 fixed level setup 的关系**：fixed level setup 自 SmarTest 7.4.1T 起停止支持（`02.06.05.01.05.07` 的 Note），文档建议 7.2 及以上版本都用 equation-based。**文档事实**：`TERM` / `CLMP` 等 fixed 命令仍存在，但本 wiki 面向 7.10.3，新配置应走 equation-based。

## 典型用法

文档的完整示例（`02.08.04.14.02.04`）按 `EQNSET → SPECS → EQUATIONS → DPSPINS → LEVELSET` 组织。摘录其骨架：

```
EQNSET 1 "Equation set 1"

SPECS
vcc_level [V]
vcc_offset [V]
aclk_vil [V]
aclk_vi_swing [V]
...

EQUATIONS
aclk_vih = aclk_vil + aclk_vi_swing
aclk_vol = aclk_vil + 1.5
aclk_voh = aclk_vol + aclk_vo_swing
...

DPSPINS vcc
vout = vcc_level + vcc_offset
ilimit = 20
t_ms = 0
offcurr= min
...

LEVELSET 1
PINS aclkout
vil= aclk_vil
vih= aclk_vih
vol= aclk_vol
voh= aclk_voh

PINS adata
vil= adata_vil
...
```

**读法**：`SPECS` 里声明变量和单位；`EQUATIONS` 用变量算出 `aclk_vih` 等 derived spec；`DPSPINS` 只算 DPS 侧；`LEVELSET` 把算出来的值绑到具体 pin 上。`DPSPINS` 里还出现 `MODULATION 1 "400Hz"` 的引用（`modulation = 1,2`），示例同时展示了调制与 `mod_ilimit` / `mod_trig`，但这些不是所有器件都用的必选项。

**最小理解顺序**（建议，不是文档要求）：先分清「spec 变量」和「equation 变量」——前者在 Spec Tool 赋值，后者在 equation editor 的 equation system 里算；再确认 specset 引用了哪个 equation set；最后才看某个 `LEVELSET` 里的 pin 值。

## 和谁有关

- **[[level]]** —— 本阶段的操作流程、Level Setup / Spec Tool / equation editor 的 GUI 入口、DPS 与 fixed 的历史差异。
- **[[mapping-level]]** —— 同一件事在 GUI、文件、L1（`EQFS` / `EQSP` / `SVLR`）、L2、L3 上的对应。
- **`.technology` / `DSCP`** —— `level_set` 的上限来自器件 technology；具体参数见 [[project]] 与 [[mapping-project]]。
- **Level setup master file** —— 需要多人并行编辑时，level setup 可以拆成多个 equation set / testdata block（`DFTD`），由 master file 连接（`02.08.04.14.02.05`）；CLI 入口见 [[mapping-level]]。

## 版本

- `02.08.04.14.02` 的 `Functional changes` 未给 equation-based 的引入版本；`02.08.04.14.02.04` 写 `Introduced before SmarTest 6.3.2`。
- fixed level setup 自 **SmarTest 7.4.1T** 起停止支持（`02.06.05.01.05.07`）。
- 本 wiki 面向 SmarTest 7.10.3；本页内容按该版本的文档整理，未在机台上验证。

## 出处

- `02.08.04.14.02_Equation_based_level_setup.htm` —— 定义、下载方式。
- `02.08.04.14.02.01_The_advantage_of_using_level_setup_file_to_store_all_the_level_sets.htm` —— 多 level set / DPS set 的收益、`CLEV` 切换。
- `02.08.04.14.02.02_Elements_of_Equation_Based_Level_Setup.htm` —— expressions / equation variables / spec variables。
- `02.08.04.14.02.03_Structure_of_an_equation_based_level_setup.htm` —— `EQNSET` / `SPECS` / `EQUATIONS` / `DPSPINS` / `LEVELSET` 结构与 99 上限。
- `02.08.04.14.02.04_Equation_based_level_setup_example.htm` —— 完整示例。
- `02.08.04.14.02.05_Level_setup_master_file.htm` —— 多文件并行编辑。
- `02.06.05.01.05.07_Example_of_a_Fixed_Level_Setup_File.htm` —— fixed level setup 停止支持的 Note。
