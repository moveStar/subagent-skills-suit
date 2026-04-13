# 分类与标签管理

## 页面信息

- **关联故事**: US-009（创建和编辑分类）、US-010（删除分类）、US-012（创建和删除标签）
- **路由**: `/categories`
- **布局**: 侧边栏 + 顶部工具栏 + 内容区（标准全局布局）
- **权限**: 需要登录，用户只能管理自己的分类和标签

## 页面布局

```
+----------------------------------------------------------+
| 顶部工具栏 (56px)                                          |
| [Logo "Todo App"]          [搜索框]          [用户头像 ▼]   |
+------------+---------------------------------------------+
| 侧边栏     | 内容区                                       |
| (220px)    |                                              |
|            | [← 返回待办列表]                               |
|            |                                              |
|            | +-------------------------------------------+|
|            | | 分类管理                        [+ 新增分类]||
|            | |--------------------------------------------|
|            | | 工作        3 条待办    [编辑] [删除]       ||
|            | | 学习        5 条待办    [编辑] [删除]       ||
|            | | 生活        2 条待办    [编辑] [删除]       ||
|            | +-------------------------------------------+|
|            |                                              |
|            | +-------------------------------------------+|
|            | | 标签管理                        [+ 新增标签]||
|            | |--------------------------------------------|
|            | | ● 紧急      4 条待办           [删除]      ||
|            | | ● 重要      6 条待办           [删除]      ||
|            | | ● 日常      8 条待办           [删除]      ||
|            | +-------------------------------------------+|
|            |                                              |
+------------+---------------------------------------------+
```

## 页面状态

### 默认态

**导航区**:
- 顶部左侧: "← 返回待办列表" 链接（`typography.body-medium`，颜色 `colors.primary`），点击返回 `/dashboard`

**页面标题**:
- "分类与标签管理"（`typography.heading-2`，颜色 `colors.text-primary`）
- 标题与卡片间距: `spacing.lg`

**分类管理卡片**:
- 背景: `colors.bg-card`，圆角 `border_radius.md`，阴影 `shadows.sm`
- 卡片头部:
  - 左侧: "分类管理"（`typography.heading-3`，颜色 `colors.text-primary`）
  - 右侧: "+ 新增分类" 按钮（Primary 样式）
  - 头部内边距: `spacing.md` `spacing.lg`，底部边框 `1px solid colors.border`

- 分类列表:
  - 每行高度 56px，左右内边距 `spacing.lg`
  - 行间分隔: `1px solid colors.border`（最后一行无分隔线）

  | 元素 | 位置 | 样式 |
  |------|------|------|
  | 分类名称 | 左侧 | `typography.heading-4`，颜色 `colors.text-primary` |
  | 关联 Todo 数量 | 名称右侧 | `typography.caption`，颜色 `colors.text-secondary`，如 "3 条待办" |
  | 编辑按钮 | 右侧 | Ghost 样式图标按钮（铅笔图标），悬停显示 |
  | 删除按钮 | 右侧 | Ghost 样式图标按钮（垃圾桶图标），颜色 `colors.error`，悬停显示 |

  - 行悬停态: 背景 `colors.secondary`，操作按钮可见
  - 默认态下操作按钮隐藏（opacity: 0），鼠标悬停行时显示（opacity: 1，transition 150ms）

**标签管理卡片**:
- 与分类卡片间距: `spacing.lg`
- 结构与分类卡片一致，差异点:
  - 标题: "标签管理"
  - 按钮: "+ 新增标签"
  - 每行左侧增加彩色圆点（8x8px，从 `colors.tag-*` 轮换分配）
  - 无 "编辑" 按钮（标签不支持编辑，只能创建和删除）
  - 关联 Todo 数量描述同上

### 加载态

- **页面首次加载**: 两个卡片分别显示 3 行骨架屏（与列表行结构一致）
- **新增/编辑/删除操作中**: 对应行显示 loading 指示器:
  - 新增: 新行出现在列表底部，内容为输入框（loading 状态提交后显示旋转图标）
  - 编辑: 当前行名称区域变为输入框 + 旋转图标
  - 删除: Popconfirm 确认后，该行变为半透明（opacity: 0.5）+ 旋转图标

### 空态

- **无分类**: 分类卡片列表区显示:
  - 居中文案 "暂无分类"（`typography.body`，颜色 `colors.text-secondary`）
  - 副文案 "创建分类以更好地组织你的待办事项"（`typography.caption`，颜色 `colors.text-disabled`）
  - "创建第一个分类" 按钮（Ghost 样式），点击触发内联新建

- **无标签**: 标签卡片列表区显示:
  - 居中文案 "暂无标签"（`typography.body`，颜色 `colors.text-secondary`）
  - 副文案 "创建标签以多维度标记你的待办事项"（`typography.caption`，颜色 `colors.text-disabled`）
  - "创建第一个标签" 按钮（Ghost 样式）

### 错误态

