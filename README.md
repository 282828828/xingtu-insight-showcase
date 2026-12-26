# 星图洞察 Pro（InsightStudio Pro）— 公开作品展示与演示数据集

> **零依赖、免安装、双击即用** 的离线评论分析、高清红绿词云、情感分布与 7 维差评归因分析台，以及配套 **Chrome / Edge Manifest V3** 网页评论表格提取插件。

- **作者**：阳马day（Yang M.）
- **爱发电官方创作者主页**：[https://afdian.com/a/yangmaday](https://afdian.com/a/yangmaday)
- **完整版成品获取**：[https://afdian.com/item/679b180cffb311f183ab52540083324c](https://afdian.com/item/679b180cffb311f183ab52540083324c)
- **海外定制服务（Fiverr）**：[https://www.fiverr.com/yangdayma](https://www.fiverr.com/yangdayma)

---

## ✨ 为什么做这套工具？

在日常帮大学生做论文调研、帮电商运营复盘差评、帮中小商家整理用户反馈时，最常见的痛点是：
1. 不会配置 Python 环境、安装 `jieba` / `wordcloud` 频繁报错；
2. Excel 导出的 CSV 中文编码（GBK / UTF-8）动不动乱码；
3. 商业舆情平台动辄几百上千元/月，而且需要把业务数据上传到第三方云端。

**星图洞察 Pro** 完全纯本地离线运行（Windows / Mac 浏览器双击即开），拖入文件 3 秒生成全套可直接放进 PPT、论文或复盘周报的可视化图表与诊断报告。

---

## 📸 实机运行截图与配套插件

### 1. 星图洞察 Pro 离线分析台（中英双语）
![星图洞察 Pro 实机界面](images/dashboard_cn.png)

### 2. 核心功能亮点
- **智能编码兼容**：自动识别 UTF-8 / GB18030 / GBK，兼容 CSV / TSV / TXT / JSON，告别乱码。
- **高清红绿情感词云（支持 PNG 导出）**：内置中文景区与电商领域词库及停用词过滤，绿色标赞誉、红色标痛点。
- **情感分布与 1~5 星评分结构**：自动综合语义打分与原始星级，计算好评率与差评占比。
- **7 大差评核心痛点自动聚类**：围绕物流包装、品控做工、价格性价比、服务态度、排队拥堵等维度自动归因并一键定位原声评论。
- **声量与好评率趋势 + 交互式检索表**：支持关键词检索、情绪筛选、增强版 CSV 导出以及可打印 HTML 诊断报告。

### 3. 配套 Chrome / Edge 网页评论与表格提取插件（Manifest V3）
| 星图洞察 Pro 离线分析台 | 网页评论与表格一键提取插件 |
| :---: | :---: |
| ![产品主图](images/product_cover.png) | ![插件主图](images/extension_cover.png) |

---

## 📂 本仓库公开内容（演示数据集）

本仓库提供 **3 套合成示例数据集**（位于 [`samples/`](samples/) 目录），可用于测试评论分析、词云统计与情感归因流程：

1. [`samples/jiuzhaigou_reviews_demo.csv`](samples/jiuzhaigou_reviews_demo.csv) — 旅游景区游客评论示例（中文）
2. [`samples/ecommerce_headset_reviews_demo.csv`](samples/ecommerce_headset_reviews_demo.csv) — 电商数码产品评价示例（中文）
3. [`samples/amazon_reviews_sample_en.csv`](samples/amazon_reviews_sample_en.csv) — 跨境电商英文商品评价示例（English）

---

## 🚀 获取完整版与定制支持

- **爱发电官方主页（支持持续更新与月卡会员）**：[https://afdian.com/a/yangmaday](https://afdian.com/a/yangmaday)
- **星图洞察 Pro 单机永久版 & 全能效率套装**：[https://afdian.com/item/679b180cffb311f183ab52540083324c](https://afdian.com/item/679b180cffb311f183ab52540083324c)
- 如需企业级定制（50+ 表格自动合并对账、专属行业词库、定制 Chrome/Edge 自动化扩展），欢迎通过爱发电私信或 Fiverr 联系。

---

## 📄 License

本公开仓库中的示例 CSV 数据集与展示文档采用 [MIT License](LICENSE)。商业完整版离线软件包与配套插件授权详见爱发电官方主页。
