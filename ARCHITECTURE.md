# subAgent Skills 协作套件 — 总体架构设计 v1.0

## 一、架构总览

```
┌─────────────────────────────────────────────────────────┐
│                    用户 (Human)                          │
│              提供项目简报 / 做最终决策                      │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Director（编排层 / 主 Agent）                 │
│                                                         │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐  │
│  │阶段调度器│  │上下文总线 │  │冲突仲裁器│   │版本追踪器  │  │
│  └─────────┘ └──────────┘ └──────────┘ └────────────┘  │
└──────┬────────────┬────────────┬────────────┬──────────┘
       │            │            │            │
       ▼            ▼            ▼            ▼
  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
  │ Emma   │  │ Ella   │  │ Jack   │  │ Lucy   │  ┌────────┐
  │产品规划│  │ 设计   │  │ 后端   │  │ 前端   │      │ Kyle   │
  └────────┘  └────────┘  └────────┘  └────────┘  │ 测试   │
                                                   └────────┘
```

### 核心原则

1. **Director 是唯一编排者** — 角色 Agent 之间不直接通信，所有协调经由 Director。
2. **契约先行** — 上下游通过标准化产物（而非口头描述）传递信息。
3. **变更可追踪** — 每个产物带版本号，变更自动触发下游影响分析。
4. **失败可恢复** — 每个阶段有明确的成功/失败/阻塞状态和对应处理路径。

---

## 二、角色定义（5 个角色）

| 角色 | 代号 | 职责边界 | 核心产物 |
|------|------|----------|----------|
| 产品规划 | Emma | 需求定义、用户故事、验收标准、WBS 拆解、排期、风险登记、进度跟踪 | `prd.md`, `stories.json`, `roadmap.md`, `risk_register.md` |
| 设计 | Ella | 信息架构、交互设计、UI 规范、组件状态、设计 Token | `ui_spec.md`, `design_tokens.json`, `pages/` |
| 后端工程 | Jack | 领域建模、API 契约、数据库设计、后端实现、单元/集成测试 | `openapi.yaml`, `migrations/`, `src/`, `backend_test_report.md` |
| 前端工程 | Lucy | 组件实现、状态管理、API 联调、可访问性/性能优化 | `src/`, `frontend_test_report.md` |
| 测试 | Kyle | 测试计划、用例设计、功能/回归/接口测试、缺陷管理、发布建议 | `test_plan.md`, `test_cases.json`, `quality_report.md` |

---

## 三、编排层设计（Director）

### 3.1 阶段模型

整个项目生命周期分为 **6 个阶段**，每个阶段有明确的入口条件、执行角色、出口条件：

```
Phase 0        Phase 1       Phase 2       Phase 3        Phase 4       Phase 5
启动 ────────► 规划 ───────► 设计 ───────► 实现 ─────────► 验证 ───────► 交付
[Director]     [Emma]        [Ella]        [Jack+Lucy]    [Kyle]        [Director]
```

#### Phase 0: 启动（Director）

- **输入**: 用户的项目简报（自然语言描述）
- **动作**:
  1. 解析项目简报，提取目标、约束、技术偏好
  2. 初始化项目工作区目录结构
  3. 创建 `project_manifest.json`（项目元数据）
  4. 调度 Emma 进入 Phase 1
- **输出**: `project_manifest.json`
- **出口条件**: 工作区就绪，manifest 创建成功

#### Phase 1: 规划（Emma）

- **输入**: `project_manifest.json`
- **动作**:
  1. 生成 PRD（含业务背景、目标用户、功能范围）
  2. 拆解用户故事（含验收标准）
  3. 生成 WBS 和里程碑排期
  4. 识别技术风险并登记
- **输出**: `prd.md`, `stories.json`, `roadmap.md`, `risk_register.md`
- **出口条件**: 所有用户故事有可验证验收条件，关键路径已识别
- **人工检查点**: Director 暂停，请用户确认 PRD 和优先级

