---
name: superdesign
description: 深度设计增强 — 当标准 UI 规范不足以覆盖复杂交互场景时，提供信息架构分析、交互流程设计、状态机建模等深层设计能力，作为 Ella 的增强工具。
version: 1.0.0
integration_point: Phase 2 (Ella 设计阶段，按需调用)
consumed_by: [Ella]
---

# 深度设计增强（Superdesign）

## 定位

本 Skill 是 Ella（设计师）的**按需增强工具**，不是每次都调用。
当项目包含以下场景时，Director 会要求 Ella 调用本 Skill：

- 复杂多步表单（> 5 步）
- 多角色协作流程（如审批链）
- 实时数据可视化（Dashboard）
- 复杂状态机（如订单生命周期）
- 需要信息架构重构的大型系统

## 触发条件

```
Director 分析 stories.json
         │
         ├─ 简单 CRUD 页面 → Ella 直接输出 ui_spec.md（不调用本 Skill）
         │
         └─ 复杂场景（多步/多角色/状态机）→ Ella 调用 superdesign 增强
```

## 能力模块

### Module 1: 信息架构分析（Information Architecture）

**输入**: 用户故事 + 功能列表
**输出**: 页面层级结构 + 导航设计

```markdown
## 信息架构

### 站点地图（Sitemap）

```
首页
├── 工作台（Dashboard）
│   ├── 数据概览
│   ├── 待办事项
│   └── 快捷操作
├── 订单管理
│   ├── 订单列表（筛选/搜索/导出）
│   ├── 订单详情
│   │   ├── 基本信息
│   │   ├── 商品明细
│   │   ├── 物流追踪
│   │   └── 操作日志
│   └── 创建订单（多步表单）
├── 用户管理
│   ├── 用户列表
│   └── 用户详情/编辑
└── 系统设置
    ├── 角色权限
    └── 操作日志
```

### 导航模式决策

| 页面数量 | 推荐导航 | 理由 |
|----------|----------|------|
| < 5 个模块 | 顶部导航 | 结构简单，一目了然 |
| 5-15 个模块 | 侧边栏导航 | 空间充足，支持多级菜单 |
| > 15 个模块 | 侧边栏 + 二级标签页 | 避免菜单过长 |
```

### Module 2: 多步表单设计（Multi-step Form）

**输入**: 表单字段列表 + 业务规则
**输出**: 步骤拆分 + 每步字段分配 + 校验时机 + 中断恢复策略

```markdown
## 多步表单：创建订单

### 步骤拆分

| 步骤 | 标题 | 字段 | 校验时机 |
|------|------|------|----------|
| 1 | 选择商品 | 商品搜索/选择、数量 | 离开步骤时校验库存 |
| 2 | 收货信息 | 地址、联系人、电话 | 实时校验手机号格式 |
| 3 | 支付方式 | 支付渠道、优惠券 | 提交前校验余额 |
| 4 | 确认订单 | 汇总信息（只读） | 提交时全量校验 |

### 交互规范

- **进度指示**: 顶部 Stepper 组件，已完成步骤可点击回退
- **数据保持**: 步骤间切换不丢失已填数据（store 暂存）
- **中断恢复**: 草稿自动保存至 localStorage，关闭浏览器后可恢复
- **校验反馈**: 错误字段高亮 + 错误信息就近展示 + 自动滚动到首个错误
```

### Module 3: 状态机建模（State Machine）

**输入**: 业务实体 + 状态流转规则
**输出**: 状态机图 + 每个状态的 UI 表现 + 操作权限矩阵

```markdown
## 状态机：订单生命周期

### 状态流转图

```mermaid
stateDiagram-v2
    [*] --> PENDING: 用户创建订单
    PENDING --> PAID: 支付成功
    PENDING --> CANCELLED: 用户取消 / 超时30min
    PAID --> SHIPPED: 商家发货
    PAID --> REFUNDING: 用户申请退款
    SHIPPED --> DELIVERED: 物流签收
    SHIPPED --> REFUNDING: 用户申请退款
    DELIVERED --> COMPLETED: 确认收货 / 7天自动
    DELIVERED --> REFUNDING: 用户申请退款
    REFUNDING --> REFUNDED: 退款成功
    REFUNDING --> PAID: 退款拒绝
    COMPLETED --> [*]
    CANCELLED --> [*]
    REFUNDED --> [*]
