---
type: mapping
title: Pin / Channel 配置 — 跨层映射
tags: [mapping, pin, pin-configuration, dfpn, dfps, conf, utility, multisite]
layer: n/a
stage: pin
related:
  - "[[pin]]"
sources:
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.04_Pin_configuration_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.01.01_Pin.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.01.02_Pin_group.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.01.03_Port.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.01.04_Alias_set.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.01.05_Utility_purpose.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.01_Opening_the_setup_editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.02_Importing_the_pin_configuration_from_a_CSV_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.03_Exporting_the_pin_configuration_to_a_CSV_file.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.05_Applying_pin_configuration_data.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.06_Saving_a_modified_pin_configuration.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.07.01_Virtual_pins.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.07.02_Editing_the_pin_configuration.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.07.03_Defining_a_context.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.07.04_Defining_additional_test_sites.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.08.01_Creating_a_pin_group.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.02.09.01_Creating_a_port.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01_Pin_setting_editors.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.01_Context_list.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.02_Digital_Pins_editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.03_DPS_Pins_editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.03.01_DC_Scale_pin__DPS_mode__setup.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.03.02_Load_capacitance_connected_to_the_DC_Scale_DPS128_DPS64.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.04_Utility_Pins_editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.05_Utility_Purpose_Editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.01.06_Virtual_Pins_editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.02_Pin_group_editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.03_Port_Editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.04_Alias_Set_Editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.06_DC_Scale_Limits_editor.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.10_Protocol_assignments.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.10.01_Assigning_pin_roles_and_protocols.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.11_Apply_button.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.03.12_State_indicator.htm
  - 02_System_reference/02.08_Setup_and_Result_Tools/02.08.04.18.05_Pin_configuration_master_file.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.03.01_Mode_contexts.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.01.06_Defining_pin_groups.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.02_CONF__CONF__-__CONFiguration.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.03_CTXT__CTXT__-__ConTeXT.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.04_DFGE__DFGE__-__DeFine_Group_by_Expressions.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.05_DFGP__DFGP__-__DeFine_GrouP.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.07_DFPC__DFPC__-__DeFine_Pin_Comment.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.08_DFPN__DFPN__-__DeFine_Pin_Name.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.09_DFPS__DFPS__-__DeFine_Power_Supply.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.10_DFPT__DFPT__-__DeFine_PorT.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.11_DFUP__DFUP__-__DeFine_Utility_Purpose.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.12_DFUT__DFUT__-__DeFine_UTility_line.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.17_PALS__PALS__-__Pin_ALlocation_for_multiple_Sites.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.21_PSSL__PSSL___Power_Supply_Safety_Limits.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.22_PSTE__PSTE__-__Parallel_SiTe_Enable.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.33_UTST__UTST__-__UTility_line_STate.htm
  - 02_System_reference/02.06_Command_Reference/02.06.03.02.35_VPIN__VPIN__-__Virtual_PIN.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.64_DFPR__DFPR__-__DeFine_Pin_Role.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.124_FLSH_-__FLuSH_buffered_commands.htm
  - 02_System_reference/02.06_Command_Reference/02.06.02.02.193_PSLC__PSLC__-__Power_Supply_Load_Capacitance.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.81_GET_CONFIGURED_SITES.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.04.01.147_PIN_UTILITY.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.04.05_GetUtilityLines.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.05.04.07_SetUtilityLines.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.11.01.09.08_Pin_role.htm
  - 02_System_reference/02.07_Test_Method_Reference/02.07.11.01.09.10_Protocol.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.02_DataManager.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.05_GetActiveSites.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.15_GetSiteState.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.09.26_SetActiveSites.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.10.03.02.02.20_DownloadTestprogram.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.01.30_TestsuiteProxy.setSiteMatch.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.12_setSiteInFocus.htm
  - 02_System_reference/02.09_Test_Program_Management/02.09.01.14.02.14_setActiveSites.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# Pin / Channel 配置 — 跨层映射

> 本页只列同一件事在 GUI、产物文件、L1 / L2 / L3 上的对应；单层细节去 [[pin]]，不在这里重复。

## 对照表