#### Phase 2: 设计（Ella）

- **输入**: `prd.md`, `stories.json`
- **动作**:
  1. 定义信息架构和页面流转
  2. 输出核心页面 UI 规范（含组件状态：默认/加载/空/错误）
  3. 定义设计 Token（颜色、字号、间距）
  4. 标注交互细节（动效、响应式断点）
- **输出**: `ui_spec.md`, `design_tokens.json`, `pages/*.md`
- **出口条件**: 核心流程有完整状态图，所有页面覆盖异常态

#### Phase 3: 实现（Jack + Lucy 并行）

- **输入**: `prd.md`, `stories.json`, `ui_spec.md`, `design_tokens.json`
- **动作**:
  1. **Jack**: 领域建模 → API 契约（openapi.yaml）→ 数据库迁移 → 后端实现 → 测试
  2. **Lucy**: 组件拆分 → 页面实现 → 状态管理 → Mock 联调
  3. **契约对齐点**: Jack 产出 `openapi.yaml` 后，Director 将其传递给 Lucy 作为联调依据
- **输出**: 后端代码 + `openapi.yaml` + `migrations/`，前端代码 + 联调记录
- **出口条件**: 后端接口测试通过，前端核心页面可交互
- **并行策略**: Jack 先产出 API 契约 → Director 传递给 Lucy → 两者并行实现

```
Phase 3 内部时序：

Jack ──[领域建模]──[API 契约]──┬──[后端实现]──[后端测试]──►
                               │
                    Director 传递 openapi.yaml
                               │
Lucy ─────────[组件拆分]───────┴──[页面实现]──[联调]──────►
```

#### Phase 4: 验证（Kyle）

- **输入**: 所有 Phase 3 产物 + `stories.json`（验收标准）
- **动作**:
  1. 基于用户故事生成测试计划
  2. 编写并执行测试用例（功能 + 回归 + 接口）
  3. 缺陷分级并登记
  4. 输出质量报告和发布建议
- **输出**: `test_plan.md`, `test_cases.json`, `quality_report.md`
- **出口条件**: P0/P1 缺陷清零或有明确豁免
- **缺陷回流**: 若发现缺陷，Director 将缺陷报告回传给 Jack/Lucy 修复后重新验证

#### Phase 5: 交付（Director）

- **输入**: 所有阶段产物
- **动作**:
  1. 汇总项目状态
  2. 生成交付清单
  3. 执行最终一致性校验
  4. 输出项目总结报告
- **输出**: `delivery_report.md`

### 3.2 调度协议

Director 调度每个角色时，使用统一的 **TaskCard** 格式：

```json
{
  "task_id": "PHASE-1-EMMA-001",
  "role": "Emma",
  "phase": 1,
  "goal": "基于项目简报生成完整的产品规划文档",
  "scope": ["prd.md", "stories.json", "roadmap.md", "risk_register.md"],
  "input_artifacts": [
    { "path": "project_manifest.json", "version": "v1.0.0" }
  ],
  "done_definition": "所有用户故事有可验证验收条件，关键路径已识别",
  "constraints": [
    "功能范围不超出 manifest 中定义的 scope",
    "用户故事数量控制在 20 个以内"
  ],
  "deadline": "本阶段完成",
  "output_format": "按 artifacts/ 目录下对应 schema 输出"
}
```

### 3.3 上下文传递机制

**原则**: 角色之间不直接通信，所有上下文通过产物文件传递，Director 负责组装。

```
Director 调度 Ella 时的上下文组装示例：

1. 读取 artifacts/prd.md（Emma 的产出）
2. 读取 artifacts/stories.json（Emma 的产出）
3. 读取 artifacts/project_manifest.json（全局配置）
4. 组装为 Ella 的 TaskCard.input_artifacts
5. Ella 只能看到 TaskCard 中声明的输入，不能看到其他角色的中间过程
```

