# 四个公开气象 Agent Skill 项目盘点核证（2026-12-30）

> 触发：公众号"大气翻译官" 2026-12-29《给 AI 装上"气象外挂"：GitHub 上这 4 个公开气象 Skill 项目，连欧洲中心都下场了》
> 链路：公众号 → GitHub API 逐仓库核元数据/文件树/许可 → 拉取 SKILL.md、references、LICENSE 全文 → **实测**：`nmc_weather.py` healthcheck + query/alerts/layers 五类命令真跑（免 Key 声明验证）
> 结论先行：4 个仓库两档分明——**ECMWF 官方 9 技能**与 **weather-skills-catalog 78 技能（MIT、活跃、数据契约+溯源）**是工程级；**china-weather-agent-skill（MIT 子目录、免 Key 实测全绿但雷达图层停更 47 天）**是中国域可用查询工具；**open-meteo-api-skill（无许可、无脚本、半年未更）**只是文档型调用指南。中国域不进数据源矩阵；**不抽 kb**，方法候选留四条。

## 1. 逐仓库一手核证（GitHub API + raw 文件，2026-12-30）

| 仓库 | 许可 | 状态 | 公众号未提的关键事实 |
|---|---|---|---|
| `ecmwf/ecmwf-weather-skills` | Apache-2.0 | 已入库调研 | 见 `raw/surveys/ecmwf_weather_skills_survey.md`：实际 9 技能/363 文件；CDS/ADS 需凭据、MARS 需权限与公众号一致；本机已装，取数脚本依赖 uv |
| `valenovo/ai-agent-skills`（内含 `china-weather-agent-skill`） | **外层无 LICENSE**，但 `china-weather-agent-skill/` 子目录自带 **MIT**（1095 B 全文已核） | 60 星；created 2026-06-01，**push 2026-06-01，半年未更新**；skill `_meta.json` v1.6.0 发布于 2026-05-18 | 45 文件仅 2 个技能（baidu-search + china-weather）；"收录于合集"实为集合仓库中一个子目录 |
| `Enter-tainer/open-meteo-api-skill` | **无 LICENSE**（仓库、README、SKILL.md 均无声明） | 1 星；created 2026-03-23，**push 2026-03-23，九个月未更新** | 无任何执行脚本（纯文档型 skill）；SKILL.md 11 KB + 4 个 references + 4 个仅 180–190 B 的 `upstream-notes.md`（只是"回上游文档核对"指针） |
| `weather-skills/weather-skills-catalog` | **MIT** | 3 星；created 2026-09-23，**push 2026-12-17，活跃**；546 文件 | 实际 **78 个技能**（chc-skills 14 / rhiza 3 / fetchers 21 / plotting 2 / 核心变换 weather-skills 38），比公众号描述的"目录"重得多 |

## 2. china-weather-agent-skill 实测（免 Key 声明验证，2026-12-30 20:49 CST）

把 `scripts/nmc_weather.py`（94,459 B，与仓库一致）拉到临时目录真跑，Python 3.13 标准库即可：

- **`healthcheck` 全绿**：34 省 2,529 站抽样 34/34 成功，0 失败，单省 179–253 ms；实况发布时次统一 `2026-12-30 20:15`，预报批次 `20:00`，7 天预报+预警+空气质量+逐小时字段齐。
- **`query 北京`**：实况 -1.7°C/体感 -4.6°C/湿度 59%，`publish_age_minutes: 34.1`；命中"大风蓝色预警"全文含防御指引与原文链接。**`weather.text` 返回 `null` 而非编造**——SKILL.md 契约"字段缺失原样返回失败状态"实测成立。
- **`query 上海 --hourly-forecast`**：中国天气网逐小时正常返回（未来预报，非实况，契约中显式区分）。
- **`alerts --province 北京`**：全国预警列表接口正常（通州大风蓝色等 29 条/10 页）。
- **`layers --kind satellite`**：FY-4B 可见光云图正常（图上时次 2026-12-30 12:15，页面生成 20:43:59）。
- **⚠️ `layers --kind radar` 停更**：`typhoon.nmc.cn/publish/radar/latest.json` 返回的"最新"雷达图为 **2026-11-13 15:12**——距实测 47 天，接口活着但图层序列不再更新。SKILL.md 只写"需要自行比较图上时间与当前查询时间"，脚本无数据新鲜度告警。

