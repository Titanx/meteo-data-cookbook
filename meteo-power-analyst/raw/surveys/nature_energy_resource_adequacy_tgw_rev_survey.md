# Survey: Nature Energy 气候变化×电网充裕性×风光选址（TGW/reV 数据谱系实测）

- **来源文章**: https://mp.weixin.qq.com/s/3B3wtkUTnorcaOY2lvhaww （公众号 "早日发Nature"，每日文献赏析栏目，2026-11-10；curl 直接抓取成功）
- **调研日期**: 2026-11-10

## 1. 文章核心转述（论文拆解，质量高）

- 论文：**"Climate change reshapes resource adequacy risks and optimal renewable energy siting in wind and solar energy systems"**，Nature Energy 11, 1449–1458, 2026，DOI 10.1038/s41560-026-02109-3（nature.com 实测 200 真实存在）
- 作者：一作 Liying Qiu（MIT CEE，现 Transition Asia）；通讯 **Michael F. Howland**（MIT 副教授，风能气象×能源系统实验室）

## 2. 论文方法栈（与本项目主线高度同构）

气象→功率→电网优化的完整管线：
1. **TGW 动力降尺度**（Jones et al.）：4 个高气候敏感度 CMIP6 模式增暖信号叠加历史边界场 → WRF 12km 逐时（SSP2-4.5/SSP5-8.5，未来外推情景名 rcp45hotter/rcp85hotter）
2. **NREL reV**：12km 风速/温度/辐射 → 风光容量因子（光伏 surface、风 80/100/125m 轮毂）
3. 负荷：Burleyson et al. ISO 需求预测（TGW 气象→负荷统计模型，按县人口分配）
4. 电网：Xu et al. 美国高压网（>138kV）→ 自研 aggregator → ISO-NE 64 县节点 / ERCOT 214 县节点
5. 选址约束：Lopez et al. 100m 土地限制 → 12km 格点（风 3MW/km²、光 24MW/km²，NE 321 / TX 1430 场址）
6. LP 容量扩张+逐时调度（失负荷惩罚 100$/kWh）；45 组两年组合规划 + 样本外 2010-2019/2020-2059 检验
7. 统计：经验 Copula、KDE、Theil-Sen、Mann-Kendall、Bootstrap Pearson

**结论**：mid-century 充足性不足频率 NE ×5 / TX ×2.4；气候感知选址 TX 风电西移≈零成本、NE +2.34% 投资；核心启示=总装机目标不够，需要气候感知的空间规划。

## 3. 数据谱系实测（2026-11-10，Zenodo API + 门户）

- **母记录 Zenodo 10.5281/zenodo.10214348（recid 10214348）只有 README.md 一个文件**——文章给的 DOI 是 index record，直接下载拿不到数据
- 真实数据 = 描述中列出的 **~70 个 hasPart 子记录**（conceptrecid 10214347），按 变量×情景×20年期 切分，例：`wind 80m rcp85hotter 2080-2099` = **单个 zip 31.3GB**（实测抽验）
- 覆盖：CONUS 全域 1/8°（≈12km）逐时，历史 1980-2022 + 未来情景 2020-2099
- 数据门户 **https://tgw-data.msdlive.org/**（MSD-Live，实测 200 在线）——TGW 原始 WRF 气象也在此
- 代码：github.com/GODEEEP/tgw-gen（TGW→reV 生成链）+ NREL/reV
- 可得性：**匿名免费**（Zenodo + MSD-Live 均无注册门槛）；**license 字段缺失**（Zenodo 记录未标 license，正式引用前查 GODEEEP 数据政策）
- godeeep.pnnl.gov DNS 解析失败（项目主页不可达，不影响数据）

## 4. 坑清单

1. **文章引用的母 DOI 含数据为空**（只有 README）——必须走子记录或 msdlive 门户；这是 Zenodo 大型数据集的常见组织方式（index record + hasPart 拆分）
2. 单子记录 30GB 级 zip：按 变量×情景×时段 精确挑选，勿全下（全谱系 TB 级）
3. "rcp85hotter" 不是标准 SSP5-8.5：是 TGW 方法（历史边界场+热力学增温信号叠加），文内搜索元数据时别和 CMIP6 原生情景混淆
4. 发电剖面是 reV 从气候模式输出转换的**模型估计**（generic power plant 假设），不是实际历史发电量——与项目一贯的"模式值 vs 观测"口径警示同构
5. 公众号文章本身准确（DOI、作者、方法描述核对无误），仅"100米风速估算"与记录描述（80/100/125m 三档）有轻微出入

## 5. 对本项目价值判定

**高相关（方法范本 + 数据底座，进矩阵）**：
- 论文是本项目主线（气象→电力系统）的顶刊完整范本：与 meteo-power-analyst 的管线定位同构，45 组规划方案+样本外检验、Copula 复合风险分解等方法可直接借鉴
- **CONUS 12km 逐时风光发电剖面（1980-2022 历史 + 未来至 2099）**是现成数据底座：别人已用 reV 完成 气象→功率 转换，免去自己建功率模型；若做美国场景（对应澳洲 AEMO 线路），这是同位替代品
- 美国以外场景不可直接用（CONUS 限定）；澳洲/中国场景仍需自己搭 气象→功率 链
- 姊妹数据（Burleyson 需求、Xu 电网拓扑、LopeZ 选址约束）未实测，做美国场景时再挖

**结论**: 论文收方法学参考；数据源进 datasource_matrix（TGW/reV 风光发电剖面行）。

## 6. 相关条目

- `[RCP-20261102-001]`（AEMO 电力数据管线——同主线，澳洲场景）
- datasource_matrix.md 5 节（本次新增 TGW/reV 行）
- survey `aemo_nem_australia_grid_data_survey.md`（澳洲同构数据）
