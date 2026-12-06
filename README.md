<div align="center">
  <img src="assets/banner.svg" alt="PENG HAOCHENG · 数据科学 / 数据分析" width="100%">
</div>

<p align="center">
  <a href="#-精选项目"><b>精选项目</b></a> &nbsp;·&nbsp;
  <a href="#-项目地图"><b>项目地图</b></a> &nbsp;·&nbsp;
  <a href="#-工程习惯与数据口径"><b>工程习惯</b></a> &nbsp;·&nbsp;
  <a href="docs/portfolio-2026-12.pdf"><b>作品集 PDF</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=3776AB" alt="Python">
  <img src="https://img.shields.io/badge/SQL-161b22?style=flat-square&logo=mysql&logoColor=4479A1" alt="SQL">
  <img src="https://img.shields.io/badge/JavaScript-161b22?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript">
  <img src="https://img.shields.io/badge/pandas-161b22?style=flat-square&logo=pandas&logoColor=E70488" alt="pandas">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flask-161b22?style=flat-square&logo=flask&logoColor=FFFFFF" alt="Flask">
  <img src="https://img.shields.io/badge/ECharts-161b22?style=flat-square&logo=apacheecharts&logoColor=E43961" alt="ECharts">
  <img src="https://img.shields.io/badge/SQLite-161b22?style=flat-square&logo=sqlite&logoColor=7FB9D9" alt="SQLite">
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker">
  <img src="https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=F05032" alt="Git">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/公开仓库-17-22D3EE?style=flat-square" alt="repos">
  <img src="https://img.shields.io/badge/单元测试-1600%2B-6366F1?style=flat-square" alt="tests">
  <img src="https://img.shields.io/badge/量化验收-28%20项-4F46E5?style=flat-square" alt="acceptance">
  <img src="https://img.shields.io/badge/求职方向-数据分析%20%2F%20商业分析-A855F7?style=flat-square" alt="target">
</p>

---

## 👋 关于我

数据科学 / 数据分析方向，Monash University 计算机科学（数据科学方向）本科在读。

📫 [alston.peng@hotmail.com](mailto:alston.peng@hotmail.com) ｜ 📍 深圳 / 上海 / 杭州 ｜ 📄 [完整作品集 PDF](docs/portfolio-2026-12.pdf)

> 这是我的开源项目总入口。项目按「业务问题 → 数据链路 → 可复现结论」组织，每个仓库都有可运行代码、README 和测试/验收记录。凡涉及业务数据的项目一律使用**合成数据或公开数据集**；量化相关系统**全程零真实下单**，不展示任何虚构收益。

<table>
<tr>
<td width="50%" valign="top">

**🔭 现在在做**
用数据科学解决具体问题：SQL 拆 RFM、A/B 检验、回测防前视、中台模板化，都做到能一键跑通、能被别人复算。

</td>
<td width="50%" valign="top">

**🎯 在找什么**
数据分析 / 商业分析方向的实习机会。习惯先定口径、再写代码、最后逐条验收。

</td>
</tr>
</table>

---

## 🚀 精选项目

### 🎮 [汉末行伍征战记](https://github.com/alstonpeng-cloud/hanmo-xingwu-zhengzhanji)
独立开发并上线的微信小游戏：6 章 2600 关、拖拽合成、成就 / 每日 / 周常，含 1600+ 单元测试与无头渲染截图自测。

<details>
<summary><b>问题 → 做法 → 结论</b></summary>

- **问题**：推图游戏上线后玩家不断流失，却不知道卡在哪一关、为什么；数值调整靠手感。
- **做法**：把玩家行为写成确定性策略，用真实战斗内核做 80 采样点 × 8 随机种子 = **640 组**模拟；对"关闭广告收益""一键合成到底"做两组对照；配 1633 单元测试 / 90 断言 / 197 张无头渲染截图自测。
- **结论**：定位 3 个结构性卡点——关广告后卡在 **105 关**、"一键合成"战力降 **19%**、英雄战第 30 关 0% 通关；按影响排序输出 **9 条**建议。结论来自**仿真**，非真机玩家数据，已标注证据类型。

