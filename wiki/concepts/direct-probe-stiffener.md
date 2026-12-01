---
type: concept
title: Direct-Probe Stiffener（Direct-Probe 探针卡加强框）
tags: [concept, direct-probe, stiffener, probe-card, bridge-beam, dut-board]
related:
  - "[[project]]"
  - "[[pogo-pad-and-via-design]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12.01.02_Direct-Probe_stiffener.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.10.01_DUT_board_stiffeners.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.10.01.05_DUT_board_stiffener_guiding_pins_and_mating_holes.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.10.03_DUT_board_stiffener_manufacturing_guidelines.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01_Direct-Probe_interface.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.01_Direct-Probe_probe_card_specifications.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.02_Direct-Probe_PSRF_probe_card_specifications.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.02_Direct-Probe_probe_card_details.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.02.01.01_Direct-Probe_detail__tight_tolerance_CAM_post.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.02.01.02_Direct-Probe_detail__tight_tolerance_guide_pin.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.02.01.03_Direct-Probe_detail__Roller_assemblies.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.02.01.04_Direct-Probe_detail__handles.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.05.01_Step_1__Check_stiffener_specification.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.04_Direct-Probe_bridge_beams.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.06.02_DUT_docking_for_Direct-Probe.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12.01.01_Direct-Probe_probe_card_layout_information.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.12.01.23_Wave_Scale_RF_PCB_layout_and_stiffener_info_for_Direct-Probe.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Direct-Probe Stiffener（Direct-Probe 探针卡加强框）

> Direct-Probe 的 stiffener 不是“能装上就行”的金属板：文档用 bridge beam × stiffener
> 兼容表把可用组合写死，选错变体是 **Not supported**；平面度又以 stiffener frame 上的
> datum A（4 个 contact tab）为基准，测量顺序错了，后面所有 probe head 调整都会跟着错。

## 语法 / 参数

本概念没有 SmarTest 命令。可直接引用的量是产品号、修订版和机械基准：

| 项目 | 文档值 |
|---|---|
| Universal stiffener | 文档并列写作 `E7018DP` / `E7018-64170`；bridge beam 兼容表要求最低修订 **Rev. K** |
| SECRON digital stiffener | `E5150-60221`，seed 的修订记录为 **Rev. G** |
| Legacy dedicated non-RF | `N2360-61076`（no Advantest product），不得用于新设计 |
| Legacy dedicated RF | `N2360-61097`（no Advantest product），不得用于新设计 |
| Datum A | 4x contact tabs（probe card/stiffener assembly 上） |
| 平面度（parallelism） | 315 × 214 mm 区域内 16 个标注面 ≤ 0.03 mm；区域外 ≤ 0.25 mm |
| CAM follower 高度 | 4 个均为 13.00 ± 0.05 mm |
| Guide pin | 直径 6.09 mm，限制最大位移 ±10 μm |
| Roller assemblies | 8 个外侧 + 8 个内侧，把 probe card 夹到 tester DUT interface |
| Handles | wafer probing 用标准 handle；final test 用 flip handle |

**文档事实**：上表的平面度与 CAM follower 高度出自 `02.03.11.01.03.05.01` 的
“Step 1: Check stiffener specification”，是 stiffener/probe-card assembly 的验收值，
不是 SmarTest 配置参数。

## 是什么

### 1. 它是 probe card 机械链中的一环

通用 DUT board stiffener 的职责是承受 pogo 针压力并保持整块板的平面度：

> DUT board stiffeners provide the necessary mechanical stability to resist the pressure
> exerted on the DUT board by the pogo pins and to ensure board flatness over the entire
> contact area of the DUT board.

> Stiffeners also provide the locking elements for docking the DUT board assembly to the
> DUT interface.

Direct-Probe 的 stiffener 属于同一家族，但在组件表里被写成
“Large DUT board stiffener for RF, digital, and mixed signal”（`02.03.11.01.01`、
`02.03.11.01.02`）。在这个接口中，它还承担 probe card 的框架和安装基准：