| 目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口 |
|---|---|---|---|---|---|
| 数字 pin 名 / 号 / 通道 | Digital Pins editor 的 `Name` / `No` / `Tester Channel`（`02.08.04.18.03.01.02`） | `.cfg` 的 `DFPN` 行，示例 `DFPN 10208,"108",(IAQ_D8)`（`02.08.04.18.04`） | `DFPN` / `DFPN?`（`02.06.03.02.08`） | `?` | `?` |
| DPS pin 名 / 极性 / 通道 | DPS Pins editor 的 `Name` / `Pol` / `Tester Channel`（`02.08.04.18.03.01.03`、`.03.01.03.01`） | `.cfg` 的 `DFPS` 行，示例 `DFPS 11,POS,(VCC1)`（`02.08.04.18.04`） | `DFPS` / `DFPS?`（`02.06.03.02.09`） | `?` | `?` |
| pin 类型与工作模式 | Digital Pins editor 的 `Type` / `Mode`（`02.08.04.18.03.01.02`） | `.cfg` 的 `CONF` 行，示例 `CONF OFF,F160,(...)`（`02.08.04.18.04`） | `CONF` / `CONF?`（`02.06.03.02.02`） | `?` | `?` |
| mode context | Pin Setting 右键 `Add Context`；Digital Pins editor 的 Context list（`02.08.04.18.02.07.03`、`.03.01.01`） | `?` | `CTXT` / `CTXT?`；`CONF` 的 `context` 参数（`02.06.03.02.03`、`.02`） | `?` | `?` |
| pin group（固定 / 表达式） | Groups 右键 `New`；Group Editor（`02.08.04.18.02.08.01`、`.03.02`） | `?` | `DFGP` / `DFGP?`；`DFGE` / `DFGE?`（`02.06.03.02.05`、`.04`） | `?` | `?` |
| port | Ports 右键 `New`；Port Editor（`02.08.04.18.02.09.01`、`.03.03`） | `.cfg` 的 `DFPT` 行（`02.08.04.18.04` 的 multi-port 示例） | `DFPT` / `DFPT?`（`02.06.03.02.10`） | `?` | `?` |
| utility line 命名与状态 | Utility Pins editor 的 `Name` / `Mode` / `t[ms]` / `Tester Channel`（`02.08.04.18.03.01.04`） | `?` | `DFUT` / `DFUT?`；`UTST` / `UTST?`；`FLSH`（`02.06.03.02.12`、`.33`；`02.06.02.02.124`） | `GetUtilityLines` / `SetUtilityLines`（`02.07.05.04.05`、`.07`） | `?` |
| utility purpose | Utility Purpose Editor 的成员、每 site 状态 1/0/X、Settling Time（`02.08.04.18.03.01.05`） | `?` | `DFUP` / `DFUP?`；`UPST`（`02.06.03.02.11`） | `SetUtilityLines(utilityPurpose, ...)`（`02.07.05.04.07`） | `?` |
| virtual pin | Virtual Pins editor（`02.08.04.18.03.01.06`） | `.cfg` 的 `VPIN` 行（`02.08.04.18.02.07.01`） | `VPIN` / `VPIN?`；`UDVP`（`02.06.03.02.35`） | `SMC_TEST()`、`TESTSET().judgeAndLog_ParametricTest()`、`judgeAndLog_ScanTest()`（`02.08.04.18.02.07.01`） | `?` |
| alias set | Alias Set Editor 的 Alias / Pin 两列（`02.08.04.18.03.04`） | alias `.cfg` 文件；master file 组装出的 `DFPR` 行（`02.08.04.18.05`） | `DFPR` / `DFPR?`；`UDPR`（`02.06.02.02.64`） | `?` | `?` |
| 多 site：site 数与附加 site 通道 | Pin Settings 右键 `Define Site`，输入 1–1024；逐 site 分配通道（`02.08.04.18.02.07.04`） | `.cfg` 的 `PSTE` / `PALS` 行（seed `PSTE 1`；`PALS` 示例见 `02.06.03.02.17`） | `PSTE` / `PSTE?`；`PALS` / `PALS?`（`02.06.03.02.22`、`.17`） | `GET_CONFIGURED_SITES`（`02.07.04.01.81`） | `?` |
| 把 pin 配置下载到硬件 | `Apply` / `Apply All`；方块变绿、文件名后星号（`02.08.04.18.02.05`、`.03.11`、`.03.12`） | `?` | `?` | `?` | `?` |
| 保存 / 加载 pin 配置文件 | `Save`；Test Program Explorer 打开 setup component（`02.08.04.18.02.06`、`.02.01`） | `<device_dir>/configuration` 下的 `.cfg`，文件头 `hp93000,config,0.1`（`02.08.04.18.04`） | `?` | `?` | `DataManager(dm_config, dm_load / dm_save / dm_merge / dm_delete)`（`02.09.01.09.02`） |
| CSV 导入 / 导出 | pin 项右键 `Import` / `Export`（`02.08.04.18.02.02`、`.02.03`） | CSV 文件；导入后写入 pin 配置（`02.08.04.18.02.02`、`.02.03`） | `?` | `?` | `?` |
| 测试方法按 pin 名 / 组取用 | `?` | `?` | `?` | `PIN_UTILITY::getDigitalPinNamesFromPinList()`、`getDpsPinNamesFromPinList()`、`getPinType()`（`02.07.04.01.147`） | `?` |
| 协议赋值（port → protocol，pin → pin role） | Protocol Assignment 区（`02.08.04.18.03.10.01`） | 随 pin 配置一起保存（`02.08.04.18.03.10.01`） | `?` | `Pin_role` / `Protocol` 模型（`02.07.11.01.09.08`、`.09.10`） | `?` |
| DC Scale 电压 / 电流限值 | DC Scale Limits editor 的 Max / Min Volt、Max / Min Source（`02.08.04.18.03.06`） | `?` | `?` | `EVENT_ICVM.limits()` / `limitHigh()` / `limitLow()`；`EVENT_ICIM...`（`02.08.04.18.03.06` 的 Related information） | `?` |
| DPS 负载电容 | DPS Pins editor 的 `C[uF]`（`02.08.04.18.03.01.03.02`） | `?` | `PSLC` / `PSLC?`（`02.06.02.02.193`，经 `02.08.04.18.03.01.03.02` 的 Related information 链接） | `SPMU_PIN_TASK.loadCap()`（`02.08.04.18.03.01.03.02` 明说） | `?` |
| 并行开发并组装 pin 配置 | `?` | master file（头 `hp93000,config_master_file,0.1`）+ `Package:` + alias 文件（`02.08.04.18.05`） | `?` | `?` | Setup Management Tool（`02.08.04.18.05`） |

