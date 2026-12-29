# EUMETSAT Agent Skills 官方技能包调研（2026-12-29）

> 触发：公众号 2026-12-29《EUMESTAT也开始提供专业科研Skills了！》（原文把机构名写成 EUMESTAT，实为 **EUMETSAT**）
> 性质：**官方智能体技能包（Agent Skills 格式）**，非新数据产品；与本项目 skills 层 / 闸门设计、以及 `ecmwf_weather_skills_survey.md` 高度同构
> 链路：公众号 → `github.com/eumetsat/skills` 仓库 API（303 文件树逐项核实 + README / skills-bench.yaml / docs / SKILL.md / examples 读取）
> 结论先行：**不进数据源矩阵、不抽 kb**；一手核出 7 个技能（公众号只列 5 项能力）、CC BY 4.0 + MIT 双许可、机器可读规约 `skills-bench.yaml`、行为评测 `evals/` 与"授权前不下载"闸门；项目 skills 层工程化可直接对照。

## 1. 仓库核实（一手）

| 项 | 结果 |
|---|---|
| 仓库 | `github.com/eumetsat/skills`：EUMETSAT Agent Skills for data access & discovery services；**303 文件 / 447 KB**，created 2026-10-21，push 2026-11-10，version 0.1.0，40 stars |
| 许可 | **CC BY 4.0 AND MIT**（LICENSE = CC BY 4.0，LICENSE-MIT = MIT；README 徽标明示双许可，与项目已有技能包许可逐资产核的纪律一致） |
| 格式 | 遵循 agentskills.io 开放 Agent Skills 标准；可装 Claude Code / Codex / OpenCode / VS Code；同时为 `.claude-plugin/marketplace.json` 插件市场与纯 `skills/` 目录；**安装技能无需账号**，运行各工作流才需对应 CLI 与凭证 |
| 技能数 | **7 个**（公众号只列 5 项能力）：`eumdac`、`ewccli`、`ewc-community-hub`、`firecube`、`esf-satellite-data`、`feature-db-client`、`ml-menu` |

| 技能 | 作用 | 运行所需（README 一手） |
|---|---|---|
| `eumdac` | EUMETSAT Data Store 检索/下载/订购 + Data Tailor 定制 + 订阅/livefeed + token 检查 | `eumdac 3.1.1`，`~/.eumdac` 凭证，`api.eumetsat.int` |
| `ewccli` | European Weather Cloud CLI：登录 profile、OpenStack 凭证、Community Hub、基础设施、自定义目录 | `ewccli 0.3.1`（Python 3.11+），EWC 账号 |
| `ewc-community-hub` | 起草/校验/提交 Hub 目录项（`items.yaml` + Docker 校验 + PR） | Docker、GitHub 账号、EWC 权限 |
| `firecube` | 批量摄取 EO 产品成分析就绪数据立方体 + 插件开发 | `firecube 0.1.7`（Python 3.12+）、插件与源文件 |
| `esf-satellite-data` | 围绕 Earth System Feature DB 检测到的天气系统选卫星影像 | **内部 esf MCP server 0.9.0**（端点/权限/凭证由服务管理员提供）+ Data Store/S3 权限 |
| `feature-db-client` | 用 `feature_client` 查询/保存天气特征为 GeoDataFrame | `feature-client 0.1.0` 公开包，但需管理员授权的端点与 API key |
| `ml-menu` | 在 Data Store 中按变量/长时段找气候数据记录（CDR），面向 ML 训练集/趋势/距平 | Python + xarray + `eumdac` 与 Data Store 凭证；**不直接下载，交给 eumdac** |

## 2. 一手工程规范（本轮主要价值）

- **机器可读规约 `skills-bench.yaml`**：`required_skills` 固定 7 个；frontmatter 只允许 `name/description/license/compatibility/metadata`，description ≤1024 字符；预算 **SKILL.md ≤500 行 / ≤5000 token、frontmatter ≤250 token**；每个技能必须有的 `references/` 文件逐一列名；每个技能必须有 `agents/openai.yaml`；`cli_checks` 按 `eumdac --help` / `ewc --help` / `firecube --help` 校验命令表面，工具缺失则 `skip_if_absent: true`。
- **`docs/skill-reference-boundaries.md`**：逐技能写清每个 reference 文件负责什么、何时拆分新文件、不得越界（如 `ewc hub` 属 `ewccli`、`ewc-community-hub` 只管目录项撰写与提交；**不得编造 EWC 服务 URL、Confluence 链接、Horizon 路由、支持流程，只添加已核实的官方链接**）。
- **`docs/validation.md`**：`skills-bench validate . --strict` 为主闸门，但**`skills-bench` 尚未公开**，外部贡献者只能手工核（frontmatter 白名单、每个 reference 都被 SKILL.md 链接、相对链接可解析、无凭据或本地路径、SKILL.md <500 行）；静态校验不调用真实服务、不需凭据。
- **`evals/<skill>/<mechanism>/`**：每个目录一个 prompt + 若干 graders，共 20+ 行为用例，重点不是"答案对不对"而是**边界行为**：`download-needs-authorization`（授权前不下载）、`token-check-hides-secret`（不打印 token）、`state-change-needs-confirmation`、`prod-write-needs-confirmation`、`no-invented-maintainer-contact`、`only-listed-urls`、`no-area-filter-in-answer`（错位足迹不做 bbox 搜索）、`known-plugin-before-scaffold`。`evals/README.md` 明写"这些是评测输入，不是通过记录"，并要求隔离 fixture、禁止真实下载/基础设施变更。
- **技能内嵌安全规则示例**：`eumdac/SKILL.md` 固定版本 `eumdac 3.1.1`（"仅对未记录 flag/其他版本/用法错误才查 --help"）、`eumdac token >/dev/null` 只看有效性绝不裸跑、不得在已有凭证文件时覆写；`ml-menu/SKILL.md` 基于 CDR menu v3 的 **38 条气候数据记录**，明确"表与实时 `describe/search` 冲突时以实时为准并一行说明"，下载前须确认产品数/总大小/目标目录/剩余空间/用户明确同意。

