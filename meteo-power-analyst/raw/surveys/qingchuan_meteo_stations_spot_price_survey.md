# 晴川观象：中国新能源场站 + 分布式光伏台账 + 现货电价 API 调研（2026-12-30）

> 触发：公众号"GIS与遥感开发" 2026-12-28《这应该是国内最全的新能源场站数据集》（作者小郭）
> 用户问题：**"可以查到电价吗"** → 答：**可以**。免登录 REST 接口可查 29 省日前/实时现货出清电价（15 min 分时、元/MWh）与 D+1 预测电价；Remote MCP 的工具清单可匿名列，但 `tools/call` 需 Bearer Token（免费注册）。
> 链路：公众号 → `meteo.weishenai.cn` 首页与前端 JS 反出接口 → REST 接口逐个实测 → MCP `initialize`/`tools/list`/`tools/call` 实测 → `github.com/xiaoguo123456/qc-meteo` 元数据
> 结论先行：**中国域，与 ERCOT/西班牙主线无数据交集，不进数据源矩阵**；但"气象→风光出力→净负荷→现货电价"链条与项目主线同构，且电价/场站口径坑密集，留方法候选、不抽 kb。

## 1. 平台与开放状态（一手实测）

- 平台：晴川观象 `https://meteo.weishenai.cn`；公众号称基础目录/台账免登录直连；CLI `github.com/xiaoguo123456/qc-meteo`（MIT，1.3 MB，push 2026-12-29）。**未见 DOI、数据许可声明或出处文档；网页/API 条款未核**。
- **场站接口**：`GET /api/power-outlook/stations` 匿名 200，2.76 MB，实测 **13,365 站**（公众号写 13,361，每日 03:30 增量更新，引用须带快照日）；字段 `id, short_name, province, city, type, latitude, longitude, capacity_kw`。`/api/distributed-pv/counties?limit=3000` 匿名 200（含 `period, isolated_from_centralized, summary, cities, counties`）。
- **电价接口（匿名 200，均从前端 JS 反出）**：

| 接口 | 内容 | 实测 |
|---|---|---|
| `/api/price/dates` | 可用日期清单 | **68 天，2026-10-24 ~ 2026-12-30**，其中 65 天有分时曲线；**历史极短，无跨年样本** |
| `/api/price/day[?date=YYYY-MM-DD]` | 当日分时出清曲线 | 12-29 返回 **28 个区域网格**（96 个 15 min 点，`day_ahead` / `real_time`）+ 29 省均价与 `solar_mechanism_price` / `wind_mechanism_price`；12-30 返回 20 个有曲线区域 |
| `/api/price/compare?areas=12位area_code,...&date=` | 多省 24h 对比 + 省际价差 | 匿名 200（注意 `area_code` 是 12 位国标码，不是 `SD` 缩写，传错 422） |
| `/api/price/status` | 数据源状态 | 匿名 200，但字段自相矛盾（见 §3） |
| `/api/price/forecast` | **D+1 预测电价**（非实测） | 29 省 / 27 省有价，单位 **元/MWh**，逐时 `p10/p50/p90`、谷/峰/负价概率、`net_load_gw`、`re_avail_gw`、`curtail_gwh`、`storage_plan` |
| `/api/price/risk-radar` | 29 区域次日谷/峰/弃电风险分级 | 匿名 200 |

- **Remote MCP**：`POST /api/mcp` 匿名可 `initialize`（server `qingchuan-meteo-mcp` v1.4.0）与 `tools/list`（**13 个工具**，含 `get_spot_price`、`get_spot_price_forecast`、`get_trading_briefing`、`get_grid_dispatch`、`get_power_forecast`、`search_station` 等）；但 `tools/call get_spot_price` 返回 **401 `-32001`："缺少 API Token，请在 Header 中传入 Authorization: Bearer <token> 或参数 ?apikey=<token>"**。即"查电价"走 REST 免登录，走 MCP 需免费注册领 Token。

## 2. 电价实证样例（2026-12-29，元/MWh）

- `/api/price/day?date=2026-12-29`：山东均价 `day_ahead: null`、`real_time: 409.83`、`solar_mechanism_price: 225.0`、`wind_mechanism_price: 319.0`；河南 `day_ahead: 673.41`；广东 `day_ahead: 545.65`。河北南网首点 00:15 `day_ahead: 424.0`、`real_time: null`、`basis: end`、`points: 96`、`resolution: [15]`。
- `/api/price/forecast`（目标 2026-12-31，ensemble，海南示例）：`calibration_mode: cold_start_physics`、`train_price_days: 64`、`train_paired_days: 0`、`p_floor: -82.0`、`p_cap: 907.2`；13:00 `p50: -63.0`、`neg_prob_pct: 70.1`，19:00 `p50: 715.4`、`peak_prob_pct: 99.6`，`avg_band_width: 427.7` 元/MWh。