## 证据分档（逐格）

`①` = 文档明说对应；`②` = 只能靠文档间链接；`③` = 只有单侧材料，另一侧写 `?`。

| 目的 | GUI | 文件 | L1 | L2 | L3 |
|---|---|---|---|---|---|
| 数字 pin 名 / 号 / 通道 | ① | ① | ① | ③ | ③ |
| DPS pin 名 / 极性 / 通道 | ① | ① | ① | ③ | ③ |
| pin 类型与工作模式 | ① | ① | ① | ③ | ③ |
| mode context | ① | ③ | ① | ③ | ③ |
| pin group | ① | ③ | ② | ③ | ③ |
| port | ① | ① | ① | ③ | ③ |
| utility line | ① | ③ | ① | ① | ③ |
| utility purpose | ① | ③ | ① | ① | ③ |
| virtual pin | ① | ① | ① | ① | ③ |
| alias set | ① | ① | ② | ③ | ③ |
| 多 site | ① | ① | ① | ① | ③ |
| Apply 下载 | ① | ③ | ③ | ③ | ③ |
| 保存 / 加载 | ① | ① | ③ | ③ | ① |
| CSV 导入 / 导出 | ① | ① | ③ | ③ | ③ |
| 测试方法取用 pin / 组 | ③ | ③ | ③ | ① | ③ |
| 协议赋值 | ① | ① | ③ | ① | ③ |
| DC Scale 限值 | ① | ③ | ③ | ② | ③ |
| DPS 负载电容 | ① | ③ | ② | ① | ③ |
| master file 组装 | ③ | ① | ③ | ③ | ① |

## ① 文档明说对应

**数字 pin → `DFPN` → `.cfg`**（`02.08.04.18.04`、`02.06.03.02.08`、`02.08.04.18.03.01.02`）：

> The file contains a set of firmware commands corresponding exactly to the parameters specified within the Pin Configuration tool.

> The DFPN command allocates a pin name to a digital or DC Scale channel.

同一篇文件页的示例把 pin 设置与文件内容并排给出，示例行是 `DFPN 10208,"108",(IAQ_D8)`。编辑器侧对应的是：

> the Name, No, and Type parameters configure the DUT pins. The Mode and Tester Channel parameters give instructions to the software about how it must configure the test system channels.

