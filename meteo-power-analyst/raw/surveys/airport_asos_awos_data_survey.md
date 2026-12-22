# 机场 ASOS 观测数据调研（德州 ERCOT 场景）

> 调研日期：2026-10-16 · 方法验证 + 实测下载
> 关联主线：meteo-power-analyst — ERCOT 风电/降水/电价/短路汽象建模
> 结论速览：**ASOS 原始逐时观测可免费匿名直下，补齐 Meteostat 聚合层的"观测真值"，本文档对应 TX 全网 33 个主要机场 2020-2025 实测数据落盘。**

## 1. 概念区分

| 名词 | 提供方 | 站点规模 | 格式 | 是否为 METAR |
|---|---|---|---|---|
| **METAR** | 全球各机场 | — | 报文文本 | 是（本义） |
| **ASOS** | NOAA 美国大中型机场 | ~900 站 | 生成 METAR | 是 |
| **AWOS** | FAA 美国小型机场 | ~数千 | 精简观测，多数也出 METAR | 多数是 |

> 本项选择 **ASOS 历史逐时观测**（IEM 归档），理由：站网覆盖德州/ERCOT 主力机场、逐时 30 列结构化 CSV、含 METAR 原文可校验。

## 2. 数据通道（均实测有效）

| 通道 | 端点 | 返回 | 用途 |
|---|---|---|---|
| **IEM ASOS 历史** | `https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py?station=<ID>&data=all&year1=..&year2=..&tz=Etc/UTC&format=onlycomma&report_type=3` | 逐时 30 列 CSV（GZIP） | 历史主力（本项使用） |
| **aviationweather METAR** | `https://aviationweather.gov/api/data/metar?ids=<ID>&format=raw&hours=2` | 原始报文 | 近实时真值核验 |

### IEM 关键参数（已踩坑修正）
- `report_type=3` = 仅 METAR 观测（默认全量含 SPECIAL，会混入非整点增量）
- `missing=M`（**不是** 曾经的 `missing=blank` — 该值已废弃，传了会 422）
- `tz=Etc/UTC` 输出 UTC；`data=all` 全字段
- **IEM 输出为英制**：`tmpf`=°F、`sknt`=节、`p01i`=英寸、`alti`=inHg、`mslp`=hPa(公制)；换算见 methods 附注
- 单次多年请求极慢且易超时 → **按"单站×单年"分片 + 4 路并发** 是稳定策略

### 输出列（30 列节选）
`station, valid(tmpf,dwpf,relh,drct,sknt,p01i,alti,mslp,vsby,gust) skyc1-4/skyl1-4, wxcodes, ice_accretion_*, peak_wind_*, feel, metar(全文), snowdepth`

## 3. 实测结果

- **站网**：德州 33 个主要机场 ASOS（覆盖 panhandle/西部/中部/休斯敦/沿海/南部边境，对应 ERCOT 各区）
- **时间**：2020-01-01 ~ 2025-12-31，逐时 METAR
- **体量**：33 站 × 6 年 ≈ **170 万行**，每站约 5.2 万行（缺失率 <0.5%）
- **质量核验**：温度跨纬度梯度合理（panhandle KAMA 59°F → border KBRO 76°F），逐年稳定无异常；`metar` 列可交叉校验量纲

### 数据完整性
- 33/33 站 6 年全绿合并（`data/asos/<SID>.csv.gz`）
- 分年块在 `data/asos/years/<SID>_<YYYY>.csv.gz`
- 下载状态 `data/asos/_manifest.csv`

## 4. 对主线（ERCOT 气象-电力）的含义

1. **观测真值补充**：相较 Meteostat 聚合（PIT-20260930-007 提到"观测混预测、单位切换"），ASOS 原始含 METAR 原文，可作风电/降水的站点级 ground-truth 与 NWP 格点插值对照。
2. **站网密度**：33 站覆盖各 ERCOT 负荷区，可与人口/负荷密度联合解释城市岛效应（大阪/休斯敦 vs 内陆温差已在均值图可见）。
3. **风/降水字段**：`drct/sknt/gust`、`p01i`（hourly precip）可直接支撑风电出力与降水-电价联动，无需解析 METAR 报文。

## 5. 生成物
- 概览图：`data/asos_tx_map.png`（33 站年均温地理分布）
- 数据：`data/asos/*.csv.gz`
- 下载脚本需谨慎（IEM 限流）；若需复现可重写 `dl_asos_tx.py`（按年分片+并发+断点续传）