# Baguan-solar：气象大模型 + 向日葵卫星的 5km 日前辐照预报（阿里达摩院, KDD 2026）

**调研日期**: 2026-10-27
**来源**: 微信文章 https://mp.weixin.qq.com/s/sZ337tcS5RkAdldTiO49SA
**论文**: arXiv:2603.14845, "Integrating Weather Foundation Model and Satellite to Enable Fine-Grained Solar Irradiance Forecasting", KDD 2026 Applied Data Science Track
**代码**: https://github.com/DAMO-DI-ML/Baguan-solar
**单位**: 阿里巴巴达摩院 + 浙工大 + NUS

## 一句话结论

两段式多模态框架：向日葵 9 四波段管短时云形态、达摩院"八观"气象大模型管大尺度动力约束，先预测昼夜连续的中间量（云量 + 未来卫星图），再借晴空 GHI 物理先验推出 0.05° / 24h 地表辐照。**与本项目光伏主线直接相关**（GHI 日前预报 = NSRDB×pvlib 线的上游能力），判定为**方法学高相关、代码部分可借鉴、完整链路不可复现**（CLDAS 与八观预报均为内部数据）。

## 方法本质

| 设计点 | 做法 | 为什么成立 |
|--------|------|-----------|
| 两段式 | 先预测总云量 TCDC + 未来卫星图，再从云推光 | 云量昼夜连续，直接回归 GHI 被夜间零值/昼夜开关拖累 |
| 模态分工 | 卫星 4 波段（0.64/3.9/7.3/11.2μm）过去 6h + 八观 39 通道 30h 预报 | 遥感管"现在的细节"，预报模型管"未来的趋势" |
| 物理先验 | 晴空 GHI 用向量化 Ineichen（手写 numpy，非 pvlib，TL=3.0）把云量翻译成光 | 晴空项只依赖经纬度/海拔/时间，确定性可算，512×512 从 4min 降到 1s |
| 融合 | 两个 Swin Transformer 编码器 + 交叉注意力，MSE 端到端，三任务权重 1:0.5:1 | — |

**消融给出的核心图景**（这是全文最有信息量的部分）：
- 去八观平均 -19.15%，24h 处 -33.82% → 动力约束决定日前（12–24h）能力
- 去卫星平均仅 -1.88%，但 1h 处 -23.22%；**12h/24h 去卫星反而略好**；积分梯度卫星贡献 1–6h 为 10–31%，24h 降到 <5% → 卫星只管前几小时
- 单阶段 -8.67%，再去掉云量监督 -15.36% → 云量中间量本身有贡献

## 基准结果与真值链 caveat

- 2025 东亚全年测试（2022–2024 训练/验证 9:1）：平均 GHI RMSE 41.87 W/m²，比最强基线低 16.08%，比八观本身低 28.02%；对 SolarSeer（53.09）提升约 21%
- **真值链**：GHI 真值取自 CLDAS（融合 3 万自动站 + 风云卫星 + 雷达），246 个辐射站检验 CLDAS 对实测 RMSE 66.69（ERA5 为 77.85）→ **CLDAS 本身比模型误差还大（67 > 41.87），模型误差是"相对 CLDAS"而非相对真实地表**
- **夜间拉低平均**：平均 RMSE 含夜间时段（夜间≈0），白天峰值误差按图读数约 250–330 W/m²；6h 误差比 24h 大也是同一原因。评估这类指标必须分白天/峰值时段单报
- 理想版（ERA5 输入）vs 业务版（八观输入）只差 0.66 W/m²，一次回算实验支撑"分布偏移可忽略"，但没用八观历史预报做训练对照组，论证偏弱

## 论文疑点（引用时注意）

1. "最强基线 Two-stage Swin"数值与消融表"去八观"完全相同——是自家模型去模态，不是外部方法
2. 部署省份"光伏装机 918.4 GW 居各省之首"明显笔误（全国装机量级）
3. arXiv PDF 仍是 ACM 模板占位符（"Conference acronym 'XX"），非正式出版版式