**DPS pin → `DFPS`**（`02.06.03.02.09`、`02.08.04.18.03.01.03`）：

> The DFPS (DeFine Power Supply) command tells the software which DPS channel is connected to the specified device pin, and the polarity of the channel.

> This specifies the polarity of the DPS pin: POS.

文件示例行：`DFPS 11,POS,(VCC1)`（`02.08.04.18.04`）。

**pin 类型 / 模式 → `CONF`**（`02.06.03.02.02`、`02.08.04.18.03.01.02`）：

> The CONF command assigns a pin type and an operating mode to the specified pins in a certain mode context.

编辑器 `Type` 是「The function of each pin on your DUT」，`Mode` 是「The operating mode of the pin」；文件示例行是 `CONF OFF,F160,(...)`（`02.08.04.18.04`）。

**mode context → `CTXT`**（`02.06.03.02.03`、`02.06.03.01.03.01`、`02.08.04.18.02.07.03`）：

> The CTXT (ConTeXT) command defines or deletes the name of a mode context.

> User defined mode contexts are created in the pin configuration with the CTXT command.

> In the Test Program Explorer View, right-click Pin Setting and select Add Context.

Context list 本身是 Digital Pins editor 的一部分（`02.08.04.18.03.01.01`）。

**pin group → `DFGP` / `DFGE`**（`02.06.03.02.05`、`02.06.03.02.04`）：

> The DFGP (DeFine GrouP) command defines a fixed group of digital pins.

> The DFGE (DeFine Group Expressions) command defines an expression based group.

GUI 与命令的桥接只靠一个链接，见下节 ②。

**port → `DFPT`**（`02.08.04.18.04`、`02.06.03.02.10`）：

> The following lines shows a multi-port pin configuration file. The firmware command DFPT is used to define ports.

> The DFPT (DeFine PorT) command defines a port.

**utility line → `DFUT` / `UTST` / `FLSH`**（`02.08.04.18.03.01.04`、`02.06.03.02.12`、`02.06.03.02.33`）：

> Utility pin names are assigned to utility pogo pins in the Utility Pins editor.

> When the utility line is controlled using the UTST firmware command.

> The DFUT command defines a symbolic name and an operation mode for a utility line.

> The FLSH command is required to activate the state settings of the UTST command.

同一篇 Utility Pins editor 页还明说：

> You can access the utility pins with the test method library (GetUtilityLines and SetUtilityLines), test method API or your own test method.

**utility purpose → `DFUP` / `UPST`**（`02.06.03.02.11`、`02.07.05.04.07`）：

> The DFUP command defines a group (utility purpose) of utility line channels and assigns a standard output state to each of the specified channels. These standard settings must be activated with UPST followed by FLSH.

> Valid names are defined in the Pin setting editors and configured in the Utility Purpose Editor.

**virtual pin → `VPIN` → test method judge/log API**（`02.08.04.18.02.07.01`、`02.06.03.02.35`、`02.08.04.18.03.01.06`）：

> Virtual pin names are specified using the Virtual Pins editor.

> Virtual pins are defined in the pin configuration and can be added to the pin configuration file (firmware) directly or by using the Pin Configuration view: VPIN (<Virtual Pin Names>)

> The VPIN (Virtual PIN) command allocates a name for a virtual pin in the software.

> Using the virtual pin feature you can log test results from the SMC_TEST(), TESTSET().judgeAndLog_ParametricTest() and TESTSET().judgeAndLog_ScanTest() APIs using the virtual pin names you have defined.

**alias set → alias 文件 → `DFPR`**（`02.08.04.18.03.04`、`02.08.04.18.05`）：

> In the Alias column, enter the alias for this pin. In the Pin column, enter the package pin name defined in the Pin Setting Editors.

> The pin names in the alias files are taken as pin aliases in the assembled file.

master file 示例的组装结果给出 `DFPR "TRANSIO","Data2",(Data_in_2)` 等行。

**多 site → `PSTE` / `PALS` → `GET_CONFIGURED_SITES`**（`02.08.04.18.02.07.04`、`02.06.03.02.22`、`02.06.03.02.17`、`02.07.04.01.81`）：

> Type the total number of sites (for example, 2) in the Select number of sites (1-1024) field.

> The PSTE command defines how many sites are to be configured in the pin configuration.

> The PALS command defines the channel numbers for pins on sites other than site 1.

> This API returns the number of sites set up in the pin configuration, and stores the site numbers into the array variable specified as the parameter.

