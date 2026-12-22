# WIND-Bench 论文调研（arXiv 2026）

> 调研日期: 2026-09-27
> 论文: WIND-Bench: A Benchmark Dataset for In-Situ Near-Surface Wind Speed Observations Across the Conterminous United States
> 类型: 基准数据集论文（非模型论文，无复现需求）

## 论文元信息

| 项目 | 内容 |
|------|------|
| 作者 | Kyla Bazlen, Grant Buster*, Brandon Benton, Lauren North, Ansley Baring, David D. Turner, Emily Wells, Laura Vimmerstedt |
| 机构 | NSF ASCEND Engine / National Laboratory of the Rockies (NLR) / NOAA GSL / CIRA |
| 期刊 | arXiv 预印本 2026（arXiv:2609.12228，34 页），正式稿 2026-08 投稿期刊 |
| 通讯 | Grant.Buster@nlr.gov |
| 论文链接 | https://arxiv.org/abs/2609.12228 |
| 本地 PDF | `wind_bench_2609.12228.pdf` (11 MB) |
| 全文提取 | `paper_fulltext.txt`（p23-28 参考文献，p29-34 补充表 S1） |

## 一句话总结

基于 NOAA MADIS 观测网（METAR + Mesonet）构建的 **CONUS 2021-2025 逐小时近地面（1.5-10 m）风速/风向/阵风/温度/相对湿度质量控制基准数据集**，核心创新是**用 HRRR f02 预报替代空间一致性检查做质量控制**——既剔除传感器故障，又保留复杂地形下真实的高风速观测（MADIS L3 会误拒 48% 的高风速观测）。

## 核心数字

| 指标 | 数值 |
|------|------|
| 站点总数（2021-2025 CONUS） | 42,348 个 MADIS 站（单年最多 32,520） |
| 时间范围 | 2021-2025，逐小时 |
| 变量 | 风速、风向、阵风、温度、相对湿度（观测高度 1.5-10 m） |
| 风速物理上限 | 50 m/s（不适用于飓风/龙卷风研究） |
| 高风速保留率（>10 m/s, Colorado 2021） | WIND-Bench 96.7% vs MADIS L3 52.0% |
| Boulder Marshall Fire 风暴（2021-12-30 14MST） | MADIS L3 拒 33/66 站，WIND-Bench 仅拒 4/66 |
| HRRR f02 风速 RMSE（METAR 站） | 1.47-1.92 m/s（按气候区分区域） |
| HRRR f02 风速 MBE | 全 CONUS 系统性高估（METAR +0.39~+0.59，Mesonet 最高 +2.66 m/s） |

## 数据与代码可用性

| 资源 | 链接 | 状态 |
|------|------|------|
| 数据集（OEDI, CC-BY 4.0） | https://data.openei.org/submissions/8729 | 已验证可达 |
| 年度 NetCDF 直链（5 文件共 25.33 GB） | `https://data.openei.org/files/8729/wind_bench_conus_v1.0.0_{2021..2025}.nc` | 2021: 4.65 GB, 2022: 4.89 GB, 2023: 5.17 GB, 2024: 5.3 GB, 2025: 5.32 GB |
| 官方代码（下载/处理/QC 流水线） | https://github.com/NatLabRockies/madis | 网络受限未能 clone，待后续验证 |
| 原始数据归档 | https://madis-data.ncep.noaa.gov/madisPublic1/data/archive | MADIS 公开归档 |

## 数据格式

- 年度 NetCDF 文件，float32 精度
- 坐标系 WGS 84，时间 UTC
- 站元数据：网络、数据提供者、站型、站号、站名（视可得性）

## 与本项目的关联（ERCOT 风电/光伏分析）

