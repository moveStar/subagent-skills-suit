# 工作台（Todo 列表）

## 页面信息

- **关联故事**: US-004（新增 Todo）、US-005（查看 Todo 列表）、US-007（删除 Todo）、US-008（切换 Todo 状态）、US-011（为 Todo 指定分类）、US-013（为 Todo 添加多标签）、US-014（按分类筛选）、US-015（按标签筛选）、US-016（按状态筛选）、US-017（关键词搜索）
- **路由**: `/dashboard`
- **布局**: 侧边栏 + 顶部工具栏 + 内容区（标准全局布局）
- **权限**: 需要登录，未登录用户重定向至 `/login`

## 页面布局

```
+----------------------------------------------------------+
| 顶部工具栏 (56px)                                          |
| [Logo "Todo App"]          [搜索框 US-017]  [用户头像 ▼]   |
+------------+---------------------------------------------+
| 侧边栏     | 内容区                                       |
| (220px)    |                                              |
|            | +-------------------------------------------+|
| [全部待办]  | | 操作栏                                    ||
| [待办]     | | [状态筛选 Tab] [分类下拉] [标签下拉] [+新增] ||
| [已完成]   | +-------------------------------------------+|
|            |                                              |
| ─分类──── | +-------------------------------------------+|
| [工作]     | | Todo 列表区                                ||
| [学习]     | |                                           ||
| [生活]     | | ☐ Todo 标题        [分类] [标签] [操作]    ||
| [+新建分类]| | ☑ Todo 标题        [分类] [标签] [操作]    ||
|            | | ☐ Todo 标题        [分类] [标签] [操作]    ||
| ─标签──── | | ...                                       ||
| [紧急]     | |                                           ||
| [重要]     | +-------------------------------------------+|
| [日常]     |                                              |
| [+新建标签]| [显示 12 条，共 36 条] [< 1 2 3 ... >]       |
+------------+---------------------------------------------+
```

## 页面状态

### 默认态

**顶部工具栏**:
- 左侧: 应用图标（24x24px）+ 应用名称 "Todo App"（`typography.heading-4`，颜色 `colors.text-primary`）
- 中部: 搜索输入框，宽度 360px，placeholder "搜索待办事项..."，左侧搜索图标，右侧清空按钮（有输入内容时显示）
- 右侧: 用户头像（32x32px 圆形，使用邮箱首字母 + 背景色 `colors.primary`）+ 下拉箭头，点击弹出菜单：["退出登录"]

**侧边栏**:
- **快捷筛选区**（顶部）:
  - "全部待办" — 显示全部 Todo，选中时背景色 `colors.primary-light`，文字颜色 `colors.primary`
  - "待办" — 筛选状态为 pending 的 Todo（US-016）
  - "已完成" — 筛选状态为 completed 的 Todo（US-016）
  - 每项右侧显示对应数量徽标（`typography.caption`，颜色 `colors.text-secondary`）
  - 项高度: 40px，左内边距 `spacing.md`，圆角 `border_radius.md`
  - 悬停态: 背景色 `colors.secondary`

- **分类区**（中部，US-014）:
  - 标题行: "分类"（`typography.caption`，颜色 `colors.text-secondary`，大写）+ 右侧 "+" 按钮（Ghost 样式，点击触发内联新建）
  - 分类列表: 每个分类一行，显示分类名 + 关联 Todo 数量
  - 点击分类项 → 内容区筛选出该分类下的 Todo
  - 选中态: 背景 `colors.primary-light`，左侧 3px 主色调指示条

- **标签区**（底部，US-015）:
  - 标题行: "标签"（`typography.caption`，颜色 `colors.text-secondary`，大写）+ 右侧 "+" 按钮
  - 标签列表: 每个标签一行，显示彩色圆点（`colors.tag-*` 系列轮换）+ 标签名
  - 点击标签项 → 内容区筛选出包含该标签的 Todo
  - 选中态: 背景 `colors.primary-light`

**内容区 — 操作栏**:
- 顶部行: 页面标题 "我的待办"（`typography.heading-2`）+ 右侧 "+ 新增待办" 按钮（Primary 样式）
- 筛选行（与侧边栏筛选互补，提供更细粒度的组合筛选）:
  - 状态 Tab: "全部 | 待办 | 已完成"（与侧边栏快捷筛选联动同步）
  - 分类下拉选择器: "所有分类"（默认）+ 各分类选项
  - 标签下拉选择器: "所有标签"（默认）+ 各标签选项，支持多选
  - 筛选器之间间距 `spacing.sm`

**内容区 — Todo 列表**:
- 每条 Todo 为一个卡片行，高度自适应（最小 56px），垂直排列，间距 `spacing.sm`
- 卡片结构:

```
+--------------------------------------------------------------+
| ☐/☑  [标题文字]                [分类标签] [标签1][标签2] [...⋮]|
|       [描述文字（单行截断）]                     [创建时间]     |
+--------------------------------------------------------------+
```