**Apply 下载到硬件**（`02.08.04.18.02.05`、`02.08.04.18.03.11`）：

> Unlike all the other setup windows, you download pin configuration data by clicking the Apply button.

> Clicking this button downloads the pin configuration data in the setup editor to the hardware.

这是 GUI 单侧明说；文档没有给出 Apply 下发的固件命令序列。

**保存 / 加载 → `DataManager(dm_config)`**（`02.08.04.18.04`、`02.09.01.09.02`）：

> The Pin Configuration tool stores the data in the pin configuration file located in the directory: <device_dir>/configuration

> This procedure allows access from within a program to the SmarTest Test Program Explorer (successor of the Data Manager). The programming interface is the mirror image of the interactive interface.

同页的 `Fid` 表把 `dm_config` 写作 `pin configuration setup`；`Opc` 表给出 `dm_load`（replace current setup by file）、`dm_save`（save current setup to file）、`dm_merge`（merge a file (add additional pins)）。

**CSV 导入 / 导出**（`02.08.04.18.02.02`、`02.08.04.18.02.03`）：

> The Pin Configuration tool lets you import the pin configuration from a CSV file easily.

> The Pin Configuration tool lets you export the pin configuration to a CSV file easily.

**测试方法展开 pin list / pin group → `PIN_UTILITY`**（`02.07.04.01.147`）：

> When creating a device test, all pins to be tested are defined using the Pin Configuration tool. Some of the pins in this pin list are often defined in pin groups.

> The PIN_UTILITY API is used to expand pin names from a pin list, including the names of the pins in a pin group, and expands a STRING containing pin names that are separated by a comma.

**协议赋值 → `Pin_role` / `Protocol`**（`02.08.04.18.03.10.01`、`02.07.11.01.09.08`、`02.07.11.01.09.10`）：

> This task describes how to assign a protocol to a port and a resource pin to a pin role of the corresponding protocol.

> The protocol assignment details are saved with the pin configuration.

> A physical device pin is assigned to a pin role in the protocol assignment.

> To really work with a protocol, the protocol needs to be instantiated via a protocol-to-port assignment and an explicit pin-to-pin role mapping.

**DC Scale 限值**（`02.08.04.18.03.06`）：

> DC Scale Limits is a safety feature. If the voltage or current is too high or too low, an error message is triggered.

> Any limit settings done here apply for DC Scale cards only.

编辑器列出 `Max Volt[V]`、`Min Volt[V]`、`Max Source[A]`、`Min Source[A]` 四列。

**DPS 负载电容 → `SPMU_PIN_TASK.loadCap()`**（`02.08.04.18.03.01.03.02`）：

> Entering a capacitance value in the C[uF] column of the DPS Pins editor has an effect for a DPS128/DPS164 channel in DPS mode.

> For DPS128/DPS64 channels in PMU mode (SIG), you optionally can set the load capacitance in the DPS128/DPS64 hardware view in the LoadCap field and with the SPMU_PIN_TASK.loadCap() test method API function.

**master file → Setup Management Tool**（`02.08.04.18.05`）：

> The Setup Management Tool uses the master file to assemble the in configuration files.

> The pin names in the alias files are taken as pin aliases in the assembled file.

## ② 文档之间有链接

本页只有四处格子靠链接单独支撑，链接都只证明「该去看那一篇」，不证明两个操作等价：

- **pin group 的 L1 格**：`02.08.04.18.02.08.01` 写「See [Defining pin groups] for a description of the group types.」——只把 GUI 的固定组 / 表达式组指向 `02.06.03.01.06` 概念页；该页说「Fixed groups are defined with the DFGP command.」「Expression based groups are defined with the DFGE command.」，但仍没有说 Group Editor 写出的就是 `DFGP` / `DFGE`。
- **alias set 的 L1 格**：`02.08.04.18.01.04` 的 Related information 链到 `DFPR` / `UDPR`；链接只说明这两个命令与 alias 有关。`02.06.02.02.64` 自己写明「The DFPR command defines the pin alias sets and the relation between pin alias and package pin names.」，但该页没有说 Alias Set Editor 写 `DFPR`。
- **DC Scale 限值的 L2 格**：`02.08.04.18.03.06` 的 Related information 链到 `EVENT_ICVM.limits()`、`limitHigh()`、`limitLow()` 与 `EVENT_ICIM...`；链接不证明编辑器四列就是这些 API 的 limit。
- **DPS 负载电容的 L1 格**：`02.08.04.18.03.01.03.02` 的 Related information 链到 `PSLC`；链接不证明 `C[uF]` 存成 `PSLC`。

