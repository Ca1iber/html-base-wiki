# 约束候选（HTML 语料）

- 原始候选行：114
- 去重后规则：**114**（新增 107 / 已有 7）
- 来源：`constraint-part-a..e.md`（723 个 constraint 组段落，714 篇文档）

| 规则（主语 + 条件） | 形态 | 与现有 14 条 | 出处 rel |
|---|---|---|---|
| DFTD 定义的 test event data 会在执行 *RST 时被删除，不能跨 *RST 保留 | D2 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.68_DFTD__DFTD___DeFine_Test_Data.htm` |
| SET_MULTIBIN 所用 multibin 的图标必须位于 test suite 的 fail 分支（所用 bin 为 normal 或 floating） | D4 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.04.01.212_SET_MULTIBIN.htm` |
| 透明 x-mode 与 device access 文件中的 :devCyc: / :stateParam: 关键字不兼容，使用前者时文件不得出现这两个关键字 | D2 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.04.02.03_Setting_up_an_x-mode.htm` |
| ExecDCUpdateCal 要求目标 SmarTest 会话是运行中的在线会话 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.04.01_ExecDCUpdateCal.htm` |
| GetCalStatus 要求目标 SmarTest 会话正在运行 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.04.02_GetCalStatus.htm` |
| AbortBLC / PauseBLC 要求 BLC 正在执行（处于 execution 状态） | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.01_AbortBLC.htm`；`02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02 |
| ResumeBLC 要求 BLC 处于暂停（paused）状态 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.52_ResumeBLC.htm` |
| 供 MTL 使用的 pin configuration 文件必须包含 MTL 所需的全部 pin 与 pin group | D4 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.04.10_Creating_a_pin_mapping_file.htm` |
| redundancy analysis 的 map converter 必须实现与其类型对应的函数：RA_LAYOUT_BASED 需 get_ra_layout / phys_to_layout，TOPO_ADDR_BASED 需 get_map_size / phys_to_map | D3 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.07.03.01_Setting_up_and_performing_a_redundancy_analysis.htm` |
| 用 MTP 2.x 编译的 shared library 不能用于 MTP 3.x（SOC 103.x）及更高版本，须重新编译 | D3 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.07.03.02.03.01_Compiling_the_DUT_representation_file.htm` |
| 不得在 sequencer 状态由 OFF 切到 BREAK 之后调用 connect test method（否则会热切换 AC relays） | D1 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.04.01_Connect.htm` |
| Disconnect 时电源下电顺序必须是 level setup 中电源顺序的逆序；无 level setup 时使用默认顺序 | D1 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.04.02_Disconnect.htm` |
| StartSequencer 指定的非 DEFAULT sequencer label 必须已在 Pattern tool 中定义 | D1 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.04.08_StartSequencer.htm` |
| LoadTestprogramSync / LoadTestflowSync / GetFlexLMLicenseState 要求会话中已加载 device | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.31_LoadTestprogramSync.htm`；`02_System_reference/02.09_Test_Program_Management/02.09.01. |
| LoadTestprogramSync / LoadTestflowSync 指定的替代 test program / testflow 元素文件必须位于当前 device 目录 | D4 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.31_LoadTestprogramSync.htm`；`02_System_reference/02.09_Test_Program_Management/02.09.01. |
| BFM Viewer 中分析 bit fail maps、标记或取消标记 cell、指定分析区域之前，bit fail maps 必须已加载 | D2 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04_Analyzing_bit_fail_maps.htm`；`02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04 |
| 激活或停用、保存 filter rules 之前，filter rules 必须已按需设置 | D2 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04.05.03_Activating_and_deactivating_filter_rules.htm`；`02_System_reference/02.12_Memory_Test_ |
| 编辑 filter rule 的条件之前，该 rule 必须已创建 | D1 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.04.05.02_Creating_and_editing_filter_rule_conditions.htm` |
| bit fail maps 自动加载模式激活时，不能手动加载 bit fail maps | D2 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.03.01_Loading_bit_fail_maps_automatically.htm` |
| 复用 DSRC label 作为 digital source 的 source memory 之前，该 DSRC label 必须已创建 | D1 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.02.06.16_Creating_a_Digital_Source_setup.htm` |
| 在 testflow 中定义 test suite 之前，primaries setup 与 test methods 必须已完成，test method project 必须已构建 | D1 | 新增 | `03_Use_cases_and_application_papers/03.05_How_to_set_up_a_dynamic_DC_test/03.05.01.10_Setting_up_the_testflow_for_a_dynamic_DC_test.htm` |
| dynamic DC 测试的测量结果仅在 pins 未被断开时有效（断开会使测量结果失效） | D2 | 新增 | `03_Use_cases_and_application_papers/03.05_How_to_set_up_a_dynamic_DC_test/03.05.01.12_Showing_the_resulting_dynamic_DC_signal_waveform.htm` |
| 在双 site 上执行单个 test suite 时，testflow 的 run configuration 必须相应设置为双 site | D3 | 新增 | `03_Use_cases_and_application_papers/03.05_How_to_set_up_a_dynamic_DC_test/03.05.01.11_Executing_the_dynamic_DC_test_and_displaying_the_result.htm` |
| DC Scale 卡上每个事件占用 32 个 vector，激活该事件的 test point 必须挂在保留区的最后一个 vector 上 | D4 | 新增 | `03_Use_cases_and_application_papers/03.05_How_to_set_up_a_dynamic_DC_test/03.05.01.06_Defining_events_and_test_points_for_a_dynamic_DC_test.htm` |
| 禁用 pin configuration 的 license lock 之前，该 pin configuration 文件必须已带 license lock 标记 | D2 | 新增 | `02_System_reference/02.04_Model_File_and_Licensing/02.04.05.08.02_Disabling_a_pin_configuration_license_lock.htm` |
| OutputDC 测量必须在 functional test 通过之后执行 | D1 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.09_OutputDC.htm` |
| OutputDC 测量要求指定 pins 的 low 与 high expected data 状态都存在于指定 vector 范围内 | D2 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.09_OutputDC.htm` |
| 带 termination 的 OutputDC 测量（AC relay 闭合）要求 primary level set 不使用 programmable load | D2 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.09_OutputDC.htm` |
| OutputDC 测量要求通过正确的 break vector 使 DUT 输出保持稳定直到电压测量结束 | D2 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.09_OutputDC.htm` |
| Digital Capture 使用的 pattern 类型必须是 Main | D2 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.01.02.07.02.05.01_Creating_a_Digital_Capture_setup.htm`；`02_System_reference/02.08_Setup_and_Result_Tool |
| 切换到 target device 之前，必须通过 HMVAPI event handler 与 SMARTEST_READY 事件同步 | D1 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.16.01.03_How_to_change_to_the_target_device.htm` |
| ERCE 请求 result data 时，DC Scale pins 的 test point pattern 必须已执行 | D2 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.111_ERCE__-__Expected_and_Received_Cycle_data_of_Events.htm` |
| GETN 要求 DC Scale pins 的 test point pattern 已执行，且该 pattern 是当前 start label | D2 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.133_GETN__-__GEt_Testdata_Name.htm` |
| TMLimits test table 必须以 CSV 文件存放在 device 目录的 testtable 子目录中 | D4 | 新增 | `02_System_reference/02.10_Data_Logging/02.10.01.08.02.05_Using_TMLimits_test_tables.htm` |
| spec value set 必须先用 DSVS 定义，才能被 BSVR 赋值或被 BSVE 读取 | D1 | 已有:referenced-set-requires-prior-definition | `02_System_reference/02.06_Command_Reference/02.06.02.02.92_DSVS__DSVS__-__Define_Spec_Value_Set.htm`；`02_System_reference/02.06_Command_Reference/02.06.02.02.1 |
| BSVE 必须在 BSVR 完成赋值之后发出（用于重算方程系统） | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.92_DSVS__DSVS__-__Define_Spec_Value_Set.htm`；`02_System_reference/02.06_Command_Reference/02.06.02.02.1 |
| 创建 TMLimits master file 时，其引用的至少一个 individual TMLimits CSV 必须已存在 | D1 | 新增 | `02_System_reference/02.10_Data_Logging/02.10.01.08.02.03_Creating_a_TMLimits_master_file.htm` |
| JSWF 抖动波形须先由 JSCF 定义；若为预定义波形，还须已定义 amplitude 与 period | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.151_JSWF__-__Jitter_Set_WaveForm.htm`；`02_System_reference/02.06_Command_Reference/02.06.16.02.06_JSWF_ |
| Pattern 导出仅在 pattern 已加载且为 MAIN 类型、pin configuration 已加载、含 base wavetable 的 timing file 已加载时才有效 | D2 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.12_Exporting_patterns.htm` |
| 同一 vector row 内，所有 pin 的 DC/DC power unit 波形须关联到同一个 selector（可为空 selector），STATEMAP 才一致 | D3 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.12_Exporting_patterns.htm` |
| DPS 处于 overvoltage（或 power-on / programming / overtemperature 错误）状态后，须先断开再连接 DUT/DPS 才能继续 | D2 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.03_DpsStatus.htm` |
| testName 用作 limit 时，须存在于 test table 的 Test name 列或 Flow Data Editor 的 Tests 页 | D3 | 已有:testname-requires-matching-limits | `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.03_DpsStatus.htm` |
| OutputDC 测量须在 functional test 通过之后执行 | D1 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.07_OutputDC.htm` |
| 带 termination 测量（AC relay 闭合）时，primary level set 不得使用 programmable load | D2 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.03.07_OutputDC.htm` |
| probe card assembly 的 datum A 平面度测量/调整须在 PCB 装到 stiffener frame 之后进行 | D1 | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.04_Measuring_and_adjusting_the_planarity_of_a_probe_card_assembly.htm` |
| floating probe backer assembly 的平面度调整须在 probe card assembly 平面度已调整之后 | D1 | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.03.02.02.02.01_Adjusting_the_planarity_of_the_floating_probe_backer_assembly.htm` |
| prober head 调整须在 test head 调整之前完成 | D1 | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.05.02_Test_head_adjustment.htm` |
| prober 平面度验证须在 test head 调整完成、head 已 docked 之后 | D1 | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.05.03_Prober_planarity_verification.htm` |
| 协议使用的 pin 不得属于更大的 pin 组（须以独立 port 使用） | D4 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.10.02_Setting_up_the_protocol_definition.htm`；`03_Use_cases_and_application_papers/03.11_How_to_do |
| TORN 执行前，timing/level search 须已用 TOCF 配置 | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.263_TORN__-__Timing_level_Offset_search_RuN.htm`；`02_System_reference/02.06_Command_Reference/02.06.09. |
| 多 site 执行搜索时，参与搜索的 site 须处于 active 状态（由 PACT 控制） | D2 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.263_TORN__-__Timing_level_Offset_search_RuN.htm`；`02_System_reference/02.06_Command_Reference/02.06.09. |
| 修改 protocol 后，若 test method 使用其 wrapper，须重新生成 wrapper | D3 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.10.11_Generating_protocol_wrappers.htm` |
| 指定 csv TMLimits 时，test method 中的 test number 须由该 csv 生成，不得硬编码 | D3 | 新增 | `03_Use_cases_and_application_papers/03.12_SmarTest_Program_Migration_Framework/03.12.09.01_Test_number_conversion_procedure.htm` |
| 控制 protocol transaction 起始的同步 pattern 不得占用该 protocol 的 port | D4 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.02.06.19_Adding_synchronization_markers.htm`；`03_Use_cases_and_application_papers/03.11_How_to_do_ |
| 分配给同一 multiport burst 的两个及以上 port 不得共享同一 pin | D3 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.04_Creating_a_multiport_burst.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.1 |
| 创建/分配 port burst 前，须已存在一个或多个 multiport burst 供其归属 | D1 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.05_Creating_and_assigning_a_port_burst.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/0 |
| 删除 pattern file 前，须先删除对它的所有引用（如 pattern master file 中的引用） | D1 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.16.01.08_Deleting_pattern_files.htm` |
| DFPC 设置 pin comment 前，pin 须已由 DFPN 定义 | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.62_DFPC__DFPC__-__DeFine_Pin_Comment.htm`；`02_System_reference/02.06_Command_Reference/02.06.03.02.07_D |
| Shmoo Tool 要显示 FBC 结果，testflow 标志 `debug_mode` 必须设为 2 | D2 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.03.04.08_Viewing_different_fail_bit_counts_on_a_shmoo_plot.htm` |
| test method 中使用 sync marker 时，control pattern 必须与 protocol 运行在同一 sync group | D3 | 新增 | `03_Use_cases_and_application_papers/03.11_How_to_do_transaction_based_protocol_testing/03.11.01.05.04.03_Example__Using_sync_markers_within_test_methods.htm` |
| protocol 所用引脚必须定义在专用 port；每个 port 只能分配一个 protocol（同一 protocol 可用于多个 port） | D4 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.01_Defining_a_new_Protocol__MDIO.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.0 |
| Protocol Aware 要求 wavetable 中使用 STATEMAP（状态映射） | D2 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.01_Defining_a_new_Protocol__MDIO.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.0 |
| test method 库必须位于 device 目录下的 `testmethod/sh_lib-EL7-64bit` 子目录 | D4 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.02.03.03_How_to_call_the_functions_in_one_test_method_library_from_another_test_m.htm` |
| 用 CTF 对原生 test suite 重测时，其 test method 必须由 concurrent test method template 创建 | D2 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.02.12.01.03_Doing_retest_with_the_concurrent_test_framework.htm` |
| 使用 CCT Multi-port Sequencer Synchronizer API 要求 digital pattern 与 timing set 均为 multi-port，且运行于 Concurrent Test Framework 环境 | D2 | 新增 | `03_Use_cases_and_application_papers/03.03_How_to_use_Multiport_for_specific_Applications/03.03.05.09_CCT_Multiport_Sequencer_Synchronizer_API.htm` |
| 若 test method 使用 protocol wrapper，则每次修改 protocol 后必须重新生成 wrapper | D1 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.10.11.01_Generating_protocol_wrappers_using_the_2nd_level_protocol_wrapper_tool.htm` |
| STRIP_STARTED / STRIP_COMPLETED 事件仅在 Application Model 含 custom strip level，或调用 `ph_strip_start` / `ph_strip_done`（或等价函数）时才会生成 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.57_STRIP_STARTED.htm`；`02_System_reference/02.09_Test_Program_Management/02.09.01.10.03. |
| 属于同一 mach/match loop 的 device pins 必须位于同一 test processor | D4 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.07.01.08.04.03.03.01_How_to_use_Fast_Sync.htm` |
| LBUD 附加的 user data 需在 WSDM 命令之后才写入 pattern 文件（即先 LBUD、后 WSDM 落盘） | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.154_LBUD__LBUD__-__LaBel_User_Data.htm` |
| specification set 必须关联 equation set；timing 的 specification set 还须关联 wavetable | D4 | 新增 | `01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.03.03_Creating_new_specification_sets.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/0 |
| 定义 additional test sites 之前，必须先完成 site 1 的 pin configuration | D1 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.07.04_Defining_additional_test_sites.htm` |
| Phase 2 安装验证须在 V93000 Direct Probe Bridge Beam 安装完成、APCC tray 按 Direct Probe 要求调整完成后进行 | D1 | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.07.03.04_Installation_verification_-_Phase_2.htm` |
| 修改 pin configuration 后，除 pin 配置外的 setup 数据即失效；不得紧接着修改动作保存其它 setup（会以无效/空数据覆盖有效文件） | D2 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.06_Saving_a_modified_pin_configuration.htm` |
| Fixture delay 测量只能测已定义的通道，且通道不得终止于 ignored site | D2 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.10.02_Measuring_fixture_delays.htm` |
| 源码生成的 clock/data toggle pattern 必须与 wavetable 一致 | D3 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.06.06.02.04_Setting_up_vector_labels.htm`；`02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.1 |
| DPS 因 overvoltage / power-on / programming / overtemperature 错误进入通道断开或 High-Z 状态后，须先 disconnect 再 connect DUT/DPS 才能继续；unregulated 状态会中止正在执行的 testflow | D2 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.03_DpsStatus.htm` |
| testName 用作 limit 时，须取 test table 的 Test name 列或 Flow Data Editor 的 Tests 页中已存在的测试名 | D3 | 已有:testname-requires-matching-limits | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.03_DpsStatus.htm`；`02_System_reference/02.07_Test_Method_Reference/02.07.05.02.04_DVM.htm`；`02_Syst |
| ProductionIddq 测量不适用于 master/slave DPS 配置 | D2 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.10_ProductionIddq.htm` |
| StandbyCurrent 的 pin list 只能包含同极性 DPS 引脚（不同极性报错并中止执行） | D3 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.11_StandbyCurrent.htm` |
| 每个 SourceSync data out 与 read clock 引脚各需一个 t_sweep spec 值 | D4 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.06.06.03.02_Setting_up_the_timing_equation.htm`；`02_System_reference/02.12_Memory_Test_Plus_7.10. |
| 新建 device 前须先保存 setup 数据并停止/结束活动测试 | D1 | 新增 | `01_Getting_started/01.01_SmarTest_Work_Center/01.01.10.03.01_Creating_a_new_device.htm`；`01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.01_Cr |
| full-swing fast 模式使用双向接收端接时，须存在匹配的 fast pin 对：低编号通道配置为 fast o、高编号通道配置为 fast i；且 device 已勾选 fast bidirectional capability | D3 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.08.04_Using_the_bidir_receiver_termination_for_full_swing_in_fast_mode.htm` |
| 共享驱动 fixture delay 测量开始前，须在所有共享组的所有对应 site 上放置 DUT 或短路（各组并行测量） | D1 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.06.07.07.05.01_Measuring_fixture_delay.htm` |
| 每个 output 与每个 input 引脚各需一个 t_sweep spec 值 | D4 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.06.06.04.01_Setting_up_timing_equation_for_the_DataTrainingFlex_test_method.htm`；`02_System_refer |
| 使用 transparent x-modes 时不得使用 indirect waveform mapping（且 MTL 配置文件须正确设置） | D2 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.04.02.01_Using_transparent_x-modes.htm` |
| GetOnlineSmartestSessionID 仅在 online SmarTest session 运行时可用 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.01.04_GetOnlineSmartestSessionID.htm` |
| DownloadTestprogram 仅在已为 SmarTest 设置 device 时可用 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm` |
| 未指定 TESTPROGRAM_NAME 调用 DownloadTestprogram 前，须先调用 LoadTestprogramSync 或已加载 test program | D1 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm` |
| ExecTestflow 仅在 testflow 已下载且 test program/testflow 未在执行时可用 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.22_ExecTestflow.htm` |
| AbortTestflow 仅在 testflow 正在执行时可用 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.02_AbortTestFLow.htm` |
| ExecTestprogram 仅在 test program 已下载且 program/testflow 未在执行时可用（执行 test program 会自动执行 testflow） | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.23_ExecTestprogram.htm` |
| AbortTestprogram / PauseTestprogram 仅在 test program 正在执行时可用 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.03_AbortTestprogram.htm`；`02_System_reference/02.09_Test_Program_Management/02.09.01.10. |
| ResumeTestprogram 仅在 test program 处于 paused 状态时可用 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.53_ResumeTestprogram.htm` |
| HVM 的 LOT/CASSETTE/WAFER/DIE/PACKAGE 开始/完成事件，只有 application model 含对应自定义 level 且使用标准 prober/handler driver 函数调用（ph_lot_done、ph_cassette_start、ph_wafer_start、ph_die_start、ph_device_start 等）时才会产生；否则事件可能不生成 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.34_LOT_COMPLETED.htm`；`02_System_reference/02.09_Test_Program_Management/02.09.01.10.03. |
| GetLoadboardInfo 要求 load board 硬件 EEPROM 中含 load board ID 信息，或已设置合格的 application model 变量 | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.03.02_GetLoadboardInfo.htm` |
| DownloadTestflow 要求该 SmarTest session 已设置 device | D2 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.19_DownloadTestflow.htm` |
| TSST/VALR/ERRE 要求先执行 test point pattern（DC scale pins）或 DC pattern（digital pins） | D2 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.280_TSST__-__TeSt_STatus.htm`；`02_System_reference/02.06_Command_Reference/02.06.02.02.115_ERRE__-__Exp |
| APDV 要求目标 sequencer construct 的指令为 GENV、RPTV 或 MRPT | D2 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm`；`02_System_reference/02.06_Command_Reference/02.06.07.02.01_APDV_-__APpe |
| 序列器编辑命令（APDV/CNGV/CMVC/CPYV/DELI/DELV）只能先用 TSTL 选中待编辑 label 后发出 | D1 | 已有:label-edit-requires-tstl-selection | `02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm`；`02_System_reference/02.06_Command_Reference/02.06.07.02.01_APDV_-__APpe |
| APDV 之后必须用 VDCP 以合适的物理波形 DC/DC 电源单元覆写追加的向量 | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.02_APDV_-__APpenD_Vectors.htm`；`02_System_reference/02.06_Command_Reference/02.06.07.02.01_APDV_-__APpe |
| APTS 创建 label 后必须向 sequencer program 插入向量生成指令（TSTL 激活 label 后如 INGV） | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.04_APTS_-__APpend_TeSt.htm`；`02_System_reference/02.06_Command_Reference/02.06.07.02.02_APTS_-__APpend_ |
| BCMT 只能在 LOAD 或 APP 操作模式下发出，不能在默认 EDIT 模式；操作模式由 SAOF 设置 | D2 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.08_BCMT__BCMT__-__Binary_CoMmenT.htm`；`02_System_reference/02.06_Command_Reference/02.06.07.02.03_BCMT_ |
| CDCP 使用前必须先用 SQSL 激活所关心的 test，否则系统不返回内容 | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.15_CDCP__-__Cycle_Device_Cycle_Parameter.htm`；`02_System_reference/02.06_Command_Reference/02.06.06.02. |
| 运行 test / 重建 device cycle 前必须先用 SPRM 定义 primary sets，否则无法重建 device cycle | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.15_CDCP__-__Cycle_Device_Cycle_Parameter.htm`；`02_System_reference/02.06_Command_Reference/02.06.06.02. |
| CTST 要求 continuity test 已用 DFCT 定义；定义 DFCT 参数后再用 CTST 执行 | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.34_CTST__-__Continuity_TeST.htm`；`02_System_reference/02.06_Command_Reference/02.06.02.02.58_DFCT_-__De |
| DCRE 要求 DC set 已用 DCCH 或 DCVH 定义，并已经 DCEX 执行 | D1 | 已有:referenced-set-requires-prior-definition | `02_System_reference/02.06_Command_Reference/02.06.02.02.45_DCRE__-__DC_set_REsult.htm` |
| DCST 要求 DC set 已用 DCCH 和 DCVH 定义 | D2 | 已有:referenced-set-requires-prior-definition | `02_System_reference/02.06_Command_Reference/02.06.02.02.50_DCST__-__DC_SeT.htm` |
| EXSR 要求 search set 已用 DPSR 定义 | D2 | 已有:referenced-set-requires-prior-definition | `02_System_reference/02.06_Command_Reference/02.06.02.02.121_EXSR_-__EXecute_SeaRch.htm`；`02_System_reference/02.06_Command_Reference/02.06.09.02.07_EXSR_-__EXe |
| EXSR 执行后必须用 RSSR? 查询取回搜索结果 | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.121_EXSR_-__EXecute_SeaRch.htm`；`02_System_reference/02.06_Command_Reference/02.06.09.02.07_EXSR_-__EXe |
| WAVE 要求要建立物理波形的逻辑波形已用 WFDS 或 WFDF 定义 | D2 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.333_WAVE__WAVE__-__WAVEform.htm`；`02_System_reference/02.06_Command_Reference/02.06.06.02.40_WAVE__WAVE |
| WFDS 定义逻辑波形后，必须用 WAVE 指定基于它的物理波形（即使逻辑波形无数据参数） | D1 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.335_WFDS__WFDS__-__WaveForm_Definition_String.htm`；`02_System_reference/02.06_Command_Reference/02.06.0 |
| 转换后的项目目标目录必须在所有 device 目录和 Eclipse 项目目录之外 | D4 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.02.04.01_How_to_convert_a_classic_test_method_project_to_universal_test_method_pr.htm`；`03_Use_cases_and_ |
| 每个 pin 的可用测试点总数必须在 `.technology` 文件（testpoints 关键字）或 Device settings 编辑器中定义（默认 0） | D4 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.268_TPSE__TPSE__-__Test_Point_SEquence.htm` |
| TPSE 的 testdata_name 必须已由 DFTD 定义，覆盖 pinlist 参数中所有具测试点能力的 pin | D3 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.268_TPSE__TPSE__-__Test_Point_SEquence.htm` |
