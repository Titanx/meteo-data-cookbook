# SDA 从稀疏卫星观测重建 SSHA/SST 时序（ESS 2026）调研（2026-12-23）

> 触发：公众号"海科快跑" 2026-11-15《【ESS】SDA：从稀疏卫星观测重建海面高度与温度时空场》
> 性质：**物理海洋 / 生成式数据同化论文解读**，非气象数据源、非电力市场；价值在**开源复现状态与生成式重建的方法警戒**
> 链路：公众号 → Crossref/DOI（论文）→ Zenodo 代码归档 README（`10.5281/zenodo.22906938`）→ GitHub 整理版仓库（逐树核验）
> 结论先行：**海洋域、4 km/12 h、日—周尺度，与 ERCOT 风光-电价主线无数据交集，不进数据源矩阵**；一手材料挖出公众号未披露的训练覆盖缺口与口径冲突，按纪律**不抽 kb**，留方法候选。

## 1. 论文与一手核实

| 项 | 核实结果 | 来源 |
|---|---|---|
| 题目 | Spatiotemporal Mapping of Sea Surface Height and Temperature Fields From Satellite Observations Using Score‐Based Data Assimilation | Crossref `10.1029/2026EA005326` |
| 期刊/卷/文章号 | Earth and Space Science, 13, `e2026EA005326`；**在线 2026-11-11**（公众号 11-15 发布，属发表后解读） | Crossref published-online |
| 作者 | Tatsu Monkman, Dhruv Balwada, Spencer Jones, Scott Martin, K. Shafer Smith（NYU / Columbia / Texas A&M / UW） | Crossref + 公众号 |
| 论文许可 | CC BY-NC 4.0（Crossref license 字段） | Crossref |
| 摘要核对 | 与公众号一致：llc4320 作先验训练无条件扩散模型 + SDA 后验采样引导、滑动窗口扩展时间感受野、SWOT/ACSPO 真实观测仅作 proof of concept | Crossref abstract 全文 |
| 代码归档 | Zenodo `10.5281/zenodo.22906938`（**2026-09-23**，投稿期快照），**CC BY 4.0**，3 文件：`swot_sda_paper_code.zip` **3,979,932,794 B**（3.98 GB，md5 `cdda7e418ea5a3e1ae6b2dd8a6d66cdf` 与归档内 `.md5` 一致）、`README.md`、`*.zip.md5` | Zenodo API 已核；zip 未下载 |
| 整理版仓库 | `github.com/tatsumonkman47/swot_sst_sda`（API 200、main、47 KB、21 文件、最后 push 2026-11-05，**无 LICENSE**；README 声称权重在 `SDA_scripts/diff_models/`，但 git 树中**无该目录、无 `.mdlus` 权重**） | GitHub API 树逐项核 |

**证据等级**：DOI、出版日期、许可、代码归档清单与 README 为一手；正文级数字（35.7/12.6 km、0.89、1.7/2.2/3.2 倍等）来自公众号转述，Crossref 摘要不含这些数值，本轮未取 AGU 全文 PDF 逐字复核。

## 2. 方法与结果（公众号转述，参数以 Zenodo README 校订）