1. **替代/补充 ERA5 作实测基准**：PS-017 用 ERA5 再分析核验 45 天季节预报精度，WIND-Bench 提供真正的地面观测基准（含阵风），且专门解决"高风速被误杀"问题——ERCOT 属 South 气候区（Mesonet 3,416 站 + METAR 383 站），风电大发期的高风速观测对预报核验至关重要。
2. **验证 Open-Meteo HRRR 风速预报**：论文给出 HRRR f02 全 CONUS 分区 RMSE/MBE，可直接对照我们 Open-Meteo HRRR（GL-004）在德州站点的误差量级；其"HRRR 系统性高估 10m 风速"结论对风电出力换算有直接参考价值。
3. **MADIS 成为可用新数据源**：论文证实 MADIS 公开归档可匿名下载且含 Mesonet 子网（RAWS 等），比 Meteostat 机场站密度高一个量级（CONUS 4 万+ 站 vs 85 站）。
4. **质量控制方法论可借鉴**：HRRR 参考预报 + 变点检测（Ruptures）+ MAD 稳健统计的组合，可迁移到我们自有观测数据（SURFRAD/探空/雷达）的 QC。

## 目录内容

| 文件 | 说明 |
|------|------|
| `wind_bench_2609.12228.pdf` | 论文原文（权威来源） |
| `paper_fulltext.txt` | pdfplumber 提取全文 |
| `paper_notes.md` | 精读笔记：数据集构成、QC 流水线、验证结论、关键公式解读 |
| `extract_text.py` | 文本提取脚本 |
| `README.md` | 本文件 |


---

# WIND-Bench 精读笔记

> 来源：arXiv:2609.12228 PDF 原文（本地 `wind_bench_2609.12228.pdf`，全文 `paper_fulltext.txt`）
> 所有结论标注论文原文位置（页码为 PDF 提取文本的分页）

## 1. 研究动机与定位

- **问题**：ML 天气模型兴起（比 NWP 快 10^4~10^5 倍），但缺少基于**观测**（而非再分析）的近地面风速基准数据集；现有 WeatherBench2 用 ERA5 当"真值"，而 ERA5 在复杂地形/沿海有系统性风速误差（原文 p2-3）。
- **痛点**：MADIS 自带的空间一致性 QC（Level 3）在稀疏网络+复杂地形下会**误拒真实高风速**（HRRR 在 Colorado-Wyoming 低报约 99% 的 >20 m/s 大风，原文 p2）；同时 MADIS QC 又会**保留孤立的虚假极端尖峰**（如无飓风却记录 73.9/108.7 m/s，原文 p15）。
- **定位**：面向野火天气决策（PSPS 断电决策）+ ML/NWP 模型评估的 CONUS 观测基准；明确不适用于飓风/龙卷风（风速上限 50 m/s，原文 p4, p21-22）。

## 2. 数据集构成（Data Records, p11）

| 维度 | 内容 |
|------|------|
| 原始数据 | NOAA MADIS 公开归档：METAR（含 ASOS/AWOS，机场站）+ Mesonet（"网络的网络"，含 RAWS、州/联邦/私人网） |
| 时间范围 | 2021-2025，逐小时（resample 到规整小时步长，缺失 ≤2 步做线性插值） |
| 变量 | 风速、风向、阵风、温度、相对湿度（RH 缺失时用温度+露点经 Tetens 公式推导） |
| 观测高度 | 1.5-10 m（按网络而异，无法归一化——传感器高度元数据缺失，p7） |
| 站点规模 | CONUS 共 42,348 站（单年最多 32,520）；West 区最多（Mesonet 8,310 站） |
| 组织方式 | 按 9 个 NCEI 美国气候区分区处理 QC（p4-5, Table 1） |
| 输出格式 | 年度 NetCDF, float32, WGS84, UTC；站网络/提供者/类型/ID/站名作为元数据 |
| 不含降水 | 降水推荐用 NOAA COOP（1895 年起 ~8,000 个量雨站，p6） |

