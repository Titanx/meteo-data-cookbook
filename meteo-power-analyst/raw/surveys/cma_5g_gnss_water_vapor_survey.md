# 中国气象局“基于5G基站反演的水汽数据集”调研 + 公开同类数据与方案（2026-11-26）

> 触发：中国气象局公众号 2026-11-26《“基于5G基站反演的水汽数据集”发布》
> 性质：**业务产品发布消息 + 一篇已发表精度评估论文**；产品本身**未发现公开下载入口**，不是可直接落地的公开数据源
> 链路：公众号 → CMA 官网同日报道 → 《测绘学报》2026 年第 10 期论文（DOI 10.11947/j.AGCS.2026.20260125）摘要核对 → 公开替代数据源（IGS/CDDIS、E-GVAP/GFZ、SuomiNet）与开源处理链交叉调研
> 结论先行：**有公开的同类数据和方案，但不是这套 5G 产品**——全球 IGS ZPD、欧洲 GFZ/E-GVAP NRT、美国 SuomiNet PW 都是免费/注册可得，代价是站点稀、时效或覆盖不同；5G 的差异化在“密度”，而密度优势目前锁在业务合作通道里

## 1. 发布内容（公众号与 CMA 官网）

- 发布方：中国气象局气象探测中心 + 中国移动 + 华为；CMA 官网 2026-11-26 同日报道将其归入“低空气象社会泛在感知数据集”，与“铁塔视频能见度”并列。
- 产品：**天顶对流层总延迟（ZTD）** 与 **大气可降水量（PWV）** 两类单站产品；融合 GNSS 业务站与 5G 基站；时间分辨率 **5 min**；宣称 PWV 精度 **优于 3 mm**；自 **2025-08** 起稳定运行、持续实时更新。
- 效果宣称：同化 GNSS 业务站 + 5G 基站水汽后，**短时极端暴雨预报技巧评分提升约 10%**。
- 定位话术：“专业站保精度、5G 基站提密度”，服务低空飞行、灾害性天气预警。
- ⚠️ 发布消息**没有给出**：下载/API 地址、站点清单、覆盖范围、评分名称与基线、样本外检验、许可协议；这些都不能当作已核实事实。

## 2. 底层论文核对（精度数字的真正出处）

- **周凌昊等（2026）《利用密集5G-A北斗基站进行大气水汽监测的精度分析》**，《测绘学报》55(10): 1768–1779，DOI `10.11947/j.AGCS.2026.20260125`，收稿 2026-04-14、发表 2026-11-16。作者单位含北航、CMA 气象探测中心、中国移动浙江/广东深圳、华为、南信大、CMA 地球系统数值预报中心。
- 方法：搭载**独立北斗接收机**的 5G-A 基站，用**精密单点定位（PPP）** 从通信校时信号中估 ZTD/PWV（关键词：北斗、5G-A 通感一体、PPP、大气水汽）。
- 精度：以 **5 个无线电探空 + 49 个地基 GNSS 站**为参考，并址 5G-A 基站 PWV 误差 **RMS ≈ 3 mm**；以 **ERA5** 为参考，广东/浙江 Bias 均值 **0.6 / 0.8 mm**、RMS **3.3 / 4.2 mm**，略高于地基 GNSS 但“基本满足气象行业应用需求”。
- 密度试验：雷州半岛不同密度基站网插值显示，密集网可达与地基 GNSS 相当的精度，且空间分布更细。
- **口径提醒**：公众号“优于 3 mm”对应的是并址探空/GNSS 对照；对 ERA5 的 RMS 是 3.3/4.2 mm。且 ERA5 是再分析而非独立真值——与本项目“用产品验证产品先查共同输入”纪律同类（`PIT-20260930-002`）。“技巧评分 +10%”未见于论文摘要，score 定义与基线不明，暂不引用为论文结论。

## 3. 公开同类数据（可直接查到的入口）

| 数据/产品 | 覆盖与时效 | 变量 | 获取 | 限制 |
|---|---|---|---|---|
| **IGS 对流层 ZPD**（NASA CDDIS） | 全球 >500 站；产品自 **1997-01** 起，日文件内含 **300 s（5 min）** 采样；官方日产品约 3 MB/天 | ZTD/ZPD + N/E 水平梯度；干湿分量 | `cddis.nasa.gov/archive/gnss/products/troposphere/zpd/`；IGS 另列 ign.fr / GSSC 等 FTP 镜像；Data.gov 标 `accessLevel: public` | CDDIS HTTPS 下载需免费 Earthdata Login（据第三方教程；镜像可达性未实测）；站点是稀疏测地网，不是 5G 密度 |
| **GFZ / E-GVAP 近实时水汽**（欧洲） | E-GVAP 网 **>1500 站**（2005 起）；GFZ 处理 >600 站，整点后 **~15 min** 发布；STD 达 **2.5 min** | ZTD、IWV、N/E 梯度、STD；三个处理线 ultra-rapid / rapid / global | 归档产品有 DOI：`10.5880/GFZ.1.1.2024.002`、`10.5880/GFZ.IRZR.2025.002/003`；业务 NRT 经 Met Office BUFR/GTS 或 ASCII FTP 发给成员气象机构 | NRT 面向 EUMETNET 成员/业务气象部门，普通用户拿归档更现实；国内直连未测 |
| **SuomiNet PW**（UCAR/COSMIC） | 北美网实时 + 后处理，全球网后处理；日/小时文件，档案自 **2001-06** 起 | 可降水量 PW（mm）+ 误差、天顶延迟、地表压/温/湿 | COSMIC 页面明说“freely available”；netCDF（默认）与 ASCII 下载，也支持 LDM 自动分发；NCAR 档案 CC BY 4.0 | 站点稀疏且以北美/美国为主；是否满足 ERCOT 区域需求要查站清单 |
| **ERA5 总柱水汽（TCWV）** | 全球 0.25°、逐小时，1940 起 | 再分析格点水汽 | CDS / Open-Meteo（项目已用后者取 ERA5） | **不是观测**；不能当独立真值，也不能替代站点 5 min 密度 |
| **本次 5G-A 水汽产品** | 5 min、2025-08 起实时（宣称） | 单站 ZTD / PWV | **未发现公开下载/API**；CMA 数据网需注册，低空产品走业务合作 | 覆盖、许可、站清单均未公开；不可用 |