</details>

`JavaScript` `Canvas 2D` `微信小游戏`

### 📊 [汉末数值数据中控平台](https://alstonpeng-cloud.github.io/hanmo-balance-viz/)
以游戏源码为唯一数据源的六大交互看板：① 关卡难度生长曲线 ② 经济膨胀曲线 ③ 玩家花费曲线 ④ 盾/弓/枪/骑四兵种数值曲线对比 ⑤ 玩家实力曲线 ⑥ 全兵种战力表。改一个常量即可看到全量影响。
[新看板在线](https://alstonpeng-cloud.github.io/hanmo-balance-viz/) · [旧演示站](https://alstonpeng-cloud.github.io/game-balance-dashboard/) · [采集端源码](https://github.com/alstonpeng-cloud/hanmo-balance-viz)

<details>
<summary><b>问题 → 做法 → 结论</b></summary>

- **问题**：关卡难度、经济膨胀、玩家花费、兵种数值互相耦合，手工维护 Excel 答案滞后且易漂移（"说明写 +40%、实际 +90%"）。
- **做法**：采集端直接 `import` 游戏自己的 `config.js / levels.js / power.js / units.js`，用游戏公式算全部派生指标，源码是唯一数据源；监听源码变动自动重算并通过 SSE 推送浏览器。
- **结论**：供给超汇交叉点轻度 400 关 / 中度 200 关 / 重度 150 关；四兵种血攻防与战力 Lv1-10 曲线、兵书器械逐级与累计花费曲线均由真实配置提取；数据自检 24 项全绿。活跃小时数为行为假设已标注。

</details>

`ECharts` `数据管道` `GitHub Pages`

### 📈 [CryptoQuant Sim](https://github.com/alstonpeng-cloud/cryptoquant-sim)
零依赖量化回测与 paper 信号模拟系统：结构性防前视、策略实验室、真实行情归档校验，28 项验收 / 208 个测试全绿。

<details>
<summary><b>问题 → 做法 → 结论</b></summary>

- **问题**：量化回测常见坑是"前视偏差"和"回测漂亮、实盘亏钱"——策略不小心看到未来数据或忽略交易约束。
- **做法**：零第三方依赖实现回测引擎，用 bar 级 next-open 近似 + 物理裁剪可见数据做**结构性防前视**；Binance 官方行情归档附 SHA-256 校验；PRD 驱动、逐条验收脚本核对；三层安全锁。
- **结论 / 口径**：208 unittest 全绿、28 项验收（22 P0）全绿；实测 5952 根 15m bar、0 拒绝 / 0 缺口。**合成数据、`BAR_APPROX` 撮合、全程零真实下单，不构成投资结论**。

</details>

`Python 标准库` `回测引擎` `Web 控制台`

### 🏗 [mini 数据中台 + 测试中台](https://github.com/alstonpeng-cloud/mini-middle-platform)
一个 `python run.py` 跑起来的中台模板：分层数仓、质量门禁、元数据血缘、用例调度与 HTML 报告。

<details>
<summary><b>问题 → 做法 → 结论</b></summary>

- **问题**：小团队做数据项目重复造轮子——分层数仓、质量门禁、血缘、测试调度每次从头搭。
- **做法**：零依赖模板把 ODS/DWD/DWS 分层、质量门禁、元数据血缘、用例调度与 HTML 报告串成一条链；`scaffold.py` 换业务只改配置。
- **结论**：1384 行原始订单中 19 行脏数据被 DWD 质量门禁拦下且可追到规则；16 条用例 0.4 秒生成 HTML 报告。

</details>

`Python 标准库` `数据治理`

### 🧩 [电商用户价值分层](https://github.com/alstonpeng-cloud/ecommerce-rfm-sql)
从三张原始交易表用纯 SQL 算到 8 类互斥分层与 4 档 ROI 敏感性网格，并用 Python 独立复算。[Python 包版](https://github.com/alstonpeng-cloud/rfm-segment)

<details>
<summary><b>问题 → 做法 → 结论</b></summary>

- **问题**：运营"一刀切"效果差，需根据用户价值差异化对待，但数据分散在三张原始交易表里。
- **做法**：从三张原始表算起（非现成宽表），SQL 清洗去重、NTILE(5) 五分位打 R/F/M 分，分成 **8 类互斥**人群；4 档 ROI 敏感性网格比较 2 种策略；Python 独立复算；另一版用 KMeans + 轮廓系数自动选 K。
- **结论**：8 类分层的投入产出在 4 档假设下均可复算，复算脚本与合成数据一条命令重建，代码开源。

</details>

`SQL` `CTE` `NTILE`

### 🧪 [A/B Test Analytics](https://github.com/alstonpeng-cloud/ab-test-analytics-sql)
SQLite 实验分析：ITT、SRM、双比例 z 检验、95% 置信区间、护栏指标与设备分层，CI 校验结果一致性。

<details>
<summary><b>问题 → 做法 → 结论</b></summary>

- **问题**：A/B 实验分析容易犯统计错误——样本比例失衡（SRM）、只看点击率忽略护栏、不做分层。
- **做法**：SQLite 全流程保留 ITT 分母、SRM 检验、双比例 z 检验、95% 置信区间、护栏指标与设备分层；CI 校验结果一致性。
- **口径**：合成数据声明，零第三方依赖。

</details>

`SQL` `SQLite` `Python`

---

## 🗺 项目地图

<details open>
<summary><b>🎮 游戏产品与数据分析</b></summary>

- [hanmo-xingwu-zhengzhanji](https://github.com/alstonpeng-cloud/hanmo-xingwu-zhengzhanji) — 自研微信小游戏（已上线）。用确定性玩家模型 + 真实战斗内核做 640 组对照实验定位留存卡点，配 1633 单元测试与无头截图自测
- [hanmo-balance-viz](https://github.com/alstonpeng-cloud/hanmo-balance-viz) — 数值数据中控平台采集端。直接 import 游戏公式模块产出六类看板，监听源码变动 SSE 实时刷新（[在线看板](https://alstonpeng-cloud.github.io/hanmo-balance-viz/)）
- [game-balance-dashboard](https://github.com/alstonpeng-cloud/game-balance-dashboard) — 早期数值平衡可视化台（[在线演示](https://alstonpeng-cloud.github.io/game-balance-dashboard/)），单文件零依赖，18 兵种全量对照 + 19 项交叉校验
- [minimal-tower-defense](https://github.com/alstonpeng-cloud/minimal-tower-defense) — 极简塔防 demo：单文件 HTML 零依赖，验证纯前端游戏循环与数值平衡
- [bug-tide-rts](https://github.com/alstonpeng-cloud/bug-tide-rts) — Canvas RTS demo：生物质资源采集 / 寻路 / AI 对战，练复杂状态与实时渲染
- [hongchen-changsheng](https://github.com/alstonpeng-cloud/hongchen-changsheng) — 文字修仙原型：单页 HTML，可接 DeepSeek 做剧情生成

</details>

<details open>
<summary><b>📈 量化回测与实验统计</b></summary>

- [cryptoquant-sim](https://github.com/alstonpeng-cloud/cryptoquant-sim) — BTC/ETH 15m 回测 + paper 信号模拟，PRD → 开发 → 逐条验收，28 项验收 / 208 测试全绿
- [ab-test-analytics-sql](https://github.com/alstonpeng-cloud/ab-test-analytics-sql) — A/B 实验全链路 SQL 分析（ITT / SRM / z 检验 / CI / 护栏 / 分层）
- [cha-sales-dashboard](https://github.com/alstonpeng-cloud/cha-sales-dashboard) — 茶息门店销售看板：Flask + MySQL + ECharts 完整数据链路，按城市 / 门店 / 产品 / 时段多维下钻

</details>

<details open>
<summary><b>🏗 数据工程 / SQL / 数据中台</b></summary>

- [mini-middle-platform](https://github.com/alstonpeng-cloud/mini-middle-platform) — 零依赖迷你数据中台 + 测试中台模板：分层数仓 / 质量门禁 / 血缘 / 用例调度 / HTML 报告
- [ecommerce-rfm-sql](https://github.com/alstonpeng-cloud/ecommerce-rfm-sql) — 纯 SQL 的 RFM 分层与策略评估：三表起算 / NTILE 五分位 / 8 类互斥 / 4 档 ROI
- [rfm-segment](https://github.com/alstonpeng-cloud/rfm-segment) — RFM 聚类工具：KMeans、轮廓系数、自动选 K、智能业务命名、一键报告
- [pdtoolkit](https://github.com/alstonpeng-cloud/pdtoolkit) — pandas 数据处理工具箱：清洗 / 透视 / 分组 / 时间序列
- [pandas-data-toolkit](https://github.com/alstonpeng-cloud/pandas-data-toolkit) — MIT 开源：csv/xlsx/parquet 载入、类型推断、内存保护、缺失值 / 去重 / IQR/Z-score 异常值处理与结构化清洗日志

</details>

<details open>
<summary><b>🛠 工具与智能体</b></summary>

- [todo-agent](https://github.com/alstonpeng-cloud/todo-agent) — 中文对话式待办智能体：规则优先、DeepSeek 兜底，含 Docker / CI，验证"确定性逻辑 + LLM 兜底"的稳健架构
- [img-format-converter](https://github.com/alstonpeng-cloud/img-format-converter) — Pillow 批量图片格式转换与缩放 CLI，支持 PNG/JPEG/WebP/BMP/GIF/TIFF/ICO

</details>

<details open>
<summary><b>📁 本地未开源项目（简历可引用，不附仓库链接）</b></summary>

- **Kaggle 信用卡欺诈检测** — 4 个 notebook（基线 / 特征工程 / 融合 / 提交）。欺诈占 1.7%，5 折分层交叉验证，对比 3 种模型后采用 CatBoost，OOF AUC 0.947；新特征增益仅 +0.0009 即停止；头部方案 122 模型 OOF 池迁移后部分阈值失效，未照搬。
- **Citi Bike 共享单车调度分析** — MySQL 建库 + SQL 分析，研究站点供需与再平衡。

</details>

---

## 🧭 工程习惯与数据口径

- **先定口径再写码** —— 量化平台与数据中台都先有 PRD / 分层设计，再用验收脚本逐条核对；量化平台 28 项检查 / 22 项 P0 全绿，208 个 unittest 全绿。
- **可复现优先** —— 零第三方依赖的纯标准库实现、固定随机种子、真实行情归档附 SHA-256 校验与 manifest 血缘，结论能被独立复算。
- **防前视与安全边界** —— 回测用 bar 级 next-open 近似并物理裁剪可见数据；三层安全锁保证不连接交易账户、不读取 API Key、不调用下单接口。
- **不编造业务结果** —— 合成数据、公开数据集、个人研究性质均在各仓库 README 明确标注；示例收益数字只用于功能验证，不作投资结论。
- **文档即交付物** —— PRD / 研究综述 / 使用手册 / 验收报告 / 操作手册随代码同源生成，改定义会触发测试失败，避免文档漂移。

---

<p align="center">
  <sub>📫 <a href="mailto:alston.peng@hotmail.com">alston.peng@hotmail.com</a> &nbsp;·&nbsp; 16 个项目仓库全部公开，源码与文档可逐项核验</sub>
  <br>
  <sub>最后更新：2026-12-06</sub>
</p>