**传感器标准差异（关键不确定性来源，p6-7）**：
- RAWS：风为 10 分钟平均（6.1 m 高），阵风=至少 720 个样本的小时最大值
- Oklahoma Mesonet：全部逐时数据为 5 分钟平均，风在 10 m，温/湿在 1.5 m
- ASOS：风=5 秒平均的 2 分钟平均（8-10 m）；阵风触发条件为平均 ≥4.6 m/s 且 5 秒平均超出 2.6 m/s

## 3. 参考预报数据（p7）

- **HRRR v4，预报时效 f02（2 小时）**，3 km 分辨率，经 Herbie 软件包下载
- 选 f02 的理由：接近"类再分析"质量，同时避开模式起振期（spin-up）；变量映射：2 m 温度、10 m 风速、10 m gust potential、2 m RH
- 已知偏差：HRRR 整体高估低风速、低估高风速；gust potential 本身偏低（边界层物理/下垫面，p10）

## 4. 质量控制流水线（核心贡献，p7-11, Table 2）

过滤器**按 3 个阶段串行**（1=原始数据、2=初筛后、3=终筛），逐年、逐气候区独立运行。全程**不用空间邻域一致性检查**——改用"HRRR 参考预报 + 时间序列统计"识别传感器故障。

| 过滤器 | 算法要点 | 风速阈值 | 备注 |
|--------|---------|---------|------|
| Station QC | 全年观测 <1 个月的站整站剔除 | — | 统计量不足 |
| Linear Gaps | 二阶导数阈值检测"连续 ≥4 步线性变化"（提供方填值/插值痕迹） | — | 阶段 1 |
| Constant Value | 全序列 min=max（卡死传感器）整站屏蔽 | — | 补漏 Linear Gaps |
| Value Range | 物理上限检查 | WS 0-50, T ±60, WD 0-360, WG 0-66, RH 0-100 | 依据 NOAA MADIS/NCEI 有效性标准 |
| Spikes | 孤立尖峰=超区域极端分位数 **且** 与相邻点差超阈值 | 超区域 99th p 且邻差 >20 m/s | 阶段 1、2 各跑一次（可抓 2 步尖峰） |
| Spike Groups | ≤3 个连续极值且前后有大跳变 | 差 >20 m/s | 阶段 1、2 |
| Percentile 持续性 | 站 10th p 距区域中位数 >6 MAD（风速）/>8 MAD（阵风）→ 剔站（传感器漂移/轴承退化）；95th p <1 m/s 的极低风站也剔除 | Med+6·MAD | 95th p 阈值：风速 1 / 阵风 2 m/s |
| Rolling Completeness | 两次：全年 ≥1 个月有效；24h 滚动窗内缺失 >50% 则屏蔽整窗 | 窗 8760h / 24h | 阶段 1、3 |
| **MAE filter** | 站年度 MAE(观测−HRRR) 超阈值剔站：WS 8 m/s（99.5th p）、WG 13 m/s（99.5th p）、T 8°C（98.5th p）、RH 45% | 8 | 阶段 2 |
| **Hourly Absolute Error** | 单点绝对误差超阈值屏蔽单点：WS 45 / WG 43 m/s（依 Collins et al. 2024，因风误差分布非高斯）、T 8.5°C、RH 56%（99th p） | 45 | 阶段 1 |
| **Change Point** | Ruptures 库、least-absolute-deviation cost 检测 obs−HRRR 误差时序突变；段中位误差超阈值且持续够长则屏蔽整段：WS/WG 8 m/s 持续 ≥168h；T 10°C ≥24h | 8 / 168h | 抓传感器更换/漂移 |

**设计逻辑**（原文 p7）：阶段化使得统计类过滤器（MAE）在极端离群点被移除后运行；尖峰过滤器跑两遍可抓"两点尖峰"。

## 5. 技术验证（p11-21）

