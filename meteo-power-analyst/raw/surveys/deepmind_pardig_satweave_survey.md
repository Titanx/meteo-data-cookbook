# Google DeepMind PARDIG + SatWeave 开源数据集调研

- 日期：2026-11-14
- 起因：用户指令"调研微信公众号文章 + 总结知识"（EarthAi 公众号转 DeepMind 2026-11-13 发布）
- 溯源验证链：公众号文章 → DeepMind 博客（deepmind.google 200，本地 urllib 直连可达）→ WeatherNext 官方页 → **官方数据指南 developers.google.com/weathernext/guides/{pardig,satweave}（.com 本地直连超时，developers.google.cn 国内镜像域实测 200）** → GCS 桶匿名探测（列桶/Colab 均 200）
- 结论先行：**两桶匿名公开（免 GCP 账号），Zarr v3，CC BY 4.0**，国内访问 developers.google.cn 文档镜像 + storage.googleapis.com 数据面均实测可达。

## 一、这是什么

DeepMind 2026-11-13 开源的 WeatherNext 3 模型背后两个基础数据集：

| | PARDIG | SatWeave |
|---|--------|----------|
| 全称 | Precipitation AI Reanalysis - Densely Inferred GPM | 全球静止卫星影像统一拼接 |
| 内容 | AI 降水估计（再分析级） | 17 谱段卫星影像（7 反射率 + 10 亮温，K） |
| 分辨率 | 0.1°（~10km），1801×3600 | 0.1°（~10km），1801×3600，EPSG:4326 |
| 时间步 | 15 分钟（:00/:15/:30/:45 UTC） | 历史 30 分钟（2016–2025）/ 现在 1 小时（2026→） |
| 覆盖 | 1999→现在（两版拼接） | 2016→现在 |
| 训练目标 | **GPM CORRA**（星载雷达-辐射计联合算法）降水 swath | — |
| 输入 | 见下方版本差异 | — |
| 延迟 | 批次每 6h 发布，有效延迟 **2–8h（均值 ~5h）** | **~1h** |
| 桶 | `gs://pardig_1/` | `gs://satweave_1/` |
| GEE | LR 全量 1999-2023 + NRT 静态档 2016-01~2026-10 | — |

### PARDIG 双版本口径（文章没说清的关键）
| | PARDIG-NRT | PARDIG-LR（Long-Record） |
|---|-----------|--------------------------|
| 覆盖 | 2016-01-01 07:45 UTC→（持续更新） | 1999-01-01→2023-12-31（静态） |
| 输入 | **ECMWF HRES 0.1° + SatWeave**（11 通道） | **ECMWF ERA5 0.25° + NOAA GridSat-B1 + 极轨微波探测（AMSU-A/MHS/ATMS）** |
| 定位 | 业务/近实时 + 2016 后分析 | 1999 起多年代际长序列 |

- 公众号/博客说"PARDIG 历史资料覆盖 1999 至 2026 年"是**简化口径**——实为 LR(1999-2023)+NRT(2016→)两版拼接，两版输入分辨率/观测系统不同，**跨 2023 边界的长序列分析注意口径断点**（官方 Limitations 有历史观测系统变迁提示）。
- "以 NASA 雷达为基准"准确表述：训练目标是 GPM Core Observatory 的 **CORRA** 算法反演 swath（稀疏轨迹，非格点产品），AI 推密到全域。
- PARDIG 同时是 WeatherNext 3 降水头（experimental_tp_1hr）的训练目标：CRPS 比 IMERG 训练头低 ~15%、比再分析训练头/WN2 低 ~30%。

### SatWeave 细节
- 5 个静止轨道位置：GOES-East、GOES-West、Meteosat Prime(0°)、Meteosat IODC、Himawari——**博客配图写"six"是笔误**，官方 docs 两处均明确 five。
- 统一投影/重定标/时序对齐（原始 10–30 分钟扫描节奏不一）；GEO 覆盖仅 **±60–65° 纬度**（极区缺口）。
- **部分波段非全星座**：509nm 仅 Himawari；1370nm 仅 GOES 系；470/2250nm 无 Meteosat。用波段前查覆盖表。
- 官方点名应用：光伏出力估算、野火监测；也是 PARDIG-NRT 的输入。