**上下文窗口保护**: 每个角色 Agent 启动时是全新上下文，仅注入：
- 自己的 Skill Card（角色定义 + 行为规范）
- TaskCard（本次任务定义）
- 输入产物文件内容
- 对应的产物 Schema（输出格式要求）

### 3.4 失败处理与回退机制

每个角色执行完成后，必须返回标准状态码：

```json
{
  "task_id": "PHASE-3-JACK-001",
  "status": "done | blocked | failed | need_decision",
  "artifacts_produced": ["openapi.yaml", "migrations/001_init.sql"],
  "issues": [],
  "rollback_info": "若需回退，删除 migrations/001_init.sql 并恢复 openapi.yaml 到 v1.0.0"
}
```

**Director 的失败处理决策树：**

```
角色返回状态
  │
  ├─ done ──────────► 校验产物完整性 → 通过则推进下一阶段
  │
  ├─ blocked ───────► 分析阻塞原因
  │                    ├─ 缺少上游产物 → 调度上游角色补充
  │                    ├─ 需要人工决策 → 暂停并询问用户
  │                    └─ 技术障碍 → 记录到 risk_register，尝试降级方案
  │
  ├─ failed ────────► 分析失败原因
  │                    ├─ 输入质量问题 → 回退到上游阶段重新生成
  │                    ├─ 角色能力问题 → 用更强模型重试（最多 2 次）
  │                    └─ 连续失败 → 暂停并报告用户
  │
  └─ need_decision ─► 提取决策选项 → 呈现给用户 → 将决策注入后续 TaskCard
```

**回退规则：**
- **同阶段回退**: 修改输入参数后重新执行当前角色（如调整 constraints）
- **跨阶段回退**: 标记当前阶段及所有下游阶段产物为 `stale`，从上游重新执行
- **回退上限**: 同一阶段最多回退 2 次，超过则暂停请求人工介入

---

## 四、冲突解决机制

### 4.1 冲突类型分类

| 冲突类型 | 示例 | 解决策略 |
|----------|------|----------|
| **契约冲突** | Jack 的 API 响应结构 vs Lucy 需要的数据格式 | 契约冻结规则 |
| **优先级冲突** | 性能优化 vs 开发速度 | 回溯 PRD 优先级 |
| **技术路线冲突** | REST vs GraphQL、SSR vs CSR | 技术决策记录 |
| **资源冲突** | 同一文件被多角色修改 | 文件所有权规则 |

### 4.2 契约冻结规则（解决 Jack vs Lucy）

```
时间线：
  ┌─────────────┐     ┌──────────┐     ┌──────────────┐
  │ 契约草案阶段 │────►│ 契约评审  │────►│ 契约冻结阶段  │
  │ Jack 起草    │     │ Lucy 反馈 │     │ 双方遵守     │
  └─────────────┘     └──────────┘     └──────────────┘
```

**流程：**

1. **Jack 产出 API 契约草案**（`openapi.yaml` 标记 `status: draft`）
2. **Director 将草案传递给 Lucy 做兼容性评审**：
   - Lucy 检查：字段命名是否前端友好、分页格式是否一致、错误码是否可处理
   - Lucy 返回修改建议（`contract_review.json`）
3. **Director 仲裁**：
   - 若修改建议合理（不影响后端核心逻辑）→ 要求 Jack 采纳并更新契约
   - 若双方有根本分歧 → Director 基于以下优先级裁决：
     ```
     裁决优先级（从高到低）：
     1. PRD 中的明确要求（产品需求优先）
     2. 用户体验影响（前端消费便利性）
     3. 系统性能与稳定性（后端约束）
     4. 实现成本（哪边改动更小）
     ```
   - 若仍无法裁决 → 升级为 `need_decision`，呈现给用户
4. **契约冻结**（`openapi.yaml` 标记 `status: frozen`）
   - 冻结后，Jack 和 Lucy 都必须严格遵守
   - 任何变更必须走**契约变更流程**（见 4.4）

### 4.3 文件所有权规则

每个文件有且仅有一个 owner 角色，其他角色只能读取：

