# raw/ — 原始材料层（只读保存）

本层是整个包最底层的**土壤**：知识层（kb/）的条目从这里长出来，但**日常使用知识库时不读本层**。
需要溯源、写新条目、怀疑条目记错时才来查。**只读保存，不做分析、不重排。**

> ⚠️ **本层不进版本库**（`.gitignore` 已按 `raw/` 整体排除）。
> 原因：本层含 Trae 会话记忆与逐轮研究流水，其中出现过真实 API key —— 2026-09-30 已就地脱敏为
> `<REDACTED:KEY_NAME>`，但这类自由文本无法保证穷尽，因此整层只留本地。
> 提交前请跑：`skills/kb-capture/references/secret_scan.py`（在包根目录执行）

## 三件套的关系

| 层 | 位置 | 回答 | 什么时候读 |
|----|------|------|-----------|
| 能力层 | skills/ | 现在就做，怎么调 | 每次动手 |
| 知识层 | kb/ | 为什么、有什么坑 | skill 内按需下钻 |
| **原始材料层** | **raw/** | **出处：当时的过程长什么样** | **溯源 / 写新条目 / 怀疑条目记错时** |

## 目录结构

```
raw/
├── README.md              本文件（登记表）
├── FRAMEWORK.md           渐进披露三层架构说明
├── release-notes_v0.1.0.md  旧仓库首版能力清单（历史存档）
├── topics/                按话题切分的记录（17 个话题，本层主体）
├── research-log/          时间序流水（整轮完整版的过程记录）
├── raw-archive/           未加工的原始素材（照搬，一字不改）
│   ├── session-memory/      Trae 会话记忆原文（by 日期，34 个文件）
│   ├── project-memory.md    Trae 项目记忆累计（逐轮沉淀，97 KB）
│   ├── legacy-knowledge/    旧 .knowledge/ 全树存档（67 文件，退役前的完整备份）
│   ├── legacy-root-README.md  旧仓库根 README（退役前版本）
│   └── knowledge-log-legacy.md  旧仓库知识变更日志全文（895 行）
└── surveys/               外部调研笔记
```

## 话题档案（topics/）

每个话题一份，结构固定五节：

| 节 | 内容 | 来源 |
|----|------|------|
| 话题概述 | 涉及轮次、时间跨度、记录条数 | 汇整人所写 |
| 一、交流记录 | 当时的诉求（意图 / 动作 / 结果 / 学到） | Trae 会话记忆**原文** |
| 二、研究过程流水 | 逐轮变更记录（含打印的关键数字、报错、判断） | 知识变更日志**原文** |
| 三、结论去向 | 该话题沉淀出的 kb 条目（旧 ID ↔ 新 ID） | kb/MIGRATION.md |
| 四、素材缺口 | 哪些轮次没有留痕 | 汇整人所写，诚实标注 |
| 五、溯源 | 到原件的位置 | — |

| 话题 | 主题 | 涉及轮次 | 规模 |
|------|------|----------|------|
| [T00](topics/T00_气象数据源摸底与Open-Meteo-NASAPOWER.md) | 气象数据源摸底与 Open-Meteo / NASA POWER | 2026-07-18 摸底 ~ 08-12 | 流水 5 段 / 会话 16 条 |
| [T01](topics/T01_静止卫星与辐射遥感取数.md) | 静止卫星与辐射遥感取数（葵花 / GOES / GK2A） | PS-003/004/015 | 流水 2 段 / 会话 26 条 |
| [T02](topics/T02_雷达与闪电取数.md) | 雷达与闪电取数（NEXRAD / MRMS / GLM / FY-4 LMI / CMA） | PS-009/011/012/018 | 流水 2 段 / 会话 30 条 |
| [T03](topics/T03_地面站、探空与辐射实测.md) | 地面站、探空与辐射实测（Meteostat / SURFRAD / 探空） | PS-005/008 | 流水 2 段 / 会话 37 条 |
| [T04](topics/T04_降水与地形辅助数据.md) | 降水与地形辅助数据（IMERG / ASTER） | PS-010/013/014 | 流水 3 段 / 会话 17 条 |
| [T05](topics/T05_ERCOT电力市场与雷暴联动.md) | ERCOT 电力市场与雷暴联动（含 GEM 机组库） | PS-006/007/016 | 流水 3 段 / 会话 40 条 |
| [T06](topics/T06_季节尺度预报（S2S）.md) | 季节尺度预报（S2S）获取与精度核验 | PS-017/020 | 流水 1 段 / 会话 5 条 |
| [T07](topics/T07_NSRDB×pvlib光伏出力建模.md) | NSRDB × pvlib 光伏出力建模 | PS-019/021 | 流水 1 段 / 会话 3 条 |
| [T08](topics/T08_光伏缺口×电价弹性.md) | 光伏缺口 × 电价弹性（含尾部尖峰） | PS-022/023/024 | 流水 4 段 / 会话 3 条 |
| [T09](topics/T09_缺口持续时间与季节风险.md) | 缺口持续时间与季节风险 | PS-025/026/027 | 会话 1 条（**缺留痕**） |
| [T10](topics/T10_风电缺口与风光不对称.md) | 风电缺口与"风光不对称" | PS-028 | 会话 10 条（**缺留痕**） |
| [T11](topics/T11_西班牙市场调研与最小链路.md) | 西班牙市场调研与最小链路 | PS-029/030/031 | 流水 2 段 |
| [T12](topics/T12_缺口成因判据与转移函数.md) | 缺口成因判据与转移函数 | PS-032/033/034 | **无留痕**（见缺口节） |
| [T13](topics/T13_西班牙负价链路.md) | 西班牙负价链路（阈值 / 份额 / 官方口径复核） | PS-035~040 | 流水 9 段 |
| [T14](topics/T14_负价跨境耦合与短期预报.md) | 负价跨境耦合与短期预报（法 / 西 NWP 预警） | PS-041~044 | 流水 4 段 |
| [T15](topics/T15_数据知识总结与知识库治理.md) | 数据知识总结与知识库治理 | 2026-09-27 / 09-30 等 | 流水 2 段 / 会话 3 条 |
| [T16](topics/T16_未归类会话记录（工具链与杂项）.md) | 未归类会话记录（git / GitHub / 凭证 / 问候） | — | 会话 26 条 |

## 其他条目

| 文件 | 说明 | 支撑范围 |
|------|------|----------|
| [FRAMEWORK.md](FRAMEWORK.md) | 渐进披露混合知识库/技能库架构说明 | 本包三层结构、五类知识、lint 检查的架构依据 |
| [research-log/](research-log/) | 时间序流水：整轮完整版的过程记录（打印、报错原文、当时的判断） | 逐轮研究的细粒度溯源。2026-09-30 / 10-01 取数与治理各轮；**2026-10-04 新增 4 篇**：风电缺口跨年与储能交互（支撑 PS-046）、光伏节点级冲击验证（PS-047）、探空 DCAPE × 电价（PS-048 / PIT-20261004-001）、Storm Events 全量入库与电价关系检验（PS-049 / PIT-20261004-002） |
| [raw-archive/session-memory/](raw-archive/session-memory/) | Trae 会话记忆原件（`topics.md` + `session_memory_*.jsonl`，按日期） | 话题档案第一、二节的出处 |
| [raw-archive/project-memory.md](raw-archive/project-memory.md) | Trae 项目记忆累计（逐轮沉淀） | 跨轮次的上下文全貌 |
| [raw-archive/knowledge-log-legacy.md](raw-archive/knowledge-log-legacy.md) | 旧仓库知识变更日志全文（40 段） | 话题档案第二节的出处；迁移前的唯一流水 |
| [raw-archive/legacy-knowledge/](raw-archive/legacy-knowledge/) | 旧知识库全树存档（67 文件，2026-09-30 退役前的完整备份） | 旧结构的溯源兜底：条目、约定、项目索引、结论综述的迁移前版本 |
| [raw-archive/legacy-root-README.md](raw-archive/legacy-root-README.md) | 旧仓库根 README（退役前版本） | 旧版条目总览、数据源覆盖与设计理念的原文 |
| [surveys/](surveys/) | 外部调研原始笔记（数据源调研、外部基准论文） | 取数流程的调研出处。**2026-10-08/09 新增**：`meteoverse_arxiv2026.md`（MeteoVerse 可控天气视频世界模型，低关联，方法学综述视角）；`tempo_satellite_data_survey.md`（TEMPO 空气质量卫星能力边界 + 下载实测，判定气溶胶/PM2.5 对光伏线暂不可投产）。**2026-10-23 新增**：`typhoonsat_satellite_detection_survey.md`（西北太平洋台风红外云图检测基准 TyphoonSat，Zenodo 9.08 GB 实测可下；对 ERCOT 主线弱-中相关，防泄漏划分/双指标并报等方法论可借鉴）；**2026-10-25 新增**：`igra2_radiosonde_archive_survey.md`（IGRA v2.2 全球探空档案，2932 站/1905 起史/811 站近实时全部实测核验通过，ERCOT 6 个德州站在档，与怀俄明探空互补；支撑 RCP-20261025-001 / PIT-20261025-001）。**2026-11-23 新增**：`par_radar_osse_assimilation_survey.md`（GRL 2026 相控阵雷达资料同化 OSSE：1 min 体扫的时间一致性收益集中在快移/快长风暴，19.8 m/s × 5 min = 5.9 km 撞上 6 km 局地化半径；无数据产品，不进矩阵，方法级参考雷达 skill 与逐 lead 同质性纪律）；**2026-11-23 新增**：`weatherdreamer_world_model_survey.md`（arXiv 2611.18393 WeatherDreamer：18 类观测端对端学同化—预报循环，不用 ERA5 训练；辐照度分析 RMSE 86 W/m² 但高估 +37~+45 W/m²，时效仅 12 h、无公开产品，不进矩阵；方法级参考“状态与观测几何分离 / CRPS 与 MAE 分开报 / 集合校准公平口径”）；**2026-11-24 新增**：`nsidc_0813_modis_v7_terra_survey.md`（NSIDC 三条更新：ATMS 雨雪相态 NSIDC-0813 V1 覆盖 2012–2023 / MODIS 雪冰 C7 沿用算法但换定标+陆水掩膜+定位且 MOD10A1 删雪反照率、六个 8 日/月产品仍 V6.1 / Terra 2026-12-01 停新观测、历史档案保留；当前主链路无直接影响，重点抽“算法不变≠数值不变、版本升级做字段级 diff、产品退役=不可复现”三条纪律）；**2026-11-25 新增**：`data_knowledge_digest.md`（数据类知识总结：矩阵 7 分节与凭证分层 / 五类数据坑与代表 ID / 选源与使用纪律 / 候选源状态；索引性文档，不替代条目正文）；同日对 `deepmind_pardig_satweave_survey.md` 追加第七节（ControlRun 11-25 第三篇解读增量：CORRA 足印几何、跨模态独立评估、2024–25 样本外、空间去相关长度、PARDIG-NRT 非纯卫星及四类边界）；**2026-11-25 新增**：`genfocal_probabilistic_downscaling_survey.md`（Nature MI 2026 GenFocal 概率降尺度：整流流去偏 + 条件扩散超分、1.5°/日均→0.25°/2 h、100 LENS2 成员×8 样本=800 套；热指数 p99 偏差降 >35%、温湿尾部依赖 −44%、5 天热浪 −44%/57%；有代码/权重/生成数据但不喂 pvlib、不做 D-1，方法级参考“联合分布评估 / 集合规模 / 生成产品非独立真值”，不进矩阵）；**2026-11-26 新增**：`sar_wind_tc_assimilation_jgr2026_survey.md`（JGR-A 2026 星载 SAR 海面风同化 5 个西北太平洋台风：3–20 km 间距扫描、5 km 最佳路径 +10.7%、SAR+常规联合 +13.9%，但强度仅 +2.3%/+3.9%；摘要经 Crossref 核对、AGU 全文 403 未取到卫星来源等细节；方法级参考“观测间距最优点 / 指标不能跨指标外推 / 反演产品非真值”，不进矩阵）；**2026-11-26 新增**：`cma_5g_gnss_water_vapor_survey.md`（CMA 5G 基站 GNSS 水汽产品 5 min/PWV 优于 3 mm/同化暴雨技巧 +10%，底层《测绘学报》论文核对；重点回答公开替代：IGS/CDDIS ZPD 1997 起、GFZ/E-GVAP NRT、SuomiNet PW 免费，5G 产品无公开下载入口；开源 PPP→PWV 工具链与 ERA5 非真值纪律，不进矩阵）；**2026-11-27 新增**：`gonshorewt2024_global_onshore_wind_survey.md`（ESSD 2026 全球陆上风机点位数据集 GonshoreWT2024：416,532 台、OSM+Google Earth+Sentinel-1/2、ResNet-18 去错+随机森林补漏；Zenodo CC BY 4.0 约 11 MB 含代码权重，只有坐标/Nation/landtype 三字段、无容量与投运年，不能补 GEM 2026 缺口；重点记“分类精度≠完整率≠定位精度”、41,335 vs 42,955 计数口径差与点位≠装机；已下载实测：shp/shx/dbf 三处均 416,532 点、仅 3 列且 Z 全 0、2,106 组重复坐标（0.51%）、论文 45%/42% 是 800m buffer 面积口径而点计数 41.4%/38.6%、GEM ERCOT 165 场站中 94.5% 距最近 GWT 点 <1 km（共同上游，非独立验证），不进矩阵；**2026-11-27 已抽成 `RCP-20261127-001`（含收编脚本 `skills/data-fetch-power/references/inspect_gonshorewt2024.py`、`crosscheck_gonshorewt_gem.py`），并加入数据源矩阵 §4**；**2026-11-27 二次抽条**：上述 11-23~27 六份 survey 的共性纪律已抽成 `methods/MTD-20261127-001`（派生产品独立真值甄别·共同输入链，六案例 + GEM×GWT 实测）、`methods/MTD-20261127-002`（改善率指标归因·禁跨指标外推，SAR/WeatherDreamer/CMA 三外部案例 + 三项目实测）、`pitfalls/PIT-20261127-001`（版本升级字段级 diff 与产品退役落盘，draft，源自 NSIDC 笔记）；相应 survey 内"不抽条"表述已更新为出处指引）；**2026-11-27 新增**：`hybridct_3d_cloud_tomography_survey.md`（arXiv 2611.16255 HybridCT：U-Net 辐射率→COT + SART 几何反演三维消光，单云 RMSE 13.29 vs AT3D 22.69 km⁻¹、3.5 s vs 30 min、全场 6 h >6300 朵 vs 18 h 20 朵；数据与代码 Zenodo/GitHub 公开但未实测；合成域 + 云掩膜取自真值，不产出预报产品，不进矩阵；方法级参考"混合架构分工 / RF 相关 0.96 vs 斜率 0.30 指标并报 / 500× 成本结构摊销"；**2026-11-27 实测**：代码包 md5 核验一致、AT3D 基线 R=0.582/slope=0.631 复算吻合、SART 100 iter 1.13 s 秒级成立，但简化重建 R≈0.20 未复现论文 0.77（需 COM 校正/视角反转/云掩膜全套对齐），Zenodo 单连接 18 KB/s 大包下载不现实）；**2026-11-27 新增**：`north_pacific_cmw_oxygen_ncomms2026_survey.md`（Nat Commun 2026-11-24 北太平洋中部模态水快速衰减 → ALOHA 站 200–400 m 次表层氧最大值下降：2023–24 强 El Niño 因遥相关异常东移未能恢复形成区西风；底层 Argo/BGC-Argo + HOT 现场 + 再分析 + 模式，Argo/GDAC 与 HOT 公开入口已核、论文 Data/Code availability 未取到；不进矩阵，方法候选"同名事件≠同类响应 / 多驱动分解 / 混合证据链先分真值 / 时间尺度匹配"，本次不抽条）；**2026-11-27 新增**：`uhat_transfer_learning_urban_ta_survey.md`（Nat Commun 17:6890 城市气温 U-HAT：MODIS Ts 预训练 3500 万样本 + 52 站 Ta 微调，384 城/1 km/2013–2023/每日两次仅无云；ΔT 白天 +5.01 K 夜间 −1.58 K，σTs>σTa 达 99.2%/69.8% 城，热暴露不公被系统性放大；ERA5/PRISM/Daymet 站点误差低但 UHI≈0——"低误差≠有目标信号"；Zenodo 13 GB CC BY 4.0 实测 18 KB/s 未下全包、GitHub 17 KB 无 LICENSE；不进矩阵，方法候选"低误差≠信号 / 代理变量空间结构≠目标结构 / 样本外分层 CV / 迁移学习前提"，本次不抽条）；**2026-11-30 新增**：`wrf_speed_exact_pytorch_rewrite_survey.md`（arXiv 2611.30866 NCAR WRF-Speed：WRF 4.5.1 选定配置 13.1 万行 Fortran 经 AI 编程代理重写进 PyTorch，12 h Marshall 火模拟 365 检查点 226.9 亿浮点值逐位一致，并抓出 Fortran 三处真 bug（含辐射加热率漏气柱质量因子错 10⁵ 倍而子程序自身比对通过）；exact/fast 双路线分离验收与性能，单 A100 对 128 核双精度 5.2×、对业务单精度仅 2.4×；一次反传全场敏感性但导数 ±1% 内 0.09 m / ±2% 误差 16–18%，火线订正 RMSE 51.57→8.57 m 但参数不可辨识；预印本无公开代码，数字来自公众号转述；不进矩阵，方法候选"加速比绑定精度口径 / 验收与性能分路线 / 分量通过≠耦合正确 / 拟合好≠参数可辨识 / 总量在集合范围内≠形状一致"，本次不抽条）；**2026-11-30 新增**：`natcomms_power_probabilistic_esdf_survey.md`（Nat Commun 电力预测双论文：①CAISO 日前概率预测 17:3307——Lasso/ElasticNet 筛特征 + 贝叶斯族给分布，SLGPR/NLGPR 联合建模，系统净负荷 skill 25.2%（不能改写为单项收益），ES/VS/IS 概率评分 + 固定备用总量按时序分配回测，代码 Apache-2.0、Zenodo CC BY 4.0（actuals 1098 逐日 pkl + 0.125° 网格 + 备用成本 CSV 已实测，大文件 16.75 GB 未下）；②ESDF 极端负荷 17:10041——分类器引导扩散合成 + 表示解耦，欧洲区 nMAE −24.6%/nRMSE −22.6%（按均值、非全区域），直接增强无单调收益、须拆"补样本"与"处理生成偏差"两消融，输入为目标日观测温度（ex-ante 泄漏），处理数据仅公开 Europe/PJM（MIT，README 已读）；与项目主线最近的一篇，方法候选"固定资源预算回测 / 极端时段单独报误差 / 指标第一名≠全指标 / 合成样本价值由吸收方式决定 / 真值当输入泄漏"，本次不抽条）；**2026-12-01 新增**：`cmorph_v10_daily_survey.md`（公众号推百度网盘的 NOAA CMORPH V1.0 ADJ 逐日 0.25° 1998–2026：NCEI 官方 access/daily/0.25deg/ 目录逐级匿名 200、同名文件抽查 480,192 B HDF5，**官方直下即可、网盘归档无增益**；10408 天/60°S–60°N/00Z 日累积/cmorph mm/day int16×0.1；逐日尺度对小时级电价预警太粗，不进矩阵；纪律点：反演非真值、00Z 日界≠当地日、精度域外不外推，均挂已有条目；**2026-12-11 复检**：三条通道（daily 0.25°/hourly 0.25°/30min 8km）官方仍只更新到 2026-06-30，归档不落后但已断供约 5 个月；补做数值解码——time_bounds 坐实 UTC 00:00–23:59 日窗口、全局均值 2.94 mm/day/最大 286.9、ERCOT 最近格点当日 0.0 mm；判定不变）；**2026-12-01 新增**：`global_weather_data_site_survey.md`（公众号 ECMWF ssrd 24 帧动画署名站点 global-weather-data.com：实测主页 200、三产品页 302 登录墙、注册页 200；前端 JS 泄露变量表/FAQ/套餐——底层是 ECMWF 预报 0.1°/1h/15d + ERA5 历史 12000 城，23 变量沿用 ERA5 代码含 ssrd/tcc/mucape；注册免费 Pro 限 30/365 天有效期，API 需 26 字符 key；**同源包壳，项目已用 Open-Meteo 免凭证直取，不进矩阵**；未注册未实测 API；**2026-12-06 增量**：海天气象 11-11 推广文首次给出三端点结构（`/api/forecast|grid_forecast|history/…/{api_key}`），实测文中示例 key 全部 401——占位符但证明端点路由存在；网格分辨率口径矛盾（推广文 0.25° vs 前端 JS 0.1°，待有效 key 实测）；"代码 MIT 开源"声明在 dev.to 英文版同样无任何仓库链接；判定维持不进矩阵）；**2026-12-01 新增**：`ercot_oos_2026_10_11_survey.md`（ERCOT 10–11 月样本外检验完整数据：分窗口弹性 / 指纹 / 预报桥 / 尖峰 Top-20 画像 / 逐月结构；结论已抽入 RCP-20260928-004 §3.4、RCP-20260929-003 §3.1、PIT-20261201-001）；**2026-12-02 新增**：`zhihu_meteo_url_list_audit_2024_survey.md`（知乎 2024《气象数据网址汇总》202 链接/188 唯一 URL：全量并发探测 62 可达/74 http 502（代理误判）/25 404/16 403；可达多为门户首页非数据页；NCDC→NCEI、ESRL/PSD→PSL、OceanColor→Earthdata 等属站点迁移非死链；项目已覆盖全部有用入口，不进矩阵；反证"链接清单≠数据源矩阵、引用要记产品 ID 不记 URL"）；**2026-12-03 新增**：`global_unified_wind_potential_scidata2026_survey.md`（Sci Data 2026-11-15 全球陆海统一风能资源/发电潜力 0.25°/1980–2025：CF/CD/ED/TP/DP 五指标 + 逐小时 CF，ERA5 + 统一掩膜/风机参数 + 三档排布 × 三档可开发面积情景；对 GWA v4.0 空间 R 陆 0.842/海 0.964、对 ENTSO-E 四国小时实测 R 陆 0.929–0.965/海 0.760–0.883 但 EMD 0.02–0.25；数据 ScienceDB DOI 10.57760/sciencedb.35215 CC BY 4.0 **285.8 GB**未下载、代码 github.com/jty-jl/SD_Wind_Code 27 py 已核；价值=统一口径外部 CF 基准/长序列极端背景，非装机底册非场站真值，数据源矩阵候选；坑：DOI 两位笔误、ScienceDB V2 vs 论文 V1）；**2026-12-04 新增**：`climateset_eib_c3s_survey.md`（EIB × C3S 气候灾害筛查工具 climateset.climate.copernicus.eu：免费无账号、三步出报告无数据 API；底层 CERRA 5.5km + 70 EURO-CORDEX 12km（欧洲 RCP）/ ERA5 + CMIP6（全球 SSP），46 指标 IDS 偏差订正，30 年重叠气候期 1991–2020→2100，显著性阈值 g=sqrt(2/30)×1.645×σ_interannual；工具只做 screening 不替代本地评估；不进矩阵，方法参照"显著须有显式阈值 / 筛查是分诊非结论"；**2026-12-04 实地上手增量**：挖前端脚本反出底层指标库在 CloudFerro S3 匿名公开 `v1.2/{cmip6|cordex-eur}/{indicator}/geoChunked.zarr`（Zarr v2 + .zmetadata，实测 200；46 指标代码与 3×7×lat×lon×2 结构已解析，produced_by Lobelia Earth），推翻"没有数据 API"结论，按需切片读值无需账号/CDS key，仍未下值/未核许可）；**2026-12-04 二次实测**：pip 索引坏→手动装 numpy/numcodecs 后用标准库直解 Zarr v2 chunk（chunk key 点分隔 `0.0.ci.cj.0`、time chunks=[1] 逐块读），ERCOT 格点 31N/-99W 读出 dtx35(>35C 天/年) 基准 52.8→2080s SSP2-4.5 92.3/SSP5-8.5 116.9、内部变率 σ=8.42 天；可复用取数配方已写进 survey，仍未核 parquet 与许可）；**2026-12-05 更正与新增**：上句"2080s 92.3/116.9"期标签有误，重读 time 坐标后七期为 参考1991–2020 52.8 → 2021–2050 72.4/73.8 → 2031–2060 76.7/81.8 → 2041–2070 81.8/87.3 → 2051–2080 83.5/95.2 → 2061–2090 89.0/105.6 → 2071–2100 92.3/116.9（低/高排放，情景列归属为推定）；**2026-12-06 新增**：`ecmwf_weather_skills_survey.md`（ECMWF Weather Skills 官方智能体技能包 github.com/ecmwf/ecmwf-weather-skills：Apache-2.0 九技能 363 文件已核，结构=SKILL.md+references{recipes,pitfalls}+scripts 与本项目 skills 层同构；摩擦点度量 27 点 19 工具文档、F-UJI 16/21 同分=元数据完备性≠可用性、智能体验收四问（如实报告最难自动化）；试点自曝单任务单次且模型 4.7→4.8 改善不能全归技能；**附带实测无 key ERA5 点序列通道**：EDR polytope-edr.lumi…/collections/era5-single-levels/position，马德里 169 值 10.9s 200，0.25° 最近格点 1940 起，落后 CDS 数天且条款在审，矩阵候选）；**2026-12-07 新增**：`tac_mtac_satellite_atmosphere_survey.md`（Areté+NOAA AOML TAC/MTAC 纯卫星大气表征，AIES DOI 10.1175/AIES-D-25-0092.1 已核、SBIR N68335-24-C-0069 背景属实；**核心=公众号 vs 论文摘要五处口径冲突**："摆脱 NWP 依赖"vs 摘要明写用 NWP 输出、温度"显著低于"vs 温度仅相当（露点才全胜）、逐小时 vs 格点每 3h、样本 67000 vs 68887、验证"独立"但切分方式未说明；数据 S3 需联系厂商不公开，不进矩阵）；**2026-12-07 新增②**：`aifs_subs_subseasonal_survey.md`（ECMWF 次季节 AIFS-SUBS 实验系统：与 IFS 延伸期技能大致相当/偏差更小/MJO OLR +8 天，无日循环 00UTC 快照——中国西部 2m 异常≈最低温度，实时有偏冷漂移；**Open-Meteo 无 AIFS-SUBS，只有 EC46/SEAS5（EC46 即其对照 IFS 延伸期，免 key 46 天 51 成员）**；实时/归档数据暂不开放仅图表，HF 权重 ecmwf/aifs-subs-0.1 可自跑，2027 业务化后开放数据；T06 路径近期仍用 EC46）；**2026-12-09 新增**：`vernier_ai2_100m_downscaling_survey.md`（Ai2 Vernier：HRRR 3km→100m 偏差订正降尺度，站点监督+物理残差先验+CRPS 集合训练，arXiv:2611.39922 摘要已核：集合均值 MAE 降 HRRR 风速 59%/温度 26%/露点 38%、2026 留出年 CRPS 全胜基线；代码+HF 权重+训练数据全公开但许可为 OlmoEarth 自定义需读条款；**摘要原文级证据："粗化回 HRRR 网格站点 MAE 几乎不变但结构消失"——站点 MAE 度量不出高分辨率价值**（母纪律 A 新维度第二例）；HRRR 域含 ERCOT，降尺度增强候选未实测）；**2026-12-09 新增②**：`nature_ai_weather_five_papers_survey.md`（Nature 主刊五篇 AI 天气论文合集导读，五 DOI 全核 200：GenCast/Aardvark/Aurora 索引；**PBC（10.1038/s41586-026-11126-x）次季节概率校准开源——接 AIFS-SUBS/ECMWF，MicroDuet 夺 AI Weather Quest 2025 全变量第一（校准层赢模型层），但复用前提=20 年回算即 RCP-20260927-003 待办；评估规范 1.5°/5 分位/第 19-32 天/RPSS 可直接沿用；WN-C（-026-10953-2）气旋千成员已业务化+开源，飓风事件背景层候选；编者"按发布时刻比较"=ex-ante 同构、"加成员 vs 校准"=固定预算回测同型）；**2026-12-11 新增**：`tabpfn_gust_nowcasting_survey.md`（TabPFN v3 表格基础模型融合 NYSM 地面观测 + HRRR 阵风潜势做 0–6h 阵风临近预报，arXiv:2612.02711v1 摘要已核/投 ERL/代码未公开；**核心=信息源随时效交接：观测主导前 1–2h、HRRR 约 2–3h 反超且由 SHAP 独立证实**（预报桥的 0–6h 尺度版）；混合 RMSE 全程最低但峰值低估/尾部偏窄（标量最优≠空间尾部可靠的又一例）；邻站按滞后相关非地理距离选；72 时效独立建模无轨迹连续性是反面；不进矩阵不抽条）；**2026-12-11 增量**：`sar_wind_tc_assimilation_jgr2026_survey.md` §7 追加作者团队官方号（港科大 CliMet Lab 12-08，同一篇 JGR-A e2026JD048125）披露的正文细节——11 组实验/按风速量级差异化权重、路径绝对误差 94.9→84.7→81.7 km、36–48h 子窗改善 16.3%（高于 48h 整窗 10.7%）、强度 10.45→10.21 m/s；整窗平均掩盖时效结构=聚合窗口也是口径；未抽条；**2026-12-14 新增**：`strata_nvidia_kmscale_ai_simulator_survey.md`（NVIDIA+三国家实验室 STRATA：4.9 km/10 min 全球公里级 AI 模拟器，NeurIPS 2026，arXiv:2606.31248 v2 摘要逐句已核；17 天 SCREAM 输出训练、tile 局地性前提、48 模拟日/MWh≈50×SCREAM、512 H100 日 741 模拟日；开源全核：GitHub Apache-2.0 203 文件、权重 OpenMDW 1.1、SCREAM Zarr v3 数据 CC BY 4.0（sdecadal 36.8TB+sdy1/sdy2 各~19.7TB）、NERSC 门户 200；HF 本机不可达未实测。方法候选：摊销能效口径（29 天回本/一年 10.6×，改善率绑定累计使用量）、模拟器≠预报器（SCREAM 同源验证+Iota 无观测检验）、无守恒约束 24h 水汽漂移+4.82%、"不如持续性预报"诚实披露正面案例、时间稀缺换空间丰富采样（MTD-20261127-003 反用）；不进矩阵不抽条）；**2026-12-16 新增**：`prithvi_wxc_v2_cross_region_survey.md`（IBM+NASA Prithvi-WxCv2 公里级模拟器跨区域/跨半球泛化，arXiv:2612.06594v1 摘要已核、无代码声明；**v2 代码/权重未放出**（v1 仓库 MIT 2026-02 后停更、HF 仅 v1 Apache-2.0），不进矩阵；训练数据 **CONUS404 本身公开：USGS CC0、DOI 10.5066/P9PHPK4F、4 km 逐时 43 年（水年 1980-2022）、RDA ds559.0 + HyTEST zarr/AWS，ERCOT 全域在域内——列数据源矩阵候选**（WRF 产品非真值、侧边界 ERA5 共同输入链，挂 MTD-20261127-001）；方法候选：可记忆标识替代机制学习（删经纬度编码零样本反超）、设计选择 vs 被验证因果（HemFlip +10% 有消融、其余靠设计反推）、97% 绑三前提（同 WRF 家族/3h 技巧/训练流形覆盖、作者自曝开放问题）、不公平比较的分基准处理（模拟器对 conus404、HRRRv1 对自身分析）；未抽条）；**2026-12-18 新增**：`qerainnet_quantum_rainfall_survey.md`（中国电信量子集团 QERainNet 量子特征调制做小时强降雨像素级分割，arXiv:2612.00839 摘要+HTML 全文已核；**核心=标题"误差降低 60%"口径错误**：CSI 0.0567→0.0922 是相对提升 62.6%（非误差），且相对同架构无量子 backbone 0.0820 仅 +12.4%、绝对 +0.0355；FAR 0.8863（十报九空）/POD 0.3276 才是可用性瓶颈；数据 DWD RADKLIM YW v2017.002（1km/5min/德国南部，JJA2022–24），τ=20mm 仅 0.0164% pixel-hour、重叠滑窗≠独立事件；天衍-176 浅线路真机 CSI 与仿真同 0.0922、论文自认非噪声可忽略；无代码仓库（GitHub 0 命中）；不进矩阵不抽条）；**2026-12-20 新增**：`sdwpf_wind_scada_survey.md`（SDWPF 风电场 SCADA 数据集，龙源电力真实场站：Scientific Data 11:649 (2024) DOI 10.1038/s41597-024-03427-5，figshare DOI 10.6084/m9.figshare.24798654；134 台华锐 SL1500/82 双馈、2020-01~2021-12 两年 10 min、>1140 万条；**两版本**：kddcup 245 天比赛版 vs **full 两年版含 ERA5 配对天气（湿度/风速/风向）+ 位置海拔 + 完整时间戳**——公众号只讲了前者；场址经纬度未公开（仅相对位置）、Wdir 是相对角非地理方向、Etmp 未清洗有 ~394℃ 非物理值；判定：**方法层试验田候选不进主数据链**——恰好补"气象格点→风机实测功率"机理层空白（ERA5 风速轮毂高度代表性/功率曲线条件离散/爬坡场内结构），验证后可迁移 ERCOT；ERA5 列与项目 ERA5 链同源）；**2026-12-20 下载实测**：figshare 清单+官方 md5 全核（parquet 292MB/CSV 1.7GB/245天 334MB），**license=null 数据许可未指定**；全量被 AWS WAF+带宽双重卡住（浏览器可下 ndownloader/files/46005810）；官方 7 天初始子集已 clone 验证——13 列字段确认、**比赛版粒度实为 15 min 非 10 min**、位置=米制相对坐标；未抽条）；**2026-12-21 新增**：`wenhai_e2e_ocean_forecast_survey.md`（文海-端到端：中国海洋大学 WenHai-E2E 全球 1/12° 涡旋分辨海洋预报，Sci Adv DOI 10.1126/sciadv.aeh9058 已核/Crossref 摘要与公众号一致、AAAS 正文 403 未核；融合(GSVC+MAP 纯观测初始场)→预报(Swin+块体公式)→反演三模块，Class 4 五维验证全要素胜 GLO12v4、涡旋命中 69.1% vs 40.6%；**官方仓库 Zhang-Koda/WenHai-E2E 已核：融合代码+图数据在、无 LICENSE、README 声称的 ONNX 权重缺失复现不可行**；方法候选：CRPS 复核 AI 模糊平滑 RMSE 虚假优势（双重惩罚）、PSS 相对基线、三阶段部署域微调消除分布漂移、部署依赖≠训练依赖口径、五项诚实局限；海洋域不进矩阵不抽条）；**2026-12-22 新增**：`severe_convection_nowcast_review_2026_survey.md`（闵锦忠等《基于AI的强对流短临预报综述》暴雨灾害网络首发 DOI 10.12406/byzh.2026-339，期刊页 200 但跳 captcha、Crossref 404，原文未核全为公众号转述；五类灾害×ML/DL 两主线、三瓶颈、物理约束三层面；**最值得记：格点 TS/ETS/POD 对位置偏差与结构不敏感须补 SAL 面向对象检验——"验证的量≠使用时的量"空间结构维度新实例**（U-HAT/Vernier/WenHai-E2E 之后）；另 L1/L2 抹平强回波、迁移学习业务先例、串联误差、多源插值人为误差；综述无数据无代码不进矩阵不抽条）；**2026-12-22 新增②**：`anemoi_observation_dynamic_graphs_survey.md`（ECMWF Anemoi 观测直读升级，官方 AIFS Blog 2026-12-18《Enter the observations》原文逐句已核、公众号转述准确；动态图每次前向按当前观测坐标重建（O96 40320 节点、地面报告每报告连 3 节点约 24000 报告覆盖 30%、ATMS superob O256 连 1 节点随扫描带移动）、推理时仅需目标坐标+时间；**站点级地面解码头：N320 ERA5 预训练权重全冻结、只训 1400 万参数新头（1985–2022 地面站）、读最近 4 个 O96 节点+海拔位置时间编码，2024-07-15 06UTC 单一个例 2m 气温 RMSE 低于"4点插值+6.5K/km 递减率"路径（法国/阿尔卑斯改善），官方明说单一个例不足推广**——U-HAT"低误差≠目标信号"的工程解法之一、格点→站点默认假设须显式检查；Anemoi-core/datasets Apache-2.0 已核未 clone；无数据产品不进矩阵不抽条）；**2026-12-22 新增③**：`china_power_transmission_network_2026_survey.md`（中科院地理所中国高压输电网空间数据集，Sci Data DOI 10.1038/s41597-026-09046-6 全文已核 + Figshare API 清单/md5 全核；2015-12/2020-12/2025-04 三期快照、220–1100kV 九级、四类 SHP+属性表 65.5MB；变电站抽样视觉核验 97.4% 但不量化米级位置误差、GridLinks 为模拟连接且跨期距离规则不同、Figshare license=null（与 SDWPF 同）；方法候选：快照差异≠真实变化(信息可用性变化冒充物理变化)、模拟连接非真值、精度口径不可互换、同数值电压≠电气兼容；中国域不进矩阵不抽条）；**2026-12-22 新增④**：`chinatcc30_tree_canopy_essd2026_survey.md`（南信大 ChinaTCC30 中国树冠覆盖，ESSD 18:9505–9533 DOI 10.5194/essd-18-9505-2026 全文+Zenodo Part1 API 已核；1975/1980 为 60m MSS 多年窗口基线(1972–77/1978–84)非严格单年、1985–2024 才 30m 逐年；KDAL-RF 样本省 48%/22% 两实验勿混用；NFI R²0.66→0.82、GEDI 0.54 优于 MODIS VCF；不确定性栅格=5折CV模型间标准差非绝对误差且 0 值二义；Zenodo CC BY 4.0、Part1 约44GB、本机 API 403 WebFetch 穿透；**两条与前篇电网数据集同构：口径/传感器断点伪装成真实变化、快照差异≠物理变化**；中国域不进矩阵不抽条）；**2026-12-22 新增⑤**：`shizhengshuji_five_datasets_batch_audit.md`（"实证数集"五篇批量审计：MPCID 降水集中度/PANDA-China 夜光/水污染排放/CHM_PRE V2 降水/GLC_FCS30 土地覆盖；5 论文 DOI+数据入口全核 200、Zenodo 2 卷许可实测 cc-by-4.0——**公众号误报水污染为 CC BY-NC-ND（第二起许可口径问题）**；五套均中国域（GLC_FCS30 全球但单年 2015）不进矩阵；方法候选：生成段与观测段分段使用、同数据集内指标可靠性分层（PCD 0.902 vs DPCI 0.526）、分类粒度与精度反向（82.5/71.4/68.7%）、降水事件检测与量级精度分列（误报率 0.24）、降尺度精度由代理权重决定；均未抽条）；**2026-12-22 新增⑥**：`huaye_soybean_weather_premium_weekly_20261222_survey.md`（弘业期货豆类周报用户分享 PDF：南美天气升水驱动美豆/豆粕反弹；**"天气升水"=气象→价格跨市场同构案例**（预报→产量预期→价格，对照 ERCOT 电价尖峰）；期货周报天气论证停留在看图说话层无量化距平——与项目量化链路纪律对照；钢联/Wind 为国内商品付费数据源仅记存在性；版权报告仅要点概括不复制原文，不进矩阵不抽条）；**2026-12-22 新增⑦**：`guosen_multi_asset_bond_weekly_20261222_survey.md`（国信证券多资产周报用户粘贴：债市冲高与负债成本下移；**两条价格机制案例**：负债成本→边际买家门槛→利率中枢（制度性成本变化改变边际出价，与项目电价中枢漂移同构）、"资金价格是天花板"的利差锚定推导（存单+15bp→十年国债约束位≈1.5，互换隐含降息仅 7bp——先算锚再谈偏离）；华发事件→信用债流动性冲击（个体事件放大为市场级，与极端天气系统性联动同构）；与气象无直接交集不进矩阵不抽条）；新增 `method_knowledge_digest.md`（11-27~12-04 共 11 篇调研的方法候选逐条对照 kb：八条母纪律、证据分级、沉淀建议与自查更正，未改 kb） |
| [release-notes_v0.1.0.md](release-notes_v0.1.0.md) | 旧仓库首版能力清单（历史存档） | 早期能力边界与数据源覆盖范围 |

## 诚实声明

- **忠实性**：话题档案的"交流记录""研究过程流水"两节是**原文摘录**，只做归拢、不改一字；
  "话题概述""结论去向""素材缺口"三节为汇整人所写。
- **工具链条目**：T16 收录的是 git / GitHub / 凭证 / 问候等与领域研究无关的记录，保留是为了不丢上下文。
- **人工补记**：T14、T15 的"交流记录"节含**人工补记**——2026-09-29 起的对话未被工具摘要，
  该两节仅记录可确证的诉求原文，并已显式标注"非工具生成"。
- **已知留痕缺口**：T09、T12 及 T10 的部分轮次没有变更日志与会话摘要（Trae 会话摘要只落盘到 2026-09-28），
  其过程记录的唯一留痕是迁移后的 kb 条目正文。这是**素材缺口，不是遗漏**，已在各话题档案中显式标注。

## research-log/ 写法约定（面向后续）

- 命名：`YYYY-MM-DD_<主题>.md`，一轮研究一个文件；同日多轮加后缀 `-2`
- 内容：**流水账**，不是结论摘要。记原始输出、试错、报错原文、被否决的想法、当轮的判断依据
- 允许粗糙、允许重复、允许矛盾——这是土壤，不是成品
- **不要在这里写结论**；结论属于 kb/。写完条目后回头补一行"本轮产出的 kb 条目 ID"
- 只增不改；写错了在文末追加"更正"段，不要回改历史

## 使用规则

- 新增原始材料：放入对应子目录，在登记表加一行，注明支撑哪些条目
- 本层文件不修改、不重排——溯源材料必须保持采集时原样
- 条目若与原文冲突，**以本层原件为准**，修正条目并跑 `python kb/kb_lint.py`
- 引用格式（条目/技能 → 原始材料）：只给文件名 + 日期/话题定位，不复述原文内容

```markdown
> 溯源（raw/）:
> - `raw/topics/T14_负价跨境耦合与短期预报.md` 二、研究过程流水（原文）
```
