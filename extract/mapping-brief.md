# 建 mapping 页 · 共用简报

你负责**一个** `mapping-<stage>.md`。这份简报是全部 mapping 页共用的规矩，逐条照做。
**格式样板**：先读 `wiki/mappings/mapping-project.md`，照它的节名、表格列和证据分档方式写。

## 1. 这个页面是干什么的

一张**跨层对照表**：同一件事在

- **GUI 操作**
- **产物文件**
- **L1 命令**（firmware / setup command）
- **L2 API**（C++ Test Method API）
- **L3 接口**（TPI / HVM / Test Suite Control / 命令行工具）

上分别怎么表达。

**只写对应关系，不重写单层细节。** 单层细节在对应的 stage 页里；本页用 `[[<stage>]]` 指过去。

## 2. 语料与工具

```bash
cd F:/master-dev/html-wiki/extract
python show.py <分类号>                # 打原文（HTML 抽取后的正文）
python show.py <分类号> --grep 关键词   # 只看相关段
python objpack.py "<rel>"              # 定义文档 + 语法 + 入边
```

- 你的 stage 页：`F:/master-dev/html-wiki/wiki/stages/<stage>.md`——先通读，它是本阶段的对象/命令/文件清单。
- 你的种子 rel 在 `wiki-plan.csv` 的 `mapping-<stage>` 行；它只是入口，不是全部 sources。
- `docs.jsonl` / `edges.jsonl` / `sections.jsonl` / `hubs.csv` 都可以查。
- **raw 里的任何文件都不许改。你只读，只写自己那一个输出文件。**

## 3. 硬规矩

1. **六列**：`目的 | GUI 操作 | 文件 | L1 命令 | L2 API | L3 接口`。一格一项，不合并层。
2. **`?` 与 `—` 不混用。**
   - `?` = 本页没找到证据；
   - `—` = 这一层**不存在**这个对应物，必须给得出理由。
   拿不准就写 `?`。**不要把「没找到」写成 `—`。**
3. **每格都要标证据档**：另起一张同样行列的矩阵，填 `①` / `②` / `③`。
   - `①` 文档明说对应——正文里要有一句逐字引文；
   - `②` 只能靠文档之间的链接——要写清链接只证明「该去看那一篇」，不证明等价；
   - `③` 只有单侧材料——对面写 `?`。
4. **②档先剔跨章重复投放。** 同一篇文档的多个投放互链是假证据（`schema-pages.md` §9）。
5. **每一行都要能回到原文。** ①的引文放正文并带 rel；`sources:` 列实际读过的 rel（至少含种子）。
6. **区分三种话**：文档事实 / 推断 / 建议。没有材料就写「文档未覆盖」，不许编。
7. **不许据文档推断机台行为**；`verified` 一律 `doc-only`。
8. **wikilink 只许链已存在的页**：`[[<stage>]]` 与 `[[mapping-project]]`（样板页）。
   不要链其它 `mapping-*`——它们可能还没建，链了就是悬空目标。

## 4. 输出模板（节名照抄）

```markdown
---
type: mapping
title: <阶段中文名> — 跨层映射
tags: [mapping, <stage>]
layer: n/a
stage: <stage>
related:
  - "[[<stage>]]"
sources:
  - <rel>
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# <阶段中文名> — 跨层映射

> 一句范围说明：本页只列对应关系，单层细节去 [[<stage>]]。

## 对照表
（六列表）

## 证据分档（逐格）
（同样行、五列 ①/②/③ 的矩阵 + 一句总说明）

## ① 文档明说对应
（逐条：对应什么 + 逐字引文 + rel）

## ② 文档之间有链接
（有就写；没有就写「本页没有只用②支撑的格子」并说明哪些链接只作旁证）

## ③ 只有单侧材料的格子
（逐条列 `?` 的原因——是「文档没写」还是「本次没找到」）

## 相关
- 单层细节：[[<stage>]]
```

**若本阶段有「参数名 ↔ GUI 字段 ↔ 命令参数」这类逐项表**（如 project 的 `.technology` 27 项），
再加一节 `## 参数级对应`，按「有没有 L1 对应」分组，**所有参数名都要出现**，不要只举例。

写进 `wiki/mappings/mapping-<stage>.md`。

## 5. 回报（你返回给我的正文，**不超过 15 行**）

```
## <slug>
写入了 wiki/mappings/<slug>.md
读了 N 篇，sources 列了 M 条
对照表 X 行；① a 格 / ② b 格 / ③ c 格
未覆盖的层：<列出，没有就写"无">
存疑/需要我定的：<最多 3 条，没有就写"无">
```

**不要把页面正文贴回来。**
