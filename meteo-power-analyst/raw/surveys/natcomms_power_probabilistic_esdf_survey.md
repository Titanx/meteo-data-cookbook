# Nat Commun 电力预测双论文调研：CAISO 概率预测 × ESDF 极端负荷（2026-11-30）

> 触发：公众号"硕博AI笔记" 2026-11-27《离谱！Nature研究重新思考电力预测，风电、光伏、用电量全都在变！》
> 性质：**电力预测方法论双论文合评**——第一篇与项目主线（日前预测→净负荷→备用）直接同域，是历次调研中距离最近的一篇；第二篇是极端天气负荷预测的样本合成路线
> 链路：公众号 → 两篇 Nat Commun DOI（均 200）→ 代码仓库（GitHub API）→ Zenodo 数据实测（小文件已下载解析）→ 项目条目交叉
> 结论先行：**两篇的代码与数据都开放可复用**；不进数据源矩阵（CAISO 非项目域），但论文一的"固定备用预算回测"评估范式与"极端时段单独报误差"可直接搬进项目 D-1 预警实验

## 1. 论文与开放资源（全部已核实）

| 项 | 论文一：CAISO 概率预测 | 论文二：ESDF 极端负荷 |
|---|---|---|
| 标题 | Probabilistic day-ahead forecasting of system-level renewable energy and electricity demand | Electricity load forecasting under extreme heat and cold waves |
| 出处 | Nat Commun **17:3307** (2026)，DOI `10.1038/s41467-026-69015-w`（200） | Nat Commun **17:10041** (2026)，DOI `10.1038/s41467-026-77014-0`（200） |
| 作者 | Terrén-Serrano, Deshmukh, Martínez-Ramón | Lu N, Qin D, Zhou Y, Lei Bai, Qingsong Wen, Chongqing Kang, Yi Wang 等 |
| 代码 | github.com/gterren/caiso_power，**Apache-2.0**，316 KB，push 2026-01-05 | github.com/hkuedl/Heat-Cold_Wave_Load_Forecasting，**MIT**，仓库 1.1 GB（含图与参数），push 2026-10-14 |
| 数据 | Zenodo `10.5281/zenodo.16729434`，CC BY 4.0 | 处理集在 HKU OneDrive；**只公开 Europe、PJM 两套**，广东/湖南/印度/德州因隐私受限 |

**Zenodo 实测（论文一，小文件已下载解析）**：`models.zip` 3.75 GB、`processed.zip` 4.47 GB、`dataset-2023.zip` **16.75 GB**（均未下载）；`actuals.zip` 622 KB（**1098 个逐日 pkl**，按 `Demand/Solar/Wind_YYYYMMDD.pkl` 命名，覆盖 729 训练 + 243 测试窗）；`auxiliary.zip` 191 KB（**0.125° 网格**，范围 (-125,-112)×(32,43)，含风/光伏/人口/海拔密度场）；`extra.zip` 3.7 KB（`wecc.csv` 季度进出口与 wheel-through、`reserves_costs.csv` **备用成本 USD/load_MWh 2017–2023**、`ancilliary_requirements.csv` reg_up/reg_down/spin/non_spin 季度 MW）。

**ESDF 源数据清单（README 原文）**：Europe=Open Power System Data；**Texas=ERCOT load_hist**（项目主域）；India=NITI Aayog；PJM=EIA。仓库 `requirements.txt` 可装，`Forecasting_model_training.py` 内置基线（ANN/LSTM/CNN/NBEATS/ImpactNet/Informer/Autoformer）、naive 增强（`data_aug=1`）与完整方法（`dsn`）的对照入口——**消融矩阵开箱即用**。

## 2. 论文一核心（CAISO 日前概率预测）

- **两步法**：Lasso/Elastic Net 先筛特征（天气变量多但不同位置/变量有用度差异大），再由贝叶斯线性回归 / 相关向量机 / 高斯过程给**预测分布**。联合建模两路：SLGPR 连接同一资源跨区域、NLGPR 连接同区域内负荷/风/光；配模型链、场景平滑与区间校准。
- **验证**：729 天训练 / 243 天测试，**时间顺序划分**；选优同时看点误差与概率评分——"单个指标的第一名不一定是其他指标的第一名"。
- **系统净负荷 RMSE skill**：EN-BLR **25.2%**、Lasso-NLGPR 线性核 **24.8%**（对 CAISO 参考预测）。公众号特别强调（也是论文的读图指引）：**e/f 列的 System-Level 改进不能改写为单项负荷/风/光的统一收益**。
- **概率评分**：Energy Score（多元分布质量）、Variogram Score（变量/时间结构）、Interval Score（宽度与漏包的联合代价）——区间无限加宽不自动得分，不确定性输出受实际约束。
- **决策接口实验**：备用总量固定，把更多容量挪到预测不确定性大的小时，用历史测试数据回测；作者按简化 CAISO 规则估算，实时电价与机组边界未纳入——定位是**机制模拟证据**，不是调度收益证明。
- 成本参考：EN-BLR 训练 <100 s、生成 100 条情景 <1 s（局部计时；完整流程在 UCSB POD 集群）。

## 3. 论文二核心（ESDF 极端负荷）

