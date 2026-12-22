# Survey: EC-CDS 新增 GWSC 全球地下水储量变化数据集

- **来源文章**: https://mp.weixin.qq.com/s/xGFqU8qdokg1b5S4bTeCnQ （标题 "EC-CDS新增：全球地下水储量变化数据集"，2026-10-28，约 200 字数据通报文；curl 被微信风控拦截（302 nwr_flag=1），经真实浏览器抓取成功）
- **调研日期**: 2026-11-04

## 1. 文章核心转述

- CDS 新增 GWSC（Groundwater Storage Change）数据集：卫星重力反演，2002-04 ~ 2023-09，0.5° 逐月储量异常
- 入口：cds.climate.copernicus.eu/datasets/satellite-groundwater-storage

## 2. 溯源核验（CDS catalogue API 匿名实测）

- **数据集真实存在**：catalogue 端点 `GET https://cds.climate.copernicus.eu/api/catalogue/v1/collections/satellite-groundwater-storage` 匿名 200
  - 全称 "Groundwater storage change data from 2002 to present derived from satellite gravimetry observations"
  - temporal: **2002-04-04 ~ 2023-09-30**（与文章一致）；0.5° 全球；mm 等效水高 + **不确定度场**；ECV Level-4 产品，Provider C3S
- **姊妹产品**：`satellite-terrestrial-water-storage`（TWSA，2002-04 ~ **2025-09**，更新到 2025-09 比 GWSC 新 2 年——GWSC 落后是因为需先齐 TWSA 与各分量）
- **方法链**：GRACE/GRACE-FO 重力反演 TWS，质量平衡法减去雪水当量/根区土壤水/冰川/地表水分量 → 地下水分量；同路线学术版 = **G3P**（ESSD 2026, essd-18-7787-2026）；C3S 海报证实 "Groundwater Storage Change: new product, first version in 2026"
- **可得性等级：注册级（免费）**——catalogue 元数据匿名可查，下载需 CDS 账号 + API key（本机未配置 .cdsapirc，未实测下载）；CDSE 账号免费注册

## 3. 坑与注意事项

1. **覆盖期到 2023-09 就停**（当前版本），且 GRACE 卫星 2017-06~2018-05 断档（GRACE→GRACE-FO 交接）+ 月度常规漏测，序列不连续是物理性的
2. TWSA（同服务姊妹产品）更新到 2025-09；要"最新"别拿 GWSC
3. 0.5° 月度、异常值（相对长期均值）非绝对储量；大流域尺度信号可靠，单格点小流域噪音大（重力反演本质）
4. 数据集页面是 SPA，curl 抓 HTML 拿不到内容——用 catalogue API 端点（见上）直接查元数据更稳（此技巧 kb 未记录过，本次新增）
5. 微信文章本身无水分，但属于 CDS 生态通报——真正的数据文档在 CDS 页面 + ESSD G3P 论文

## 4. 对本项目价值判定

**低相关（仅记录，不建管线、不进数据源矩阵）**：
- 主线（气象→能源：风光功率/电网/降水）无使用场景；地下水储量对能源的间接关联（干旱→水电）核心变量是河川径流而非地下水
- 价值点仅在于：若将来做极端干旱对电力/农业的系统影响分析，GRACE 系地下水亏损是可选的干旱强度代理变量之一，且这是 C3S 运营化产品（license 明确、带不确定度）
- 与既有 kb 关系：CDS 下载流程已在项目有实践（ERA5）；本次增量 = catalogue API 匿名元数据端点技巧 + GWSC/TWSA 产品谱系

**结论**: 观察层文章，收坑清单与 API 技巧，不动矩阵。

## 5. 相关条目

- `[RCP-20261026-001]`（ERA5 逐时→日聚合口径与 CDS 数据实践）
- `raw/surveys/cora_noaa_coastal_reanalysis_survey.md`（同月另一篇数据通报文的判定参照：那边有明确能源场景所以进了矩阵，本篇无）