## 二、精度与验证（官方口径）
- 对比基准：US MRMS、EURADCLIM、JMA Radar-AMeDAS 三大陆基雷达网 + 全球 3.6 万站。
- 小时降水探测 CSI 在轻–中雨（0.3–2.5 mm/h）比 **IMERG-Final 高 >30%**；极端降水优势明显；无雷达/雨量计区域仍保精度（学的是星载传感）。
- 判别指标细节（CSI 曲线、阈值）见官方 research paper（docs 页链接）。

## 三、获取途径（全部实测）
1. **GCS 匿名公开**：`gs://pardig_1/`（首层前缀 `LR/`、`zarr/1999_to_2023/predictions.zarr`、NRT 在 `NRT/zarr/2026_to_present/`）与 `gs://satweave_1/`（`zarr/2016_to_2025/mosaic.zarr/...`）——JSON API 匿名列桶实测 200，**免 Google Cloud 账号**（docs 写"with any Google Cloud account"表述过严，实测匿名即可）。
2. 格式 **Zarr v3**，(time, lat, lon)；**桶根路径直接 GET zarr.json 会 404**（子目录层级），正确入口用列桶 API 或官方 Colab。
3. 官方 Colab 入门指南（匿名 200）：`storage.googleapis.com/weathernext-public/colabs/Pardig_Starter_Guide_Zarr_on_Google_Cloud_Storage.ipynb`、`..._Earth_Engine.ipynb`、`SatWeave_Starter_Guide_Zarr_on_Google_Cloud_Storage.ipynb`。
4. Earth Engine：PARDIG 历史 catalog 静态档（需 GEE 注册）；SatWeave 仅 GCS。
5. **国内直连坑**：`developers.google.com` 超时（WinError 10060）→ **`developers.google.cn` 镜像域实测 200 内容一致**；数据面 `storage.googleapis.com` 匿名 GET 实测 200（速度未压测）。
6. WeatherNext 3 预报本身（企业接口/BigQuery/Maps）与这两个数据集是两码事——预报走 developers.google.com/weathernext/guides/models。

## 四、与本项目的相关性
- **PARDIG-LR（1999 起 15min/0.1°）**：本项目降水数据栈（IMERG 0.1°/30min、GHCN/ASOS 站点）的强补充——匿名 GCS 通道比 Earthdata 顺；对标 IMERG-Final 的精度声称若复核成立，可作为两产品交叉验证对。
- **SatWeave**：官方点名光伏出力场景，与矩阵已有 Himawari P-Tree 原始行互补——SatWeave 免自建多星拼接/定标管线，17 通道 0.1° 逐时直接可用。
- 下一步实测候选：匿名拉 SatWeave 单时步样例验证 zarr v3 读取（Python zarr-python 需支持 v3）+ 国内链路速度。

## 五、匿名拉样实测（2026-11-14，国内家宽直连）

环境：zarr-python 3.4.2（v3 支持）+ obstore 0.12.1，匿名无凭据。

### 5.1 官方权威入口路径（来自 Colab notebook 解析）
```
gs://pardig_1/
├── LR/zarr/1999_to_2023/predictions.zarr                      # 空间访问 chunk (4,1801,3600)
├── LR/zarr_rechunked_as_timeseries/1999_to_2023/...           # 时间序列 chunk (time:-1,5,5)
└── NRT/zarr/{2016_to_2025,2026_to_present/<ts>/predictions.zarr}
gs://satweave_1/zarr/{2016_to_2025/mosaic.zarr, 2026_to_present/<ts>/mosaic.zarr}
```
- 变量：PARDIG `precipitation`（**m/h，×1000=mm/h**）；SatWeave 17 个独立变量 `mosaic_XXX_nm`（波段即变量，不是 (17,lat,lon) 立方体）。
- 2026_to_present 流：**每帧一个独立 zarr 目录** `<YYYYMMDDTHHMMSS>/`，单帧 SatWeave 每波段 (1,1801,3600) float32、PARDIG 2D (1801,3600)。

