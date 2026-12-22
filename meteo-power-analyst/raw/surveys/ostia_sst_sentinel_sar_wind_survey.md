# OSTIA 海面温度 + Sentinel 海面风反演 调研

- 日期：2026-11-11
- 起因：用户指令"OSTIA 海面温度数据调研一下；听说有人用 Sentinel 做海面风的反演"
- 验证方式：两个并行子代理用 WebFetch 实抓官方页（下文 URL 均实测 200/404，未验证项明确标注）
- 结论先行：**两个数据源都是"免费但必须注册"的封闭直连**——OSTIA 走 Copernicus Marine（2024-04 起匿名 FTP/OPeNDAP 全灭）或 NASA PODAAC（Earthdata）；SAR 风走 CDSE/ASF（免费注册）。国内直连可达性未实测（本项目对 Zenodo/AWS 通道已有经验，CMEMS/Earthdata 通道速度待实测）。

## Part 1 OSTIA（Operational SST and Sea Ice Analysis，UKMO）

### 产品定义
- 全球无缺口 **L4 逐日 foundation SST** 分析 + 海冰浓度：多卫星（25+ 传感器，REP 版）+ 现场观测融合，模式插值出"无日变化、不受午后增温污染"的 foundation 口径——与船舶/浮标 2m 深度实测存在系统差（差值量级**未验证**，引用前查 Worsfold et al. 2024）。
- 网格 0.05°（1/20°，全球 7201×14401），每日一档；官方站 ghrsst-pp.metoffice.gov.uk/ostia-website/index.html（200）。
- 注意与 NOAA OISST 的取舍：OISST v2.1 只有 0.25° 但获取途径多且匿名（NCEI THREDDS/ERDDAP/AWS S3），OSTIA 分辨率 5 倍 + 海冰耦合 + error 场。需要高分辨率或 1981 起长序列 → OSTIA REP；粗分辨率够用 → OISST 更省事。

### 版本谱系（关键！别拿错）
| 版本 | 产品 ID | 覆盖 | DOI |
|------|---------|------|-----|
| CMEMS NRT | SST_GLO_SST_L4_NRT_OBSERVATIONS_010_001 | 滚动 -2 年窗口（当前 2024-01-17→），2022-12-15 起（Brexit）仅保留逐日分析，月/季均值冻结 | 10.48670/moi-00165 |
| CMEMS REP（气候长序列用这个） | SST_GLO_SST_L4_REP_OBSERVATIONS_010_011 | **1981-10-01 →**（滞后 <1 年，年度更新） | 10.48670/moi-00168 |
| PODAAC NRT 镜像 | OSTIA-UKMO-L4-GLOB-v2.0（2006-12-31→） | Earthdata 登录 | 10.5067/GHOST-4FK02 |
| PODAAC REP 镜像 | OSTIA-UKMO-L4-GLOB-REP-v2.0 | Earthdata 登录 | 10.5067/GHOST-4RM02 |
| NCEI 历史镜像 | THREDDS 2006–2023 存档 | **匿名**但已停更 | Accession 0242236 |
| OSTIA diurnal（逐时 skin SST） | — | 官方标注 **Being decommissioned**，CMEMS 无对应产品 | — |

### 获取途径实测
- **Copernicus Marine**：必须免费注册；`copernicusmarine` Python 工具箱（subset/get/open_dataset）是**唯一**程序化途径；**2024-04 起 MOTU/OPeNDAP/ERDDAP/FTP/WMS 全部下线**（help.marine.copernicus.eu/en/articles/8612591，200）——网上旧教程的 motu-client 全部作废。
- **NASA PODAAC**：GHRSST GDAC 云上镜像，免费 Earthdata Login（同项目 GPM IMERG 通道先例 `[RCP-20260907-001]`）；OPeNDAP 可用性未验证。
- **NCEI 匿名 THREDDS**：ncei.noaa.gov/thredds-ocean/catalog/ghrsst/L4/GLOB/UKMO/OSTIA/catalog.html（200）——免注册适合快速试样，但只到 2023。
- License：免费开放，**可再分发但须署名**"Generated using E.U. Copernicus Marine Service Information; DOI…"（service-commitments-and-licence 页 200）。

### 变量与格式（GDS2 NetCDF-4，NRT/REP 同构）
- `analysed_sst`（K，scale 0.01，offset 273.15 → 转 °C 需 ×0.01−273.15）、`analysis_error`（标准差）、`sea_ice_fraction`、`mask`（1–31：陆地/海洋/海冰/湖泊分类，**湖泊温度也在产品里**）；time 单位 = 自 1981-01-01 的秒数。
- 时间戳口径："00:00 UTC 代表当日"的确切约定未验证——分析混合当日±1 天输入（前后日降权）。