> The prober head plate hosts the Direct-Probe kit that consists of the Direct-Probe ring
> insert and the bridge beam. Direct-Probe ring insert and bridge beam are designed to frame
> the probe card.

> The bridge beam locks the probe card to the prober head plate. It provides the planarity
> reference and mechanism through which the forces from the probes can be transferred
> efficiently to the prober head plate structure.

**区分两个基准**：bridge beam 的 “planarity reference” 在 prober 侧，用于锁紧与传递
probe force；probe card assembly 自身的基准是 stiffener frame 上的 datum A（见第 4 节）。
两者不能混为一谈。

因此机械链是 **probe card → stiffener → bridge beam → prober head plate**。文档要求
最小化变形，否则各探针的接触会不一致：

> You have to minimize the deflection to ensure that all pins contact similar at all
> contact points.

**为什么公差重要**：通用章节写明 stiffener 必须按紧公差制造，推荐直接向 Advantest
购买；自行制造时必须严格照图纸：

> To ensure long-term reliable contact to all pogo pins, it is essential that stiffeners
> are manufactured to close mechanical tolerances. For best results, it is recommended that
> you purchase stiffeners directly from Advantest.

**文档未覆盖**：`E7018DP` 的专属尺寸公差与图纸细节（在 zip 图纸包内）；正文只给出
datum A 平面度、CAM follower 高度和 guide pin 等验收值。通用 DUT board stiffener 的
制造规则见第 6 小节。

### 2. “Universal” 覆盖的是 digital / mixed signal 与 PSRF，不是所有 RF

seed 的选型句是：

> For full-capability and RF applications use the 'Universal Stiffener'.

**文档事实**：universal 同时出现在 digital/mixed-signal 与 PSRF 两种 probe card 的
组件表中，part number 都是 `E7018DP`。它也同时适配两种 PCB form factor：
dedicated non-RF SACC large PCB（`N2360-90104` FF / `N2360-90105` KOZ）和
universal and RF SACC large PCB（`N2360-90119` / `N2360-90120`）都写明
“fits with Direct Probe universal stiffener”（`02.03.12.01.01`）。

**误读点**：这里的 “RF” 不能扩到 WSRF/PMUX/WSMM。bridge beam 兼容表只把 universal
（Rev. K）标为 digital（E8016BBD）与 PSRF（E8016BBRF）**Supported**；对 WSRF/PMUX
（E8016BBWS）和 WSRF/PMUX/WSMM（E8016BBMM）都是 **Not supported**。这些组合另有专用
stiffener（见下一节）。

**Legacy 状态**：

> Please do not use the following stiffeners for new designs.

`N2360-61076`（dedicated non-RF）与 `N2360-61097`（dedicated RF）都标为
“no Advantest product”，且各自的 Note 都指向 `E7018DP` 作为新设计替代。

### 3. 错在哪：technology、stiffener、bridge beam 必须按表闭合

把三者当成独立可选项是主要错误来源。`02.03.11.01.04` 给出的兼容表是：

| Stiffener | Digital E8016BBD | PSRF E8016BBRF | WSRF+PMUX E8016BBWS | WSRF+PMUX+WSMM E8016BBMM |
|---|---|---|---|---|
| Universal `E7018-64170`（Rev. K） | Supported | Supported | Not supported | Not supported |
| PMUX `E8021-64170`（Rev. F） | Not supported | Not supported | Supported | Supported |
| WSRF `N2605-64170`（Rev. G） | Not supported | Not supported | Supported | Supported |
| WSMM `E8027-64170` | Not supported | Not supported | Supported | Supported |
| Twinning `E8028-64170`（Rev. B） | Supported | Not supported | Supported | Supported |
| Legacy Digital `N2360-61076` | Supported | Not supported | Supported | Supported |
| Legacy PSRF `N2360-61097` | Not supported | Supported | Not supported | Not supported |

