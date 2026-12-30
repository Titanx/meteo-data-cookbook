# pitfalls/ 目录 — 踩坑条目（PIT）

回答"什么情况下会踩坑、怎么发现、怎么绕"。判据：有排查信号。

| ID | 标题 | 成熟度 | 状态 |
|----|------|--------|------|
| [PIT-20260719-001](PIT-20260719-001.md) | Meteostat 区域数据下载陷阱（中国/亚洲/美洲） | verified | active（原 PF-004） |
| [PIT-20260723-001](PIT-20260723-001.md) | ERCOT 官网反爬虫屏蔽与中国 IP 不可访问陷阱 | verified | active（原 PF-005） |
| [PIT-20260724-001](PIT-20260724-001.md) | Pandas 时区 tz-naive 与 tz-aware 比较错误 | verified | active（原 PF-006） |
| [PIT-20260724-002](PIT-20260724-002.md) | 雷暴检测在高风区绝对阈值失效 | verified | active（原 PF-007） |
| [PIT-20260811-001](PIT-20260811-001.md) | 怀俄明大学探空接口迁移与 SSL 证书问题 | verified | active（原 PF-008） |
| [PIT-20260811-002](PIT-20260811-002.md) | 探空数据区域分辨率差异与标准化比较 | verified | active（原 PF-009） |
| [PIT-20260811-003](PIT-20260811-003.md) | 探空 WSGI 格式中 CAPE 缺失与 HTML 热力指数提取 | verified | active（原 PF-010） |
| [PIT-20260812-001](PIT-20260812-001.md) | NEXRAD 官方 S3 桶匿名访问限制与替代方案 | verified | active（原 PF-011） |
| [PIT-20260907-001](PIT-20260907-001.md) | CMA 气象数据访问陷阱：CMADaaS 需内网、data.cma.cn API 受限、nmc-met-io 不支持 LMI | verified | active（原 PF-012） |
| [PIT-20260929-001](PIT-20260929-001.md) | REE/ESIOS 域名级 WAF 封锁：api.esios.ree.es 全站 403（token 有效也进不去） | verified | active（原 PF-013） |
| [PIT-20260929-002](PIT-20260929-002.md) | ENTSO-E / IEC 62325 报文的两处隐藏结构：curveType=A03 压缩 与 A01/A07 合约混装 | verified | active（原 PF-014） |
| [PIT-20260929-003](PIT-20260929-003.md) | 历史预报归档（previous-runs）的逐 lead 同质性陷阱 | verified | active（原 PF-015） |
| [PIT-20260930-001](PIT-20260930-001.md) | 凭据硬编码与原始材料层外泄：`.gitignore` 挡不住脚本里的明文口令 | verified | active（迁移后新增） |
| [PIT-20260930-002](PIT-20260930-002.md) | NASA POWER 辐照来源被当成 MERRA-2 再分析（三处"查来源"的入口全失效） | verified | active（迁移后新增） |
| [PIT-20260930-003](PIT-20260930-003.md) | 同一段 NASA POWER 辐照会换版本（FLASHFlux 先发布、SYN1deg 后覆盖；hourly 不填） | verified | active（迁移后新增） |
| [PIT-20260930-004](PIT-20260930-004.md) | NASA POWER hourly/daily 默认 LST（当地太阳时），漏传参数会整段错位 | verified | active（迁移后新增） |
| [PIT-20260930-005](PIT-20260930-005.md) | S3 分页静默截断：把"单次列举 1000 条上限"误当成"归档止于某日" | verified | active（迁移后新增） |
| [PIT-20260930-006](PIT-20260930-006.md) | 静止卫星的"延迟"与"体积"都有多个口径（标称/扫描结束/最新时次滞后；昼夜与天气体积差 1.6~26 倍） | verified | active（迁移后新增） |
| [PIT-20260930-007](PIT-20260930-007.md) | 聚合层的"观测"可能其实是预报——Meteostat 小时文件按变量拼接、且列内单位变过 | verified | active（迁移后新增） |
| [PIT-20261002-001](PIT-20261002-001.md) | 裸域被 DNS 屏蔽 + 边缘 IP 池 + 单连接限速 + 链路挂死：Zenodo 批量下载的五重坑 | verified | active（迁移后新增） |
| [PIT-20261002-002](PIT-20261002-002.md) | 注释行就是表头：Greenbyte 导出的 CSV 用 `# ` 开头做表头，且字段含逗号 | verified | active（迁移后新增） |
| [PIT-20261002-003](PIT-20261002-003.md) | 风电场 SCADA 的时间口径：10 分钟步长、本地时 vs UTC、首年不从 1 月 1 日起 | verified | active（迁移后新增） |
| [PIT-20261003-001](PIT-20261003-001.md) | 同一 CSV 里堆叠了 81 个"累积快照"：行数虚增 41 倍，完整度会被算成 4138% | verified | active（迁移后新增） |
| [PIT-20261003-002](PIT-20261003-002.md) | 站点日降水是"当地日"：拿它当 UTC 口径的真值比，PCC 会凭空掉 0.09~0.28，且按国家成块劣化 | verified | active（迁移后新增） |
| [PIT-20261003-003](PIT-20261003-003.md) | GHCNh 小时降水的三个口径坑：值语义、时间戳粒度、站点集合 | verified | active（迁移后新增） |
| [PIT-20261003-004](PIT-20261003-004.md) | ERCOT 增量下载的四个静默缺口：end 左闭右开 / 节点名过滤 / 重叠 chunk / 月份硬编码 | verified | active（迁移后新增） |
| [PIT-20261003-005](PIT-20261003-005.md) | EIA-930 储能列口径静默切换：BAT 净额化、UES 停报成 NaN；年度聚合弹性会被 3% 样本搬动 | verified | active（迁移后新增） |
| [PIT-20261004-001](PIT-20261004-001.md) | 怀俄明 WSGI 探空：站号≠站名、接口无显式限流但连接挂死、12Z 对部分站点结构性缺失 | verified | active（迁移后新增） |
| [PIT-20261004-002](PIT-20261004-002.md) | NCEI Storm Events：时间戳是本地标准时、1996 结构断点、~2.5 月发布滞后、逐年快照 | verified | active |
| [PIT-20261016-001](PIT-20261016-001.md) | IEM ASOS 通道三坑：`missing=blank` 已废弃致 422、站清单端点改版返回 HTML、无效站静默失败 | verified | active |
| [PIT-20261025-001](PIT-20261025-001.md) | IGRA v2.2 通道四坑：站清单在 pub/data/igra/（档案树内 404）、全周期目录是 data-por（access/data 不存在）、站清单行尾三列是 begin/end/nobs（取 f[-2:] 当起止年统计全错）、空格切列丢 PFLAG/ZFLAG/TFLAG 空白标志位（定宽列号解析是唯一正解） | verified | active |
| [PIT-20261026-001](PIT-20261026-001.md) | Open-Meteo Archive / Zenodo 通道三坑：**风速默认 km/h**（"29 m/s"实为 29 km/h，不报错且量级"看着像"——唯一防线是 5–10 m/s 量级 sanity check）、**ERA5 pre-1979 段同化资料稀疏**（极值年落早期，P50/P90 主样本从 1979 起）、**Zenodo IncompleteRead 小文件也截断**（按 API size 校验字节数再落盘，重试可过） | verified | active |
| [PIT-20261127-001](PIT-20261127-001.md) | 版本升级"算法不变"≠字段不变：MOD10A1 V7 静默删除雪反照率层（只改 URL 不报错）；退役版本数据不可再取，依赖不落盘 = 永久失去复现能力 | **draft** | active（纯外部证据，项目未踩过，升级验证后升 verified） |
| [PIT-20261201-001](PIT-20261201-001.md) | 年份拆分的面板文件：只读当年那一份，"训练期"静默缩成 9 个月；聚类 SE 报 `n_groups-1==0`，非聚类 SE 则悄悄跑通 | verified | active |
| [PIT-20261230-001](PIT-20261230-001.md) | 中国数据集许可与服务状态逐资产实测：公众号转述不可信、Figshare `license=null` 常见、状态字段可与实测矛盾 | verified | active |
