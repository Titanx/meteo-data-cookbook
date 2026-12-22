# Aardvark Weather：观测→全球预报→站点输出的端到端 AI（剑桥, Nature 2025 正刊）

**调研日期**: 2026-10-30
**来源**: 微信文章 https://mp.weixin.qq.com/s/agUCyUmpoM47VaNtJdDSDA
**论文**: Allen, Markou et al., "End-to-end data-driven weather prediction", Nature 641:1172–1179（2025-03-20 在线）, https://www.nature.com/articles/s41586-025-08897-0
**代码**: https://github.com/anna-allen/aardvark-weather-public
**数据/权重**: https://huggingface.co/datasets/av555/aardvark-weather
**单位**: 剑桥大学等合作团队

## 一句话结论

Aardvark Weather 用一套 Encoder（多源观测→t=0 全球初始状态）+ Processor（自回归递推）+ Decoder（全球状态→站点 2m 气温/10m 风速）把传统 NWP 的"同化—模式—站点订正"三段链整体学习，推理时完全不依赖 NWP。**判定：趋势/战略层高相关（NWP 数据源演化方向标），工程层不投产（1.5° 研究原型、非实时）；但复现可得性极佳（权重+训练数据全公开），是三篇里最"能跑"的一篇。**

## 方法本质

| 传统 NWP 链 | Aardvark 对应 | 关键设计 |
|------------|--------------|---------|
| 多源观测→数据同化→初始场 | Encoder | 视觉 Transformer + SetConv（适配稀疏/不规则输入）；卫星网格化、原位观测（站点/船舶/探空）稀疏处理 |
| 初始场→物理积分 | Processor | 视觉 Transformer 自回归递推 |
| 全球场→降尺度→站点订正 | Decoder | 轻量网络直接出站点值，端到端联合微调 |

**必须读清的三个边界**（文章反复强调）：
1. "端到端"≠无物理知识——训练仍用 ERA5 再分析做监督（2018 留出测试、2019 验证）
2. "推理不用 NWP"≠实时可用——原型数据集无实时流，Aardvark 2.0（业务化、0.25°）在建
3. "只用 8% 观测"≠一张卫星图——输入是整理过的多源观测切片

## 基准结果与保留意见

- 全球格点（1.50°，以 ERA5 为真值、纬度加权 RMSE）：多数变量/时效匹配或超过 GFS；**Z500 明确例外**，HRES 通常更强
- 站点预报 10 天有技巧但分区分变量参差：CONUS 气温≈校正 HRES、可比肩 NDFD，风速差于校正 HRES 但优于 NDFD；欧洲风速前 4 天接近平手后有优势；西非多时效占优；太平洋风速略逊
- 空间个例（气旋 Berguitta）是展示性证据，不构成业务级路径/强度验证
- 全球 RMSE、站点 MAE、灾害预警能力是三个不同层次，不能互相推

## 可得性实测（2026-10-30）

| 项 | 状态 | 证据 |
|----|------|------|
| 代码 | **完整公开** | repo 含 aardvark/ 包、forecast_demo / e2e_finetune_demo 两个可跑 notebook（sample_data_final.pkl + 归一化因子）、training/ 三模块脚本（README 注明训练脚本因依赖本地管线不可直接执行，仅示意） |
| 模型权重 | **全公开** | HF trained_model/：encoder + processor + decoder（tas 与 ws 各 lead 1–10）+ e2e 微调权重 |
| 训练数据 | **公开（稀缺）** | HF av555/aardvark-weather：2007–2019 观测数据 24h 分辨率、ML-ready，86 个文件，2025-05-18 最后更新 |
| 实时性 | **无** | FAQ 明确原型数据集无实时流；Aardvark 2.0（实时、0.25°、更多气压层）开发中 |
| 环境 | environment.yml 可复建 | — |

与上轮 Baguan-solar（代码全/权重无/双内部数据依赖）对比：Aardvark 是**唯一"clone 下来当天能出预报"**的端到端系统。

## 对本项目（ERCOT 气象×电力线）的价值评估

**不投产，吸收三点战略判断**：

1. **数据源演化趋势**：NWP 全链端到端 AI 化已获 Nature 正刊背书，且开源权重+观测数据齐全。"自托管轻量预报链"（开源 FM 权重 + 自备观测）从不可能变为 1–2 年内的现实选项——对我们意味着未来可摆脱对 Open-Meteo 中转的单一依赖。当前不行动（1.5° 粗于已用的 HRRR/GFS），但数据源矩阵里值得占一行"AI-native NWP：观察 Aardvark 2.0"。触发条件：2.0 发布实时流或 0.25° 版本。
2. **站点 Decoder 范式**：站点预报不必"格点插值→统计后处理"两步走，可以从全球状态端到端微调直接出站点值。与 ERCOT 33 站 ASOS 线衔接：若未来做站点级气象特征精修，这是比 MOS/回归更彻底的路线（代价：需要训练算力与配对样本）。
3. **少观测可持续技巧**：8% 观测维持全球技巧——对海上风电、站点稀疏区（我们规划中的墨西哥湾海上风电扩展）是正面证据：稀疏观测区 AI 预报退化可能比想象中小，仍需独立验证。

**数据集顺手记录**：av555/aardvark-weather 的 2007–2019 多源观测 ML-ready 数据集，对我们主线无直接用途（ERCOT 分析用实测+再分析更合适），但若做"观测→站点"基线实验是现成语料。

## 与已调研文章的谱系关系

- **Baguan-solar**（KDD 2026，达摩院）：FM 预报 + 卫星 → 辐照，Aardvark 的 Decoder 输出层思路与其"站点直接输出"相通；Baguan 权重不可得，Aardvark 全可得
- **Huayu-Global**（华东师大）：卫星→降水反演，属"观测→要素"单段；Aardvark 是"观测→预报"全链，互补谱系
- 三篇共同点：AI 从"替代 NWP 一段"走向"接管整条链/整个服务"，验证了 kb 里"预报输入 vs 当期诊断必须用真实预报回测判定"的纪律——Aardvark 论文自身也靠 ERA5 监督回测

## 参考

- 论文: s41586-025-08897-0（Nature 2025 正刊）
- Code: anna-allen/aardvark-weather-public（224 stars, 2025-05-17 最后推送）
- HF: av555/aardvark-weather（285 downloads）
- 前轮调研: huayu_global_precipitation_survey.md / baguan_solar_solar_irradiance_survey.md（raw/surveys/）
