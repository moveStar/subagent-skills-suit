---
name: mock-data
description: Mock 数据工厂 — 基于 openapi.yaml 契约自动生成前端联调用 Mock 数据和拦截器，作为 Phase 3 前后端并行开发的桥梁。
version: 1.0.0
integration_point: Phase 3 (Lucy 前端联调)
consumed_by: [Lucy]
---

# Mock 数据工厂

## 定位

本 Skill 在 Phase 3 实现阶段被 Lucy 调用。当 Jack 的后端接口尚未就绪时，
Lucy 基于已冻结的 `openapi.yaml` 契约，通过本 Skill 生成 Mock 数据，实现前端独立开发和联调。

## 触发时机

```
openapi.yaml (frozen)
         │
         ▼
  ┌──────────────┐
  │  mock-data   │  ◄── 本 Skill（Lucy 调用）
  └──────┬───────┘
         │
         ▼
  Mock 拦截器 + 工厂函数
         │
         └─ Lucy 用于前端独立开发和页面联调
```

## 输入

- `openapi.yaml`（已冻结）— 提取 schema 定义和接口路径
- 目标格式：MSW handler / Faker.js 工厂 / 纯 JSON fixtures

## 生成策略

### 原则

1. **契约驱动**：所有 Mock 数据的字段、类型、结构必须与 `openapi.yaml` 中的 schema 100% 一致
2. **数据逼真**：使用 Faker.js 生成符合业务语义的数据（不是随机字符串）
3. **状态完整**：枚举字段覆盖所有可能值，分页参数正确计算
4. **可切换**：通过环境变量一键切换 Mock/真实 API

### Step 1: 从 openapi.yaml 提取 Schema

```typescript
// 自动解析 openapi.yaml 中的 components.schemas
// 生成对应的 TypeScript 类型 + Faker 工厂

// 示例：openapi.yaml 定义
// components:
//   schemas:
//     UserVO:
//       type: object
//       properties:
//         id: { type: integer }
//         username: { type: string }
//         phone: { type: string }
//         status: { type: integer, enum: [0, 1, 2] }
//         createdAt: { type: string, format: date-time }
```

### Step 2: 生成 Faker 工厂函数

```typescript
// src/mocks/factories/user.factory.ts
import { faker } from '@faker-js/faker/locale/zh_CN'
import type { UserVO } from '@/types/api'

export function createUser(overrides?: Partial<UserVO>): UserVO {
  return {
    id: faker.number.int({ min: 1000, max: 99999 }),
    username: faker.person.fullName(),
    phone: `1${faker.helpers.arrayElement(['3','5','7','8','9'])}${faker.string.numeric(9)}`,
    email: faker.internet.email(),
    avatar: faker.image.avatar(),
    status: faker.helpers.arrayElement([0, 1, 2]),
    createdAt: faker.date.past({ years: 1 }).toISOString(),
    ...overrides,
  }
}

export function createUserList(count = 10, overrides?: Partial<UserVO>): UserVO[] {
  return Array.from({ length: count }, () => createUser(overrides))
}
```

### Step 3: 生成 MSW 拦截器

```typescript
// src/mocks/handlers/user.handler.ts
import { http, HttpResponse } from 'msw'
import { createUser, createUserList } from '../factories/user.factory'

export const userHandlers = [
  // GET /api/users — 列表（分页）
  http.get('/api/users', ({ request }) => {
    const url = new URL(request.url)
    const page = Number(url.searchParams.get('page') ?? 1)
    const size = Number(url.searchParams.get('size') ?? 10)
    const total = 86

    return HttpResponse.json({
      code: 200,
      data: {
        data: createUserList(size),
        pagination: { page, page_size: size, total, total_pages: Math.ceil(total / size) }
      },
      msg: 'success',
      timestamp: Date.now(),
    })
  }),

  // GET /api/users/:id — 详情
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({
      code: 200,
      data: createUser({ id: Number(params.id) }),
      msg: 'success',
      timestamp: Date.now(),
    })
  }),

  // POST /api/users — 创建
  http.post('/api/users', async ({ request }) => {
    const body = await request.json() as Record<string, unknown>
    return HttpResponse.json({
      code: 200,
      data: createUser({ username: body.username as string }),
      msg: 'success',
      timestamp: Date.now(),
    }, { status: 201 })
  }),

  // PUT /api/users/:id — 更新
  http.put('/api/users/:id', async ({ params, request }) => {
    const body = await request.json() as Record<string, unknown>
    return HttpResponse.json({
      code: 200,
      data: createUser({ id: Number(params.id), ...body }),
      msg: 'success',
      timestamp: Date.now(),
    })
  }),

  // DELETE /api/users/:id — 删除（逻辑删除）
  http.delete('/api/users/:id', () => {
    return HttpResponse.json({
      code: 200,
      data: null,
      msg: 'success',
      timestamp: Date.now(),
    })
  }),

  // 错误场景 Mock
  http.get('/api/users/0', () => {
    return HttpResponse.json({
      code: 'USER_NOT_FOUND',
      message: '用户不存在',
      details: null,
    }, { status: 404 })
  }),
]
```

### Step 4: 生成 Mock 启动入口

```typescript
// src/mocks/setup.ts
import { setupWorker } from 'msw/browser'
import { userHandlers } from './handlers/user.handler'
// import { orderHandlers } from './handlers/order.handler'

const handlers = [
  ...userHandlers,
  // ...orderHandlers,
]

export const worker = setupWorker(...handlers)

// src/main.ts 中条件启动
if (import.meta.env.VITE_ENABLE_MOCK === 'true') {
  const { worker } = await import('./mocks/setup')
  await worker.start({ onUnhandledRequest: 'bypass' })
}
```

### Step 5: 环境变量配置

```bash
# .env.development
VITE_ENABLE_MOCK=true
VITE_API_BASE_URL=http://localhost:8080

# .env.production
VITE_ENABLE_MOCK=false
VITE_API_BASE_URL=https://api.example.com
```

## 输出产物清单

```
src/mocks/
├── setup.ts                    # MSW 启动入口
├── factories/                  # Faker 工厂函数（每个 schema 一个文件）
│   ├── user.factory.ts
│   └── order.factory.ts
├── handlers/                   # MSW 拦截器（每个资源一个文件）
│   ├── user.handler.ts
│   └── order.handler.ts
└── fixtures/                   # 静态 JSON 数据（可选，用于快照测试）
    └── users.json
```

## 质量检查

生成前自检：
- [ ] 所有 Mock 响应的 schema 与 `openapi.yaml` 中的定义完全一致
- [ ] 分页响应使用统一的 `PaginatedResponse` 格式
- [ ] 错误响应使用统一的 `ErrorResponse` 格式
- [ ] 枚举字段覆盖所有可能值（不只是默认值）
- [ ] 手机号、邮箱等字段使用语义化 Faker 方法（不是随机字符串）
- [ ] Mock 开关通过环境变量控制，生产环境不会意外启用

## 与工作流的衔接

```
openapi.yaml (frozen) → 本 Skill 生成 Mock → Lucy 前端独立开发
                                                    │
                                              Jack 后端就绪
                                                    │
                                                    ▼
                                            切换 VITE_ENABLE_MOCK=false
                                            前后端真实联调
```
