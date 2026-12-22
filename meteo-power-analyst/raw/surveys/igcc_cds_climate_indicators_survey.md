# CDS 新增 IGCC 全球气候变化指标调研（2026-10-26）

> 调研日期: 2026-10-26
> 触发来源: 微信公众号文章《ECMWF数据商店新增产品：全球气候变化指标》
> （注：原文为图片型长文，正文文本不可提取；调研以 og 导读 + CDS 官方数据集实测为准）
> 官方入口: https://cds.climate.copernicus.eu/datasets/multi-origin-igcc-climate-change-indicators?tab=overview
> 类型: 数据源调研 + 实测（CDS catalogue STAC API 匿名核验 + 下载表单解析）
> 关联: 项目记忆 ECDS 条目（S2S 迁移至 ECDS 的同一平台家族）

## 一句话结论

Copernicus CDS 于 **2026-10-19 上线 IGCC（Indicators of Global Climate Change）**——IPCC AR6 关键气候指标的年度更新数据集（1750–2025，CC-BY-4.0，csv/netcdf，11 项指标），由 Leeds 大学协调的 IGCC 团队（含多位 IPCC 作者）产出。**对 ERCOT 电力主线弱-中相关**：是年度全球政策叙事指标，不进逐时电力建模管线；实测元数据/表单匿名可查，实际下载需 CDS 账号。

## 数据集本质

| 维度 | 实测结果 |
|------|----------|
| 上线时间 | 2026-10-19（STAC published 字段，一周前） |
| 定位 | IPCC AR6 评估指标的年度滚动更新，填补 IPCC 报告周期之间的空档；与 WMO State of the Global Climate 互补 |
| 时间覆盖 | 1750-01-01 至 2025-12-31（pre-industrial 起） |
| 空间 | 全球（-180/-90/180/90） |
| 更新频率 | 每年一次（Annually，随同行评审 IGCC 评估发布） |
| 许可 | **CC-BY-4.0** |
| DOI | 10.24381/51f142e5 |
| 产出方 | University of Oxford（STAC provider）；IGCC author team 协调方 University of Leeds |
| 版本/格式 | 当前 `igcc_2025a`；**csv / netcdf** 可选 |
| FAIR 分 | 96 |

## 11 项指标（下载表单实测的正式变量 ID）

因果链条从源到果：
1. `greenhouse_gas_emissions` — 温室气体排放（排放清单）
2. `greenhouse_gas_concentration` — 大气 GHG 浓度
3. `effective_radiative_forcing` — 有效辐射强迫
4. `earth_energy_imbalance` — 地球能量失衡
5. `observed_global_temperature` — 观测全球温度
6. `temperature_attribution` — 人为变暖归因
7. `co2_budget` — 剩余碳预算
8. `sea_level_rise` — 海平面上升（影响驱动）
9. `marine_heatwaves` — 海洋热浪
10. `land_temperature_extremes` — 陆地温度极端
11. `land_precipitation` — 陆地降水

每个指标含"评估合成值 + 底层输入数据集 + 归因方法"，温度/海平面以相对明确基线的距平表示，不确定性以百分位区间或显式变量给出。

## 获取方式（实测）

- **元数据匿名可查**（2026-10-26 验证）：CDS catalogue STAC API
  `https://cds.climate.copernicus.eu/api/catalogue/v1/collections/multi-origin-igcc-climate-change-indicators` → HTTP 200
- **下载表单匿名可读**：form/constraints JSON 挂在对象存储（cci2-prod-catalogue 桶），含变量清单与许可勾选项
- **实际下载走 CDS retrieve API**（`/api/retrieve/v1/processes/multi-origin-igcc-climate-change-indicators`）：按 ECMWF 惯例**需注册 CDS 账号 + API key**（与项目记忆 S2S→ECDS 同一账号体系）
- ⚠️ 新坑：对象存储域 `object-store.os-api.cci2.ecmwf.int` 的 SSL 证书链本地校验失败（unable to get local issuer certificate），需跳过证书验证（与怀俄明同款处理）；CDS 主域证书正常

## 对本项目的价值评估

- **不进电力建模管线**：年度全球聚合指标，无逐时/逐日分辨率，与 ERCOT 节点级电价/风光缺口的时间尺度不匹配。
- **可用场景**（低优先）：气候背景叙事章节引用（如"人为变暖归因 / 剩余碳预算"的最新官方数字）；`land_temperature_extremes`、`land_precipitation` 的年度极端指标可作为长期趋势佐证图源。
- **平台情报**：CDS/ECDS 产品家族持续扩张（S2S 已迁、IGCC 新上），若后续需要 ECMWF 系数据，统一走 CDS 账号 + retrieve API + catalogue STAC 匿名元数据三层结构——该平台接入模式已在此验证。

