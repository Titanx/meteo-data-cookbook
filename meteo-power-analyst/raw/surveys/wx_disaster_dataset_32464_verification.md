# 公众号"2000-2024 全球 32464 条灾害事件数据集"溯源核验（水经注GIS）

**调研日期**: 2026-10-30
**来源**: 微信文章 https://mp.weixin.qq.com/s/yIp9K_MKN46usyVuQvIQGg（水经注GIS 公众号，主体为"水经微图"软件推广）
**声称的数据**: 2000–2024 全球 32464 条自然灾害事件（洪水/风暴/泥石流/滑坡/野火/地震/极端高温/干旱），CSV+SHP 双格式，字段含唯一编号、起止时间、类型/子类、国家、经纬度、受灾人口、死亡、经济损失
**判定**: **低相关，不采用——引用 DOI 无效、原始出处不可溯、获取渠道是公众号引流**

## 溯源核验实录（2026-10-30 实测）

1. **引用 DOI 无效**：文章引用行是 "Author.(202X).2000-2024GlobalNaturalDisasterEventsDataset(Version1)[Dataset].Zenodo. https://doi.org/10.5281/zenodo.16837695"——"Author.(202X)" 是模板占位符，明显没填真作者。DataCite API 实测该 DOI 实际指向 **"MERGE Essential PROOF OF CONCEPT Datasets"（MERGE Consortium, 2025）**，与灾害数据无关。引用是编造或抄错。
2. **DataCite 全库反查无果**：按标题 "Global Natural Disaster" / "32464" / "disaster events"+Zenodo 多组查询，找不到任何匹配的 2025 年灾害事件数据集。
3. **Zenodo 本站被 WAF 拦**：本机网络对 zenodo.org API 与 HTML 页均返回 403（带 UA+Referer 也不行），无法直接搜站内。此前项目经验（TyphoonSat、La Haute Borne）Zenodo 一直是通的——本次 403 是 WAF 拦截而非数据集不存在，但结合 1、2，该数据集在 Zenodo 的可信存在性已无法证实。
4. **字段指纹指向 EM-DAT**：唯一编号/起止时间/类型/子类/国家/经纬度/受灾人口/死亡/经济损失——与 EM-DAT（CRED）导出列一一对应。但 EM-DAT 2000–2024 年自然灾害事件量级约 1 万条上下，32464 明显偏大（约 3 倍），可能是多源拼接、含技术灾害、或一事件多行，无清洗说明无法判断。

## 数据质量与来源风险

- 唯一获取渠道：关注公众号回复领取 / 进群找"人工客服"——典型引流再分发，无原始出处、无版本、无清洗脚本
- 文章自述卖点"很多公开灾害数据库只有文本记录缺少经纬度，本数据集已完成地理配准"——暗示是对某文本库（大概率 EM-DAT 或 GDACS 类）做的地理编码再加工，加工质量未知
- 文章正确自我限定："不适合工程级灾害精准建模，部分历史灾害统计数据为公开估算值"

## 对本项目（ERCOT 气象×电力线）的价值评估

**不采用**，替代路径已全覆盖：

1. **ERCOT/CONUS 强对流域**：已有 NCEI Storm Events（县级精度、LST 时间戳、1996 起，四坑已入 kb PIT-20261004-002）——质量、分辨率、可溯源全面碾压这个无出处的再分发包
2. **全球灾害叙事/投资披露**：已有 IGCC（IPCC AR6 指标）；真需全球事件库应走 EM-DAT 官方（学术免费注册）或 **GDIS**（Rosvold & Buhaug 2021, Scientific Data, 1960–2018 地理编码版 39,953 条，EM-DAT 子集，出处干净）——若未来做全球灾害×电网资产交叉分析，GDIS 是首选而不是这类公众号包
3. **方法论教训**（并入既有 provenance 纪律，不新开 kb 条目）：公众号 GIS 数据帖的三步核验——①引用 DOI 用 DataCite API 反查（Zenodo 被墙时唯一元数据通道，api.datacite.org 本机可达）②字段指纹比对已知官方库 ③获取渠道若只有"关注领取"则默认为再分发加工品。本次三步全部亮红灯。

## 参考

- 文中引用的（无效）DOI: 10.5281/zenodo.16837695 → 实际为 MERGE Consortium 无关数据集（DataCite 实测）
- EM-DAT: https://www.emdat.be（需学术注册）
- GDIS: Rosvold & Buhaug, "GDIS, a global dataset of geocoded disaster locations", Scientific Data 8:61 (2021)
- 相关 kb: PIT-20260930-002（来源归因）、PIT-20261004-002（Storm Events 四坑）、PIT-20261002-001（Zenodo 五坑）
