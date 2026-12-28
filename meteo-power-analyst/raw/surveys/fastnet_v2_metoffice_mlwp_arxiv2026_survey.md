# FastNet v2.0 全球确定性 MLWP 技术概览调研（Met Office + Alan Turing，2026-12-28）

> 触发：公众号"EarthAi" 2026-12-27 23:19《FastNet 机器学习天气预测模型 2.0 版（全球确定性）的技术概览与架构》
> 性质：**全球中期确定性 MLWP 模型技术报告**（Met Office + Alan Turing Institute），非新数据源；与项目 T06（EC46 次季节）无直接替代关系
> 链路：公众号 → arXiv:2612.26768v1 摘要页 + **HTML 全文（已读，约 19.5 万字符）** → GitHub 候选仓探测（无官方仓）
> 结论先行：**不进数据源矩阵、不抽 kb**；一手核出公众号未写清的关键条件——**"平均 RMSE 低约 13%"是在 FastNet 对 ERA5、Met Office UM 对自身分析的非对称验证基准下得到**；另确认 2560 GPU 时三阶段课程、85 入/87 出变量等细节。

## 1. 论文与核实

| 项 | 核实结果 | 来源 |
|---|---|---|
| 标题 | Technical overview and architecture of the FastNet Machine Learning weather prediction model, version 2.0 (global deterministic) | arXiv 摘要页 |
| 作者/机构 | Evangeline Corcoran, Simon Boardman, Matthew Burnand 等共 28 人；英国气象局（Met Office）+ 艾伦图灵研究所 | arXiv 摘要页 |
| 编号/日期 | arXiv:`2612.26768v1` [physics.ao-ph]，**Submitted on 16 Dec 2026**，30 页、14 图；**CC BY 4.0** | arXiv 摘要页 + HTML footer |
| 开放资源 | HTML 全文**未见 Data/Code availability 声明**，无 GitHub/Zenodo 链接；GitHub 搜索与候选仓（MetOffice/fastnet 等）均 404。论文只说明模型建于 ECMWF **Anemoi** 框架（开源 Apache-2.0，见 `anemoi_observation_dynamic_graphs_survey.md`）；**FastNet v2 代码与权重未公开** | arXiv HTML + GitHub API 探测 |
| 公众号核对 | 标题、作者数、三阶段迭代数、2560 GPU 时、85/87 变量、13.3%、TC ~200 km、Babet 250 km 均能对上正文；**漏写 13% 的验证基准条件与 2m 温度技巧下降的完整表述**（正文只在个句写"2 m 温度技巧有所下降"，未强调热带地面温度全程变差） | 对照 HTML §6/§7 |

## 2. 方法与训练（HTML 全文核对）

- **架构**：图变换器 encode–process–decode，首个建于 Anemoi 框架的 FastNet；处理器用图注意力取代 v1.1 消息传递 GNN；编码器由最近邻改为截断半径编码；潜空间多尺度二十面体网格（O96 精化 5 级、N320 精化 6 级，潜网格平均节点距约 110 km）；自回归残差，每步 6 h 增量回填，10 天预报。
- **变量**：13 个气压层（50–1000 hPa）；**85 输入 / 87 输出**（`13 + (5×13+7)=85`、`(5×13+7)+(1×13+2)=87`）；新增输出 **总降水 tp、对流降水 cp、垂直速度 w**（诊断变量）。
- **损失函数（唯一核心改动）**：用**双树复小波变换（DTCWT）损失**作为唯一优化目标，取代 v1.1 的三个专用损失（球谐修正、水平梯度、解耦风速风向替代表示）。对照模型 `wvlt-hgr-aw`（把小波损失 + 梯度 + 替代表示全加上）：**主要指标上几乎无差别**，但训练吞吐**慢约 45%**，峰值显存差 <1%（约 36.6–36.9 GB）。
- **三阶段课程（Table 2 一手数据）**：① O96（≈100 km）100,000 步、16 GPU、**540 GPU 时**；② N320（≈30–31 km）50,000 步、32 GPU、**720 GPU 时**；③ 自回归微调 18,000 步、rollout 1→12 步、32 GPU、**1,300 GPU 时**；合计 **2,560 GPU 时**（GH200 on Isambard HPC + A100 on Azure）；训练期 **1980–2022**、ERA5。

## 3. 结果与关键条件（一手）

- **评估设置**：2023 年未见预报，**双线性插值到 1.5°** 后评分；两套独立验证流程（FastNet Evaluation Component + Met Office 常规/扩展评估，含 MET/METplus/VerPy）。
- **对 v1.1**：所有地面与气压层变量 RMSE 更低；500 hPa 位势与 250 hPa 风场中长时效增益最大；**2 m 温度技巧下降**；短时效地面风、近地面温湿 RMSE 变差（作者解释为小波损失保留了更多真实细尺度结构）；10 m 风速分布在 T+24~T+240 贴合 ERA5，**高风尾**优于 v1.1（v1.1 长时效高风被平滑减弱）。
- **对 Met Office UM 业务全球模式**（2023 业务版，≈10 km、2560×1920 格点）：记分卡**平均 RMSE 低 13.3%**——**但原文明确写"FastNet v2.0 verified against ERA5 and UM Global forecast verified against its own analyses"**（FastNet 对 ERA5、UM 对自身分析）；例外：**热带地面温度全程更差**，少数变量前 12 h 变差；T+240 没有 UM 对比，因 UM 2023 年未跑到 10 天。
- **热带气旋**：2023 季每 3 天起报；v2 路径误差长时效平均改善约 200 km，中心气压第 3 天以后与 UM 相当；相对 v1.1 长时效路径再降约 50–100 km。
- **风暴 Babet（2023-10-19）**：分析最低海平面气压约 966–967 hPa；各模式均随有效期把气旋报弱，v2 到 T+156 h 仍维持明显更深低压；96 h 后中心位置误差多低于 250 km，v1.1 与 UM 常达 300–500 km；降水 T+84 h 正确给出苏格兰东部极值，T+156 h 因低压定位偏差各模式均失手。
- **论文自认限制**：受 ERA5 已知局限约束（**ERA5 低估极端风**、31 km 网格难解析局地对流降水）；评估插值到 1.5° 而非原生 31 km；2 m 温度技巧相对 v1.1 下降；作者将短时效 RMSE 变差归因于保留细尺度结构（属解释，未单独验证）。