## 4. 公开方案（自己算 PWV 的路线）

1. **现成产品优先**：要历史/全球 → IGS ZPD（CDDIS）；要欧洲近实时 → GFZ/E-GVAP；要美国区域 PW → SuomiNet；只有在这些都不满足时才自建处理链。
2. **开源/免费工具链**：`RTKLIB`（RINEX 转换与 PPP 解算，项目已有雷达/探空取数经验可类比）+ 精密星历/钟产品（IGS）+ 地表压温（站点或再分析）→ ZTD；再按标准干延迟模型去掉 ZHD、用加权平均温度把 ZWD 转成 PWV。
   - 可参考的公开实现：`github.com/regislachaume/pwv_obstech`（PPP + 气象数据估 PWV，含流程脚本）、`github.com/17-sugiyama/GNSS_processing`（RTKLIB convbin + CSRS-PPP 自动提交）、`github.com/mfkiwl/GPS_PWV_ZED-F9P`（u-blox ZED-F9P 采集，README 明列局限：需 ≥24 h 收敛、本地气压代表性差）。
   - 免费在线 PPP：加拿大 **CSRS-PPP**（网页/PPPdirect 客户端）；商业/授权软件如 GAMIT、Bernese 未纳入本次核实。
   - 关键坑：PPP 收敛时间、天线/接收机质量、局地气压代表性和多路径会直接吃掉“3 mm 级”精度；这些实现的项目成熟度参差，不能默认达到业务产品指标。
3. **“通信设施当传感器”的其它思路**：5G 基站校时信号测水汽，与利用商用微波链路衰减估降雨同属“机会信号”思路；本次未找到可直接下载的公开同类数据集，若需要另立专题调研，不与本条混写。

## 5. 对本项目意义与判定

- **不进数据源矩阵、不改任何 skill 状态**。【2026-11-27 更新：§5 三条方法点中的"密度≠信息量/指标分报""ERA5 非真值"已分别抽入 `methods/MTD-20261127-002`、`methods/MTD-20261127-001`；"密度≠信息量"另并见 `methods/MTD-20261127-003`（draft）。】项目主线是 ERCOT / 西班牙电价，水汽只是上游对流条件的间接变量；5 min 单站 PWV 既不是辐照也不是云场，不能直接喂 pvlib、缺口口径或 D-1 预警。
- 方法上三条值得留：
  1. **密度不等于信息量**：5G 的价值在站网密度（插值更细），但“+10% 技巧评分”没有 score 名与基线，属于不可复核的优势宣称——与项目“先算基线、样本外、分指标报”的纪律冲突（`DEC-20260930-002`）。对照昨天 SAR 同化那篇：路径 +13.9% 与强度 +2.3% 必须分开写。
  2. **再分析不能当真值**：论文用 ERA5 评估 PWV 却把 ERA5 当参照，若将来真要用 PWV 做特征，须找探空/地基 GNSS 独立验证（项目探空入口见 `RCP-20260811-001`、`RCP-20261025-001`、`PIT-20261004-001`）。
  3. **时间分辨率诉求要具体**：5 min 是给短时暴雨/低空的；项目多数分析是小时/15 min，若引入需先按“先重采样后聚合”处理，且时区口径（北京时间 vs UTC）在发布消息里未交代，不能猜。
- 若将来真要在美国区域试水汽特征，**首选 SuomiNet**（免费、北美、小时级、有误差列），欧洲选 GFZ 归档，中国 5G 产品只能走业务合作；先查站清单再谈可用性。

## 引用素材

- 公众号：中国气象局 2026-11-26《“基于5G基站反演的水汽数据集”发布》（mp.weixin.qq.com/s/D_mUC2myLFy-OfGhENRPWA）
- CMA 官网同日报道：https://www.cma.gov.cn/2011xwzx/2011xqxxw/2011xqxyw/202611/t20261126_8161550.html
- 论文：http://xb.chinasmp.com/CN/10.11947/j.AGCS.2026.20260125 （《测绘学报》55(10):1768–1779, 2026-11-16）
- IGS 产品入口：https://www.igs.org/products-access ；CDDIS ZPD：https://cddis.nasa.gov/archive/gnss/products/troposphere/zpd/ ；Data.gov 元数据（temporal 1997-01-26 起）
- E-GVAP / GFZ：https://www.gfz.de/en/section/space-geodetic-techniques/data-products-services/e-gvap
- SuomiNet：https://www.cosmic.ucar.edu/what-we-do/suominet-weather-precipitation-data
- 开源实现：github.com/regislachaume/pwv_obstech、github.com/17-sugiyama/GNSS_processing、github.com/mfkiwl/GPS_PWV_ZED-F9P
- 交叉参照：`raw/surveys/sar_wind_tc_assimilation_jgr2026_survey.md`、`raw/surveys/data_knowledge_digest.md`、`kb/pitfalls/PIT-20260930-002`、`kb/decisions/DEC-20260930-002`
