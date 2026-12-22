# 澳洲电力现货市场日前预测对账宣传文 + AEMO 数据可得性实测

**调研日期**: 2026-11-02
**来源**: 微信文章 https://mp.weixin.qq.com/s/LzaM-7bk597YE0GcrT5BZQ
**文章主体**: 某商业团队（未署名）"工业对账分析报告"——自研气象驱动日前功率预测引擎接入 AEMO NEM/WEM，约 200 场站与 AEMO 官方 UIGF 对账 2 个月，文末引流"调阅全量对账报告"
**用户核心问题**: 澳洲电网的数据能下吗？→ **能。AEMO NEMWEB 全部匿名免注册，实测打通（2/2 文件字节精确匹配）**

## 一、文章主张与可信度

| 口径 | 我们 vs AEMO（NMAE） | 说明 |
|------|----------------------|------|
| 光伏全量（~115 站） | 20.5% vs 22.5%（低 9%） | 优势来自负电价弃电预警/减额感知 |
| 光伏非事件段 | 17.7% vs 16.6%（AEMO 好 1.1pt） | 晴天正午平台偏低 |
| 风电全量（~85 站） | 12.2% vs 12.3% | 持平，周胜率 57% |
| 风电非事件段 | 11.6% vs 11.3%（AEMO 好 0.3pt） | 无单风机预测 |

技术点：平单轴跟踪 POA 几何修正（早间爬坡）、SCADA 离群清洗 + live_deficit 减额持续性感知。口径诚实（承认常规时段 AEMO 略好），UIGF 是无约束预报、事件段必偏大的归因正确。**定性可信，但全部数字无法独立核验——而其数据底座全部公开，可复现（见下）**。

## 二、AEMO 数据可得性实测（2026-11-02，匿名免注册 ✓）

**门户**: `https://www.nemweb.com.au/`（实时滚动）+ `/REPORTS/ARCHIVE/`（按表分目录按月归档）+ `/Data_Archive/Wholesale_Electricity/MMSDM/`（2009 起全量 MMS 表）。Apache autoindex，curl 可遍历，**全程无登录无 token**。中国网络直连可达。

**实测记录（2/2 字节精确匹配）**:
- `Reports/ARCHIVE/Next_Day_Intermittent_Gen_Scada/PUBLIC_NEXT_DAY_INTERMITTENT_GEN_SCADA_20260901.zip` → 17 517 644 B ✓（月包，内含按日 zip）
- `Reports/ARCHIVE/Public_Prices/PUBLIC_PRICES_20260901.zip` → 7 783 863 B ✓（月包）

**内容验证**:
- UIGF 包 = `NEXT_DAY_INTERMITTENT_GEN_SCADA` 报表（11.7 万行/日），MMS 格式 `I/D` 行，字段 `RUN_DATETIME,DUID,SCADA_TYPE=ELAV,SCADA_VALUE,SCADA_QUALITY`——**每 5 分钟 × 每场站 DUID 的无约束可用能量预测**，即文章对账的官方基准（UIGF Next_Day 口径）
- 价格包 = `DREGION`（DISPATCHPRICE）表：`SETTLEMENTDATE,REGIONID,RRP,TOTALDEMAND,DEMANDFORECAST,DISPATCHABLEGENERATION,NETINTERCHANGE,...`——5 分钟区域电价 + 供需，可验证负电价（样例 NSW1 23.95 AUD/MWh）
- `ARCHIVE/Dispatch_SCADA/PUBLIC_DISPATCHSCADA_20261031.zip` = **1.2 MB/日**（每 5 分钟全场站实测出力，SCADAVALUE）——对账用的"实测"底座

**文章三大数据支柱全部公开可得**：UIGF 官方预测（Next_Day_Intermittent_Gen_Scada）✓ / 场站实测（Dispatch_SCADA）✓ / 区域电价（Public_Prices、Trading_Cumulative_Price）✓。其余归档目录：Next_Day_PreDispatch、DISPATCHFCST、P5MINFCST、MTPASA/PDPASA_DUIDAvailability、ROOFTOP_PV、Operational_Demand、Network 等（详见 ARCHIVE 目录页约 70 个报表族）。

