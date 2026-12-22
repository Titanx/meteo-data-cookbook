# TAC/MTAC：Areté × NOAA AOML 纯卫星大气表征体系调研（2026-12-07）

> 触发：公众号"科学数据之美/Echo" 2026-12-06《摆脱数值预报依赖：用AI多源卫星数据融合构建全球实时大气数字孪生》
> 性质：**公司 + 国家实验室的 AI 融合大气表征产品**（Areté Associates + NOAA AOML 飓风研究部 + UAH/Alabama）；数据不公开（S3 需联系厂商）；本次调研的核心增量是**公众号宣传口径与论文摘要的多处冲突**
> 链路：公众号 → AIES 论文（DOI `10.1175/AIES-D-25-0092.1`，经 Truvace 两页 + AMS browse 页三处一致核对摘要；AMS 站对本机 403，未直读原文）→ SBIR 合同记录（sbir.gov 211655）→ AMS 2027 会议摘要（TAC-Thermo 同化进 WRF）
> 结论先行：**产品不公开、不进矩阵**；论文真实存在（AIES V5I4，2026-11-02 在线），但"摆脱数值预报依赖""温度误差显著低于对手"两个标题级说法与论文摘要相抵触——露点全面更优成立，温度只是"相当"

## 1. 论文与机构背景（已核实）

- **论文**：Harkema S., N. Elmer, J. Mecikalski, M. Smith (2026). Satellite and Atmospheric Data Fusion for Improved Characterization of Thermodynamic Profiles. **Artificial Intelligence for the Earth Systems, 5(4)**，DOI `10.1175/AIES-D-25-0092.1`，2026-11-02 在线（AMS browse 页确认；本机直读 403）。
- **机构与合同**：Areté Associates（PI Nicholas Elmer）+ NOAA AOML 飓风研究部 + University of Alabama；ONR STTR Phase II 合同 N68335-24-C-0069（$999,972，题 MABL-AI——海洋边界层 0–5 km、50 m 垂直分辨率，2024 年签约）。项目背景属实。
- **后续**：AMS 107 届年会（2027）已排报告"TAC-Thermo 同化进 WRF"，含 data-denied 场景实验设计。
- **数据可得性**：AWS S3 桶，**需联系 Areté 获取权限，API 开发中**——不公开。不进数据源矩阵。

## 2. 产品体系（公众号口径，论文只覆盖 TAC-Thermo）

| 模块 | 分辨率 | 输入 | 状态 |
|---|---|---|---|
| TAC-Thermo | 0.25° 全球，边界层 5 hPa 垂直 | 高光谱红外 + 被动微波 + 掩星（+ NWP，见 §3） | 论文已发表 |
| TAC-Winds | 0.25° 全高度层风场 | TAC-Thermo + 地表覆盖 + 地形 | 计划 2027 |
| MTAC-Thermo | ~2 km 三维 | TAC 廓线 + 多光谱影像降尺度 | 初步评估（CPU 数分钟/5°×5°，无需分区训练） |
| MTAC-Winds / Clouds | ~2 km | + AMVs / 云顶信息 | 雏形；云剖面与冷锋个例定性吻合 |

## 3. 公众号 vs 论文摘要：五处口径冲突（本次核心）

| # | 公众号说法 | 论文摘要口径 | 判定 |
|---|---|---|---|
| 1 | 标题"**摆脱数值预报依赖**""不需要 NWP 提供背景场，只用三类卫星观测" | 摘要明写 "uses available satellite retrievals **and numerical weather prediction model output**"——**用了 NWP 输出** | ⚠️ 直接矛盾。"纯卫星驱动"是宣传口径；论文只主张"比任何单一输入声明的反演更准" |
| 2 | 温度误差"TAC ~1.5°C 显著低于 NUCAPS ~2°C、GFS ~3°C（从验证图上读）" | 温度最大 std **1.97°C**，与 NUCAPS 最佳 **1.76°C**、GFS **2.28°C** "comparable rather than uniformly better"——**温度上并不更优** | ⚠️ 只有**露点**是所有 sigma 层低于两个对手；温度优势是公众号从图上读出来的 |
| 3 | "逐小时实时输出，延迟低于 15 分钟" | 格点产品 "0.25° gridded maps **every 3 hours**"；24 小时格点检验 | ⚠️ 频率口径不一致（逐小时可能指声明的实时性，格点产品是 3 小时） |
| 4 | 训练样本"约 67,000 组" | **68,887** 组全球探空 + 卫星匹配样本（两年） | 小出入 |
| 5 | "2021–2022 年 10,333 次探空仪**独立**基准测试" | 训练集就是同期探空+卫星匹配样本；**训练/验证的切分方式（留站？留时段？随机？）摘要与二手转述均未说明** | ⚠️ "独立"存疑：与训练数据同源同期，是否留出站点/时段未知 |

