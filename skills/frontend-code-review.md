---
name: frontend-code-review
description: 前端代码审查 — 从代码质量、UI 一致性、性能、可访问性四个维度审查前端代码，作为 Phase 4 验证阶段的质量门禁。
version: 1.0.0
integration_point: Phase 4 (Kyle 验证阶段)
consumed_by: [Kyle, Director]
---

# 前端代码审查

## 定位

本 Skill 在 Phase 4 验证阶段被 Kyle 调用，对 Lucy 交付的前端代码进行系统性审查。
它不是简单的 lint，而是从**业务正确性、UI 规范一致性、性能、安全性**四个维度做深度审查。

## 触发时机

```
Lucy 交付前端代码
         │
         ▼
  ┌──────────────────┐
  │ frontend-code-   │  ◄── 本 Skill（Kyle 调用）
  │    review        │
  └──────┬───────────┘
         │
         ▼
  审查报告 (frontend_review_report.json)
         │
         ├─ pass → 继续后续测试
         └─ fail → 缺陷回传给 Lucy 修复
```

## 输入

- **前端源代码**：`src/frontend/` 目录
- **UI 规范**：`ui_spec.md`（Ella 产出）
- **设计 Token**：`design_tokens.json`（Ella 产出）
- **API 契约**：`openapi.yaml`（Jack 产出，已冻结）
- **用户故事**：`stories.json`（验收标准参照）

## 审查维度

### 1. 代码质量（Code Quality）

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| TypeScript 严格性 | 禁止 `any` 类型；启用 `strict: true` | ERROR |
| 组件职责 | 单个组件不超过 300 行；超过则需拆分 | WARN |
| 逻辑复用 | 重复逻辑（>= 3 处）必须抽离为 composable/hook | WARN |
| API 调用规范 | 禁止在组件内直接写请求 URL；必须通过 `api/` 模块 | ERROR |
| 状态管理 | 跨组件共享状态必须走 store（Pinia/Zustand）；禁止 prop drilling > 2 层 | WARN |
| 错误处理 | API 调用必须有 try/catch 或 `.catch()`，展示用户友好错误信息 | ERROR |
| 硬编码 | 禁止硬编码颜色值、间距值、API 路径；必须引用 Token 或常量 | WARN |

### 2. UI 规范一致性（Design Consistency）

| 检查项 | 对照源 | 严重级 |
|--------|--------|--------|
| 颜色使用 | 所有颜色值必须匹配 `design_tokens.json` 中定义 | ERROR |
| 间距系统 | 间距值必须是 design token 中定义的步进值 | WARN |
| 字号层级 | 字号必须匹配 typography token（heading-1/2, body, caption） | WARN |
| 组件状态 | 核心组件必须实现 `ui_spec.md` 中定义的所有状态（默认/加载/空/错误） | ERROR |
| 响应式 | 必须适配 `design_tokens.json` 中定义的所有断点 | WARN |
| 交互反馈 | 提交按钮需 loading 状态；删除操作需二次确认 | WARN |

### 3. 性能（Performance）

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| 图片优化 | 图片必须懒加载；大图提供 WebP 格式 | WARN |
| 列表渲染 | 长列表（> 50 项）使用虚拟滚动 | WARN |
| 按需导入 | UI 组件库（Element Plus/Ant Design）必须 tree-shaking | WARN |
| 请求优化 | 相同参数的 API 请求在 2 秒内不重复发送（防抖/缓存） | WARN |
| Bundle 分析 | 单个路由 chunk 不超过 200KB（gzip 后） | WARN |
| 渲染优化 | 计算密集型操作使用 computed/useMemo，避免无效重渲染 | WARN |

### 4. 安全性（Security）

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| XSS 防护 | 禁止使用 `v-html` / `dangerouslySetInnerHTML` 渲染用户输入 | ERROR |
| 敏感信息 | 禁止在前端代码中硬编码 API Key、密码等 | ERROR |
| 路由守卫 | 需要认证的页面必须有路由守卫 | ERROR |
| CSRF | 表单提交和状态变更请求携带 CSRF Token（如后端要求） | WARN |
| 依赖安全 | 检查 `package.json` 中是否有已知漏洞的依赖（`npm audit`） | WARN |

### 5. API 契约一致性（Contract Compliance）

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| 请求路径 | 前端调用的 API 路径与 `openapi.yaml` 中定义一致 | ERROR |
| 请求参数 | 请求参数类型与 openapi schema 匹配 | ERROR |
| 响应处理 | 前端处理的响应字段在 openapi response schema 中存在 | ERROR |
| 错误码处理 | 前端至少处理 openapi 中定义的所有 4xx 状态码 | WARN |
| 类型同步 | TypeScript 接口定义与 openapi schema 一致 | ERROR |

## 输出格式

```json
{
  "$schema": "frontend_review_v1",
  "version": "1.0.0",
  "reviewed_scope": "src/frontend/",
  "reviewer": "frontend-code-review",
  "review_date": "ISO 8601",
  "summary": {
    "files_reviewed": 24,
    "total_issues": 8,
    "errors": 3,
    "warnings": 5,
    "by_category": {
      "code_quality": 2,
      "design_consistency": 3,
      "performance": 1,
      "security": 1,
      "contract_compliance": 1
    }
  },
  "issues": [
    {
      "id": "FR-001",
      "severity": "ERROR",
      "category": "contract_compliance",
      "file": "src/frontend/api/user.ts",
      "line": 23,
      "description": "请求路径 /api/user/list 与 openapi.yaml 定义的 /api/users 不一致",
      "suggestion": "修改为 GET /api/users，与冻结契约保持一致",
      "related_story": "US-001"
    }
  ],
  "verdict": "pass | conditional_pass | fail",
  "verdict_reason": "存在 3 个 ERROR 需修复"
}
```

## 裁决标准

| verdict | 条件 |
|---------|------|
| **pass** | 0 个 ERROR，WARN 不超过 5 个 |
| **conditional_pass** | 0 个 ERROR，WARN 超过 5 个（需 Lucy 排期修复） |
| **fail** | 有 ERROR，必须修复后重新审查 |
