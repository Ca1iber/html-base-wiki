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

## [2026-12-01] ingest | 9 个 mapping 页完成
- `mapping-project` 为格式样板；其余 8 页按同一六列表 + 逐格①/②/③矩阵铺开
- 每页 `?` 与 `—` 不混用；①档均带逐字引文；②档先剔跨章重复投放
- `check_pages.py` 新增映射页检查（六列表头 / 五节 / frontmatter / sources / 链接）
- 顺手修正 [[testflow]]：补 `ExecTestflow`（`02.09.01.10.03.02.02.22`），原「未找到异步执行清单」改为事实记录
- `wiki-plan.csv` 的 9 行 mapping 置 `done`

## [2026-12-01] ingest | 6 个 error 排错页完成
- 覆盖 workspace 占用、model file 被拒、FlexLM 错误码、Result Server 超时、Data Queue Empty、Utility 电源未启用
- 症状先行；报错原文逐字保留（含 `erroroccurs` 这类原文连写）；原因/排查/修复分开，缺材料写「文档未覆盖」
- `check_pages.py` 新增排错页检查（症状第一节 / 七节 / frontmatter / sources / 链接）
- `wiki-plan.csv` 的 6 行 error 置 `done`

## [2026-12-01] ingest | 33 个 concept 页完成
- 分四批：DUT 板/pin 9 页、工程结构与命令组织 8 页、testmethod/SmartRDI 8 页、results/数据日志 8 页
- 一律「原理优先」：`## 是什么` 讲机制与错用后果，不写操作步骤；`## 报错条件` 不进 concept 页
- 文档矛盾按「并列记录、不选边」处理（默认值、版本号、适用范围等），推断均标「推断」
- `check_pages.py` 新增概念页检查（五节 / frontmatter / sources / 链接）
- `wiki-plan.csv` 33 行 concept 置 `done`；`flag` 的 object 重复行由 concept 页覆盖
- 页面层至此只剩 78 个 object 长尾骨架（决定不补）与 version 页（语料单版本，未建）
