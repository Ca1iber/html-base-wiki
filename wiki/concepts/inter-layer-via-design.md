---
type: concept
title: Inter-layer Via Design（层间过孔设计）
tags: [concept, dut-board, via, signal-integrity, back-drilling]
related:
  - "[[pin-configuration-tool]]"
  - "[[pin]]"
sources:
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.02_Inter-layer_via_design.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.02.01_Inter-layer_via_examples.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.02.03_Importance_of_ground_vias.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.02.04_Importance_of_via_stub_removal.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.02.02_Signal_trace__Microstrip_vs._Stripline.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07.03_Pogo_via_examples.htm
  - 02_System_reference/02.03_DUT_board_design_reference/02.03.07.07_Pogo_pad_and_via_design.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Inter-layer Via Design（层间过孔设计）

> 换层过孔不是“导通就行”的一个洞：地孔数量、钻孔外径、过渡处反焊盘、背钻共同决定它还算不算一段连续传输线。
> 把 FHS 当钻径写进制造文档、或只画信号孔不给参考地孔，板子照样导通，但高频性能会偏离设计。

## 是什么

**它与 pogo via 的分工**。pogo via 把 pogo pin 接到 DUT 板上的信号走线，受 pogo pin 的机械约束；inter-layer via 只负责让走线换层（例如外层 microstrip 进内层 stripline 再回到外层）。文档对两者的关系写得很直接：

> Like pogo via design, the design of vias for changing routing layers depends on several aspects. But unlike pogo via design, the design of inter-layer vias allows more freedom.

**为什么 DUT 板上会出现它**：这是选用 stripline 的代价。文档比较 microstrip 与 stripline 的优缺点时，把 inter-layer via 明确列为 stripline 的缺点（`02.03.07.02.02`）：

| 走线 | 优点 | 缺点 |
|---|---|---|
| Microstrip | smaller stackup；**no vias at DUT**；accessible | 镀层/涂层/外露、EMI、色散 |
| Stripline | copper trace、shielded、no-dispersion | **inter-layer vias**、larger stackup、no visual |

也就是说：想要 stripline 的屏蔽与低色散，就必须接受换层过孔；而换层过孔一旦处理不好，就把 stripline 的收益吃掉了。

**设计自由度体现在这些变量上**。文档逐条列出（`02.03.07.07.02`）：

- Number of ground vias
- Pitch between signal and ground vias
- Drill size of the signal via
- Drill size of the ground via
- Pad size if the via goes to the top or bottom layer
- Removal of non-functional pads (NFPs) (Yes / No)
- Back drilling (Yes / No)
- Reference plane clearance or swell

变量多不等于可以随意取值；下面四组机制说明它们为什么互相牵制。

### 1. 地孔提供参考平面

> For high-speed design it is important to use ground vias surrounding the signal via to provide a reference plane for the signal trace line through the via.

文档给出的对比图中，四个地孔包围的信号过孔（optimized）与完全没有地孔的过孔（non-optimized）差距很大：

> Beyond 1.5 GHz the performance of the non-optimized via drops drastically, while the optimized via shows a relative stable performance.

**读法**：1.5 GHz 是该对比图里的拐点，不是所有叠层的普适门限；但它说明地孔不是“多打几个更保险”的可选项，而是维持过孔处参考平面连续的结构条件。

### 2. 过渡处的参考平面 clearance（swell）要单独处理

顶层/底层 microstrip 过渡：

> the ground clearance (or ground swell) in this inter-layer design is reduced below or above the microstrip transition to reduce the discontinuity.

内层 stripline 过渡：

> Again, the ground clearance is reduced above and below the stripline transition, and the via stubs are back drilled.

同一节的 pogo via 文档把权衡讲得更完整：过渡层缩小 clearance 是为了减小不连续，其余层保持较大 clearance 是为了维持过孔结构的阻抗：

> On these layers the ground clearance is reduced to 70 mil compared to 100 mil in the other layers. The 70 mil ground clearance reduces the discontinuity in the transition, while the 100 mil ground clearance keeps the needed impedance on the via structure as the signal crosses those layers.

**错在哪**：如果整个过孔只用一种 clearance，要么过渡处不连续偏大，要么整段过孔阻抗偏低——两者都得不到“只有过渡处放宽、其余处保持阻抗”的效果。

### 3. 背钻消除 via stub

> Although it will increase costs, the removal of via stubs is a must at multi-gigabit data rates.

文档解释 stub 的失效形态：

> The via stub behaves like an antenna.

其 S 参数表现为有限带宽和多个谐振：

> It shows the limited bandwidth and the existence of several resonances.

**错在哪**：内层换层时若不做背钻，未用到的过孔段就是一根悬空短桩，在 multi-gigabit 速率下产生谐振、压缩带宽；板子直流导通测试发现不了这个问题。

### 4. 制造文档写 drill size，不是 FHS