**一致的诚实样本**：论文自己承认最薄逆温/近饱和层分辨不出（输入卫星垂直分辨率限制）；MAGPIE 外场个例中 TAC/MTAC 在 700 hPa **低估撒哈拉干空气层干异常**（ERA5 与飞机观测都更干）——这个自曝值得肯定。

**MTAC 口径提醒**：公众号引团队说法"与 HRRR 相当"（温度 RMSE 2.4 vs 1.4 K、露点 6.8 vs 6.1 K）。按 `MTD-20261127-002` 四要素看：温度差 0.9 K（相对差 64%）称"相当"是定性放宽；且 HRRR 是北美区域分析、MTAC 是全球产品，样本是否同期同站未说明。

## 4. 对本项目的方法层候选（本次不抽条，记录）

1. **"摆脱 NWP"叙事 vs 摘要原文**：读外部产品宣传的第一动作是回论文摘要核对输入链——这正是 `MTD-20261127-001`（共同输入链）的输入侧用法：TAC-Thermo 用了 NWP 输出，那么拿它对比 ERA5/GFS 就不是"无模式 vs 模式"，共同输入链要重查。
2. **"验证独立"需要切分方式**：训练与验证同源同期时，"独立基准"必须说明留出方式（站点/时段/随机）——与 `MTD-20261127-001` 扩展节（验证覆盖≠本地精度）互补：那条管验证在哪里，这条管验证样本是否从训练集独立出来。
3. **温度 vs 露点的选择性叙述**：同一张验证图，露点全胜、温度打平，宣传只讲"误差都低于对手"——`MTD-20261127-002` 的又一外部案例（结论必须绑定指标）。
4. 对项目主线的可用性：0.25° 逐 3 小时温湿廓线若真如论文所述，理论上可当 D-1 链路的边界层热力背景，但**数据不公开**（需联系厂商），且产品未做过本项目域的检验——留观察，不动矩阵。

## 5. 不确定 / 待补

- AMS 站对本机 403，论文正文未直读：切分方式、NUCAPS/GFS 对照的时效口径（分析场 vs 预报场）、sigma 层与 5 hPa 边界层分辨率的关系，均未核实。
- 公众号"延迟 <15 分钟""S3 交付""10 GB→350 MB 压缩比"均无论文佐证（可能来自 NOAA AI Workshop 报告 Elmer et al. 2026-08，未获取）。
- Truvace 是第三方"证据摘要"平台，其数字（1.97/1.76/2.28、98%/85.3%、68,887）未经论文原文直接核对，但与 AMS browse 页摘要方向一致。

## 引用素材

- 公众号：Echo 2026-12-06《摆脱数值预报依赖…》（mp.weixin.qq.com/s/CFEGaEbr5Ed_bPPs5ZNBEw）
- 论文：DOI `10.1175/AIES-D-25-0092.1`（AMS journals V5I4，2026-11-02 在线；AMS 站本机 403，摘要经 AMS browse + Truvace 两页三处一致）
- 证据摘要：truvace.com/record/TRV-2026-2539（2026-11-12，含"What this doesn't fix"边界）
- 合同：sbir.gov/awards/211655（MABL-AI，STTR Phase II，N68335-24-C-0069）
- 后续：ams.confex.com/ams/107ANNUAL Paper 488614（TAC-Thermo 同化 WRF）
- 交叉参照：`kb/methods/MTD-20261127-001.md`、`kb/methods/MTD-20261127-002.md`、`raw/surveys/method_knowledge_digest.md` §3.1