- **三阶段**：①极端分类器引导的扩散合成（把生成方向推向热浪/寒潮低密度区）；②保真感知表示解耦（共享编码器 + 两类专属编码器，相似性约束对齐共享表示、正交约束减少重叠）；③韧性预测（只用共享 + 真实专属特征）。
- **评估**：六区域 80 组真实数据（欧洲、PJM、德州、广东、湖南、印度）；基线 MLP/LSTM/CNN/NBEATS/ImpactNet/Informer/Autoformer；指标 nMAE/nRMSE。欧洲区（最佳基线 NBEATS）：nMAE 0.0329→0.0248（约 −24.6%）、nRMSE 0.0424→0.0328（约 −22.6%）——**按均值算，且非全区域统一比例**（公众号明确此口径）。
- **关键消融**：直接注入合成样本**没有**"加得越多误差越低"的单调关系；完整 ESDF（补样本 + 处理生成偏差）才稳定受益——论证结构是"主表答是否有效、增强消融答为什么、跨骨干与跨年答迁移范围"。
- **任务形态**：过去 168 h 历史 + **目标日 24 h 温度作外生输入**，预测目标日 24 h 负荷。⚠️ 公众号点破的落地缺口：该温度接近观测口径，**换成真实可用的天气预报后效果保持多少未验证**——这是 ex-ante 泄漏问题（`DEC-20260930-002`），也是生成/合成类负荷论文的通病。
- 公众号基于两篇的应用组合（ESDF 前端 + 概率后端）**未经原文共同验证**，已明确标注为作者推测，不能当论文结论引用。

## 4. 对本项目的方法层价值（本次不抽条，记录候选）

1. **固定资源预算回测**（强候选）：相同备用规模下，比较不同预测模型驱动同一调度规则产生的缺口/外购/成本——直接回答"概率信息有没有独立于点预测的价值"。项目 D-1 预警已有 AUC+校准分报（`RCP-20260929-013`），下一步升级就是把预警信号接进固定预算的备用分配模拟，用 `extra/reserves_costs.csv` 同款成本口径。论文一的实现（含回测代码）开源可拆。
2. **极端时段单独报误差**：全年平均误差掩盖热浪/寒潮时刻的失误。项目"小时均值抹平极端 2.4×"（CONCLUSIONS §3.3）是聚合维度上的同型问题；这条给出的是事件维度版本——常态与事件期分别报覆盖/宽度/评分，**不许用过宽区间掩盖事件期漏包**。
3. **指标第一名≠全指标第一名、系统级 skill≠单项收益**：再次印证 `MTD-20261127-002`（改善率只对单一指标成立），并给出一对新的易错变换——"系统净负荷改进"不能上移为"三项资源统一改进"。
4. **合成样本的价值由吸收方式决定**：补数据≠收益；"有没有补样本"与"有没有处理生成偏差"必须拆开消融。与 `MTD-20261127-001`（派生/AI 产品非独立真值）同源：生成样本是训练增强，不是验证真值；GenFocal 调研（`genfocal_probabilistic_downscaling_survey.md`）是天气侧的同型案例。
5. **真值当输入的 ex-ante 泄漏**：ESDF 用目标日观测温度；项目纪律早已明确（ex-ante 主口径），评估外部论文时这条要当默认检查项——凡"用未来信息当输入"的精度都要换预报口径重测。
6. **直接可用资源**：若做 CAISO/WECC 对照实验，论文一的 actuals（1098 天逐日 pkl）+ 0.125° 网格 + 备用成本 CSV 开箱即用（Apache-2.0 / CC BY 4.0）；ESDF 的消融代码矩阵可参考组织自己的对照实验。ERCOT 负荷源数据入口（ERCOT load_hist）与项目已有链路一致。

## 5. 不确定 / 待补

- Zenodo 大文件（models 3.75 GB / processed 4.47 GB / dataset-2023 16.75 GB）**未下载**；actuals pkl 内部结构因本机无 pandas 未解析（文件数 1098 已核实）。
- ESDF 的 OneDrive 处理数据**未实测下载**；欧洲/PJM 之外的原始负荷可得性未逐一验证。
- 论文原文页未逐页核对：所有指标数字（25.2%/24.8%、−24.6%/−22.6% 等）来自公众号对表 1/图的转述；论文一 Zenodo DOI 与期刊卷页（17:3307）来自公众号，DOI 与 Zenodo title 本身已核（Zenodo title 与论文标题一致）。
- 论文一"备用时序分配"实验的细节（简化 CAISO 规则的具体形式）未读原文，只按公众号描述记录。
- 未抽 kb：候选 1–2 条需先在项目内配一个实测场景（固定预算回测 + 事件期分报），按"换实现仍成立 + 有出处"纪律暂留 raw。

## 引用素材

- 公众号：硕博AI笔记 2026-11-27《离谱！Nature研究重新思考电力预测…》（mp.weixin.qq.com/s/78y4sobF6MOIJZE-3i5fkg）
- 论文一：https://doi.org/10.1038/s41467-026-69015-w （Nat Commun 17:3307）；代码 github.com/gterren/caiso_power（Apache-2.0）；数据 zenodo.org/records/16729434（CC BY 4.0，小文件已解析）
- 论文二：https://doi.org/10.1038/s41467-026-77014-0 （Nat Commun 17:10041）；代码 github.com/hkuedl/Heat-Cold_Wave_Load_Forecasting（MIT，README 已读）
- 交叉参照：`kb/recipes/RCP-20260929-013.md`、`kb/decisions/DEC-20260930-002.md`、`kb/methods/MTD-20261127-001.md`、`kb/methods/MTD-20261127-002.md`、`kb/CONCLUSIONS.md` §3.3/§4、`raw/surveys/genfocal_probabilistic_downscaling_survey.md`