- **方法链**：EDM 参数化扩散模型（网络预测去噪场，概率流 ODE 采样）→ DPS 后验引导（Tweedie 估计干净场，经观测算子 `A` 与观测比较，自动微分得引导梯度；`Σy + γσ(τ)²/μ(τ)²I` 加权）→ **滑动窗口**：网络一次只生成 5 步（12 h 间隔 = 48 h），每扩散步对重叠 5 步子段推分数、取中心步拼接，把序列扩到 SSHA 8 步（4 天）/ SST 15 步（7.5 天）。核心卖点是**同一扩散先验在推理时换观测算子与噪声协方差，无需重训**。
- **训练/测试**：MITgcm llc4320（1/48°、90 层、ECMWF 强迫 + 16 分潮、2011-09~2012-11），北太平洋 512×512 km 模块投影到 4 km 128×128；SSHA 300 km 滤波去背景、SST 去逐日海盆均值；北大西洋 10 个模块 × 4 起始季节做域外测试。
- **评估结果**：集合平均后 SSHA/SST 有效分辨率中位 35.7/12.6 km、RMSE 分数均 0.89；集合平均在 RMSE 与有效分辨率两项上平均优于 OA 约 1.7 倍（SSHA）与 2.2/3.2 倍（SST）；SSHA 集合接近校准（离群率 8.1% vs 期望 6.5%），SST 略欠离散（12.5%），spread-skill 比 0.84/0.72 均轻度过度自信。
- **一手参数（Zenodo README，公众号未给）**：`γ = 0.01`、256 扩散步、2 次 Langevin 校正（`τ = 0.1`）；`std_ssh = 0.04537 m`、`mean_ssh = 0`、`std_sst = 5.5 °C`（SST 按季节气候态归一化）；合成扫描噪声 SSHA `0.025` 归一化 ≈ **0.11 cm**、SST `0.01` 归一化 ≈ **0.055 °C**；tile/season 扫描集合规模 **28**，其余 **30**。RMSE/WPSD 在**全部格点（含观测点与未观测点）**上算，SST 每时步先去空间均值。
- **权重分实验对应**（README 明确，避免混用）：`013_SST_5tstep_12hrly` 步 117522 用于 tile/season 扫描、步 199995 用于噪声/覆盖测试与真实 ACSPO；`014_SSH_5tstep_12hrly` 步 58293 用于 tile/season 扫描、步 154495 用于覆盖测试与真实 SWOT。**公众号把这些统称为"一个模型"**，实际不同实验用不同 checkpoint。

## 3. 一手证据与公众号口径对照（本轮主要增量）

| 点 | 公众号 / 常规理解 | Zenodo 一手 README | 影响 |
|---|---|---|---|
| **训练集覆盖** | "北太平洋 20°N–57°N 414 个模块"，每变量约 62,000 样本 | 定义为 **415** 个 patch；但训练时最北补丁存储解压不全而缺失：**SST 仅见 324/415（22.6–44.8°N）、SSHA 仅见 282/415（22.6–41.6°N）**；加载失败时 `llc4320_dataset.__getitem__` **静默替换为 patch 100（29.3°N, 166.6°W）**，分别占训练抽样约 **22%** 与 **32%** | 重大：训练实际纬向覆盖远窄于论文设置描述，且三分之一抽样集中于单一 patch；"跨海域/跨季节迁移"结论需按此折价，不能用公众号数字写进正式条目 |
| **真实观测噪声假设** | SWOT "平静海况 Hs<3 m + **±1.5 cm** 均匀无相关高斯"、ACSPO "**±2 °C**" | Experimental settings 表写"assumed σ_obs for real observations": SSHA **0.01 m**、SST **0.2 °C（0.036 归一化）** | 两处相差 1.5×/10×；可能对应论文正文不同部分或不同实验，未取全文前**不能判定哪处为准**，禁止引用具体值 |
| **集合规模** | 30 成员（"单块 V100 显存所限"） | tile/season 扫描 28、其余 30 | 集合平均的有效分辨率与 RMSE 分数绑集合规模，跨实验比较须注明 |
| **复现可行性与许可** | "代码已开源（Zenodo + GitHub）" | GitHub 47 KB 仅代码、**无 LICENSE、无权重**；4 个 `.mdlus` 权重、训练代码、OA 基线、合成扫描派生数据与已渲染 notebook 输出**全在 Zenodo 3.98 GB zip（CC BY 4.0）**；llc4320 训练/测试场（数十至数百 GB）**明确不归档**，重跑需自备 | "代码开源"≠"权重开源"≠"可复现"；与 WenHai-E2E 的 ONNX 缺席同型，只是本例权重可在 Zenodo 归档中找到 |

## 4. 方法层候选（不抽条，无项目内配对）