**跨章重复投放已剔除**：`DFPN` / `DFPS` / `CONF` / `UTST` / `DFUP` 等命令文档在 `02.06.02.02.*`、`02.06.03.02.*`、`02.06.12.02.*` 多处重复投放；这些投放之间的互链没有当作 ② 证据。本页 L1 一律用 `02.06.03.02.*`（pin 配置章）里的投放。

## ③ 只有单侧材料的格子

| 目的 | `?` 的格 | 原因 |
|---|---|---|
| 数字 pin | L2 / L3 | 测试方法侧只有消费 pin 名的 `PIN_UTILITY`；本次未找到 C++ 或外部接口创建 / 修改 pin 定义。 |
| DPS pin | L2 / L3 | 同上；`CCTRegisterDCPins` 是登记动态 DC 测试用的 pin，不是定义 DPS pin。 |
| pin 类型 / 模式 | L2 / L3 | `CONF` 没有 C++ 或 L3 对应；`CCTsetContextPins` 指 sequencer 执行范围，不是 type/mode。 |
| mode context | 文件 / L2 / L3 | 文件页示例未给 `CTXT` 行；本次没找到把 mode context 暴露到 C++ 或 L3 的入口。`CCTsetContextPins` 的 context 是 sequencer 执行上下文，文档未声称与 mode context 等价。 |
| pin group | 文件 / L2 / L3 | 文件页示例未给 `DFGP` / `DFGE` 行；`PIN_UTILITY` 只把组展开成 pin 名，不定义组；L3 未找到。 |
| port | L2 / L3 | `CCTsetContextPins` 可以接收 port，但那是执行范围而非 port 定义；L3 未找到。 |
| utility line | 文件 / L3 | 文件页示例未给 `DFUT` / `UTST` 行；L3 未找到。 |
| utility purpose | 文件 / L3 | 文件页示例未给 `DFUP` / `UPST` 行；L3 未找到。 |
| virtual pin | L3 | 本次未找到 virtual pin 的外部接口；L2 侧已有 judge/log API。 |
| alias set | L2 / L3 | test method 源文件支持 `alias_set_name::pin_alias_name` 语法，但这不是 API；L3 未找到。注意 `dm_attrib`（pin attribute）与 `dm_catr`（channel attributes）不是 alias 入口。 |
| 多 site | L3 | TPI site 族（`GetActiveSites`、`GetSiteState`、`SetActiveSites`）与 `TestsuiteProxy` site 方法存在，但文档未声明它们与 `PSTE` / `PALS` 等价。`PSTE` 页还写「This state has no counterpart in the firmware」，指 Site Control 的 enabled 状态。 |
| Apply 下载 | 文件 / L1 / L2 / L3 | 文档只说 Apply 把编辑器数据下载到硬件；未给下发的固件命令序列，也未给 API / CLI。HVM 的 `DownloadTestprogram` 只下载整份 test program，文档没有点名 pin 配置文件。 |
| 保存 / 加载 | L1 / L2 | 整份 pin 配置文件没有单一固件命令；程序化入口在 L3 的 `DataManager(dm_config, ...)`。 |
| CSV 导入 / 导出 | L1 / L2 / L3 | 只有 GUI 与 CSV 文件之间的交换；未找到固件命令、C++ API 或外部接口。 |
| 测试方法取用 pin / 组 | GUI / 文件 / L1 / L3 | `PIN_UTILITY` 只在测试方法里被调用；没有 GUI 动作、文件语法、固件命令或 L3 入口。 |
| 协议赋值 | L1 / L3 | 协议赋值随 pin 配置保存，但文档未给固件命令；L2 侧有 `Pin_role` / `Protocol` 模型；L3 未找到。 |
| DC Scale 限值 | 文件 / L1 / L3 | 文件页未说明限值存于何处；`PSSL` 的 min/max voltage、max source/sink 与编辑器四列语义相近，但 `PSSL` 页与 DC Scale Limits 页未互链，因此不把 `PSSL` 填进 L1。L3 未找到。 |
| DPS 负载电容 | 文件 / L3 | 文件页未说明 `C[uF]` 存成哪条命令；seed 示例里的 `PSLC` 行没有与 `C[uF]` 绑定。L3 未找到。 |
| master file 组装 | GUI / L1 / L2 | 组装由 Setup Management Tool 完成，不是 Pin Configuration tool 的 GUI 动作；文件是 master / package / alias `.cfg`，不是固件命令的直接下发；C++ 侧未找到。 |

