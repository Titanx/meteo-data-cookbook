# ClimateSET（ECMWF × EIB 气候灾害筛查工具）调研（2026-12-04）

> 触发：公众号 2026-12-04《ECMWF与欧洲投资银行合作推出ClimateSET》（发布于 12-03 夜）
> 性质：**气候风险筛查 Web 工具 + 配套公开指标数据集**，不是取数 API；与项目主线（气象→电力）**间接相关**（气候尺度/金融筛查，非日前-小时级）
> 链路：公众号 → climateset.climate.copernicus.eu 主页/user-guide（SPA 正文从 Next.js 载荷解码）→ 底层 CDS 数据集 + 偏差订正预印本核对
> 结论先行：**工具免费开放、无需账号就能筛查和下载报告；但真正可复用的是它背后的“ClimateSET 指标数据集”（CDS 上，46 个指标/IDS 偏差订正/70 个模拟）**。对本项目只作气候背景层参考，不进主链路、不进矩阵

## 1. 工具是什么（已核实）

- 由 **EIB + Copernicus Climate Change Service（C3S，ECMWF 代表欧盟委员会实施）** 联合开发；域名 `climateset.climate.copernicus.eu`，主页 200；定位是**气候灾害筛查（EU Taxonomy 气候委托法案附录 A）**，服务金融/投资机构的初步风险评估，**不是**精细风险评估的替代品。
- 三步流程：选行业 + 资产寿命（年份，最远 2100）→ 最多 10 个地点（经纬度）→ 出筛查报告（可下载、可分享 URL）。两个模式：Screening（按行业过滤指标）与 Exploring（不看行业，自由查看任意灾害/指标地图）。
- **无需账号**：FAQ 有"Do I need an account? Is it free?"条目，主页标 open/free；输出为**汇总报告 + 分享链接**；工具页面自身无业务 API（页面源码 API 关键词 0 命中）——**但底层指标数据是公开 S3 上的 Zarr 库，见 §4b（原先"没有数据 API"的判断已被实测推翻）**。
- 公众号说的"66% 模型一致即标橙色"是简化：user-guide 的标记规则基于**两层判据**——预测信号的稳健性 + 与历史内部变率的对比，橙色覆盖 6 类结果中的前 3 类（含"方向不确定但有变化"）。

## 2. 底层数据与指标（这才是可复用的部分）

| 域 | 历史参考 | 未来集合 | 分辨率 | 情景 |
|---|---|---|---|---|
| 欧洲 | **CERRA** 欧洲区域再分析 | **70 个 EURO-CORDEX** 区域气候模拟 | 参考 ~0.05°/5.5 km；未来 ~0.12°/12 km | RCP8.5 / RCP4.5 |
| 全球 | **ERA5** 再分析 | **CMIP6** 全球模式集合 | ~0.25°/25 km；部分插值到 1.0°/100 km | SSP5-8.5 / SSP2-4.5 |

- **46 个气候灾害指标**，按行业—灾害映射筛选；统一用 **IDS（Indicator Delta Scaling）** 做偏差订正（预印本 `egusphere-2026-5966`，已核对 200），覆盖热/旱/ flood/风/火等 EU Taxonomy 灾害（部分灾害如 solid mass 尚未上线）。
- 气候期：参考期 **1991–2020**，未来 **2021–2050 / 2031–2060 / 2041–2070 / 2051–2080 / 2061–2090 / 2071–2100**（30 年窗口、相互重叠；寿命选择决定覆盖到哪一段）。
- **内部变率阈值**有明确公式：`g = sqrt(2/30) × 1.645 × D1yr`，D1yr 是去趋势历史期年际标准差；sqrt(30) 把年波动缩到 30 年均值、sqrt(2) 对应两个 30 年均值之差、1.645 是 90% 置信度——信号超过 g 才算"显著变化"。这个阈值思想可复核、可迁移。
- 底层数据集在 CDS 均有产品页并 200：CMIP6 projections、CERRA、ERA5 single levels、CORDEX；**ClimateSET 指标数据集本身也 announced 在 CDS**（user-guide 原文"The ClimateSet Indicator dataset is available in the Copernicus Climate Data Store"），但页面未给具体 dataset ID，本轮未定位到直接下载入口。
- 分辨率口径提醒：网页地图是网格单元值，工具按输入坐标定位到 grid cell；不同域/数据集分辨率差一个量级（5.5 km vs 12 km vs 25 km vs 100 km 插值），跨 European/Global 比较必须先对齐口径。

## 3. 对本项目意义（判定）

