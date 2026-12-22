# Survey: NOAA CORA 沿海海洋再分析（西海岸/夏威夷/南阿拉斯加扩展）

- **来源文章**: https://mp.weixin.qq.com/s/41Bz2MRltalOwLpxPVRF-A （公众号 ControlRun，AI 拆解号，2026-11-03）
- **宣称的原文**: "NOAA expands groundbreaking flood risk visualization capabilities"，NOAA National Ocean Service News，2026-10-27
- **调研日期**: 2026-11-04

## 1. 文章核心转述（AI 拆解，需溯源）

- NOAA 把 CORA（Coastal Ocean Reanalysis）扩展到美国西海岸、夏威夷与南阿拉斯加
- 45 年+（1979-2025）验潮站水位，模拟沿岸每 500m 的历史水位与波浪
- 覆盖全国约 65% 沿海社区；月度高潮洪水展望从 66 个验潮站扩展到每 500m，可提前最多一年

## 2. 溯源核验

- **原文现状**: oceanservice.noaa.gov/news/oct26/noaa-expands-flood-risk.html 抓到 200 但返回 404 页 —— NOAA 正处政府停摆期（页面上有 "The U.S. government is closed. This site will not be updated" 横幅），新闻页已不可直接访问；WebSearch 快照证实原文存在且开头与文章转述一致
- **官方一手源（实测可得）**:
  - S3 数据桶: `https://noaa-nos-cora-pds.s3.amazonaws.com/`（NODD 匿名桶，无需注册/key）
  - README（桶内）: 含 Domains/Change Log/Known Issues/目录说明
  - InPort 元数据: https://www.fisheries.noaa.gov/inport/item/75048
  - 官方 notebook: github.com/NOAA-CO-OPS/CORA-Coastal-Ocean-Reanalysis
  - 论文: repository.library.noaa.gov/view/noaa/75722（"Filling the gaps between tide gauges"，44 年逐时水位 400-500m）
- **核验结论**: 文章转述基本忠实；但"每 500 米"仅对 GEC 域，新 PAC 域是 **~200m**（比文章说的更细）

## 3. CORA 是什么

模式再分析：ADCIRC（水位）+ SWAN（波浪）耦合，同化 CO-OPS 验潮站验证过的逐时水位。**是模式输出不是观测**（文章没有误导这点）。两个域：

| 域 | 范围 | 时期 | 分辨率 | 规模 | 发布 |
|----|------|------|--------|------|------|
| GEC | 东/墨西哥湾/加勒比 | 1979-2022 | ~500m | 40TB | v1.1（2024）；v1.1.1（2026-06 重算波浪） |
| PAC | 西海岸+东南阿拉斯加+夏威夷 | 1979-**2025** | **~200m** | 40TB | **v1.1.1，2026-10 首发**（即本新闻） |

## 4. 数据可得性实测（2026-11-04，S3 桶）

- 匿名 `?list-type=2` 可列桶，HEAD/GET 可下（autoindex 走 index.html）
- 结构：
  - `cora_gec/500m_grid/water_levels/500m_grid_zeta_YYYYMMDD.nc` **逐日文件 ~226MB/天**
  - `cora_gec/500m_grid/derived_products/`: daily_max（月包 ~280MB）/ monthly_statistics / peaks_over_threshold
  - `cora_{gec,pac}/native_grid/water_levels/`: ADCIRC 原生三角网格 fort.63（年度 map.nc ~12GB；4 年 timeseries ~49GB；maxele 年度 ~53MB）+ **zarr/ 目录（云原生）**
  - `cora_pac/native_grid/waves/`: swan_*（DIR/HS/TP 等 bulk 波参数，同 fort.63 组织）
  - 根目录 `CORA_intake.yml` / `CORA_intake_zarr3.yml`（intake+xarray 直接开，免下载整包）
- HEAD 实测: `cora_pac/native_grid/water_levels/maxele.63_2025.nc` 53.5MB，Last-Modified 2026-09-30

## 5. 坑清单（官方自曝，用前必读）

1. **版本弃用史（引用任何 CORA 趋势前先查版本）**：v0.9（同化观测少）、v1.0（**错误长期趋势**）、v1.1（GEC 波浪极端事件低偏+相位滞后，2026-06 修）全部 deprecated；当前唯一可用 = v1.1.1
2. GEC 波浪 Hs/Tp 在 2001-11 与 2004-08 平线（气象强迫文件损坏）
3. **PAC 水位有 ~16 小时周期振荡伪影**（全域全时段，2011-01、2019-01 最强）
4. **PAC 水位在 2009-06~12、2019-03~08 与多个验潮站偏差达数十分米**
5. 两域时段不一致：GEC 止于 2022、PAC 到 2025（合并分析注意）
6. 投影是 EPSG:5070（Albers），水位基准 MSL，下载数字文件即可确认
7. NOAA 处于政府停摆期：官网新闻页 404/停更，但 NODD S3 数据服务仍在线（2026-11-04 实测）

## 6. 对本项目价值判定

**低-中相关（观察层 + 备用源）**：
- 主线（气象→能源）关联点：**SWAN 波浪参数（Hs/Tp）对美国沿海/海上风电的运维气象窗、波浪载荷分析直接可用**——若将来做 offshore wind 场景，这是免费免 key 的 40TB 级一手源
- 口径警示再添一例：与 Meteostat MOSMIX（中国站 prcp 100% 模式值）、MMEMS 同理——**"高分辨率模式再分析 ≠ 观测"**，CORA 官方 Known Issues 自己列了模式偏差数十分米的时段；做"沿海基础设施气候风险"时水位趋势引用必须锁 v1.1.1
- 高潮洪水展望（66 站→每 500m、提前 1 年）是产品层，实验性质，本研究暂无直接用途

**结论**: 数据完全公开且云原生友好（zarr/intake），不值得现在建管线；留作 offshore wind 波浪场景与沿海风险议题的备用源。登记 datasource_matrix 即可。

## 7. 相关条目

- `[MTD-20260718-002]` Meteostat 源结构（"模式值 vs 观测"口径的同构案例）
- `[PIT-20260930-007]` 聚合层混入预报的坑（同主题：产品层 ≠ 观测层）
- datasource_matrix.md（本次新增 CORA 行）