## 下载实测（2026-10-26，第二轮）

用户视角：风电长期投资收益分析的气候背景。实测通道与结果：

- **CDS retrieve 匿名试探**：`/api/retrieve/v1/processes/.../execution` → **HTTP 401 authentication required**，正式通道需注册 CDS 账号 + API key（.env 无 ECMWF key）。
- **匿名替代通道（已打通）**：IGCC 团队同款数据存档在 Zenodo——`"Indicators of Global Climate Change"` 精确短语搜到 [doi:10.5281/zenodo.21494229](https://doi.org/10.5281/zenodo.21494229)（**Indicators of Global Climate Change 2025**，即 IGCC-2025a，与 CDS 版本号一致），CC-BY-4.0，单 zip 1.50 MB，Zenodo API 需 Referer 头（既有坑），下载时 IncompleteRead 截断重试 1 次成功。
- **已落盘**：`data/igcc/data-IGCC-2025a.zip` 解包 125 文件（`data/CDS/csv/` + `data/CDS/nc/` 双格式，文件名 `{indicator}_{domain}_{type}_{...}_IGCC-2025a.csv`）。
- **数据结构抽查**：
  - `temperature-observed` 年表 1850–2025（176 行，2 列）：**2025 年 GMST 距平 +1.391°C**（相对 1850–1900）；
  - `temperature-extremes-land`（228 行）：ERA5/HadEX3 多数据集堆叠的 txx 极端高温距平；
  - `co2-budget`（315 行）：参数组合 × dT 目标 × likelihood × 剩余碳预算(GtCO2) 的矩阵表，任意组合可查。

## 对风电长期投资收益的适配性（用户关注点）

- **关键缺口：11 项指标无风速/风资源项**——IGCC 是气候系统因果链（排放→浓度→强迫→能量失衡→温度→归因→碳预算→影响驱动），不含长期风速趋势。风电收益分析的"资源项"仍需 ERA5 100m 风（CDS，需注册）或项目已有数据；IGCC 不能替代。
- **可用的三个点**：
  1. `temperature-extremes-land`（Txx 高温趋势）→ 风机高温降容/夏季出力折减的气候趋势背景（ERCOT 高温尖峰可靠性论证）；
  2. `temperature-attribution`（人为变暖 +1.39°C、GWI 10 年速率）→ 气候风险披露（TCFD/物理风险情景）的官方锚点数字；
  3. `co2-budget`（多情景矩阵）→ 1.5/2.0°C 情景下政策强度预期，长期电价情景的外生叙事支撑。
- 数据形态：年度、全球/陆地聚合——只进投资叙事与压力测试背景层，不进 ERCOT 逐时建模管线。

## 风资源缺口补齐（2026-10-26，第三轮，用户提示）

用户指出 ERA5 可经 **Open-Meteo Historical Weather API** 匿名获取（免 CDS 注册），实测打通：

- 端点 `archive-api.open-meteo.com/v1/archive`，后端 ERA5，1940 年起逐时，**匿名免费**；注意默认风速单位 km/h，必须传 `wind_speed_unit=ms`（否则 100m 年均"29 m/s"实为 29 km/h ≈ 8.1 m/s 的量级陷阱）。
- 实测拉取 ERCOT 两大风电区 **1940–2025 100m 年均风速**（Panhandle 35.19N/101.45W、West TX 31.95N/102.15W，10 年段 9 请求/点）：
  - Panhandle：前 30 年 7.75 vs 后 30 年 7.78 m/s，全时段趋势 **+0.011 m/s/decade**，年际波动 6.80–8.31（±10%）；
  - West Texas：7.11 vs 7.15 m/s，趋势 **+0.010 m/s/decade**，波动 6.20–7.92；
  - 两点一致结论：**86 年记录无实质长期趋势，pre-1979 与 post-1979 均值几乎相同**——风电投资 P50 的历史不稳定主要来自年际波动（±8–10%）而非气候趋势；1941 最低、1951 最高均在早期，解读 pre-1979 段需谨慎（ERA5 卫星同化 1979 起才完整）。
- 落盘：`data/era5_om/era5_100m_annual_{panhandle,west_tx}_1940_2025.csv` + `era5_100m_annual_wind_1940_2025.png`（趋势图，含 11 年滑动与 1979 分界线）。
- 对投资分析的意义：IGCC 提供气候叙事（变暖/碳预算/极端温度），ERA5-100m 提供风资源年代表（P50/P90 长期稳定性论证），两套数据在 Open-Meteo（免费）+ Zenodo（免费）双匿名通道齐备。
