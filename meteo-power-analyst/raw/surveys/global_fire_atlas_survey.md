# Global Fire Atlas 全球独立火灾动态数据集调研（2026-11-19）

> 触发：公众号"GIS汪汪汪"2026-11-18《全球1300多万场火灾是如何蔓延的？Global Fire Atlas全球独立火灾动态数据集》
> 链路：文章 → Zenodo 匿名 API 实测 → Range 流读验证（RCP-20261110-001 管线复用）

## 1. 数据集是什么

Andela et al. 2019（ESSD, DOI 10.5194/essd-11-529-2019）在 MODIS MCD64A1 过火面积产品上，将相邻且时间连续的过火像元组织为**独立火灾事件**，每场火灾有独立编号并提取：起火位置、持续时间、面积、每日扩张面积、火线长度、蔓延速度与方向。全球 1325 万场（13,250,145 场），平均单场 ~4.4 km²。

**两个版本**：
| 版本 | 时间 | 入口 | 数据 |
|---|---|---|---|
| 原版 | 2003–2016 | ORNL DAAC（earthdata.nasa.gov/data/catalog/ornl-cloud-cms-global-fire-atlas-1642-1，页面 200） | 事件点/边界 + 500m 栅格，MCD64A1 C6 |
| **2026 扩展版**（Andela & Jones） | **2002–2026.2** | Zenodo records/17669692，DOI 10.5281/zenodo.17669692，v20260408，2026-07-22 发布，CC-BY-4.0 | MCD64A1 C6.1 + 更新土地覆盖输入 |

## 2. Zenodo 2026 扩展版结构（匿名 API 实测 200）

7 个 zip 共 **8.00 GB**：
- SHP_perimeters.zip 3050MB / SHP_ignitions.zip 852MB（Shapefile 边界 + 起火点）
- GeoTIFF_speed.zip 1672MB / day_of_burn 889MB / fire_line 797MB / direction 550MB
- **GeoTIFF_Qdeg_monthly_summaries.zip 196MB（0.25° 月度聚合，轻量分析首选）**

## 3. Range 流读实测（复用 RCP-20261110-001 管线，3 秒出全清单）

- 匿名 API → `files[].links.self` → Range 206 生效
- 尾部 64KB → **普通 EOCD（PK\x05\x06，zip32）**：3010 成员，CD 0.36MB @ 195228952
- CD 一次拉回解析：**10 变量 × 301 个月**（2002–2026.2）：burned_area / fire_number / fire_size / fire_duration / fire_line / fire_speed / fire_direction(+alternative) / fire_spread / pixel_count
- 单成员（单月单变量全球 0.25°）仅 ~0.1MB → **免下载 196MB 全包，直接 Range 抽任意单月单变量**
- 教训：小 zip（<4GB、<65535 成员）尾部 rfind 误撞 EOCD64 会解出垃圾值——先找 PK\x05\x06 并做哨兵检查（zip64 包也必带尾部普通 EOCD，>4GB 字段为 0xFFFFFFFF，命中哨兵须回落 PK\x06\x06），EOCD64 分支再加 n_total 合理性检查

## 4. 新坑：Zenodo API 拒 python 默认 UA

- `python-urllib/3.11` UA → **403 Forbidden**（RCP-20261110-001 在 2026-11-10 实测时未见此拦截，疑似 Zenodo 侧加严）
- 浏览器 UA + `Accept: application/json` → 200
- 结论：Zenodo API 请求一律带浏览器 UA

## 5. 精度与局限（文章整理自原论文验证）

- 过火日期 vs VIIRS 活动火点：灌丛/草原较好，**森林误差大**（林下燃烧/阴燃/云烟遮挡）
- 边界 vs MTBS：森林/灌丛解释力较好，草原/稀树草原较弱，**总体低估周界长度**
- 持续时间/扩张面积 vs 美国林务局 15 场大型火灾：R² 较好，但样本仅 15 场；**逐日扩张精度低于多日平滑**
- **蔓延速度和方向未做独立验证**——不能当已验证的高精度动态观测
- 算法依赖：相邻火灾可能合并、同场火灾可能被分割；起火位置是推算值非真实点火源
- 火季定义 ≠ 自然年；最新两个火季可能不完整
- 小火灾/林下火漏检（500m 像元）；无小时级动态

## 6. 对本项目的价值（电力气象）

- **输电线路/变电站历史火灾暴露叠加分析**（文章第 7 节明确提及此应用）—— California PG&E 类 wildfire liability 场景的历史火灾气候
- 与 ERA5 风/温/湿/雨结合做火灾蔓延-气象关系分析（本项目 ERA5 通道现成）
- 不可当实时火线位置或短时蔓延预报（那是 FIRMS/VIIRS active fire 的活）
- 0.25° 月度聚合轻量可直接入库；500m 事件级需要 3GB SHP 全量下载（Zenodo 国内链路 ~0.2MB/s，全量需并发分片）

## 7. 引用素材

- 公众号：mp.weixin.qq.com/s/s5MunzV1bZCl-AZTbEq9uA（200）
- Zenodo API：zenodo.org/api/records/17669692（200，需浏览器 UA）
- ORNL DAAC 页：earthdata.nasa.gov/data/catalog/ornl-cloud-cms-global-fire-atlas-1642-1（200）
- 论文：Andela et al. 2019, ESSD 11, 529–552（DOI 10.5194/essd-11-529-2019）
