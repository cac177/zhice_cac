# 完成进度报告 — 魏慧妍 · Sprint 4

- 分支：`feature/sprint4-wei-huiyan`（同步分支 `zhice_cac`）
- 提交身份：CAC177 `<211296006+cac177@users.noreply.github.com>`
- 生成时间：2026-12-01
- 范围：Sprint 4 中魏慧妍负责的两项任务

## 一、US-07.2 pytest 校验拦截（语法 / 引用 / 空断言）+ 审核流复用

任务原文：「我希望有问题的用例被拦截，修改后需重新审核」｜12 P1｜AC-15（原校验与审核流两条合并）

| 子项 | 状态 | 说明 |
| --- | --- | --- |
| 语法错误拦截 | 已完成 | `ast.parse` 捕获 SyntaxError，报告行号/列号/原因 |
| 错误引用拦截 | 已完成 | AST 遍历检测 Load 上下文未定义名；内置名/参数/赋值/import/函数类定义自动白名单 |
| 未声明模板变量拦截 | 已完成 | 检测字符串中的 `{{var}}`，未声明则拦截 |
| 空断言拦截 | 已完成 | 无 assert、`assert True`/`assert 1`/常量比较均判定为空断言 |
| 不静默丢弃 | 已完成 | 多个问题同时收集，结构化返回 `ValidationIssue` 列表 |
| 审核门禁（有问题被拦截） | 已完成 | `baseline_gate` 输出 pass/block 决策 + 问题编码；`evaluate_pytest_baseline` 写审计留痕 |
| 审核流复用接口 | 已完成 | `POST /api/v1/pytest/baseline-gate`（需登录）；`POST /api/v1/pytest/validate`（纯校验、免登录） |
| 修改后需重新审核 | 复用现有机制 | 现有 `edit_version` 已将 confirmed 版本编辑后置为 `pending_review`（service.py:389），既有测试 `test_reimport_marks_confirmed_cases_pending_review_and_blocks_execution` 覆盖；本次未改动该状态机 |
| 单元测试 | 已完成 | `tests/test_pytest_validation.py` 17 项，全部通过 |

**实现文件**：
- `zhitest/backend/app/modules/testing/pytest_validator.py`（校验器 + 门禁，纯标准库）
- `zhitest/backend/app/modules/testing/service.py`（`evaluate_pytest_baseline` 审计留痕）
- `zhitest/backend/app/api/v1/testing.py`（两个校验端点）
- `zhitest/backend/tests/test_pytest_validation.py`（17 项测试）

## 二、技术使能：验收资产 — 固定验收资产准备

任务原文（Sprint 表）：「API 样例、Python 样例、故障样例、权限样例」｜10 P1｜需求 §12.3

| 类别 | 状态 | 文件 |
| --- | --- | --- |
| API 样例 | 已完成 | `test_assets/api/contract_v1.json`、`contract_v2.json` |
| Python 样例 | 已完成 | `test_assets/python/source.zip`（含 `src/discount.py` + 排除项 `.env`/`.venv`） |
| 故障样例 | 已完成 | `test_assets/fault/`：坏引用、不支持结构、Swagger2、缺失接口、路径穿越 ZIP、软链接 ZIP |
| 验收样例 | 已完成 | `test_assets/README.md` 清单 + 根目录 `test_assets.py` 可执行验收入口 |
| 样例一致性 | 已校验 | 全部由 `test_assets.py` 原始常量导出；6 个 JSON 可解析、3 个 ZIP 结构正确 |

## 三、验证情况（如实标注）

- 已完成：17 项 pytest 单元测试通过；改动文件语法编译（`py_compile`）通过；JSON/ZIP 资产结构校验通过。
- **未能执行**：完整集成测试（需 Postgres，`127.0.0.1:5432` 未开放，本机也无 Docker）。因此：
  - API 端点的运行时行为未做端到端验证；
  - 数据库迁移未涉及（本次方案未改表结构，故不需要迁移）。
- 结论：核心校验逻辑与门禁决策已验证；API 层与数据库交互部分留待具备 Postgres 的环境集成测试。

## 四、事实说明（未夸大）

1. AC-15 为任务表原文关联编号；截图/描述中出现的 AC-16/AC-17 实际归属 US-08（隔离执行），不属于本任务范围，未声称覆盖。
2. 需求 §12.3 与 AC 定义原文不在仓库（见 `docs/missing-originals.md`），本报告依据任务表描述与现有代码整理，不声称"已按原文逐条验收通过"。
3. Sprint 表写「权限样例」，任务描述写「验收样例」，命名差异已在 `test_assets/README.md` 记录；权限/越权类断言保留在 `test_assets.py` 验收入口。
4. 上游 `duyiil/test` 的 revert 提交（PR #12）撤销了此前合入的 Sprint2 文档与 8 项修复；本次同步上游带入了该 revert，属团队既有决定，非本任务引入。