```json
// 在 project_manifest.json 中定义
{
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
  }
}
```

### 4.4 契约变更流程

当冻结后的契约需要修改时：

```
变更发起者 → Director
  │
  Director 评估影响范围
  │
  ├─ 仅影响发起者自己 → 允许修改，更新版本号
  │
  ├─ 影响其他角色 → 生成 change_request
  │   │
  │   ├─ 小变更（字段重命名、新增可选字段）
  │   │   → 通知下游角色，下游确认兼容后合并
  │   │
  │   └─ 大变更（删除字段、修改类型、结构重构）
  │       → 暂停流水线，所有受影响角色评估后决策
  │       → 可能触发下游产物重新生成
  │
  └─ 影响 PRD 范围 → 升级给用户决策
```

---

## 五、版本与一致性校验

### 5.1 产物版本管理

每个产物文件头部携带版本元数据：

```yaml
# --- artifact_meta ---
# artifact_id: prd
# version: 1.2.0
# author: Emma
# created: 2026-04-13T10:00:00Z
# updated: 2026-04-13T14:30:00Z
# status: frozen
# checksum: sha256:a1b2c3d4...
# depends_on: [project_manifest@1.0.0]
# consumed_by: [stories, ui_spec, openapi, test_plan]
# --- end_meta ---
```

**版本号规则（语义化）：**
- `MAJOR.MINOR.PATCH`
- MAJOR: 结构性变更（会破坏下游）
- MINOR: 新增内容（向后兼容）
- PATCH: 修正错别字/格式（不影响下游）

### 5.2 依赖关系图

```
project_manifest (v1.0.0)
  │
  └──► prd (v1.2.0)
        │
        ├──► stories (v1.1.0)
        │      │
        │      ├──► ui_spec (v1.0.0)
        │      │      │
        │      │      └──► frontend_code
        │      │
        │      ├──► openapi (v2.0.0)  ◄── contract_review
        │      │      │
        │      │      ├──► backend_code
        │      │      └──► frontend_code
        │      │
        │      └──► test_plan (v1.0.0)
        │             │
        │             └──► test_cases (v1.0.0)
        │
        └──► roadmap (v1.0.0)
```

### 5.3 变更传播规则

当某个产物版本更新时，Director 执行以下校验：

```python
# 伪代码：变更传播算法
def on_artifact_updated(artifact_id, old_version, new_version):
    change_type = classify_change(old_version, new_version)
    
    if change_type == "PATCH":
        # 修正类变更，不传播
        log(f"{artifact_id} patched, no downstream impact")
        return
    
    downstream = get_downstream_artifacts(artifact_id)
    
    if change_type == "MINOR":
        # 新增类变更，通知下游但不强制重新生成
        for artifact in downstream:
            mark_as("review_needed", artifact)
            notify(f"{artifact} should review {artifact_id} changes")
    
    if change_type == "MAJOR":
        # 破坏性变更，标记下游为 stale 并触发重新生成
        for artifact in downstream:
            mark_as("stale", artifact)
        
        # 按依赖拓扑序重新调度
        regeneration_order = topological_sort(downstream)
        for artifact in regeneration_order:
            schedule_regeneration(artifact)
```

### 5.4 一致性校验检查点

Director 在以下时机执行一致性校验：

| 时机 | 校验内容 |
|------|----------|
| **阶段转换前** | 当前阶段所有产物状态为 `done`，无 `stale` 标记 |
| **契约冻结时** | `openapi.yaml` 中的所有 endpoint 能映射到 `stories.json` 中的用户故事 |
| **实现完成后** | 后端实现的路由与 `openapi.yaml` 一致；前端调用的 API 与 `openapi.yaml` 一致 |
| **测试开始前** | `test_plan.md` 覆盖 `stories.json` 中所有 P0/P1 故事的验收条件 |
| **交付前** | 全量校验：所有产物版本一致，无 stale/blocked 状态 |

---

