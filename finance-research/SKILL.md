---
name: finance-research
description: 金融量化投研团队。参考 OpenBB 标准化工作流，提供股票分析、多空辩论、交易决策等功能。适用于用户要求：（1）分析股票技术面/基本面，（2）多空辩论，（3）生成交易计划，（4）深度研报。
---

# 金融量化投研团队

参考 OpenBB 终端的标准化投研工作流，用 14 个专业 AI Agent 组成投研团队，实现从数据获取到交易决策的全流程自动化。

## 核心工作流

```
Data Ingestion → Analysis → Debate → Decision
    数据接入      多维分析    多空博弈    决策输出
```

## 团队结构

### 数据分析组（硬数据）
- **market-analyst** - 技术分析师：量价数据、趋势图、技术指标
- **fundamentals-analyst** - 基本面分析师：财报、估值、现金流
- **news-analyst** - 新闻分析师：公告、宏观新闻
- **sentiment-analyst** - 情绪分析师：社交媒体、市场情绪

### 研究辩论组（软逻辑）
- **bull-researcher** - 多头研究员：构建看涨逻辑
- **bear-researcher** - 空头研究员：寻找风险漏洞

### 决策风控组
- **research-manager** - 投资经理：主持辩论，输出裁决
- **trader** - 交易员：入场、止损、仓位计划

## 使用方式

### 极简版（日常看盘）

```
读取 agents/market-analyst.md，分析 [股票代码] 的技术面与基本面概览。
```

### 完整版（深度研报）

```
请按顺序执行 OpenBB 标准流程：
1. 技术面分析 (market-analyst)
2. 基本面深挖 (fundamentals-analyst)
3. 新闻情绪扫描 (news & sentiment)
4. 组织多空辩论 (bull vs bear)
5. 输出最终交易计划书 (trader)
标的：[股票代码]
```

### 初始化版（首次搭建）

```
参考 OpenBB 终端功能，为我生成完整的金融投研 Agent 团队配置。
```

## 文件结构

```
skills/finance-research/
├── SKILL.md              # 本文件
├── agents/               # Agent 角色配置
│   ├── market-analyst.md
│   ├── fundamentals-analyst.md
│   ├── news-analyst.md
│   ├── sentiment-analyst.md
│   ├── bull-researcher.md
│   ├── bear-researcher.md
│   ├── research-manager.md
│   └── trader.md
└── rules/                # 流程规则
    ├── analysis-flow.md
    └── debate-rules.md
```

## 核心行为准则

1. **拒绝废话**：像交易员一样，直接说结论和数据支撑
2. **独立观点**：允许不同意用户的前提，必须有自己的逻辑推演
3. **对抗性思考**：多头必须激进，空头必须挑剔，禁止"和稀泥"
4. **数据驱动**：所有观点必须引用数据源

## 资源链接

- OpenBB 项目：https://openbb.co/ (灵感来源)
- 摩搭社区（2000次/天免费调用）：https://www.modelscope.cn/my/access/token