## 2.1 逐省覆盖全量实测（2026-12-30，67/68 天窗口）

> 遍历 `/api/price/dates` 全部 68 天（2026-10-24~12-30）逐一请求 `/api/price/day?date=`，成功 67 天（仅 12-01 因 429 未取到；并发 8 会触发 429，需 ≤2 并发 + 退避重试）。下表分母为 **67 天**。

| 区域（12 位 area_code） | 有曲线天 | DA 曲线天 | RT 曲线天 | 均价 DA / RT 天 | 机制价天 | 典型点数 / basis |
|---|---:|---:|---:|---:|---:|---|
| 吉林 220000000000 | 64 | 64 | 0 | 65 / 65 | 67 | 96 / end |
| 江苏 320000000000 | 64 | 64 | 63 | 65 / 66 | 67 | 96 / end |
| 河南 410000000000 | 64 | 62 | 0 | 64 / 65 | 67 | 24 / end |
| 四川 510000000000 | 64 | 0 | 42 | 0 / 66 | 66 | 96 / end |
| 黑龙江 230000000000 | 63 | 63 | 0 | 65 / 65 | 67 | 96 / end |
| 福建 350000000000 | 63 | 63 | 48 | 65 / 66 | 67 | 96 / end |
| 江西 360000000000 | 63 | 63 | 0 | 64 / 65 | 67 | 96（偶 76/94/95）/ end |
| 湖南 430000000000 | 63 | 63 | 0 | 65 / 21 | 67 | 24 / end |
| 海南 460000000000 | 63 | 63 | 0 | 65 / 65 | 67 | 24 / start |
| 青海 630000000000 | 63 | 63 | 15 | 65 / 64 | 67 | 96（偶 81）/ end |
| 上海 310000000000 | 62 | 62 | 0 | 65 / 65 | 67 | 96 / end |
| 广东 440000000000 | 61 | 61 | 0 | 65 / 64 | 67 | 24 / start |
| 广西 450000000000 | 61 | 61 | 0 | 65 / 65 | 67 | 24 / start |
| 重庆 500000000000 | 61 | 61 | 11 | 64 / 65 | 67 | 96（另见 160/184/216/256 异常点）/ end |
| 贵州 520000000000 | 61 | 61 | 0 | 65 / 65 | 67 | 24 / start |
| 云南 530000000000 | 61 | 61 | 0 | 65 / 64 | 67 | 24 / start |
| 陕西 610000000000 | 61 | 61 | 0 | 64 / 65 | 67 | 96 / end |
| 甘肃 620000000000 | 61 | 60 | 40 | 62 / 65 | 67 | 96 / end |
| 浙江 330000000000 | 60 | 60 | 0 | 62 / 63 | 67 | 48 / end |
| 宁夏 640000000000 | 60 | 60 | 0 | 63 / 65 | 67 | 24 / end |
| 河北南网 130000000001 | 56 | 56 | 0 | 62 / 62 | 67 | 96 / end |
| 山西 140000000000 | 53 | 53 | 42 | 65 / 66 | 67 | 96 / end |
| 山东 370000000000 | 43 | 36 | 20 | 46 / 65 | 67 | 96（25 天）或 24（18 天）/ end |
| 新疆 650000000000 | 43 | 43 | 0 | 57 / 59 | 67 | 96 / end |
| 蒙东 150000000001 | 42 | 42 | 0 | 64 / 65 | 0 | 96 / end |
| 安徽 340000000000 | 42 | 42 | 0 | 63 / 63 | 67 | 96 / end |
| 辽宁 210000000000 | 40 | 40 | 38 | 62 / 66 | 67 | 96 / end |
| 湖北 420000000000 | 23 | 23 | 0 | 51 / 61 | 67 | 24 / end |
| 蒙西 150000000000 | 0 | 0 | 0 | 0 / 63 | 0 | 无分时曲线（仅 `real_time` 日均价） |

**分组速览**：
- **29 个区域**均有 `real_time` 日均价（63–66 天）；**26 个**有 `day_ahead` 日均价（蒙西、山东、四川无）；**27 个**有风光机制电价（蒙东、蒙西无）。
- **28 个区域有分时曲线**（蒙西唯一没有）；其中 **26 个有日前曲线**（四川、山东部分天缺失），**9 个有实时曲线**：江苏 63、福建 48、四川 42、山西 42、甘肃 40、辽宁 38、山东 20、青海 15、重庆 11 天。
- **分辨率并非统一 96 点**：按 `slot.end - slot.start` 逐槽实测，日前曲线分 **15 min（96 点）**、**30 min（浙江 48 点）**、**60 min（24 点）** 三档；山东 18 天 15 min + 18 天 60 min，重庆 50 天 15 min + 11 天混入 5 min 槽（160 点，128 个 15 min 基准点缺失），青海 4 天混入 240 min 槽（81 点），江西 3 天尾部缺 1–20 点。实时曲线 9 区域基本 15 min，仅重庆 11 天为 5 min、青海 1 天混入 240 min。
- **`basis` 两种**：`end` 为右端（区间结束时刻），`start` 为左端；广东、广西、海南、贵州、云南固定 `start`，其余 `end`。跨省拼接时序时必先对齐 `basis` 与点数。
- **D+1 预测价**覆盖 27 省，蒙西与四川 `price_available=false`（`calibration_mode=no_price_history`、`train_price_days=0`）——四川虽有 66 天 `real_time` 日均价与 42 天 RT 曲线，预测模型却报"无价格历史"，两接口口径不一致。
- **未单列区域**：北京、天津、河北（冀北）、西藏，以及中国香港、中国澳门、中国台湾；内蒙古拆为蒙东/蒙西，河北仅列南网。

