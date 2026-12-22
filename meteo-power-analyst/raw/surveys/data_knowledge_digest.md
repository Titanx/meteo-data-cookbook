# 数据类知识总结（截至 2026-11-25）

> 定位：把项目里"取数、数据源、口径、版本、访问坑"一类知识集中成一份可查的总览。
> 范围：只覆盖数据侧；"气象 → 出力 → 缺口 → 电价"的建模结论不在本文，见 `kb/CONCLUSIONS.md`。
> 依据：`kb/examples/datasource_matrix.md`（最后同步 2026-11-19）、`kb/catalog.md` 主题索引、`kb/pitfalls/catalog.md`、`raw/surveys/` 各调研笔记。本文是**索引与纪律总结，不替代条目正文**。

## 1. 数据类知识放在哪里

| 位置 | 回答什么 |
|---|---|
| `kb/examples/datasource_matrix.md` | "能不能拿、拿的时候会怎样"——7 个分节（再分析/NWP、观测型降水、海洋、卫星、雷达、电力市场、合成派生），按源列出变量 / 获取方式 / 凭证 / 已知限制。**不记数值结论** |
| `kb/catalog.md` §主题索引 | 按数据源和通用技术把条目 ID 串起来；新增源必须同时登记此处 |
| `kb/pitfalls/catalog.md` + 单条 PIT | 坑的"排查信号"——下次怎么认出来、怎么绕 |
| `kb/recipes/` 的取数 RCP | 端到端可勾选流程；与流程绑定的对比数字留在 RCP 的"结论/主结果"节（EXP 目录因此为空） |
| `raw/surveys/` | 外部数据集/论文的原始调研；候选源先留这里，验证通过才进矩阵与 RCP |

一句话：**矩阵管选源，RCP 管怎么拿，PIT 管别踩，surveys 管还没进来的东西。**

## 2. 数据源全景（按凭证难度分层）

| 层级 | 代表源 | 典型用途 |
|---|---|---|
| **匿名直连优先** | Open-Meteo（Archive/Forecast/Previous Runs/Seasonal）、NASA POWER、GOES/Himawari 公开桶、IGRA v2.2、GHCNh（S3）、IEM ASOS、Energy-Charts、GEM CDN 直链、AEMO NEMWEB、GCS `pardig_1`/`satweave_1`、Zenodo 匿名档、TPDC、BSRN/PANGAEA | 日常气象与市场取数主力；能匿名就不申请账号 |
| **需 Earthdata Login（免费）** | GPM IMERG、ASTER GDEM/WBD、NSIDC-0813；PODAAC 镜像的 OSTIA | 下载走 Earthdata Search / HTTPS 虚拟目录 / `earthaccess`，云上直读另需 us-west-2 + S3 凭证 |
| **需 key / token / 注册** | GK2A（KMA key）、EIA API、ENTSO-E token、EM-Earth（Globus）、MSWEP（注册且禁商用）、GEE 静态档、Copernicus Marine（OSTIA CMEMS） | 仅在匿名源无法替代时启用 |
| **访问被封锁 / 已弃用** | ERCOT 官网（反爬 + 中国 IP）、ESIOS/REE（域名级 WAF 全 403）、CMA CMADaaS（需内网）、IGLD（API 超时） | 已有替代通道，不要在原路上耗时间 |

**派生/合成数据**单列一类：NSRDB → pvlib、站点代表点合成、IGCC 气候指标、**TGW/reV 风光 CF**（模型估计非实测）、PARDIG（AI 估计，非纯观测）。这类源使用时必须写清"是估计不是测量"。

## 3. 反复出现的数据坑（按病因聚类）

### 3.1 来源与版本漂移——最隐蔽
- NASA POWER 辐照被误当成 MERRA-2 单一来源 → `PIT-20260930-002`；同一段会被 FLASHFlux → SYN1deg 覆盖 → `PIT-20260930-003`。
- 历史预报归档逐 lead 同质性：`PIT-20260929-003`（D7 偏差 +142.6 W/m²）；NASA POWER 默认 LST → `PIT-20260930-004`。
- MODIS C7：**算法沿用 C6.1 但输入定标/陆水掩膜/定位 LUT 变**，且 `MOD10A1` V7 删掉雪反照率层 → survey `nsidc_0813_modis_v7_terra_survey.md`。
- GFA 原版 C6 与 2026 扩展版 C6.1 不建议拼接 → survey `global_fire_atlas_survey.md`。
- **判据**：跨版本/跨产品拼接前必须做重叠期对照；"同系列"不等于同口径。

### 3.2 时间口径——最易系统性污染
- 当地日 vs UTC：`PIT-20261003-002`（PCC 凭空掉 0.09~0.28）、`PIT-20261004-002`（Storm Events 时间戳是 LST）、`PIT-20261002-003`（SCADA 10 min + 本地时）。
- 单位与语义：NASA POWER 默认 LST；IEM ASOS 全英制；EIA-930 时间戳是区间结束须 −1 h；Open-Meteo **风速默认 km/h** → `PIT-20261026-001`。
- **静止假设**：体扫内不同仰角不是同一时刻（PAR OSSE survey）；逐 lead 归档不是同一模式版本（`PIT-20260929-003`）。