- **Checkbox**（左侧）: 24x24px，`border_radius.sm`，边框 `colors.border`；选中态填充 `colors.primary` + 白色勾号图标
- **标题**: `typography.heading-4`，颜色 `colors.text-primary`；已完成时加删除线，颜色变为 `colors.completed-line`
- **描述**（可选）: `typography.body`，颜色 `colors.text-secondary`，单行截断（text-overflow: ellipsis）
- **分类标签**: 如有分类，显示分类名，背景 `colors.secondary`，圆角 `border_radius.full`，`typography.tag`
- **标签列表**: 各标签以彩色 Tag 组件展示，最多显示 3 个，超出显示 "+N"
- **操作菜单**（右侧 "⋮" 图标按钮）: 悬停时显示，点击弹出下拉菜单 ["编辑", "删除"]
  - "编辑": 跳转至 `/todos/:id`
  - "删除": 弹出 Popconfirm "确认删除此待办事项？删除后不可恢复"（US-007 AC-007-1/AC-007-2）
- **创建时间**: `typography.caption`，颜色 `colors.text-secondary`，格式 "YYYY-MM-DD HH:mm"
- 卡片悬停态: 阴影升级为 `shadows.md`，背景 `colors.bg-card`
- 点击卡片（非 Checkbox/操作区域）→ 跳转 Todo 详情页 `/todos/:id`

**分页区**:
- 位于列表底部，居中对齐
- 左侧: "显示 N 条，共 M 条"（`typography.caption`，颜色 `colors.text-secondary`）
- 右侧: 分页器组件（上一页 / 页码 / 下一页），每页默认 20 条

### 加载态

- **页面首次加载**: 内容区显示 3-5 个骨架屏卡片行（与 Todo 卡片结构一致），侧边栏筛选项也显示骨架屏
- **切换筛选条件**: 列表区域显示半透明遮罩 + 居中 Spinner，侧边栏和操作栏保持可用
- **状态切换（Checkbox）**: 使用乐观更新 — 点击后 Checkbox 立即切换视觉状态，标题同步添加/移除删除线；API 失败时回滚并显示 Toast 错误提示
- **删除 Todo**: Popconfirm 确认后，该行淡出（opacity 0 → 移除，200ms），同时请求 API；API 失败时恢复行并显示 Toast

### 空态

- **列表无 Todo（US-005 AC-005-2）**: 内容区居中显示:
  - 空状态插图（一个勾选清单图标，64x64px，颜色 `colors.text-disabled`）
  - 主文案: "还没有待办事项"（`typography.heading-3`，颜色 `colors.text-primary`）
  - 副文案: "点击下方按钮创建你的第一条待办"（`typography.body`，颜色 `colors.text-secondary`）
  - 操作按钮: "+ 创建待办"（Primary 样式），点击跳转 `/todos/new`
  - 间距: 插图与文案 `spacing.md`，文案与按钮 `spacing.lg`

- **搜索无结果（US-017 AC-017-3）**: 内容区居中显示:
  - 搜索图标（48x48px，颜色 `colors.text-disabled`）
  - 文案: "未找到匹配的待办事项"（`typography.body`，颜色 `colors.text-secondary`）
  - 副文案: "请调整搜索关键词或筛选条件"（`typography.caption`，颜色 `colors.text-disabled`）

- **筛选无结果**: 内容区居中显示:
  - 文案: "当前筛选条件下暂无待办事项"（`typography.body`，颜色 `colors.text-secondary`）
  - "清除筛选" 按钮（Ghost 样式），点击重置所有筛选条件

### 错误态

- **列表加载失败**: 内容区居中显示:
  - 错误图标（48x48px，颜色 `colors.error`）
  - 文案: "加载失败，请稍后重试"（`typography.body`，颜色 `colors.text-secondary`）
  - "重新加载" 按钮（Primary 样式）
- **单条 Todo 操作失败**（状态切换/删除）: Toast 提示具体错误信息，不影响列表其他项
- **Token 过期（US-003 AC-003-2）**: 全局拦截 401 → 清除 Token → 跳转登录页 + Toast "登录已过期，请重新登录"

## 组件清单