- **列表加载失败**: 卡片内显示 "加载失败" + "重试" 按钮
- **创建失败**: Toast 提示 "创建失败，请稍后重试"，输入框保留内容不清空
- **编辑失败**: Toast 提示 "保存失败，请稍后重试"，恢复为编辑前的名称
- **删除失败**: Toast 提示 "删除失败，请稍后重试"，恢复行的正常展示
- **名称重复**:
  - 分类名重复（US-009 AC-009-2）: 输入框下方显示 "分类名称已存在"（`typography.caption`，颜色 `colors.error`）
  - 标签名重复（US-012 AC-012-2）: 输入框下方显示 "标签名称已存在"（`typography.caption`，颜色 `colors.error`）

## 组件清单

| 组件 | 类型 | Props | 状态 | 交互行为 |
|------|------|-------|------|----------|
| BackLink | 导航 | text, to | - | 点击返回工作台 |
| ManagementCard | 布局 | title: string, actionText: string, onAction | - | 卡片容器，头部含标题和操作按钮 |
| CategoryRow | 展示 | category: {id, name, todoCount} | default / hover / editing | 显示分类信息，悬停显示编辑/删除按钮 |
| TagRow | 展示 | tag: {id, name, color, todoCount} | default / hover | 显示标签信息（含彩色圆点），悬停显示删除按钮 |
| InlineInput | 输入 | value, placeholder, maxLength, autoFocus | default / focus / error / loading | 内联编辑/新建输入框，Enter 保存，Esc 取消 |
| IconButton | 操作 | icon: "edit" / "delete", variant: "ghost" | default / hover / loading | 图标按钮，删除按钮颜色为 `colors.error` |
| Popconfirm | 反馈 | title, description, onConfirm, onCancel | hidden / visible | 删除二次确认 |
| EmptySection | 展示 | title, subtitle, actionText, onAction | - | 空态展示 |
| SkeletonRow | 加载 | count: number | - | 骨架屏占位行 |
| ColorDot | 展示 | color: string, size: 8px | - | 标签前的彩色圆点 |

## 交互说明

### 创建分类（US-009 AC-009-1）

1. 点击 "+ 新增分类" 按钮
2. 列表底部出现内联输入框，自动聚焦
   - placeholder: "输入分类名称"
   - 最大长度: 50 字符
   - 右侧显示字符计数（可选）
3. 输入名称后:
   - 按 `Enter` 或点击输入框外（onBlur）→ 提交创建
   - 按 `Esc` → 取消新建，移除输入框
4. 提交后:
   - 输入框变为 loading 状态 → API 请求 `POST /categories`
   - 成功: 输入框替换为正常的分类行，Toast "创建成功"
   - 名称重复: 输入框下方显示错误提示，不清空内容
   - 其他错误: Toast 提示错误

### 编辑分类（US-009 AC-009-3）

1. 悬停分类行 → 右侧出现编辑图标按钮
2. 点击编辑按钮 → 当前行名称区域变为内联输入框，预填当前分类名，自动选中全部文字
3. 修改名称后:
   - 按 `Enter` 或 onBlur → 提交保存
   - 按 `Esc` → 取消编辑，恢复原始名称
4. 保存后:
   - 成功: 行恢复正常展示，显示新名称，Toast "保存成功"；所有关联 Todo 的分类显示同步更新
   - 名称重复: 输入框下方显示 "分类名称已存在"
   - 失败: Toast 提示错误，恢复原始名称

### 删除分类（US-010）

1. 悬停分类行 → 右侧出现删除图标按钮
2. 点击删除按钮 → 弹出 Popconfirm:
   - **有关联 Todo 时（AC-010-1）**: "确认删除分类「{名称}」？该分类下有 {N} 条待办事项，删除后这些待办的分类将被清空。"
   - **无关联 Todo 时（AC-010-2）**: "确认删除分类「{名称}」？"
3. 点击 "确认" → 行变为半透明 + loading → API 请求 `DELETE /categories/:id`
   - 成功: 行淡出移除（200ms 动画），Toast "删除成功"
   - 失败: 恢复行正常展示，Toast 提示错误
4. 点击 "取消" → 关闭 Popconfirm

### 创建标签（US-012 AC-012-1）

- 流程与创建分类一致
- placeholder: "输入标签名称"
- 最大长度: 30 字符
- 新标签自动分配一个颜色（从 `colors.tag-*` 系列中按顺序轮换: blue → green → purple → orange → pink → 循环）
- API: `POST /tags`

### 删除标签（US-012 AC-012-3）

1. 悬停标签行 → 右侧出现删除图标按钮
2. 点击删除按钮 → 弹出 Popconfirm:
   - **有关联 Todo 时**: "确认删除标签「{名称}」？该标签已关联 {N} 条待办事项，删除后将解除关联关系。"
   - **无关联 Todo 时**: "确认删除标签「{名称}」？"
3. 确认/取消/成功/失败流程与删除分类一致
4. API: `DELETE /tags/:id`

### 键盘支持

- 内联输入框:
  - `Enter` → 确认保存
  - `Esc` → 取消操作
  - `Tab` → 保存当前并聚焦到下一个可操作区域
- 列表行: 支持 `↑/↓` 键导航高亮行
- Popconfirm: `Enter` 确认，`Esc` 取消

### 实时同步

- 在此页面创建/编辑/删除分类或标签后，工作台侧边栏的分类和标签列表需要在返回时刷新
- 实现方式: 返回 `/dashboard` 时重新拉取分类和标签列表（或使用全局状态管理同步）