## 4. 与公众号口径差异（本轮主要增量）

1. **13% 必须带条件**：arXiv 摘要与正文两处都写明非对称验证基准；公众号标题/开头/亮点均只写"较业务模式平均 RMSE 低 13.3%"，正文 §四也只写"对 2023 年业务运行...平均 RMSE 低 13.3%"，**未交代 ERA5 vs 自身分析**。引用时必须带全条件，且不能与其他"对 ERA5 统一评分"的模型横比。
2. **"全面提升"需限定**：公众号写"相对 v1.1 全面提升"，同段又写 2 m 温度技巧下降；更准确是"多数变量/多数时效改善，2 m 温度与短时效近地面变量退化"。
3. **训练成本**：公众号写约 2560 GPU 时，与 Table 2 的 540+720+1300 一致；未写 16/32 GPU 与训练期 1980–2022。
4. **开放资源**：公众号未提代码/权重是否公开；HTML 未见可得性声明、GitHub 无官方仓——FastNet v2 目前是**论文可读、不可下载运行**（Anemoi 框架开源不代表模型权重开源）。

## 5. 方法层候选（不抽条，无项目内配对）

1. **非对称验证基准下的改善率不可直接引用（最强候选）**：FastNet v2 对 ERA5、UM 对自身分析，两者误差结构与分辨率不同，"平均 RMSE 低 13.3%"绑定这一特定对照。直接对应 `MTD-20261127-002`（改善率必须绑定指标/口径/基线/样本四要素），并与 `prithvi_wxc_v2_cross_region_survey.md` §4（模拟器对 conus404、HRRRv1 对自身分析）同构；项目 EC46 实测（RCP-20260916-001）用**单一 ERA5 基准**核两个产品，可对照这条考虑是否需要分基准与如何注明。论文自己把条件写在摘要里，是"条件随数字走"的正面样本。
2. **总体平均改善掩盖变量/时效退化**：13.3% 由中高层位势与风场拉动；2 m 温度技巧下降、短时效地面风与近地面温湿变差、热带地面温度全程更差——"平均更好"≠"每个变量更好"。与 `MTD-20261127-002` 表内 SAR（路径 vs 强度）、WeatherDreamer（CRPS vs MAE）同族；项目引用任何"平均提升"时应要求分变量/分时效/分区域拆表。
3. **损失替换的公平消融**：单 DTCWT 损失 vs 加回 v1.1 三损失（`wvlt-hgr-aw`）——主要指标几乎不变、训练慢 45%、显存差 <1%，证明"更简单更便宜"而非"新损失单独贡献了技巧"。这种"加回旧组件"的消融设计比只报新模型好，是方法设计参照。
4. **高风尾分布验证的双刃**：10 m 风速分布验到 T+240、高风尾优于 v1.1，贴近极端风/可再生能源使用场景（"验证的量≠使用时的量"的正面做法）；但参照是 **ERA5**，而论文自述 ERA5 低估极端风——"匹配 ERA5 尾"不等于"匹配真实极端风"（`MTD-20261127-001` 共同输入链/参照非真值）。
5. **渐进课程（分辨率 + rollout 长度）**：O96 100k → N320 50k → rollout 1→12 18k，先学大尺度再适配高分辨率、再压自回归漂移；2560 GPU 时给出了一个全球 10 天确定性模型的训练成本参照。工程候选，暂无项目配对。

## 6. 判定与边界

- **不进数据源矩阵**：FastNet v2 是确定性 10 天全球中期模型（N320 ≈31 km），不发布新观测/再分析数据集、无公开权重；项目 T06 用的是 EC46（46 天 51 成员），FastNet v2 无集合、无次季节，不能替代；论文提到后续做**全球集合与区域 FastNet**、联合 Met Office 分析与 ERA5 训练、下游可再生能源/极端高温/降水/野火 + 降尺度本地校准——可作未来关注方向，不是当前可用产品。
- **不抽 kb**：五条均为方法候选，均缺项目内配对。
- **未核对项**：PDF 下载超时，核对基于 arXiv HTML 全文（内容与 PDF 同源）与摘要页；未运行/未复现模型；未见官方代码仓（仅探测常见命名）。

## 引用素材

- 公众号：EarthAi 2026-12-27 23:19《FastNet 机器学习天气预测模型 2.0 版（全球确定性）的技术概览与架构》（mp.weixin.qq.com/s/2-aO7M9VdwuAcUWJzSfkSA）
- 论文：Corcoran, E., Boardman, S., Burnand, M., et al. (2026). Technical overview and architecture of the FastNet MLWP model, version 2.0 (global deterministic). arXiv:2612.26768v1（abs 页 + HTML 全文已核，CC BY 4.0）
- 交叉参照：`raw/surveys/anemoi_observation_dynamic_graphs_survey.md`（Anemoi 框架 Apache-2.0）、`raw/surveys/prithvi_wxc_v2_cross_region_survey.md` §4（非对称验证基准）、`raw/surveys/nature_ai_weather_five_papers_survey.md`、`kb/methods/MTD-20261127-001.md`、`kb/methods/MTD-20261127-002.md`
