# HERMES 全球合成能源载体运输寻路模型调研（2026-11-19）

> 触发：公众号"能源环境经济文献精读"2026-11-19 Nature Communications 论文解读
> 性质：能源系统论文（氢/PtX 贸易寻路），非气象数据源；价值在**引用的开源数据资源**
> 链路：文章 → Nature DOI / GitHub / GEM 页面溯源

## 1. 论文与溯源

- **Nature Communications 2026**，DOI 10.1038/s41467-026-78710-7：Mapping Future Energy Journeys Through Modeling the Global Transport of Synthetic Energy Carriers（DOI 页 200，标题吻合）
- 一作/通讯 Uwe Langenmayr（KIT IIP 未来能源载体组）
- **代码开源验证**：github.com/ulicious/hermes，GPL-3.0，2026-11-10 仍有 push（活跃）；API 匿名 200

## 2. 论文核心（公众号解读要点）

- HERMES：10883 个候选生产地 × 7 类载体（气/液氢、氨、气/液甲烷、甲醇、费托粗油）× 海运/公路/既有管道改造/新建短管 → 到德国（+中日印美补充）的**最低交付端总供应成本**寻路（混合整数优化 + 迭代分支启发式）
- 关键结论：**成本排序不由风光资源单独决定**——可改造管道接入 > 港口可达 > 内陆陆运；氨是海运优选，甲醇适合远港内陆，DBT/MCH 液态载氢只有免费工艺热才有竞争力；管道改造放开显著改变德国进口格局（欧非管网价值）
- 方法定位：识别"哪些基础设施/技术假设改变成本排序"，不预测真实贸易流

## 3. 论文引用的开源数据资源（对本项目的潜在价值）

| 资源 | 用途（论文中） | 对本项目 |
|---|---|---|
| **Global Energy Monitor（GEM）Gas/Oil Infrastructure Tracker** | 全球天然气/石油管道空间网络 | 管道网络背景数据；**GEM 还有 Global Solar/Wind Power Tracker（电厂级位置+容量+技术类型+投产年份）——可挂气象数据做电站发电模拟基线，价值最高**（项目页 200 已验证，/download-data 页 200，未见注册门槛，下载入口在各 tracker 页 #download 锚点） |
| World Bank Global–International Ports | 国际港口节点 | offshore wind 场景背景 |
| **SeaRoute（searoute-py）** | 港口间可航行海路+距离（开源 Python 包，github.com/genthalili/searoute-py） | 海上运输距离计算（LNG/氨海运成本估算可直接用） |
| Natural Earth | 地理边界/基础地理 | 常识级开源 |
| 文献技术经济参数（2030） | 制氢/合成/裂解/运输成本 | 参考级 |

## 4. 结论

- HERMES 本身：参考级（氢贸易场景与电力气象关联弱）
- **GEM 电力 tracker：已实测（见 §4b）——kb 早在 RCP-20260911-002 就有 CDN 直链管线，本公众号文章调研触发的 Google Sheets 探索全部是死路（但补全了"为什么不用官方通道"的证据链）**

## 4b. GEM 数据下载实测（2026-11-19 补，与 RCP-20260911-002 呼应）

- 官方通道实测死路：官网下载页要邮箱注册；tracker 页的 Google Sheets（docs.google.com/export）国内直连超时 WinError 10060；HuggingFace 镜像搜索超时；gem.wiki 403（Cloudflare，带浏览器 UA 仍拒）；GEM GitHub org 47 个仓库全是 dashboard/地图类，无数据仓库
- 正解（kb 已有）：DigitalOcean Spaces CDN 直链 publicgemdata.nyc3.cdn.digitaloceanspaces.com/Current_maps/integrated-power/{YYYY-MM}-v2/integrated_map_{YYYY-MM}-v2.csv，匿名 gzip
- 2026-11-19 复测：2026-08-v2 仍是最新（09/10/11-v2 均 404）；1.5s 下载 10.7MB gzip→61.5MB；182,668 条电站 31 字段；中国 39,884 条（墨脱/三峡/白鹤滩样本校验正常）
- 结论：电厂级位置+容量底册国内直接可用，与 ERA5/reV CF 交叉的门已通

## 5. 引用素材

- 公众号：mp.weixin.qq.com/s/t4E_oVcetLEGarYtBfrNuA（200，2026-11-19）
- 论文：doi.org/10.1038/s41467-026-78710-7（200）；代码：github.com/ulicious/hermes（200，GPL-3.0）
- GEM：globalenergymonitor.org/projects/global-solar-power-tracker、/global-wind-power-tracker、/global-gas-infrastructure-tracker、/download-data（均 200）
