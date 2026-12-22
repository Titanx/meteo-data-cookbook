# NASA/NSIDC 三条数据更新调研：NSIDC-0813 雨雪相态、MODIS C7、Terra 停测（2026-11-24）

> 触发：公众号“地理资料库”2026-11-23《NASA连发3条更新：雨雪AI数据、MODIS雪冰V7、Terra观测将结束》
> 性质：**数据源 / 版本与观测连续性公告**，与本项目的数据源纪律直接相关；三条均**不在当前电价主链路上**
> 链路：公众号 → NSIDC 数据集页 / 产品目录 / 数据更新公告 + NASA Terra 官网交叉核对（未下载数据、未逐字段核验用户指南）

## 1. 三条更新的官方事实

### 1.1 NSIDC-0813 V1：ATMS + 迁移学习的降水相态与雨强

- 全名：**MEaSUREs Precipitation Phase and Rate from ATMS Passive Microwave Observations and Earth System Models using Transfer Learning, Version 1**；DOI **10.5067/TTGNO8A5K233**；引用格式 Garshasbi, M., Subedi, B. & Ebtehaj, A. (2026)。
- 产品：沿 Suomi-NPP **ATMS** 扫描带的近地表**降水相态（雨 / 雪 / 晴）**与**总降水率**；官方框架 **TLP-R2S**，属监督式机器学习，把**再分析资料的先验迁移到卫星被动微波观测**。
- 规格：时间覆盖 **2012-01-01 ~ 2023-12-29**，时间分辨率 **101 min**（沿轨），空间分辨率约 **15 km × 15 km**，WGS84 / EPSG:4326，全球，**netCDF-4**。
- 文件内含 ATMS 亮温与入射角、用于训练 TLP-R2S 的 ERA5 辅助变量，以及供比较的 **ERA5 平均降雪率与总降水率**；数据集页列出的平台还包括 CloudSat（CPR）、GPM（DPR）、ERA5 与模式。
- 获取：免费 Earthdata Login 必需；Earthdata Search、HTTPS 虚拟目录、`earthaccess` 库，或 **us-west-2 区域内**带 S3 凭证直读 Earthdata Cloud。
- **公众号未提但很重要**：覆盖止于 2023 年底，不能用于本项目 2025/2026 的事件；训练先验来自 ERA5，因此**不是独立于再分析的观测真值**，拿 ERA5 做验证会循环论证。

### 1.2 MODIS 积雪 / 海冰产品 V7（Collection 7）

- 官方公告 2026-11-19：V7 **科学算法沿用 V6.1 reprocessing**，差异来自**输入 L1B 定标变化、新版陆水掩膜、更新的定位 LUT**，文件格式改为 **HDF5**（产品页写 HDF-EOS5）。
- **关键变量删除**：`MOD10A1` V7 不再包含 V6.1 的**雪反照率层**。我用产品目录的参数列交叉核对过：V61 行是 `ALBEDO | SNOW COVER`，V7 行只有 `SNOW COVER`——公众号这一点属实且可独立验证。
- **不升级、继续 V6.1 的六个产品**：`MOD10A2`、`MOD10C2`、`MOD10CM`、`MYD10A2`、`MYD10C2`、`MYD10CM`（均为 8 日 / 月合成）；其余产品的 V6.1 将在未来数月从 NSIDC DAAC 退役，**退役后数据不可再取，文档仍保留**。
- 时间范围：Terra 产品 2000-02-24 起，Aqua 产品 2002-07-04 起；官方 FAQ 说明 C6 与 C6.1 积雪/海冰产品可合用；VIIRS 产品设计上保持与 MODIS 相同的时间分辨率与空间范围以便连续性。
- 获取需 Earthdata Login；NSIDC 目录同时列出 V7 与 V61 条目，处于交替期。

### 1.3 Terra 停止新增科学观测

- NSIDC 用户公告 **2026-11-18**：Terra 向 NSIDC DAAC 输送新科学数据将于 **2026-12-01（2026/335）** 停止；**历史档案继续可用**，依赖持续更新的用户应尽快转向替代产品。
- NASA Terra 官网新闻 **2026-11-19**（*Terra Science Ends on December 1, 2026*，作者 Nyssa Rayne）：原因是平台系统老化、轨道漂移；多个 NASA 及其他卫星任务将延续其记录，并给出 **MODIS → VIIRS** 衔接资源与 2026-11-24 的 post-MODIS 网络研讨会入口。
- **两处需要自己补证**：这两页都**未说明 Aqua 的任务安排**（公众号也提示另查），也未在 Terra 新闻页直接写“历史数据免费”；NSIDC 公告只写“archive of historical data will remain available”。

## 2. 公众号转述核对结果

| 公众号说法 | 官方核对 |
|---|---|
| NSIDC-0813 覆盖 2012-01-01 ~ 2023-12-29、约 15 km、netCDF-4、需 Earthdata 登录 | ✅ 全部一致；补充时间分辨率 101 min 与 DOI |
| TLP-R2S 把再分析先验迁移到卫星观测 | ✅ 一致，且数据集页明说 ERA5 辅助变量参与训练 |
| MODIS C7 算法不变、差异来自定标 / 陆水掩膜 / 定位、格式 HDF5 | ✅ 一致 |
| MOD10A1 V7 去掉雪反照率层；六个 8 日/月产品仍 V6.1 | ✅ 一致，产品目录参数列可独立验证 |
| V6.1 未来数月退役 | ✅ 官方未给具体日期，需持续盯公告 |
| Terra 2026-12-01 停止新观测，历史数据保留 | ✅ 一致（官方未在该页承诺“免费”） |