| 组件 | 类型 | Props | 状态 | 交互行为 |
|------|------|-------|------|----------|
| TopToolbar | 布局 | appName, user | - | 固定顶部，z-index 100 |
| SearchInput | 输入 | placeholder, value | default / focus / hasValue | 防抖 300ms，清空按钮，Enter 触发搜索（US-017） |
| UserMenu | 操作 | email, avatar | collapsed / expanded | 点击展开下拉菜单，菜单项: "退出登录" |
| Sidebar | 布局 | filters, categories, tags | - | 固定左侧，滚动独立于内容区 |
| FilterItem | 导航 | label, count, active | default / hover / active | 点击触发筛选，高亮选中项 |
| CategoryList | 列表 | categories, selectedId | - | 点击选中分类，"+" 新建分类 |
| TagList | 列表 | tags, selectedIds | - | 点击选中标签，"+" 新建标签 |
| StatusTabs | 筛选 | options: ["全部","待办","已完成"], activeKey | - | Tab 切换筛选状态（US-016） |
| FilterDropdown | 筛选 | label, options, value | collapsed / expanded | 下拉选择分类或标签筛选 |
| TodoCard | 展示 | todo: {id, title, description, status, category, tags, createdAt} | default / hover / completed | 点击进详情；Checkbox 切换状态；悬停显示操作菜单 |
| TodoCheckbox | 操作 | checked, todoId | unchecked / checked / loading | 点击切换 Todo 状态，乐观更新（US-008） |
| TagBadge | 展示 | name, color | - | 纯展示，颜色从 `colors.tag-*` 轮换 |
| ActionMenu | 操作 | items: ["编辑","删除"] | hidden / visible | 悬停 "⋮" 显示，点击"删除"弹 Popconfirm（US-007） |
| Popconfirm | 反馈 | title, onConfirm, onCancel | hidden / visible | 确认执行删除，取消关闭弹窗 |
| EmptyState | 展示 | icon, title, subtitle, actionText, onAction | - | 空态/无搜索结果时展示 |
| Pagination | 导航 | current, total, pageSize | - | 翻页切换，显示总数信息 |
| SkeletonCard | 加载 | count: number | - | 骨架屏占位，模拟 TodoCard 结构 |

## 交互说明

### 新增 Todo（US-004）

1. 点击 "+ 新增待办" 按钮 → 路由跳转至 `/todos/new`
2. 在 Todo 详情页完成创建后 → 返回工作台，新 Todo 出现在列表顶部

### 状态切换（US-008）

1. 点击 Todo 行的 Checkbox
2. 乐观更新: Checkbox 立即变为选中/未选中，标题样式同步切换（删除线/正常）
3. 后台发起 API 请求 `PATCH /todos/:id {status: "completed" | "pending"}`
4. 成功: 无额外反馈（已通过视觉变化体现）
5. 失败: 回滚 Checkbox 和标题样式，Toast 提示 "状态更新失败，请重试"

### 删除 Todo（US-007）

1. 悬停 Todo 行 → 右侧出现 "⋮" 操作按钮
2. 点击 "⋮" → 弹出下拉菜单 ["编辑", "删除"]
3. 点击 "删除" → 弹出 Popconfirm: "确认删除此待办事项？删除后不可恢复"
4. 点击 "确认" → 该行淡出动画（200ms）→ API 删除请求
5. 点击 "取消" → 关闭 Popconfirm，Todo 不变（AC-007-2）
6. API 失败 → 恢复 Todo 行，Toast 提示错误

### 筛选联动（US-014/015/016）

- 侧边栏快捷筛选与内容区操作栏筛选**双向同步**:
  - 点击侧边栏 "待办" → 操作栏状态 Tab 同步切换到 "待办"
  - 操作栏选择分类 → 侧边栏对应分类高亮
- 多条件组合: 状态 + 分类 + 标签三个维度可同时生效，取交集
- 切换筛选条件时列表区域显示加载态，URL query params 同步更新（支持浏览器前进/后退）
- 清除筛选: 点击侧边栏 "全部待办" 或操作栏 "清除筛选" → 重置所有筛选条件

### 关键词搜索（US-017）

1. 用户在顶部搜索框输入关键词
2. 防抖 300ms 后发起搜索请求
3. 列表实时更新，只显示标题或描述中包含关键词的 Todo（AC-017-1）
4. 搜索与筛选条件叠加生效
5. 清空搜索框 → 列表恢复为当前筛选条件下的全部 Todo（AC-017-2）
6. 无匹配结果 → 显示搜索空态（AC-017-3）

### 侧边栏快捷新建分类/标签

1. 点击分类区 "+" 按钮 → 分类列表底部出现内联输入框（auto-focus）
2. 输入分类名 → 按 Enter 或失焦保存 → 新分类出现在列表中
3. 按 Esc 取消新建
4. 标签新建流程同上
5. 名称重复时在输入框下方提示 "名称已存在"（`typography.caption`，颜色 `colors.error`）

### 键盘支持

- 搜索框: `Ctrl/Cmd + K` 快捷键聚焦
- Todo 列表: 支持 `↑/↓` 键导航高亮行，`Enter` 进入详情，`Space` 切换状态
- 筛选 Tab: `←/→` 键切换

### 数据隔离（US-005 AC-005-3）

- 所有 API 请求携带 JWT Token，后端基于 Token 中的 user_id 隔离数据
- 前端不做额外过滤，完全依赖后端返回的数据集
