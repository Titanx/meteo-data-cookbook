# SDWPF 风电场 SCADA 数据集调研（2026-12-20）

> 触发：公众号"建模先锋/小蜗爱建模" 2026-11-05《风电功率数据集分享 | SDWPF，134 台风机真实 SCADA 公开数据集》；用户问"这个数据可以获得以供主线研究吗"
> 性质：一手已核（figshare 页面经 WebFetch、Scientific Data 论文页、GitHub 生态）；figshare API 对本机 403、下载页 202 防护，文件许可未核到
> 链路：公众号 → arXiv:2208.04360（KDD Cup 2022）→ **Scientific Data 11:649 (2024)**，DOI `10.1038/s41597-024-03427-5` → figshare DOI `10.6084/m9.figshare.24798654` → 代码 github.com/PaddlePaddle/PaddleSpatial/apps/wpf_baseline_gru
> 结论先行：**可以获得（公开、生态活跃），但不是 ERCOT 数据——判定为方法层试验田候选，不进主数据链**；公众号只讲了 245 天比赛版，漏了更有价值的 `sdwpf_full`（两年 ERA5 配对版）

## 1. 数据是什么（论文页已核）

| 项 | 内容 |
|---|---|
| 来源 | 龙源电力集团真实风电场 SCADA，10 分钟采样（1 Hz 区间平均） |
| 规模 | **134 台风机**（同类公开最大仅 32 台），2020-01 — 2021-12 两年，>1140 万条记录 |
| 机型 | 华锐 SL1500/82，双馈，转子 82 m、轮毂 70 m，全场同型号同轮毂高 |
| 场址 | **经纬度未公开**——只有场内相对位置 + 高程（ASTER GDEM v3）；KDD Cup 版连时间戳都隐去过，full 版才恢复 |
| 两个版本 | `sdwpf_kddcup`：245 天比赛版（13 字段 SCADA + 相对位置 CSV + 决赛 infile/outfile 测试集）；**`sdwpf_full`：两年完整版，含 ERA5 配对天气（相对湿度/风速/风向等）+ 位置 + 海拔 + 完整时间戳，CSV 与 Parquet 双格式** |
| SCADA 字段 | Patv 有功功率（目标）、Wspd 机舱风速、Wdir **相对风向（风向−机舱朝向，不是地理方向）**、Etmp/Itmp 内外温度、Ndir 机舱方向、Pab1–3 桨距角、Prtv（原表称无功） |
| 论文 | Scientific Data 11:649 (2024)，CC BY 4.0（**论文**；数据文件许可论文页未写明，figshare API 本机 403 未核——下载前需确认） |
| 代码 | PaddlePaddle 官方 GRU baseline；GitHub 生态活跃（2026 年仍有 wake-aware GNN、yaw-offset SCADA 分析等新论文，多无 license） |

## 2. 已知的坑（公众号精读部分 + 论文，转述未逐条核原文）

- 标签掩码：负功率按零；"Patv≤0 且 Wspd>2.5"与"任一桨距角>89°"算未知出力，不进评分；角度越界剔除。
- **Etmp 没被清洗规则覆盖**：95 分位 ~324 ℃、99 分位 ~394 ℃、最小 ~−273 ℃——明显非物理，用温度特征前必须自行质检。
- Wdir 是相对角，画成地理风玫瑰会错义；Prtv 单位标 kW 工程上应为 kvar。
- 245 天有效标签中位数 301.73 kW / 均值 456.03 kW / P95 1394.55 kW——右偏，RMSE 会被高功率尾部支配。
- figshare 单文件含 SDWPF 全量打包；本机 figshare API 403 / 下载 202 防护（代理策略），实际下载需浏览器或换网络验证。

## 3. 对本项目的判定：方法层试验田，不进主数据链

