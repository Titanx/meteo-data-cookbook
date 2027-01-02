# 五个开源 Python 气象工具库盘点核证（2027-01-02）

> 触发：公众号"大气翻译官" 2027-01-02《GitHub 上最值得气象人收藏的 5 个开源 Python 气象工具库》
> 链路：公众号 → 5 个 GitHub 仓库 API 元数据/README → PyPI JSON API 逐包名/版本/许可/Python 要求 → 与项目已有工具链条目对照
> 结论先行：文章列出的 **5 个许可、包名坑与分工定位全部属实**，且 5 库均活跃（最近 push 2026-12-09~2027-01-02）；一手核出三处增量——**Herbie v2 预览（`herbie.v2`）**、**ecmwf-opendata 已支持 `aifs-ens`/0.1°/多云端源（全日约 726 GiB）**、**earthkit 已 Graduated 且子包不止 4 个**。属通用工具生态盘点，不进数据源矩阵、不抽 kb。

## 1. 五库一手元数据（GitHub API + PyPI，2027-01-02）

| 库 | 仓库 / 许可 | stars / 最近 push | PyPI 包 / 版本 / Python | 文中说法核证 |
|---|---|---|---|---|
| ecmwf-opendata | `ecmwf/ecmwf-opendata` / Apache-2.0 | 346 / 2026-12-09 | `ecmwf-opendata` 0.3.35（2026-10-16） | 单短横线安装命令属实；免 Key 取 ECMWF 开放数据子集属实 |
| Herbie | `blaylockbk/Herbie` / MIT | 808 / 2027-01-02 | **`herbie-data`** 2027.1.0（2027-01-02，**>=3.11**）；`herbie` 是无关包 | 包名坑属实：`herbie` PyPI 摘要为"central data store for business data in a distributed service architecture"（MIT，>=3.6），与气象毫无关系 |
| xarray | `pydata/xarray` / Apache-2.0 | 4269 / 2027-01-01 | `xarray` 2026.12.0（>=3.12） | 默认不含 GRIB 解码引擎属实；需另配 `cfgrib` 0.9.15.1 + `eccodes` 2.51.0（均 Apache-2.0） |
| earthkit | `ecmwf/earthkit` / Apache-2.0 | 331 / 2026-12-29；**默认分支 `develop`** | `earthkit` 1.0.0（2026-06-29，>=3.10） | 模块化子包属实；README 标注 **Graduated**（ECMWF 软件成熟度） |
| MetPy | `Unidata/MetPy` / BSD-3-Clause | 1468 / 2026-12-28 | `metpy` 1.7.1（2025-08-29，>=3.10） | 全链路 Pint 单位感知属实（依赖含 Pint/Xarray/Scipy/Matplotlib/Pandas，pyproj 可选） |

## 2. 文章未提的一手增量

1. **Herbie v2 已在预览**：README 给出 `pip install "herbie-data[v2,cfgrib]"`，`from herbie.v2 import HRRR`，`HRRR("2026-12-20 12:00", step=6)`，v1 代码继续可用；支持模型含 HRRR/GFS/RAP/GEFS/IFS/AIFS，并有 Zenodo DOI。文章只讲 v1 语法与索引文件按变量局部下载。
2. **ecmwf-opendata 能力比文章更宽**：`model` 支持 `ifs` / `aifs-single` / `aifs-ens`（集合 AI 预报），`resol` 支持 `0p25` 与 `0p1`，`source` 可取 `ecmwf`/`azure`/`aws` 等云端源（azure 会生成 SAS token）；README 明确"**一整天全量数据约 726 GiB**"，建议只按要素/层次/时效子集请求，否则下载整文件再本地过滤更高效。
3. **earthkit 子包不止 4 个**：除文中 `earthkit-data`/`meteo`/`regrid`/`plots`，README 还列 `earthkit-geo`、`earthkit-transforms`、`earthkit-hydro` 等；`pip install earthkit` 可整包装，但文章"按需装子包"的建议仍成立。
4. **Python 版本门槛**：`herbie-data>=3.11`、`xarray>=3.12`、`earthkit`/`metpy>=3.10`，与环境混装风险直接相关（文章建议 Conda/Mamba 独立环境属实有理）。

## 3. 与项目对照

- 项目已有 GRIB2 通道：`RCP-20260927-001`（MRMS QPE，AWS S3 + `cfgrib`/`eccodes` 裁剪 ERCOT）；ECMWF 开放数据已由 `ecmwf/ecmwf-weather-skills` 与实测点序列通道覆盖（`raw/surveys/ecmwf_weather_skills_survey.md`、ERA5 EDR 无 key 验证）。
- 五库均为**通用工具链**，不是新数据源；与项目主线（气象→风光出力→缺口→电价）无新增数据交集，故不进 `kb/examples/datasource_matrix.md`。

## 4. 判定与边界

- **不进矩阵、不抽 kb**：许可、包名、依赖均为可随时核的公开事实，无项目内配对案例；文章所述"单位感知防量纲错"与项目 `MTD-20261205-002`（模块各自正确≠系统正确，接口量纲/时区/聚合口径）同族，属正面印证。
- **可复用要点**：`herbie-data` 按 GRIB2 索引局部下载（只取 2 m 温/10 m 风）对 ERCOT 域拉 HRRR/RAP 有工程价值；`MetPy` 的 Pint 量纲强制可作为项目自写气象计算脚本的防错范式；`ecmwf-opendata` 726 GiB/日与 0.1° 分辨率是评估抓取成本的一手数字。**均未在本机实测运行**（本机此前 pip 索引与 uv 安装受阻）。
- **方法候选**：包名相似但功能无关（`herbie` vs `herbie-data`）、依赖 Python 版本门槛与独立环境、全量数据体量先于请求估算。

## 引用素材

- 公众号：大气翻译官 2027-01-02（mp.weixin.qq.com/s/x2byDlkr-s0U5GiKbCvxOA）
- 一手：`api.github.com/repos/{ecmwf/ecmwf-opendata,blaylockbk/Herbie,pydata/xarray,ecmwf/earthkit,Unidata/MetPy}` 元数据与 README；`pypi.org/pypi/{...}/json` 12 个包名
- 交叉参照：`kb/recipes/RCP-20260927-001.md`、`kb/methods/MTD-20261205-002.md`、`raw/surveys/ecmwf_weather_skills_survey.md`、`raw/surveys/github_weather_agent_skills_batch_audit.md`
