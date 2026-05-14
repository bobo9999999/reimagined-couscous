# 🔧 工具与数据源

> 交易基础设施——API配置、数据源、自动化脚本，换平台时第一个迁移的。

## 子目录

| 目录 | 用途 |
|------|------|
| `broker-api/` | 券商API配置与文档（富途OpenD、老虎API等） |
| `data-sources/` | 数据源说明与配置（westock-data、CBOE、Nasdaq等） |
| `automation-scripts/` | 自动化脚本（持仓抓取、期权链查询、报告生成） |
| `environment-config/` | 环境配置（Python依赖、Docker、定时任务） |

## 当前数据源优先级
1. 实时价格（westock-data）
2. 期权链（CBOE直接抓取）
3. IV数据（计算或CBOE）
4. 资金流向（westock-data）
5. 技术指标（westock-data）
6. 基本面数据（westock-data）

## 当前自动化任务
| 任务 | 时间 | 说明 |
|------|------|------|
| 持仓数据收集 | 每日08:00 | 收集最新持仓 |
| 持仓分析报告 | 每日21:25 | 美股开盘前5分钟 |
| 期权知识自主学习 | 每日02:00 | 按主题轮换 |

## 已知数据盲区
- westock-data对小盘美股（如ATEX）支持有限 → Nasdaq API fallback
- Yahoo Finance / MarketWatch 不可用