### 2.1 深度实测：实时性与易得性（2026-12-30 20:49–20:54 CST，追问"数据实时吗、好获得吗"）

**实时性（按时序逐项核）**：
- **城市实况**（`/rest/weather`）：发布时次为 5 分钟粒度但**更新不连续**——20:49 查到 `20:15` 版，20:53 查到 `20:20` 版，之后至 20:54 无新版；**实际延迟 15–35 分钟**，不是分钟级实时。全国 34 省首城实况统一同一批次（20:20）。
- **全国实况地图**（`map-weather --kind real`）：`update_time 20:45`，**延迟仅约 9 分钟、比城市查询更新鲜**，2,421 站含雨量/温度/湿度/气压/风向风速全字段——要"最新全国态势"用这个，不要用逐城 `query`。
- **城市预报**：20:00 整点批次（7 天）；**天气公报 product**：页面生成 17:41（约 3 小时前，批次产品性质）。
- **FY-4B 卫星图层**：最新图 12:15——这是**可见光产品夜间自然无新图**（页面 20:49 仍活跃），不要与雷达停更混淆；夜间需改用红外产品页。
- **雷达图层**：确认停更（最新 2026-11-13，47 天）。
- **中国天气网逐小时**：20:49 成功一次，20:53 起 **HTTP 403**（UA/频次间歇拦截）——同一脚本同一参数 4 分钟内结果翻转，说明该源不稳定，不能当常备通道。

**易得性**：
- 免 Key、Python 标准库、单脚本 94 KB；单次调用 0.7–1.3 s（本机）；**12 省连续快速调用 9.3 s 全部成功、0 限流**（NMC 实况端点很宽容）。
- **失败状态规范且可诊断**：CMA `weather.cma.cn` 被 WAF 拦截时返回 `blocked:true` + 拦截页标题与 event_id（3/3 页拦截，契约"不绕过"成立）；weather.com.cn 403 带 URL；城市歧义返回候选列表（"朝阳"→北京朝阳 `MjXfi` / 辽宁朝阳 `SSCPq`）；rank 解析失败明确提示"请显式传 `--ymdh`"。
- **坑：失败 JSON 走 stderr 而非 stdout**（CLI 惯例，SKILL.md 未明说），程序化调用须捕获两个流。
- rank 实测：24h 降水排行正常（窗口 `12月29日21时-30日20时`，字段名 `rows`）；1h 排行 20 时次返回空列表（该时次未出），需换时次或等批次。
- catalog 覆盖 61 组官方产品（台风海洋/交通/地灾/农业/数值预报等），`product <id>` 逐页可取但均为批次页面（以页面生成时间为准）。

**端点清单**（`references/nmc-source.md`，全部公开免 Key）：`nmc.cn /rest/province/*`、`/rest/weather?stationid=`、`/rest/real/map/latestHour.json`、`/dataservice/weather/map/ALL/day{1,2}.json`、`/rest/realrank/{rain|maxtemp|mintemp|wind}/{1|6|24}/{ymdh}`、`/rest/findAlarm`、`typhoon.nmc.cn /publish/radar/latest.json`、FY-4B 产品页、`weather.com.cn` 城市码 + 逐小时页 `hour3data`。

## 3. weather-skills-catalog 架构要点（MIT，活跃）

- **数据契约**：技能用 `weather-skills-core` 的 `@weather_skill` 装饰器声明输入/维度/单位，输出受 `STANDARD_DATASET.md` 约束，`--output` 由装饰器接管；每步**记录 provenance**（公众号"数据溯源"属实）。
- **治理流程**：新技能以 git submodule 提 PR 到 `catalog` 分支，CI checkout + lint 后由 Publish workflow 复制到 `main`；直接改 `main` 上的技能文件会被下次发布覆盖。
- **运行方式**：`uvx --from git+https://github.com/weather-skills/weather-skills-catalog weather-skills <skill>` 零安装运行；`npx skillkit install ... --skill=ecmwf-fetch` 装入智能体。
- **fetchers 与项目数据源矩阵重合**：`arco-era5-fetch`（GCS ARCO）、**`pardig-fetch`（与 kb `RCP-20261114-001` PARDIG 同源）**、`imerg-fetch`、`gsmap-fetch`、`ecmwf-hres-fetch`、`meteosat-fetch`、`neuralgcm-fetch`、`weathernext-fetch`、`windborne-fetch`、`cams-fetch`、`cmip6-fetch` 等 21 个。**未实测运行，不据此入矩阵**；如需 ERA5/IMERG 云端管线可作候选入口。

