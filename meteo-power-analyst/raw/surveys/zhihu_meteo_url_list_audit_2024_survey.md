# 知乎《气象数据网址汇总》链接清单核查（2026-12-02）

> 触发：知乎专栏 2024-06-27《气象数据网址汇总——必须收藏》（202 条链接 / 188 唯一 URL / 152 域名）
> 性质：**链接清单（不是数据集）**；文章末尾自述"整理自网络、仅学习用途、不能保证精度与时效"——本身就是低可信度二手汇编
> 做法：把 188 条链接全部并发探测 + https 复测误判；按"还能不能当数据入口用"分级，而不是照抄清单
> 结论先行：**清单整体已过期，大部分是导航首页/论坛/教学链接而非可下数据**；对本项目几乎无增量——项目已覆盖的入口（怀俄明探空、NCEI、ECMWF、NOAA PSD）都有更精确的路径条目，真正可下的少数站点（天气后报、mundomanz）是中文站点级数据，与 ERCOT/西班牙主线无关

## 1. 探测结果（188 唯一链接，2026-12-02）

| 状态 | 数量 | 说明 |
|---|---|---|
| 200 可达 | **62** | 其中绝大多数是**机构/论坛首页**（ecmwf.int、cma.gov.cn、jma.go.jp、kma.go.kr、noaa 各中心、cmads.org、csdb.cn 等），不是数据下载页 |
| 502 | 74 | **多为国内代理对 http 旧链接的拦截**，不是全部真死；https 复测后部分可达（weather.uwyo.edu、data.cma.cn、ncdc→ncei、oceancolor→earthdata 等） |
| 404 | 25 | 多为路径过期或已迁移（wmo.int/pages/index_zh.html、giss.nasa.gov/data、metoffice 老 NWP 页、dss.ucar.edu/...） |
| 403 | 16 | wunderground、noaa.gov、sciencedirect、ipcc 等的反爬/地区策略 |
| 超时/断连/410 | 10 | apdrc、部分 hawaii/ucar 老站 |

**迁移而非失效的典型**（链接清单最容易误导的一类）：`www.ncdc.noaa.gov` → `ncei.noaa.gov`；`esrl.noaa.gov/psd` → `psl.noaa.gov/data`（复测 200，gridded 数据目录仍在）；`oceancolor.gsfc.nasa.gov` → `earthdata.nasa.gov/centers/ob-daac`；`daac.ornl.gov` → `earthdata.nasa.gov/centers/ornl-daac`；`dss.ucar.edu` → `rda.ucar.edu`（实测 503，待确认）。**照抄老清单会指向死路径，但数据本身换了入口还活着。**

## 2. 按"对本项目是否有用"分级

**A. 项目已覆盖、且有精确条目（清单里只是机构首页）**
- `weather.uwyo.edu`（怀俄明探空）→ 项目 `RCP-20260811-001`、`PIT-20261004-001` 有精确取数路径，清单只给首页。
- `www.ecmwf.int` → 项目用 Open-Meteo / CDS，见矩阵 Open-Meteo 行；需要的是 IFS/ERA5 具体通道不是官网。
- NOAA 系（NCEI/CPC/NHC/PSD/ESRL）→ 项目 IMERG、CMORPH（`cmorph_v10_daily_survey.md`）、Storm Events 等走的是具体产品目录，不是 `noaa.gov` 首页。
- `modis.gsfc.nasa.gov` / `oceancolor.gsfc.nasa.gov` → 项目 NSIDC MODIS C7 调研走具体 NSIDC 产品页；清单链接已迁 Earthdata。
- `www.cma.gov.cn` / `data.cma.cn` → 项目中国侧仅需 IGRA/HCD01 等具体产品，清单未给产品入口。

**B. 清单里少数"真能下数据"的站点，但与项目主线无关**
- `mundomanz.com`（全球国际交换站逐小时/原始报文，200，从 http 自动跳 https）、`tianqihoubao.com`（中国城市历史天气月页，200）、`tutiempo.net`（502/不可达）——**站点级、中文/固定站点、无 API、无质控说明**；ERCOT/西班牙电价链路不用中国站点，还有更规范的 Meteostat/IGRA 通道。
- `cmads.org`（SWAT 模型中国大气同化驱动数据集，200）——中文水文驱动，非本域。

**C. 纯导航/论坛/教学/期刊（占绝大多数）**：气象家园、21cma、storm2k、台风论坛、各大学气象系链接页、elsevier/springer/sciencedirect 等——不是数据源，不列。

## 3. 方法层观察（未抽 kb，属已有纪律的应用）

- **链接清单 ≠ 数据源矩阵**：这批链接的共同问题正是项目 `datasource_matrix.md` 每行列清楚的东西——入口、变量、分辨率、时段、凭证、坑。清单只有 URL + 一句中文描述，没有任何一项可复核。
- **链接寿命 < 数据寿命**：62 可达里多数是首页；25 个 404 中不少是**站点迁移而非数据消失**（NCDC→NCEI、ESRL/PSD→PSL、DSS→RDA）。这与 `PIT-20261127-001`（版本升级/产品退役要落盘）同型：**引用数据源要记产品 ID/DOI/存档，不能只记网址**。
- **http 链接的 502 不能直接判死**：本机代理对明文 http 大量返回 502（74 条），改 https 后多条 200。核实链接必须"换协议复测 + 看是否跳转"，否则误杀。

## 4. 结论

**不进矩阵、不改 skill、不抽 kb、登记 raw 备查。** 这篇 2024 年清单对项目的全部价值是反面的：它示范了"只有 URL 没有字段与口径"的清单为什么不可替代项目的数据源矩阵；其中真正有用的数据入口项目早已有更精确版本。

## 5. 不确定 / 待补

- 502/403 的判定受本机网络环境影响：https 复测只覆盖了 18 个关键域名，剩余 502 未逐条复测；结论按"大概率过期/不可直连"处理，不写成绝对死链。
- 未逐页打开 62 个可达链接确认其是否真有数据下载按钮（多数从标题/域名即可判断是门户首页）。
- 清单第二手来源（原文自述"整理自网络"），未追原始汇编者。

## 引用素材

- 知乎专栏：https://zhuanlan.zhihu.com/p/705735556 （2024-06-27《气象数据网址汇总——必须收藏》，202 链接）
- 复核记录：2026-12-02 本地并发探测 188 唯一 URL + https 复测 18 个关键迁移域名（结果见 §1）
- 交叉参照：`kb/examples/datasource_matrix.md`、`kb/pitfalls/PIT-20261127-001.md`、`raw/surveys/cmorph_v10_daily_survey.md`