### 5.2 Zarr v3 结构细节（zarr.json 实测）
- chunk key encoding default（separator `/`）→ 3 维数组 chunk key 是 **`c/0/0/0`**（不是 `c/0`，猜错 404）。
- codecs = `bytes(little) + zstd(level 0)`：**有压缩 → HTTP Range 部分读无效**，读中国子域也必须整 chunk 下载解压。
- SatWeave 波段 attrs：TOA reflectance，units %，valid_range [0,100]，fill NaN；GEO 覆盖 ±60–65°、部分波段非全星座（470nm 仅 GOES×2+Himawari）。
- PARDIG/SatWeave 2026 帧级 zarr 打开 ~3s（元数据小），2016_to_2025 十年大 store 打开也快（v3 无 consolidated metadata 开销问题）。

### 5.3 帧流规模与延迟（列桶实证）
- SatWeave 2026_to_present：**7622 帧**（逐时，最新 `20261114T130000`，~1h 延迟与官方声称一致）。
- PARDIG-NRT 2026_to_present：**30475 帧**（15min 一帧、6h 批量入库，最新 `20261114T103000`，有效延迟 ~3.5h 在官方 2–8h 区间）。
- **列桶坑**：`maxResults=1000` 截断（盲列只回 999 个前缀，"最新帧"会错停在旧日期）→ 要么 pageToken 翻到底（30475 帧要 ~67s），要么 **`startOffset` 前缀过滤**只列近期帧（~1–3s，推荐）。

### 5.4 obstore 匿名访问坑
- `GCSStore(bucket, prefix)` 默认会去请求 GCE metadata（169.254.169.254）取 token，本机/非 GCP 环境直接报 NetworkUnreachable → 必须 **`skip_signature=True`**。
- 默认请求超时太短，国内链路读 26MB chunk 会 Body TimedOut → `client_options={"timeout": "600s"}`。

### 5.5 国内链路速度（重大限制）与并发分片对策
- urllib 单流 Range 实测：**~0.03 MB/s**（2MB 花了 60s）。一个 26MB 未压缩 chunk 单流要 ~15 分钟。
- **并发分片下载实测有效**：8 连接并发 Range 分段拼装 → **0.15–0.24 MB/s（提速 5–8 倍，近似线性）**。SatWeave 波段 chunk 16.8MB@75s、PARDIG 帧 1.3MB@8.6s，两帧验证总耗时 86s。
- 压缩比差异大：SatWeave TOA 反射率 1.5x（26→16.8MB）；PARDIG 降水 **19.7x**（26→1.3MB，大片 0 值 zstd 压得极好）——降水帧实测秒级可拉。
- **结论**：匿名通道国内直连"并发分片后可用"——单帧/小样例秒级~分钟级；批量拉全 17 波段（~280MB/帧未压缩）仍需海外出口，或改走 GEE 静态档。

### 5.6 物理自洽验证（中国子域 lat 20–45N / lon 95–125E，并发分片拉取）
- **SatWeave 白天帧 20261114T060000 UTC（北京 14 时）640nm TOA reflectance**：中国子域 min/max/mean = 1.65/79.35/18.56 %，NaN 占比 0%——云顶高反射（~80%）+ 晴地低反射（<20%）量级正确，白天模式验证 ✓（夜间帧可见光应近 0，未测）。
- **PARDIG-NRT 最新帧 20261114T103000 precipitation**：中国子域 0–37.76 mm/h，mean 0.084，>0.1mm/h 面积占比 2.8%——非负 ✓、有雨区 ✓、峰值中雨量级 ✓。
- 落盘样例：`data/pardig_satweave/`（satweave_2026_20261114T060000_cn_640nm.npy、pardig_nrt_20261114T103000_cn.npy、stats.json）。

