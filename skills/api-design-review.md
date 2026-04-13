---
name: api-design-review
description: API 契约质量审查 — 对 openapi.yaml 进行多维度评审，确保契约可用、一致、安全，作为 Phase 3 契约冻结前的质量门禁。
version: 1.0.0
integration_point: Phase 3 (契约冻结前)
consumed_by: [Jack, Lucy, Director]
---

# API 契约设计审查

## 定位

本 Skill 在 Jack 产出 `openapi.yaml`（draft 状态）后、契约冻结前执行。
它从**后端合理性**和**前端可消费性**两个视角审查 API 设计质量，输出结构化的评审报告。

## 触发时机

```
Jack 产出 openapi.yaml (draft)
         │
         ▼
  ┌──────────────┐
  │ api-design-  │  ◄── 本 Skill
  │   review     │
  └──────┬───────┘
         │
         ▼
  评审报告 (contract_review.json)
         │
         ├─ 无问题 → Director 冻结契约
         └─ 有问题 → Jack 修改后重新提交
```

## 输入

- `openapi.yaml` — Jack 产出的 API 契约草案
- `stories.json` — Emma 产出的用户故事（用于覆盖率检查）
- `project_manifest.json` — 技术栈和约束信息

## 审查维度

### 1. 规范合规性

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| OpenAPI 版本 | 必须为 3.1.0 | ERROR |
| 路径命名 | 必须 kebab-case（`/user-profiles`，非 `/userProfiles`） | ERROR |
| HTTP 方法语义 | GET 不修改状态，DELETE 不返回 body，PUT 幂等 | ERROR |
| 必须字段 | 每个 endpoint 有 summary、x-story-id、responses | WARN |
| 请求体 | POST/PUT 必须定义 requestBody schema | ERROR |
| 参数位置 | 列表筛选用 query，资源标识用 path，认证用 header | WARN |

### 2. 前端可消费性

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| 分页格式统一 | 所有列表接口使用 `PaginatedResponse` schema | ERROR |
| 错误格式统一 | 所有 4xx/5xx 使用 `ErrorResponse` schema | ERROR |
| 字段命名 | 响应字段使用 camelCase（前端友好） | WARN |
| 枚举可读性 | 枚举值附带 description 或使用字符串枚举 | WARN |
| 嵌套层级 | 响应体嵌套不超过 3 层 | WARN |
| 空值处理 | 可选字段标注 nullable，前端可判断 | WARN |

### 3. 安全性

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| 认证声明 | 非公开接口必须声明 security scheme | ERROR |
| 敏感字段 | 手机号、身份证等不得出现在 GET 参数中 | ERROR |
| 批量操作 | 批量删除/修改接口必须限制单次最大数量 | WARN |
| ID 类型 | 资源 ID 避免自增整数暴露，推荐 UUID 或加密 ID | WARN |

### 4. 用户故事覆盖率

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| 故事映射 | 每个 P0/P1 用户故事至少有一个 endpoint 的 x-story-id 引用 | ERROR |
| 未映射接口 | 没有 x-story-id 的 endpoint 标记为可疑（可能超范围） | WARN |
| 验收条件可达 | 验收标准中的每个操作在 API 层面有支持 | WARN |

### 5. 一致性

| 检查项 | 规则 | 严重级 |
|--------|------|--------|
| 命名一致 | 同一实体在不同 endpoint 中字段名一致 | ERROR |
| 版本一致 | openapi.yaml 的 info.version 与产物版本号一致 | WARN |
| 状态码一致 | 同类操作（创建/更新/删除）返回状态码统一 | WARN |

## 输出格式

```json
{
  "$schema": "contract_review_v1",
  "version": "1.0.0",
  "reviewed_artifact": "openapi.yaml",
  "reviewed_version": "1.0.0",
  "reviewer": "api-design-review",
  "review_date": "ISO 8601",
  "summary": {
    "total_endpoints": 12,
    "total_issues": 5,
    "errors": 2,
    "warnings": 3,
    "story_coverage": "8/10 (80%)"
  },
  "issues": [
    {
      "id": "REVIEW-001",
      "severity": "ERROR | WARN",
      "category": "规范合规性 | 前端可消费性 | 安全性 | 覆盖率 | 一致性",
      "endpoint": "GET /api/users",
      "field": "response.data",
      "description": "列表接口未使用统一分页格式 PaginatedResponse",
      "suggestion": "将 response schema 改为 $ref: '#/components/schemas/PaginatedResponse'",
      "story_id": "US-003"
    }
  ],
  "uncovered_stories": [
    {
      "story_id": "US-009",
      "title": "用户可以导出订单记录",
      "suggestion": "需要新增 GET /api/orders/export endpoint"
    }
  ],
  "verdict": "approve | revise | reject",
  "verdict_reason": "存在 2 个 ERROR 级别问题需修复后重新提交"
}
```

## 裁决标准

| verdict | 条件 |
|---------|------|
| **approve** | 0 个 ERROR，WARN 不影响核心流程 |
| **revise** | 有 ERROR 但可局部修复，不需要重新设计 |
| **reject** | 结构性问题（如缺少认证方案、分页格式混乱），需要重新设计 |

## 与工作流的衔接

```
approve → Director 将 openapi.yaml 标记为 frozen，传递给 Lucy
revise  → Director 将 issues 回传给 Jack，要求修复后重新提交本 Skill 审查
reject  → Director 将 issues + suggestion 回传给 Jack，可能需要升级给用户决策
```