1. **静默替补污染训练分布（最有价值）**：数据加载器对缺失 patch 不报错而以固定 patch 100 兜底，导致实际训练覆盖 22%–32% 抽样塌缩到单一区域，作者直到归档 README 的 "Known issue" 才披露。项目里凡"读不到就跳过/填默认/填气候态"的取数与清洗逻辑，都应有**替补计数与分布审计**，否则样本量与覆盖统计会掩盖分布漂移。与 `MTD-20261127-001`（共同输入链）、`PIT-20261127-001`（字段级 diff）同族但对象不同，暂留 raw。
2. **谱/统计一致 ≠ 场位置正确**：论文自曝重建梯度场谱与真值一致，但约 1/10 SSHA 个例梯度幅值 WPSD 全波数未过 0.5，**锋面精确位置无保证**，作者据此限定适用于梯度统计量（谱、锋面强度、应变率分布）而非锋面定位。与 `ASTEN`（`reference dataset ≠ truth`、稀疏重建回归长期平均）、U-HAT（低误差≠目标信号）、Vernier（站点 RMSE 测不出高分辨率结构）同族的空间结构维度新实例。
3. **生成式重建的"平滑换精度"与幅度偏差**：集合平均把有效分辨率从单成员 54→34.5 km（SSHA）、13→11 km（SST），代价是无直接约束区小尺度相位精度；噪声升高时高波数功率密度上漂、Rank 直方图显示 **SDA 高估 SSHA 幅度**。即"谱接近真值"不保证幅度校准，也不保证逐点可用，呼应 `MTD-20261127-002`（验证的量≠使用时的量）。
4. **基线公平性声明**：OA 基线由作者自建并用训练数据调优，论文明确写"初步实现、仍有改进空间"；比 SDA 落后 1.7–3.2 倍应绑定该基线口径，不宜外推为"优于一切业务插值"。真实观测对比 MIOST 1/8°、GPB 0.05° 也只作"小尺度保留更多功率"的定性概念验证，非业务精度验证。
5. **生成式先验的跨观测系统复用**：与项目端到端回归路线（改观测系统须重训）对照——SDA 把"学动力先验"与"拟合本次观测"解耦，推理时换 `A` 与 `Σy` 即可；这是方法设计参照，非当前电力气象链路可接入组件。

## 5. 判定与边界

- **不进矩阵**：海洋表面 4 km/12 h、4–7.5 天片段、SSHA/SST 两个变量，无近地面风/辐照/负荷/电价字段；llc4320 是模式先验而非真值，SWOT/ACSPO 观测量与项目主线无交集。
- **不抽 kb**：以上五条均为方法候选；静默替补与"统计一致≠位置正确"值得在项目内找到配对案例后优先回顾。
- **未下载**：Zenodo 3.98 GB zip 未下载（本机带宽此前多次实测不稳定）；未取 AGU 全文 PDF，正文级数字与真实观测噪声假设冲突待原文核对。
- **可复用入口**：若将来需要 SSHA/SST 重建方法参考，Zenodo CC BY 4.0 归档含 4 个 `.mdlus` 权重与渲染 notebook，须配合 NVIDIA Modulus 0.7.0a0 与自备 llc4320 数据；GitHub 仓库仅作代码阅读。

## 引用素材

- 公众号：海科快跑 2026-11-15《【ESS】SDA：从稀疏卫星观测重建海面高度与温度时空场》（mp.weixin.qq.com/s/Dstp_rMMj7O-h9zW2iPHcQ）
- 论文：Monkman, T., Balwada, D., Jones, S., Martin, S., & Smith, K. S. (2026). Earth and Space Science, 13, e2026EA005326. DOI `10.1029/2026EA005326`（Crossref 2026-12-23 核）
- 代码归档：https://zenodo.org/records/22906938 （DOI `10.5281/zenodo.22906938`，CC BY 4.0，README + 文件清单 + md5 已核）
- 整理版仓库：https://github.com/tatsumonkman47/swot_sst_sda （README / pyproject.toml / CLAUDE.md / git tree 已核）
- 交叉参照：`raw/surveys/asten_ocean_subsurface_temp_recon_survey.md`、`raw/surveys/wenhai_e2e_ocean_forecast_survey.md`、`raw/surveys/north_pacific_cmw_oxygen_ncomms2026_survey.md`、`kb/methods/MTD-20261127-001.md`、`kb/methods/MTD-20261127-002.md`、`kb/pitfalls/PIT-20261127-001.md`、`kb/examples/datasource_matrix.md` §1c