## 六、论文原文核对（2026-11-14 第二轮，公众号解读 → arXiv 溯源）

起因：公众号"空天感知"2026-11-14 发布 PARDIG 论文解读（mp.weixin.qq.com/s/Up6g4WwW9LAZ34P6Dbq0Pg），溯源到 arXiv 原文并逐项核对。

### 6.1 论文与作者
- **arXiv 2611.13941**：PARDIG: Global Precipitation Estimates Learned from Sparse Satellite Observations，2026-11-10 提交（abs 页与 HTML v1 版国内直连均 200）。
- 17 位作者 Google DeepMind + Google Research，一作 Guy Shalev / Stephan Rasp / Boris Babenko——GraphCast / GenCast / WeatherNext 原班人马；架构脱胎 WeatherNext 3（spherical graph-mesh transformer，40,962 节点二十面体网格，16 层、潜维 512，整球无分块边界伪迹）。

### 6.2 关键机制（公众号解读 + 论文 HTML 全文核对一致）
- **监督信号唯一来源**：GPM DPR + GMI 经 CORRA 合并的近地表降水率；地面雷达/雨量站**零参与训练**→ 地面网络评估完全独立。
- 稠密输入两路：HRES 13 个气压层（温/位势/风/湿/垂直速度+地面场）+ SatWeave 11 个通道 30min（**PARDIG 只用 SatWeave 17 波段中的 11 个**）；LR 版换 ERA5 + GridSat-B1 + 极轨微波。
- **坐标查询输出头**：任意经纬度+时间偏移 → 潜网格插值 → 分档降水概率分布 → QPE 转降水率；训练时只在 GPM 足印真值位置监督，推理在全球 0.1°/15min 网格密集查询。0.1°/15min 只是本轮输出设定，架构支持更密。

### 6.3 量化成绩（论文原文数字，公众号解读逐项核对 17/17 命中）

CSI 三雷达网多年平均（MRMS/EURADCLIM/JMA 排序一致）：

| 阈值 | PARDIG-NRT | MSWEP-GC | IMERG Final | ERA5 |
|---|---|---|---|---|
| 1 mm/h | **0.48** | 0.43 | 0.38 | 0.28 |
| 4 mm/h | **0.37** | 0.29 | 0.26 | 0.10 |
| 25 mm/h | **0.12** | ~0 | ~0 | ~0 |

- 站点逐站（36,678 个质控站）：**89.9% 站点胜 IMERG Final**（CSI 0.36 vs 0.28，+28.5%）；热带副热带 2,841 站 **96.8% 胜（+52%）**；IMERG 反超集中在落基山/阿尔卑斯高山站。
- 2024–2025 训练期外年份成绩不掉（泛化 ✓）。
- 案例：2025-07 得州 Kerr County 山洪（15/25mm/h CSI 0.29/0.10 vs IMERG 0.08/0.02，跟住单对流单体）；2023-08 斯洛文尼亚洪水（雨带结构跟住，末段强度报高）；2024-08 台风"珊珊"日本（复现东北象限不对称 + feeder 雨带）。
- 下游：WeatherNext 3 训练目标从 IMERG 换 PARDIG → 降水预报技巧提升（数据本身可当训练燃料）。

### 6.4 对本项目的增量含义
- 极端雨强段（>4mm/h）是 PARDIG 与所有现役产品拉开代差的地方——对山洪/极端事件应用价值最大；IMERG 反超仅限中纬度高山复杂地形。
- PARDIG 用 SatWeave 11 通道 → SatWeave 17 波段里其余 6 个（多为高空/短波通道）可能是光伏场景独有增量。
- 上轮"轻–中雨 CSI 高 >30%"应更新为精确口径：轻雨（1mm/h）+26%、站点总体 +28.5%、热带 +52%、极端（25mm/h）约 4 倍。

