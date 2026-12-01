# 约束候选 146–290

| 规则（主语 + 条件） | 形态 | 主语 | 条件 | 与现有 14 条 | 出处 rel |
|---|---|---|---|---|---|
| JSWF 抖动波形须先由 JSCF 定义；若为预定义波形，还须已定义 amplitude 与 period | D1 | JSWF（jitter waveform） | 须先用 JSCF 定义（预定义波形另需 amplitude/period 已定义） | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.151_JSWF__-__Jitter_Set_WaveForm.htm`；`02_System_reference/02.06_Command_Reference/02.06.16.02.06_JSWF__-__Jitter_Set_WaveForm.htm` |
| Pattern 导出仅在 pattern 已加载且为 MAIN 类型、pin configuration 已加载、含 base wavetable 的 timing file 已加载时才有效 | D2 | pattern 导出 | 已加载 MAIN 类型 pattern + pin configuration + 对应 timing file | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.12_Exporting_patterns.htm` |
| 同一 vector row 内，所有 pin 的 DC/DC power unit 波形须关联到同一个 selector（可为空 selector），STATEMAP 才一致 | D3 | STATEMAP 中各 pin 的 DC/DC power unit | 须使用同一 selector（空 selector 也可） | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.12_Exporting_patterns.htm` |
| DPS 处于 overvoltage（或 power-on / programming / overtemperature 错误）状态后，须先断开再连接 DUT/DPS 才能继续 | D2 | DUT/DPS 连接 | DPS 进入 overvoltage 等非正常态（通道被置 High-Z） | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.03_DpsStatus.htm` |
| testName 用作 limit 时，须存在于 test table 的 Test name 列或 Flow Data Editor 的 Tests 页 | D3 | testName | 须与 test table / testflow limits 中已定义的 test name 一致 | 已有:testname-requires-matching-limits | `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.03_DpsStatus.htm` |
| OutputDC 测量须在 functional test 通过之后执行 | D1 | OutputDC 测量 | functional test 已通过 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.07_OutputDC.htm` |
| 带 termination 测量（AC relay 闭合）时，primary level set 不得使用 programmable load | D2 | primary level set | 测量带 termination（AC relay closed） | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.07_OutputDC.htm` |
| probe card assembly 的 datum A 平面度测量/调整须在 PCB 装到 stiffener frame 之后进行 | D1 | probe card assembly 平面度调整 | PCB 已装到 stiffener frame（assembly 已产生静态形变） | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.04_Measuring_and_adjusting_the_planarity_of_a_probe_card_assembly.htm` |
| floating probe backer assembly 的平面度调整须在 probe card assembly 平面度已调整之后 | D1 | floating probe backer assembly 平面度调整 | probe card assembly 平面度已按前一流程调整完成 | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.02.02.02.01_Adjusting_the_planarity_of_the_floating_probe_backer_assembly.htm` |
| prober head 调整须在 test head 调整之前完成 | D1 | prober head 调整 | test head 调整开始之前 | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.05.02_Test_head_adjustment.htm` |
| prober 平面度验证须在 test head 调整完成、head 已 docked 之后 | D1 | prober planarity verification | test head adjustment 已完成且 head 已 docked | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.05.03_Prober_planarity_verification.htm` |
| 协议使用的 pin 不得属于更大的 pin 组（须以独立 port 使用） | D4 | protocol 所用 pin | 不得隶属更大的 pin group | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.10.02_Setting_up_the_protocol_definition.htm`；`03_Use_cases_and_application_papers/03.11_How_to_do_transaction_based_protocol_testing/03.11.01.04.01_Setting_up_the_protocol_definition.htm` |
| TORN 执行前，timing/level search 须已用 TOCF 配置 | D1 | TORN（timing/level offset search） | 已用 TOCF 配置 timing 或 level search | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.263_TORN__-__Timing_level_Offset_search_RuN.htm`；`02_System_reference/02.06_Command_Reference/02.06.09.02.20_TORN__-__Timing_level_Offset_search_RuN.htm` |
| 多 site 执行搜索时，参与搜索的 site 须处于 active 状态（由 PACT 控制） | D2 | 执行 search 的 site | site 由 PACT 置为 active | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.263_TORN__-__Timing_level_Offset_search_RuN.htm`；`02_System_reference/02.06_Command_Reference/02.06.09.02.20_TORN__-__Timing_level_Offset_search_RuN.htm` |
| 修改 protocol 后，若 test method 使用其 wrapper，须重新生成 wrapper | D3 | protocol wrapper | 须与修改后的 protocol 定义（transactions/pin roles/fields）一致 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.10.11_Generating_protocol_wrappers.htm` |
| 指定 csv TMLimits 时，test method 中的 test number 须由该 csv 生成，不得硬编码 | D3 | test method 中的 test number | 须与指定 csv TMLimits 文件一致 | 新增 | `03_Use_cases_and_application_papers/03.12_SmarTest_Program_Migration_Framework/03.12.09.01_Test_number_conversion_procedure.htm` |
| 控制 protocol transaction 起始的同步 pattern 不得占用该 protocol 的 port | D4 | 同步（synchronization marker）用 pattern | 不得使用 protocol 的 ports | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.02.06.19_Adding_synchronization_markers.htm`；`03_Use_cases_and_application_papers/03.11_How_to_do_transaction_based_protocol_testing/03.11.01.05.04.01_Adding_synchronization_markers.htm` |
| 分配给同一 multiport burst 的两个及以上 port 不得共享同一 pin | D3 | 同一 multiport burst 内的 port | 各 port 的 pin 集不得重叠 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.04_Creating_a_multiport_burst.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.03.01_Creating_a_multiport_burst.htm` |
| 创建/分配 port burst 前，须已存在一个或多个 multiport burst 供其归属 | D1 | port burst | 已存在可分配的 multiport burst | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.05_Creating_and_assigning_a_port_burst.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.03.02_Creating_and_assigning_a_port_burst.htm` |
| 删除 pattern file 前，须先删除对它的所有引用（如 pattern master file 中的引用） | D1 | pattern file 删除 | 所有引用已删除 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.08_Deleting_pattern_files.htm` |
| DFPC 设置 pin comment 前，pin 须已由 DFPN 定义 | D1 | DFPC（DeFine Pin Comment） | pin 已用 DFPN 定义 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.62_DFPC__DFPC__-__DeFine_Pin_Comment.htm`；`02_System_reference/02.06_Command_Reference/02.06.03.02.07_DFPC__DFPC__-__DeFine_Pin_Comment.htm` |

## 计数
- 总记录：145
- 真约束（去重后）：21
- 新增：20
- 不是约束：格式 1 / 单对象 14 / 能力 11 / 任务前置 88 / 无材料 6（合计 120）

存疑 ids：146、147（标题为 Dependency，正文实为 HVM 事件参数表且编码损坏，疑抓取错位）；235（Automatic Map Converter 的"前提"全为地址图结构要求，已按格式要求排除，若按转换器输入约束理解可另议）
