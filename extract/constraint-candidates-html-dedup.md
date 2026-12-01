# 约束候选（HTML 语料，语义去重后）

- 原始候选：114 条
- 语义合并后：**89** 条（新增 86 / 已有 3）
- 合并依据：同一「主语 + 条件」的不同措辞/不同源文档副本

| 规则（主语 + 条件） | 形态 | 与现有 14 条 | 合并的候选编号 |
|---|---|---|---|
| DFTD 定义的 test event data 会在执行 *RST 时被删除，不能跨 *RST 保留 | D2 | 新增 | 1 |
| SET_MULTIBIN 所用 multibin 的图标必须位于 test suite 的 fail 分支（所用 bin 为 normal 或 floating） | D4 | 新增 | 2 |
| transparent x-modes 与 device access 关键字及 indirect waveform mapping 不兼容 | D2 | 新增 | 3,85 |
| HVM 会话类 API 要求 online SmarTest session 正在运行 | D2 | 新增 | 4,5,86 |
| BLC 命令状态前提：Abort/Pause 须 BLC 正在执行，Resume 须 BLC 处于 paused | D2 | 新增 | 6,7 |
| 供 MTL 使用的 pin configuration 文件必须包含 MTL 所需的全部 pin 与 pin group | D4 | 新增 | 8 |
| redundancy analysis 的 map converter 必须实现与其类型对应的函数：RA_LAYOUT_BASED 需 get_ra_layout / phys_to_layout，TOPO_ADDR_BASED 需 get_map_size / phys_to_map | D3 | 新增 | 9 |
| 用 MTP 2.x 编译的 shared library 不能用于 MTP 3.x（SOC 103.x）及更高版本，须重新编译 | D3 | 新增 | 10 |
| 不得在 sequencer 状态由 OFF 切到 BREAK 之后调用 connect test method（否则会热切换 AC relays） | D1 | 新增 | 11 |
| Disconnect 时电源下电顺序必须是 level setup 中电源顺序的逆序；无 level setup 时使用默认顺序 | D1 | 新增 | 12 |
| StartSequencer 指定的非 DEFAULT sequencer label 必须已在 Pattern tool 中定义 | D1 | 新增 | 13 |
| HVM 下载/加载类 API 要求已设置/加载 device | D2 | 新增 | 14,87,96 |
| LoadTestprogramSync / LoadTestflowSync 指定的替代 test program / testflow 元素文件必须位于当前 device 目录 | D4 | 新增 | 15 |
| BFM Viewer 中分析 bit fail maps、标记或取消标记 cell、指定分析区域之前，bit fail maps 必须已加载 | D2 | 新增 | 16 |
| 激活或停用、保存 filter rules 之前，filter rules 必须已按需设置 | D2 | 新增 | 17 |
| 编辑 filter rule 的条件之前，该 rule 必须已创建 | D1 | 新增 | 18 |
| bit fail maps 自动加载模式激活时，不能手动加载 bit fail maps | D2 | 新增 | 19 |
| 复用 DSRC label 作为 digital source 的 source memory 之前，该 DSRC label 必须已创建 | D1 | 新增 | 20 |
| 在 testflow 中定义 test suite 之前，primaries setup 与 test methods 必须已完成，test method project 必须已构建 | D1 | 新增 | 21 |
| dynamic DC 测试的测量结果仅在 pins 未被断开时有效（断开会使测量结果失效） | D2 | 新增 | 22 |
| 在双 site 上执行单个 test suite 时，testflow 的 run configuration 必须相应设置为双 site | D3 | 新增 | 23 |
| DC Scale 卡上每个事件占用 32 个 vector，激活该事件的 test point 必须挂在保留区的最后一个 vector 上 | D4 | 新增 | 24 |
| 禁用 pin configuration 的 license lock 之前，该 pin configuration 文件必须已带 license lock 标记 | D2 | 新增 | 25 |
| OutputDC 测量须在 functional test 通过之后执行 | D1 | 新增 | 26,43 |
| OutputDC 测量要求指定 pins 的 low 与 high expected data 状态都存在于指定 vector 范围内 | D2 | 新增 | 27 |
| 带 termination 的 OutputDC 测量要求 primary level set 不使用 programmable load | D2 | 新增 | 28,44 |
| OutputDC 测量要求通过正确的 break vector 使 DUT 输出保持稳定直到电压测量结束 | D2 | 新增 | 29 |
| Digital Capture 使用的 pattern 类型必须是 Main | D2 | 新增 | 30 |
| 切换到 target device 之前，必须通过 HMVAPI event handler 与 SMARTEST_READY 事件同步 | D1 | 新增 | 31 |
| ERCE 请求 result data 时，DC Scale pins 的 test point pattern 必须已执行 | D2 | 新增 | 32 |
| GETN 要求 DC Scale pins 的 test point pattern 已执行，且该 pattern 是当前 start label | D2 | 新增 | 33 |
| TMLimits test table 必须以 CSV 文件存放在 device 目录的 testtable 子目录中 | D4 | 新增 | 34 |
| 被引用的 set 必须已定义（DSVS/DCCH/DCVH/DPSR 等） | D1/D2 | 已有:referenced-set-requires-prior-definition | 35,106,107,108 |
| BSVE 必须在 BSVR 完成赋值之后发出（用于重算方程系统） | D1 | 新增 | 36 |
| 创建 TMLimits master file 时，其引用的至少一个 individual TMLimits CSV 必须已存在 | D1 | 新增 | 37 |
| JSWF 抖动波形须先由 JSCF 定义；若为预定义波形，还须已定义 amplitude 与 period | D1 | 新增 | 38 |
| Pattern 导出仅在 pattern 已加载且为 MAIN 类型、pin configuration 已加载、含 base wavetable 的 timing file 已加载时才有效 | D2 | 新增 | 39 |
| 同一 vector row 内，所有 pin 的 DC/DC power unit 波形须关联到同一个 selector（可为空 selector），STATEMAP 才一致 | D3 | 新增 | 40 |
| DPS 因 overvoltage/power-on/programming/overtemperature 错误进入断开或 High-Z 后，须先断开再连接 DUT/DPS | D2 | 新增 | 41,76 |
| testName 用作 limit 时须存在于 test table 的 Test name 列或 Flow Data Editor 的 Tests 页 | D3 | 已有:testname-requires-matching-limits | 42,77 |
| probe card / test head 安装与平面度测量的顺序链 | D1 | 新增 | 45,46,47,48,72 |
| protocol 引脚须定义在专用 port；每个 port 只能分配一个 protocol | D4 | 新增 | 49,61 |
| TORN 执行前，timing/level search 须已用 TOCF 配置 | D1 | 新增 | 50 |
| 多 site 执行搜索时，参与搜索的 site 须处于 active 状态（由 PACT 控制） | D2 | 新增 | 51 |
| 修改 protocol 后，使用其 wrapper 的 test method 须重新生成 wrapper | D1 | 新增 | 52,66 |
| 指定 csv TMLimits 时，test method 中的 test number 须由该 csv 生成，不得硬编码 | D3 | 新增 | 53 |
| 控制 protocol transaction 起始的同步 pattern 不得占用该 protocol 的 port | D4 | 新增 | 54 |
| 分配给同一 multiport burst 的两个及以上 port 不得共享同一 pin | D3 | 新增 | 55 |
| 创建/分配 port burst 前，须已存在一个或多个 multiport burst 供其归属 | D1 | 新增 | 56 |
| 删除 pattern file 前，须先删除对它的所有引用（如 pattern master file 中的引用） | D1 | 新增 | 57 |
| DFPC 设置 pin comment 前，pin 须已由 DFPN 定义 | D1 | 新增 | 58 |
| Shmoo Tool 要显示 FBC 结果，testflow 标志 `debug_mode` 必须设为 2 | D2 | 新增 | 59 |
| test method 中使用 sync marker 时，control pattern 必须与 protocol 运行在同一 sync group | D3 | 新增 | 60 |
| Protocol Aware 要求 wavetable 中使用 STATEMAP（状态映射） | D2 | 新增 | 62 |
| test method 库必须位于 device 目录下的 `testmethod/sh_lib-EL7-64bit` 子目录 | D4 | 新增 | 63 |
| 用 CTF 对原生 test suite 重测时，其 test method 必须由 concurrent test method template 创建 | D2 | 新增 | 64 |
| 使用 CCT Multi-port Sequencer Synchronizer API 要求 digital pattern 与 timing set 均为 multi-port，且运行于 Concurrent Test Framework 环境 | D2 | 新增 | 65 |
| STRIP_STARTED / STRIP_COMPLETED 事件仅在 Application Model 含 custom strip level，或调用 `ph_strip_start` / `ph_strip_done`（或等价函数）时才会生成 | D2 | 新增 | 67 |
| 属于同一 mach/match loop 的 device pins 必须位于同一 test processor | D4 | 新增 | 68 |
| LBUD 附加的 user data 需在 WSDM 命令之后才写入 pattern 文件（即先 LBUD、后 WSDM 落盘） | D1 | 新增 | 69 |
| specification set 必须关联 equation set；timing 的 specification set 还须关联 wavetable | D4 | 新增 | 70 |
| 定义 additional test sites 之前，必须先完成 site 1 的 pin configuration | D1 | 新增 | 71 |
| 修改 pin configuration 后，除 pin 配置外的 setup 数据即失效；不得紧接着修改动作保存其它 setup（会以无效/空数据覆盖有效文件） | D2 | 新增 | 73 |
| Fixture delay 测量只能测已定义的通道，且通道不得终止于 ignored site | D2 | 新增 | 74 |
| 源码生成的 clock/data toggle pattern 必须与 wavetable 一致 | D3 | 新增 | 75 |
| ProductionIddq 测量不适用于 master/slave DPS 配置 | D2 | 新增 | 78 |
| StandbyCurrent 的 pin list 只能包含同极性 DPS 引脚（不同极性报错并中止执行） | D3 | 新增 | 79 |
| 每个 output/input 引脚与 SourceSync data out/read clock 引脚各需一个 t_sweep spec 值 | D4 | 新增 | 80,84 |
| 新建 device 前须先保存 setup 数据并停止/结束活动测试 | D1 | 新增 | 81 |
| full-swing fast 模式使用双向接收端接时，须存在匹配的 fast pin 对：低编号通道配置为 fast o、高编号通道配置为 fast i；且 device 已勾选 fast bidirectional capability | D3 | 新增 | 82 |
| 共享驱动 fixture delay 测量开始前，须在所有共享组的所有对应 site 上放置 DUT 或短路（各组并行测量） | D1 | 新增 | 83 |
| 未指定 TESTPROGRAM_NAME 调用 DownloadTestprogram 前，须先调用 LoadTestprogramSync 或已加载 test program | D1 | 新增 | 88 |
| HVM testflow/testprogram 执行类 API 的状态前提（已下载、执行中、paused） | D2 | 新增 | 89,90,91,92,93 |
| HVM 的 LOT/CASSETTE/WAFER/DIE/PACKAGE 开始/完成事件，只有 application model 含对应自定义 level 且使用标准 prober/handler driver 函数调用（ph_lot_done、ph_cassette_start、ph_wafer_start、ph_die_start、ph_device_start 等）时才会产生；否则事件可能不生成 | D2 | 新增 | 94 |
| GetLoadboardInfo 要求 load board 硬件 EEPROM 中含 load board ID 信息，或已设置合格的 application model 变量 | D2 | 新增 | 95 |
| TSST/VALR/ERRE 要求先执行 test point pattern（DC scale pins）或 DC pattern（digital pins） | D2 | 新增 | 97 |
| APDV 要求目标 sequencer construct 的指令为 GENV、RPTV 或 MRPT | D2 | 新增 | 98 |
| 序列器编辑命令（APDV/CNGV/CMVC/CPYV/DELI/DELV）只能先用 TSTL 选中待编辑 label 后发出 | D1 | 已有:label-edit-requires-tstl-selection | 99 |
| APDV 之后必须用 VDCP 以合适的物理波形 DC/DC 电源单元覆写追加的向量 | D1 | 新增 | 100 |
| APTS 创建 label 后必须向 sequencer program 插入向量生成指令（TSTL 激活 label 后如 INGV） | D1 | 新增 | 101 |
| BCMT 只能在 LOAD 或 APP 操作模式下发出，不能在默认 EDIT 模式；操作模式由 SAOF 设置 | D2 | 新增 | 102 |
| CDCP 使用前必须先用 SQSL 激活所关心的 test，否则系统不返回内容 | D1 | 新增 | 103 |
| 运行 test / 重建 device cycle 前必须先用 SPRM 定义 primary sets，否则无法重建 device cycle | D1 | 新增 | 104 |
| CTST 要求 continuity test 已用 DFCT 定义；定义 DFCT 参数后再用 CTST 执行 | D1 | 新增 | 105 |
| EXSR 执行后必须用 RSSR? 查询取回搜索结果 | D1 | 新增 | 109 |
| WAVE 要求逻辑波形已由 WFDS/WFDF 定义；定义后须用 WAVE 指定物理波形 | D1 | 新增 | 110,111 |
| 转换后的项目目标目录必须在所有 device 目录和 Eclipse 项目目录之外 | D4 | 新增 | 112 |
| 每个 pin 的可用测试点总数必须在 `.technology` 文件（testpoints 关键字）或 Device settings 编辑器中定义（默认 0） | D4 | 新增 | 113 |
| TPSE 的 testdata_name 必须已由 DFTD 定义，覆盖 pinlist 参数中所有具测试点能力的 pin | D3 | 新增 | 114 |
