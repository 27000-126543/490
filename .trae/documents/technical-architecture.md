## 1. 架构设计

```mermaid
flowchart TB
    "Frontend (React + Vite + Tailwind)" --> "State Management (Zustand)"
    "State Management (Zustand)" --> "Financial Calculator Engine"
    "State Management (Zustand)" --> "Local Storage (localStorage)"
    "Frontend (React + Vite + Tailwind)" --> "Chart Library (Recharts)"
    "Frontend (React + Vite + Tailwind)" --> "PDF Generator (jspdf + html2canvas)"
```

纯前端架构，所有数据存储在浏览器 localStorage 中，财务计算在前端完成，无后端依赖。

## 2. 技术说明

- 前端框架：React@18 + TypeScript
- 构建工具：Vite
- 样式方案：Tailwind CSS@3
- 状态管理：Zustand
- 路由：react-router-dom@6
- 图表库：Recharts
- PDF导出：jspdf + html2canvas
- 图标：lucide-react
- 初始化工具：vite-init
- 后端：无（纯前端，数据持久化使用 localStorage）

## 3. 路由定义

| 路由 | 用途 |
|------|------|
| / | 仪表盘首页 - 净资产概览、目标进度、消费快照、预警提醒 |
| /goals | 财务目标管理 - 目标列表、新建/编辑、进度详情 |
| /simulation | 情景模拟 - 参数调节、新旧方案对比、影响分析 |
| /risk-assessment | 风险测评与资产配置 - 问卷、配置推荐、季度建议 |
| /reports | 财务报告 - 月度报告查看、PDF导出 |

## 4. 核心数据模型

### 4.1 数据模型定义

```mermaid
erDiagram
    "User" ||--o{ "Goal" : "has"
    "User" ||--|| "FinancialProfile" : "has"
    "User" ||--|| "RiskAssessment" : "has"
    "User" ||--o{ "MonthlyReport" : "has"
    "Goal" {
        "string id PK"
        "string name"
        "string type"
        "number targetAmount"
        "date targetDate"
        "number currentSaved"
        "number monthlyContribution"
        "number inflationRate"
        "number expectedReturn"
    }
    "FinancialProfile" {
        "string id PK"
        "number totalAssets"
        "number totalLiabilities"
        "number monthlyIncome"
        "number monthlyExpense"
        "number savingsRate"
        "object assetBreakdown"
    }
    "RiskAssessment" {
        "string id PK"
        "number score"
        "string riskLevel"
        "object allocation"
        "date assessedAt"
        "object quarterlyAdvice"
    }
    "MonthlyReport" {
        "string id PK"
        "string month"
        "number netWorth"
        "number goalCompletionRate"
        "object spendingStructure"
        "number budgetDeviation"
        "object alerts"
    }
```

### 4.2 数据定义

使用 Zustand + localStorage 持久化，数据结构以 TypeScript 接口定义：

- **Goal**: 目标类型(购房/教育/退休/其他)、目标金额、目标日期、当前储蓄额、月缴额、通胀率、预期回报率
- **FinancialProfile**: 总资产、总负债、月收入、月支出、储蓄率、资产细分(存款/投资/房产/其他)
- **RiskAssessment**: 问卷得分、风险等级(保守/稳健/平衡/积极/激进)、股债现金配置比例、评估日期、季度建议
- **MonthlyReport**: 月份、净资产、目标完成率、消费结构、预算偏离度、预警信息

## 5. 核心算法说明

### 5.1 目标达成年限计算

```
每月所需储蓄额 = PMT(月回报率, 剩余月数, -当前储蓄, 目标金额, 0)
其中：月回报率 = (1 + 年化收益率)^(1/12) - 1 - 月通胀率
预计达成年限 = NPER(月回报率, -月储蓄额, -当前储蓄, 目标金额, 0)
```

### 5.2 风险配置推荐

根据问卷得分（1-100）与年龄区间映射：
- 保守型(0-20)：股20% 债60% 现金20%
- 稳健型(21-40)：股35% 债45% 现金20%
- 平衡型(41-60)：股50% 债35% 现金15%
- 积极型(61-80)：股65% 债25% 现金10%
- 激进型(81-100)：股80% 债15% 现金5%

年龄调整：每增加10岁，股票比例降低5%，债券比例增加5%

### 5.3 预警触发条件

- 连续3个月目标进度低于计划值10%时触发预警
- 系统自动生成优化方案（增加储蓄/降低目标/延长期限）

## 6. 项目目录结构

```
src/
├── components/
│   ├── layout/          # 布局组件（Sidebar, Header）
│   ├── dashboard/       # 仪表盘相关组件
│   ├── goals/           # 目标管理相关组件
│   ├── simulation/      # 情景模拟相关组件
│   ├── risk/            # 风险测评相关组件
│   ├── reports/         # 报告相关组件
│   └── ui/              # 通用UI组件（ProgressBar, Modal, Slider等）
├── hooks/               # 自定义Hooks
├── pages/               # 页面组件
├── store/               # Zustand状态管理
├── utils/
│   ├── calculator.ts    # 财务计算引擎
│   ├── validation.ts    # 输入校验
│   ├── pdf-export.ts    # PDF导出工具
│   └── constants.ts     # 常量定义
└── types/               # TypeScript类型定义
```