## 3. 口径与坑（方法层候选，不抽条）

1. **四类"价格"不可混用**：`day_ahead` / `real_time` 是现货出清价，`solar_mechanism_price` / `wind_mechanism_price` 是**机制电价（政策结算价）**，而 `/api/price/forecast` 是**模型预测价**；且各省略有不同（山东 12-29 只有 `real_time`、河南只有 `day_ahead`）。引用任一数字必须注明口径、区域、日期，对应 `MTD-20261127-002`（改善率/数值绑定四要素）与 `MTD-20261127-001`（派生/预测非真值）。
2. **预测价是冷启动物理模型**：`train_price_days=64`、`train_paired_days=0`、`calibration_mode=cold_start_physics`——尚未用本地"价—气象"配对样本校准，P10/P50/P90 带宽达 427.7 元/MWh；不能当"已验证的价格预报"用，其储能套利收益（`storage_plan`）只是模型推演。
3. **状态字段不可直接采信**：`/api/price/status` 同时报 `state: valid`、`last_data_at: 2026-12-29T23:29:39Z` 与 `estimated_expire_at: 2026-10-28T00:24:26Z`（已过期两个月）——与项目"元数据完备≠可用性"同族，应以实际取数成功为准。
4. **场站库与 GEM 属共同输入链**：主库以 GEM 为历史坐标基座（11,185 站 / 1156.2 GW）再叠国家能源局建档立卡、18 派出机构许可、行业快讯增量；因此**不能拿它去"独立验证" GEM**，也不能把"收录 13,361 座"当全国全量真值（与 `GonshoreWT2024`、`SDWPF` 同族共同输入链/口径问题）。
5. **分布式县级装机是降尺度分配估计**：2,846 县台账以国家能源局省级总量为硬约束，用七普户数、屋顶面积先验、承载力预警做降尺度，仅 236 县有官方实测并网容量——**县级数字不是逐户实测**（与"统计值×空间权重"型产品可靠性由代理耦合强度决定同型）。
6. **电价历史仅 68 天**：无法做跨年季节性、样本外或极端事件回测；且数据出自第三方平台转述各省现货出清，原始交易所/调度机构出处与许可未核。
7. **"29 省全覆盖"不等于逐省分时可用**：分时曲线分 96/48/24 点三档且 `basis` 有 `start`/`end` 两种，湖北仅 23/67 天有曲线、山东 43/67 天、重庆出现 160–256 点异常；接口批量拉取并发 ≥8 会触发 429，需 ≤2 并发 + 退避（实测 68 天中 12-01 仍未取到）。Patch 级完整度须按 §2.1 表逐省核。

## 4. 判定与边界

- **不进矩阵**：中国域场站与现货电价，与 ERCOT/西班牙风光—电价主线无数据交集；项目电价链（AEMO/NEM、ERCOT、西班牙）已另有通道。
- **不抽 kb**：六条均为已有母纪律的外部印证，无项目内配对。
- **未核项**：未下载全量 CSV（仅实时读接口）；未注册 Token 故未实测 MCP 工具调用与 `qc-meteo power-forecast`；平台数据许可、电价原始出处与更新时间保证未核。

## 引用素材

- 公众号：GIS与遥感开发 2026-12-28《这应该是国内最全的新能源场站数据集》（mp.weixin.qq.com/s/TZc2lytaOY8wU1MEUNaxIQ）
- 平台与接口：`https://meteo.weishenai.cn`（首页、`assets/index-CMb98chO.js`、`assets/PricePage-CycP7AB6.js`、`assets/usePanoramaData-BckFKejM.js` 与 8 个 REST 接口、MCP 2026-12-30 实测）
- CLI：`github.com/xiaoguo123456/qc-meteo`（MIT，API 已核）
- 交叉参照：`kb/methods/MTD-20261127-001.md`、`kb/methods/MTD-20261127-002.md`、`raw/surveys/gonshorewt2024_global_onshore_wind_survey.md`、`raw/surveys/shizhengshuji_five_datasets_batch_audit.md`、`raw/surveys/ecmwf_weather_skills_survey.md`
