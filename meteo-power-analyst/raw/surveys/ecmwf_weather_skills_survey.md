# ECMWF Weather Skills：官方为 AI 智能体写的取数技能包调研（2026-12-06）

> 触发：公众号"ControlRun" 2026-12-06《从提问到画图：ECMWF 做了 9 个 Weather Skills》，转述 ECMWF Focus 长文
> 性质：**官方智能体技能包 + 取数摩擦度量方法**；与项目自身架构（SKILL 分诊 + skills 层 + kb 层）高度同构，且附带一条对本项目直接有用的数据通道
> 链路：公众号 → ECMWF Focus 原文（2026-12-03，已核对）→ GitHub 仓库（API 核实 + 文件级读取）→ EDR 无 key 点序列实测（本机）
> 结论先行：**仓库真实开放（Apache-2.0，9 个技能）；方法层四条候选（摩擦点度量 / F-UJI 反例 / 智能体验收四问 / 结构对照）本次不抽条；附带实测验证的 ERA5 无 key 点序列通道，列为数据源矩阵候选**

## 1. 论文与开放资源（已核实）

- ECMWF Focus 原文：From question to forecast: how AI skills can reduce data friction，2026-12-03，作者 Modigliani / Pidduck / Quintino（200，正文已核对，与公众号转述一致）。
- **仓库 github.com/ecmwf/ecmwf-weather-skills**（API 200）：Apache-2.0，363 个文件，push 2026-11-20，release 0.7.0（10-11）；技能 frontmatter 版本已到 0.9.0。遵循开放 Agent Skills 格式（agentskills.io），可装进 Claude Code / Codex / Cursor 等。
- 9 个技能：open-data / earthkit / opencharts-wms / polytope / cds-ads / mars / destine / observations + weather-feedback。结构 = `SKILL.md + references/ + scripts/`，references 内含 `recipes.md`（每类任务的验证代码）、`pitfalls.md`（已知破坏与 bug）、`versions.md`（生成）、`attribution.md`——**与本项目 skills/ 层同构，且"pitfalls"直接内嵌技能包**。
- 配套方法论文：Dataset Friction Framework（arXiv:2606.23660，未读原文）；F-UJI（FAIR 自动评估，doi:10.1016/j.patter.2021.100370）。

## 2. 摩擦度量与结果（区分原文与公众号转述）

- **度量方法**：固定一个普通任务（绘意大利未来 7 天 2 m 温度），智能体无指引执行，每次卡住/变通/失败记一个摩擦点，按类别 × 严重度分类（S1 当场可解 / S2 需变通 / S3 阻塞）。7 数据集 × 6 提供方 × 10 次。
- 27 个摩擦点中 19 个属工具与文档；**两个 S3 硬阻塞是认证与 MARS 规模/费用估算**（原文）；各类别细分（工具 10/文档 9/元数据 3/规模 3/子集 1/认证 1，S1 17/S2 8/S3 2）来自公众号对 Figure 1 的转述。
- **F-UJI 交叉检验**：智能体访问过的 21 个网页中 16 个获同一最低分——自动 FAIR 指标**分辨不出"这条路好不好走"**。元数据完备性 ≠ 可用性。
- **有无技能对比（仅 ECMWF 路线）**：5 月无技能摩擦分 6（需提示选提供方 + 限流重试）；11 月加载技能摩擦分 0，直取 Open Data 仅 2 m 温度场（16 MB）18 秒，自动署名 "Data: © 2026 ECMWF, CC BY 4.0"。
- **原文自曝试点局限**：一个任务、每侧一次运行，且模型从 Claude Opus 4.7 换成 4.8——**改善不能全归因于技能**；更大的佐证是 SkillsBench（87 任务，技能使平均通过率 33.9%→50.5%，原文引用）。

## 3. 对本项目的方法层候选（本次不抽条，记录）

