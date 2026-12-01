# 建 constraint 页 · 共用简报

你负责**一个** constraint 页。这份简报是全部 constraint 页共用的规矩，逐条照做。

## 1. 这个页面是干什么的

一条 constraint = **「做 A 之前必须先满足 B」**。

它回答的不是「这个东西怎么用」（那是 object 页），而是：

- 这一步之前，什么状态必须先成立？
- 哪两个东西必须一致？
- 违反了会出什么错？

**agent 最需要它的地方**：按流程发命令时，先知道会不会撞上「sequencer 不是 OFF」「集合还没定义」这类卡点。

## 2. 语料在哪

```
F:\master-dev\dorm-wsl-sytest\tdc-html\raw\<topicid>.htm
```

分类号不在文件名里，统一用 `show.py` 按分类号读。

**铁律：raw 里的任何文件都不许改。你只读，只写自己那一个输出文件。**

## 3. 工具

```bash
cd F:/master-dev/html-wiki/extract
python show.py <分类号>              # 打原文
python objpack.py "<rel>"            # 定义文档 + 语法 + 入边
```

- `docs.jsonl` / `edges.jsonl` / `sections.jsonl` / `hubs.csv` 都可以查。
- 每条约束的 `rel` 在 `wiki-plan.csv` 对应行里。

## 4. 硬规矩

1. **不许漏。** 源里属于这条约束的条件、例外、违反后果，页面上至少要有「名字 + 一句话 + 出处」。
2. **不许凭印象写。** 每条断言必须能回到原文；写进 frontmatter 的 `sources:`。
3. **区分三种话**：**文档事实** / **推断** / **建议**，页内必须标。
4. **没有材料就写「文档未覆盖」**，不许编。
5. **不许据文档推断机台行为**；`verified` 一律 `doc-only`。

## 5. 输出模板（照抄节名，不许改、不许省）

```markdown
---
type: constraint
title: <人类可读标题>
layer: <L1 | L2 | L3 | file | gui | n/a>
stage: <project | pin | level | timing | pattern | testmethod | testflow | run | results>
tags: []
related: []
sources: []
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# <标题>

## 约束是什么
## 在什么条件下成立
## 违反了会怎样
## 出处
## 相关约束
```

写进 `wiki/constraints/<slug>.md`。

## 6. 各节怎么写

- **约束是什么** — 一句话说清 A 和 B，以及条件。**必须出现「第二个东西」。**
  - 例：「使用 `DFPN` 之前，sequencer 状态必须是 OFF（状态由 `SQST` 控制）。」
- **在什么条件下成立** — 适用范围：哪些命令/API/卡型/版本；有没有例外；是顺序前置、状态前提、一致匹配还是位置归属。
- **违反了会怎样** — 文档写明的报错、失败、数据失效；**没有写明就写「文档未覆盖」**。
- **出处** — 列出你实际读过的 rel（至少主源）。
- **相关约束** — 只写有证据的关系；用 `[[slug]]` 链接已存在的 constraint 页，其余用反引号。

## 7. 回报（你返回给我的正文，**不超过 15 行**）

```
## <slug>
写入了 wiki/constraints/<slug>.md
读了 N 篇，sources 列了 M 条
未覆盖的小节：<列出，没有就写"无">
存疑/需要我定的：<最多 3 条，没有就写"无">
```

**不要把页面正文贴回来。**
