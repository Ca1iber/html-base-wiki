# 建 concept 页 · 共用简报

你负责 `wiki/concepts/<slug>.md`。**格式样板**：先读 `wiki/concepts/equation-based-level-setup.md`，
照它的节名、原理写法和出处格式写。

## 1. 这个页面是干什么的

一个 concept = **「不理解它就会把配置写错」的原理**。

- **object 页**回答「这个东西是什么、语法/参数、怎么用」；
- **concept 页**回答「它背后的原理、模式、为什么必须这样做」。

`## 是什么` 一节组织的是**原理**，不是操作步骤。操作流程在 stage 页里。

**判据**：如果这个概念理解错了会导致配置写错，它就该有独立一页；否则一句话写进相关 object 页。
你的 slug 已经在建页计划里，说明计划认为它够格——**页里要把「错在哪」讲出来**。

## 2. 语料与工具

```bash
cd F:/master-dev/html-wiki/extract
python show.py <分类号>                # 打原文
python show.py <分类号> --grep 关键词   # 只看相关段
python objpack.py "<rel>"              # 定义文档 + 语法 + 入边
```

- 种子 rel 在 `wiki-plan.csv` 的 concept 行；它只是入口。
- 种子若是带 `Subtopics` 的索引页，**必须跟着子话题读**（`objpack.py` 的 `collect_syntax` 会跟 2 层），
  否则页面只剩一句总述。
- 原理优先取文档的 `Mode of operation`、`Application`、`Fundamental reading`、`Concepts of ...` 段。
- **raw 里的任何文件都不许改。你只读，只写自己的输出文件。**

## 3. 硬规矩

1. **必备节**（节名照抄）：
   ```
   ## 语法 / 参数     ← 只在概念有可直接引用的语法/参数时保留；没有就删掉整节
   ## 是什么
   ## 典型用法
   ## 和谁有关
   ## 版本
   ## 出处
   ```
   **不要**写 `## 报错条件`（那是 object 页的）。
2. **`## 是什么` 讲原理**：机制、为什么这样设计、错用会错在哪。不写「第一步点这里」。
3. **逐字引文**：关键定义句用引用块保留原文；中文解释另起。
4. **不许编。** 文档没写的因果、阈值、机台行为一律不写；没有材料就写「文档未覆盖」。
5. **区分三种话**：文档事实 / 推断 / 建议，页内标明。
6. **`sources:` 列实际读过的 rel**，至少含种子；每条都要能在 `docs.jsonl` 查到。
7. **`wikilink` 只链已存在的页**：`ls wiki/stages wiki/objects wiki/constraints wiki/mappings wiki/errors wiki/concepts`。
   不存在就用反引号写名字。不要链 `[[index-*]]` 之外的子索引。
8. **跨章重复投放**：同一篇文档的多个投放互链是假证据（`schema-pages.md` §9）。

## 4. 输出模板（节名照抄）

```markdown
---
type: concept
title: <人类可读标题（中文 + 英文术语）>
tags: [concept, <关键词>]
related:
  - "[[<已存在的页>]]"
sources:
  - <rel>
created: 2026-12-01
updated: 2026-12-01
verified: doc-only
---

# <标题>

> 一句「理解错会怎样」的引子。

## 语法 / 参数

（可选；没有就删掉这一节）

## 是什么

（原理、机制、为什么；逐字引文）

## 典型用法

（最小示例或典型配置顺序；没有就给一个可读的片段）

## 和谁有关

（只写有证据的关系，链接已存在的页）

## 版本

（引入/废弃版本；没有就写「文档未覆盖」）

## 出处

（逐条 rel + 一句话说明它提供了什么）
```

写进 `wiki/concepts/<slug>.md`。

## 5. 回报（你返回给我的正文，**不超过 15 行**）

```
## <slug>
写入了 wiki/concepts/<slug>.md
读了 N 篇，sources 列了 M 条
原理要点：<最多 3 条>
文档未覆盖：<列出，没有就写"无">
存疑/需要我定的：<最多 3 条，没有就写"无">
```

**不要把页面正文贴回来。**
