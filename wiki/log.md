# 建库日志

## [2026-11-12] ingest | 抽取层完成
- 建立 `extract/extract_html.py` 与 `extract/show.py`
- 产出 docs / edges / sections / failures / hubs 五张表
- wiki 页面尚未生成

## [2026-11-12] ingest | 九个 stage 页完成
- 按 `schema-pages.md` §2.1 生成 project / pin / level / timing / pattern / testmethod / testflow / run / results
- 全部 10/10 节；sources 全部可追溯；wikilink 仅指向九页
- 合计 543,649 字符；命令子树逐条覆盖
- 非命令子树按「章结构 + 篇名 + 分类号」覆盖

## [2026-11-12] lint | 九个 stage 页
- `check_pages.py`：第一/二/三/五/八/九/十四甲/十五类
- 全部通过；无悬空链接、无骨架占位符

## [2026-12-01] ingest | 对象页与约束页补完
- 对象页 289 个：211 个核心页补完散文，78 个长尾留骨架（低于建页门槛，决定不补）
- 约束页 36 个：原有 14 条 + 新筛 T1 22 条；T2/T3 未建
- `check_pages.py` 增加对象页节/frontmatter/sources 与对象索引覆盖检查，全部通过

## [2026-12-01] lint | 建「已知缺口」页
- 新增 `wiki/gaps.md`，`index.md` 末节加一条指针；`schema-pages.md` §6 补格式
- 记录页面未建 / 约束只到 T1 / 抽取失败 / 未上机验证 / 检查器未覆盖五类缺口
