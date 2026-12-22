# Vernier：Ai2 的 100 m 百米级地表气象降尺度模型调研（2026-12-09）

> 触发：公众号"EarthAi" 2026-12-08《气象模型 Vernier 把 km 级数据细化到百米级》（转述 Ai2 12-08 开源发布）
> 性质：**开源 AI 降尺度/偏差订正模型**（HRRR 3 km → 100 m，含集合），代码 + 权重 + 训练数据全公开；HRRR 域含德州 ERCOT，与项目局地风/温度链路直接相关
> 链路：公众号 → arXiv:2611.39922（摘要逐句核对）→ GitHub allenai/Vernier（API 核实 + README/LICENSE 读取）→ demo 与 HF 直连（本机 403/502，未实测）
> 结论先行：**数字真实、开放度高（但许可为 Ai2 自定义）；"验证的量≠使用时的量"在本摘要中有直接原文证据；列为项目降尺度增强候选，未实测不进矩阵**

## 1. 论文与开放资源（已核实）

- 论文：Vernier: Learning to Resolve Subkilometer Surface Weather from Observations，arXiv:2611.39922，2026-11-29 提交，62 页 27 图；作者 Ando Shah / Yawen Zhang（共一）等，Allen Institute for AI（Ai2）+ UC Berkeley + PIK + MIT。
- 代码：github.com/allenai/Vernier（API 200，281 文件，push 2026-12-06）：Vernier-Det / Vernier-Prob + 基线（U-Net、CorrDiff）+ 消融，`docs/searchlight.md`、训练数据一个 release（`vernier-training_v1.1.zarr`）。
- 权重与数据：HF `allenai/vernier`（模型）+ `allenai/vernier-training`（数据集，README 徽标确认；本机 HF 隧道 502，未实测大小）。
- 许可：**OlmoEarth Artifact License**（Ai2 自定义非标准许可证，GitHub API NOASSERTION；复用前须读条款原文——`PIT-20261127-001` 同族"许可要逐资产核"）。
- Demo：vernier.allen.ai（本机 403，未实测）。

## 2. 方法与验证（区分摘要原文与公众号）

- **输入输出**：对 **HRRR 3 km 预报**（10 m 风、2 m 温度、2 m 露点）做偏差订正 + 降尺度到 **100 m**，域为 HRRR 域（CONUS + 加拿大/墨西哥邻近，公众号"30 倍"即 3 km→100 m）；监督信号**只用气象站观测**，先有一个 GPU 原生物理降尺度先验（地形效应初猜），Vernier 只学**残差修正**；多流编码器并入地球观测嵌入；先用确定性训练，再加潜噪声/dropout 微调成集合。
- **Searchlight**：邻域注意力协调各成员在训练瓦片之外的随机变化，一次前向产出跨瓦片无缝的大区域场（公众号"1000×1000 km"出自正文，未核）。
- **核心数字（摘要原文）**：2026 年留出年的未见站点上，集合 CRPS 优于全部对比概率基线，成员比基线（噪声/斑点型）更连贯；**集合均值把 HRRR 的 MAE 降低——风速 59%、温度 26%、露点 38%**。用全部历史站训练后，风速与温度（MAE 与 CRPS）超过所有对比业务模式；**WeatherNext 3 在露点保留小幅优势**。
- 验证设计：留出 2026 年 + 未见站点（时间与站点双重留出），与 U-HAT 的分层 CV 同方向，比多数降尺度论文严格。
- 公众号补充（未核正文）：飓风贝丽尔登陆局地风场个例；"训练完全来自真实观测、不依赖昂贵模拟"——准确说是**监督信号**只用站点，**输入链上仍是 HRRR 预报场**（NWP 模拟）。

## 3. 对本项目的关系

- **相关**：HRRR 域覆盖德州，100 m 风/温/露点对 ERCOT 局地风与温度链路（T03/T09）有潜在价值；项目已有 HRRR 通道（`PIT-20261003-004` 等的增量下载经验可直接复用）。
- **纪律挂靠（已核，摘要原文级）**：
  1. **Vernier 是 AI 产品，不能当真值**（`MTD-20261127-001`）；且它的输入链就是 HRRR——拿它"验证"HRRR 是循环论证，它存在的意义就是纠正 HRRR。
  2. **"验证的量 ≠ 使用时的量"有直接原文证据**：摘要写"把 Vernier 粗化回 HRRR 网格后，站点 MAE 几乎不变，但大量风与温度结构消失"——**站点误差度量对分辨率/局部结构完全不敏感**。这是 `raw/surveys/method_knowledge_digest.md` §3.1 母纪律 A 新维度（U-HAT 案例）之后的又一个、且证据等级更高的案例（摘要原文 vs 公众号转述）：评估降尺度产品必须用"邻近站点对比结构"类指标，站点 MAE 会把百米级产品的价值记为零。
- **判定**：不进矩阵（未实测）；列为**降尺度增强候选**——将来若做 ERCOT 局地风场精细化，路径是：HF 权重 + 本项目 HRRR 增量下载 → 跑 Vernier-Det/Prob → 用项目 ASOS/METAR 站网做邻近站对比检验（先读 OlmoEarth License 条款确认可用性）。

## 4. 方法候选（本次不抽条，记录）

1. 物理先验 + 只学残差：把"地形如何塑造天气"交给物理降尺度器，网络学修正量——样本效率与可解释性取向与项目一致（无项目配对）。
2. 用 proper scoring rules（CRPS）直接训练集合：奖励"对不确定性的诚实估计"，与项目 CONCLUSIONS §4 概率规范同向。
3. Searchlight 的邻域注意力跨瓦片无缝化：工程技巧，暂无项目场景。
4. **粗化不变性检验**：把高分辨率产品粗化回原网格再看指标——一条可移植的检验动作（若 MAE 不变而结构消失，说明指标没在度量分辨率价值）。候选并入 `MTD-20261127-002` 扩展节（已有 U-HAT 案例，本条是摘要原文级证据），待确认后并入。

## 5. 不确定 / 待补

- 论文正文（62 页）未读：训练站网构成（哪几类站网/多少站）、2026 留出方式细节、"全部业务模式对比"清单（含 WeatherNext 3 的口径）均在正文。
- demo 与 HF 未实测（本机 403/502）；HF 数据集体积未知（zarr 训练集可能不小）。
- OlmoEarth Artifact License 条款未读（尤其商用与研究使用边界）。
- "30 倍""贝丽尔个例""1000×1000 km"出自公众号/正文，未逐条核。

## 引用素材

- 公众号：EarthAi 2026-12-08（mp.weixin.qq.com/s/ztfPwhOsiw8U6GmsZJavEw）
- 论文：arXiv:2611.39922（摘要已核，2026-11-29）
- 仓库：github.com/allenai/Vernier（API 200；README/LICENSE 已读：OlmoEarth Artifact License；HF 徽标指向 allenai/vernier 与 allenai/vernier-training）
- 交叉参照：`kb/methods/MTD-20261127-001.md`、`kb/methods/MTD-20261127-002.md`、`raw/surveys/method_knowledge_digest.md` §3.1、`raw/surveys/uhat_transfer_learning_urban_ta_survey.md`（同型"低误差≠有结构"）、`kb/pitfalls/PIT-20261003-004.md`（HRRR 通道）
