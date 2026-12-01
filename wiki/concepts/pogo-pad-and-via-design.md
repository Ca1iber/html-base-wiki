---
type: concept
title: Pogo Pad and Via Design（探针焊盘与过孔设计）
tags: [concept, pogo, via, dut-board, signal-integrity, dfm]
related:
  - "[[pin]]"
  - "[[pogo-block-compatibility]]"
  - "[[inter-layer-via-design]]"
  - "[[dc-scale-xps256-card]]"
  - "[[utility-line-assignments]]"
  - "[[dps128-dps64-cards]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07_Pogo_pad_and_via_design.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.01_Pogo_block_compatibility.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.02_Inter-layer_via_design.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.02.01_Inter-layer_via_examples.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.03_Pogo_via_examples.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.04_Pogo_via_depth_example.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.04.01_Pogo_pin_with_knife_edge_tip.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.04.02_Pogo_pin_with_cone_shaped_tip.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.08.01.07.04_XPS256_VHD_pogo_pad_and_via_design.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Pogo Pad and Via Design（探针焊盘与过孔设计）

> 焊盘尺寸、过孔钻孔尺寸、背钻和受控深度钻孔之间是一组互相牵制的机械约束；把其中
> 任何一项当成“差不多就行”，要么做出接触不良的 DUT board，要么把高速信号的过孔残桩
> 留在板子里。

## 语法 / 参数

本概念没有命令语法，下面是文档给出的、可直接引用的设计参数（`02.03.07.07` 的表格）：

| 项 | 值 / 要求 |
|---|---|
| Minimum pad size | 56 mil (~1.4 mm) |
| 焊盘尺寸建议 | digital / analog 通道 1.4–1.5 mm；utility / DPS 通道 1.6–1.8 mm；最大孔径 0.7 mm |
| Signal pogo via drill size | 26 +1/-3 mil finished hole size (~0.7 mm) |
| Minimum pogo via length | 13 mil (~0.33 mm) |
| Number of adjacent ground pogo vias | 4 |
| Signal via to ground via pitch | 100 mil |
| Removal of non-functional pads (NFP) | Yes / No |
| Back drilling | Yes / No |
| Ground plane clearance or antipad | variable |
| Power plane clearance or antipad | >= ground plane clearance |
| Ground via thermal straps | No（直接连到地平面） |
| Hard Au plating | 最少 30 µinches，Knoop 硬度 130–200 |

受控深度钻孔另有一组数：标称 26 mil FHS 的过孔，考虑 +1/-3 mil 公差，最大 pin depth 取
13 mils；下单时必须写 **20 mil ±7 mil** 的钻孔深度，才能保证 13 mil 的实际深度
（`02.03.07.07.04`）。

## 是什么

**功能定义**：

> The pogo pad and via connect the pogo pin to the signal trace on the DUT board. The design of the pogo pad and of the pogo via depends on the type of the pogo pin and on the stackup of the DUT board.

也就是说，焊盘是探针针尖的落点，过孔把落点接到板内信号走线；两者都不是自由的几何，
必须同时满足「探针针尖形状」和「DUT board 叠层」两个输入。

**文档把设计要素分成两类**（`02.03.07.07`）：一类是必须遵守的机械要求（焊盘最小尺寸、
信号过孔钻孔尺寸、过孔最小长度、相邻地过孔数、信号-地过孔间距、镀金）；另一类是
可用来提升过孔性能的变量（NFP 去除、背钻、地/电源平面避让、热焊盘、镀层）。前一类
写错会直接导致装配或接触失败，后一类写错则退化为性能问题。

**焊盘为什么不能小**——文档给的是直接因果，不是经验值：

> A smaller pad size will cause contact problems with the DUT interface.

数字/模拟通道与 utility/DPS 通道的推荐值不同（1.4–1.5 mm vs 1.6–1.8 mm），因为后者的
探针和电流条件不同；这是文档的建议值，不是可外推的公式。

**过孔残桩（via stub）与背钻**——高速性能的主因不是板材，而是残桩长度：

> The largest impact on high-speed performance is from the via stub length and the need for back drilling for multi-gigabit data rates.