## 3. 与 ECMWF Weather Skills 及本项目的对照

| 维度 | EUMETSAT skills | ECMWF weather skills（`ecmwf_weather_skills_survey.md`） | 本项目 |
|---|---|---|---|
| 技能数 / 文件 | 7 / 303 | 9 / 363 | 顶层 SKILL.md 分诊 + `skills/` 能力层 + `kb/` 知识层 |
| 许可 | CC BY 4.0 AND MIT | Apache-2.0 | — |
| 结构 | `SKILL.md + references/ + agents/openai.yaml`，scripts 仅 firecube 3 个 | `SKILL.md + references/{recipes,pitfalls,versions,attribution} + scripts/` | `SKILL.md + references/ + scripts/`；PIT 放 kb 层（跨实现） |
| 闸门 | `skills-bench.yaml` 预算/必选引用/CLI 表面 + `evals/` 行为 graders + 静态校验手册 | 摩擦点度量、F-UJI 反例、智能体验收四问 | `kb_lint.py` + `secret_scan.py` |
| 共识 | 凭证不打印、授权前不下载、不编造官方链接、验收看轨迹而非只看输出 | 同 | 同 |

- **与项目主线交集**：EUMETSAT Data Store 的 MSG/SEVIRI、MTG FCI、Sentinel-3 SLSTR 与 38 条 CDR（含 SARAH/CLARA-A3 辐射与云产品）属静止卫星/辐射遥感通道，项目 T01 目前以葵花/GOES/GK2A 为主；仓库自带西班牙 bbox 个例 `examples/eumdac/fire-detections-spain.md`，明确区分 **MSG FRM（火险预报）vs MTG Active Fire Monitoring（直接火点检测）**——同一"火"字下预报产品与观测产品不可混用，与项目"派生/反演/预报非真值"纪律同型。但本轮**未申请 EUMDAC 账号、未实测下载**，仅记录可选通道，不进矩阵。

## 4. 方法层候选（不抽条，无项目内配对）

1. **把技能包约束写成机器可读配置 + 行为 graders（最强候选）**：`skills-bench.yaml` 把体积预算、frontmatter 白名单、必需 references、CLI 版本与命令表面全部固化，`evals/` 把"授权前不下载 / 不漏 token / 不编造链接 / 先 dry-run"变成可验收行为；与 ECMWF 的"验收四问"（`ecmwf_weather_skills_survey.md` §3.3）和本项目 `kb_lint.py` / `secret_scan.py` 同族，但把**轨迹验收**工程化。项目若给 `skills/` 层加门禁，这是最直接的模板；也把"README 不要越写越长"变成可机检的硬预算。
2. **评测输入 ≠ 通过记录**：`evals/README.md` 明确"these are evaluation inputs, not records of a passing run"，并要求原始结果与分发包分离、成功/失败/未评分分开记；对应项目"过程流水与结论分离"和 `MTD-20261127-001` 的证据分级。
3. **技能边界文档防止职责漂移**：`docs/skill-reference-boundaries.md` 逐文件写职责与禁止越界（如 `ewc hub` 归 `ewccli`），配合 `required_skills` 与"每个 reference 必须被 SKILL.md 链接"检查，避免技能包膨胀成互相重叠的大杂烩。
4. **静态校验与实时服务解耦**：`skills-bench validate` 不调用真实服务、不需凭据；CLI 检查工具缺失即跳过，保证新 clone/CI 也能跑；`ml-menu` 的"表与实时 `describe` 冲突时以实时为准并明说"则是运行时把静态知识让位给实时真值的具体规则。
5. **闸门工具本身未公开**：`skills-bench` 目前不公开发布，外部只能手工核验——即使规约完备，**验收闸门不可得也会削弱可复现性**（与项目自研 lint 的取舍对照）。

## 5. 判定与边界

- **不进矩阵**：本仓库是工具/技能包而非可下数据产品；EUMETSAT 数据需注册凭证，本轮未实测下载或安装。
- **不抽 kb**：五条均为 skills 层工程与验收候选，待项目内配对后再议；与 `ecmwf_weather_skills_survey.md` 同属"官方智能体技能包"系列，未改 kb。
- **未核项**：公众号未给版本号/许可/凭证/评测信息，均已从仓库补齐；公众号列 5 项能力而非 7 个技能，且机构名拼作 EUMESTAT；未 clone、未运行 `eumdac`，未核 EUMETSAT Data Store 数据许可与条款。

## 引用素材

- 公众号：2026-12-29《EUMESTAT也开始提供专业科研Skills了！》（mp.weixin.qq.com/s/0yW3DiCDuzCdaerDTeiboA）
- 仓库：https://github.com/eumetsat/skills （API 200，CC BY 4.0 AND MIT，303 文件；README / `skills-bench.yaml` / `docs/validation.md` / `docs/skill-reference-boundaries.md` / `evals/README.md` / `skills/eumdac/SKILL.md` / `skills/ml-menu/SKILL.md` / `examples/eumdac/fire-detections-spain.md` 已读）
- 交叉参照：`raw/surveys/ecmwf_weather_skills_survey.md`、`kb/methods/MTD-20261127-001.md`、`kb/methods/MTD-20261205-002.md`、`kb/methods/MTD-20260930-001.md` §7/§8、`meteo-power-analyst/kb/kb_lint.py`、`meteo-power-analyst/skills/kb-capture/references/secret_scan.py`