> The via's outside diameter determines the high frequency performance. Therefore you must specify the drill size and not the "Finished Hole Size" (FHS) on the fabrication document.

**文档事实**：高频性能对应的是过孔外径，所以制造文档要给钻孔尺寸。

**推断**（文档未展开）：FHS 是镀铜后的成品孔径，与钻孔外径相差镀层厚度；若只写 FHS，板厂按自己的工艺反推钻孔，实际几何就可能偏离 EM 仿真/设计所用的过孔，高频性能随之偏离。**建议**：叠层与钻孔参数按 drill size 标注，并与仿真模型保持同一套尺寸。

### 5. 焊盘与 NFP

两个官方示例的共同布局：

> Both above via designs have pads only on the top and bottom layers. The ground vias are directly connected to the ground plane layers 1 through 6.

**文档事实**：示例里信号过孔的焊盘只留在顶层和底层，地孔直接连到第 1–6 层地平面。NFP（non-functional pad）的移除在种子里只作为 Yes/No 变量列出，文档没有给出取舍规则或阈值（文档未覆盖）。

## 典型用法

文档给的是两个经过优化的参考拓扑（`02.03.07.07.02.01`）：

> The first is a top to bottom inter-layer via, and the second is a via between two inner layers.

它们的适用条件与可复用性：

> Advantest optimized them for a 250 mil Rogers 4350/Getek stackup. Both designs can be used on different stackups without performance loss.

两个拓扑的差别：

- **top to bottom**：microstrip 过渡处缩小 ground clearance/swell，以减小不连续。
- **inner to inner**：stripline 过渡的上、下方都缩小 ground clearance，并对 via stub 做背钻。

**建议的配置顺序**（非文档明文）：先按走线类型（microstrip / stripline）确定是否需要换层 → 选 top-to-bottom 还是 inner-to-inner 拓扑 → 定信号孔与地孔的 drill size → 定地孔数量与信号-地孔间距 → 定过渡层 clearance/swell → 决定 NFP 移除与背钻 → 制造文档按 drill size 标注。最后一步不能改成 FHS。

## 和谁有关

- **[[pin-configuration-tool]]** —— pin configuration 里 signal-to-pogo pin 的分配以 DUT board 的 pogo/走线设计为物理输入；过孔拓扑错了，pin 分配所假设的通道就与实物不一致。
- **[[pin]]** —— pin 阶段要求通道到 DUT pin 的分配以 DUT board wiring 为输入（`02.08.04.18.01.01`）；本页是这块板级物理实现的换层细节。
- `Pogo pad and via design`（`02.03.07.07`）—— 节级总述；pogo via 有机械下限（焊盘、钻孔、地孔数、100 mil 间距），inter-layer via 没有这些机械约束，因而更自由。
- `Pogo via examples`（`02.03.07.07.03`）—— 给出过渡层 clearance 70 mil vs 其余层 100 mil 的机理解释，本页借用来说明“只在过渡处缩小”的原则。
- `Importance of ground vias`（`02.03.07.02.03`）—— 地孔与参考平面、1.5 GHz 对比。
- `Importance of via stub removal`（`02.03.07.02.04`）—— 背钻、stub 天线效应与谐振。
- `Signal trace: Microstrip vs. Stripline`（`02.03.07.02.02`）—— stripline 必须用 inter-layer via 的原因。

## 版本

- 种子页与 examples 页都只标注：`Introduced before SmarTest 6.3.2`。
- 未记录 inter-layer via 设计的后续修改或废弃（文档未覆盖）。
- 同章 `Pogo via examples` 有 `SmarTest 7.1.4: Modified values in via examples`，但那是 pogo via 示例的修改，不能当作本页 inter-layer 设计的版本变更。
- 本 wiki 面向 SmarTest 7.10.3；本页为文档整理，未在机台/实物板上验证。

## 出处

- `02.03.07.07.02_Inter-layer_via_design.htm` —— 定义、与 pogo via 的差异、八个设计变量、引入版本。
- `02.03.07.07.02.01_Inter-layer_via_examples.htm` —— 两个示例拓扑、250 mil Rogers 4350/Getek 叠层、过渡处 clearance、背钻、焊盘只留顶层/底层、drill size 而非 FHS。
- `02.03.07.02.03_Importance_of_ground_vias.htm` —— 地孔提供参考平面的原理、1.5 GHz 对比。
- `02.03.07.02.04_Importance_of_via_stub_removal.htm` —— 背钻必要性、stub 天线效应与谐振。
- `02.03.07.02.02_Signal_trace__Microstrip_vs._Stripline.htm` —— stripline 的缺点是 inter-layer vias。
- `02.03.07.07.03_Pogo_via_examples.htm` —— 过渡层 70 mil / 其余层 100 mil 的 clearance 权衡。
- `02.03.07.07_Pogo_pad_and_via_design.htm` —— pogo pad/via 的机械约束与变量清单，作为对照。
