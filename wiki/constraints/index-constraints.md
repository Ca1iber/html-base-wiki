# 约束页索引

> 本页列出 `wiki/constraints/` 下全部页面。

- [[apdv-requires-genv-rptv-mrpt]] — APDV 追加向量前，目标指令必须是 GENV/RPTV/MRPT
- [[apdv-requires-vdcp]] — APDV 之后必须用 VDCP 覆写追加向量
- [[apts-requires-vector-generation]] — APTS 建 label 后必须插入 vector generating instructions
- [[bcmt-requires-load-or-app-mode]] — BCMT 只能在 LOAD / APP 操作模式下发出
- [[bfm-analysis-requires-loaded-bitmaps]] — BFM analysis requires loaded bit fail maps
- [[blc-commands-require-execution-state]] — BLC commands require matching BLC execution state
- [[bsve-requires-bsvr]] — BSVE 需要先用 BSVR 赋值（spec value set）
- [[cdcp-requires-sqsl]] — CDCP? 查询前必须用 SQSL 激活要分析的 test
- [[constraint-level-mode-context-match]] — Level 侧 mode context 必须与 timing/vector setup 一致
- [[constraint-timing-mode-context-match]] — Wavetable 与 timing equation set 的 mode context 必须相同
- [[cross-card-ganging-requires-ddic]] — 跨卡 ganging 之前必须先用 DDIC 使能连接
- [[ctst-requires-dfct]] — CTST? 执行 continuity test 前必须先用 DFCT 定义
- [[dfpc-requires-dfpn]] — DFPC 需要先用 DFPN 定义 pin
- [[dps-error-state-requires-reconnect]] — DPS 错误状态需要重连 DUT / DPS
- [[execution-context-requires-firmware-definition]] — 执行上下文必须先定义到 firmware（SQEC 或 SEQUENCER_CONTEXT + apply）
- [[exsr-requires-rssr-query]] — EXSR 的 search 结果必须由 RSSR? 查询取回
- [[hvm-api-requires-device-loaded]] — HVM load/download APIs require a loaded device
- [[hvm-api-requires-online-session]] — HVM session APIs require a running online SmarTest session
- [[hvm-execution-api-state-preconditions]] — HVM 执行控制 API 的状态前提
- [[jswf-requires-jscf]] — JSWF? 需要先用 JSCF 定义 jitter waveform
- [[label-edit-requires-tstl-selection]] — 编辑 label 之前必须用 TSTL 选中
- [[pals-before-other-setup]] — PALS 必须先于其它 setup 命令
- [[pin-config-locked-during-test]] — Pin configuration 在测试运行期间不可更改
- [[pin-config-requires-sequencer-off]] — DFPN 要求 sequencer 处于 OFF 状态
- [[protocol-aware-requires-statemap]] — Protocol Aware 使用前，wavetable 必须定义 STATEMAP
- [[rdi-call-requires-begin-end-block]] — copyLabel() 调用必须位于 RDI_BEGIN()/RDI_END() 块内
- [[referenced-set-requires-prior-definition]] — 被引用的 set 必须先用对应命令定义
- [[result-query-requires-executed-pattern]] — 结果查询前必须已经执行过 pattern
- [[search-requires-active-sites]] — TORN? 多 site 搜索需要目标 site 为 ACTIVE
- [[site-focus-required-before-command]] — Site-dependent firmware 命令执行前必须设定 site focus
- [[smc-background-process-locks-config]] — SMC background process armed/running 期间不得更改或重载 TMLimits 表
- [[synchronized-pins-require-same-test-processor]] — Synchronized DUT pins must be on the same test processor
- [[test-requires-primary-sets]] — 跑 test 之前必须先用 SPRM 定义 primary sets
- [[testname-requires-matching-limits]] — testName requires matching limits
- [[torn-requires-tocf]] — TORN? 需要先用 TOCF 配置 embedded search
- [[wave-requires-logical-waveform]] — WAVE 定义 physical waveform 前必须先用 WFDS/WFDF 定义 logical waveform
