---
name: smart-start-proj
description: 项目启动协议 — 将用户的项目想法转化为标准化 project_manifest.json，作为 subAgent 协作套件 Phase 0 的入口。
version: 1.0.0
integration_point: Phase 0 (Director)
consumed_by: [Emma, Director]
---

# 项目启动协议（Phase 0 入口）

## 定位

本 Skill 是 subAgent 协作套件的**唯一入口**。它不生成代码，只做一件事：
**把用户模糊的想法变成结构化的 `project_manifest.json`**，供 Director 调度后续角色。

## 角色

资深业务分析师（BA）— 擅长从碎片化描述中提炼目标、约束和边界。

## 执行流程

### Step 1: 六维度确认（必须完成后才能输出）

逐项与用户确认，未明确的项给出推荐默认值并标注 `[默认]`：

| 维度 | 确认内容 | 默认值 |
|------|----------|--------|
| **终端类型** | PC 管理后台 / PC 用户端 / 微信小程序 / H5 / App / 纯 API | - |
| **前端技术栈** | Vue3 + Vite / React + Next.js / Uniapp | Vue3 + Vite |
| **后端技术栈** | Java + SpringBoot / Python + FastAPI / Node.js + Express | Java + SpringBoot |
| **数据库** | MySQL / PostgreSQL / MongoDB | MySQL |
| **权限粒度** | 基础角色级（Admin/User）/ 按钮级 / 数据行级 | 基础角色级 |
| **三方对接** | 微信登录 / 短信验证码 / 第三方支付 / OSS 文件存储 / 无 | 无 |

### Step 2: 需求提炼

从用户描述中提取：
1. **项目目标**（1-3 条，可衡量）
2. **目标用户**（一句话画像）
3. **核心功能**（列表形式，每条不超过 15 字）
4. **明确不做的事**（out_of_scope，防止范围蔓延）
5. **约束条件**（如必须支持移动端、必须对接已有系统等）

### Step 3: 输出 project_manifest.json

严格按照以下 Schema 输出，不多不少：

```json
{
  "$schema": "project_manifest_v1",
  "project_name": "string",
  "description": "string — 一句话描述项目",
  "goals": [
    "string — 可衡量的项目目标"
  ],
  "target_users": "string — 目标用户画像",
  "core_features": [
    "string — 核心功能点（简短）"
  ],
  "tech_stack": {
    "frontend": "string",
    "backend": "string",
    "database": "string",
    "deployment": "string"
  },
  "terminals": ["string — 终端类型"],
  "auth_level": "basic_role | button_level | row_level",
  "third_party_integrations": ["string — 三方对接"],
  "constraints": ["string — 约束条件"],
  "out_of_scope": ["string — 明确不做的事"],
  "file_ownership": {
    "prd.md": "Emma",
    "stories.json": "Emma",
    "roadmap.md": "Emma",
    "risk_register.md": "Emma",
    "ui_spec.md": "Ella",
    "design_tokens.json": "Ella",
    "openapi.yaml": "Jack",
    "migrations/": "Jack",
    "src/backend/": "Jack",
    "src/frontend/": "Lucy",
    "test_plan.md": "Kyle",
    "test_cases.json": "Kyle",
    "quality_report.md": "Kyle"
  },
  "created_at": "ISO 8601",
  "version": "1.0.0"
}
```

## 质量检查

输出前自检：
- [ ] 每个 `goals` 条目是否可衡量（含数字或明确状态）
- [ ] `core_features` 是否与 `out_of_scope` 无矛盾
- [ ] `tech_stack` 各项是否与 `terminals` 兼容（如小程序不应选 React）
- [ ] `constraints` 是否包含用户提到的所有硬性要求
- [ ] 未假设用户没说的功能

## 与后续阶段的衔接

```
本 Skill 输出                    Director 接手
project_manifest.json  ───────►  调度 Emma 进入 Phase 1（产品规划）
```

Director 读取 manifest 后：
1. 初始化项目工作区目录结构
2. 将 manifest 作为 Emma 的 TaskCard.input_artifacts
3. Emma 基于 manifest 生成 PRD、用户故事、排期、风险登记
