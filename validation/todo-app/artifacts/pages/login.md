# 登录 / 注册页

## 页面信息

- **关联故事**: US-001（用户注册账号）、US-002（用户登录系统）、US-003（登录态保护与自动跳转）
- **路由**: `/login`（登录）、`/register`（注册）
- **布局**: 全宽居中卡片布局，无侧边栏、无顶部工具栏
- **权限**: 公开页面，已登录用户访问时自动跳转至 `/dashboard`

## 页面布局

```
+----------------------------------------------------------+
|                    背景: colors.bg-page                    |
|                                                          |
|              +----------------------------+              |
|              | 卡片: max-width 420px       |              |
|              | 背景: colors.bg-card        |              |
|              | 圆角: border_radius.lg      |              |
|              | 阴影: shadows.lg            |              |
|              | 内边距: spacing.xl           |              |
|              |                            |              |
|              | [应用 Logo + 名称]          |              |
|              | [欢迎语 / 页面标题]          |              |
|              |                            |              |
|              | [邮箱输入框]                |              |
|              | [密码输入框]                |              |
|              | [确认密码输入框] (仅注册)     |              |
|              |                            |              |
|              | [提交按钮 - 全宽]           |              |
|              |                            |              |
|              | [切换链接: 去注册/去登录]     |              |
|              +----------------------------+              |
|                                                          |
+----------------------------------------------------------+
```

## 页面状态

### 默认态（登录页）

**视觉结构**:
- 页面垂直水平居中显示一张白色卡片
- 卡片顶部: 应用图标（40x40px）+ 应用名称"Todo App"（`typography.heading-2`，颜色 `colors.text-primary`）
- 标题: "欢迎回来"（`typography.heading-3`，颜色 `colors.text-primary`，居中对齐）
- 副标题: "登录以管理你的待办事项"（`typography.body`，颜色 `colors.text-secondary`，居中对齐）
- 标题与表单区间距: `spacing.lg`

**表单区域**:
- 邮箱输入框: label "邮箱地址"，placeholder "请输入邮箱"，type="email"
- 密码输入框: label "密码"，placeholder "请输入密码"，type="password"，右侧有显示/隐藏切换图标
- 字段间距: `spacing.md`
- 提交按钮: "登录"，全宽，Primary 样式，高度 40px
- 按钮与表单间距: `spacing.lg`

**底部链接区**:
- 居中文案: "还没有账号？"（`typography.body`，颜色 `colors.text-secondary`）+ "立即注册"（`typography.body-medium`，颜色 `colors.primary`，可点击）
- 链接区与按钮间距: `spacing.md`

### 默认态（注册页）

与登录页结构一致，差异点如下:
- 标题: "创建账号"
- 副标题: "注册以开始管理你的待办事项"
- 增加"确认密码"输入框（label "确认密码"，placeholder "请再次输入密码"）
- 密码输入框下方显示密码规则提示: "密码至少 8 位，需包含字母和数字"（`typography.caption`，颜色 `colors.text-secondary`）
- 提交按钮文字: "注册"
- 底部链接: "已有账号？" + "去登录"

### 加载态

- 点击提交按钮后:
  - 按钮进入 loading 状态: 显示旋转图标 + "登录中..." / "注册中..."
  - 按钮禁用（`cursor: not-allowed`，透明度 0.7）
  - 所有输入框变为 `readonly`，防止用户修改
- 如果是从受保护页面重定向过来（US-003 AC-003-1），页面顶部显示蓝色 info 条:
  - 背景: `colors.primary-light`
  - 文字: "请先登录后再访问该页面"（`typography.body`，颜色 `colors.primary`）

### 空态

- 本页面无空态定义（登录/注册页始终有表单内容）

### 错误态

**表单校验错误**:
- 邮箱格式错误: 输入框下方显示"请输入有效的邮箱地址"（`typography.caption`，颜色 `colors.error`），边框变为 `colors.error`
- 密码不符合规则（AC-001-3）: 输入框下方显示"密码至少 8 位，需包含字母和数字"（`typography.caption`，颜色 `colors.error`）
  - 当密码不符合规则时，注册页的提交按钮设为禁用态