## 七、第三篇解读的增量（ControlRun 2026-11-25，arXiv 同篇论文）

公众号：mp.weixin.qq.com/s/70NLEzUxozKZB7JQlVa4Gw。与第六节的论文核对一致，**无新数据集、新数字冲突**；但补出了原解读没展开的评估设计与结构诊断，属于数据类知识，补录如下。

### 7.1 监督信号的具体几何（此前缺）
- CORRA 足印不是格点图：单足印约 **5 km 见方**，GPM 核心站 **65° 倾角轨道、245 km 宽条带**，覆盖到南北纬约 **67°**；训练窗为目标时刻 ±1 h，约 **50 万个足印**（每小时约 25 万）。
- 足印**保持原始位置与时刻，从不网格化**。作者明确：先网格化就退回"稀疏观测插值"老问题，且抹平观测误差结构；在坐标上算损失 = 有真值处学习、无真值处靠潜表示连续性外推。
- 输出头是 **14 个强度区间**的分类概率；确定性 QPE 用**随强度变化的概率阈值**反演，而不是取中位数——中位数会因质量集中在干/弱雨而低估频率与强度。这两点是 PARDIG 与常规回归式降水产品的关键实现差别。

### 7.2 评估设计的两处硬功夫
- **跨模态独立**：训练监督只有星载雷达，地面雷达/雨量站零参与；评估用的 MRMS、EURADCLIM、JMA Radar-AMeDAS 是雨量计校正的地面产品，两者无共同定标链条。这比"训练/测试随机切分"更能证明可迁移性。
- **训练期重叠的正面处理**：主评估期 2016–2023 与训练期重叠，作者理由是 GPM 窄条带每小时只覆盖格点观测的百分之几，绝大多数被评估时空点没有过境；另用 **2024–2025 严格样本外**检验，雷达评估无退化（美国 1 mm/h 仍 0.48–0.49、15 mm/h 0.24–0.25，训练期均值 0.21），对 GPM 自身则出现小幅差异。

### 7.3 结构诊断：平滑改善了但没消除
- 50–200 km 波段球谐方差高于 MSWEP-GC / IMERG Final / HRES，中尺度结构没被抹平。
- 对 MRMS 的空间去相关长度：PARDIG **240–250 km**，雷达真值 **150–170 km**，IMERG/HRES 290–300 km，MSWEP 330 km。PARDIG 比对照更接近雷达，但**仍明显长于雷达**——0.1°/15 min 下不可能完全消除平滑。
- 15 min 帧间去相关接近瞬时雷达，快于形变插值类卫星产品（后者帧间靠运动矢量外推，天然更平滑）。
- 频率偏差在各阈值上平稳；精确率与召回率几乎同时提高，说明 CSI 提升来自时间与位置判断更准，不是多报。

### 7.4 新增边界（取数前必须知道）
- **PARDIG-NRT 不是纯卫星产品**：输入包含 ECMWF HRES 0–5 h 短程预报（13 气压层 0.25°，地面场另有 0.1°），信息上继承 ECMWF 分析/预报能力；只是降水仍显著优于同一套模式的降水输出，说明增益不是复制模式。LR 版才换成 ERA5 + GridSat-B1 + 极轨微波。
- 高海拔（落基山、阿尔卑斯）优势缩小甚至个别站落后；欧洲阿尔卑斯冬季降水偏低。可能原因是 GPM DPR 对弱降水/降雪敏感度限制，**机制未证实**。
- GPM 覆盖止于约 ±67°，极区属无约束外推；约七成海洋面没有外部检验（独立验证全在陆地）。
- **24 h 累积上 MSWEP-GC 可比甚至略优**——优势随累积时长收窄；PARDIG-LR 在 2008 年前因早期卫星稀疏存在分布偏移。
- 相对 LR，NRT 与 LR 重叠期面积加权全球均值差在 **2% 以内**；但要拼接长序列时仍按第六节的输入口径断点处理。
- 三极端个例补充：得州 Kerr County（2025-07，15/25 mm/h 事件级 CSI 0.29/0.10 对 IMERG 0.08/0.02）、斯洛文尼亚（2023-08，末段强度报高但全阈值胜）、台风珊珊（2024-08，24 mm/6h 处 0.46 对 0.43）。

