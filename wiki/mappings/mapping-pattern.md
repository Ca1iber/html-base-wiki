---
type: mapping
title: Pattern / Vector 配置 — 跨层映射
tags: [mapping, pattern]
layer: n/a
stage: pattern
related:
  - "[[pattern]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16_Pattern_Tools.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01_Pattern_Explorer.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.02_Creating_a_pattern.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.03_Viewing_and_editing_bursts_in_the_Pattern_Explorer.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.04_Creating_a_multiport_burst.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.05_Creating_and_assigning_a_port_burst.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.11_Importing_patterns.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.12_Exporting_patterns.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.14_Editing_properties_in_the_Pattern_Explorer.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.14.01_Moving_vectors_to_another_memory_type.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.15_Working_with_pattern_master_files.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.15.01_Creating_a_pattern_master_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.15.02_Loading_or_initializing_a_pattern_master_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.15.04_Saving_a_pattern_master_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.02.06.01_Opening_the_Pattern_Editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.02.06.10_Inserting__editing__and_deleting_sequencer_instructions.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.02.06.10.02_Sequencer_instructions.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.02.06.14_Masking_and_activating_signals.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.04.01_Definitions__Vector__Pattern__Burst__etc.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.01.01_The_label_definition.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.05_The_pattern_master_file.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.07.04_Executing_a_label.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.08.05.03_Burst_labels_and_multi-port_burst_labels.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.08.05.03.01_Burst_labels.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.08.05.03.02_Multi-port_burst_labels.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.01.10.04_Defining_sequencing_groups.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.02.26_SQLA__SQLA__-__SeQuencer_Label_Attribute.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.02.27_SQLB__SQLB__-__SeQuencer_LaBel_definition.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.02.28_SQPG__SQPG__-__SeQuencer_ProGramming.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.02.29_SQSL__SQSL__-__SeQuencer_Start_Label.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.02.32_SREC__SREC__-__Set_RECeiver_mask.htm
  - 02_System_reference/02.06_Command_Reference/02.06.07.02.34_TSTL__TSTL__-__TeST_Label.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.167_PRIMARY_STATUS_-__Primary.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.77_FW_TASK.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.29_TestsuiteProxy.setSequencerLabel.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.09_TestsuiteProxy.getSequencerLabel.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Pattern / Vector 配置 — 跨层映射

> 本页只列 GUI、文件、L1、L2、L3 之间的对应关系；label、vector、sequencer 的单层细节在 [[pattern]]。