**文档事实**：表中 `Supported` / `Not supported` 是 bridge beam 与 stiffener 的机械
支持关系，不是软件开关。**典型错法**：因为 universal 名字里带 “RF” 就把它配给
E8016BBWS（WSRF + PMUX），表里明确是 `Not supported`；反过来，PMUX/WSRF/WSMM 专用
stiffener 也不能配 digital 或 PSRF bridge beam。

**文档未覆盖**：`Not supported` 的具体干涉位置和失效模式；不要自行推断“只差一点”。

**SECRON 的空白**：seed 把 `E5150-60221` 列为 “SECRON Direct Probe digital stiffener”，
但 bridge beam 兼容表没有这一行。**文档未覆盖** 它与四种 bridge beam 的支持关系。
**建议**：不要从 “digital stiffener” 这个名字推断它可配 E8016BBD，使用前向 Advantest
确认。

**为什么变体形状本身有含义**：WSRF stiffener 有两个 feet，会在板完全 dock 前碰到
MUX cards frame 的 guide pin，形成机械防护：

> The WSRF stiffener has two feet that will touch the guide pins of the MUX cards frame
> before the board is completely docked.

**推断**：既然防护来自 stiffener 的几何形状，换错变体时这条防护就不再成立；文档没有
把这一点写成对其它变体的警告。

### 4. 一旦装上：datum A 和测量顺序决定接触

stiffener frame 上的 4 个 contact tab 是 probe card assembly 的 datum A。文档规定：

> All subsequent planarity adjustments to the probe card assembly, such as adjusting the
> probe head planarity, should be made in reference to datum A (4x contact tabs) of the
> probe card assembly.

测量顺序不能提前。probe card 固定到 stiffener frame 时会产生静态变形，所以 datum A
平面度必须在 PCB 已经装上之后测量和调整：

> The probe card assembly may experience static deflection when the probe card is attached
> to the stiffener frame, thus the requirement to measure and adjust the datum A planarity
> of the probe-card assembly after the PCB has been attached.

调整手段是在 contact tab 下加 round shim；CAM post 允许不拆 PCB 就拆下并调整 contact
tab，并可使用 CAM shims。CAM post 的四个参考面保证 probe card 与 bridge beam 的精确
接触（`02.03.11.01.03.02.01.01`）。

**错在**：把平面度当成 stiffener 单件的属性、在装 PCB 前测量；或者改用别的面作基准。
文档把所有后续调整（包括 probe head planarity）统一到 datum A。

### 5. 定位、锁紧与 docking 许可

stiffener 还提供定位和锁紧：guide pin 直径 6.09 mm，限制最大位移 ±10 μm；8 个外侧
加 8 个内侧 roller assemblies 把 probe card 夹到 tester DUT interface；handles 分
wafer probing 标准件与 final test 的 flip 件。

它同时是 DUT docking 的许可条件：

> There are stiffener detect sensors to prevent DUT docking to avoid damages of the docking
> mechanism, when the DUT board is not in the right position.

> The semi automated card changer cannot be used without stiffener detect.

SD LED 的三种状态分别是 “Stiffener is in the right position” / “Stiffener is in a bad
position” / “No stiffener at DUT interface”。**错在**：把没有 stiffener 或位置不对当成
普通告警；文档写的是 DUT docking 被阻止（prevented），SACC 也无法使用。

### 6. 自制或第三方制造时的通用规则

seed 里的 universal/SECRON 包都是 “3rd Party Fabrication Package”。`02.03.10.03`
给出通用 DUT board stiffener 制造指南；它没有点名 Direct-Probe，是否逐条适用于
`E7018DP`，文档未明确。可引用的原则：

- **不要铣削 stiffener 来给走线或器件让位**。文档明确说铣削会降低装配的机械稳定性；
  尽量把走线放内层，元件放可用安装区。
- **表面处理有指定工艺**：铝件用 clear anodizing，钢件用 hard-chromium electroplating，
  不锈钢表面 passivate；推荐涂层厚度 10–15 µm。图纸尺寸是涂层后的最终尺寸。