## 六、标准化产物 Schema

### 6.1 project_manifest.json

```json
{
  "$schema": "project_manifest_v1",
  "project_name": "string — 项目名称",
  "description": "string — 一句话描述",
  "goals": ["string — 项目目标，可多个"],
  "target_users": "string — 目标用户画像",
  "tech_stack": {
    "frontend": "string — 如 React + TypeScript",
    "backend": "string — 如 Node.js + Express",
    "database": "string — 如 PostgreSQL",
    "deployment": "string — 如 Docker + Vercel"
  },
  "constraints": ["string — 约束条件，如 '必须支持移动端'"],
  "out_of_scope": ["string — 明确不做的事"],
  "file_ownership": {
    "artifact_path": "owner_role"
  },
  "created_at": "ISO 8601",
  "version": "semver"
}
```

### 6.2 stories.json

```json
{
  "$schema": "stories_v1",
  "version": "semver",
  "stories": [
    {
      "id": "US-001",
      "title": "string — 故事标题",
      "as_a": "string — 作为什么角色",
      "i_want": "string — 我想要",
      "so_that": "string — 以便于",
      "priority": "P0 | P1 | P2",
      "story_points": "number — 1/2/3/5/8/13",
      "acceptance_criteria": [
        {
          "id": "AC-001-1",
          "given": "string — 前置条件",
          "when": "string — 操作",
          "then": "string — 预期结果",
          "testable": true
        }
      ],
      "dependencies": ["US-xxx — 依赖的其他故事 ID"],
      "assigned_phase": "Phase 2 | Phase 3",
      "status": "todo | in_progress | done | blocked"
    }
  ]
}
```

### 6.3 openapi.yaml 规范

```yaml
# 强制使用 OpenAPI 3.1.0
openapi: "3.1.0"

info:
  title: "项目名称 API"
  version: "semver — 与产物版本一致"
  description: "API 整体描述"

# 强制约定
# 1. 路径使用 kebab-case: /user-profiles 而非 /userProfiles
# 2. 每个 endpoint 必须关联 story_id（通过 x-story-id 扩展字段）
# 3. 统一分页格式
# 4. 统一错误响应格式

paths:
  /example:
    get:
      summary: "string"
      x-story-id: "US-001"  # 关联用户故事
      parameters: []
      responses:
        "200":
          description: "成功"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ExampleResponse"
        "4xx/5xx":
          $ref: "#/components/responses/ErrorResponse"

components:
  schemas:
    # 统一分页格式
    PaginatedResponse:
      type: object
      properties:
        data:
          type: array
          items: {}
        pagination:
          type: object
          properties:
            page: { type: integer }
            page_size: { type: integer }
            total: { type: integer }
            total_pages: { type: integer }
    
    # 统一错误格式
    ErrorResponse:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
          description: "业务错误码，如 AUTH_001"
        message:
          type: string
          description: "人类可读错误描述"
        details:
          type: object
          description: "可选的额外错误信息"
```

### 6.4 ui_spec.md 模板

```markdown
# UI 规范 — {页面名称}

## 页面信息
- **关联故事**: US-001, US-002
- **路由**: /path/to/page
- **布局**: 侧边栏 | 全宽 | 居中卡片

## 页面状态

### 默认态 (Default)
- 描述正常数据加载后的展示

### 加载态 (Loading)
- 骨架屏 / Spinner / 渐进加载

### 空态 (Empty)
- 无数据时的引导文案和操作

### 错误态 (Error)
- 网络错误 / 权限错误 / 服务端错误的展示

### 部分加载态 (Partial)
- 部分数据加载成功，部分失败

## 组件清单

| 组件 | 类型 | Props | 状态 | 交互 |
|------|------|-------|------|------|
| HeaderNav | 布局 | user, menuItems | - | 点击菜单项路由跳转 |
| DataTable | 数据展示 | columns, data, loading | 排序/筛选状态 | 排序、筛选、分页 |

## 交互说明
- 描述关键交互行为、动效、响应式断点

## 设计 Token 引用
- 引用 design_tokens.json 中的 token name
```

