---
type: error
title: 报 Result Server transmission timeout（Result Server 数据传输超时）
tags: [error, result-server, reconstruction, memory-test, timeout, mtp]
related:
  - "[[report-window]]"
  - "[[apg-pattern-file]]"
sources:
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.08.01_Result_Server_transmission_timeout.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.01.10.16.07_Error__Result_Server_Transmission_Timeout.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.02_Generate_vectors_and_reconstruction_information.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.04.11_Reconstruction_information.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.04.11.01_Setting_up_the_generation_of_reconstruction_information.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.02.05.01_apgc_command_syntax.htm
  - 02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.03.01_Loading_bit_fail_maps_automatically.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 报 Result Server transmission timeout（Result Server 数据传输超时）

> 症状页：MTP 用 `.rec` 重建文件做 online reconstruction、遇到大量失败器件时，结果数据传输超时。

## 症状

种子文档把出现时机写成：

> With the reconstruction file type `.rec`, massively failing devices and using online reconstruction the following message can be displayed: `Error occurs during data transmission with Result Server`.

同一篇的 `Example` 段说明它显示在 report window，并给出「complete error text」：

```
Warning: error occurs during data transmission with Result Server.
The bitmap file generated may be incomplete.
Possible reason: the current Timeout setting is too short.
Please set RESULT_SERVER_TIMEOUT longer and try again.
```

文档事实：报错以 `Warning:` 开头，正文说生成的 bitmap 文件可能不完整，并提示超时设置过短。文档把它描述为测试执行/数据传输阶段的消息。

`02.12.01.10.16.07`（Release 2.1.1）以 `Error "Result Server Transmission Timeout"` 为标题记录了同一条消息，并回链到种子页；该页原文把 `reconstruction` 拼作 `reconstructrion`。

## 可能原因

- **文档给出的触发条件**：`reconstruction file type .rec` + `massively failing devices` + `using online reconstruction`（种子；`02.12.01.10.16.07` 同）。这是文档对「什么时候出现」的描述。
- **报错文本自带的可能原因**：`Possible reason: the current Timeout setting is too short.`（种子 `Example`）。这是文档中唯一明确写出的原因。
- **文档未覆盖**：为什么大量失败器件会使传输超过时限、`hsmresultsrv` 在链路中的角色、online reconstruction 的定义与开关，均未说明；也未把失败地址数量、bit map 体积、网络或磁盘状态列为原因。

## 排查步骤

文档未覆盖。种子没有给出任何确认顺序（例如确认 `.rec`、查看 Result Server 进程、核对当前超时值），而是直接进入解决步骤。文档唯一的「先做」动作是先结束 Result Server 进程，见下节。

## 解决 / 绕过

**第 0 步（文档要求先做）**：

> To solve this problem first make sure that the Result Server gets finished by killing the Result Server process (hsmresultsrv) manually.

文档只写了 `manually`，没有给出 `kill` 命令、进程确认方式或权限要求（文档未覆盖）。

**第 1 步：二选一**。文档原文：`Then there are two possible ways how to continue:`

1. **用 `-r2` 重新编译 pattern，然后重跑测试**：
   > Recompile the pattern with parameter `-r2` and re-run your test

   `02.12.03.04.11.01` 说明重建文件可在 MTL Compiler Control 里勾 `Generate Reconstruction File`，或在命令行使用 `-r1`/`-r2`/`-r3` 开关；种子这里指定的是 `-r2`。`02.12.03.02.05.01` 对 `-r2` 的定义是：创建 binary reconstruction file，`Using the -r2 option results in the fastest reconstruction speed, though compile times may be high.` 文档没有说明 `-r2` 为什么能避开本超时。

2. **调高超时值**：
   > Set a higher timeout value (for example 30 minutes instead of the default 7.5 minutes) by typing the command `export RESULT_SERVER_TIMEOUT=30`,restart SmarTest and re-run your test.

   对应命令：
   ```
   export RESULT_SERVER_TIMEOUT=30
   ```

   按文档，之后重启 SmarTest 并重跑测试。文档给出的默认值是 7.5 minutes，例子用 30；未说明变量单位、应在哪个 shell/终端输入、重启方式，也未说明该设置是否持久（文档未覆盖）。

## 适用边界

- 触发场景限定为：`.rec` 重建文件类型 + massively failing devices + online reconstruction（种子；`02.12.01.10.16.07`）。文档没有说其他场景也会出现。
- 版本：种子页属于 Memory Test Plus 7.10.2 文档集，页内没有 `Functional changes` 段，因此文档未写这条报错的引入版本。`02.12.01.10.16.07` 把它列在 Release 2.1.1 条目下（文档并未据此说「2.1.1 引入」）。
- 卡型/机台：文档未限定卡型，也未说明只适用于 HSM 或哪类系统。
- 超时值：默认 7.5 minutes，示例 30（种子）；文档只给这一个示例，未给上下限或计算方式。
- 报错后果：文档只说 `The bitmap file generated may be incomplete.`，未说明如何判断已生成 bitmap 是否可用。
- 术语不一致：种子写 `reconstruction file type .rec`；同文档集 `02.12.02.05.02` 与 `02.12.03.04.11` 写二进制重建文件名为 `<pattern-name>-EL7.apg.rec.so` / `.apg.rec.so`。两者是否指同一后缀，文档未说明，本页照引、不统一。

## 出处

- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.08.01_Result_Server_transmission_timeout.htm` —— 触发条件、结束 `hsmresultsrv` 的步骤、两条解决路径、完整报错文本及 report window 说明（种子）。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.01.10.16.07_Error__Result_Server_Transmission_Timeout.htm` —— Release 2.1.1 中的同一报错条目，回链种子页。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.02.05.02_Generate_vectors_and_reconstruction_information.htm` —— `-r1`/`-r2` 生成重建文件、文件名与 data macro 的关系。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.04.11_Reconstruction_information.htm` —— 重建信息的用途与 `.apg.rec.so` 文件名。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.04.11.01_Setting_up_the_generation_of_reconstruction_information.htm` —— `Generate Reconstruction File` 选项与 `-r1`/`-r2`/`-r3` 开关。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.03.02.05.01_apgc_command_syntax.htm` —— `-r2` 的官方定义（binary reconstruction file、最快重建速度、编译时间可能高）。
- `02_System_reference/02.12_Memory_Test_Plus_7.10.2/02.12.04.04.02.03.01_Loading_bit_fail_maps_automatically.htm` —— BFM Viewer 由 Result Server 通知新 bit fail map 并自动加载（结果传送的下游）。

## 相关

- [[report-window]] —— 报错文本显示在 report window（种子 `Example`）。
- [[apg-pattern-file]] —— pattern 的 data macro 是生成 reconstruction information 的前提（`02.12.02.05.02`）。
- `bfm-analysis-requires-loaded-bitmaps` —— Result Server 负责通知 BFM Viewer 新 bit fail map（`02.12.04.04.02.03.01`）；本页超时位于同一条结果传送链（**推断**，故不作 wikilink）。
