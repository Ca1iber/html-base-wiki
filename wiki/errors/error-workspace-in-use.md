---
type: error
title: 启动报 Workspace in use 或 No locks available
tags: [error, workspace, startup, nfs, file-lock]
related:
  - "[[project]]"
sources:
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.04.02_Warnings_and_error_messages_when_starting_SmarTest.htm
  - 01_Getting_started/01.01_SmarTest_Work_Center/01.01.04_SmarTest_workspaces.htm
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# 启动报 Workspace in use 或 No locks available

> 症状页：启动 SmarTest、选中一个 workspace 时打不开。先按报错原文对号，再看原因。

## 症状

`01.01.04.02` 的 `Error Messages` 表并列两条：

```
Workspace in use, choose a different one.
```

```
java.io.IOException: No locks available
```

两条都发生在启动/选择 workspace 阶段；文档把它们的 Solution 写成同一套。

## 可能原因

- **另一个用户正在使用同一个 workspace**（`01.01.04.02` 的 Solution 第一句）：
  > Check if another user is working in the specified workspace.
- **同一用户同时开了两次同一个 workspace**。`01.01.04` 写明：
  > A workspace cannot be shared among different users and cannot be used twice by the same user at the same time. Every user has to maintain his/her own workspace. If you need to run several SmarTest sessions in parallel, use different workspace names.
- **NFS 挂载的 home 目录不允许 file locks**（`01.01.04.02` 的 Solution 第二句）：
  > Check with your system administrator that on NFS mounted home directories file locks are allowed.

## 排查步骤

1. **先确认有没有别人用**：文档要求检查 specified workspace 是否有另一个用户在用（`01.01.04.02`）。
2. **再确认锁机制**：找系统管理员确认 NFS mounted home 上的 file locks 是否被允许（`01.01.04.02`）。
3. **确认是不是自己开了两个 session**：同一 workspace 不能被同一用户同时用两次；并行 session 要用不同的 workspace 名（`01.01.04`）。

## 解决 / 绕过

- 若有其他用户在用：换一个 workspace，或等对方释放（`01.01.04.02` 的报错文本 `choose a different one` 就是这个意思）。
- 若 NFS 不允许 file locks：**把 workspace 建到 `/var/...` 下**（`01.01.04.02` 的 Solution 原文）：
  > If file locks are not allowed, create your workspace under /var/....
- 若自己要并行开多个 SmarTest session：用不同的 workspace 名（`01.01.04`）。

## 适用边界

- 文档的 `Functional changes` 写 `Introduced before SmarTest 6.3.2`（`01.01.04.02`）；本 wiki 面向 7.10.3，两条报错都在适用范围内。
- 文档没有给出「等锁超时」或「强制解锁」的入口；本页不编造这类操作。
- 同一篇文档开头还有一条 **Warning**（不是 Error）：启动时发现 device 引用的 test method projects 未导入，会提示点 `Import missing projects into workspace`。它不属于本页两条报错，见 [[project]] 的常见错误表。

## 出处

- `01_Getting_started/01.01_SmarTest_Work_Center/01.01.04.02_Warnings_and_error_messages_when_starting_SmarTest.htm` —— 两条报错原文与 Solution。
- `01_Getting_started/01.01_SmarTest_Work_Center/01.01.04_SmarTest_workspaces.htm` —— workspace 不能被共用/同时开两次、并行 session 用不同名字。

## 相关

- workspace 的建立、目录位置与启动流程：[[project]]
- 跨层对应（GUI workspace 对话框 ↔ 目录）：[[mapping-project]]