### 6.5 design_tokens.json

```json
{
  "$schema": "design_tokens_v1",
  "version": "semver",
  "colors": {
    "primary": { "value": "#1A73E8", "description": "主色调" },
    "primary-hover": { "value": "#1557B0", "description": "主色调悬停" },
    "secondary": { "value": "#F1F3F4", "description": "次要背景" },
    "error": { "value": "#D93025", "description": "错误状态" },
    "success": { "value": "#1E8E3E", "description": "成功状态" },
    "warning": { "value": "#F9AB00", "description": "警告状态" },
    "text-primary": { "value": "#202124", "description": "主要文字" },
    "text-secondary": { "value": "#5F6368", "description": "次要文字" }
  },
  "typography": {
    "heading-1": { "size": "32px", "weight": 700, "line_height": 1.25 },
    "heading-2": { "size": "24px", "weight": 600, "line_height": 1.33 },
    "body": { "size": "16px", "weight": 400, "line_height": 1.5 },
    "caption": { "size": "12px", "weight": 400, "line_height": 1.33 }
  },
  "spacing": {
    "xs": "4px",
    "sm": "8px",
    "md": "16px",
    "lg": "24px",
    "xl": "32px",
    "xxl": "48px"
  },
  "breakpoints": {
    "mobile": "< 768px",
    "tablet": "768px - 1024px",
    "desktop": "> 1024px"
  },
  "border_radius": {
    "sm": "4px",
    "md": "8px",
    "lg": "16px",
    "full": "9999px"
  }
}
```

### 6.6 test_cases.json

```json
{
  "$schema": "test_cases_v1",
  "version": "semver",
  "test_cases": [
    {
      "id": "TC-001",
      "story_id": "US-001",
      "acceptance_criteria_id": "AC-001-1",
      "title": "string — 测试用例标题",
      "type": "functional | regression | api | e2e | performance",
      "priority": "P0 | P1 | P2",
      "preconditions": ["string — 前置条件"],
      "steps": [
        {
          "step": 1,
          "action": "string — 操作描述",
          "expected": "string — 预期结果"
        }
      ],
      "test_data": {
        "description": "string — 测试数据说明",
        "fixtures": {}
      },
      "automated": true,
      "status": "not_run | pass | fail | blocked",
      "defect_id": "BUG-xxx | null"
    }
  ]
}
```

### 6.7 quality_report.md 模板

```markdown
# 质量报告

## 概要
- **测试周期**: YYYY-MM-DD ~ YYYY-MM-DD
- **总用例数**: N
- **通过**: N (xx%)
- **失败**: N (xx%)
- **阻塞**: N (xx%)
- **未执行**: N (xx%)

## 缺陷统计

| 优先级 | 总数 | 已修复 | 未修复 | 豁免 |
|--------|------|--------|--------|------|
| P0     | N    | N      | N      | N    |
| P1     | N    | N      | N      | N    |
| P2     | N    | N      | N      | N    |

## 未修复缺陷清单

| ID | 优先级 | 标题 | 关联故事 | 状态 | 豁免原因 |
|----|--------|------|----------|------|----------|

## 覆盖率分析
- 用户故事覆盖率: N/M (xx%)
- 验收条件覆盖率: N/M (xx%)
- API endpoint 覆盖率: N/M (xx%)

## 发布建议
- [ ] **可以发布** — P0/P1 缺陷已清零，核心流程通过
- [ ] **有条件发布** — 存在已豁免的 P1 缺陷，需业务方确认
- [ ] **不建议发布** — 存在未修复的 P0 缺陷
```

---

## 七、验证策略

### 7.1 渐进式验证路径

不在纸面上完善流程，而是通过实际项目验证：