## 4. 口径与坑（方法层候选，不抽条）

1. **"GitHub 上的气象 Skill"质量方差极大**：同批推荐里既有 MIT+活跃+78 技能的 catalog，也有无许可、九个月未更、纯文档的 open-meteo skill；公众号一视同仁列为"最值得关注"，未做活性/许可筛选。引用前逐仓库核 LICENSE 与 `pushed_at`（对应 `PIT-20261230-001` 许可逐资产实测）。
2. **图层/接口活着 ≠ 数据活着**：radar 图层接口 200 但停更 47 天，仅靠"图上时间 vs 查询时间"人工比对防不住；取数脚本应内置数据新鲜度阈值告警（同族：晴川 `/api/price/status` 状态字段自相矛盾）。
3. **许可在子目录而非仓库根**：`ai-agent-skills` 外层无 LICENSE，`china-weather-agent-skill/` 子目录自带 MIT——按仓库根判许可会误判。
4. **文档型 skill 与脚本型 skill 是两类东西**：open-meteo-api-skill 无脚本，等于"给 AI 读的 API 文档"；china-weather/catalog/EUMETSAT 则是可执行+契约。复用价值完全不同。
5. **实测才能验证"免 Key"**：公众号声称零 API Key，healthcheck 实测成立（34/34 省全绿）；同样方法应推广到所有"免凭据"声明。**且同一端点的可用性会分钟级翻转**：weather.com.cn 逐小时 20:49 成功、20:53 起 403；程序化取数要做失败重试与多源降级。
6. **失败输出走 stderr**：`nmc_weather.py` 失败时 `ok:false` JSON 打到 stderr（含 `blocked`/候选/`--ymdh` 提示），SKILL.md 未写明；程序化调用必须捕获两个流，只读 stdout 会把"规范失败"误判为"空结果"。数据源边界三条款（辅助查询≠法定预警、UTC/北京时间换算、缺测不补齐）与本项目 `MTD-20261127-001`/`PIT` 系列一致，属正面印证。

## 5. 判定与边界

- **不进数据源矩阵**：china-weather 是中国域城市级公开天气（主线为 ERCOT/西班牙）；catalog 未实测运行；open-meteo 项目已在矩阵（Open-Meteo 免 Key 行）且此 skill 只是文档。
- **不抽 kb**：均为外部印证或单例，无项目内配对；radar 停更与许可子目录两条留作 `PIT` 候选素材。
- **可复用**：`nmc_weather.py`（MIT）可作中国城市实况/预警/逐小时的免 Key 后备查询器；catalog 的 provenance + 数据契约架构是本项目 `kb_lint`/`secret_scan` 之外的第三种工程化范式（规约外置，对照 EUMETSAT survey §3）。
- **未核项**：catalog 技能未实际运行（uvx 在本机此前安装受阻）；baidu-search-skill 未核；weather.cma.cn 直访在本机环境可能被拦（脚本契约已内置 `ok:false` 处理，未触发实测）。

## 引用素材

- 公众号：大气翻译官 2026-12-29（mp.weixin.qq.com/s/eJzLC0kyK45iKaqkPBCF_A）
- 仓库：`github.com/valenovo/ai-agent-skills`、`github.com/Enter-tainer/open-meteo-api-skill`、`github.com/weather-skills/weather-skills-catalog`（GitHub API 元数据/文件树 + raw 全文，2026-12-30）
- 实测：`nmc_weather.py` v1.6.0 healthcheck/query/alerts/layers 五类命令（本机 Python 3.13，2026-12-30 20:48–20:49 CST）
- 交叉参照：`raw/surveys/ecmwf_weather_skills_survey.md`、`raw/surveys/eumetsat_agent_skills_survey.md`、`kb/recipes/RCP-20261114-001.md`（PARDIG 同源）、`kb/pitfalls/PIT-20261230-001.md`
