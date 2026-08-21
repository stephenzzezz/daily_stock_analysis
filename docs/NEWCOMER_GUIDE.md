# 新人上手指南（Repository Onboarding）

本文面向第一次接触 `daily_stock_analysis` 的开发者，帮助你快速理解项目结构、关键链路和学习路径。

## 1. 项目是做什么的

这是一个面向 A 股 / 港股 / 美股的智能分析系统：

- 通过多个行情源获取数据（含失败自动切换）
- 结合技术面、新闻情报和 LLM 生成分析结论
- 支持 CLI、API、Web UI、Bot 多入口
- 支持历史记录、回测、任务队列、Agent 策略问答

建议先把它理解成：**“同一条分析内核 + 多个调用入口”**。

## 2. 目录速览（先建立地图）

- `main.py`：CLI 主入口，参数解析与调度。  
- `api/`：FastAPI 后端（REST API + 中间件 + schema）。  
- `src/core/`：核心流程（pipeline、交易日、复盘、回测等）。  
- `src/services/`：服务层（给 API/Web 调用）。  
- `src/repositories/`：数据访问层。  
- `src/storage.py`：ORM 模型与数据库管理。  
- `data_provider/`：各数据源 Fetcher 与统一管理器。  
- `bot/`：机器人平台接入、命令分发与命令实现。  
- `src/agent/`：Agent 执行器、工具注册、策略技能（YAML）。  
- `strategies/`：内置交易策略。  
- `tests/`：pytest 测试。  
- `docs/`：用户文档、部署、FAQ、CHANGELOG。

## 3. 系统主链路（最重要）

以“分析一只股票”为例：

1. 入口触发（CLI/API/Web/Bot）
2. 进入 `StockAnalysisPipeline`
3. `DataFetcherManager` 获取历史/实时/筹码数据（含容错）
4. `StockTrendAnalyzer` 做技术面趋势分析
5. `SearchService` 做新闻/情报检索（可配置时效）
6. `GeminiAnalyzer` 或 Agent 分析器汇总生成报告
7. `storage` 持久化分析历史、新闻、上下文
8. `NotificationService` 将结果推送到渠道

掌握这条链路后，再看任意入口代码都会轻松很多。

## 4. 新人必须先读的文件（建议顺序）

1. `README.md`（能力边界、启动方式）
2. `main.py`（参数和运行模式）
3. `src/config.py`（所有可配项与默认值）
4. `src/core/pipeline.py`（端到端核心编排）
5. `data_provider/base.py`（数据源抽象与自动切换）
6. `src/analyzer.py`（LLM 输出结构）
7. `src/storage.py`（数据库模型与读写）
8. `api/app.py` + `api/v1/router.py`（HTTP 对外能力）
9. `src/agent/factory.py` + `src/agent/tools/*`（策略问答扩展）

## 5. 关键概念（高频会用到）

- **Config 单例**：所有入口都依赖统一配置对象。  
- **Pipeline 中央编排**：避免业务逻辑散在入口层。  
- **多数据源容错**：一个源失败可自动切到下一个。  
- **ReportType**：同一分析结果可输出 simple/full。  
- **query_id**：串联新闻、分析、历史的链路主键。  
- **Agent skills**：策略能力由 YAML 与工具链组合扩展。

## 6. 开发与排查建议

- 优先使用最小链路复现：先 `main.py --stocks 600519 --no-market-review`。
- 遇到问题优先看：`logs/`、`query_id`、对应 `analysis_history` 记录。
- 新功能尽量加在服务层/核心层，不要直接堆在入口。
- 修改配置相关逻辑时，务必核对 `.env.example` 与文档。
- 涉及接口或行为变化时，同步更新 README 和 CHANGELOG。

## 7. 新人 2 周学习路径（建议）

### 第 1-2 天：跑通系统
- 本地安装依赖，配置 `.env`
- 运行一次 CLI 分析
- 打开 API 文档验证关键接口

### 第 3-5 天：理解主流程
- 通读 `pipeline.py` + `analyzer.py` + `storage.py`
- 手动画一张“输入 -> 分析 -> 存储 -> 推送”流程图

### 第 6-8 天：扩展能力
- 选一个数据源 fetcher 阅读并调试
- 增加一个小的格式化/校验逻辑并补测试

### 第 9-12 天：面向业务迭代
- 跟一条 Issue 做端到端修复（含回归验证）
- 学会在 API/Web/Bot 任一入口复用同一服务层

### 第 13-14 天：尝试 Agent
- 阅读 `src/agent/factory.py` 与 `strategies/*.yaml`
- 新增一个策略并在接口层验证生效

## 8. 给新人最实用的三条建议

1. **先看调用链，不要先看细节实现**。先搞清“谁调谁”。
2. **优先记住数据结构而不是函数名**。尤其是 `AnalysisResult`、历史表结构。
3. **每次改动都能被验证**。至少做到语法检查 + 最小路径测试。
