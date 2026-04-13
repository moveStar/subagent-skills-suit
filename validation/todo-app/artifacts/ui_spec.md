# UI 设计规范 — Todo App

## 全局布局

本应用为 PC Web 端优先的单页应用（SPA），采用经典的侧边栏 + 内容区布局。

### 布局结构

```
+----------------------------------------------------------+
| 顶部工具栏 (56px高)                                        |
| [Logo / 应用名称]          [搜索框]       [用户头像/退出]    |
+------------+---------------------------------------------+
| 侧边栏     | 内容区                                       |
| (220px)    |                                              |
|            |                                              |
| - 全部待办  |  （各页面内容）                                |
| - 分类列表  |                                              |
| - 标签管理  |                                              |
|            |                                              |
|            |                                              |
+------------+---------------------------------------------+
```

- **顶部工具栏**: 高度 `56px`，背景色 `colors.bg-card`，底部边框 `1px solid colors.border`，阴影 `shadows.sm`
- **侧边栏**: 宽度 `220px`，背景色 `colors.bg-sidebar`，右侧边框 `1px solid colors.border`
- **内容区**: 填充剩余宽度，背景色 `colors.bg-page`，内边距 `spacing.lg`
- **最小支持分辨率**: 1280x720，推荐 1920x1080
- **内容区最大宽度**: 1200px（居中对齐）

### 登录前布局

登录页和注册页使用独立的全宽居中布局，不显示侧边栏和顶部工具栏。

```
+----------------------------------------------------------+
|                                                          |
|                  居中卡片 (max-width: 420px)               |
|                  [Logo]                                   |
|                  [表单区域]                                 |
|                  [操作按钮]                                 |
|                                                          |
+----------------------------------------------------------+
```

- 页面背景: `colors.bg-page`
- 卡片背景: `colors.bg-card`，圆角 `border_radius.lg`，阴影 `shadows.lg`

## 全局交互规范

### 反馈机制

- 提交按钮点击后立即进入 loading 状态（显示旋转图标 + 文字变灰），禁止重复触发
- 删除操作必须弹出二次确认对话框（Popconfirm），明确告知删除后果
- API 请求成功 / 失败的 Toast 提示由全局拦截器统一处理，出现在页面右上角
- Toast 显示时长: 成功 2 秒自动消失，错误 4 秒自动消失（可手动关闭）

### 加载态

- **页面首次加载**: 使用骨架屏（Skeleton），而非 Spinner
- **列表数据加载**: 底部 LoadMore 按钮 或 滚动加载
- **按钮提交**: Button 显示 loading 旋转图标，文字改为"提交中..."
- **状态切换**: Checkbox 使用 optimistic update（乐观更新），失败时回滚并提示

### 空态

- **列表无数据**: 居中展示插图图标 + 引导文案 + 操作按钮（如"创建第一条待办"）
- **搜索无结果**: 居中文案"未找到匹配的待办事项，请调整搜索条件"
- **筛选无结果**: 居中文案"当前筛选条件下暂无待办事项" + "清除筛选"按钮

### 错误态

- **网络错误**: 全局 Toast 提示"网络异常，请检查网络连接"，附"重试"按钮
- **权限不足（401）**: 清除本地 Token，跳转登录页，Toast 提示"登录已过期，请重新登录"
- **服务器错误（500）**: 全局 Toast 提示"服务异常，请稍后重试"
- **表单校验错误**: 在对应字段下方显示红色错误文字，边框变为 `colors.error`

### 表单交互

- 输入框聚焦时，边框颜色变为 `colors.border-focus`，添加 `shadows.focus-ring`
- 表单校验采用实时校验（onBlur 触发），提交时全量校验
- 必填字段标签后显示红色 `*` 标记
- 输入框支持清空按钮（输入内容后在右侧显示 X 图标）
- 搜索输入使用防抖策略，延迟 300ms

### 导航流转

