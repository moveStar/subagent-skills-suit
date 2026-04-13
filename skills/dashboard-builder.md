---
name: dashboard-builder
description: 根据业务数据模型生成管理后台 Dashboard 页面，含 KPI 卡片、ECharts 图表、实时刷新等完整实现。
version: 1.0.0
integration_point: Phase 2/3 (Ella 设计 Dashboard 页面时调用 superdesign，Lucy 实现时调用本 Skill)
consumed_by: [Lucy, Ella]
standalone: true
---

# 管理后台 Dashboard 生成器

## 输入参数
- **业务场景**：{{scenario}}（如：电商订单、用户增长、设备监控）
- **数据指标**（4-8个）：{{metrics}}
- **图表类型偏好**：折线图 / 柱状图 / 饼图 / 地图
- **技术框架**：Vue3 + ECharts / React + Recharts

## 生成内容

### 1. 统计卡片组 (KPI Cards)
```vue
<!-- 自动生成 4 宫格统计卡片 -->
<KpiCard
  v-for="item in kpiData"
  :key="item.key"
  :title="item.title"
  :value="item.value"
  :trend="item.trend"
  :icon="item.icon"
/>
```
- 包含：指标名、当前值、环比趋势（↑↓）、迷你趋势图
- 骨架屏加载态

### 2. 主图表区
- **折线图**：时间序列数据（日/周/月切换）
- **柱状图**：分类对比数据
- **饼图/环图**：占比分布
- 所有图表支持 `resize` 自适应

### 3. 数据表格
- 分页、排序、筛选
- 支持导出 Excel（`xlsx` 库）

### 4. 实时刷新
```ts
// useAutoRefresh.ts
export function useAutoRefresh(fetchFn: () => void, interval = 30000) {
  const timer = ref<ReturnType<typeof setInterval>>()
  onMounted(() => { timer.value = setInterval(fetchFn, interval) })
  onUnmounted(() => clearInterval(timer.value))
}
```

## 布局规范
- 使用 CSS Grid：`grid-template-columns: repeat(auto-fill, minmax(240px, 1fr))`
- 图表容器高度：`300px`（小）/ `400px`（大）
- 配色统一使用主题色系：`#1677ff` / `#52c41a` / `#faad14` / `#ff4d4f`
