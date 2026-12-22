# NVIDIA STRATA 公里级全球 AI 大气模拟器调研（2026-12-14）

> 触发：公众号"科学数据之美 / Echo" 2026-12-10《NVIDIA发布STRATA：在4.9公里网格上模拟全球大气，能效比物理模式高50倍》
> 性质：一手已核（arXiv v2 摘要逐句 + GitHub API + README 全文 + NERSC 门户探测）；HF 本机不可达（隧道 502 + WebFetch 失败），权重/数据集页未实测
> 链路：公众号 → arXiv:2606.31248（NeurIPS 2026 camera-ready）→ github.com/NVlabs/STRATA（Apache-2.0，203 文件）→ HF nvidia/strata（OpenMDW）+ STRATA-SCREAM-*（CC BY 4.0）/ portal.nersc.gov（200）
> 结论先行：**全开源、许可干净、与项目主线无直接数据交集，不进矩阵**；价值在方法层——摊销能效口径、模拟器≠预报器（训练/验证同源）、守恒漂移、局地性采样前提，四条候选未抽条

## 1. 论文核对了什么

- arXiv 2606.31248：v1 2026-06-30，v2 2026-11-11，Comments 明写 "NeurIPS 2026 camera-ready version. 51 pages, 27 figures, 16 tables. Code, model weights and data: github.com/NVlabs/STRATA"。摘要关键句与公众号一致：17 天 SCREAM 输出（4.9 km、~2500 万格点、10 分钟步长）、"10 分钟尺度大气动力学基本局地"的核心前提、iso-FLOP 标度研究（km 级每格点 FLOPs 约为粗分辨率 AI 天气模型的 10 倍）、48 模拟日/兆瓦时（>50× SCREAM 能效）、512×H100 每墙钟日 741 模拟日。
- 亮点数字（摘要原文）：SCREAM 约 1 MWh/模拟日（Frontier 460 模拟日/天但 0.78 天/MWh）；STRATA 16×H100 23.6 模拟日/天。
- 局限（摘要只说 "large-scale biases develop with lead time"；以下细项来自公众号对正文的转述，**未核原文**）：12–24h 误差增长快于 RMSE 每日翻倍参考线、24h 地面气压/500 hPa 位势不如持续性预报、全球平均降水偏低约 20%（垂直速度滤波缓解）、24h 整层水汽漂移 +4.82%（SCREAM +0.30%）、50× 为渐近值（29 天回本、模拟一年 10.6×）。

## 2. 开放资源实测

| 资源 | 状态 |
|---|---|
| github.com/NVlabs/STRATA | API 200；**Apache-2.0**；203 文件；99 stars；pushed 2026-11-10。包名 `screamcast`（Strata/screamcast 同项目）；含 ERA5/HRES→SCREAM 初始场管线、tile 几何/风旋转/rollout 工具、docker（NATTEN 源码编译，按 CUDA_ARCH 区分 A100/Hopper） |
| HF `nvidia/strata`（权重） | **本机不可达**（隧道 502 + WebFetch 失败），README 徽章确认存在；许可 **OpenMDW 1.1**（非 Apache/MIT），其中 `phis.npy`/`sgh30.npy`/`landfrac.npy` 派生自 SCREAM、带 CC BY 4.0 归属（ATTRIBUTION.md） |
| HF `nvidia/STRATA-SCREAM-{sdecadal,sdy1,sdy2}` | 本机不可达；README 规模表：sdecadal 14 天 36.8 TB、sdy1 7 天 19.6 TB、sdy2 7 天 19.7 TB；单个 **Zarr v3** store，`(time, lev, ncol)`、32 层、ne1024pg2 网格、无坐标数组（代码附加）；可 `xr.open_zarr("hf://datasets/...")` 直接 HTTP 读 |
| portal.nersc.gov/.../STRATA2026 | 探测 200（255 B，目录页）；原始 SCREAM 输出，CC BY 4.0 |
| research.nvidia.com/labs/climate/strata | 未探测（README 徽章引用） |

## 3. 对本项目的判定

- **不进数据源矩阵**：STRATA 是 SCREAM 的模拟器（emulator），输出为 4.9 km 模拟场，不是任何观测/再分析真值；对 ERCOT 风光—电价链路没有可用产品。StormCast/StormScope（NVIDIA 观测驱动的公里级临近预报）是另一条线，本项目也未覆盖。
- 与 2026-12-06 AIFS-SUBS 调研、12-09 Nature 五篇调研同属"AI 气象模型"背景层；STRATA 的独特位是**气候/模拟用途**（自动回归模拟器，非预报器），论文自己强调"从真实分析场起报的风暴细节未经过观测检验"。

## 4. 方法层候选（本次未抽条）

1. **摊销口径：50× 是渐近值**——把一次性成本（生成训练数据 + 训练，共 36.7 MWh）摊进去，模拟 29 天才回本、一年 10.6×、1000 天以上才接近 50×。`MTD-20261127-002`（改善率只对单一指标成立）的新维度：改善率还绑定**累计使用量**，一次性成本大的方案必须报摊销曲线，不能报渐近值。与 CAISO"固定资源预算回测"候选互补（那里固定的是算力预算，这里固定的是回算/摊销口径）。
2. **模拟器 ≠ 预报器：训练/验证同源**——STRATA 只用 SCREAM 训练并在 SCREAM 状态上验证，SCREAM 与真实大气不一致处被一并学走（公众号明说）；Iota 区域实验的"眼墙/雨带来自 STRATA"无观测检验。挂 `MTD-20261127-001`（共同输入链）输入侧：emulator 的"真值"是母模型输出，两级模型产物不能互验。
3. **无守恒约束的长积分要监控总量收支**——24h 整层水汽 +4.82% vs SCREAM +0.30%；自回归 AI 模拟器的质量/能量收支漂移是独立于 RMSE 的必查项（与 WeatherDreamer/PARDIG 系列的"总量对≠形状对"不同轴：这里是总量本身错了）。
4. **诚实披露的正面案例**——论文自曝"24h 地面气压/500 hPa 位势不如持续性预报"，外部论文给否定性结论写进摘要级文本，与 `MTD-20260930-001` 结论取证的"换方法复核"精神一致（好样本）。
5. **局地性前提把时间稀缺换成空间丰富**——10 分钟内声波仅走 ~200 km → 600 km tile 是一步信息的封闭域；17 天全球快照因空间异质性变成数百万独立样本。采样策略与 `MTD-20261127-003`（观测密度：加密补充相关误差而非自由度）同源反用：这里恰是利用**空间不相关**换取样本量，成立条件是"时间尺度够短、动力学够局地"。

## 5. 不确定 / 待补

- HF 模型/数据集页未实测（本机网络策略）；OpenMDW 1.1 条款全文未读（权重复用前必读）。
- 论文正文 51 页未读；局限节全部数字来自公众号转述，抽条前须回 PDF 核对。
- Zarr v3 store 的实际可读性（`hf://` 需要 hf-xarray/huggingface_hub，本机未装未验）。
- 未抽 kb：候选 1/2/3 均缺项目内配对；候选 4/5 是已有纪律的外部印证。敏感扫描通过，工作区无改动。