```
Level 1: 单角色验证
  选一个角色（如 Emma），给一个真实项目简报，
  验证能否产出符合 Schema 的标准产物。
  ✓ 通过标准：产物可被 JSON Schema 校验工具验证

Level 2: 双角色串联验证
  Emma 产出 → Director 组装上下文 → Ella 消费
  验证上下文传递机制和产物依赖是否工作。
  ✓ 通过标准：Ella 产出的 ui_spec 能正确引用 stories.json 中的故事 ID

Level 3: 契约协商验证
  Jack 产出 openapi.yaml → Lucy 评审 → 冲突仲裁
  验证冲突解决机制是否可操作。
  ✓ 通过标准：契约经过评审后冻结，双方实现与契约一致

Level 4: 全链路验证
  Phase 0-5 完整走一遍（用一个小项目，如 Todo App）
  验证编排、回退、一致性校验全流程。
  ✓ 通过标准：产出可运行的代码 + 完整文档 + 通过测试

Level 5: 故障注入验证
  故意制造失败场景（如让 Jack 返回 blocked），
  验证 Director 的失败处理和回退机制。
  ✓ 通过标准：Director 正确处理所有异常路径
```

### 7.2 验证项目推荐

**Level 4 验证用项目**: Todo App（经典但完整）
- 用户注册/登录
- Todo CRUD
- 分类/标签
- 搜索/筛选

**选择理由**: 功能明确、边界清晰、涵盖 CRUD + 认证 + 搜索等常见模式，复杂度适中。

---

## 八、模型分配策略

| 任务类型 | 推荐模型 | 适用角色/阶段 |
|----------|----------|--------------|
| **编排决策** | Opus | Director 的调度、仲裁、回退决策 |
| **产品规划** | Opus / Sonnet | Emma 的 PRD 和用户故事生成 |
| **设计输出** | Sonnet | Ella 的 UI 规范和设计 Token |
| **代码实现** | Sonnet | Jack / Lucy 的编码 |
| **测试生成** | Sonnet | Kyle 的测试计划和用例 |
| **格式校验** | Haiku | 产物 Schema 校验、一致性检查 |
| **状态更新** | Haiku | 版本追踪、依赖图更新 |

---

## 九、目录结构

```
project-root/
├── .director/                    # Director 内部状态（不对角色 Agent 暴露）
│   ├── task_log.json             # 所有 TaskCard 和状态记录
│   ├── dependency_graph.json     # 产物依赖图
│   ├── conflict_log.json         # 冲突仲裁记录
│   └── version_tracker.json      # 产物版本追踪
│
├── artifacts/                    # 所有角色产物（标准化目录）
│   ├── project_manifest.json
│   ├── prd.md
│   ├── stories.json
│   ├── roadmap.md
│   ├── risk_register.md
│   ├── ui_spec.md
│   ├── design_tokens.json
│   ├── pages/                    # 各页面设计规范
│   │   └── *.md
│   ├── openapi.yaml
│   ├── contract_review.json      # Lucy 对 API 契约的评审意见
│   ├── test_plan.md
│   ├── test_cases.json
│   ├── quality_report.md
│   └── delivery_report.md
│
├── migrations/                   # 数据库迁移文件
│   └── *.sql
│
├── src/                          # 源代码
│   ├── backend/
│   └── frontend/
│
└── schemas/                      # 产物 JSON Schema（校验用）
    ├── project_manifest.schema.json
    ├── stories.schema.json
    ├── test_cases.schema.json
    ├── design_tokens.schema.json
    └── contract_review.schema.json
```

---

## 十、集成 Skill 清单

所有集成 Skill 位于 `skills/` 目录下，每个 Skill 是一个独立可调用的 `.md` 文件。

### 核心 Skill（工作流必需）

