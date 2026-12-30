# 变更记录

遵循语义化版本：修 bug → patch，新增能力 → minor，改变契约 → major。

## v1.0.15 — 2026-12-31

影响面：memo-cardlink(SKILL.md, README.md, agents/openai.yaml, references/satellites.md, version.json)

### 变更

- OCR 支链更名 memo-mineruocr → memo-ocr，系列引用同步。
- 不改变互链与审计业务契约。

## v1.0.14 — 2026-12-23

影响面：memo-cardlink(SKILL.md, README.md, agents/openai.yaml, references/series-sync.md, references/satellites.md, scripts/check_updates.py, scripts/test_check_updates.py, version.json)

### 变更

- 对齐 MC4 合并后的系列同步与更新检查：识别并入 MC4 的 TXT、停用独立 TXT 入口。
- 更新清单/维护路由；不改变互链与审计业务契约。

## v1.0.12-beta — 2026-12-23

影响面：memo-cardlink(scripts/check_updates.py, scripts/test_check_updates.py, README.md, references/satellites.md)

### 变更

- 系列同步和新技能发现均跳过已并入 MC4 的 Memo-TXT，旧清单也不会重新推荐安装。
- 更新系列清单，TXT 容器和官网导入由墨卡大师统一负责。

## v1.0.11 — 2026-12-15

影响面：memo-cardlink(SKILL.md, README.md, agents/openai.yaml, scripts/cli.py, scripts/test_cli.py, version.json)

### 修复

- 允许 Card#ID 的 root_id 包含 `.`；修复带点号的 Markji 卡片 ID 被 CLI 拒绝的问题。
- 新增回归测试，保持单向/双向链接与审计契约不变。

## v1.0.10 — 2026-12-09

影响面：memo-cardlink(SKILL.md, README.md, agents/openai.yaml, references/series-sync.md, references/satellites.md, scripts/check_updates.py, scripts/test_check_updates.py, version.json)

### 变更

- 对齐系列同步框架：统一 S0 入口、更新检查与维护收尾路由。
- 不改变卡片互链与审计业务契约。

## v1.0.9 — 2026-12-06

影响面：memo-cardlink(SKILL.md, README.md, agents/openai.yaml, references/series-sync.md, references/satellites.md, scripts/check_updates.py, scripts/test_check_updates.py, version.json)

### 变更

- 统一 S0 系列同步入口到 `references/series-sync.md`。
- 新增只读更新检查 `scripts/check_updates.py` 与测试，候选不自动安装。
- 接入 `memo-maintenance` 收尾路由；只读排查与普通业务不触发发布。

## v1.0.7 — 2026-11-14

影响面：memo-cardlink(SKILL.md, CHANGELOG.md, references/card-link-formats.md)

### 改进

- 绿色小标签模板的分节标题与链接组标签改为由 AI 根据内容生成，不再固定写“考点直击/题目”。
- 增加填充规则：标题概括主题，标签说明链接用途；内容不确定时用“相关卡片”，不硬贴“考点/真题”。
- 用户给定标签时按用户标签，不自行改名。

## v1.0.6 — 2026-11-14

影响面：memo-cardlink(SKILL.md, CHANGELOG.md, references/card-link-formats.md)

### 文档

- 明确 `[Card#...]` 只负责跳转，没有强制视觉样式。
- 补充可选的绿色小标签版式：「考点直击 / 题目 + 编号链接」；说明这是 MemoCardest 内容模板，不由 CardLink 自动注入。
- 已有卡片优先保留原样式，不为了套模板重写整张卡。

## v1.0.5 — 2026-11-08

影响面：memo-cardlink(SKILL.md, README.md, CHANGELOG.md, references/cli-contract.md, scripts/cli.py, scripts/test_cli.py)

### 新增

- 增加稳定 CLI：`scripts/cli.py ref` 生成唯一 Card 引用，`check` 校验格式；不再允许临时手写 `[Card#...]` 或另建拼格式脚本。
- 增加 CLI 契约文档与 5 项格式测试；只读查询仍用 `scripts/cl_probe.py`。
- 网页深链与 Card 语法继续分开，避免把 URL 当引用写入正文。

## v1.0.4 — 2026-11-07

影响面：memo-cardlink(SKILL.md, README.md, CHANGELOG.md, references/card-link-formats.md)

### 新增

- 增加“链接格式速查”：正文跳转 `[Card#ID/<root_id>#显示文字]`、网页定位 `/deck/editor/<deckId>?cardId=<cardId>`、牌组入口 `/deck/<deckId>` 三种格式分开说明。
- 明确单向和双向的 Card 语法相同，区别只在修改哪张卡；正文必须用目标 `root_id`，网页深链使用网页 ID，两套 ID 不能换算。
- 补充常见错误：把 `card_id` 当 `root_id`、把网页深链当 Card 语法、把牌组链接当单卡链接。

### 验证

- 格式来自真实会话与用户导出的 1214 条网页卡片链接；未新增自动写入测试。

## v1.0.3 — 2026-11-04

影响面：memo-cardlink(技能名称、调用示例与系列引用) / memo-ankigo / memo-txt

- 将 Anki 迁移技能标识统一为 `memo-ankigo`，TXT 技能标识统一为 `memo-txt`，更新安装路径与系列引用。
- 本次仅调整命名与文档；Anki 历史迁移包格式保持兼容。

## v1.0.2 — 2026-11-03

影响面：memo-cardlink(README.md, references/satellites.md)

### 变更

- MEMO-CARDLINK: 系列清单更新为墨兰迪 Memo-Canvas。

## v1.0.1 — 2026-10-31

影响面：memo-cardlink(SKILL.md, scripts/secret_resolver.py, references/credentials.md, version.json)

### 修复

- 凭证读取不再只依赖进程环境变量：统一经 `secret_resolver.py` 读取进程环境、Windows 用户级环境、`%LOCALAPPDATA%\MaimemoSecrets` 与工作区 `.memo-secrets`，支持工作区沙箱。

## v1.0.0 — 2026-10-30

影响面：memo-cardlink(SKILL.md, README.md, CHANGELOG.md, version.json, references/workflow.md) / 6 个 Memo 仓库(README.md, references/satellites.md)

### 新增

- 首次发布「卡跳跳 Memo-CardLink」，由 Memo-Link 更名并独立建仓。
- 单向 A → B、双向 A ↔ B 与引用审计/修复三种模式。
- API 回读、客户端渲染、实际点击三层验证，明确区分未验证项。

### 变更

- 移除对已退役 `memo-api` 技能的硬依赖；改为直接核对当前官方 MaiMemo OpenAPI。