```
登录页 (/login)
  ├── 注册链接 → 注册页 (/register)
  └── 登录成功 → 工作台 (/dashboard)

工作台 (/dashboard)
  ├── 侧边栏 → 分类管理 (/categories)
  ├── 点击 Todo 项 → Todo 详情 (/todos/:id)
  ├── 新增按钮 → Todo 详情-新建模式 (/todos/new)
  └── 用户菜单 → 退出登录 → 登录页 (/login)

Todo 详情 (/todos/:id)
  └── 返回 / 保存成功 → 工作台 (/dashboard)

分类管理 (/categories)
  └── 返回 → 工作台 (/dashboard)

注册页 (/register)
  ├── 登录链接 → 登录页 (/login)
  └── 注册成功 → 登录页 (/login)
```

### 动效规范

- **页面切换**: 无动效（SPA 路由即时渲染）
- **弹窗 / 抽屉**: 淡入淡出 200ms `ease-out`
- **列表项增删**: 高度过渡 200ms `ease-in-out`
- **Toast**: 从右侧滑入 200ms，消失时淡出 150ms
- **按钮悬停**: 背景色过渡 150ms `ease`
- **Checkbox 切换**: 缩放弹性动画 150ms

## 通用组件规范

### 按钮

| 类型 | 背景色 | 文字色 | 悬停背景 | 用途 |
|------|--------|--------|----------|------|
| Primary | `colors.primary` | `colors.text-inverse` | `colors.primary-hover` | 主操作（提交、保存） |
| Secondary | `colors.bg-card` | `colors.text-primary` | `colors.secondary` | 次要操作（取消、返回） |
| Danger | `colors.error` | `colors.text-inverse` | 加深 10% | 危险操作（删除） |
| Ghost | 透明 | `colors.primary` | `colors.primary-light` | 辅助操作（添加标签） |

- 按钮高度: 36px（默认）/ 32px（紧凑）/ 40px（大按钮）
- 内边距: `spacing.sm` `spacing.md`
- 圆角: `border_radius.md`
- 禁用态: 透明度 0.5，cursor: not-allowed

### 输入框

- 高度: 36px
- 边框: `1px solid colors.border`
- 圆角: `border_radius.md`
- 内边距: `spacing.sm` `spacing.md`
- 聚焦态: 边框 `colors.border-focus` + `shadows.focus-ring`
- 错误态: 边框 `colors.error` + 下方红色提示文字
- 占位符颜色: `colors.text-disabled`

### 标签 (Tag)

- 高度: 24px
- 内边距: `spacing.xs` `spacing.sm`
- 圆角: `border_radius.full`
- 字号: `typography.tag`
- 背景色: 从 `colors.tag-*` 系列中轮换分配

### 卡片

- 背景: `colors.bg-card`
- 圆角: `border_radius.md`
- 阴影: `shadows.sm`
- 内边距: `spacing.md`
- 悬停态: 阴影升级为 `shadows.md`

## 页面清单

| 页面 | 路由 | 关联故事 | 复杂度 | 备注 |
|------|------|----------|--------|------|
| 登录 / 注册页 | /login, /register | US-001, US-002, US-003 | 低 | 标准表单，居中卡片布局 |
| 工作台（Todo 列表） | /dashboard | US-004, US-005, US-007, US-008, US-011, US-013, US-014, US-015, US-016, US-017 | 高 | 核心页面，含筛选/搜索/列表 |
| Todo 详情 / 编辑 | /todos/:id, /todos/new | US-004, US-006, US-011, US-013 | 中 | 表单页，新建与编辑共用 |
| 分类管理 | /categories | US-009, US-010, US-012 | 中 | 列表 + 内联编辑 + 标签管理 |

## 页面设计文档

- [登录 / 注册页](pages/login.md)
- [工作台（Todo 列表）](pages/dashboard.md)
- [Todo 详情 / 编辑](pages/todo_detail.md)
- [分类管理](pages/categories.md)