### 7.5 对本项目的净更新
- 现有 `RCP-20261114-001` 的取数管线结论不变；本条只强化"**PARDIG 是模式短报 + 静止星 + 星载雷达监督的产物，不是纯观测真值**"这一定性，用于避免把它当独立地面真值。
- 本项目关注小时尺度缺口与极端事件，PARDIG 的强项（>4 mm/h、15 min、对流核位置）与需求匹配；但 24 h 累积上 MSWEP 可比，若转到跨日持续性分析不能再默认 PARDIG 最优。
- 高海拔/冬季/极区/海洋四类区域不外包结论；德州山洪个例在 ERCOT 域内，可作为后续极端降水 × 电价事件复用的候选输入，但需先核实数据是否覆盖事件时刻。

## 引用素材
- 博客：deepmind.google/blog/opening-the-datasets-behind-our-ai-weather-models/（200）
- 官方指南：developers.google.cn/weathernext/guides/pardig、/satweave（.cn 镜像 200）
- WeatherNext 页：deepmind.google/science/weathernext/（200，"Access PARDIG/SatWeave"入口）
- GCS 匿名探测：storage.googleapis.com/storage/v1/b/{pardig_1,satweave_1}/o（200）
- **论文原文：arxiv.org/abs/2611.13941（200）、arxiv.org/html/2611.13941v1 全文（200，864KB，国内直连可达）**
- 公众号解读：空天感知 2026-11-14《谷歌用 AI 重做全球降水数据》（mp.weixin.qq.com/s/Up6g4WwW9LAZ34P6Dbq0Pg，200；17 项数字与论文原文逐项核对全部一致）
- 公众号解读：GongPro 2026-11-17《降水数据集对上 IMERG-Final：轻到中雨的小时级探测技巧高出 30% 以上》（mp.weixin.qq.com/s/SetFhFLEIb5zJwLpw2ohbg，200；DeepMind 官博精读，30% 口径仅限轻–中雨小时级探测、得州 Hill Country 图为 MRMS/PARDIG/IMERG 观测并排非预报，均与论文+官方 docs 口径一致，无新事实）
- 公众号解读：ControlRun 2026-11-25《Google DeepMind提出PARDIG：基于稀疏卫星观测的全球AI降水估计》（mp.weixin.qq.com/s/70NLEzUxozKZB7JQlVa4Gw；同一论文，补出足印几何 / 跨模态独立评估 / 样本外 2024–25 / 空间去相关长度 / 新增边界，见第七节）
- 公众号解读：有趣的麻辣烫 2026-11-23《DeepMind 把气象底数开放了，不用再洗数据》（mp.weixin.qq.com/s/DdmhbhcCnXToK1a97NIHXA；科普向，无新事实；其"四个坑"与第五节实测全部吻合，唯 PARDIG-NRT 含 ECMWF HRES 短报一节未提——见 7.4 取数边界）
- 通道复确认（2026-11-30）：两桶匿名仍可达，PARDIG-NRT 15 min 帧与 SatWeave 逐时帧均已更新至 2026-11-29（startOffset 列前缀），PARDIG-LR 静态档在位——管线可长期依赖。
- 2026-11-30 抽条：§7.4 的验证域边界（七成海洋面无检验 / 极区外推 / 高海拔优势缩小 / 阿尔卑斯冬季偏低）已并入 `kb/methods/MTD-20261127-001` 新增"验证覆盖 ≠ 本地精度"节（触发：公众号"有趣的麻辣烫"11-23 解读坑 4）。
