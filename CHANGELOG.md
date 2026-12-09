# 更新日志

本项目遵循 [SemVer](https://semver.org/lang/zh-CN/)；记录格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

## [Unreleased]

### 新增

- `scripts/check_markdown_links.py`、`check_env_example.py`、`check_version_consistency.py`：文档死链、`.env.example` 变量覆盖、版本号一致性检查，CI 中与 ruff/mypy 一起跑。
- `CONTRIBUTING.md`、`SECURITY.md`、`.editorconfig`。
- `tests/test_doc_tools.py`：5 个负向用例，保证检查脚本本身能抓到问题。
- `--json`：把机器可读摘要输出到 stdout（日志走 stderr，可直接 `| jq` / `> out.json`）；`--json-out PATH` 同时落盘。摘要含 `tool_version`、`input.sha256`、`input.rows`、`summary`、`parse_errors`、`quality_issues`、`execution_time`。
- 「对账明细」「异常数据」的金额与比例改为真正的数值单元格（金额 `#,##0.00`、比例 `0.00%`），可直接筛选、求和。
- `scripts/benchmark.py`：1 万/10 万行端到端耗时与峰值内存基准，可复现。
- `tests/test_perf_smoke.py`：1000 行性能 smoke，拦截数量级回退。
- `.xls` 缺少 `xlrd` 时给出安装或另存为 `.xlsx` 的提示，不再抛原始 `ImportError`。
- `.github/dependabot.yml`：每周检查 pip 依赖与 GitHub Actions 更新，自动开 PR。
- `.github/workflows/release.yml`：tag `v*` 触发，从实际安装环境生成 CycloneDX SBOM 并作为 release asset 上传；手动触发只产出 artifact。
- `.github/CODEOWNERS`：全部路径指派给 `@oiopuppy`。
- `tests/test_calculator_properties.py`：hypothesis 属性测试（赔付非负、两位小数、公式恒等、比例单调、负数/越界比例被拒）。
- `tests/test_main.py` 新增退出码矩阵：异常类型 → 1/2/3/9/99。
- 校验问题定位到字段：一行里的多个问题全部收集（空值/格式/范围/精度/跨字段），不再只报第一个；「数据质量问题」增加 `问题代码` 列，字段列显示真实列名而不是「综合」。
- 跨行一致性检查：重复保单号（列出该组全部行号与金额合计）、同一保单号对应多个客户名；摘要新增「重复保单组数」；重复行照常参与对账。
- `--manifest PATH`：输出 JSON 审计清单（输入文件 SHA256、字节数、行数、工具版本、Python 版本与关键配置）；报告「审计摘要」sheet 与 `logs/audit_trail.log` 的 `AUDIT_COMPLETE` 事件同步记录输入哈希与版本。
- `tests/test_manifest.py`：6 个用例，覆盖改 1 字节哈希变化、清单可复现、无敏感字段、`--manifest` 落盘、报告与日志含哈希。
- 容差可配：绝对容差 + 相对容差（默认 `max(0.01 元, 报案金额 × 0.1%)`），`INSURANCE_TOLERANCE_ABSOLUTE` / `INSURANCE_TOLERANCE_RATIO`。
- 差异分级：明细新增「差异级别」列（一致 / 轻微 / 一般 / 重大），摘要与 JSON 增加各级计数，重大/一般/轻微分别红/橙/黄着色。
- 报告可读性：四个 sheet 冻结首行、自动筛选、横向打印并重复标题行；「差异金额」按阈值加条件格式；状态列居中。
- `--fail-on=any|material|parse-error|none`：闸门策略，默认 `any` 与 v2.0.0 行为一致。
- 表头别名映射：`保单编号`/`赔款金额`/`给付比例` 等常见写法归一成标准列名，自动清理 BOM、全角空格与首尾空格；缺列报错同时给出已识别列与期望列名。
- 标准台账模板 `data/templates/标准台账模板.xlsx`，表头与 `REQUIRED_COLUMNS` 一致并有测试守护。
- 读取层支持 `.csv` / `.tsv` / `.txt`，自动探测 UTF-8 / UTF-8 BOM / GB18030 编码与分隔符；Excel 支持按名字或序号指定 sheet，sheet 不存在时报错并列出可用 sheet。
- 映射 profile（`DATA_PROFILE` 指向的 JSON）：声明「标准字段 → 源列名」、主键、时间轴、日期格式、金额单位（元/万元）、sheet、编码与跳过行数，客户原始表不改列名即可跑；profile 引用的源列不存在时报错写明列名、表头行号与文件实际列名。
- 标准模型 v2 扩展 9 个可选字段：`赔案号`、`被保险人`、`保额`、`案件状态`、`收款账号哈希`、`报案日期`、`受理日期`、`核定日期`、`支付日期`。
- 读取层 CLI：`python -m insurance_audit.data.reader`，支持 `--print-template`（6 列 / `--full` 15 列 / `--format csv` / 按 profile 出客户列名）、`--init-profile`（按实际表头猜 profile 草稿）、`--inspect`（看编码、分隔符、列名、行数）。
- `tests/test_reader_formats.py`：41 个用例覆盖 CSV、多 sheet、profile、模板与 CLI，含大文件全量读取与「模板填完回读」回归。
- 多源对账引擎 `audit/crosscheck.py`：台账 ↔ 支付流水按主键匹配（默认 `保单号 + 赔案号`，可用 `keys` 或 profile 覆盖），产出 `matched` / `amount_diff` / `ledger_only`（只记未付）/ `payment_only`（账外赔付）/ `status_diff` 五类结果；一对多、多对一、多对多合并成一组并标 `匹配类型`；每条结果带左右源行号。
- `CrossCheckSummary` 汇总：两侧笔数与金额、各类分组计数、恒等式 `Σ台账 == Σ流水 + Σ差异` 与 `identity_gap`（全 Decimal，不过 float）；空主键、金额不可用、重复主键进 `issues` 并标原因，不抛异常。
- `tests/test_crosscheck.py`：80 个用例，覆盖四类结果定位、恒等式精确相等（两侧独立求和，漏行能真的报不成立）、一对多/多对一/多对多、脏数据、状态差（两侧共用一个词表，双向 + 流水待支付 + 台账待支付流水已成功 + 退票重付以最终状态为准）、未收录的状态写法报 `—` 并告警、主键归一（前导零/长数字/Float64 空值列/文本 `12345.0`/`Timestamp` 与文本日期）、行号按索引、分隔符不串列、组内先后按 profile 的 `timeline` 而非导出顺序（没配 timeline 且组内多笔时告警，timeline 部分为空时同样告警）、重复列名抛 `DAT-0103`（含状态列重名）、金额写法归一（千分位与小数逗号分开，`1.234,56` 不再读成 1.23456）、相对容差按金额绝对值、零容差下金额相同仍判一致、同额才报重复（并报出重复那笔的金额、笔数与行号）、状态一侧空白时不给结论、状态列缺失时告警、缺列报错点明哪一侧、主键与容差可配、输出列契约、mock 数据两表联调。

### 变更

- CI 增加 `permissions: contents: read` 与 `concurrency`（同分支新推送取消旧流水线）；去掉 `paths-ignore`，纯文档提交也跑链接与模板检查。
- CI 的 security job 增加 `pip-audit -r requirements.txt --strict`；第三方 action 固定到 commit SHA。
- `main` / `develop` 启用分支保护：5 个 CI 检查必须全绿（strict）、禁止 force push、禁止删除。
- `AuditSummary.execution_time` 现在记录对账阶段耗时（例如 `0.01s`），不再恒为空。
- 删除只有测试在用的 `batch_calculate`，赔付公式只保留 `calculate_payout` 一处实现。
- 性能实测（`scripts/benchmark.py`，tracemalloc 开启）：1 万行端到端 9.8 秒 / 峰值 48 MB；10 万行 90.7 秒 / 460 MB。
- CI 测试增加 `--cov-fail-under=85`，覆盖率低于 85% 直接失败。
- 移除从未使用的 `pytest-mock` 与冗余的 `coverage`（由 `pytest-cov` 带入）。

### 测试

- 用例总数 58 → 63 → 65 → 68 → 77 → 83 → 89 → 105 → 106 → 110 → 136 → 147 → 158 → 186 → 198 → 201 → 205 → 209 → 210 → 217 → 224 → 238；覆盖率 91%。

## [2.0.0] - 2026-11-10

v2 是对 v1 的重写：把「能跑」变成「结论可信、失败可见、能在真实环境跑」。命令行接口、配置项、报告结构相对 v1 均不兼容。

### 新增

- `--input` / `--output` 参数，不再只能读项目根下的固定文件；`--help` 在只读环境可用。
- 报告第 4 个 sheet「数据质量问题」：字段级问题（小数位、比例越界、保单号格式、实际赔付异常）逐条列出，不阻断对账。
- `AuditSummary` 新增 `source_records`（读取总行数）、`parse_error_records`、`parse_errors`（行号/保单号/原因），满足恒等式 `读取总行数 = 成功解析 + 无法解析`。
- `PROJECT_ROOT` 环境变量，容器内可显式指定项目根。
- `setup_logging()` / `get_audit_logger()`：日志配置与实例获取分离，导入包不再产生文件副作用。
- `auto_adjust_column_width()` 供所有 Excel 输出复用。
- 测试从 0 增至 58 个用例，覆盖率 87%。

### 变更

- 金额计算全程 `Decimal`，`ROUND_HALF_UP` 保留两位；对账容差 `0.01`。
- 退出码语义固定：`0` 正常 / `1` 审计问题 / `2` 系统错误 / `3` 安全错误 / `9` 业务错误 / `99` 未捕获异常。
- `claim_record` 模型层只做字段级校验；跨字段规则（实际赔付 > 报案金额等）改为质量问题提示。
- `run_audit()` 改为调用 `AuditEngine`，删除重复的编排逻辑；赔付公式只保留 `core/calculator.py` 一份实现。
- `generate_mock_data()` 默认写入配置的输入路径（不再落到当前工作目录），并默认注入约 10% 的差异行，`seed` 可复现。
- `pyproject.toml` 统一 ruff / mypy / pytest 配置，删除 `pytest.ini`；`ruff.target-version` 为 `py39`，`mypy.python_version` 为 `3.10`。
- CI 测试矩阵为 Python `3.9` 与 `3.12`；lint job 安装完整依赖（否则 `pydantic` 缺失导致 mypy 假阳性）。

### 修复

- 解析失败的行不再被 `continue` 静默丢弃：保留在明细、计入「无法解析」、不一致率分母里混入脏数据。
- `main()` 环境检查失败时提前 `return` 导致进程退出码恒为 `0`（流水线永远绿）。
- 从非项目目录运行时，mock 生成位置与审计读取位置不一致，导致读到旧数据或报「文件不存在」。
- 中文 Windows（GBK）控制台输出 `¥`（U+00A5）抛 `UnicodeEncodeError`；日志正文混入 ANSI 转义序列。
- 模块导入即创建 `logs/audit_trail.log`，只读目录/容器挂载下启动崩溃；文件不可写时改为降级为仅控制台。
- Docker 内 `parents[3]` 指向 Python 安装目录，配置/日志/报告路径全部跑偏；健康检查只 `import insurance_audit`，查不出启动崩溃。
- `ruff` 81 个错误、`ruff format` 13 个文件、`mypy --strict` 16 个错误清零。
- 删除 `json_encoders`（Pydantic v2.13 弃用），消除 5 条弃用警告。

### 删除

- `pytest.ini`（与 `pyproject.toml` 冲突）。
- `prod` 依赖组中的 `gunicorn`、`supervisor`（本项目是 CLI，无常驻服务）。
- `secret_key` / `data_encryption_enabled` 配置项（从未有实现，留着误导人）。
- `docs/ARCHITECTURE.md`（内容并入 `docs/02-架构与设计.md`，原文件的模块清单不实）。
- `sample_claim_data.xlsx` 取消版本跟踪（生成物不入库）。

## [1.0.0] - 早期

首个可用版本：读取 Excel、按 `(报案金额 - 免赔额) × 赔付比例` 重算、输出单 sheet 报告。实现细节见 git 历史。