- **第三方件必须可追溯**：顶面刻公司名、logo 和 part number；顶面和底面需有刻印箭头，
  装对时指向 manipulator（原文 “Two engraved arrows on the top and on the bottom
  surface”）。
- Advantest 不对非 Advantest stiffener 造成的直接或间接损坏负责。

**推断**：这些规则针对的是机械稳定性与长期接触可靠性；擅自铣削、换涂层或省略标识，
会破坏前文所说的紧公差和装配方向，但文档没有给出每种改动对应的具体失效阈值。

## 典型用法

选型顺序（**建议**，综合上述文档事实）：

1. **先定 bridge beam**：digital/mixed signal 高 pin count 用 `E8016BBD`；PSRF 用
   `E8016BBRF`；WSRF + PMUX 用 `E8016BBWS`；WSRF + PMUX + WSMM 用 `E8016BBMM`。
2. **再按兼容表选 stiffener 与最低修订**：digital/PSRF 用 universal `E7018DP`
   （Rev. K）；PMUX 用 `E8021-64170`（Rev. F）；WSRF 用 `N2605-64170`（Rev. G）；
   WSMM 用 `E8027-64170`；twinning 用 `E8028-64170`（Rev. B）。
3. **PCB FF / KOZ 与卡型匹配**：dedicated non-RF 用 `N2360-90104_D` / `N2360-90105_C`；
   universal/RF 用 `N2360-90119_5` / `N2360-90120_E`。两种都写明可配 universal
   stiffener。
4. **组装后测 datum A**：装好 PCB 再测 contact tab 平面度，按需加 shim；同时检查
   4 个 CAM follower 高度 13.00 ± 0.05 mm。

**最小组合示例**（跨页文档事实）：

- 非 RF、数字/混合信号：`E8016BBD` bridge beam + `E7018DP`（Rev. K）universal
  stiffener + dedicated non-RF PCB（`N2360-90104` / `N2360-90105`）。
- PSRF：`E8016BBRF` bridge beam + `E7018DP`（Rev. K）universal stiffener +
  universal/RF PCB（`N2360-90119` / `N2360-90120`）。

新设计不要再用 legacy `N2360-61076` / `N2360-61097`；`E5150-60221` 的 bridge beam
兼容性先确认。

## 和谁有关

- **[[project]]** —— project 阶段包含 DUT board 设计与资源规划；本页是其机械前置约束。
- **[[pogo-pad-and-via-design]]** —— 通用 DUT board stiffener 的 guiding pin 用于改善
  pogo pin 与 via pad 的对位；注意它与 Direct-Probe 的 6.09 mm probe card/stiffener
  guide pin 不是同一套定位，不能混用。
- **`bridge beam`**（E8016BBD / BBRF / BBWS / BBMM）—— 与 stiffener 直接机械配对，
  兼容关系见上表；文档没有独立 wiki 页。
- **`Direct-Probe interface`** —— prober head plate 上的 ring insert + bridge beam
  框住 probe card；本页的 stiffener 是该机械链中的 probe card 侧零件。
- **`SECRON E5150-60221` / legacy `N2360-61076` / `N2360-61097`** —— 文档未建独立页；
  选型时以兼容表和 legacy 警告为准。

## 版本

- Direct-Probe 接口本身自 **SmarTest 6.5.4** 起（`02.03.11.01`）；本页的 stiffener
  图纸/产品页写 **Introduced in SmarTest 7.2.1**。
- Universal stiffener 修订：**7.4.0** 更新到 Rev. F；**7.4.1** 更新到 Rev. G 的
  3rd-party fabrication package；**7.5.0 / 8.1.3** 更新到 Rev. J；**7.5.2 / 8.2.2**
  更新到 Rev. K。
- Bridge beam 兼容表（`02.03.11.01.04`）要求 universal 最低 **Rev. K**，该页自
  SmarTest **7.5.3 / 8.3.0** 起。更低修订是否可用，文档未覆盖。