- **不进主链路、不进矩阵**：项目是小时/日前—D-1 的 EO×电价链路；ClimateSET 是 30 年尺度的气候风险筛查（资产寿命到 2100），时间尺度与用途完全不同；它的指标（热浪日数、干旱、强降水等）不是辐照/风场/电价驱动变量。
- **可借鉴的两点方法**（未抽 kb，已有纪律的应用）：
  1. **显著性阈值 = 信号 / 内部变率**：`g = sqrt(2/N)×1.645×σ_interannual` 是"变化是否超出噪声"的可复核判据——与项目 `PIT-20261127-001` 的字段级 diff、`MTD-20261127-002` 的指标绑定同族：**"显著"必须有显式阈值定义**，而不是看图说话。
  2. **橙色 ≠ 结论，是"需要进一步评估"的分诊信号**：工具明说只做 screening、不替代本地精细评估——与项目 SKILL 分诊树、`MTD-20261127-001` 扩展节"验证覆盖 ≠ 本地精度"完全同构。
- **如果将来做气候韧性背景**（如 ERCOT 长期热/风资源变化对充裕度的影响），可考虑从 CDS 取它的 46 指标产品作为标准化背景层；但需先定位 dataset ID 与许可，且不能把 30 年统计直接当日尺度驱动。

## 4. 不确定 / 待补

- 未实际运行筛查（需选地点/行业交互），公众号"66% 标橙"与 user-guide 六类判据的精确映射未逐条核对。
- ClimateSET 指标数据集在 CDS 的**具体 dataset ID / 下载页**未定位（user-guide 只有文字链接指向 CDS 首页）；未验证能否匿名下载指标 NetCDF。
- FAQ 折叠内容（账号/许可/数据可否分享）只从标题与正文交叉推断"免费无需账号"，未逐条展开阅读。
- 未抽 kb：两条方法点均为已有纪律的应用，且缺项目内实测配对。

## 4b. 实地上手（2026-12-04）：底层指标 Zarr 匿名公开——更正"没有数据 API"

> 用户让"去一下看看"，实际挖前端脚本后**推翻§1 的"没有数据 API"结论**：工具的地图/筛查值来自一个**公开 S3 桶上的 Zarr v2 指标库**，匿名 HTTP 200，不需要账号、不需要 CDS key。

- **数据入口**（从前端 chunk `0uq782bvhbews.js` / `425j3hjayv9g8.js` 反出）：
  - 基址 `https://s3.waw3-1.cloudferro.com/lobelia-public-arco/eib-prototype`
  - 指标库 `v1.2/{domain}/{indicator_lowercase}/geoChunked.zarr`（Zarr **v2** consolidated：`.zmetadata`）
  - domain 仅两种：`cmip6`(全球) / `cordex-eur`(欧洲)；情景维 2（SSP/RCP 高低两档），`quantile` 维 3（0.25/0.5/0.75），`time` 维 7（reference + 6 个未来 30 年段）
  - 另有 `v1.0/parquets`（点位时间序列，路径未验证成功）
- **实测取元数据成功**：`cmip6/dtx35/geoChunked.zarr/.zmetadata` 200（11,286 B）、`cordex-eur/dtx35/geoChunked.zarr/.zmetadata` 200（14,477 B）；produced_by = **Lobelia Earth, S.L.**，cmip6 分支 commit e9f43c1（2025-12-09）、cordex 分支 a4f791e（2026-10-27）。
- **Zarr 数组结构**（以 `dtx35`=温度>35℃天数为例）：主变量 `dtx35` / `dtx35_absolute_change` / `dtx35_relative_change` / `dtx35_natural_variability`，附 `agreement`（模型一致度）、`change_robustness`、`robust_change`、`flagged`（橙色标记）、`time` / `scenario` / `quantile` / `lat` / `lon`；形状 (3 quantile × 7 期 × lat × lon × 2 情景)，chunk (3,7,32,32,2)，blosc 压缩。全球 lat/lon = 181×360（1°），欧洲 = 507×1096（0.05°，GeoTransform -58.225/75.425）。`time` units = days since 2005-01-01；指标 units = d（天）。
- **46 个指标代码清单**（前端硬编码，按灾害族）：Te 温度 `H01_Te_A: dTx35,dTx40,dTx45,dTx50,TXx_rp50,dWS90p,sHW99p,nHW99p`、`H02_Te_A: dCS10p,dTn0`、`H03_Te_A: dFWIEFFIS,dFWI90p`、`H04_Te_C: dTn20,HDD,TXx,GSL,GDD,CDD`、`H07_Te_C: sevTHSI,modTHSI`、`H08_Te_C: dtdT,dTR`；Wi 风 `H10_Wi_A: Windx10_RP50`、`H13_Wi_C: Windx100,Windx10,Windm100,Windm10`；Wa 水 `H14_Wa_A: mSPI6,sSPI6,mSPI3,sSPI3,mSPI12,sSPI12`、`H15_Wa_A: dR10,dR20,dR50,Rx1day_RP50,Rx1day`、`H17_Wa_A: SLx_RP50`、`H18_Wa_A: Rx5day`、`H20_Wa_C: Raccm,nWD1`、`H23_Wa_C: dR1,PCI`、`H27_Wa_C: PAI,PET`。So（固体质量）类未上线。
- **对项目的意义更新**：这批 Zarr 是"可直接读值的 30 年气候指示指标"，若将来做 ERCOT 长期热/风/旱背景，可**按需切片读取**（Zarr + HTTP Range，无需下全量、无需 CDS 账号），比 CDS 原生 CMIP6/CERRA 省去自己算指标的步骤；仍属气候背景层，不是日前-小时级驱动。
### 4c. 端到端读值实测（2026-12-04，装好 numpy/numcodecs 后）

