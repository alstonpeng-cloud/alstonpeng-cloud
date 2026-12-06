# 彭颢程 · Haocheng Peng

**数据科学 / 数据分析方向** · Monash University 计算机科学（数据科学方向）本科在读
📫 alston.peng@hotmail.com ｜ 📍 深圳 / 上海 / 杭州 ｜ [下载完整作品集 PDF](docs/portfolio-2026-12.pdf)

> 这是我的开源项目总入口。我把每个项目都按 **「要解决什么问题 → 我怎么做的 → 可复现的结论 / 口径边界」** 写清楚，而不是只放一个链接。凡涉及业务数据的项目一律使用**合成数据或公开数据集**；量化相关系统**全程零真实下单**，不展示任何虚构收益。

---

## 精选项目（按"问题 → 做法 → 结论"展开）

### 1. 汉末行伍征战记 · 自研微信小游戏与留存分析
[源码](https://github.com/alstonpeng-cloud/hanmo-xingwu-zhengzhanji) · JavaScript / Canvas 2D / 微信小游戏

- **问题**：一款推图小游戏上线后玩家不断流失，但不知道卡在哪一关、为什么；数值调整靠手感，改一处数值几十张表要重算。
- **做法**：独立开发并上线 6 章 2600 关的布阵合成小游戏（拖拽合成、装备 / 赛季 / 战令 / 无双系统）。把玩家行为写成确定性策略模型，用真实战斗内核做 **80 采样点 × 8 随机种子 = 640 组**批量模拟；对"关闭广告收益""一键合成到底"做两组对照实验；配 1633 个单元测试 / 90 断言 / 197 张无头渲染截图自测。
- **结论**：定位到 3 个结构性卡点——关闭广告后卡在 **105 关**、"一键合成"使战力下降 **19%**、英雄战第 30 关对满进度军队 **0%** 通关；按留存影响排序输出 **9 条**改进建议。
- **口径边界**：结论来自配置与战斗内核**仿真**，非真机玩家数据，报告中已明确标注证据类型。

### 2. 汉末数值数据中控平台（可视化台）
[在线看板](https://alstonpeng-cloud.github.io/hanmo-balance-viz/) · [采集端源码](https://github.com/alstonpeng-cloud/hanmo-balance-viz) · ECharts / 数据管道 / GitHub Pages

- **问题**：关卡难度、经济膨胀、玩家花费、兵种数值互相耦合，手工维护 Excel 答案滞后且易漂移（"说明写 +40%、实际 +90%"）。
- **做法**：让采集端直接 `import` 游戏自己的 `config.js / levels.js / power.js / units.js`，用游戏公式算全部派生指标，**游戏源码是唯一数据源**；监听源码变动自动重算并通过 SSE 推送浏览器；前端做六大交互看板，GitHub Pages 静态模式自动回退读取仓库快照。
- **六类曲线**：① 关卡难度生长曲线（六模式全关卡）② 经济膨胀曲线（供给 vs 消耗 + 交叉点）③ **玩家花费曲线**（兵书 / 器械逐级与累计花费）④ **四兵种数值曲线对比**（盾 / 弓 / 枪 / 骑 Lv1-10 战力 / 血 / 攻 / 防 + 四维雷达）⑤ 玩家实力曲线 ⑥ 全兵种战力表（18 兵种）。
- **结论 / 口径**：产出对"全部汇"覆盖率 & 兵书负担关卡数、供给超汇交叉点（轻度 400 关 / 中度 200 关 / 重度 150 关）均由真实公式提取；活跃小时数为行为假设已标注。数据自检 24 项全绿。

### 3. CryptoQuant Sim 量化回测平台
[源码](https://github.com/alstonpeng-cloud/cryptoquant-sim) · Python 标准库 / 回测引擎 / Web 控制台

- **问题**：量化回测最常见的坑是"前视偏差"和"回测漂亮、实盘亏钱"，很多框架让策略不小心看到未来数据或忽略交易约束。
- **做法**：零第三方依赖实现回测引擎（core / data / strategy / engine / cli），用 bar 级 next-open 近似 + 物理裁剪可见数据做**结构性防前视**；Binance 官方行情归档附 SHA-256 校验；PRD 驱动、逐条验收脚本核对；三层安全锁。
- **结论 / 口径**：208 个 unittest 全绿、28 项验收（22 项 P0）全绿；实测 5952 根 15m bar，0 拒绝 / 0 缺口；4 策略 / 6 因子 / 10 系数。**内置数据为合成数据、撮合保真度 `BAR_APPROX`、全程零真实下单，不构成投资结论**。

### 4. mini 数据中台 + 测试中台
[源码](https://github.com/alstonpeng-cloud/mini-middle-platform) · Python 标准库 / 数据治理

- **问题**：小团队做数据项目，重复造轮子——分层数仓、质量门禁、血缘、测试调度每次从头搭。
- **做法**：`python run.py` 一键启动的零依赖模板，把分层数仓（ODS/DWD/DWS）、质量门禁、元数据血缘、用例调度与 HTML 报告串成一条链；`scaffold.py` 换业务只改配置。
- **结论**：1384 行原始订单中 19 行脏数据被 DWD 质量门禁拦下且可追到规则；16 条用例 0.4 秒生成 HTML 报告。

### 5. A/B Test Analytics with SQL
[源码](https://github.com/alstonpeng-cloud/ab-test-analytics-sql) · SQL / SQLite / Python

- **问题**：A/B 实验分析容易犯统计错误——样本比例失衡（SRM）、只看点击率不看护栏、不做分层。
- **做法**：SQLite 实验分析全流程：保留 ITT 分母、SRM 检验、双比例 z 检验、95% 置信区间、护栏指标与设备分层；CI 校验结果一致性。
- **口径**：合成数据声明，零第三方依赖。

### 6. 电商用户价值分层（RFM）
[纯 SQL 版](https://github.com/alstonpeng-cloud/ecommerce-rfm-sql) · [Python 包版](https://github.com/alstonpeng-cloud/rfm-segment) · SQL / CTE / NTILE / KMeans

- **问题**：运营"一刀切"效果差，需要根据用户价值差异化对待，但数据分散在三张原始交易表里。
- **做法**：从三张原始表算起（非现成宽表），用 SQL 清洗去重、NTILE(5) 五分位打 R/F/M 分，分成 **8 类互斥**人群；4 档 ROI 敏感性网格比较 2 种策略；Python 独立复算校验；另一版用 KMeans + 轮廓系数自动选 K。
- **结论**：8 类分层的投入产出在 4 档假设下均可复算，复算脚本与合成数据一条命令重建，代码开源。

---

## 其他项目（逐一说明）

### 🎮 游戏产品与数据分析
- [game-balance-dashboard](https://github.com/alstonpeng-cloud/game-balance-dashboard) — 数值平衡可视化**在线演示站**（[在线演示](https://alstonpeng-cloud.github.io/game-balance-dashboard/)），单文件零依赖，含 18 兵种全量对照与 19 项交叉校验。
- [minimal-tower-defense](https://github.com/alstonpeng-cloud/minimal-tower-defense) — 极简塔防 demo：单文件 HTML 零依赖，验证纯前端游戏循环与数值平衡。
- [bug-tide-rts](https://github.com/alstonpeng-cloud/bug-tide-rts) — Canvas RTS demo：生物质资源采集 / 寻路 / AI 对战，练复杂状态与实时渲染。
- [hongchen-changsheng](https://github.com/alstonpeng-cloud/hongchen-changsheng) — 文字修仙原型：单页 HTML，可接 DeepSeek 做剧情生成。

### 📈 数据看板与实验统计
- [cha-sales-dashboard](https://github.com/alstonpeng-cloud/cha-sales-dashboard) — 茶息门店销售分析：Flask + MySQL + ECharts 完整数据链路，按城市 / 门店 / 产品 / 时段多维下钻。

### 🏗 数据工程 / SQL / 工具箱
- [rfm-segment](https://github.com/alstonpeng-cloud/rfm-segment) — RFM 聚类工具：KMeans、轮廓系数、自动选 K、智能业务命名、一键报告。
- [pdtoolkit](https://github.com/alstonpeng-cloud/pdtoolkit) — pandas 数据处理工具箱：清洗 / 透视 / 分组 / 时间序列。
- [pandas-data-toolkit](https://github.com/alstonpeng-cloud/pandas-data-toolkit) — MIT 开源：csv/xlsx/parquet 载入、类型推断、抽样与内存保护，缺失值填充 / 去重 / IQR/Z-score 异常值处理与结构化清洗日志。
- [img-format-converter](https://github.com/alstonpeng-cloud/img-format-converter) — Pillow 批量图片格式转换与缩放 CLI，支持 PNG/JPEG/WebP/BMP/GIF/TIFF/ICO。

### 🤖 智能体
- [todo-agent](https://github.com/alstonpeng-cloud/todo-agent) — 中文对话式待办智能体：规则优先、DeepSeek 兜底，含 Docker / CI，验证"确定性逻辑 + LLM 兜底"的稳健架构。

### 📁 本地未开源项目（简历可引用，不附仓库链接）
- **Kaggle 信用卡欺诈检测**：4 个 notebook（基线 / 特征工程 / 融合 / 提交）。欺诈样本仅占 1.7%，5 折分层交叉验证，对比 LightGBM / XGBoost / CatBoost 后采用 CatBoost，OOF AUC 0.947；三类新特征增益仅 +0.0009，判断投入产出不划算后停止；头部方案 122 模型 OOF 池迁移后部分阈值失效，未照搬。
- **Citi Bike 共享单车调度分析**：MySQL 建库 + SQL 分析，研究站点供需与再平衡。

---

## 工程习惯与数据口径

- **先定口径再写码**：量化平台与数据中台都先有 PRD / 分层设计，再用验收脚本逐条核对；量化平台 28 项检查 / 22 项 P0 全绿，208 个 unittest 全绿。
- **单一数据源，文档同源**：数据中控平台直接读游戏公式，不复制数值；PRD / 研究综述 / 使用手册 / 验收报告随代码同源生成，改定义会触发测试失败，避免文档漂移。
- **可复现优先**：零第三方依赖的纯标准库实现、固定随机种子、真实行情归档附 SHA-256 校验与 manifest 血缘，结论能被独立复算。
- **防前视与安全边界**：回测用 bar 级 next-open 近似并物理裁剪可见数据；三层安全锁保证不连接交易账户、不读取 API Key、不调用下单接口。
- **不编造业务结果**：合成数据、公开数据集、仿真结论均在各仓库 README 明确标注；示例收益数字只用于功能验证，不作投资结论。

---

*最后更新：2026-12-06 ｜ 16 个公开项目仓库 + 2 个本地项目全部按"问题 → 做法 → 结论"说明 ｜ 在线看板：hanmo-balance-viz / game-balance-dashboard*