## 对照表

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 新建 pattern（新 label） | Pattern Explorer 右键 `New > Pattern`，填 Pattern Name / Type / Port / Memory Type / Wavetable / Folder（`02.08.04.16.01.02`） | pattern 文件，默认目录 `../vectors`；pattern master file setup 下保存时自动加入 master file（`02.08.04.16.01.02`） | `?` | `?` | `?` |
| 选 label 的 base wavetable / port | New Pattern 的 `Wavetable` 字段（`02.08.04.16.01.02`） | `?` | `SQLB` 的 base wavetable 与 port 参数（`02.06.07.01.01.01`、`02.06.07.02.27`） | `?` | `?` |
| 激活 label 进入编辑 | Pattern Explorer 双击 pattern；Pattern Editor 打开并显示该 pattern（`02.08.04.16.02.06.01`） | `?` | `TSTL`（`02.06.07.02.34`） | `?` | `?` |
| 插入 / 编辑 / 删除 sequencer instruction | Pattern Editor 的 Instruction 列；`Insert Instruction` 或直接输入（`02.08.04.16.02.06.10`） | `?` | `SQPG` 写入 / 覆盖指令；插入前用 `INSI` / `INGV`，删除用 `DELI` / `DELV`（`02.08.04.16.02.06.10.02`、`02.06.07.02.28`） | `?` | `?` |
| 建 burst / port burst / multiport burst | Pattern Explorer `New > Pattern` 选 `Burst`；`New > Multiport Burst`；`New > Port Burst`（`02.08.04.16.01.03`、`02.08.04.16.01.04`、`02.08.04.16.01.05`） | port burst 文件在显式保存 multiport burst 前不写入指定目录（`02.08.04.16.01.04`）；所属 pattern 文件（`02.08.04.16.01.03`） | `?` | `?` | `?` |
| 定义 sync group | Pattern Explorer 的 `Sync Group` 单元；New Multiport Burst / New Port Burst 对话框（`02.08.04.16.01.14`、`02.08.04.16.01.04`） | `?` | `SQLB` 的 sequencing group（synchronization group）参数（`02.06.07.01.10.04`） | `?` | `?` |
| 全局屏蔽 / 激活 pin | Pattern Editor 的 masking / activating（`02.08.04.16.02.06.14`） | pattern master file：`.<pattern_master_file_name>.SREC`（`vectors` 子目录）；global pattern file：文件内的 `SREC` 属性行（`02.08.04.16.02.06.14`） | `SREC`（`02.08.04.16.02.06.14`、`02.06.07.02.32`） | `?` | `?` |
| 组织 / 加载 / 保存 pattern 文件 | Test Program Explorer 右键 `Load` / `Initialize Pattern Master File`，选 `*.pmfl`；`File > Save` / `Save As`（`02.08.04.16.01.15.02`、`02.08.04.16.01.15.04`） | pattern master file：`hp93000,pattern_master_file,0.1` 头 + `path:` / `files:`；引用的 pattern 文件（`02.06.07.01.05`） | `?` | `?` | `DataManager`：`dm_pattern_master_file`、`dm_pload`、`dm_plinit`、`Dm_blload`、`Dm_pldump`、`Dm_ustate`、`Dm_labsave`；写既有文件用 `dm_vector`（`02.09.01.09.02`） |
| 导入 / 导出 pattern（ASCII / STIL） | `File > Import > 93000 > Pattern`；`File > Export > 93000 > Pattern`（`02.08.04.16.01.11`、`02.08.04.16.01.12`） | 导入：`.avc` / `.tmf` / `.wtb` 或 `.pat.stil`，日志 `.v2blog` / `.stilImplog`；导出：`*.avc`（`02.08.04.16.01.11`、`02.08.04.16.01.12`） | `?` | `?` | `v2b` / `stil2bin`（导入）；`b2a` / `bin2stil`（导出）（`02.08.04.16.01.11`、`02.08.04.16.01.12`） |
| 给 test suite 绑定 start label | Testsuite dialog 的 start label（`02.07.04.01.167`） | `?` | `?` | `PRIMARY_STATUS::label()`（`02.07.04.01.167`） | `TestsuiteProxy::setSequencerLabel()` / `getSequencerLabel()`（`02.09.01.14.02.01.29`、`02.09.01.14.02.01.09`） |
| 改变 pattern 的 memory type（VM / SM / SHMEM） | Pattern Explorer 的 `Memory` 列；从 Pattern Explorer 的说明链到 `conv_vector`（`02.08.04.16.01.14`、`02.08.04.16.01.14.01`） | source vector file / target vector file（`02.08.04.16.01.14.01`） | `?` | `?` | `conv_vector -target SM / VM / SHMEM ...`（`02.08.04.16.01.14.01`） |

## 证据分档（逐格）

`①` = 文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，另一侧写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 新建 pattern | ① | ① | ③ | ③ | ③ |
| base wavetable / port | ① | ③ | ① | ③ | ③ |
| 激活 label 进入编辑 | ① | ③ | ① | ③ | ③ |
| sequencer instruction | ① | ③ | ① | ③ | ③ |
| burst / port burst / multiport burst | ① | ① | ③ | ③ | ③ |
| sync group | ① | ③ | ① | ③ | ③ |
| 全局屏蔽 / 激活 pin | ① | ① | ① | ③ | ③ |
| pattern master file | ① | ① | ③ | ③ | ① |
| 导入 / 导出 pattern | ① | ① | ③ | ③ | ① |
| test suite 的 start label | ① | ③ | ③ | ① | ① |
| memory type 转换 | ② | ① | ③ | ③ | ① |

本页只有第 11 行 GUI 格靠 `②`；其余非 `?` 的格子都有正文逐字引文。**本页没有 `—` 格**：
所有空白都是 `?`（本页没找到证据），不声称某一层「不存在」。

## ① 文档明说对应

**`New > Pattern` → pattern 文件**（`02.08.04.16.01.02`）：

> In the main area of the Pattern Explorer right-click and select New > Pattern.

> Folder: The folder containing the new pattern file. The default is ../vectors. This option is available only in a pattern master file setup. When saving the new pattern, it is automatically added to the pattern master file.

**base wavetable：GUI 字段 ↔ `SQLB` 参数**（`02.08.04.16.01.02`、`02.06.07.01.01.01`）：

> Wavetable: The wavetable that is used for the Pattern Editor in collapsed mode. […] This wavetable is called base wavetable and is only used to display the device cycle names or state characters in the Pattern Editor.

> A label is defined with the SQLB command.

> The definitions of this wavetable (waveform set for fixed timing) are used by the Pattern Tool.

后一句把 `SQLB` 的 base wavetable 直接指向 Pattern Tool；前一句说明 GUI 的 `Wavetable` 字段就是 base wavetable。

**Pattern Editor 的选中 label ↔ `TSTL`**（`02.06.07.02.34`、`02.06.07.02.27`、`02.08.04.16.02.06.01`）：

> The TSTL (TeST Label) command activates the label specified by label for editing.