### 5.1 对比 MADIS Level 3（最严格官方 QC）
- **Boulder 县 Marshall Fire 下坡风暴（2021-12-30 14:00 MST）**：MADIS L3 拒 33/66 站（含该区全部 4 个 METAR 站），处理后区域均速仅 5.94 m/s；WIND-Bench 只拒 4/66，均速 9.8 m/s、最大 33.8 m/s——即官方 QC 把真实大风抹掉了（p13-14, Fig.4）。
- **Colorado 2021 全年分箱统计（Table 3）**：10-30 m/s 区间 WIND-Bench 保留 96.7% vs MADIS L3 52.0%（20-25 m/s：1,195/1,371=87% vs 130/1,371=9.5%）；而 MADIS L3 却保留 51 条 >50 m/s 的虚假极值（WIND-Bench 全部剔除，0 条）。
- **假尖峰个例**：南德州站 2021-12-22 记录 73.9 m/s、佛州湾岸站记录 108.7-111.9 m/s，均无对应飓风——孤立 1-2 点尖峰被 Spike + Hourly Absolute Error 过滤器有效移除（p15, Fig.5）。

### 5.2 与 HRRR f02 的拟合优度（2021-2025, ≥4,300 有效观测的站）
- **RMSE（Table 4）**：METAR 风速 1.47-1.92 m/s；Mesonet 2.17-3.10 m/s（东北最高）。温度 METAR 1.33-1.81°C；风向（最短角距）43-77°；RH 8.76-14.14%。
- **MBE（Table 5）**：HRRR 风速全 CONUS 系统性高估；东北区 Mesonet +2.66 m/s vs METAR +0.39 m/s。
- **归因**：① 站点 placement bias——METAR 在机场（平坦、低粗糙度）低估复杂地形/林冠区误差；② Mesonet 风杯高度部分低于 10 m（HRRR 是 10 m 风速，近地面风速更小）→ 平均高估被放大（p17-18）。
- **事件案例**：2022-12 北极寒潮冷锋过境（WIND-Bench 观测 Voronoi 图 vs HRRR 逐 12h 对比）证明观测密度+QC 足以分辨天气尺度结构；HRRR 低估中西部锋面大风（p19-21, Fig.8-9）。

### 5.3 极端值个案核查
2021-06-29 西北区域 56°C（Union Pacific UR058 站）恰逢破纪录热浪，且与周边站（48.3/47.8°C）时空吻合——**保留而非删除**（"极值≠坏数据"，p13）。

## 6. 关键公式解读

论文正文以文字+表格叙述，以下按原文语义整理为公式形式并逐项解读。

### 6.1 Tetens 饱和水汽压公式（RH 推导, p6）
```
es(T) = 610.78 · exp(17.27·T / (T + 237.3))    [Pa]
RH = 100 · es(Td) / es(T)
```
- **作用**：部分网络不直接报 RH，用气温 T 和露点 Td 反推。
- **逐项**：es 为饱和水汽压；17.27 与 237.3°C 为经验常数；Td 代入得实际水汽压。
- **意义**：Tetens 是 Magnus 型近似，在常温段精度 <1%，气象业务标准做法；保证跨网络 RH 可比。

### 6.2 稳健统计：中位数绝对偏差 MAD（持续性过滤器, p9）
```
MAD = median(|xi − median(x)|)
站点判废条件: Q10(站) − Q10(区域中位) > 6 × MAD(区域 Q10 分布)
```
- **作用**：识别风杯轴承磨损/标定漂移导致的"长期异常偏高"站。
- **逐项**：Q10=该站年 10th 百分位风速；MAD 在此是对区域所有站 Q10 分布计算。
- **意义**：MAD 对离群站不敏感（中位数为基础），6 倍 MAD ≈ 4 个稳健标准差——只抓真正的极端异常站，不误伤地形性大风站。阵风用 8×MAD（阈值更松，因阵风分布更散）。

