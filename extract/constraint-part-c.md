# 约束候选 291–435

| 规则（主语 + 条件） | 形态 | 主语 | 条件 | 与现有 14 条 | 出处 rel |
|---|---|---|---|---|---|
| Shmoo Tool 要显示 FBC 结果，testflow 标志 `debug_mode` 必须设为 2 | D2 | FBC 结果在 Shmoo Tool 中显示 | testflow 标志 `debug_mode` = 2 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.25.03.04.08_Viewing_different_fail_bit_counts_on_a_shmoo_plot.htm` |
| test method 中使用 sync marker 时，control pattern 必须与 protocol 运行在同一 sync group | D3 | control pattern | 与 protocol 处于同一 sync group | 新增 | `03_Use_cases_and_application_papers/03.11_How_to_do_transaction_based_protocol_testing/03.11.01.05.04.03_Example__Using_sync_markers_within_test_methods.htm` |
| protocol 所用引脚必须定义在专用 port；每个 port 只能分配一个 protocol（同一 protocol 可用于多个 port） | D4 | protocol 引脚 / port | 引脚归入专用 port，一 port 一 protocol | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.01_Defining_a_new_Protocol__MDIO.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.02_Using_a_predefined_protocol.htm` |
| Protocol Aware 要求 wavetable 中使用 STATEMAP（状态映射） | D2 | Protocol Aware | wavetable 含 STATEMAP 状态映射 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.01_Defining_a_new_Protocol__MDIO.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.11.02_Using_a_predefined_protocol.htm` |
| test method 库必须位于 device 目录下的 `testmethod/sh_lib-EL7-64bit` 子目录 | D4 | test method library | 位于 device 目录的 `testmethod/sh_lib-EL7-64bit` | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.02.03.03_How_to_call_the_functions_in_one_test_method_library_from_another_test_m.htm` |
| 用 CTF 对原生 test suite 重测时，其 test method 必须由 concurrent test method template 创建 | D2 | native test suite 的 test method | 由 concurrent test method template 创建 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.02.12.01.03_Doing_retest_with_the_concurrent_test_framework.htm` |
| 使用 CCT Multi-port Sequencer Synchronizer API 要求 digital pattern 与 timing set 均为 multi-port，且运行于 Concurrent Test Framework 环境 | D2 | CCT Multi-port Sequencer Synchronizer API | CTF 环境 + 多 port 的 pattern 与 timing set | 新增 | `03_Use_cases_and_application_papers/03.03_How_to_use_Multiport_for_specific_Applications/03.03.05.09_CCT_Multiport_Sequencer_Synchronizer_API.htm` |
| 若 test method 使用 protocol wrapper，则每次修改 protocol 后必须重新生成 wrapper | D1 | protocol wrapper | 在 protocol 修改之后、被 test method 使用之前 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.22.10.11.01_Generating_protocol_wrappers_using_the_2nd_level_protocol_wrapper_tool.htm` |
| STRIP_STARTED / STRIP_COMPLETED 事件仅在 Application Model 含 custom strip level，或调用 `ph_strip_start` / `ph_strip_done`（或等价函数）时才会生成 | D2 | strip 事件（STRIP_STARTED / STRIP_COMPLETED） | Application Model 含 custom strip level 或调用 `ph_strip_*` | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.57_STRIP_STARTED.htm`；`02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.56_STRIP_COMPLETED.htm` |
| 属于同一 mach/match loop 的 device pins 必须位于同一 test processor | D4 | mach/match loop 中的 device pins | 同一 test processor | 新增 | `02_System_reference/02.06_Command_Reference/02.06.07.01.08.04.03.03.01_How_to_use_Fast_Sync.htm` |
| LBUD 附加的 user data 需在 WSDM 命令之后才写入 pattern 文件（即先 LBUD、后 WSDM 落盘） | D1 | LBUD 附加 user data 的写入 | WSDM 命令之后 | 新增 | `02_System_reference/02.06_Command_Reference/02.06.02.02.154_LBUD__LBUD__-__LaBel_User_Data.htm` |
| specification set 必须关联 equation set；timing 的 specification set 还须关联 wavetable | D4 | specification set | level: 至少一个 equation set；timing: equation set + wavetable | 新增 | `01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.03.03_Creating_new_specification_sets.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.04_Creating_new_specification_sets.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.30.02.01_Creating_new_specification_sets.htm` |
| 定义 additional test sites 之前，必须先完成 site 1 的 pin configuration | D1 | additional test sites 的 pin configuration | site 1 的 pin configuration 已完成 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.07.04_Defining_additional_test_sites.htm` |

存疑 ids（属硬件/工具层，可能另计为 D4/D2，未入表）：368（DMM 须接 utility pogo 卡笼/系统控制板前面板）、404（DPS TR+ / TRVB- 引脚须接到测试系统通道）、363（license 须用默认路径或设 `LM_LICENSE_FILE`，否则找不到 license）、388（装 DUT board 前须先装 Direct Probe Bridge Beam）。

## 计数
- 总记录：145
- 真约束（去重后）：13（来自 16 条原始记录）
- 新增：13
- 不是约束：格式 0 / 单对象 8 / 能力 1 / 任务前置 120