1. **摩擦点度量**：把取数过程的行为（卡住/变通/失败）计点并分类，是 PIT/RCP 之外一种可加总的量化视角——项目现有记录是"一条一个坑"，没有"一次任务的总摩擦"概念。可移植：把每次新数据源接入记为摩擦日志。证据：原文方法 B 级，框架论文未读。
2. **元数据完备性 ≠ 可用性**（F-UJI 反例）：与项目"链接清单 ≠ 数据源矩阵"同族，但给出机器可检验的反例——16/21 同分说明加元数据字段不解决路径问题，可用性要以"行为"为对象度量。与 `MTD-20260930-001` §8（写怎么测）同方向。
3. **智能体验收四问**（原文 Testing 节）：脚本验收只看输出；智能体还要问**有没有注意到正确技能、有没有照做、有没有选对服务、有没有如实报告**。最后一条最关键：同一个正确结果可能来自正确的取数，也可能来自取数失败后的编造。这与 `MTD-20261205-002`（模块正确 ≠ 系统正确）同族——验收对象从"代码"扩到"轨迹"；轨迹本身可作回归基线（服务一改，轨迹变化即提示受影响段）。
4. **结构对照**：ECMWF 把 pitfalls 内嵌在技能包 references 里（"跟实现走"），本项目把 PIT 放 kb 层（"跨实现成立"）。两者并不矛盾——ECMWF 的 pitfalls.md 收录的是 earthkit 1.x API 破坏这类跟版本走的坑，恰好落在本项目"跟实现走留 skills"的那一侧；反证项目分层判据与官方实践一致。

## 4. 数据增量：无 key 的 ERA5 点序列通道（已实测，矩阵候选）

`ecmwf-cds-ads` 技能披露：`scripts/cds.py era5-point` 走 **ECMWF 的 OGC API EDR 服务**，无 key、无队列、1940 年起逐小时：

- 入口 `https://polytope-edr.lumi.apps.dte.destination-earth.eu/collections/era5-single-levels/position`，参数 `f=CoverageJSON&coords=POINT(lon lat)&parameter-name=t2m&datetime=ISO/ISO`（GET）。
- **本机实测（2026-12-06）**：马德里 (40.42, -3.70)，2024-08-01~08，t2m → HTTP 200，14,960 B，**10.9 秒**，169 个逐小时值，返回最近 0.25° 格点 (-3.75, 40.5)，K 单位，数值合理（297.75 K ≈ 24.6 ℃）。
- 脚本注释（B 级）：30 年单变量逐小时 262,992 值单请求 4.4 s，按年切分；覆盖检查、请求校验均无需账号。
- **边界**：EDR 落后 CDS 数天（最近日期要走 CDS 回退）；只写 CSV；**"access terms are under review"——服务条款在审，可能变化**；变量不在 EDR 时（如海浪参数）自动回退 CDS（需 key）。
- 对项目定位：**官方一手点序列**，比 Open-Meteo Archive（同源包装）多一条可引用出处的通道（DOI 10.24381/cds.adbb2d47）；但只给点序列，面/格点下载仍走 CDS。列为**数据源矩阵候选**，未进主线。

## 5. 不确定 / 待补

- Figure 1 各类别细分数字、5 月运行的四项"观察未计分"细节来自公众号转述；原文只核到"27 点中 19 个工具文档、两个 S3、F-UJI 16/21、摩擦分 6→0、16 MB/18 s"。
- Dataset Friction Framework 论文（arXiv:2606.23660）未读，六维度定义未核实。
- EDR 变量覆盖清单未逐一核（脚本内有映射表，未读全）；ERA5 点序列与 Open-Meteo Archive 同点对比未做。
- "摩擦分 6→0"的归因：模型同时从 4.7 升到 4.8，原文自己标注了这一点——引用时必须带此口径（`MTD-20261127-002` 同型）。

## 引用素材

- 公众号：ControlRun 2026-12-06《从提问到画图：ECMWF 做了 9 个 Weather Skills》（mp.weixin.qq.com/s/N64MHwqgcdD0-ZGLQTXaIQ）
- 原文：https://www.ecmwf.int/en/about/media-centre/focus/2026/ai-skills-reduce-data-friction （2026-12-03，200）
- 仓库：https://github.com/ecmwf/ecmwf-weather-skills （API 200，Apache-2.0，9 技能，363 文件；cds-ads SKILL.md v0.9.0 与 scripts/cds.py 已读）
- 实测：2026-12-06 EDR position 请求马德里点序列（HTTP 200 / 169 值 / 10.9 s，无 key）
- 摩擦框架：arXiv:2606.23660（未读）；SkillsBench 与 F-UJI 数字出自原文
- 交叉参照：`kb/methods/MTD-20261205-002.md`（智能体验收同族）、`kb/methods/MTD-20260930-001.md` §7/§8、`raw/surveys/method_knowledge_digest.md`（分层判据对照）、`kb/examples/datasource_matrix.md`（Open-Meteo 行：ERA5 点序列通道候选）
