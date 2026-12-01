# 93K 测试开发 Wiki — Index

> **这是入口。每次查询第一个读这份文件。**

## 阶段（9）

- [[project]] — 建工程 / Device / 目录结构（Project）
- [[pin]] — Pin / Channel 配置（Pin Configuration）
- [[level]] — Level / 电平配置（Level Setup）
- [[timing]] — Timing / Wavetable 时序配置（Timing Setup）
- [[pattern]] — Pattern / Vector 配置（Vector Setup）
- [[testmethod]] — Test Method / 测试方法与 Test Instance（L2 C++ API）
- [[testflow]] — Testflow 组装（Testflow Tool）
- [[run]] — 运行与调试（Run / Debug）
- [[results]] — Results / 数据与判定（Test Result Commands）

## 概念

- [[dut-board-design-reference]] — DUT 板设计参考的组织方式与设计输入
- [[dut-interface-layout]] — DUT 接口布局：pogo block 坐标与物理位置
- [[logical-boards]] — 逻辑板：16 通道寻址单位与虚拟块
- [[pogo-pad-and-via-design]] — 探针焊盘与过孔设计：尺寸、背钻、信号完整性
- [[pogo-block-compatibility]] — 探针块密度兼容：SD / HD / VHD 与 landing pad
- [[inter-layer-via-design]] — 层间过孔设计：参考平面、stub 与背钻
- [[dut-board-grounding]] — DUT 板接地：回流路径、地环路与分区
- [[hv-protection]] — DUT 板高压保护：合规范围、钳位与代价
- [[utility-lines]] — utility line：静态/动态访问、条数与块结构
- [[sequencer-controlled-utility-lines]] — 由 sequencer 控制的 utility line
- [[ganging]] — ganging：utility block 级联与术语区分
- [[direct-probe-stiffener]] — Direct-Probe stiffener 与机械链
- [[layout-information-dut-board]] — DUT 板布局图纸包：DXF/PDF 与选图键
- [[command-reference]] — firmware 命令参考的组织与语法约定
- [[gpib-lan-communication-conventions]] — GPIB/LAN 通信记号约定
- [[equation-based-level-setup]] — equation-based 电平配置：表达式、spec 与 level set
- [[waveform-set]] — waveform set / timing set / wavetable / equation set 的区分
- [[timing-setup-commands]] — timing 命令族的层次组织
- [[dc-test-programming]] — DC 测试编程：DC set、measurement set 与 PSMU/DPS/DMM
- [[controlling-multiple-sites]] — 多 site 控制：site 状态、focus 与资源隔离
- [[how-to-create-a-universal-test-method-class]] — UTM 类的结构与生命周期
- [[context-pins]] — CCF 上下文管脚与三种 context 的区分
- [[smartrdi-vector-and-protocol-programming]] — SmartRDI 矢量与协议波形编程
- [[smartrdi-tmu-test-setup]] — SmartRDI TMU 测试配置
- [[setting-up-dc-scale-pins-with-smartrdi]] — SmartRDI 下 DC Scale 引脚的配置模型
- [[offline-result-emulation]] — 离线结果仿真（ORE）：注入层级与判定
- [[edf]] — EDF 事件数据日志格式：事件流与记录结构
- [[edf-data-organization]] — EDF 数据组织：事件流 / 事件记录 / 属性记录
- [[edf-data-types]] — EDF 数据类型：宽度、字节序与字段对应
- [[test-number-generator-and-tmlimits]] — 测试编号生成与 TMLimits 的键/列关系
- [[setting-chart-display-options]] — 结果图表显示选项：呈现层与聚合粒度
- [[setting-up-a-shmoo-test-with-the-shmoo-tool]] — Shmoo 测试的轴扫描与判定
- [[flag]] — flag 机制：作用域、存放位置与生效时机

## 约束

- [[index-constraints]] — 约束页子索引（36 页）

## 映射

- [[mapping-project]] — 建工程 / workspace / device / `.technology`
- [[mapping-pin]] — Pin / 通道 / pin 配置文件
- [[mapping-level]] — 电平 / equation / spec / DPS
- [[mapping-timing]] — 波形 / wavetable / timing spec
- [[mapping-pattern]] — pattern / burst / sequencer 指令
- [[mapping-testmethod]] — test method 工程 / 参数 / 判定
- [[mapping-testflow]] — testflow 结构 / 运行 / flag
- [[mapping-run]] — 运行 / 调试 / site 控制
- [[mapping-results]] — Error Map / 数据日志 / STDF

## 对象

- [[index-objects]] — 对象页子索引（289 页）

## 排错 / 版本

- [[error-workspace-in-use]] — 启动报 Workspace in use / No locks available
- [[error-model-file-rejected-at-startup]] — 启动时 model file 被拒（四类 IOCHANNEL 错误）
- [[error-flexlm-license-codes]] — FlexLM 许可证错误码 -1 至 -26
- [[error-result-server-transmission-timeout]] — Result Server 数据传输超时
- [[error-data-queue-empty]] — 执行 memory pattern 报 Data Queue Empty
- [[error-utility-power-supply-not-enabled]] — Utility 电源未启用

（版本页待建）

## 已知缺口

- [[gaps]] — 页面未建、约束只到 T1、抽取失败、未上机验证、检查器未覆盖的那几类