- SECRON `E5150-60221` 在 **SmarTest 7.5.2 / 8.2.3** 更新到 Rev. G。
- 种子页还记录：**7.4.4** 新增 V93000 Direct-Probe probe card specifications
  `N2360-90117_C`；**7.5.1 / 8.2.1** legacy 包内 `N2360-90120` 更新到 rev D；
  **7.6.2 / 7.10.2 / 8.4.4** `N2360-90119` 更新到 rev 5、`N2360-90120` 更新到 rev E。
- Legacy `N2360-61076` / `N2360-61097` 仍随文档提供 fabrication package；其中
  `N2360-61097_H` 包在 SmarTest 7.6.2 / 7.10.2 / 8.4.4 更新过，但两者都明确不得用于
  新设计。
- 本 wiki 面向 SmarTest 7.10.3；以上为文档事实，未在机台上验证。

## 出处

- `02.03.12.01.02_Direct-Probe_stiffener.htm` —— 种子：universal / SECRON / 两个 legacy
  stiffener 的产品号、图纸包和修订历史。
- `02.03.10.01_DUT_board_stiffeners.htm` —— 通用 DUT board stiffener 的机械稳定性、
  平面度、docking 锁定件和紧公差采购建议。
- `02.03.10.01.05_DUT_board_stiffener_guiding_pins_and_mating_holes.htm` —— 通用
  DUT board stiffener 的 guiding pin 用于 pogo pin 与 via pad 对位；与 Direct-Probe
  的 6.09 mm guide pin 区分。
- `02.03.10.03_DUT_board_stiffener_manufacturing_guidelines.htm` —— 通用制造规则：
  不得铣削、表面处理/涂层、第三方件标识、免责声明。
- `02.03.11.01_Direct-Probe_interface.htm` —— Direct-Probe 定义、ring insert + bridge
  beam 框住 probe card、bridge beam 的锁紧与力传递。
- `02.03.11.01.01_Direct-Probe_probe_card_specifications.htm` —— 组件表把
  `E7018DP` 写成 large DUT board stiffener（digital/mixed signal/PSRF）。
- `02.03.11.01.02_Direct-Probe_PSRF_probe_card_specifications.htm` —— PSRF 组件表同样
  指定 `E7018DP`。
- `02.03.11.01.03.02_Direct-Probe_probe_card_details.htm` —— 必须最小化 deflection，
  使所有 pin 接触一致。
- `02.03.11.01.03.02.01.01_Direct-Probe_detail__tight_tolerance_CAM_post.htm` ——
  CAM post 允许不拆 PCB 调整 contact tab、使用 CAM shims，四个参考面接触 bridge beam。
- `02.03.11.01.03.02.01.02_Direct-Probe_detail__tight_tolerance_guide_pin.htm` ——
  guide pin 6.09 mm、±10 μm 位移限制。
- `02.03.11.01.03.02.01.03_Direct-Probe_detail__Roller_assemblies.htm` —— 8 外 + 8 内
  roller assemblies 夹紧 probe card。
- `02.03.11.01.03.02.01.04_Direct-Probe_detail__handles.htm` —— 标准 handle 与 flip
  handle 的用途。
- `02.03.11.01.03.05.01_Step_1__Check_stiffener_specification.htm` —— datum A、
  装 PCB 后测平面度、shim、0.03 / 0.25 mm 与 13.00 ± 0.05 mm 验收值。
- `02.03.11.01.04_Direct-Probe_bridge_beams.htm` —— supported stiffeners、bridge beam
  与 stiffener 的完整兼容表、最低修订。
- `02.03.11.01.06.02_DUT_docking_for_Direct-Probe.htm` —— stiffener detect、DUT docking
  阻止条件、SACC 依赖。
- `02.03.12.01.01_Direct-Probe_probe_card_layout_information.htm` —— PCB FF/KOZ 包，
  以及两种 PCB 均可配 universal stiffener 的事实。
- `02.03.12.01.23_Wave_Scale_RF_PCB_layout_and_stiffener_info_for_Direct-Probe.htm` ——
  WSRF stiffener 的两个 feet 与 MUX cards frame 的机械防护。