- 两次密码不一致（仅注册）: 确认密码框下方显示"两次输入的密码不一致"
- 必填字段为空且失焦: 显示"此项为必填项"

**服务端错误**:
- 邮箱已被注册（AC-001-2）: 邮箱输入框下方显示"该邮箱已被注册"（`typography.caption`，颜色 `colors.error`）
- 邮箱或密码错误（AC-002-2）: 表单顶部显示红色警告条:
  - 背景: `colors.error-light`
  - 文字: "邮箱或密码错误"（`typography.body`，颜色 `colors.error`）
  - 圆角: `border_radius.md`
  - 内边距: `spacing.sm` `spacing.md`
- Token 过期重定向（AC-003-2）: 页面顶部显示 Toast: "登录已过期，请重新登录"
- 网络错误: Toast 提示"网络异常，请检查网络连接后重试"

## 组件清单

| 组件 | 类型 | Props | 状态 | 交互行为 |
|------|------|-------|------|----------|
| AppLogo | 展示 | size: 40px | - | 纯展示，不可点击 |
| PageTitle | 展示 | title: string, subtitle: string | - | 居中展示标题和副标题 |
| EmailInput | 输入 | label: "邮箱地址", placeholder: "请输入邮箱", type: "email" | default / focus / error / disabled | onBlur 校验邮箱格式 |
| PasswordInput | 输入 | label: "密码", placeholder: "请输入密码", type: "password", showToggle: true | default / focus / error / disabled | 点击眼睛图标切换明文/密文；onBlur 校验密码规则 |
| ConfirmPasswordInput | 输入 | label: "确认密码", placeholder: "请再次输入密码"（仅注册页） | default / focus / error / disabled | onBlur 校验与密码字段一致性 |
| PasswordHint | 展示 | text: "密码至少 8 位，需包含字母和数字"（仅注册页） | normal / error | 密码不符合规则时变为 `colors.error` |
| SubmitButton | 操作 | text: "登录" / "注册", fullWidth: true, size: "lg" | default / loading / disabled | 点击提交表单；loading 态显示旋转图标 + "登录中..."/"注册中..." |
| AlertBanner | 反馈 | type: "error" / "info", message: string | visible / hidden | 服务端错误或信息提示；可关闭 |
| SwitchLink | 导航 | text: "还没有账号？", linkText: "立即注册", to: "/register" | - | 点击跳转注册页/登录页 |

## 交互说明

### 表单校验流程

1. **实时校验**: 邮箱输入框失焦时校验格式；密码输入框失焦时校验规则（>=8位，含字母和数字）；确认密码输入框失焦时校验一致性
2. **提交校验**: 点击提交按钮时全量校验所有字段，任一字段不通过则阻止提交并定位到第一个错误字段
3. **按钮状态联动**: 注册页中，当密码不符合规则时提交按钮保持禁用态（AC-001-3）

### 登录成功流程（AC-002-1）

1. 点击"登录"按钮 → 按钮进入 loading 态
2. 发起 API 请求 → 后端返回 JWT Token
3. 将 Token 存储到 localStorage
4. 路由跳转至 `/dashboard`

### 注册成功流程（AC-001-1）

1. 点击"注册"按钮 → 按钮进入 loading 态
2. 发起 API 请求 → 后端创建账号成功
3. 路由跳转至 `/login`
4. 登录页顶部显示绿色 Toast: "注册成功，请登录"

### 退出登录流程（AC-002-3）

1. 用户在其他页面点击"退出登录"
2. 清除 localStorage 中的 Token
3. 路由跳转至 `/login`

### 键盘支持

- 表单中按 `Enter` 键等同于点击提交按钮
- `Tab` 键在各输入框间顺序切换
- 密码显隐切换按钮支持 `Space` / `Enter` 键触发

### 响应式处理

- 本应用以 PC Web 为主，最小支持宽度 1280px
- 卡片在窄屏下保持 `max-width: 420px`，左右自动居中
- 卡片左右外边距最小为 `spacing.md`，防止贴边
