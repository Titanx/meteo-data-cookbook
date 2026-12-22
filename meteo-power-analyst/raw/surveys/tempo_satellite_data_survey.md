# TEMPO 卫星数据调研（2026-10-09）

> 调研日期: 2026-10-09
> 触发来源: 微信公众号 EarthAI 文章《闪电 NOx 产率约束》+ 用户问"TEMPO 卫星是什么数据、能不能下到、有没有 PM2.5/能见度对光伏有用"
> 文章: https://mp.weixin.qq.com/s/rXhjmZh1o-yi-bgwrEhOoQ
> 关联论文: Dang et al., "Lightning Source of NOx Inferred From Geostationary Satellites", GRL 53(18) e2026GL124557（TEMPO 自由对流层 NO2 + GLM 闪电 → 闪电 NOx 产率 ~150±60 mol N/flash，全球闪电 NOx 6.6→3.2 Tg N/yr）
> 类型: 卫星数据源调研（**探明能力边界，判定对"空气质量→光伏"线低可用**）

## 一句话结论

TEMPO 是 NASA 首个地球静止轨道**空气质量（大气化学）**探测仪，能免费下载；但对本项目真正有用的**气溶胶/PM2.5 产品不在 NASA 目录、且只覆盖 2023-08~2024-12（17 个月）**，接不上 2025–2026 ERCOT 面板 —— **对"空气质量→光伏出力"线暂不可投产**。

## 数据源本质（是什么）

| 维度 | 内容 |
|------|------|
| 全称 | Tropospheric Emissions: Monitoring of Pollution |
| 载荷 | 紫外-可见光栅光谱仪（太阳后向散射），SAO 牵头 + 数据处理中心 |
| 轨道 | 地球静止，91°W（Intelsat 40e 商业宿主，2023-04-07 发射），凝视北美 |
| 覆盖 | 墨西哥、美加南部、波多黎各、阿拉斯加南部 |
| 时频 | **白天逐小时**（约 6 分钟/个 granule，观测窗内） |
| 空间分辨率 | ~2.0×4.75 km²（FoR 中心 33.5°N,89.2°W） |
| 生命周期 | 2023-08-02 首成像，2023-10 常规运行，基线 20 个月（2023-10~2025-05） |

## 产品分两套（关键区分）

**① NASA/SAO 核心（ASDC CMR 目录，已实际拉到）——痕量气体，非光伏相关**
- NO2（对流层+平流层柱）、HCHO、总 O3、O3 廓线、云(CLDO4)、辐亮度、SO2；多为 β/Provisional
- 实测：`TEMPO_NO2_L2_V04` 单文件 **149.8 MB**（netCDF4/HDF5，维度 `mirror_step`×`xtrack`(2048)）

**② NOAA-STAR 旁支（气溶胶，对光伏有用）——不在 NASA 目录、时间窗窄**
- AOD & ALH（气溶胶光学厚度+层高）、TEMPO-ABI ADP（烟尘/沙尘判别）、**L4 Surface PM2.5（逐小时 2×2 km）**
- CMR 按 `TEMPO_AOD`/`TEMPO-ABI_PM25_L3` 精确搜索均返回 NONE
- NOAA 用户指南：这批气溶胶产品**仅计划提供 2023-08~2024-12 共 17 个月测试数据**，需另走 NOAA 渠道

## 获取方式（已验证）

- **通道**：CMR 目录（`cmr.earthdata.nasa.gov`，公开）+ 真实文件在 `data.asdc.earthdata.nasa.gov/asdc-prod-*protected*/*` → **必须 NASA Earthdata Bearer token**（匿名只能拿到 10 KB HTML 登录页）
- **凭证**：`data/asdc/earthdata_token.txt`（已被根 `.gitignore` 的 `data/` 覆盖，不入库）
- **脚本**：`skills/tempo-download/references/download_tempo.py`（CMR 查询 + Bearer 鉴权 + 断点续传 + 重试，`--short-name/--start/--end/--out/--limit`）
- **实测打通**：带 token 成功拉取 1 个 NO2 文件 149.8 MB，鉴权→查询→下载→格式校验全过

## 局限（用前必读）

1. **仅白天** — 紫外-可见反演靠阳光，夜间无数据，对 24h 电力链路是硬缺口
2. **云敏感** — 对流层痕量气体在有云像素不可靠，官方建议云量<20~50%、SZA<80°、flag=0
3. **β/Provisional 成熟度**，西部有负偏差报道，强对流区常饱和/无反演
4. **气溶胶/PM2.5 覆盖断档** → 接不上本项目 2025–2026 ERCOT 面板

## 对本项目（空气质量→光伏线）的价值评估

- 物理链条成立：**AOD/PM2.5（气溶胶消光）→ GHI 削弱 → 光伏出力下降**；TEMPO 静止轨道逐小时 ~2km 是理想烟霾/沙尘监测
- **但两个硬门槛**：① 气溶胶产品不在 NASA 目录、仅 17 个月测试数据（2023-08~2024-12）；② NOAA 渠道需另行申请。→ 2015-2016 电价/缺口分析接不上
- **替代建议（若要做"污染→光伏"因子）**：改用**连续无断档的再分析 AOD（CAMS）或 AERONET 实测**给 PV 建模的晴空反事实加气溶胶订正项 —— 本包尚未建此线，值得单独立项

## 目录登记

本文不拉全量痕量气体（对光伏无用）；凭据与脚本保留本地，可随时再拉。登记见 `raw/README.md` 其他条目表 surveys 一行。