### 6.3 误差指标（验证部分, p16-18）
```
MBE = mean(F_i − O_i)          # HRRR 减观测，正=模式高估
RMSE = sqrt(mean((F_i − O_i)²))
风向误差 = min(|F−O|, 360−|F−O|) ∈ [0°,180°]   # 仅 WS>0 时统计
```
- **意义**：风向是圆周量，直接做差会出错（350° 与 10° 实际只差 20°），必须取最短角距；MBE 符号直接指示"HRRR 高估风速"的系统性偏差。

### 6.4 变点检测（Ruptures, least-absolute-deviation cost, p10-11）
```
代价: c(seg) = Σ|y_i − median(seg)|    # L1 而非 L2
分割: 对误差时序 e(t) = O(t) − F(t) 求 argmin Σc(seg_k) + pen(K)
屏蔽规则: 段内 median(e) > 8 m/s 且段长 ≥168h（风） / >10°C 且 ≥24h（温）
```
- **作用**：HRRR 对单格点的偏差在正常时段内相对恒定；传感器更换/突然漂移会使 e(t) 出现**阶跃**。L1 代价对残余离群点稳健，不会把尖峰误判为变点。
- **意义**：这是"用参考预报定位传感器状态突变"的关键算法——与空间 QC 思路正交，恰好保留孤立大风事件（大风只持续几小时，远短于 168h 判废窗）。

## 7. 数据使用注意（Usage Notes, p21-22）

1. 上限 50 m/s → 不适合飓风/龙卷风研究；MADIS 风观测本身未在此类事件中验证。
2. QC 后仍可能有假阳/假阴，必要时应做后处理。
3. 站点位置、传感器标定、硬件故障仍影响质量；各网络协议不一致且文档不全（补充表 S1）。
4. 存在选择偏差：极端风暴期间传感器可靠性下降（Completeness 过滤器可能引入）。

## 8. 与本项目（meteo/ERCOT）的落点

| 论文要素 | 本项目应用 |
|----------|-----------|
| OEDI 直链 25.33 GB NetCDF | 可匿名下载；ERCOT 裁剪前建议先按 South/Southwest 气候区站表子集化（或用 xarray 服务端/流式读单个年份） |
| MADIS 公开归档 | 新增候选数据源：CONUS 密度远超 Meteostat 机场站（PS-017 核验可加"真观测"对照） |
| HRRR f02 类再分析用法 | 与 Open-Meteo HRRR（GL-004）同源模式——其 CONUS 分区 RMSE（South 区 METAR 1.53 m/s）可作为我们德州风速预报误差的先验量级 |
| HRRR 系统性高估 10 m 风速 | 风电出力换算时需注意：Open-Meteo HRRR 10m/80m 风速可能偏高，宜用 WIND-Bench 做偏差订正基线 |
| QC 方法论（参考预报+变点+MAD） | 可迁移到 SURFRAD 辐射、探空时序的自动质控 |
| 南德州 73.9 m/s 假尖峰案例 | 提醒：MADIS 原始数据在 ERCOT 区域同样需要尖峰过滤，直接下载原始档需复用论文 QC 或官方代码 |

## 9. 来源追溯表

| 内容 | 来源 | 确定性 |
|------|------|--------|
| 数据集构成/站点数/时间范围 | 论文 p4-6, Table 1 | 高（原文） |
| QC 算法与全部阈值 | 论文 p7-11, Table 2 | 高（原文） |
| MADIS L3 误拒高风速（96.7% vs 52%） | 论文 p14, Table 3 | 高（原文） |
| HRRR f02 RMSE/MBE 分区数值 | 论文 p16-18, Tables 4-5 | 高（原文） |
| OEDI 5 文件直链与大小 | OEDI 页面实测（2026-09-27） | 高（一手验证） |
| GitHub 官方代码可达性 | 未验证（网络受限） | 中（论文声明存在） |
| Tetens/MAD/变点公式形式 | 按原文文字描述整理为标准数学形式 | 中（论文未给编号公式） |