**本页没有任何 `—` 格。** 所有空白都是 `?`，表示「本页没找到证据」，不是「这一层不存在」。

## 参数级对应：Digital Pins editor 的字段

`02.08.04.18.04` 只说整份 pin 配置文件与工具参数「corresponding exactly」，没有逐项列表。下表按 `DFPN` / `CONF` 的语法和两篇的字段说明对齐，属**推断**，不是文档明说的逐项对应。

| 编辑器字段 | 文件 / 命令参数 | 有 L1 对应 | 依据 |
|---|---|---|---|
| `Name` | `DFPN` 的 `pinName` | 是 | DFPN 语法 `{...}, ["pinNo"], {(pinName)}`；seed 示例 `DFPN 10208,"108",(IAQ_D8)` |
| `No` | `DFPN` 的 `pinNo` | 是 | 同上；`pinNo` 描述为 device pin number |
| `Tester Channel` | `DFPN` 的 `channelNo` | 是 | DFPN 语法；五位数通道号 |
| `Connection Set` | `DFPN` 的 `connectionSet` | 是 | DFPN 语法；但该参数文档自相矛盾（先写 not used，后写可复用 DC Scale 通道） |
| `Type` | `CONF` 的 `pin_type` | 是 | CONF 语法 `["context",]{pin_type},[pin_oper_mode],{(pinlist)}` |
| `Mode` | `CONF` 的 `pin_oper_mode` | 是 | 同上 |
| `Comment` | `DFPC` 的 comment | 是（推断） | DFPC 是 pin 注释命令；两篇未互链 |
| `Scaling` | `?` | 否 | 仅 XPS256 CMON 用；本次没找到对应固件命令 |
| `HW` | `?` | 否 | 只读派生列，显示通道硬件信息，不是可写参数 |

**读法**：7/9 个字段能在 L1 找到语义对应，但只有 `DFPN` / `CONF` 的语法是文档明写的；`Comment → DFPC` 和整张表的字段对齐都是推断。`Scaling` 与 `HW` 没有 L1 对应。

## 不写进本页的对应

- **`DFLV`**：在 `02.06.03.02` 子树内，但内容是默认电平，归 [[pin]] 里判给 level；本页不把它当 pin 命令。
- **`DSCP`**：同子树内，定义 sequencer memory 参数集，归 project 阶段。
- **`PSSL`**：与 DC Scale Limits 编辑器语义相近，但两篇未互链；本页不把它写成 ① 或 ②，只在 ③ 里存疑。
- **HVM `DownloadTestprogram`**：只说明下载 test flow、setup files 与其他组件，未点名 pin 配置文件；本次未找到 pin 配置专用的 HVM 命令。
- **SmartShell**：文档写明 `Introduced in SmarTest 8.2.5`，本 wiki 面向 7.10.3，不能作为本阶段 L3。
- **`CCTsetContextPins` / `CCTRegisterDCPins`**：前者设定 sequencer 执行的 pins / ports，后者登记动态 DC 测试的 pin / group；都不是 pin 配置的定义入口。
- **Test suite control API 的 site 方法**：`setSiteMatch` / `setSiteInFocus` / `setActiveSites` 存在，但文档未声明与 L1 的 `STME` / `PQFC` / `PACT` 等价，因此不填进对照表的 L3 格。
- **DC Scale Regulation / Safety / Extensions 编辑器**：分别设 regulation 全局默认、Vdrop 安全默认与 license 特性；本次没找到与它们一一对应的固件命令或 API，故不单列行。
- **删除与回读命令**：`UDEF`、`UDGP`、`UDPS`、`UDPT`、`UDPR`、`UDUT`、`UDUP`、`UDVP` 与 `DFPN?`、`DFPS?`、`CONF?`、`DFGP?`、`DFPT?` 等逐条列在 [[pin]]；本页只映射定义 / 应用路径，不重复回读命令清单。
- **site 运行控制**：`PACT`、`PQFC`、`STME` 属于激活 / mask、query focus 与 site match；[[pin]] 只取其 site 数与通道分配这一半，运行语义归 run / testflow 阶段。

## 相关

- 单层细节：[[pin]]