## 可得性实测（2026-10-27）

| 项 | 状态 | 证据 |
|----|------|------|
| 代码 | **完整公开** | repo 208 KB：train_BaguanSolar.py (20KB)、model/BaguanSolar.py (55KB)、datasets/ 含 two_stage_dataset.py + cal_clear_ghi.py（手写向量化 Ineichen）+ data_preprocessing/ 四个脚本；requirements 固定 torch 2.6.0+cu124 / timm |
| 模型权重 | **无** | repo 无 checkpoint/HF/weight 链接；README 无 model zoo |
| 八观 FM 权重/预报 | **不可得** | HF 及 hf-mirror 搜 "baguan" 模型/数据集均 0 结果；DAMO-DI-ML/Baguan-V2 仅训练框架代码（SwinV2, 720×1440, 24 层），无权重；dataset 里 baguan_dir 期望的是阿里内部产出的 npy |
| 输入数据 | 部分 | ERA5 ✓ 公开（CDS/Open-Meteo）、Himawari-9 ✓ AWS S3 匿名（见 kb RCP-20260718-001）；**CLDAS_V2.0 ✗ CMA 内部**（类似 FY-4 需 CMA 账号，且仅中国区域） |
| 复现边界 | — | 中国区完整复现不可能（CLDAS + 八观双内部依赖）；架构代码可读可改写 |

## 对本项目（ERCOT 光伏线）的价值评估

**不直接投产，吸收三点设计**：

1. **中间量范式**：日前光伏功率预测不要让网络直接回归 GHI/功率，先预测一个昼夜连续、可观测的物理中间量（云量/云光学厚度），再经确定性模型转成目标量。落到我们的链路：GOES ABI（匿名 S3，kb RCP-20260720-001）→ 云中间量 → pvlib 转换 → GHI → 功率。
2. **按时效分工资源**：论文消融直接回答了"卫星对日前预报值不值"——24h 处卫星贡献 <5%，动力约束（NWP）主导。ERCOT 日前（D-1~D-2）预报资源应投向 NWP 通道（Open-Meteo HRRR/GFS 已打通），卫星外推只用于 1–6h 短时修正（与已建 NEXRAD/GLM 短时线衔接）。这与 kb 里"同期上界≈0 的通道不值得投入"的决策纪律同构。
3. **评估纪律**：GHI/功率类指标必须分昼夜/分峰值时段报告，平均 RMSE 会被夜间零值系统性拉低——写进我们光伏基线的评估规范。

**顺带可借鉴**：他们的晴空 GHI 就是 pvlib Ineichen 的手写向量化版（TL=3.0 固定浑浊度）；我们已有 pvlib 0.15.2 + NSRDB（kb RCP-20260927-002/005），不需要他们的实现，但确认了"晴空项作为物理先验嵌入网络"的做法在 512×512 网格上工程可行（1s/步）。

**跨区迁移对应关系**（若未来真要做 ERCOT 版）：
Himawari-9 → GOES-16/18 ABI（匿名 S3 已通）；CLDAS → SURFRAD/NSRDB/ASOS 实测（全公开已通）；八观 → GFS/HRRR（Open-Meteo 已通）或公开权重 FM（Pangu-Weather/GraphCast/FuXi）。数据侧全部可替换为公开源，缺的只是训练算力与做这个任务的动机——目前我们 pvlib 物理链 + NWP 通道已够 D-1 光伏预报基线。

## 参考

- arXiv: https://arxiv.org/abs/2603.14845
- Code: https://github.com/DAMO-DI-ML/Baguan-solar （官方，2026-02-09 建，2026-06-16 最后推送）
- 姊妹仓库: DAMO-DI-ML/Baguan-V2（FM 训练框架）、Baguan-Regional、Baguan-cyclone、NJUHML/BaguanHR（0.1° 全球预报）
- 上一轮同主题：huayu_global_precipitation_survey.md（跨星座降水反演，同为"卫星×DL 落地"谱系）
