# 彭颢程 · Haocheng Peng

**数据科学 / 数据分析方向** · Monash University 计算机科学（数据科学方向）本科在读
📫 alston.peng@hotmail.com ｜ 📍 深圳 / 上海 / 杭州 ｜ [下载完整作品集 PDF](docs/portfolio-2026-12.pdf)

> 这是我的开源项目总入口。项目按「业务问题 → 数据链路 → 可复现结论」组织，每个仓库都有可运行代码、README 和测试/验收记录。凡涉及业务数据的项目一律使用**合成数据或公开数据集**；量化相关系统**全程零真实下单**，不展示任何虚构收益。

---

## 精选项目

| 项目 | 一句话 | 技术栈 | 链接 |
|---|---|---|---|
| 汉末行伍征战记 | 独立开发并上线的微信小游戏：6 章 2600 关、拖拽合成、成就/每日/周常，含 1600+ 单元测试与无头渲染截图自测 | JavaScript · Canvas 2D · 微信小游戏 | [源码](https://github.com/alstonpeng-cloud/hanmo-xingwu-zhengzhanji) |
| 数值平衡可视化台 | 以游戏源码为唯一数据源，自动生成 160 行兵种全量对照与难度/经济曲线，改一个常量即可看到全量影响 | ECharts · 数据管道 · GitHub Pages | [在线演示](https://alstonpeng-cloud.github.io/game-balance-dashboard/) · [采集端](https://github.com/alstonpeng-cloud/hanmo-balance-viz) |
| CryptoQuant Sim | 零依赖量化回测与 paper 信号模拟系统：结构性防前视、策略实验室、真实行情归档校验，28 项验收 / 208 个测试全绿 | Python 标准库 · 回测引擎 · Web 控制台 | [源码](https://github.com/alstonpeng-cloud/cryptoquant-sim) |
| mini 数据中台 + 测试中台 | 一个 `python run.py` 跑起来的中台模板：分层数仓、质量门禁、元数据血缘、用例调度与 HTML 报告 | Python 标准库 · 数据治理 | [源码](https://github.com/alstonpeng-cloud/mini-middle-platform) |
| 电商用户价值分层 | 从三张原始交易表用纯 SQL 算到 8 类互斥分层与 4 档 ROI 敏感性网格，并用 Python 独立复算 | SQL · CTE · NTILE | [源码](https://github.com/alstonpeng-cloud/ecommerce-rfm-sql) |
| A/B Test Analytics | SQLite 实验分析：ITT、SRM、双比例 z 检验、95% 置信区间、护栏指标与设备分层，CI 校验结果一致性 | SQL · SQLite · Python | [源码](https://github.com/alstonpeng-cloud/ab-test-analytics-sql) |

---

## 项目地图

### 🎮 游戏产品与数据分析
- [hanmo-xingwu-zhengzhanji](https://github.com/alstonpeng-cloud/hanmo-xingwu-zhengzhanji) — 自研微信小游戏（已上线），含玩家行为模拟与留存对照实验
- [game-balance-dashboard](https://github.com/alstonpeng-cloud/game-balance-dashboard) — 数值平衡可视化台（[在线演示](https://alstonpeng-cloud.github.io/game-balance-dashboard/)）
- [hanmo-balance-viz](https://github.com/alstonpeng-cloud/hanmo-balance-viz) — 看板的数据采集端，监听游戏源码实时重算
- [minimal-tower-defense](https://github.com/alstonpeng-cloud/minimal-tower-defense) — 单文件零依赖塔防
- [bug-tide-rts](https://github.com/alstonpeng-cloud/bug-tide-rts) — Canvas RTS demo（寻路 / AI 对战）
- [hongchen-changsheng](https://github.com/alstonpeng-cloud/hongchen-changsheng) — 文字修仙原型（单页 HTML）

### 📈 量化回测与实验统计
- [cryptoquant-sim](https://github.com/alstonpeng-cloud/cryptoquant-sim) — BTC/ETH 15m 回测 + paper 信号模拟，PRD → 开发 → 逐条验收
- [ab-test-analytics-sql](https://github.com/alstonpeng-cloud/ab-test-analytics-sql) — A/B 实验全链路 SQL 分析
- [cha-sales-dashboard](https://github.com/alstonpeng-cloud/cha-sales-dashboard) — 茶息门店销售看板（Flask + MySQL + ECharts）

### 🏗 数据工程 / SQL / 数据中台
- [mini-middle-platform](https://github.com/alstonpeng-cloud/mini-middle-platform) — 零依赖迷你数据中台 + 测试中台模板
- [ecommerce-rfm-sql](https://github.com/alstonpeng-cloud/ecommerce-rfm-sql) — 纯 SQL 的 RFM 分层与策略评估
- [pdtoolkit](https://github.com/alstonpeng-cloud/pdtoolkit) / [pandas-data-toolkit](https://github.com/alstonpeng-cloud/pandas-data-toolkit) — pandas 数据载入、清洗与透视工具箱
- [rfm-segment](https://github.com/alstonpeng-cloud/rfm-segment) — RFM 聚类工具（KMeans、轮廓系数、自动选 K、一键报告）

### 🛠 工具与智能体
- [todo-agent](https://github.com/alstonpeng-cloud/todo-agent) — 中文对话式待办智能体（规则优先，DeepSeek 兜底，含 Docker / CI）
- [img-format-converter](https://github.com/alstonpeng-cloud/img-format-converter) — Pillow 批量图片格式转换 CLI

---

## 工程习惯与数据口径

- **先定口径再写码**：量化平台与数据中台都先有 PRD / 分层设计，再用验收脚本逐条核对；量化平台 28 项检查 / 22 项 P0 全绿，208 个 unittest 全绿。
- **可复现优先**：零第三方依赖的纯标准库实现、固定随机种子、真实行情归档附 SHA-256 校验与 manifest 血缘，结论能被独立复算。
- **防前视与安全边界**：回测用 bar 级 next-open 近似并物理裁剪可见数据；三层安全锁保证不连接交易账户、不读取 API Key、不调用下单接口。
- **不编造业务结果**：合成数据、公开数据集、个人研究性质均在各仓库 README 明确标注；示例收益数字只用于功能验证，不作投资结论。
- **文档即交付物**：PRD / 研究综述 / 使用手册 / 验收报告 / 操作手册随代码同源生成，改定义会触发测试失败，避免文档漂移。

---

*最后更新：2026-12-04 ｜ 16 个项目仓库全部公开，源码与文档可逐项核验*