标准 pogo via 在 2.5 Gb/s 以下可不背钻；超过 2.5 Gb/s 时，内层连接必须背钻，把 stub
控制在约 25 mils 以内（`02.03.07.07.03`）。背钻是「把未用到的过孔铜削掉」，所以它改变
的是残桩，不是过孔本身的位置或尺寸。

**钻孔尺寸与 FHS 的区别**——这是最容易写错 fab note 的地方：

> The via's outside diameter determines the high frequency performance. Therefore you must specify the drill size and not the "Finished Hole Size" (FHS) on the fabrication document.

FHS 是镀铜后的成品孔径，高频看的是镀铜前的钻孔外径（`02.03.07.07.02.01`）。给板厂写
FHS 会让实际外径随镀层厚度漂移，性能不可控。

**受控深度钻孔的公差传递**——控制的是「针尖能压进去多深」：针尖最大深度 13 mils 是
要求，而钻孔深度受 ±7 mil 公差影响，所以中间值要取 20 mil。若直接把 13 mil 写成钻孔
深度，公差下限会把实际深度压到 6 mil，接触深度不够。

**三类 pogo via 的取舍**（`02.03.07.07.03`）：

- **Standard**：结构最简单，适用所有数字卡（含 Pin Scale HX / SmarTest 7）；2.5 Gb/s
  以上靠背钻延伸使用。
- **High-speed（HS）**：文档**不推荐用于新设计**，相对标准型性能提升很小，却因两种地
  antipad 直径显著增加布线复杂度；仅在需要稍高性能又不能接受 UHS 成本时使用。其关键
  做法是过渡层的地避让缩到 70 mil（其余层 100 mil），以减小过渡不连续。
- **Ultra-high-speed（UHS）**：密度最高、串扰最低、带宽最宽；打破信号-地 100 mil 间距
  要求，做法是对地 pogo via 做受控深度钻孔并另钻更小的过孔，信号过孔用两种钻径，因此
  制造成本和复杂度上升。

三类设计的共同点（文档重复三次的 Note）：信号过孔只在顶层、底层和信号层有焊盘；地过孔
直接连到地平面层，不做热隔离（no thermal ground relief）。仿真对比显示，**只要用背钻
去掉内层长残桩，三类过孔都能在 10 Gb/s 开出眼图**。

**设计的可移植性**——文档给出的经验结论：

> A pogo via design optimized for a given stackup can be reused on a different stack-up. Experience shows that the performance of the via will not change.

因此 EM 场仿真虽然是最彻底的做法，但耗时且对多数应用并非必需；优化过的 pogo via 拓扑
可以随叠层搬用，换板材时保持过孔拓扑即可。

**inter-layer via 与 pogo via 的区别**：换层过孔的设计自由度更大，变量是地过孔数量、
信号-地间距、信号/地钻孔尺寸、顶层/底层焊盘尺寸、NFP 去除、背钻、参考平面避让
（`02.03.07.07.02`）。但和 pogo via 一样，高频性能由过孔外径决定，fab note 要写钻孔
尺寸而非 FHS；示例设计中焊盘只在顶层和底层，地过孔直接连到第 1–6 层地平面
（`02.03.07.07.02.01`）。

**pogo block 兼容性**（`02.03.07.07.01`）：pogo 引脚密度会随 pogo cable、test head card
和系统版本增加。设计新 DUT board 时要为更高密度 block 预留**不连接的额外落点焊盘**，
否则更高密度 block 的探针会直接压到基材、走线、阻焊或涂层上。SD 与 HD 共用 100 mil
(2.54 mm) 栅格；VHD 栅格类似，但在中间多三排、偏移 50 mil (1.27 mm)，每排 16 个 pogo
pin。这部分的完整规则属于独立概念 `pogo-block-compatibility`。

**针尖形状与过孔深度**：knife edge tip 有三条接触棱、与针轴成 49.11°，每对棱夹 30°
凹面，在 26 mil FHS 的过孔里形成三点接触；cone shaped tip 是 90° 对称锥尖，至少两点
接触，可减小针尖与过孔长期磨损（`02.03.07.07.04.01` / `.02`）。两种针尖在 13 mil 最大
pin depth 的假设下适用同一套深度规则。

## 典型用法

一个符合文档要求的 DUT board 焊盘/过孔设计顺序（设计流程，非机台操作步骤）：