### 坑清单
1. NRT 版只有滚动 2 年窗口——要 1981 起长序列必须用 **REP**（010_011），别拿 NRT 拼历史。
2. `analysis_error` 在 2014-02-05 前系统性高估（PUM 变更史），做不确定性加权时注意断点。
3. 海冰区 SST 受 0°C 松弛约束，冰缘值不可直接当水温用。
4. masked_sst 变量只在旧/冻结数据集出现，当前产品变量表没有——脚本别写死。
5. 单日文件全球 0.05° 约 20–30MB 量级（未实测体积），40 年 REP 全量 ≈ TB 级——按需 subset（工具箱支持区域/时间裁剪）。

## Part 2 Sentinel 海面风反演

### 原理一句话
SAR 看的是海面粗糙度：C 波段归一化雷达截面 σ0 通过地球物理模型函数 **CMOD7**（KNMI，ERS+ASCAT 互定标，scatterometer.knmi.nl/cmod7 200）反演应力等效 10m 风速；VV 极化高风饱和（~25 m/s 后躺平），高风速切 **交叉极化 VH**（对 50–55 m/s 仍敏感，NOAA STAR 用专门 cross-pol GMF 反演台风）；**风向不是反演的，取 ECMWF 背景场**。典型精度 vs 浮标 ~1.5–2 m/s（文献共识，逐句验证待补论文）。

### 现成产品（不用自己反演就有）
- **Sentinel-1 L2 OCN 的 OWI 分量**：由 L1（IW/EW/SM/WV）派生的海面风矢量，地距网格 **1km**——比散射计 25km 细一个量级，近岸/复杂地形风场是它的主场。产品规范见 SentiWiki（sentiwiki.copernicus.eu/web/s1-processing 200）。
- **Sentinel-3 SRAL 高度计**：Ku 波段 σ0 经验反演沿轨风速（SARM/PLRM 双通道），点测量与 SAR 二维场互补；产品见 AVISO windwave 页（200）。
- **Copernicus Marine 散射计衍生风**：WIND_GLO_PHY_L3_NRT_012_002（L3 日网格，源 OSI-SAF）——要"业务化稳定风场"而非高分辨率 SAR 时用这个。

### 获取途径实测
- **CDSE**（dataspace.copernicus.eu 200）：浏览匿名、**下载需免费注册 + OAuth2 token**；OData/STAC/openEO/S3 全套 API（documentation.dataspace.copernicus.eu/APIs.html 200）。
- **ASF**（search.asf.alaska.edu 200）：免费 Earthdata Login + 首次接受 EULA。
- **坑**：旧文档站 sentinels.copernicus.eu/web/sentinel/user-guides/... **实测 404**，全部迁到 SentiWiki——旧链接别抄。
- **OSI-SAF ASCAT 修正**：风 FTP（KNMI 托管，仅最近 3 天 NRT）**需注册申请凭据，不是匿名 FTP**（osi-saf.eumetsat.int/about/access-data 200）；历史数据走 EUMETSAT 档案。

### 自反演工具链（L1 GRD → 10m 风）
- `openwind`（Nansen 中心，github.com/nansencenter/openwind 200）——SAR 高分辨率风估计，CMOD5.N Python 实现
- `grdwindinversion`（IFREMER LOPS，github.com/umr-lops/grdwindinversion 200，MIT）——GRD 直接出 U10/V10
- SNAP 的 Wind Field Estimation 处理器（step.esa.int 200）
- **`nansencenter/sarwind` 仓库已 404（实测）**——网帖常引的旧库已死，别踩。

## 与本项目的相关性
- OSTIA REP：**高相关**——1981 起全球逐日 0.05° 海温 + 海冰，可直接服务"海上风电场环境的长期气候态与海冰风险"；CMEMS 工具箱注册后与 AEMO/ERA5 同级优先接入。
- SAR 风（OWI 1km）：**中高相关**——海上风资源微观选址/尾流验证的高分辨率独立来源，与 reV/TGW（模型估计）形成"卫星实测 vs 模型"交叉验证对；CDSE 免费注册即可拿 L2 现成产品，自反演留作后路。
- 下一步可实测：copernicusmarine 工具箱国内直连速度 + REP 单文件体积。

## 引用素材
- CMEMS 产品页 010_001 / 010_011（均 200）；PUM CMEMS-SST-PUM-010-001.pdf（200）
- earthdata.nasa.gov OSTIA REP 条目（200）；NCEI THREDDS OSTIA 目录（200）
- sentiwiki.copernicus.eu S1 Processing（200）；creodias.eu S1 L2 OCN 页（200）
- S1 OWI ATBD：sentinels.copernicus.eu/documents/247904/3861173/...OWI-ATBD.pdf（搜索快照验证）
- OSI-SAF 产品页（200）；KNMI CMOD7 页（200）