> Application: Edit and download command in Pattern Tool.

> […] the label selected for editing (in the Pattern Tool) by the TSTL (TeST Label) command […]

GUI 侧对应：

> The Pattern Editor opens and displays the selected pattern.

**Instruction 列 ↔ `SQPG`**（`02.08.04.16.02.06.10`、`02.08.04.16.02.06.10.02`）：

> The Pattern Editor allows you to insert sequencer instructions into a pattern, and also to edit and delete sequencer instructions.

> The sequence of the two parameters is different for the SQPG command and the Sequencer instructions of the pattern editor: command SQPG utilizes the sequence "param_1 = label if error flag is not set" and "param_2 = label if error flag is set" for the two instructions COGO and JMPE; the reversed sequence […] is used for the two sequencer instructions COGO and JMPE of the pattern editor.

同一页还写明默认指令是 `GENV`：

> The default instruction is GENV (GENerateVectors) for every vector, but the system does not display it and you do not have to enter it.

**burst 的 GUI 定义与文件落点**（`02.08.04.16.01.03`、`02.08.04.16.01.04`）：

> Burst patterns (or bursts) are a pattern type. They consist of call instructions to main patterns, which are executed in series without any break.

> If you need to create a burst, right-click, select New > Pattern, and choose Burst as Pattern Type.

> In the Pattern Explorer, right-click and select New > Multiport Burst.

> The port burst files are not written to the specified folder, until you explicitly save the created multiport burst.

**sync group：GUI ↔ `SQLB`**（`02.08.04.16.01.14`、`02.06.07.01.10.04`）：

> In the Sync Group cell of the port burst, either type the name of a new sync group or use content assist (Ctrl + spacebar) to list the existing sync groups.

> They can be defined in the timing specification as timing sequencing groups, or in the vector setup (with the Multiport Burst setup tool or the SQLB command) as synchronization groups.

**mask：GUI ↔ `.SREC` 文件 ↔ `SREC` 命令**（`02.08.04.16.02.06.14`）：

> Masking a signal causes all compare actions for that pin or pin group (the L and H receive edges) to be treated as if they were defined as "Do not care" receive edges (X) in the wavetable.

> If you work with a pattern master file, the global mask information is stored in the .<pattern_master_file_name>.SREC file in the vectors subdirectory of the device directory. This hidden file contains the SREC firmware command with the list of globally masked pins.

> SREC X, (Q0, Q7)

**pattern master file：GUI ↔ 文件 ↔ `DataManager`**（`02.08.04.16.01.15.02`、`02.08.04.16.01.15.04`、`02.06.07.01.05`、`02.09.01.09.02`）：

> In the Test Program Explorer right-click the pattern item and select Load. This opens the file selection dialog. Select a pattern master file (*.pmfl) to load and click OK.

> You can save a pattern master file with its original file name, or as single pattern pattern file containing all referenced patterns.

> The pattern master file contains the names of the pattern files and also the directory path where they are located.

> This procedure allows access from within a program to the SmarTest Test Program Explorer (successor of the Data Manager). The programming interface is the mirror image of the interactive interface.

`DataManager` 的 `Fid` 表把 `dm_pattern_master_file` 描述为 "pattern master file"；
`Opc` 表把 `dm_pload` 描述为 "load pattern master file"，`dm_plinit` 为 "initialize pattern master file"。

**导入 / 导出：GUI ↔ 文件 ↔ 转换工具**（`02.08.04.16.01.11`、`02.08.04.16.01.12`）：

> The pattern import uses either the ASCII Interface tool v2b (vector to binary conversion), or the STIL tool stil2bin (STIL to binary) respectively.

> On the main menu bar, click File > Import > 93000 > Pattern.

> For the ASCII Interface format: <pattern_name>.avc (ASCII vector file) <pattern_name>.tmf (timing map file) <pattern_name>.wtb (contains only the name of the base wavetable for the imported pattern)

> For the STIL format: <pattern_name>.pat.stil

> The pattern export uses either the ASCII Interface tool b2a (binary to ascii conversion), or the STIL tool bin2stil (binary to STIL) respectively.

> […] the selector name will be used as the ASCII device cycle name in the created *.avc file.

> On the main menu bar, click File > Export > 93000 > Pattern.

**test suite 的 start label：Testsuite dialog ↔ `PRIMARY_STATUS` ↔ `TestsuiteProxy`**（`02.07.04.01.167`、`02.09.01.14.02.01.29`）：

> Start label specified on Testsuite dialog window

> Start label specified by PRIMARY_STATUS

> This member function specifies the (digital) sequencer start label name to be activated.

> This function sets the sequencer label for the test suite.

`PRIMARY_STATUS` 页的对照表把 «Testsuite dialog 的 start label» 与 «`PRIMARY_STATUS` 指定的 start label» 并排；
`TestsuiteProxy.setSequencerLabel()` 的说明直接称其为 test suite 的 sequencer label。