**绕开 zarr-python/fsspec 的 HTTP 依赖，用标准库 + numcodecs 直解 Zarr v2 chunk 成功**（本机 pip 索引配置坏，numpy 等 wheel 是靠 PyPI JSON + 并发 Range 手动下载装的；zarr-python 走 fsspec→aiohttp 依赖链未装全，但不需要它）：

- chunk key 规则：`维度索引用点分隔`（`latitude/0`、`dtx35/0.0.{lat//32}.{lon//32}.0`），**不是** PARDIG 那种 `c/0/0/0`；坐标 `time` 的 chunks=[1]，7 个气候期要逐块读 `time/0`…`time/6`。
- 主数组 `dtx35` (3 分位数 × 7 期 × 181 lat × 360 lon × 2 情景)，单 chunk 3×7×32×32×2 = 43,008 个 f8，blosc/lz4 压缩后约 89 KB——**HTTP Range 按格点取一个 chunk 即可，无需全量**。
- **ERCOT 格点实测**（31°N, −99°W → i=121, j=81，chunk 3.2、offset 25/17）：
  - 历史内部变率 σ(`dtx35_natural_variability`) = **8.42 天/年**
  - >35℃ 天数（集合中位数，1991–2020 基准期两情景相同）：**52.8 天/年**
  - 七个气候期按 `time` 坐标解码（days since 2005-01-01，取各期中心年；2026-12-05 重读更正，原行期标签错位且漏一期）——低排放档 / 高排放档：参考期 1991–2020 **52.8 / 52.8**；2021–2050 **72.4 / 73.8**；2031–2060 76.7 / 81.8；2041–2070 81.8 / 87.3；2051–2080 83.5 / 95.2；2061–2090 89.0 / 105.6；2071–2100 92.3 / **116.9** 天/年
  - 情景列归属是**推定**：`scenario` 坐标数组不带名称标签，按"低值在前 = SSP2-4.5、高值在后 = SSP5-8.5"对应，引用前应从前端指标定义再核一次
  - 量级自洽：德州现有 >35℃ 天数约 50 天、高排放情景世纪末翻倍——可作为未来极端热背景的可引用数字（标注为 ClimateSET/CMIP6 集合中位数，非本地实测）。
- 仍未实测：parquet 点位库路径、许可声明（S3 对象未见 LICENSE，工具页 CC 归属未核实）；zarr-python 直连链路（依赖未装全，但标准库路径已够用）。

**可复用取数配方**：`GET {S3}/v1.2/{domain}/{indicator}/geoChunked.zarr/.zmetadata` → 从 `.zarray` 取 chunks/compressor/dtype → 按目标格点算 chunk 索引 → `GET .../0.0.{ci}.{cj}.0` → `numcodecs.get_codec(compressor).decode()` → `np.frombuffer(..., dtype).reshape(chunks)` → 取 offset。此配方在本机已跑通（无需 GCP/CDS 账号）。

## 5. 结论

金融/投资导向的气候灾害筛查工具，工具免费、报告可下载；**更正**——底层 46 指标的 Zarr v2 库实际匿名公开在 CloudFerro S3（§4b 实测 200、§4c 端到端读出 ERCOT 格点数值），无需账号即可按格点切片读取，比工具本身更有复用价值。对本项目仍仅气候背景与方法参照，不进矩阵、不改 skill。

## 引用素材

- 公众号：《ECMWF与欧洲投资银行合作推出ClimateSET》（mp.weixin.qq.com/s/Z9GkVkxVcMjnStv7eOoSMQ，2026-12-04）
- 工具主页：https://climateset.climate.copernicus.eu/ （200）；user-guide：https://climateset.climate.copernicus.eu/user-guide （200，正文从 Next.js JSON 载荷解码）
- 底层数据：CDS `projections-cmip6`、`reanalysis-cerra-single-levels`、`reanalysis-era5-single-levels`、`projections-cordex-domains-single-levels`（均 200）
- 偏差订正方法：https://egusphere.copernicus.org/preprints/2026/egusphere-2026-5966/ （Indicator Delta Scaling，200）
- 交叉参照：`kb/methods/MTD-20261127-001.md`（含验证覆盖≠本地精度节）、`kb/methods/MTD-20261127-002.md`、`kb/pitfalls/PIT-20261127-001.md`