## 3. 对本项目的实际影响

**当前主链路：无直接影响。** 逐项核对结果：

- `RCP-20260907-004`（ASTER GDEM v3 / ASTWBD）虽然平台也是 **Terra**，但用的是**已完成的静态历史 DEM 产品**，不是 MODIS 雪冰 C7 系列，也不依赖 2026 年后的新增观测；本次三条更新**不改变该流程**。需要注意的只是 Terra 停测意味着不再有新 ASTER 采集，与已归档的 GDEM v3 无关。
- 项目当前**没有**使用 MODIS 积雪 / 海冰 / 雪反照率，`kb/examples/datasource_matrix.md` 中也没有这些条目。`MTD-20260718-002` 的 `snow`（积雪深度 mm）来自 Meteostat，`examples/nasa_power_params.md` 的 `FRSNO` 来自 NASA POWER——两者都不是 MODIS，不要混。
- 降水侧现用 GPM IMERG（`RCP-20260907-001`）、MRMS（`RCP-20260927-001`）、PARDIG（`RCP-20261114-001`）；NSIDC-0813 是**另一种相态产品**，不替代其中任何一个。

**候选价值（低优先级，暂不进矩阵）**：
- NSIDC-0813 的雨雪相态理论上可用于冬季事件里区分雨/雪对负荷与光伏积雪的影响，但**数据止于 2023-12-29**，无法覆盖本项目 2025/2026 的样本年；且训练用 ERA5，不能当独立真值。若要试，只能做历史机制分析，不做预报验证。
- MODIS 雪盖/反照率若将来用于组件积雪损失建模，需注意 **V7 已无反照率层**：需要反照率就必须赶在 V6.1 退役前取数归档，或改走 VIIRS；这与 PARDIG/SatWeave 那种“历史档是两版拼接”的断点问题同类。

## 4. 值得抽成纪律的三条方法论

这三条比数据本身更有价值，且与项目已有坑条目同构：

1. **算法不变 ≠ 数值不变**。C7 沿用 C6.1 算法，但输入定标、陆水掩膜、定位 LUT 一变，产品值就变。对应 `PIT-20260930-003`（同段换版 FLASHFlux→SYN1deg）、`PIT-20260929-003`（逐 lead 同质性）、`CONCLUSIONS.md` §4 的“版本漂移/同质性”规范。跨版本拼接前必须做重叠期对照，不能按“同系列”直接续。
2. **升级版本时必须做字段级 diff**。“只改下载地址和版本号”在本例会直接踩空雪反照率层——脚本不报错、结果缺变量。现有 lint 不检查数据字段；【2026-11-27 已抽成 `pitfalls/PIT-20261127-001`（draft，含退役落盘纪律）】，本节降级为出处。
3. **产品退役 = 不可复现风险**。NSIDC 明说 V6.1 退役后数据不可再取、文档保留。项目 `data/` 不进版本库，若流程依赖即将退役的版本，必须在退役前把原始文件落到本地并登记来源；否则将来只有文档、没有数据。这与“原始响应按源落盘、口径修正只在派生层”的既有纪律一致。

## 5. 与 WeatherDreamer 调研的交叉点

昨天写入的 `weatherdreamer_world_model_survey.md` 里，ATMS 是最关键的观测系统之一：WeatherDreamer 的**微波温度探测通道**一阶背景偏差达 GSI 的 1.8—4.6 倍，而**水汽通道**只有 1.04 倍。NSIDC-0813 用的是同一台 ATMS，但目标是**降水相态/雨强**（更接近水汽与云物理一侧），不能把两个结论互换。两者共同提醒：**同一个传感器在不同反演任务上的可信度完全不同**，必须按变量分别验证，不能按平台一概而论。

## 6. 引用素材

- 公众号：mp.weixin.qq.com/s/oSwIGy7q9wZoIaYVZoQdeg（地理资料库，2026-11-23 17:21 北京）
- NSIDC-0813 V1：https://nsidc.org/data/nsidc-0813/versions/1（DOI 10.5067/TTGNO8A5K233）
- MODIS V7 公告：https://nsidc.org/data/user-resources/data-announcements/new-versions-released-moderate-resolution-imaging-spectroradiometer-modis-version-7
- MODIS 产品目录：https://nsidc.org/data/modis/data；MOD10A1 V7 产品页：https://nsidc.org/data/MoD10A1
- NSIDC 数据更新（Terra 用户公告，2026-11-18）：https://nsidc.org/data/data-programs/nsidc-daac/data-updates
- Terra 官网：https://terra.nasa.gov/news/terra-passivation-on-december-1-2026
- 衔接资源：NASA Earthdata《From MODIS to VIIRS: Continuing the Legacy》；《Continuity After MODIS》（2026-11-24 网络研讨会）