| Skill | 文件 | 集成点 | 调用者 | 触发条件 |
|-------|------|--------|--------|----------|
| **smart-start-proj** | `skills/smart-start-proj.md` | Phase 0 入口 | Director | 用户提供项目简报时 |
| **api-design-review** | `skills/api-design-review.md` | Phase 3 契约冻结前 | Director/Jack | Jack 产出 openapi.yaml (draft) 后 |
| **unit-test** | `skills/unit-test.md` | Phase 3 实现阶段 | Jack/Lucy | 功能代码编写完成后 |
| **frontend-code-review** | `skills/frontend-code-review.md` | Phase 4 验证阶段 | Kyle | Lucy 交付前端代码后 |
| **mock-data** | `skills/mock-data.md` | Phase 3 前端联调 | Lucy | openapi.yaml 冻结后、后端未就绪时 |
| **superdesign** | `skills/superdesign.md` | Phase 2 设计增强 | Ella | 复杂交互场景（多步表单/状态机/Dashboard） |

### 工具 Skill（按需调用，支持独立使用）

以下 Skill 标记 `standalone: true`，既可被套件角色调用，也可脱离套件独立使用。

| Skill | 文件 | 集成点 | 调用者 | 独立使用方式 |
|-------|------|--------|--------|-------------|
| **swagger-to-ts** | `skills/swagger-to-ts.md` | Phase 3 契约→代码 | Lucy/Jack | 提供 Swagger JSON/YAML 即可生成 TS 类型 |
| **vuln-scanner** | `skills/vuln-scanner.md` | Phase 4 安全检查 | Kyle | 提供代码片段即可进行安全自检 |
| **form-validator** | `skills/form-validator.md` | Phase 3 表单实现 | Lucy | 提供字段列表即可生成校验规则 |
| **vue-init-tool** | `skills/vue-init-tool.md` | Phase 3 项目初始化 | Lucy | 提供项目需求即可生成 Vue3 脚手架 |
| **react-next-starter** | `skills/react-next-starter.md` | Phase 3 项目初始化 | Lucy | 提供项目需求即可生成 Next.js 脚手架 |
| **dashboard-builder** | `skills/dashboard-builder.md` | Phase 2/3 Dashboard | Ella/Lucy | 提供业务指标即可生成 Dashboard 页面 |
| **tailwind-palette** | `skills/tailwind-palette.md` | Phase 2 色彩体系 | Ella | 提供品牌主色即可生成 Tailwind 配色 |

### Skill 在流水线中的调用时序

```
Phase 0              Phase 2                Phase 3                          Phase 4
┌─────────────┐   ┌────────────────┐   ┌──────────────────────────────┐   ┌─────────────────┐
│smart-start- │   │ superdesign    │   │ api-design-review            │   │frontend-code-   │
│proj         │   │ tailwind-      │   │ swagger-to-ts                │   │review           │
│             │   │ palette        │   │ mock-data                    │   │vuln-scanner     │
│             │   │ dashboard-     │   │ unit-test                    │   │                 │
│             │   │ builder(设计)  │   │ form-validator               │   │                 │
│             │   │                │   │ vue-init-tool/react-next-    │   │                 │
│             │   │                │   │ starter                      │   │                 │
│             │   │                │   │ dashboard-builder(实现)      │   │                 │
└──────┬──────┘   └───────┬────────┘   └──────────────┬───────────────┘   └────────┬────────┘
       │                  │                           │                           │
       ▼                  ▼                           ▼                           ▼
  Director            Ella 调用                 Jack/Lucy 调用               Kyle 调用
```

### Skill 文件规范

每个 Skill 文件遵循统一结构：

```yaml
# Frontmatter（必填）
---
name: skill-name
description: 一句话描述
version: semver
integration_point: 集成到哪个 Phase
consumed_by: [调用者角色列表]
---
```

```markdown
# 正文结构（必填章节）
## 定位          — 这个 Skill 做什么、不做什么
## 触发时机      — 在工作流中何时被调用（含流程图）
## 输入          — 需要哪些上游产物
## 核心逻辑      — 具体执行什么（规则/模板/示例）
## 输出格式      — 产物的结构化 Schema
## 质量检查      — 输出前的自检清单
## 与工作流的衔接 — 输出如何传递给下游
```
