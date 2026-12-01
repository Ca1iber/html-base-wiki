# 约束候选 436–580

| 规则（主语 + 条件） | 形态 | 主语 | 条件 | 与现有 14 条 | 出处 rel |
|---|---|---|---|---|---|
| Phase 2 安装验证须在 V93000 Direct Probe Bridge Beam 安装完成、APCC tray 按 Direct Probe 要求调整完成后进行 | D1 | Phase 2 安装验证 | Bridge Beam 已安装、APCC tray 已调整完成 | 新增 | `02_System_reference/02.03_DUT_board_design_reference/02.03.11.01.07.03.04_Installation_verification_-_Phase_2.htm` |
| 修改 pin configuration 后，除 pin 配置外的 setup 数据即失效；不得紧接着修改动作保存其它 setup（会以无效/空数据覆盖有效文件） | D2 | 非 pin 配置的 setup 数据 | pin configuration 刚被修改 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.06_Saving_a_modified_pin_configuration.htm` |
| Fixture delay 测量只能测已定义的通道，且通道不得终止于 ignored site | D2 | Fixture delay 测量通道 | 通道已定义且不属于 ignored site | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.10.02_Measuring_fixture_delays.htm` |
| 源码生成的 clock/data toggle pattern 必须与 wavetable 一致 | D3 | 源码生成的 toggle pattern | 须匹配 wavetable | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.06.06.02.04_Setting_up_vector_labels.htm`；`02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.05.04.06.01.04.03_Setting_up_vector_labels.htm` |
| DPS 因 overvoltage / power-on / programming / overtemperature 错误进入通道断开或 High-Z 状态后，须先 disconnect 再 connect DUT/DPS 才能继续；unregulated 状态会中止正在执行的 testflow | D2 | DUT/DPS 连接恢复 | DPS 处于上述错误态或 unregulated | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.03_DpsStatus.htm` |
| testName 用作 limit 时，须取 test table 的 Test name 列或 Flow Data Editor 的 Tests 页中已存在的测试名 | D3 | testName 参数 | 须与 test table / testflow limits 中已定义名一致 | 已有:testname-requires-matching-limits | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.03_DpsStatus.htm`；`02_System_reference/02.07_Test_Method_Reference/02.07.05.02.04_DVM.htm`；`02_System_reference/02.07_Test_Method_Reference/02.07.05.02.11_StandbyCurrent.htm` |
| ProductionIddq 测量不适用于 master/slave DPS 配置 | D2 | ProductionIddq 测量 | DPS 非 master/slave 配置 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.10_ProductionIddq.htm` |
| StandbyCurrent 的 pin list 只能包含同极性 DPS 引脚（不同极性报错并中止执行） | D3 | StandbyCurrent 的 DPS pin list | 引脚极性相同 | 新增 | `02_System_reference/02.07_Test_Method_Reference/02.07.05.02.11_StandbyCurrent.htm` |
| 每个 SourceSync data out 与 read clock 引脚各需一个 t_sweep spec 值 | D4 | t_sweep spec 值 | 按 SourceSync data out / read clock pin 逐个分配 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.06.06.03.02_Setting_up_the_timing_equation.htm`；`02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.05.04.06.03.02_Setting_up_the_timing_equation.htm` |
| 新建 device 前须先保存 setup 数据并停止/结束活动测试 | D1 | 新建 device | 活动测试已停止、setup 已保存 | 新增 | `01_Getting_started/01.01_SmarTest_Work_Center/01.01.10.03.01_Creating_a_new_device.htm`；`01_Getting_started/01.07_Testing_a_Basic_Digital_Device/01.07.01.01_Creating_a_new_device.htm`；`02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.15.01_Creating_a_new_device.htm` |
| full-swing fast 模式使用双向接收端接时，须存在匹配的 fast pin 对：低编号通道配置为 fast o、高编号通道配置为 fast i；且 device 已勾选 fast bidirectional capability | D3 | fast 双向 pin 对 | 低编号通道为 fast o、高编号为 fast i，且 capability flag 已勾选 | 新增 | `02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.14.04.08.04_Using_the_bidir_receiver_termination_for_full_swing_in_fast_mode.htm` |
| 共享驱动 fixture delay 测量开始前，须在所有共享组的所有对应 site 上放置 DUT 或短路（各组并行测量） | D1 | 共享组 fixture delay 测量 | 所有共享组对应 site 已放置 DUT/短路 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.06.07.07.05.01_Measuring_fixture_delay.htm` |
| 每个 output 与每个 input 引脚各需一个 t_sweep spec 值 | D4 | t_sweep spec 值 | 按每个 output/input pin 逐个分配 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.06.06.04.01_Setting_up_timing_equation_for_the_DataTrainingFlex_test_method.htm`；`02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.05.04.06.04.01_Setting_up_timing_equation_for_the_DataTrainingFlex_test_method.htm` |
| 使用 transparent x-modes 时不得使用 indirect waveform mapping（且 MTL 配置文件须正确设置） | D2 | transparent x-modes | indirect waveform mapping 未使用 | 新增 | `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.04.02.01_Using_transparent_x-modes.htm` |
| GetOnlineSmartestSessionID 仅在 online SmarTest session 运行时可用 | D2 | GetOnlineSmartestSessionID | online session 运行中 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.01.04_GetOnlineSmartestSessionID.htm` |
| DownloadTestprogram 仅在已为 SmarTest 设置 device 时可用 | D2 | DownloadTestprogram | device 已设置 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm` |
| 未指定 TESTPROGRAM_NAME 调用 DownloadTestprogram 前，须先调用 LoadTestprogramSync 或已加载 test program | D1 | DownloadTestprogram（无程序名） | LoadTestprogramSync 已先行调用或程序已加载 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm` |
| ExecTestflow 仅在 testflow 已下载且 test program/testflow 未在执行时可用 | D2 | ExecTestflow | testflow 已下载且无执行中任务 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.22_ExecTestflow.htm` |
| AbortTestflow 仅在 testflow 正在执行时可用 | D2 | AbortTestflow | testflow 正在执行 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.02_AbortTestFLow.htm` |
| ExecTestprogram 仅在 test program 已下载且 program/testflow 未在执行时可用（执行 test program 会自动执行 testflow） | D2 | ExecTestprogram | test program 已下载且无执行中任务 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.23_ExecTestprogram.htm` |
| AbortTestprogram / PauseTestprogram 仅在 test program 正在执行时可用 | D2 | AbortTestprogram、PauseTestprogram | test program 正在执行 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.03_AbortTestprogram.htm`；`02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.51_PauseTestprogram.htm` |
| ResumeTestprogram 仅在 test program 处于 paused 状态时可用 | D2 | ResumeTestprogram | test program 已暂停 | 新增 | `02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.53_ResumeTestprogram.htm` |

## 计数
- 总记录：145
- 真约束（去重后）：22
- 新增：21
- 不是约束：格式 2 / 单对象 2 / 能力 22 / 任务前置 90 / 无材料 2（合计 118）

存疑 ids：463（只说 cal data 与 SmarTest 版本不匹配的警告可忽略，未给出正向规则）；533（可选参数需要 line model 加密数据库，按资源前置排除，若按 D2 可另议）；495–498（probe card 平面度测量步骤链，按任务前置排除，part B 已从其他文档收录同类规则）。

跨批重复：DpsStatus 过压恢复规则与 part B 已收的 `02.07.05.03.03_DpsStatus` 同规则实质相同（本批为 `02.07.05.02.03` 版本），建页时宜合并。