### 3.3 静默截断与结构陷阱——不报错才危险
- S3 列举 1000 条上限被误读为"归档止于某日" → `PIT-20260930-005`；MRMS 归档同样有分页截断。
- 同一 CSV 堆叠 81 个累积快照，行数虚增 41 倍 → `PIT-20261003-001`。
- 增量下载 end 左闭右开 / 节点过滤 / 重叠 chunk / 月份硬编码 → `PIT-20261003-004`；EIA-930 储能列静默切换 → `PIT-20261003-005`。
- 表头与分隔符：Greenbyte CSV 用 `# ` 做表头且字段含逗号 → `PIT-20261002-002`；AEMO MMS 双引号不剥除会让时间全 NaN → `RCP-20261102-001`。
- **否定性结论取证**：整数先怀疑工具上限；"止于某日""只有某通道"至少换一种接口交叉验证。

### 3.4 云存储与大文件
- GCS Zarr v3：chunk key 是 `c/0/0/0`；`obstore` 默认去 GCE metadata 取 token，本机必须 `skip_signature=True`；bytes+zstd 有压缩，读子域也要整 chunk；国内单流 ~0.03 MB/s，8 连接并发分片提速 5–8 倍 → `RCP-20261114-001`。
- Zenodo：裸域 DNS 屏蔽 + 边缘 IP 池 + 单连接限速 + 大并发 0 字节 `.part` + 链路挂死，五重坑症状完全不同 → `PIT-20261002-001`；超大 zip 用前 4 MB raw + 稀疏文件绕 `stored_eof` → `RCP-20261110-001`；小文件也会 `IncompleteRead`，按 API size 校验后重试 → `PIT-20261026-001`。
- **规律**：整数/静止/完整度"看着对"时，优先怀疑工具上限或分页，而不是数据真的没有了。

### 3.5 产品本身不是真值
- Meteostat 中国站降水 100% 是 MOSMIX 模式值 → `PIT-20260719-001`、`PIT-20260930-007`；再分析网格不能当站点实测。
- TGW/reV 是模型估计发电、IGCC 是全球年度聚合、PARDIG-NRT 输入含 ECMWF HRES 短报、NSIDC-0813 训练先验来自 ERA5、WeatherDreamer 无公开产品——都不能当独立观测真值。【2026-11-27 已一般化为 `methods/MTD-20261127-001`（共同输入链甄别）与 `methods/MTD-20261127-002`（改善率指标归因）】
- **判据**：用某个产品验证另一个产品前，先查两者的共同输入与定标链条。

## 4. 选源与使用纪律

1. **宁可无数据，不可假数据**：受限源在结论里显式标"数据缺失/骨架"，不留空猜。
2. **匿名优先**；凭证走环境变量，禁止写进脚本 → `MTD-20260907-001`、`PIT-20260930-001`。
3. **原始响应按源落盘，口径修正只在派生层**；`data/` 不进版本库，产品退役前必须把原始数据留在本地（MODIS V6.1 退役即不可复现）。
4. **先算同期上界，再谈预报技能**；事前（ex-ante）与同期分报 → `DEC-20260930-002`、`CONCLUSIONS.md` §4。
5. **换一个实现还成立才进 kb**：跟着代码走的接口细节留 skills，不进知识层。
6. 新增数据源时同步更新三处：`datasource_matrix.md`、`kb/catalog.md` 主题索引、`raw/README.md` surveys 登记；改完跑 `kb_lint.py` 与 `secret_scan.py`。

## 5. 候选与观察清单（未进主线）

| 源 | 状态 | 关键限制 |
|---|---|---|
| PARDIG + SatWeave | **已进矩阵 + RCP**，取数管线实测可用 | NRT 吃 HRES 非纯卫星；±67° 外、海洋无外部检验、高海拔/冬季弱、24 h 累积不占优；LR/NRT 输入口径断点 → survey 第七节 |
| Global Fire Atlas | survey 级候选，管线可复用 | 两版不拼接；蔓延速度未独立验证 → survey |
| NSIDC-0813 / MODIS C7 / Terra 停测 | survey 级观察，**不进矩阵** | 0813 止于 2023 且训练用 ERA5；MODIS V7 删雪反照率；Terra 2026-12-01 停新观测 → survey |
| WeatherDreamer | survey 级，方法参考 | 预印本、无公开产品、12 h 时效、辐照度高估 37–45 W/m² |
| PAR OSSE | survey 级，方法参考 | OSSE 理论上限，无数据产品 |
| OSTIA / Sentinel-1 SAR / CORA | survey 级，海上备用 | 滚动窗口、MOTU 下线、版本自曝问题等见矩阵 |
| WMO S2S | 唯一 draft 条目 `RCP-20260927-003` | 注册与回算未完成 |

## 6. 一句话给后来者

这套知识库对数据的最强纪律不是"知道哪个源最好"，而是**先把口径、时间和来源归因钉死，再谈数值结论**；几乎所有被推翻的结论，都是因为这三件事中有一件没做。