**memory type：vector 文件 ↔ `conv_vector`**（`02.08.04.16.01.14.01`）：

> A convenient way to move the vectors of a pattern from vector memory (VM) to sequencer memory (SM) is to use the conv_vector tool which is shipped with the ASCII Interface.

> conv_vector -target <option><source_file><target_file>

> -target <str> The conversion target; one of MCU, C200...P1000, F330, SM(Sequencer Memory), VM(Vector Memory), UMM (Unified Memory Mode), SHMEM(Shared Memory)

## ② 文档之间有链接

本页唯一靠 `②` 的格子是「memory type 转换」的 GUI 格：

> If you want to move the vectors of a pattern to another memory type, see Moving vectors to another memory type.

（`02.08.04.16.01.14` 链到 `02.08.04.16.01.14.01`）

这条链接只证明「Pattern Explorer 的说明让你去看转换工具页」，**不证明** Pattern Explorer 的 `Memory` 列
与 `conv_vector` 是同一个操作：前者改 label / pattern 的 memory 属性，后者转换 vector 文件。

本页没有把同一篇文档的跨章重复投放算作 `②` 证据；上面的链接是 Pattern Explorer 页对转换工具页的指引。

其余文档链接只作 `①` 的旁证，不单独填格：`SQLB` 页链到 `SQPG`；Sequencer instructions 页链到 `SQPG`；
`DataManager` 页说明它是 Test Program Explorer 的程序接口。这些链接都只是「该去看那一篇」，不是等价声明。

## ③ 只有单侧材料的格子

- **第 1 行 L1 / L2 / L3**：`New > Pattern` 页只写 GUI 与文件，未写它调用哪条 firmware command。
  `APTS` / `SQLB` 能定义 label，但文档没有把 wizard 与这两条命令连起来——是「文档没写」，不是「没找到命令」。
- **第 2 行 文件 / L2 / L3**：base wavetable 存在 label 定义里，但本次没找到一句说明它在 pattern 文件中的表示；
  本次没找到 C++ 侧 base wavetable API；本次也没找到 L3 入口。
- **第 3 行 文件 / L2 / L3**：`TSTL` 是编辑会话状态，不是文件；本次没找到 C++ 侧对应；本次也没找到 L3 入口。
- **第 4 行 文件 / L2 / L3**：instruction 存在 pattern 文件里，但文档没有逐句说明其文件表示；
  L2 没有专用 API（`FW_TASK` 是执行 firmware command 的通道，不是 `SQPG` 的参数 API）；本次也没找到 L3 入口。
- **第 5 行 L1 / L2 / L3**：GUI 文档定义 Burst / PortBurst / MPBurst；L1 的 `BRST` / `MPBU`
  类型与 `CALL` / `BEND` 结构见 `02.06.07.02.27`、`02.06.07.01.08.05.03.01`，
  但本次没找到一句把 GUI 的三种 burst 对象与 `SQLB` 类型直接对应的话，故 L1 写 `?`，不把 `BRST` / `MPBU` 猜进去。
- **第 6 行 文件 / L2 / L3**：sync group 可定义在 timing specification 或 vector setup；
  vector setup 侧的文件表示文档未写；本次没找到 L2 / L3 入口。
- **第 7 行 L2 / L3**：本次没找到 C++ 侧 mask API；本次没找到 HVM 的 pattern 专属成员。
- **第 8 行 L1 / L2**：pattern master file 是文件 / 工具层对象，文档未给 firmware command；
  本次没找到 L2 对应 API，`DataManager` 属 L3 / TPI。
- **第 9 行 L1 / L2**：导入 / 导出走 ASCII / STIL 转换工具，文档未给 firmware command 或 C++ API。
- **第 10 行 文件 / L1**：test suite 的 start label 属 test suite setup；本次没找到一句把它与 `SQSL` 绑定，
  故 L1 写 `?`。`SQSL` 本身是固件层 start label 命令（`02.06.07.02.29`），但本页不据此把它填进这一格。
- **第 11 行 L1 / L2**：`conv_vector` 是文件转换工具，文档未给 firmware command 或 C++ API。
  `SQLA` 的 `PARA_MEM` 能设 label 的 memory type（`02.06.07.02.26`），但那是 label 属性，不是文件转换，
  不据此填 L1。

**本阶段 L2 的共性空白**：本次没有找到专门定义 label、写 vector area 或建 pattern master file 的 C++ API；
`FW_TASK`（`02.07.04.01.77`）只是执行 L1 的通道，按 [[pattern]] 的边界处理，不当成专用 API。

## 相关

- 单层细节：[[pattern]]
- 格式样板：[[mapping-project]]