```

### 状态 UI 映射

| 状态 | 标签颜色 | 标签文案 | 可用操作 |
|------|----------|----------|----------|
| PENDING | warning | 待支付 | 支付、取消 |
| PAID | processing | 已支付 | 退款 |
| SHIPPED | processing | 已发货 | 查看物流、退款 |
| DELIVERED | success | 已送达 | 确认收货、退款 |
| COMPLETED | default | 已完成 | 查看详情、评价 |
| CANCELLED | default | 已取消 | 重新下单 |
| REFUNDING | warning | 退款中 | 查看进度 |
| REFUNDED | error | 已退款 | 查看详情 |

### 操作权限矩阵

| 操作 | 用户 | 商家 | 管理员 |
|------|------|------|--------|
| 创建订单 | YES | - | - |
| 取消订单 | PENDING 状态 | - | 任意状态 |
| 发货 | - | PAID 状态 | PAID 状态 |
| 确认收货 | DELIVERED 状态 | - | DELIVERED 状态 |
| 申请退款 | PAID/SHIPPED/DELIVERED | - | - |
| 审批退款 | - | YES | YES |
```

### Module 4: Dashboard 布局设计（Data Visualization）

**输入**: 业务指标列表 + 数据特征
**输出**: 布局方案 + 图表选型 + 数据刷新策略

```markdown
## Dashboard 设计

### 布局方案（12 列栅格）

```
┌──────────────────────────────────────────────┐
│  KPI Card  │  KPI Card  │  KPI Card  │  KPI  │  <- 各占 3 列
├──────────────────────┬───────────────────────┤
│   趋势折线图          │    占比饼图            │  <- 8 列 + 4 列
│   (时间维度切换)       │    (可下钻)            │
├──────────────────────┴───────────────────────┤
│   数据明细表格（12 列，含筛选/排序/导出）        │
└──────────────────────────────────────────────┘
```

### 图表选型指南

| 数据特征 | 推荐图表 | 理由 |
|----------|----------|------|
| 时序趋势 | 折线图 | 展示变化趋势 |
| 分类对比 | 柱状图 | 直观比较大小 |
| 占比分布 | 饼图/环图 | 展示各部分占比（类别 <= 6） |
| 地理分布 | 地图热力图 | 展示区域差异 |
| 多维关联 | 散点图 | 发现变量关系 |
| 实时指标 | 仪表盘 | 展示当前值与阈值关系 |

### 数据刷新策略

| 数据类型 | 刷新方式 | 间隔 |
|----------|----------|------|
| KPI 概要 | 轮询 | 30 秒 |
| 趋势图表 | 手动刷新 + 轮询 | 5 分钟 |
| 明细表格 | 翻页时请求 | - |
| 实时监控 | WebSocket | 实时 |
```

### Module 5: 复杂交互流程图（Interaction Flow）

**输入**: 用户故事中的多角色协作场景
**输出**: 泳道图 + 异常路径 + 超时处理

```markdown
## 交互流程：退款审批

```mermaid
sequenceDiagram
    actor User as 用户
    participant FE as 前端
    participant BE as 后端
    actor Merchant as 商家

    User->>FE: 点击"申请退款"
    FE->>FE: 弹出退款原因表单
    User->>FE: 填写原因 + 上传凭证
    FE->>BE: POST /api/refunds
    BE->>BE: 校验订单状态
    alt 订单不可退
        BE-->>FE: 400 状态不允许退款
        FE-->>User: Toast 错误提示
    else 订单可退
        BE-->>FE: 201 退款申请已创建
        FE-->>User: 跳转"退款进度"页
        BE->>Merchant: 推送退款通知
        alt 商家 48h 内审批
            Merchant->>BE: 同意/拒绝退款
            BE-->>User: 推送审批结果
        else 商家超时
            BE->>BE: 自动同意退款
            BE-->>User: 推送"退款已自动通过"
        end
    end
```
```

## 输出格式

本 Skill 的输出作为 `ui_spec.md` 的补充章节，命名为 `pages/{page_name}_design.md`：

```
artifacts/
├── ui_spec.md                    # Ella 标准输出
├── design_tokens.json            # Ella 标准输出
└── pages/
    ├── dashboard_design.md       # superdesign 增强
    ├── order_create_design.md    # superdesign 增强（多步表单）
    └── order_flow_design.md      # superdesign 增强（状态机 + 流程）
```

## 质量检查

- [ ] 状态机中每个状态都有明确的 UI 表现（颜色、文案、可用操作）
- [ ] 多步表单有中断恢复策略
- [ ] Dashboard 图表选型与数据特征匹配
- [ ] 交互流程图覆盖异常路径和超时处理
- [ ] 所有设计引用 `design_tokens.json` 中的 Token，无硬编码值