1. **先定 pogo block 类型与针型**：SD / HD / VHD，以及 knife edge 或 cone tip；两者决定
   栅格、焊盘尺寸与可接受的 pin depth。
2. **按密度兼容预留落点**：若未来可能上 HD/VHD，按更高密度 block 的栅格铺额外的不连接
   焊盘（VHD 需三排偏移 50 mil 的额外排）。
3. **焊盘开口**：digital/analog ≥1.4–1.5 mm，utility/DPS ≥1.6–1.8 mm，孔径 ≤0.7 mm；
   镀硬金 ≥30 µinches、Knoop 130–200。
4. **pogo 过孔**：26 +1/-3 mil FHS；地过孔 4 个相邻、信号-地间距 100 mil；地过孔直连
   地平面、不做热隔离。
5. **控制深度**：钻孔深度写 20 ±7 mil，保证针尖最大压入 13 mils。
6. **按速率选拓扑**：<2.5 Gb/s 用标准型可不背钻；≥2.5 Gb/s 对内层连接背钻到 stub
   ≲25 mils；10 Gb/s 级可考虑 UHS。
7. **fab note 写钻孔尺寸，不写 FHS**；如去 NFP、背钻与否要明确勾选，电源平面避让
   ≥ 地平面避让。

## 和谁有关

- **[[pin]]** —— pogo pin 的分配与栅格（`02.03.06` Pogo pin assignment）决定焊盘要对齐
  哪些落点；本页只讲焊盘/过孔的几何与电气原理。
- **[[dc-scale-xps256-card]]** —— XPS256 VHD pogo block 有产品专用规则，焊盘 56 mil
  (~1.42–1.5 mm)、受控深度 26 +1/-3 mil、深度 20 ±7 mil、pogo via 17.7 mil FHS 等，不能
  直接用本页的通用值（`02.03.08.01.07.04`）。
- **[[utility-line-assignments]]** —— utility pogo block 的引脚分配；utility/DPS 焊盘要按
  更大的 1.6–1.8 mm 处理。
- **[[dps128-dps64-cards]]** —— DPS 卡的 pogo cabling 与模型文件配置，属于同一 pogo 物理
  接口的另一侧。
- `pogo-block-compatibility` —— 本页只概括了 SD/HD/VHD 兼容原则，独立页仍在计划中。

## 版本

- `02.03.07.07`、`.01`、`.02`、`.02.01`、`.03`、`.04`、`.04.01`：`Introduced before
  SmarTest 6.3.2`。
- `.01`：**SmarTest 7.5.3 / 8.3.2** 增加 very-high-density (VHD) pogo block 的建议。
- `.03`：**SmarTest 7.1.4** 修改了 via examples 的数值。
- `.04.02`（cone shaped tip）：**Introduced in SmarTest 7.4.2**。
- 本 wiki 面向 SmarTest 7.10.3；本页按该版本文档整理，未在机台上验证。

## 出处

- `02.03.07.07_Pogo_pad_and_via_design.htm` —— 定义、机械要求与性能变量表、EM 仿真与
  可移植性结论。
- `02.03.07.07.01_Pogo_block_compatibility.htm` —— SD/HD/VHD 栅格、额外落点焊盘。
- `02.03.07.07.02_Inter-layer_via_design.htm` —— inter-layer via 的设计自由度与变量。
- `02.03.07.07.02.01_Inter-layer_via_examples.htm` —— 换层过孔示例、钻孔尺寸 vs FHS。
- `02.03.07.07.03_Pogo_via_examples.htm` —— standard / HS / UHS 三类 pogo via、2.5 Gb/s
  分界与背钻、三类设计共同 Note、10 Gb/s 眼图结论。
- `02.03.07.07.04_Pogo_via_depth_example.htm` —— 受控深度钻孔的公差传递与 20 ±7 mil。
- `02.03.07.07.04.01_Pogo_pin_with_knife_edge_tip.htm` —— knife edge tip 的三点接触。
- `02.03.07.07.04.02_Pogo_pin_with_cone_shaped_tip.htm` —— cone shaped tip 的两点接触与
  耐磨性。
- `02.03.08.01.07.04_XPS256_VHD_pogo_pad_and_via_design.htm` —— XPS256 VHD 的产品级
  焊盘/过孔尺寸（本页只引用其存在性与代表性数值）。