**MMS 格式要点**: zip 套 zip（月包→日包→CSV）；`C,`=元数据/表头、`I,`=字段定义、`D,`=数据行；字符值带引号；解析时按 `I` 行字段名映射 `D` 行。

**WEM（西澳）**: 文章称接入了 WEM；西澳另有独立公开数据（AEMO WA 的 WEM Real-Time/Historical 数据页），本轮未实测。

## 二b. 整月实测对账（2026-11-02 第二轮，9 月全月）

**数据落盘**: `data/aemo_nem/raw/{uigf,scada,price}/` 32/32 文件 61 MB（UIGF 月包 1 + SCADA 日包 30 + 价格月包 1），CRC 全通过。输出三件套 summary.json / duid_stats.csv / rrp_stats.csv 同目录。

**对账结果**（UIGF ELAV vs SCADA，逐 5 分钟 (ts,duid) 匹配 1,829,946 行 = 99.4%，213 场站）:

- 系统级: obs_mean 33.03 MW vs pred_mean 40.12 MW，**bias +7.09 MW（+21%，UIGF 系统性高估）**
- 光伏 120 站: nmae_median 1.16 / bias_median +6.86 MW / r_median 0.61
- 风电 93 站: nmae_median 0.77 / bias_median −5.51 MW / r_median 0.13（次日 ELAV 可用性预报平坦性所致）
- 风/光分类用夜间/日间出力比启发式（<0.15 光伏、>0.5 风电），DUID 无技术元数据

**负电价统计**（DREGION RRP，5 分钟粒度）: SA1 **29.8%**（min −294.71）、VIC1 23.4%、TAS1 21.1%（**min −1000 地板价**）、QLD1 16.7%、NSW1 10.4%。近 1/3 时间负价与"澳洲弃电率全球最高"互证；UIGF 高估 = 弃电时段"报满发"，与文章"弃电预警"商业叙事自洽。

**口径警示（复现文章数字时必读）**: 本实测测的是"官方无约束预测 vs 实际出力"的偏离（含预报误差+弃电），**不能直接对标文章"第三方模型 vs UIGF"的 NMAE 20.5%/12.2%**——后者需自建预测模型才能复现。文章的数据底座可复现，但其模型本身不可。

流程沉淀: `kb/recipes/RCP-20261102-001.md`（下载模板、MMS 解析器、表名速查、对账口径、验证清单）。

## 三、对本项目的价值评估

1. **数据源通道（高价值，已验证）**：AEMO NEMWEB = 全球最容易程序化获取的电力市场数据之一（对比：ERCOT 走 mix 日报 + ERCOT API，CISO OASIS 需拼参数）。若用户将来评估澳洲风电/光伏资产（文章受众场景），场站级出力/预测/价格三层全部免费可得，且时间戳语义清晰（MMS 的 settlement interval）。
2. **文章可作为"对账方法论"样本**：其核心框架（官方基准 vs 自研、全量时段 vs 非事件时段分口径、弃电归因）与用户业务（海外资产投资运营/现货交易支持）直接相关——**这套对账方法论可复用于任何市场**：找官方预测基准（如 AEMO UIGF、ERCOT 的官方 forecast）+ 场站 SCADA + 价格，就能自建对账。
3. **负电价/弃电叙事**：NEM 正午负电价（可低至 -$1000 AUD/MWh 底价）与光伏大发叠加是常态，UIGF 无约束预报在弃电时段"报满发"——这正是"资源预报 ≠ 可发电量"的市场版本，与用户 HCD01 survey 的"格点资源 vs 实际可发"是同一物理问题在不同层的映射。
4. **不追文章的商业服务**：其宣称的"200 场站全量对账报告"可自行复现（数据全部公开），无需调阅。

## 参考

- NEMWEB: www.nemweb.com.au（/REPORTS/ARCHIVE/{Dispatch_SCADA,Next_Day_Intermittent_Gen_Scada,Public_Prices,...}）
- MMSDM 深度归档: www.nemweb.com.au/Data_Archive/Wholesale_Electricity/MMSDM/（2009 起）
- MMS Data Model 表结构文档: AEMO 官网 MMS Data Model（表名/字段权威定义）
- 关联: kb RCP-20261016-001（IEM ASOS 对账管线——同款"格点/模型 vs 实测对账"方法）、ERCOT 主线