- **不是 ERCOT 数据**：单中国场站、2020–2022、无经纬度，主链路（气象→ERCOT 出力→电价）供不了数；不进 datasource_matrix 主表。
- **但恰好补了项目一直缺的"场内实测"层**：此前 GonshoreWT2024 只有点位无 SCADA、全球风能潜力是理论 CF、ESDF 是负荷侧——"气象格点→风机实际功率"的中间机理一直是黑箱。`sdwpf_full` 是现成的 **ERA5 配对风机级实测**（ERA5 湿度/风速/风向 × 134 台机舱实测 × 两年 × 10 min），可做：
  1. **ERA5 风速在轮毂高度的代表性量化**——机舱实测 vs ERA5 插值的偏差结构（比湿法外推/稳定性修正的经验校准更直接）；
  2. **功率曲线条件离散度**——同风速宽分布的控制状态（桨距/偏航/尾流）归因，支撑"单条功率曲线不够用"的论证；
  3. **爬坡/极端事件的场内尺度结构**——为 ERCOT 爬坡事件定义提供机理参照；
  4. 方法在 SDWPF 上验证后迁移 ERCOT（ERA5/HRRR + EIA-930 场站近似）。
- 使用纪律：ERA5 列与项目 ERA5 链**共同输入**，任何"ERA5 vs SCADA"结论不能反证 ERA5 独立性（`MTD-20261127-001`）；机型/地形与中国西北单场站绑定，迁移 ERCOT 时机型（双馈 82 m）与大气条件差异要显式声明；full 版的 ERA5 天气列具体字段名论文 Table 2 未核到，用前回论文原表。

## 4. 下载实测（2026-12-20）

- **figshare 文件清单与官方 md5 全部拿到**（WebFetch 穿透 API，本机 urllib 对 api.figshare.com 403）：full 版 **parquet 292,653,253 B（md5 16e40b93890d43a18946bafbd6aa3577）**、full CSV 1.7 GB（md5 076563020dca846a052571f37b3868d9）、kddcup 245 天 CSV 334 MB、final_phase_test.zip 916 MB、turb_location_elevation.csv 5.6 KB；**license 字段为 null——figshare 未指定数据许可**（论文 CC BY 4.0 只覆盖文章），下载使用前需向作者确认。
- 全量下载受阻（双重）：① ndownloader 返回 **AWS WAF JS 挑战**（202 + goku_props，脚本无法解）；② 本机当日大文件带宽 ~22 KB/s（292 MB 需 4 h）。S3 直链旧模式 `pfigshare-u-files/<id>/<name>` 已 403 失效。**获取路径：浏览器打开 `https://figshare.com/ndownloader/files/46005810`（parquet，WAF 会自动放行真实浏览器）**。
- **官方初始子集已下载验证**（github.com/tandaman03/KDD_Cup_SDWPF，git clone 秒级）：`sdwpf134_initial_kddcup.csv` 6.1 MB = 134 台 × 7 天 × **15 min**（90,048 行，13 列与论文一致：TurbID/Day/Tmstamp/Wspd/Wdir/Etmp/Itmp/Ndir/Pab1-3/Prtv/Patv）；`sdwpf_baidukddcup2022_turb_location.CSV` = x/y 米制相对坐标 134 行。**字段级结论：比赛版时间粒度是 15 min，不是论文 SCADA 原始的 10 min**（原始数据被聚合成 15 min 格点，kddcup 版与 full 版粒度差异用前需核）。
- 样例自洽：TurbID=1 前 3 行 Wspd 2.81/2.48/1.16 m/s、Patv 111/75/9.5 kW（低风速段，量级合理）；Pab≈0（正常运行桨距），Prtv 为负（双馈无功特征）。

## 5. 不确定 / 待补

- ~~数据文件许可未核~~ **已核：figshare license=null（未指定）**，仅论文 CC BY 4.0；复用前向作者确认或按 Scientific Data 惯例引用。
- ERA5 天气列的字段名与插值方式（论文 Table 2）未核。
- 全量 parquet 未落地（WAF+带宽，见 §4）；字段级验证基于官方 7 天初始子集完成；未抽 kb——"ERA5↔SCADA 偏差结构"若做成项目内实测再升级为方法条目。敏感扫描待跑，raw 层不入库。
